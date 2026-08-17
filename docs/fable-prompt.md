# Prompt for Fable — produce a build spec for an Irish (Gaeilge) pronunciation coach

You are writing a **technical specification** for a web application. Do not write application code.
Produce a spec a competent engineer could build from without needing to ask me questions that the
spec should have answered.

---

## 1. The product

A browser-based pronunciation trainer for learners of Irish (Gaeilge). The learner:

1. Picks a **dialect** — Ulster (Ulaidh), Connacht (Connachta), or Munster (An Mhumhain).
2. Sees a target word or phrase, and hears a native-dialect reference rendition.
3. Records themselves saying it into the microphone.
4. Gets an **accuracy score** plus **specific, actionable feedback on what to change**, aligned
   against the reference.

The learner is an adult English speaker (Hiberno-English) learning Irish, typically at A1–B1. The
product's job is to make them *audibly better*, not to entertain them. Every score must come with a
concrete next action.

**Primary success criterion for the spec:** a learner who can't hear the difference between a broad
and a slender consonant should, after using this, be able to hear it and produce it. If the design
doesn't plausibly achieve that, it has failed regardless of how polished the UI is.

---

## 2. Correct a flawed premise before you design

The original idea was "record the waveform and compare it to the reference waveform." **Raw waveform
comparison does not work for pronunciation assessment, and the spec must not do it.** Two perfect
renditions of the same word produce completely different waveforms — they differ in phase, gain,
fundamental frequency, vocal-tract length, speech rate, microphone response and room acoustics.
Waveform distance measures *speaker identity and recording conditions*, not *pronunciation quality*.

The waveform still belongs in the UI — as a visual anchor for record/trim/playback and for the
time-aligned A/B overlay. It is a **display artefact, not the scoring mechanism**. Make that
distinction explicit in the spec.

Scoring must happen in a perceptual feature space with explicit alignment. Section 5 sets out how.

---

## 3. Verified integration facts — use these, do not re-derive or invent

These were confirmed against the live service. Treat them as ground truth. Anything **not** listed
here is unknown and must be handled as a spike (Section 9), not guessed.

**Base URL:** `https://api.abair.ie/v4` — OpenAPI 3.0.3, spec at `GET /v4/docs/api/openapi`
(publicly readable without auth). ABAIR is the Irish speech technology project at the Phonetics &
Speech Laboratory, Trinity College Dublin.

**Auth:** `abair-api-key: <key>` header on every route. `POST /tokens` exchanges the long-lived key
for a short-lived session token (`tk_...`, `expiresIn` ~900s) explicitly intended to keep the master
key off client devices.

**Endpoints that matter here:**

| Endpoint | Contract |
| --- | --- |
| `POST /synthesis` | Body `{input: string, voice: string, speed?: number (default 1.0)}`. Query: `outputType=JSON\|HTML\|AUDIO`, `audioEncoding=WAV\|MP3`, **`timing=true`**. JSON response: `{audioContent (base64), normalised_text, phonemes: string[], origins: string[], timing: object}`. `timing` is only returned when `timing=true`. |
| `GET /synthesis/voices` | `[{id, name, sex, province, location}]` — e.g. `{id: "nnc.piper", name: "neasa", province: "munster", location: "kerry"}`. This is the dialect catalogue. |
| `GET /synthesis/voices/{voice_id}` | Single voice metadata. |
| `POST /recognition/batch` | `multipart/form-data` with `file` (any ffmpeg-decodable format: wav, mp3, webm, ogg, m4a) and `captpunct: boolean`. Returns `{text, captpunct_applied}`. GPU-backed. |
| `GET /recognition/streaming` | WebSocket at `wss://api.abair.ie/v4/recognition/streaming`. Auth via header on the upgrade. **Billed at 32 tokens/second of connected time, in 15-second increments.** |
| `GET /apikey/status` | `{type: basic\|education\|lab\|enterprise, status, is_expired, tokens_spent_today, daily_cap, expires_at}`. |

