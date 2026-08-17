# Gaeilge Pronunciation Coach — Technical Specification

Status: **draft for review**. No ABAIR API key is in hand, so every spike in §8.3 is open. This
document is written to be buildable *once spike 0 and spike 1 resolve*, and it carries the degraded
designs for the cases where they resolve badly. Nothing marked **ASSUMPTION** has been verified
against the live service.

Source brief: [`fable-prompt.md`](fable-prompt.md). Its Sections 3 (verified API facts), 5.0
(two-role reference audio), 7 (architecture) and 11 (personal-account delivery) are settled
decisions; this spec restates them where needed and does not reopen them.

---

## 1. Problem statement, target learner, non-goals

### 1.1 Problem

Adult English speakers learning Irish cannot reliably *hear* — let alone produce — the phonemic
contrasts that carry meaning in Irish, above all the broad/slender consonant distinction, which has
no English equivalent. Existing tools play audio and hope; none tell the learner *which sound* was
wrong and *what to do with their mouth* to fix it.

This product: the learner picks a dialect (Ulster, Connacht, Munster), sees a target word or phrase,
hears a native-dialect reference, records themselves, and receives an accuracy score decomposed to
the phoneme level, with one concrete, articulatory instruction per attempt.

**Success criterion:** a learner who cannot hear the difference between broad and slender consonants
can, after sustained use, both hear and produce it. Every design decision below is subordinate to
that.

### 1.2 Target learner

