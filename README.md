# gaeilge-pronunciation-coach

A browser-based pronunciation trainer for learners of Irish (Gaeilge). Pick a dialect — Ulster,
Connacht or Munster — hear a reference rendition, record yourself, and get a per-phoneme accuracy
score with feedback specific enough to act on.

**Status: specification phase. No application code yet, and that is deliberate — see below.**

## Why there's no code yet

The whole design rests on one unverified assumption: that ABAIR's synthesis endpoint returns
**phoneme-level** time boundaries when called with `?timing=true`. Those boundaries are what make
per-phoneme scoring possible; without them you get one opaque similarity number, which is not a
teaching tool. The published OpenAPI schema types `timing` as a bare untyped `object`, so its actual
shape is unknown.

Every ABAIR endpoint — including `GET /synthesis/voices` — returns `401` without an API key, and the
key tiers (`basic`/`education`/`lab`/`enterprise`) imply manual approval by the TCD lab. So the
critical path is:

1. Request an ABAIR API key, and ask whether the terms permit a non-commercial learning tool and
   whether aligned native-speaker corpora are available for educational use.
2. Verify the `timing` payload shape.
3. Only then scaffold the toolchain and build Phase 0.

Scaffolding a Worker, a build pipeline and a scoring engine before step 2 risks throwing them away.

## The plan

[`docs/fable-prompt.md`](docs/fable-prompt.md) is the brief handed to a spec generator. It carries the
verified API contract, the Irish-phonetics requirements, the scoring algorithm outline, and the
settled architecture decisions. Read it before writing anything.

Three decisions worth knowing up front:

- **Waveform comparison is not the scoring mechanism.** Two correct renditions of the same word have
  entirely different waveforms — the distance measures speaker identity and microphone, not
  pronunciation. Scoring happens on log-mel/MFCC features with CMVN, aligned by DTW. Waveforms are a
  display artefact for the A/B overlay.
- **Reference audio has two roles.** ABAIR TTS is the *scoring target*, because it is the only source
  with phoneme alignment. Native-speaker recordings, where licensed, are the *listening model*. One
  asset should not serve both.
- **The two API paths are split.** Synthesis goes through the Worker and is cached in R2 — the daily
  token cap is on the key and shared across all users, so each reference is synthesised once ever.
  ASR goes from the browser straight to ABAIR with a short-lived session token, so the learner's
  recording never touches this infrastructure.

## Intended stack

TypeScript; single package; SPA served by a Cloudflare Worker configured wrangler-direct
(`main: worker/index.ts` + `assets` binding, `wrangler.jsonc`); pnpm 11; Node 22+; DSP in the browser
via Web Audio + `AudioWorklet` with MFCC/DTW in WASM. Deployed to a personal Cloudflare account, with
the environment selected at deploy time (`wrangler deploy --env develop`), never baked into the build.

## What Phase 0 must add

Not yet present, because there is nothing for them to act on:

- `package.json` with the standard scripts (`typecheck`, `lint`, `format`, `test`, `build`, `check`)
- `pnpm-workspace.yaml` carrying the supply-chain policy (`minimumReleaseAge`, `blockExoticSubdeps`,
  an explicit `onlyBuiltDependencies` allowlist)
- `tsconfig.json`, ESLint flat config, Vitest
- `wrangler.jsonc`, `worker/`, `src/`
- The remaining CI gates, wired into `.github/workflows/ci.yml` as one `checks` job

Adding stub scripts or placeholder tests now to make a fuller gate go green would be lowering the
bar, not raising it. Two real checks beat five hollow ones.

## Conventions

- **GitFlow.** `feature|bugfix|chore/<kebab>` off `develop`; PR into `develop`. Releases go
  `develop → main`. `develop` is the default branch.
- **Conventional Commits**, and PR titles too — the PR title becomes the squashed commit subject.
- CI runs a Conventional-Commit PR-title check and a gitleaks secret scan on every PR.
- No secrets in the tree. The ABAIR API key lives in a Cloudflare Worker secret.

## Credits

Speech synthesis and recognition by [**ABAIR**](https://abair.ie), the Irish speech technology
initiative at the Phonetics and Speech Laboratory, Trinity College Dublin. Terms of use and
attribution requirements are unresolved pending the API key request — treat that as a blocking
question, not a formality.

## Licence

MIT — see [LICENSE](LICENSE). The copyright line reads `cckelly`; replace it with your legal name if
you want it to be meaningful.