**Errors:** `401` invalid/missing key, `422` malformed request, `429` rate limit / quota exhausted.

**CORS (verified by preflight):** ABAIR returns `access-control-allow-origin: *` and its
`access-control-allow-headers` list includes `abair-api-key`. **A browser can therefore call the API
directly**, which is what makes the split architecture in Section 7 possible. Do not assume a proxy
is required for CORS reasons; it is required for quota and secret reasons only.

**Four consequences you must design around:**

- **`timing=true` is the linchpin.** It yields the reference phoneme sequence *with time boundaries*,
  which is what makes per-phoneme scoring possible instead of a single opaque similarity number.
  Architect the whole pipeline around it. Note that the OpenAPI schema types `timing` only as a bare
  `object` with no properties — **its exact shape is unverified and is spike #1.**
- **The daily token cap is on the key, not the user.** Every learner draws from one shared budget,
  so uncached synthesis is the binding constraint on how many people can use the product at all.
- **The streaming ASR endpoint bills for connected time** (32 tokens/sec, 15-second increments). It
  must not be the default path; batch recognition on a finished recording is.
- **The API key must never reach the browser.** `POST /tokens` exists precisely for this.

**Do not hardcode voice IDs or dialect mappings.** Fetch `/synthesis/voices` at runtime and derive
the dialect picker from `province`/`location`. (The example data in the published spec pairs the
voice `neasa` with `munster`/`kerry`, which contradicts ABAIR's public materials — good evidence
that the example values are unreliable and only the live endpoint should be trusted.)

---

## 4. Irish-specific phonetics the design must handle

This is what separates a pronunciation *teacher* from a similarity meter. The spec must show how
each of these is targeted, scored and explained.

**The broad/slender distinction is the single most important thing.** Nearly every Irish consonant
comes in a velarised (broad, `Cˠ`) and a palatalised (slender, `Cʲ`) pair, and the contrast is
phonemic. English has no equivalent, so learners systematically neutralise it. The orthography
signals it via *caol le caol, leathan le leathan* — a slender consonant is flanked by `i`/`e`, a
broad one by `a`/`o`/`u`. Any tool that doesn't drill this is not teaching Irish. Minimal pairs are
the core exercise type.

Also required:

- **Dental vs alveolar stops.** Irish broad `/t̪ˠ d̪ˠ/` are dental; English `/t d/` are alveolar.
  Learners transfer the English articulation by default.
- **Slender `t`/`d` affrication.** Realised as `[tʃ]`/`[dʒ]` in much of Ulster and elsewhere —
  `tír` sounds close to English "cheer". Dialect-dependent.
- **Velar and palatal fricatives.** `ch` = `/x/` (broad) or `/ç/` (slender); `gh`/`dh` = `/ɣ/` or
  `/j/`. English speakers substitute `/k/`, `/h/` or nothing.
- **Vowel length is phonemic.** The *síneadh fada* is not decoration: `Seán`/`sean`, `féar`/`fear`,
  `cáis`/`cas`. Duration must be scored, not just spectral shape.
- **Svarabhakti (epenthetic vowel).** `bolg` → `[ˈbˠɔlˠəɡ]`, `gorm` → `[ˈɡɔɾˠəmˠ]`, `ainm` →
  `[ˈanʲəmʲ]`. Learners omit it; the tool should surface it as an insertion the reference has and
  the learner doesn't.
- **Stress placement is dialect-conditioned and this is a correctness trap.** Connacht and Ulster
  stress the initial syllable. Munster shifts stress to a long vowel or heavy syllable later in the
  word (`cailín` → Munster `ca-LÍN`). Ulster tends to shorten long vowels in unstressed syllables.
  **The same utterance can be correct in one dialect and wrong in another** — stress scoring must
  branch on the selected dialect, or the tool will confidently teach errors.