- Adult, first language English (typically Hiberno-English), learning Irish at A1–B1.
- No phonetics training: feedback must be in plain articulatory English ("tongue tip against the
  back of your upper teeth"), never bare IPA.
- Practising alone, on their own device, in short sessions. Likely EU/Irish resident (GDPR applies).

### 1.3 Non-goals

Explicitly out of scope. These are not "later"; they are *not this product* unless a human decides
otherwise:

- **Grammar, vocabulary or comprehension teaching.** This is a pronunciation trainer. Lesson text
  assumes the learner already knows (or is told) what the word means.
- **Free conversation practice or open-ended speech assessment.** Only text the system has a
  reference rendition for can be scored.
- **Absolute pronunciation judgement.** The score measures similarity to *one synthetic rendition in
  one dialect*, and the UI must say so. There are many correct ways to say an Irish word.
- **A forced aligner for Irish.** If ABAIR's timing data cannot anchor per-phoneme scoring, the
  product degrades (§4.8); it does not grow a speech-research subproject.
- **Accounts, social features, leaderboards, streaks-as-motivation.** Progress tracking exists to
  target drills, not to gamify.
- **Native mobile apps.** Browser only.
- **Serving learners of any language other than Irish.** No generic-platform abstraction.

---

## 2. API contract — verified facts vs assumptions

### 2.1 Verified (ground truth, confirmed against the live service)

Base URL `https://api.abair.ie/v4`; OpenAPI 3.0.3 at `GET /v4/docs/api/openapi` (publicly readable).
Auth is an `abair-api-key: <key>` header on every route; `POST /tokens` exchanges the long-lived key
for a short-lived session token (`tk_…`, `expiresIn` ≈ 900 s) so the master key stays off clients.

| Endpoint | Contract |
| --- | --- |
| `POST /synthesis` | Body `{input, voice, speed? (default 1.0)}`; query `outputType=JSON\|HTML\|AUDIO`, `audioEncoding=WAV\|MP3`, `timing=true`. JSON response `{audioContent (base64), normalised_text, phonemes: string[], origins: string[], timing: object}`. `timing` only returned when `timing=true`. |
| `GET /synthesis/voices` | `[{id, name, sex, province, location}]` — the dialect catalogue. |
| `GET /synthesis/voices/{voice_id}` | Single voice metadata. |
| `POST /recognition/batch` | `multipart/form-data`: `file` (any ffmpeg-decodable format) + `captpunct: boolean` → `{text, captpunct_applied}`. GPU-backed. |
| `GET /recognition/streaming` | WebSocket `wss://api.abair.ie/v4/recognition/streaming`, auth on the upgrade. **Billed 32 tokens/sec of connected time in 15 s increments.** |
| `GET /apikey/status` | `{type: basic\|education\|lab\|enterprise, status, is_expired, tokens_spent_today, daily_cap, expires_at}`. |

Errors: `401` invalid/missing key, `422` malformed request, `429` rate limit / quota exhausted.

CORS verified by preflight: `access-control-allow-origin: *`, and `abair-api-key` is in
`access-control-allow-headers`. The browser can call ABAIR directly; the Worker proxy exists for
secret and quota reasons only, never CORS.

Design-shaping consequences (from the brief, restated as requirements):

1. The pipeline is architected around `timing=true` — but the OpenAPI schema types `timing` as a
   bare `object`. **Its shape is unverified (spike 1) and this spec carries the fallback (§4.8).**
2. The daily token cap is per key, shared by all users. Uncached synthesis is the binding constraint
   on user capacity → synthesis is cached for the product's lifetime (§6.3).
3. Streaming ASR bills for connected time → it is never the default path; batch ASR on a finished
   recording is. Streaming is not used anywhere in this spec.
4. The API key never reaches the browser → `POST /tokens` mints session tokens for the one
   browser-direct path (batch ASR).
5. Voice IDs and dialect mappings are never hardcoded → the dialect picker is derived at runtime
   from `/synthesis/voices` `province`/`location`. The published example data is known-unreliable.

### 2.2 Everything else is an assumption

Anything about ABAIR not in §2.1 is unknown. The load-bearing unknowns and their fallbacks:

- **ASSUMPTION (spike 1):** `timing` contains phoneme-level boundaries alignable to the `phonemes`
  array, in seconds or convertibly so. *Blast radius if wrong:* per-phoneme scoring (§4.5), the
  grapheme heatmap (§5.3) and segment-loop playback (§5.4) all degrade to the word-level or
  utterance-level designs in §4.8. This is the single largest risk in the project and is why Phase 0
  exists.
- **ASSUMPTION (spike 2):** `origins` maps each phoneme to the source-text span that produced it.
  *Blast radius:* without it the heatmap cannot be rendered over orthography; fallback in §5.3.
- **ASSUMPTION (spike 3):** ABAIR emits a consistent phoneme alphabet (IPA, X-SAMPA, or in-house)
  stable across voices. *Blast radius:* the phoneme→pedagogy mapping (§3.3) must be rebuilt per
  alphabet; if the alphabet differs per voice or dialect, the mapping table gains a dimension.
- **ASSUMPTION (spike 4):** all three provinces have at least one usable voice. *Blast radius:* a
  dialect with no voice cannot be offered; the dialect picker must handle a two-province catalogue
  without code changes (it is runtime-derived, so it does).
- **ASSUMPTION (spikes 5, 7):** token costs and terms permit a non-commercial learning tool at
  hobby scale. *Blast radius:* the product is not viable on this API. Blocking; asked at key
  request time (spike 0).

---

## 3. Domain and data model

All persistent learner data lives client-side (see the storage decision in §3.5). Lesson content is
static JSON shipped with the app. Reference audio and timing live in R2 (server cache) and the
browser HTTP cache.

Types are given in TypeScript for precision; this is a data model, not application code.

### 3.1 Dialect and voice

```ts
type DialectId = 'ulster' | 'connacht' | 'munster';

interface Voice {           // fetched from GET /synthesis/voices at runtime — never hardcoded
  id: string;               // e.g. "nnc.piper"
  name: string;
  sex: string;
  province: string;         // mapped to DialectId case-insensitively
  location: string;         // displayed as provenance, e.g. "kerry"
}
```

The dialect picker groups voices by `province`. A province with no voices is not offered.
**ASSUMPTION:** `province` values are spellings of the three provinces (or trivially mappable).
*Blast radius:* if `province` is free-text or absent, dialect grouping needs a manual voice→dialect
table maintained in lesson content — small, but hand-curated.

### 3.2 Lesson content

Authored, static, versioned in the repo. The unit is the **lesson item**; items are grouped into
**drills** that target one contrast.

```ts
interface LessonItem {
  id: string;
  text: string;                    // the intended SURFACE form, mutations already applied
                                   // (per brief §4: séimhiú/urú make phonemes unrecoverable from
                                   // citation form, so content stores what is actually said)
  translation: string;             // English gloss
  perDialect: Record<DialectId, DialectRealisation | null>;  // null = item not valid in dialect
  targetContrasts: ContrastId[];   // what this item exercises, e.g. "broad-slender-t"
  minimalPairWith?: string;        // LessonItem id — the other half of a minimal pair
}

interface DialectRealisation {
  stressPattern: number[];         // index of stressed syllable(s), authored per dialect —
                                   // Munster cailín stresses syllable 1 (0-based), Connacht 0
  notes?: string;                  // dialect-specific explanatory copy shown to the learner
  nativeAudio?: NativeAudioRef;    // OPTIONAL from day one, unpopulated in V0 (settled — brief §5.0)
}

interface NativeAudioRef {
  url: string;
  speaker: string;                 // displayed provenance
  source: string;                  // licence provenance, e.g. "ABAIR corpus (licence ref …)"
}

interface Drill {
  id: string;
  contrast: ContrastId;
  title: { en: string; ga: string };
  itemIds: string[];
}
```

Stress patterns are **authored**, not computed: the brief is explicit that stress is
dialect-conditioned and a correctness trap, and no verified source computes it. **ASSUMPTION:**
content authors (initially the developer, with reference grammars) can mark stress correctly.
*Blast radius:* a wrong stress mark teaches an error in that dialect — mitigated by keeping content
small and reviewed in V0/V1, and by the provenance display making the reference audible.

The two roles of reference audio (settled, brief §5.0) are modelled separately: the **scoring
target** is always the ABAIR synthesis for `(item.text, voice, speed=1.0)` because only it carries
alignment; the **listening model** is `nativeAudio` when present, else the same synthesis. When they
differ, the UI says so (§5.2). This keeps the native-audio licensing question non-blocking.

### 3.3 Phoneme inventory and pedagogy mapping

Built **after spike 3** resolves the alphabet; the structure is fixed now, the rows are not.

```ts
interface PhonemeInfo {
  symbol: string;                  // exactly as ABAIR emits it — the join key to timing/phonemes
  alphabetVersion: string;         // guards against ABAIR changing alphabets under us
  ipa: string;                     // display form
  category: 'broad-consonant' | 'slender-consonant' | 'short-vowel' | 'long-vowel'
          | 'diphthong' | 'epenthetic';
  contrastIds: ContrastId[];       // contrasts this phoneme participates in
  articulation: { en: string; ga: string };  // plain-language instruction, e.g. for /t̪ˠ/:
                                   // "tongue tip against the BACK OF YOUR UPPER TEETH, not the
                                   // ridge behind them; keep the tongue body low and back"
  commonError: { en: string; ga: string };   // what English speakers do instead
}

type ContrastId = string;          // e.g. "broad-slender-t", "vowel-length-a", "svarabhakti",
                                   // "velar-fricative", "dental-vs-alveolar"

interface Contrast {
  id: ContrastId;
  title: { en: string; ga: string };
  explanation: { en: string; ga: string };
  drillIds: string[];              // drills that exercise it — feeds spaced repetition (§5.6)
}
```

The inventory must cover, at minimum, the phenomena in the brief's §4: broad/slender pairs, dental
vs alveolar stops, slender t/d affrication (with dialect-conditioned expected realisations), velar
and palatal fricatives, vowel length, svarabhakti, /rˠ/ vs /ɾʲ/, schwa reduction.

### 3.4 Attempts and progress

```ts
interface Attempt {
  id: string;
  itemId: string;
  dialect: DialectId;
  voiceId: string;                 // which reference it was scored against
  timestamp: number;
  scoringVersion: string;          // pipeline version — see §4.7
  calibrationVersion: string;      // mapping version — scores across versions are NOT comparable
  granularity: 'phoneme' | 'word' | 'utterance';   // what timing supported (§4.8)
  headline: { band: ScoreBand; score: number; confidence: 'high' | 'medium' | 'low' };
  subScores: {                     // each 0–100 integer, or null when unavailable at this granularity
    phonemeAccuracy: number | null;
    vowelLength: number | null;
    rhythmTiming: number;
    intonationStress: number | null;
  };
  segments: SegmentScore[];        // per-phoneme (or per-word) results — feeds heatmap + progress
  asr: { requested: boolean; heardText?: string; match?: boolean } ;
  audioRetained: boolean;          // opt-in only (§7.1); when true, blob is in IndexedDB
}

type ScoreBand = 'needs-work' | 'getting-there' | 'close' | 'match';

interface SegmentScore {
  label: string;                   // phoneme symbol or word
  refStartMs: number; refEndMs: number;      // on reference timeline
  learnerStartMs: number; learnerEndMs: number;  // projected via DTW (§4.5)
  distance: number;                // raw calibrated-space distance, kept for recalibration
  score: number;                   // 0–100 integer
  durationRatio: number;           // tempo-normalised (§4.5) — feeds vowel-length scoring
}

interface ProgressState {
  perContrast: Record<ContrastId, {
    attempts: number;
    recentScores: number[];        // ring buffer, last 20
    lastPractised: number;
    dueAt: number;                 // spaced-repetition due date (§5.6)
  }>;
  perPhoneme: Record<string /* symbol */, { attempts: number; meanScore: number }>;
}
```

Progress is tracked on **contrasts and phonemes, not words** (brief §6): the unit the learner needs
to master is "broad vs slender t", and the scheduler pulls in *new* words exercising a weak
contrast rather than re-drilling one memorised word.

### 3.5 Where learner data lives — decision

Two reasonable approaches:

| | A. Local-only (IndexedDB) | B. Server-side (Worker + D1/KV, with accounts) |
| --- | --- | --- |
| Privacy/GDPR | Nothing leaves the device except the ASR upload; no controller obligations for progress data | Progress data (and opt-in audio) becomes server-held personal data: consent records, deletion, DPA analysis |
| Cross-device | None — progress is per browser | Yes |
| Cost/complexity | Zero server state; no auth | Auth system, storage, quota — significant machinery |
| Loss risk | Cleared with browser storage; mitigated by export/import to a JSON file | Durable |

**Recommendation: A**, with a manual export/import (single JSON file) as the durability hatch.
Trade-off accepted: no cross-device sync. Rationale: the privacy stance is the product's simplest
GDPR story and the brief's architecture (§6 here, brief §7) is built around the Worker holding *no*
user state. Revisit only if real users ask for sync (open question Q6).

---

## 4. The scoring pipeline

The pipeline runs entirely in the browser (settled — brief §7): Web Audio capture, feature
extraction and DTW in WASM, with one optional network call (batch ASR, browser-direct). Every stage
below has named parameters; defaults are stated and collected in §4.9. All stages after conditioning
consume a **segment list** `(label, startMs, endMs)[]` — phoneme-level, word-level or a single
utterance-level segment flow through the same code path, which is what makes §4.8's degradation
mechanical rather than a redesign.

### 4.0 Inputs

- Learner audio: raw PCM from capture (§6.5), any device sample rate.
- Reference bundle (from Worker cache, §6.3): ABAIR JSON response — `audioContent` (WAV, base64,
  decoded in the browser), `phonemes`, `origins`, `timing`, `normalised_text`.
- Lesson item + dialect realisation (stress pattern, target contrasts).

### 4.1 Signal conditioning

1. **Resample** learner audio to `SR = 16000` Hz mono (windowed-sinc; the reference is resampled to
   16 kHz once at cache-fill time). Device rates vary (44.1/48 kHz) so this is unconditional.
2. **DC-offset removal:** subtract the utterance mean.
3. **Normalisation:** peak-normalise to −3 dBFS.
4. **VAD trim:** frame energy (25 ms window, 10 ms hop); speech = frames above
   `VAD_THRESH = max(noiseFloor + 10 dB, −45 dBFS)` where `noiseFloor` is the 10th-percentile frame
   energy. Trim to first/last speech frame plus `VAD_PAD = 100` ms each side.
5. **Rejection — never score garbage:**
   - *Clipping:* > `CLIP_MAX = 0.3`% of samples at |x| ≥ 0.999 → re-prompt "too loud / move back
     from the mic".
   - *No speech:* no frame exceeds `VAD_THRESH`, or speech span < `MIN_SPEECH = 200` ms →
     "we didn't hear anything".
   - *Noise:* estimated SNR (mean speech-frame energy − noiseFloor) < `MIN_SNR = 10` dB →
     "too much background noise".
   - *Runaway length:* speech span > `MAX_RATIO = 4×` reference duration → "try just the word shown".

   A rejected recording produces a **specific re-prompt, never a score**.

### 4.2 Feature extraction

Two reasonable representations (both named in the brief):

| | A. 13 MFCCs + Δ + ΔΔ (39-dim) | B. Log-mel filterbank, 40 bands |
| --- | --- | --- |
| DTW distance behaviour | Decorrelated dims — plain Euclidean is well-behaved | Correlated dims — distance dominated by broad spectral tilt unless whitened |
| Compute | Slightly more (DCT + deltas) — negligible in WASM | Slightly less |
| Diagnostic reuse | Standard in DTW pronunciation-scoring literature | Better as spectrogram display input |

**Recommendation: A (MFCC 13 + Δ + ΔΔ)** for scoring, computing the log-mel spectrogram anyway as
the display artefact for the A/B overlay (§5.4) — the mel filterbank is a shared intermediate, so
this costs almost nothing. Trade-off: two outputs from one stage rather than one.

Parameters: window `WIN = 25` ms Hann, hop `HOP = 10` ms, `NMEL = 40` mel bands 0–8 kHz,
`NMFCC = 13` (c0 excluded; energy is handled separately), Δ/ΔΔ over ±2 frames.

**CMVN** (cepstral mean and variance normalisation), per utterance, per coefficient — this is what
removes channel, microphone and speaker-timbre differences and is non-negotiable.

Also extracted here: per-frame log energy (for stress, §4.6) and F0 (for intonation, §4.6).

### 4.3 Alignment (DTW)

- Sequences: reference `R = r₁…r_M`, learner `L = l₁…l_N` (CMVN'd 39-dim frames).
- Local distance `d(rᵢ, lⱼ)` = Euclidean.
- Step pattern: symmetric (diagonal, horizontal, vertical), diagonal weight 2 — the standard
  symmetric-2 pattern, so path cost is comparable across utterance lengths after normalising by
  `M + N`.
- **Sakoe–Chiba band:** `|i·(N/M) − j| ≤ BAND` with `BAND = max(0.2·N, 50 frames)` — bounds
  pathological warps while tolerating honest speech-rate differences (which §4.1's `MAX_RATIO`
  already caps at 4×).
- Outputs, used twice (brief §5.1):
  1. `D_global` = path cost / (M + N) → input to the segmental score.
  2. The warping path `P = {(i_k, j_k)}` → boundary projection (§4.5) and slope statistics (§4.6).

### 4.4 Reference boundaries

The `timing` payload provides segment boundaries on the reference timeline. **Its shape is spike 1
and unresolved.** The pipeline requires only that a parser produce `(label, startMs, endMs)[]`; the
parser is the *only* component that touches `timing`'s raw shape. §4.8 defines behaviour for each
possible resolution. Until spike 1, everything downstream is specified against the segment-list
interface, at whichever granularity the parser can deliver.

### 4.5 Per-segment scoring — the core mechanism

For each reference segment `p` with frame span `[s_p, e_p)`:

1. **Project** through the DTW path: `s'_p = min{ j : (i,j) ∈ P, i ≥ s_p }`,
   `e'_p = max{ j : (i,j) ∈ P, i < e_p } + 1` — the learner-timeline span warped onto segment `p`.
2. **Segment distance** `D_p` = mean of `d(rᵢ, lⱼ)` over path points with `i ∈ [s_p, e_p)`.
3. **Duration ratio** `ρ_p = ((e'_p − s'_p) / (e_p − s_p)) / (N / M)` — tempo-normalised, so a
   learner who is uniformly slower is not penalised (brief forbids penalising natural speech-rate
   differences), but a segment that is *relatively* short or long stands out.
4. **Segment score** = calibrated mapping of `D_p` (§4.7), an integer 0–100.

Sub-scores (each 0–100 integers):

- **Phoneme accuracy** = calibrated map of the mean of `D_p` weighted by reference segment duration.
- **Vowel length** = scored on vowel segments only: for a long vowel (category `long-vowel`, §3.3),
  penalise `ρ_p < RHO_LONG_MIN = 0.7`; for a short vowel, penalise `ρ_p > RHO_SHORT_MAX = 1.4`.
  Penalty is linear in log ρ beyond the threshold, floor 0. This is what scores the síneadh fada as
  *duration*, not just spectral shape. Available only at phoneme granularity.
- **Rhythm/timing** = from DTW path slope: compute local slope over `SLOPE_WIN = 15`-frame windows
  along `P`; score = calibrated map of the mean |log slope| (deviation from the diagonal). Available
  at every granularity.
- **Svarabhakti detection** (feeds diagnosis, not a sub-score): an epenthetic-vowel segment in the
  reference whose projected learner span has `ρ_p < RHO_EPENTH_MIN = 0.3` is reported as "the
  reference has a small extra vowel here — *bo-lug*, not *bolg* — and we didn't hear yours".
  **ASSUMPTION:** ABAIR's phoneme sequence explicitly contains the epenthetic vowel as a segment.
  *Blast radius:* if it doesn't, svarabhakti coaching comes only from authored content notes, not
  from detection.

### 4.6 Prosody: intonation and stress

- **F0 extraction:** pYIN (fallback: autocorrelation with 60–400 Hz search), 10 ms hop, on both
  signals. Unvoiced frames excluded.
- **Convert to semitones relative to each speaker's own median** — never compare Hz, or the score
  measures voice pitch and gender (explicitly forbidden). Then z-score each contour.
- **Intonation score:** Pearson correlation `r` between the two normalised contours sampled along
  the DTW path (voiced frames on both sides only); score = calibrated map of `(1 − r)/2`. If < 30%
  of path points are mutually voiced (e.g. whispered input), intonation is reported as *unavailable*
  rather than fabricated.
- **Stress placement:** syllable nuclei = vowel segments from the reference segment list. Per
  syllable, prominence = mean log energy of the projected learner span + `DUR_WEIGHT = 0.5` × log
  duration (z-scored per utterance). The learner's most-prominent syllable is compared with the
  **authored, dialect-specific** `stressPattern` (§3.2). Match → 100; adjacent-syllable miss → 40;
  else 0. **The expected pattern comes from the selected dialect's realisation — a Munster learner
  saying *ca-LÍN* scores correct in Munster and is never marked against a Connacht model.** At
  word-level granularity, multisyllabic stress scoring still works when word segments span the
  syllables (nuclei then come from F0/energy peaks — coarser; confidence is lowered). At
  utterance granularity, stress scoring is unavailable.

### 4.7 Calibration and the honest score

A raw DTW distance is not a percentage. The mapping is explicit, empirical, and versioned:

**Procedure (run offline per lesson item at content-build time, cached alongside the reference):**

1. **Ceiling distribution C** ("same utterance, legitimate variation"): synthesise `item.text` with
   the reference voice at `speed ∈ {0.8, 0.9, 1.1, 1.25}` and with every *other* available voice of
   the **same dialect** at speed 1.0; run the full pipeline of each against the reference; collect
   `D_global` and the per-segment `D_p` populations. (Same-dialect only — cross-dialect renditions
   are legitimately different and would inflate the ceiling.)
2. **Floor distribution F** ("different utterance"): pipeline distances between the reference and
   `K_FLOOR = 8` unrelated lesson items of similar phoneme count (±2), same voice.
3. **Mapping:** `score(D) = 100 · clamp((F₅₀ − D) / (F₅₀ − C₂₅), 0, 1)` where `C₂₅` is the 25th
   percentile of C and `F₅₀` the median of F. Reported to the learner as an integer and a band:
   `match ≥ 85`, `close 70–84`, `getting-there 50–69`, `needs-work < 50`.
4. `calibrationVersion` (a content-build hash) is stored on every attempt; **scores are only
   compared within one version**, and the progress UI shows a break marker when the version changes
   rather than pretending continuity.

**Stated limits (must appear in developer docs and shape the UI):** the ceiling is TTS-to-TTS — it
measures variation the *synthesiser* produces, which is narrower than legitimate human variation,
so the mapping will be systematically harsh on correct human speech until validated. **The system
requires evaluation against human judgements before its scores can be trusted** (Phase 1 gate,
§9.3): a fluent speaker's attempts must score ≥ 85 on ≥ 80% of items, and known-error recordings
(deliberate broad-for-slender substitutions) must score visibly lower per affected segment. Until
that study passes, the UI labels scores "experimental".

**Honesty constraints (hard requirements):**

- Integers and bands only — never `97.3%`.
- Every headline score carries a **confidence** (high/medium/low), lowered by: speech span
  < 500 ms; SNR < 15 dB; ASR disagreement (§4.9); word/utterance granularity; < 30% voiced overlap.
- The UI states the reference is one synthetic voice in one dialect, and names it (§5.2).

### 4.8 Degraded modes — spike 1 fallback (a first-class design, not a footnote)

The parser (§4.4) resolves to one of three granularities. Everything downstream consumes the same
segment list, so the modes differ in *what is reported*, not in pipeline structure:

| | `phoneme` (timing is phoneme-level) | `word` (timing is word-level only) | `utterance` (timing absent/unusable) |
| --- | --- | --- | --- |
| Segment list | one segment per phoneme | one per word | one segment, whole utterance |
| Heatmap (§5.3) | per-grapheme-span | per-word | none — headline only |
| Diagnosis (§5.4) | worst *phoneme*, acoustically localised, with segment loop | worst *word* + authored knowledge: the item's `targetContrasts` name which phonemes in that word to coach; ASR substitution (§4.9) localises the error linguistically | authored contrasts + ASR substitution only |
| Vowel length | per-vowel `ρ_p` | unavailable (no vowel segments) → sub-score null | unavailable |
| Stress | full (§4.6) | coarse (F0/energy peaks), confidence lowered | unavailable |
| Segment A/B loop | phoneme span | word span | whole utterance |

In `word` mode the product is still a useful trainer — minimal-pair drills, whole-word scoring, ASR
substitution diagnosis, and coaching text driven by each item's authored `targetContrasts` — but it
cannot *acoustically localise* an error inside a word. In that world, two follow-ups exist and both
are **open questions, not plans**: (a) building/finding a forced aligner for Irish — the brief
classifies this as a research project, and whether MFA's model zoo has usable Irish is explicitly
unverified; (b) asking ABAIR whether phoneme timing can be exposed (spike 0 relationship). Neither
is on any phase's critical path.

`granularity` is recorded on every attempt (§3.4) so scores from different modes are never mixed in
progress charts.

### 4.9 Independent intelligibility check (batch ASR)

Optional per attempt (default **on**, one toggle in settings; always skipped when offline or when
quota is degraded, §6.4). The browser POSTs the recording (16 kHz mono WAV it already holds — no
re-encode) direct to `POST /recognition/batch` with a `tk_` session token.

- Normalise both sides: NFC, lowercase, strip punctuation; compare `text` to `normalised_text`.
- **Match** → intelligibility corroborated; confidence raised one step (max high). Shown as "an
  Irish speech recogniser understood you as: *{text}* ✓".
- **Mismatch** → the substitution *is* the diagnosis: shown as "the recogniser heard *{heard}*
  instead of *{target}*". If the DTW score is high but ASR mismatches, confidence drops to low and
  both signals are shown side by side.

**How the signals combine — decision:** the headline number is **DTW-only**; ASR affects only the
confidence band and the diagnosis card. Alternative considered: blending ASR agreement into the
score (e.g. 80/20). Rejected because ASR behaviour on short isolated words from non-native speakers
is unverified (spike 6) and likely tuned for connected speech — blending an unvalidated signal into
the number would make scores unstable between sessions, which the brief forbids. Revisit after
spike 6 with data. Trade-off accepted: a genuinely intelligible-but-DTW-unlucky attempt scores low
with a visible ASR pass, rather than being silently rescued.

### 4.10 Parameter table (defaults; all tunable in one config module, versioned as `scoringVersion`)

| Name | Default | Stage |
| --- | --- | --- |
| `SR` | 16 000 Hz | conditioning |
| `VAD_THRESH` | max(noise + 10 dB, −45 dBFS) | conditioning |
| `VAD_PAD` / `MIN_SPEECH` / `MIN_SNR` / `CLIP_MAX` / `MAX_RATIO` | 100 ms / 200 ms / 10 dB / 0.3% / 4× | conditioning |
| `WIN` / `HOP` | 25 ms / 10 ms | features |
| `NMEL` / `NMFCC` | 40 / 13 (+Δ, ΔΔ) | features |
| `BAND` | max(0.2·N, 50 frames) | DTW |
| `SLOPE_WIN` | 15 frames | rhythm |
| `RHO_LONG_MIN` / `RHO_SHORT_MAX` / `RHO_EPENTH_MIN` | 0.7 / 1.4 / 0.3 | vowel length |
| `DUR_WEIGHT` | 0.5 | stress |
| `K_FLOOR` | 8 | calibration |
| Band edges | 85 / 70 / 50 | reporting |

These defaults are informed starting points, not validated constants. **ASSUMPTION:** they are in
the right neighbourhood. *Blast radius:* miscalibrated thresholds produce wrong-but-plausible
feedback; contained by the Phase 1 human-judgement gate (§9.3), which is the mechanism that tunes
them before scores are trusted.

---

## 5. Feedback and UX

Interface language: English and Gaeilge toggle; all copy in both (the `{en, ga}` pairs in §3).

### 5.1 Screens

Five screens. Wireframes described textually; no visual design implied beyond layout.

**S1 — Dialect picker** (first run, changeable later in the header)
Three large cards: Ulaidh / Connachta / An Mhumhain, each with a one-line character note and the
voices available ("Voice: Neasa — Kerry"), derived live from `/synthesis/voices`. A card with no
voice renders disabled with "no voice available yet". Below: "Not sure? Pick the dialect of the
Gaeltacht nearest you, or Connacht as a middle ground." Selection persists locally.

**S2 — Drill list (home)**
Header: dialect badge (tap to change), language toggle, settings. Body: drill cards grouped by
contrast ("Broad vs slender T", "The fada: long vs short vowels", …), each with a progress ring fed
by `ProgressState`. A "Due for review" rail on top when spaced repetition (§5.6) has due contrasts.
A microphone-less **listening mode** toggle turns every drill into listen-and-discriminate only
(§7.4).

**S3 — Exercise screen** (the core loop)

```
┌──────────────────────────────────────────────┐
│ ◄ drill      bolg  /ˈbˠɔl̪ˠəɡ/    “belly”     │
│         [▶ Listen]  [▶ 0.7× slow]            │
│  Reference: Neasa (Munster — Kerry, synthetic)│
│                                              │
│  ┌ waveform of reference (display only) ───┐ │
│  └──────────────────────────────────────────┘ │
│                                              │
│          ( ●  Record )   hold or tap         │
│  ┌ live waveform while recording ──────────┐ │
│  └──────────────────────────────────────────┘ │
│  after stop: [▶ play back] [↺ re-record]     │
│              [Score it →]                    │
└──────────────────────────────────────────────┘
```

Waveforms are explicitly display artefacts (record/trim/playback anchor) — scoring never touches
them. If the item has `nativeAudio`, the Listen button plays it and a caption reads "Listening to:
Máire (native speaker). You'll be scored against the synthetic voice below." — the two-role split
made visible (settled, brief §5.0). Rejected recordings (§4.1) show the specific re-prompt inline
under the record button.

**S4 — Feedback screen** (see §5.2–5.5)

**S5 — Progress screen**
Per-contrast trend lines (banded, not fake-precise), weakest-contrasts list with "drill this now"
links, calibration-version break markers, and the data controls: export JSON, import, delete
everything (§7.1).

### 5.2 Headline score presentation

One number 0–100 (integer) inside a band label, with confidence: e.g. **"72 — Close (confidence:
high)"**. Directly beneath, always visible, the honesty line: *"Compared against Neasa (Munster,
synthetic voice) — a similarity measure, not a verdict. There's more than one right way to say
this."* Four sub-score chips: Sounds / Vowel length / Rhythm / Melody & stress — each 0–100 or
"n/a" (never a fabricated value; §4.8 nulls render as "n/a at this level of detail"). ASR line when
run: "Recognised as: *{text}*" with match/mismatch treatment (§4.9).

### 5.3 Grapheme heatmap

The learner sees which **letters** went wrong, not IPA: each segment score colours the grapheme
span it came from, *and* (never colour alone) renders an under-bar glyph per band and is
keyboard-focusable to read the score aloud via `aria-label` ("l-g: needs work").

- Primary mechanism: ABAIR's `origins` array as phoneme→source-text mapping. **ASSUMPTION
  (spike 2):** that is what `origins` is. *Blast radius:* the fallback below becomes permanent.
- **Fallback if `origins` is absent/unusable:** no grapheme-level render is attempted —
  grapheme-to-phoneme alignment for Irish orthography is exactly the non-trivial problem `origins`
  would solve, and a naive letter-mapper would misattribute errors (worse than nothing). Instead:
  word-level heatmap + the diagnosis card names the sound in plain language and IPA with an
  audio loop of the segment. At `word`/`utterance` granularity (§4.8) the same fallback applies.

### 5.4 The diagnosis card — one thing at a time

Exactly **one** card per attempt: the worst-scoring segment whose phoneme (or word's
`targetContrasts`) maps to a `PhonemeInfo`/`Contrast` entry. Contents, in order:

1. **What happened:** "Your *t* in **tír** sounded like an English *t* (tongue on the ridge)." —
   from `commonError`, plus the ASR substitution when it corroborates.
2. **What to do:** the `articulation` instruction, plain English/Gaeilge, no jargon.
3. **Hear the difference:** loop buttons for *that segment only* — reference segment
   `[refStartMs, refEndMs]` vs learner segment `[learnerStartMs, learnerEndMs]` (DTW-projected),
   with ±75 ms padding; and a slowed full reference (`speed = 0.7` — a distinct synthesis, cached
   like any other, §6.3).
4. **Drill it:** the minimal pair for this contrast (`minimalPairWith`, else the contrast's drill),
   one tap away.

If every segment scores ≥ 85: a "match" state with the *next due contrast* suggested instead of a
manufactured correction.

### 5.5 A/B overlay

Learner vs reference on a common timeline (the learner's, with the reference warped via the DTW
path): waveform, log-mel spectrogram (the §4.2 display output), and semitone-normalised pitch
contours. Segment boundaries drawn as ticks with labels at the current granularity. Toggles for
each layer; `prefers-reduced-motion` disables the animated playhead. This is the legitimate use of
waveform display, and the only one.

### 5.6 Progress and spaced repetition

Per-contrast scheduling (not per-word): a contrast's `dueAt` is set by a simple Leitner ladder —
intervals `[1, 3, 7, 16, 35]` days, promote on a session mean ≥ 70 for that contrast, demote one
rung on < 50. Due contrasts surface on S2 and the scheduler **selects unseen items** exercising the
contrast before repeating seen ones, so the learner masters the sound, not the word. No streak
counters, no confetti. Deliberately not SM-2/FSRS: per-contrast (not per-card) scheduling with a
score signal (not self-grading) fits a fixed ladder better, and tuning a memory model is not this
product's job.

### 5.7 Forbidden anti-patterns (restated as requirements)

The implementation must not ship: a bare number without diagnosis; gamified celebration without
diagnostic content; decimal-precision scores; scores that drift across calibration versions without
a visible break; penalties for legitimate dialect variation, speech rate, or voice pitch/gender;
any single TTS rendition presented as "the correct pronunciation"; colour-only heatmap encoding.
Each of these is a review checklist item on feedback-UI PRs.

---

## 6. Architecture

Settled stack (brief §7, restated): TypeScript, single-package repo, SPA served by a Cloudflare
Worker configured wrangler-direct (`main: worker/index.ts` + `assets` binding, `wrangler.jsonc`),
pnpm 11 with `pnpm-workspace.yaml` supply-chain policy, Node 22+, environment chosen at deploy time
(`--env develop`). Personal GitHub (`cckelly`) and personal Cloudflare account — §6.6 carries what
that rules out.

### 6.1 Components

```
┌────────────────────────────── Browser (SPA) ──────────────────────────────┐
│  UI (S1–S5)                                                               │
│  Capture: getUserMedia → AudioWorklet (raw PCM)                           │
│  DSP (WASM): resample · VAD · MFCC/log-mel · DTW · F0 · scoring · calib   │
│  Storage: IndexedDB (attempts, progress, opt-in audio) · HTTP cache       │
└──────┬──────────────────────────────┬─────────────────────────────────────┘
       │ 1. GET /api/reference        │ 3. POST /recognition/batch (direct,
       │    GET /api/token            │    tk_ session token — recording
       │    GET /api/status           │    never touches our infrastructure)
┌──────▼───────────────────────┐      │
│  Cloudflare Worker           │      │
│  · serves SPA assets         │      ▼
│  · /api/reference → R2 cache ├──► ABAIR api.abair.ie/v4
│    (miss → POST /synthesis)  │      · POST /synthesis (Worker only)
│  · /api/token → POST /tokens │      · POST /tokens (Worker only)
│  · /api/status (cached 60s)  │      · GET /synthesis/voices (Worker, cached)
│  secret: abair-api-key       │      · POST /recognition/batch (browser)
└──────────────┬───────────────┘
               ▼
        R2: verbatim ABAIR JSON, keyed by content hash
```

The Worker holds no user state and never sees learner audio. The API key exists only as a Worker
secret, used for synthesis, voice-catalogue reads, status polls and token minting.

### 6.2 Request sequence — record → score → feedback

```
Learner            SPA (browser)                Worker                 ABAIR
  │ open item          │                           │                     │
  │────────────────────► GET /api/reference?h=…    │                     │
  │                    │──────────────────────────►│  R2 hit? ──yes──► return JSON (immutable)
  │                    │                           │   └─no─► POST /synthesis(timing=true) ─►│
  │                    │                           │◄── JSON (audio+phonemes+timing) ────────│
  │                    │                           │  put R2, return                          │
  │                    │◄── ABAIR JSON (browser decodes base64 WAV) ────│
  │ tap record         │ AudioWorklet captures PCM │                     │
  │ stop               │ conditioning → reject? ──► re-prompt (no network)
  │                    │ features → DTW → segments → sub-scores → calibrated score
  │                    │            (all local, target < 700 ms, §7.2)  │
  │                    │ [parallel] GET /api/token ►│ POST /tokens ─────►│
  │                    │◄── tk_ ────────────────────│◄── tk_ ────────────│
  │                    │ POST /recognition/batch (tk_, WAV) ────────────►│
  │                    │◄── {text} ──────────────────────────────────────│
  │◄─ feedback screen  │ merge ASR into confidence/diagnosis; persist Attempt (IndexedDB)
```

The DTW score renders as soon as local scoring finishes; the ASR line streams in when it arrives
(or is dropped silently on timeout `ASR_TIMEOUT = 4 s` — it is corroboration, not the product).
Token minting runs concurrently with local scoring, so ASR latency is mostly hidden. A `tk_` token
is reused until ~60 s before its `expiresIn` (~900 s) elapses.

### 6.3 Caching — synthesis once per lifetime

- **Key:** `sha256(canonicalJSON({text, voice, speed, timing:true}))`, computed in the Worker.
  The browser requests `/api/reference?text&voice&speed`; the Worker canonicalises, hashes, and
  looks up R2.
- **R2 value:** ABAIR's JSON response **verbatim** — never base64-decoded in the Worker. Decoding a
  few hundred KB of WAV risks the ~10 ms CPU budget on the free plan for zero benefit; the browser
  decodes. The Worker only streams bytes. (Settled — brief §7.)
- **Immutability:** a given `(text, voice, speed)` rendition is treated as byte-stable forever →
  response headers `Cache-Control: public, max-age=31536000, immutable`, so the browser HTTP cache
  absorbs repeat plays and R2 reads only happen once per client. **ASSUMPTION:** ABAIR does not
  silently re-train voices under stable IDs. *Blast radius:* stale audio vs timing mismatch is
  impossible (they're stored as one blob), so the cost of a violated assumption is only "cached
  rendition differs from what ABAIR would emit today" — acceptable; a cache-bust admin path (bump a
  key-prefix version constant) covers it.
- **Miss policy:** on `429`/`5xx` from ABAIR the Worker returns `503` with a `Retry-After`, and the
  SPA shows the quota-degraded state (§6.4). Cache fills happen on demand; Phase 1 adds a
  content-build step that pre-warms every lesson item (both speeds) so learners virtually never
  trigger a live synthesis.
- The voice catalogue (`/synthesis/voices`) is cached in the Worker (KV or in-memory per-isolate
  with a 24 h TTL — R2 not needed for one small JSON).

### 6.4 Quota awareness

The Worker polls `GET /apikey/status` lazily (on `/api/status`, cached 60 s). The SPA requests it
on session start and after any `429`. Degradation ladder as `tokens_spent_today / daily_cap` rises:

- ≥ 80%: ASR toggle forced off (saves tokens for synthesis; local scoring unaffected).
- ≥ 95%: only cached references playable; uncached items show "temporarily unavailable — quota".
- `429` mid-flow: **the learner's recording is never lost** — local scoring always completes
  (it needs no network); only the ASR line is dropped.

### 6.5 Audio capture — decision

| | A. `AudioWorklet` raw PCM capture | B. `MediaRecorder` |
| --- | --- | --- |
| Browser coverage | Works wherever Web Audio does (incl. Safari) | Safari lacks webm/opus; codec zoo requires feature-detection |
| Scoring path | PCM is exactly what the DSP needs — no decode | Compressed capture must be decoded back to PCM; lossy codec touches the features |
| ASR upload | Encode PCM→WAV in JS (trivial) | Container ready-made |
| Effort | An AudioWorklet processor + ring buffer | Less code |

**Recommendation: A** — one capture path for all browsers, deterministic PCM into the pipeline, and
the WAV encode for ASR is ~30 lines. Trade-off: slightly more code than `MediaRecorder`, repaid by
deleting the per-browser codec matrix. `getUserMedia` constraints: `channelCount: 1`,
`echoCancellation: false`, `noiseSuppression: false`, `autoGainControl: false` — processed capture
distorts the features the pipeline measures. **ASSUMPTION:** disabling these is honoured widely
enough; *blast radius:* AGC-coloured input mildly degrades scoring accuracy; VAD/SNR checks still
hold.

`AudioContext` is created only inside the record-button gesture handler (iOS requirement) and
resumed defensively on `visibilitychange` (iOS suspends aggressively).

### 6.6 Repository, CI and deployment (personal account — settled, brief §11)

- Repo is **public** (recommended): unlimited free Actions minutes and free rulesets on a personal
  account; there is nothing to protect — the ABAIR key lives in a Worker secret and a GitHub
  Actions secret, enforced by gitleaks. If it must be private, branch protection requires GitHub
  Pro; note it and accept.
- **CI is one self-contained workflow** (already present at `.github/workflows/ci.yml`): PR-title
  check + gitleaks via the open-source CLI today; Phase 0 adds a single `checks` job — Node 22,
  pnpm 11, one install, `pnpm run check` (format:check, lint, typecheck, test, build). Never the
  org's private reusable workflow (uncallable from a personal repo), never `@centaurian-ai/*`
  registry config, never five parallel jobs.
- **Branch protection without approvals:** require status checks and linear history on `develop`,
  merge-commit-only on `main`; **no approval count** — GitHub forbids self-approval, so a
  one-approval rule on a solo repo is a deadlock.
- GitFlow retained: `feature|bugfix|chore/*` off `develop`, releases `develop → main`, existing
  skills work unchanged.
- Cloudflare: personal account; `account_id` via `CLOUDFLARE_ACCOUNT_ID`, not committed; develop
  deploys always `wrangler deploy --env develop`; `workers_dev: true` explicitly on `env.develop`.
  Free-tier fit: Workers 100k req/day and R2 10 GB / 1M class-A ops dwarf hobby-scale traffic
  (references are a few hundred KB each; even 1 000 lesson items × 2 speeds × 3 voices ≈ low GB).
  **If outgrown:** the Worker returns `503`s past free limits — the mitigation is enabling paid
  Workers ($5/mo), a config change, not a redesign. The real capacity ceiling is ABAIR's
  `daily_cap`, not Cloudflare.

### 6.7 The platform trigger (named risk — brief §7)

Workers is the right platform *because* DSP is client-side. **If the Phase 0 spike shows browser
DSP unworkable** (mid-range phone cannot score inside the latency budget, §7.2) and feature
extraction must move server-side, **Workers becomes the wrong platform** — CPU limits, WASM-only,
no ffmpeg — and the answer is a container platform, not a bigger Worker. This is a Phase 0 exit
criterion (§9.2), checked early and deliberately.

---

## 7. Non-functional requirements — measurable targets

### 7.1 Privacy (GDPR posture)

- **Scoring is local.** The recording leaves the device **only** for batch ASR, direct to ABAIR
  (TCD), never through this product's infrastructure. The consent copy names that exact flow and
  ASR is skippable per attempt and disableable globally.
- **Nothing retained by default.** Recordings are discarded after scoring unless the learner opts
  in per attempt ("keep this recording"); kept audio lives in IndexedDB only.
- **Working delete:** one control wipes all attempts, progress and audio (verified by test).
- **Documented data flows:** a plain-language page lists exactly what leaves the device (ASR upload
  to ABAIR; reference fetches to the Worker) and what doesn't (everything else).
- No analytics/telemetry in V0–V2. Adding any is an open question with a consent design attached.

### 7.2 Latency (single-word drill; mid-range Android phone, e.g. 4× Cortex-A76-class)

| Stage | Budget |
| --- | --- |
| Stop-tap → conditioned PCM (resample, VAD) | 100 ms |
| Feature extraction (≤ 4 s speech) | 250 ms |
| DTW + segment projection + prosody + calibration | 250 ms |
| Render feedback (DTW-based) | 100 ms |
| **Total to first feedback** | **≤ 700 ms** |
| ASR line (parallel; network) | ≤ 2 s typical, 4 s timeout, then dropped |
| Reference playback start (cache-warm) | ≤ 300 ms |

Phase 0 measures these on real low-end hardware; breaching 2× budget on the reference device trips
the platform trigger (§6.7).

### 7.3 Browser support

Latest two versions of Chrome, Firefox, Safari (macOS + iOS), Edge. Gotchas designed for, not
discovered: user-gesture `AudioContext` + iOS suspension (§6.5); no `MediaRecorder` dependence
(§6.5 decision); mandatory resampling (§4.1); WASM SIMD used when present, scalar fallback
otherwise.

### 7.4 Accessibility

- **Listening mode:** every drill usable without a microphone — hear reference (both speeds),
  minimal-pair discrimination ("which one did you hear?"), same progress tracking on discrimination
  accuracy. This is a first-class mode, not a stub: hearing the contrast precedes producing it, and
  it is the product's own success criterion in receptive form.
- Full keyboard operability (record = Space toggle on focused control); visible focus.
- Text alternative for every audio/visual cue; heatmap never colour-only (§5.3); score bands have
  text labels; `prefers-reduced-motion` respected (§5.5).
- Interface fully bilingual (en/ga), toggle at runtime.
- Target: WCAG 2.1 AA on all five screens, checked with axe in CI (Phase 1 onward).

### 7.5 Terms of use — blocking

ABAIR is a publicly funded TCD research project. Its terms, attribution requirements, and any
restriction on non-commercial/high-volume use **must be established before build** (spike 0 asks;
Phase 0 does not start without the answer). Attribution to ABAIR is rendered in the app footer and
README regardless.

---

## 8. Risks, mitigations, and what we don't know

### 8.1 Risk register

| # | Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- | --- |
| R1 | `timing` is word-level or unusable (spike 1) | unknown — schema gives no signal | Core per-phoneme promise degrades | §4.8 is a designed-in fallback; Phase 0 answers it first; granularity recorded per attempt |
| R2 | Key not granted, or terms forbid this use | unknown | Project not viable on ABAIR | Spike 0 is the critical path with lead time; no build before the answer |
| R3 | Browser DSP too slow on low-end phones | low-medium | Platform change | Named trigger §6.7; Phase 0 exit criterion on real hardware |
| R4 | Calibrated scores don't track human judgement | medium | Feedback is confidently wrong — worst failure mode for a teacher | Phase 1 human-judgement gate (§9.3); "experimental" label until passed; bands not decimals |
| R5 | ASR useless on isolated words (spike 6) | medium | Lose corroboration + substitution diagnosis | ASR is corroboration-only by design (§4.9); product functions without it |
| R6 | `origins` isn't a grapheme mapping (spike 2) | medium | No letter-level heatmap | §5.3 fallback (word-level + diagnosis card) is shippable indefinitely |
| R7 | `daily_cap` too small even for cached operation (spike 5) | unknown | Capacity ceiling | Cache-forever design already minimises spend; quota ladder §6.4; ask for education tier |
| R8 | Voice coverage uneven across dialects (spike 4) | medium | A dialect underserved | Runtime catalogue; disabled dialect card; never mix dialects to fake coverage |
| R9 | TTS reference teaches synthesis artefacts | medium, slow-burn | Learners imitate the wrong thing | Two-role model (settled): native listening audio slotted per item as licensed; provenance always shown |
| R10 | Content errors (stress marks, surface forms) | medium | Teaching errors in a dialect | Small reviewed corpus first; provenance display; correction is a content PR, not a release |
| R11 | Free-tier ceilings (Actions minutes, Workers/R2) | low | CI or serving throttled | Public repo (unlimited minutes); §6.6 fit analysis; paid Workers is a config change |

### 8.2 What we don't know (candid)

Every ABAIR-facing fact outside §2.1 — because every endpoint currently returns `401` to us:

- The shape of `timing` and of `origins`; the phoneme alphabet; the real voice catalogue; token
  costs and our `daily_cap`; ASR behaviour on short non-native utterances; the terms of use;
  whether ABAIR has aligned native corpora it will license. **All nine spikes are open.**
- Whether the calibration mapping (§4.7) produces scores humans agree with — unknowable until the
  Phase 1 study, and the spec's honesty constraints exist because of that.
- Whether DTW-on-MFCC distances *separate* the specific contrasts that matter (broad/slender is a
  secondary-articulation difference; it may be subtle in MFCC space). **ASSUMPTION:** per-segment
  CMVN'd MFCC distance is sensitive enough to flag a broad-for-slender substitution. *Blast
  radius:* the core promise — Phase 0's acceptance test #3 (§9.2) exists precisely to test it with
  deliberately wrong recordings before anything else is built. If it fails, options are better
  features for consonant place (e.g. adding spectral-moment features) or leaning harder on ASR
  substitutions — a real research risk, flagged as such, not hidden.
- Real-device DSP performance (R3) and real-world mic capture quality under AGC-disabled
  constraints.

### 8.3 Spike list (from the brief, with method and design consequence)

| Spike | Question | Method | Design consequence |
| --- | --- | --- | --- |
| 0 | Get a key; do terms permit this use; are aligned native corpora available? | Email TCD lab; ask all three in one message (lead time — tier enum implies manual approval) | Gates everything. Corpora answer may upgrade the scoring reference and close spike 8 |
| 1 | Exact `timing` shape — units? phoneme/word/both? | One live `POST /synthesis?timing=true` call, inspect JSON | Selects §4.8 granularity: phoneme / word / utterance mode |
| 2 | What `origins` contains | Same call, compare against input text | Grapheme heatmap (§5.3) vs permanent word-level fallback |
| 3 | Phoneme alphabet | Inspect `phonemes` across several words/voices | Keys the §3.3 inventory; per-voice alphabets add a mapping dimension |
| 4 | Voice catalogue per province | `GET /synthesis/voices` | Dialect picker contents; calibration ceiling breadth (§4.7 needs ≥ 2 voices per dialect for cross-voice ceiling; else speed-only) |
| 5 | Token cost per call; our `daily_cap` | `GET /apikey/status` before/after known calls | Pre-warm budget (§6.3); quota ladder thresholds (§6.4); ASR default on/off |
| 6 | ASR on short isolated words, non-native accent | Batch-recognise a test set incl. deliberate errors | Keep/adjust corroboration weighting (§4.9); possibly disable for < N-phoneme items |
| 7 | Terms, attribution, rate limits, commercial restrictions | Ask in spike 0; read any linked terms | Blocking for launch posture; attribution copy |
| 8 | Licensed native corpus for the listening model | Ask ABAIR (spike 0), then Foras na Gaeilge re teanglann.ie. **Do not scrape** | Non-blocking enhancement (settled): populates `nativeAudio` per item |

---

## 9. Phased delivery

Each phase has acceptance criteria that are testable, and no phase begins until the previous
phase's exit criteria pass. Spike 0 precedes everything and has human lead time — send the request
first.

### 9.0 Pre-phase: spike 0 (no code)

Request the ABAIR key; ask the terms and corpora questions. **Exit:** key in hand; terms permit a
non-commercial learning tool (else stop and reassess).

### 9.1 Phase 0a: API spikes (throwaway scripts, ~day)

Run spikes 1–6 with curl/scratch scripts. **Exit:** `timing` shape documented with a real payload
committed to `docs/`; granularity mode selected; phoneme alphabet catalogued; voice list captured;
token costs measured.

### 9.2 Phase 0b: walking skeleton — attack the riskiest assumption

One word (*bolg*), one dialect, one voice. Real ABAIR timing data, real capture, real pipeline,
real feedback card. Toolchain scaffolding (package.json, wrangler, CI `checks` job) lands here and
not before (per README). No lesson infrastructure, no progress, no dialect picker.

**Acceptance criteria:**

1. Record → feedback ≤ 700 ms locally on the reference low-end device (§7.2), else the platform
   trigger (§6.7) is formally evaluated before proceeding.
2. The feedback card names a specific segment and gives an articulatory instruction sourced from
   the pedagogy mapping — at whatever granularity spike 1 allowed.
3. **Discrimination test (the point of the whole phase):** across ≥ 10 deliberately-wrong
   recordings (broad-for-slender substitution, missing epenthetic vowel, short-for-long vowel) and
   ≥ 10 honest attempts by the developer, the wrong recordings score visibly lower *on the affected
   segment* than honest ones, and the diagnosis card names the right phenomenon in ≥ 7/10 cases.
   If this fails, stop and reassess (see R-DTW sensitivity, §8.2) before building anything else.
4. Reference served from R2 cache; second load makes zero ABAIR calls (verified from
   `tokens_spent_today`).
5. CI `checks` job green with real (non-hollow) tests for the DSP pipeline: known-input fixtures →
   expected feature/DTW outputs.

### 9.3 Phase 1: one dialect, real content, calibration you can trust

~30 lesson items covering the §3.3 phenomena for one dialect (choose by best voice quality from
spike 4); drills and minimal pairs; the full feedback screen (heatmap or its fallback, diagnosis
card, A/B overlay); calibration build step with pre-warmed cache; listening mode; bilingual UI.

**Acceptance criteria:**

1. **Human-judgement gate:** a fluent Irish speaker records every item; ≥ 80% score ≥ 85 with the
   right band ordering vs deliberately-wrong takes. Score labels drop "experimental" only when this
   passes.
2. Calibration versioned; a re-calibration visibly breaks trend lines rather than silently shifting
   scores (test asserts the break marker).
3. Rejection paths (§4.1) each produce their specific re-prompt (tested with fixture audio).
4. WCAG 2.1 AA on S3/S4 (axe clean + manual keyboard pass); listening mode fully usable without a
   microphone.
5. Quota ladder behaviours (§6.4) exercised via mocked `/apikey/status`.

### 9.4 Phase 2: all dialects

Dialect picker from live catalogue; per-dialect realisations (stress patterns, notes) for all
content; dialect-branched stress scoring proven by test: the same Munster-stressed recording of
*cailín* scores stress-correct under Munster and stress-incorrect under Connacht, and vice versa.
Provenance shown everywhere audio plays.

**Acceptance:** the cross-dialect stress test above; no item renders in a dialect whose
realisation is null; switching dialect re-fetches nothing already cached for other dialects.

### 9.5 Phase 3: progress and spaced repetition

`ProgressState`, per-contrast trends, Leitner scheduling (§5.6), weak-contrast surfacing, export/
import/delete-all.

**Acceptance:** scheduler selects unseen items for a weak contrast before repeats (unit-tested);
delete-all verifiably empties IndexedDB; export→wipe→import round-trips byte-identically;
calibration-version breaks render in trends.

### 9.6 Later (explicitly unscheduled)

Native listening audio as licences land (spike 8); phrase-level content; ASR-weighting revisit
(post-spike-6 data); sync (only if Q6 is answered yes).

---

## 10. Open questions — need a human decision

| # | Question | Why it can't be decided here | Blocks |
| --- | --- | --- | --- |
| Q1 | Who sends the ABAIR request, from what identity (personal? with TCD affiliation?), and which tier do we ask for? | Relationship/identity call, not engineering | Everything (spike 0) |
| Q2 | If terms restrict usage: is this product acceptable as strictly non-commercial, and is that a constraint we accept permanently? | Product/licensing intent | Launch posture |
| Q3 | Approach Foras na Gaeilge about licensing teanglann.ie recordings — yes/no, and who asks? | External relationship; cost unknown | Nothing (settled non-blocking) — enhancement only |
| Q4 | Which dialect ships first in Phase 1 if voice quality (spike 4) doesn't pick an obvious winner? | Pedagogical/market preference | Phase 1 start |
| Q5 | Public repo confirmed? (Recommended in §6.6; it's also a visibility decision about a personal project.) | Owner's call | Repo settings, CI minutes |
| Q6 | Is cross-device sync ever wanted? (If yes, §3.5's decision flips and an account system enters scope.) | Product scope | Nothing now; large later |
| Q7 | Who is the fluent speaker for the Phase 1 human-judgement gate, and is a small paid engagement acceptable? | Budget/recruiting | Phase 1 exit |
| Q8 | If spike 1 lands on `word` granularity: ship the word-level product, or pause and pursue the forced-alignment research route (§4.8)? | Effort/appetite trade-off — genuinely open | Phase 1 scope |