- **Initial mutations.** *Séimhiú* (lenition) and *urú* (eclipsis) change the word-initial consonant
  based on grammatical context, so the target phoneme sequence is not recoverable from the letters
  alone. Lesson content must store the intended surface form.
- **Schwa reduction** in unstressed syllables; **`/rˠ/` vs `/ɾʲ/`**.

**Hard rule: the selected dialect conditions everything** — reference audio, target phonemes, stress
model, scoring, and explanatory copy. Never mark a learner wrong for a realisation that is correct
in the dialect they chose. Never mix dialects within an exercise. Always display the provenance of
the reference audio (voice name, province, location).

---

## 5. The scoring pipeline — specify the actual algorithm

### 5.0 Reference audio has two distinct roles — this is a settled decision

Do not let one audio asset serve both purposes. The spec must model them separately:

| Role | Hard requirement | Source |
| --- | --- | --- |
| **Scoring target** — what the learner is measured against | Must carry phoneme-level alignment | ABAIR TTS with `timing=true` |
| **Listening model** — what the learner imitates | Must sound authentically human | Native recording where licensed; TTS as fallback |

The reasoning, which the spec should restate so nobody re-litigates it later: native-speaker audio is
pedagogically superior — neural TTS smooths over exactly the fine detail that matters here
(svarabhakti, affrication of slender `t`/`d`, dental place of articulation), and there is a real risk
of teaching learners to imitate synthesis artefacts. **But native recordings carry no phoneme
alignment.** Bare audio files cannot anchor per-phoneme scoring, and substituting them would mean
building a forced aligner for Irish — a research project, not a feature. (Whether a usable Irish
acoustic model exists in the Montreal Forced Aligner zoo is unverified; do not plan on it.) TTS also
renders arbitrary text, whereas a dictionary corpus covers only its headwords, mostly single words —
so a native-only design would let the corpus dictate the curriculum.

Two consequences for the design:

- **The reference source must be swappable per lesson item.** Model an optional native-audio
  reference on every item from day one, and simply leave it unpopulated at first. This makes the
  licensing question **non-blocking**: ship V0 with TTS in both roles and upgrade the listening model
  per-word as rights are obtained.
- **Be explicit in the UI about which is which.** When the learner hears a human and is scored
  against a synthetic rendition, say so.

Candidate native sources (rights unresolved — see spike #8): `teanglann.ie` carries per-word
recordings by native speakers in all three dialects. **Do not scrape it** — it is Foras na Gaeilge
material and the terms almost certainly forbid it. Ask.

### 5.1 The algorithm

Write this as a real algorithm with named parameters, not a paragraph of intent. At minimum:

**Signal conditioning.** Capture at a known sample rate (resample to 16 kHz mono to match the
reference), DC-offset removal, peak/RMS normalisation, energy-based VAD to trim leading and trailing
silence. Reject and re-prompt on clipping, excessive noise, or no detected speech — never score
garbage input and dress it up as a percentage.

**Feature extraction.** Log-mel filterbank (≈40–80 bands) or 13 MFCCs plus Δ and ΔΔ; 25 ms window,
10 ms hop. Apply **cepstral mean and variance normalisation** — this is what removes the channel,
microphone and speaker-timbre differences that make raw waveform comparison useless.

**Alignment.** DTW between learner and reference feature sequences, with a Sakoe–Chiba band to
bound pathological warps. The warping path is used **twice**: its mean local distance gives the
segmental score, and its *slope deviation from the diagonal* gives the timing/rhythm score.

**Per-phoneme scoring — the core mechanism.** Take the reference phoneme boundaries from ABAIR's
`timing` payload, project each boundary through the DTW warping path onto the learner's timeline,
and score each resulting segment independently. This yields a per-phoneme distance vector, which is
what makes feedback specific ("your slender `t` in *tír* is being produced as an English alveolar
`t`") rather than vague ("78%").

**Prosody.** Extract F0 with YIN/pYIN or autocorrelation. **Convert to semitones relative to the
speaker's own median before comparing** — never compare absolute Hz, or you score gender and voice
pitch rather than intonation. Compare z-scored contour shape over the DTW path. Use the energy
contour plus segment durations for stress placement, evaluated against the dialect-appropriate
stress model.

**Independent intelligibility check.** Optionally send the recording to `POST /recognition/batch`.
If the ASR returns the target text, that is genuine evidence of intelligibility that DTW cannot
provide. If it returns something else, **the substitution is itself the diagnosis** — what the
recogniser heard instead usually names the error. Treat this as corroborating signal, not the
primary score, and account for the fact that ASR is likely tuned for connected speech rather than
isolated words. Specify how the two signals are combined and what happens when they disagree.

**Calibration — do not skip this.** A raw DTW distance is not a percentage and mapping it to one
naively produces numbers that are meaningless and unstable between sessions, which destroys progress
tracking. Specify a concrete calibration procedure. A workable approach: synthesise the same target
at several `speed` values and across multiple voices to establish a "same utterance" distance
distribution (the ceiling), compute distances against unrelated utterances of similar length (the
floor), and percentile-map into 0–100. State the method, state its limits, and require the mapping
to be versioned so historical scores remain comparable.

**Honesty constraints on the score.** Report bands or integers, never false precision like `97.3%`.
Attach a confidence indicator, and lower it for very short utterances, noisy input, or low ASR
agreement. State plainly in the spec — and surface in the UI — that the reference is a *synthetic*
rendition of one voice in one dialect, so the score measures similarity to that reference, not
absolute correctness. There are many correct ways to say an Irish word.

---

## 6. Feedback and UX

Specify the feedback model in detail; this is where the product lives or dies.

- **One headline score** (0–100, with confidence), decomposed into four sub-scores: *phoneme
  accuracy*, *vowel length/duration*, *rhythm and timing*, *intonation and stress*.
- **Per-phoneme heatmap rendered over the orthography**, so the learner sees which *letters* were
  wrong, not which IPA symbols. This requires mapping phonemes back to grapheme spans — ABAIR's
  `origins` array appears to be exactly this mapping; verify it (spike #2) and specify a fallback.
- **One targeted diagnosis at a time.** Take the worst-scoring phoneme and produce a card with: what
  you produced vs what's wanted, a plain-English articulatory instruction ("the tip of your tongue
  should touch the back of your upper teeth, not the ridge behind them"), a minimal-pair drill, a
  slowed reference (use the `speed` parameter, e.g. 0.7), and an isolated loop of that segment in
  both recordings. Do not dump ten corrections on someone at once.
- **Time-aligned A/B overlay** — waveform, spectrogram and pitch contour, learner against reference,
  warped onto a common timeline by the DTW path so the comparison is visually meaningful. This is
  the legitimate use of waveform display.
- **Progress tracking on phonemes, not words.** Persist per-phoneme error rates over time, surface
  the learner's persistent weak contrasts, and schedule spaced-repetition drills against the
  *contrast* (e.g. broad vs slender `t`), pulling in new words that exercise it.

**Explicitly forbid these anti-patterns in the spec:**

- A bare number with no explanation, or gamified celebration with no diagnostic content.
- Fake precision, or a score that moves between sessions because calibration drifted.
- Penalising legitimate dialect variation, natural speech-rate differences, or voice pitch/gender.
- Treating one TTS rendition as the only correct pronunciation.
- Colour-only encoding of the phoneme heatmap.

---

## 7. Architecture — settled decisions

Stack: TypeScript; single-package repo; SPA served by a Cloudflare Worker configured wrangler-direct
(`main: worker/index.ts` + `assets` binding, `wrangler.jsonc`); pnpm 11 with `pnpm-workspace.yaml`
carrying the supply-chain settings (`minimumReleaseAge`, `blockExoticSubdeps`, an explicit
`onlyBuiltDependencies` allowlist); Node 22+; environment chosen at deploy time (`--env develop`),
never baked into the build.

**This is a personal project on a personal GitHub account and a personal Cloudflare account.** It is
not part of any organisation. Section 11 sets out what that rules out — respect it.

**The two API paths are split deliberately. Specify both:**

- **Synthesis → through the Worker, cached in R2.** Key the cache on a content hash of
  `(text, voice, speed, timing)`. The daily token cap is on the key and shared across all users, and
  a given reference rendition is byte-identical forever, so each one should be synthesised **once in
  the product's lifetime**, not once per learner. Put a browser cache in front. This is not premature
  optimisation; without it the quota, not the code, decides how many people can use the product.
- **ASR → browser direct to ABAIR**, authenticated with a short-lived `tk_` session token minted by
  the Worker via `POST /tokens`. The payload is unique per attempt so there is nothing to cache, and
  going direct means **the learner's recording never touches your infrastructure at all** — a better
  privacy position and less bandwidth. This is only possible because ABAIR sends
  `access-control-allow-origin: *` (Section 3).

The `abair-api-key` lives in a Worker secret and is used only for Worker-side synthesis calls and
token minting.

**Worker CPU budget.** The Cloudflare free plan allows ~10 ms CPU per request. Do not base64-decode
`audioContent` in the Worker just to store binary in R2 — for a few hundred KB of WAV that risks the
limit for no benefit. **Store ABAIR's JSON response verbatim** (audio and `timing` arrive together in
one call) and let the browser do the base64 decode. The Worker then only streams bytes, which keeps
it comfortably inside the free tier.

**DSP runs in the browser** — Web Audio + `AudioWorklet`, MFCC and DTW in WASM. Two reasons: the
learner's audio never leaves the device on the scoring path, which makes the GDPR position far
simpler; and round-trip latency stays inside the 2-second budget.

**State the trigger for revisiting that.** Workers is the right platform *because* the heavy compute
is client-side — the Worker only holds a secret, caches blobs and serves static assets. If the Phase
0 spike shows browser DSP is unworkable and feature extraction must move server-side, **Workers
becomes the wrong platform** (CPU limits, WASM-only, no ffmpeg) and the answer is a container, not a
bigger Worker. Name this trigger in the risks section so it is caught early rather than discovered
late.

**Quota awareness.** Poll `GET /apikey/status`, degrade gracefully as `tokens_spent_today` approaches
`daily_cap`, and handle `429` without losing the learner's recording.

---

## 8. Non-functional requirements

- **Privacy.** Microphone recordings of an identifiable person are sensitive, and the users are
  likely EU/Irish (GDPR). Default to local processing; upload only when a feature genuinely requires
  it (ASR); obtain explicit consent; retain nothing by default; make any recording storage opt-in
  with a working delete. Document what leaves the device and where it goes.
- **Latency.** Under ~2 seconds from end-of-recording to feedback for a single-word drill. State the
  budget per pipeline stage.
- **Browser support.** `getUserMedia` + `AudioWorklet`. Call out the real gotchas: `AudioContext`
  requires a user gesture and is aggressively suspended on iOS; `MediaRecorder` codec support
  differs (Safari does not do webm/opus), so either feature-detect or capture raw PCM via an
  `AudioWorklet`; device sample rates vary (44.1 vs 48 kHz) so resampling is mandatory, not optional.
- **Accessibility.** Usable without a microphone (listening mode). Keyboard-operable. Text
  alternatives for every audio and visual cue. Never colour alone. Respect
  `prefers-reduced-motion`. Interface language toggle: English and Gaeilge.
- **Terms of use.** ABAIR is a publicly funded TCD research project. Its terms, attribution
  requirements and any restriction on commercial or high-volume use must be established **before**
  build, not after. Flag this as a blocking question.

---

## 9. Unknowns — spike these, do not assume

Include a spike list with, for each: the question, how to answer it, and what changes in the design
depending on the answer.

**Spike 0 — the critical path, and it has lead time.** Every endpoint including
`GET /synthesis/voices` returns `401` without a key, so **none of the spikes below can start until an
ABAIR API key is in hand.** The tier enum (`basic`/`education`/`lab`/`enterprise`) implies manual
approval by the TCD lab. Request the key before anything else, and in the same message ask the two
questions that could change the design: (a) do the terms permit a non-commercial learning tool like
this, and (b) do they have *aligned* native-speaker corpora available for educational use — because
if they do, the scoring reference improves and spike #8 disappears.

1. **The exact shape of the `timing` payload** from `POST /synthesis?timing=true`. Untyped in the
   published OpenAPI schema. Are boundaries in seconds or samples? Phoneme-level, word-level, or
   both? **The entire per-phoneme scoring design depends on this** — spike it first, and specify the
   degraded fallback (whole-utterance DTW plus forced alignment of your own) if it turns out to be
   unusable.
2. **What `origins` contains.** Presumed phoneme→source-text mapping, needed for the grapheme
   heatmap.
3. **Which phoneme alphabet ABAIR emits** (IPA, X-SAMPA, or an in-house set). Required to build the
   phoneme→pedagogy mapping in Section 4.
4. **The real voice catalogue** — how many voices per province, and whether all three dialects have
   comparable coverage and quality.
5. **Token cost per call** and the `daily_cap` for the key tier available to us. Drives caching
   strategy and whether streaming ASR is viable at all.
6. **ASR behaviour on short, isolated words** and on non-native accented speech.
7. **Terms of use, attribution, rate limits, commercial restrictions.**
8. **Whether a licensed native-speaker recording corpus is available** for the *listening model* role
   defined in Section 5.0. Per that decision this is **non-blocking** — V0 ships with TTS in both
   roles — so treat it as an enhancement spike, not a dependency. Ask ABAIR first (spike 0b); ask
   Foras na Gaeilge about `teanglann.ie` second. Do not scrape.

---

## 10. What to produce

A single markdown specification with:

1. Problem statement, target learner, and **explicit non-goals**.
2. The verified API contract (Section 3), separated cleanly from assumptions.
3. Domain and data model — lesson content, phoneme inventory, attempt records, progress state.
4. The scoring pipeline, written as a concrete algorithm with named parameters and a stated
   calibration method.
5. Feedback and UX specification, including wireframe descriptions for each screen.
6. Architecture: component diagram, request sequence for the record→score→feedback path, caching
   and secret handling.
7. Non-functional requirements with measurable targets.
8. Risks and mitigations, plus a candid "what we don't know" section.
9. **Phased delivery.** Phase 0 is a walking skeleton that attacks the riskiest assumption first:
   one word, one dialect, real ABAIR `timing` data, real per-phoneme scoring, real feedback — enough
   to answer *"does this actually tell a learner something useful?"* before any lesson infrastructure
   is built. Then phases for content, dialects, progress tracking. Every phase gets testable
   acceptance criteria.
10. Open questions that need a human decision, listed separately at the end.

**Rules:**

- Do not invent API details beyond Section 3. Anything else is an assumption and must be labelled.
- Mark every assumption inline as **ASSUMPTION** with its blast radius if wrong.
- Simplest design that fully solves the problem. No speculative abstraction, no configurability
  nobody asked for.
- Do not hand-wave the scoring maths. If you cannot specify it concretely, say so and describe the
  spike that would let you.
- Where there are two reasonable approaches, present both with a recommendation and the trade-off —
  do not silently pick one.
- Prefer testability: state how each claim about accuracy would be validated, and be explicit that
  the system needs evaluation against human judgements before its scores can be trusted.

---

## 11. Repository and delivery context — personal account, not an organisation

This ships to a **personal GitHub account (`cckelly`) and a personal Cloudflare account**. Several
conventions that would apply to an organisation repo are unavailable or actively harmful here. The
spec must reflect the following, and must not reintroduce org machinery.

**Not available — do not specify these:**

- **No `lifecycle` or `stack` custom property, and no lifecycle tag of any kind.** GitHub custom
  properties are an organisation-level feature; personal repos cannot carry them. Anything gated on
  them (org rulesets, core-repo enforcement) simply does not exist here.
- **No org-level rulesets.** Nothing is applied automatically. Whatever protection the repo has must
  be configured on the repo itself.
- **No shared reusable CI workflow.** The org's `ci-node.yml` lives in a **private** repo, and GitHub
  only permits a private repository's reusable workflow to be called from repos inside the same
  organisation. A `cckelly/*` repo calling it will fail. **CI must be a single self-contained
  workflow committed to this repo.**
- **No `@centaurian-ai/*` packages, therefore no `.npmrc` `_authToken` line, no `registry-url`/
  `scope` on `setup-node`, and no `PACKAGES_READ_TOKEN` secret.** That org secret does not exist on a
  personal account and this project consumes no private packages. Including any of it is dead
  configuration that will fail confusingly.

**Specify CI as one self-contained workflow** preserving the substance of the org gate:

- Node 22 (pnpm 11 requires `node:sqlite`, which needs ≥22.13) and the `packageManager` pnpm pin.
- Conventional-Commit PR title check, and a secret scan using the **open-source gitleaks CLI**
  downloaded in the job — *not* `gitleaks-action`, which requires a paid licence for organisations.
  On a personal account the CLI approach is free and needs no licence key.
- The five script gates: `format:check`, `lint`, `typecheck`, `test`, `build`.
- **Collapse them into one job**, not five. The org version runs five parallel jobs each doing its
  own `pnpm install`; at personal scale that is wasteful, and on a private repo it burns the 2,000
  free Actions minutes/month. One job running `pnpm run check` is the right equivalent here.

**Recommend the repository be public.** Rationale to state in the spec: public repos get unlimited
free Actions minutes and free rulesets regardless of account plan, whereas a private repo on the
free plan gets neither. There is nothing to protect — the ABAIR key lives in a Worker secret and a
GitHub Actions secret, never in the tree, and gitleaks enforces that. If it must be private instead,
note that branch protection requires GitHub Pro.

**Branch protection: do not require pull-request approvals.** GitHub forbids approving your own pull
request, so a one-approval rule on a solo repository is a **deadlock** — you could never merge your
own work without an admin bypass. Require status checks and linear history; drop the approval
requirement. This is the single most important divergence from the org ruleset.

**Keep GitFlow (`develop` default, PRs into `develop`, releases `develop → main`).** Not out of
ceremony, but because the existing tooling — `git-branch`, `git-commit`, `git-push`, `develop-pr`,
`cleanup-branches`, `prepare-release`, `finalize-release` — is built around it and all of it works
unchanged on a personal repo. `develop-pr` will find no `lifecycle` property and degrade gracefully
to skipping its core-repo test gate; that is expected, not a fault.

**Repo creation:** do not use the `create-prototype-repo` skill. It hardcodes
`OWNER = "Centaurian-AI"` and would create the repo in the organisation. Create it directly under
the personal account. Scaffolding files may still be copied by hand from the org templates —
`.editorconfig`, `.gitattributes`, `.gitignore`, `.prettierignore`, `.prettierrc` are generic — but
**strip anything org-coupled** before committing. `audit-repo` and `onboard-core-repo` do not apply
and will report meaningless drift; `enroll-sauron` requires a core org repo and is out of scope.

**Cloudflare:** deploy to the personal account. Keep `account_id` out of the committed
`wrangler.jsonc` in favour of `CLOUDFLARE_ACCOUNT_ID`. Confirm the Workers free tier (100k
requests/day) and R2 free tier are sufficient for the caching design in Section 7, and state what
happens when they are not. Remember that the develop deploy must pass `--env develop` explicitly.
