# DEVLOG

A running log of research, decisions, and development for **SpectroGame** — a phonetics training game built on top of the [Sadda](https://github.com/sadda-speech/sadda) engine.

Newest entries at the top. Each entry is dated `YYYY-MM-DD` and tagged with a short topic. This file is the project's design-decision log and change record; new decisions append a new entry rather than editing older ones.

---

## 2026-05-22 — Project framing: audience, architecture, front-end stack, extensibility

Goal: lock in the high-level shape of the project so subsequent slices have a stable reference point.

### What SpectroGame is

A phonetics training tool organized as a suite of subgames, each targeting a specific skill in articulatory, acoustic, or perceptual phonetics. The umbrella project is currently named "SpectroGame" (working title from the directory name) — the eventual product name is open; "Spectro-" reads narrower than the actual scope, and "SpectroGames" (plural) has been used informally.

### Audience

Phonetics students from introductory level through working professionals (linguists, SLPs, forensic phoneticians). Some subgames are intended to span the full range; others anchor at specific levels. This range has design consequences:

- **Stimulus difficulty must scale, not just task difficulty.** Same subgame uses citation-form clean speech for intro; connected speech, noisy field recordings, unfamiliar languages, and disordered speech for professionals.
- **Crosslinguistic stimulus coverage is a first-class concern** — Hindi laryngeal contrasts, Mandarin tone sandhi, clicks, pharyngealization, etc.
- **Narrow vs broad transcription** is a mode toggle on shared subgames, not a separate game.
- **Pro-relevant features** (speeded narrow transcription, difficult spectrograms like glides / nasalized vowels / creak / breathy voice, forensic speaker comparison, connected-speech phenomena, disordered speech) are considered from the start, not deferred as "advanced mode" afterthoughts.

### Relationship to Sadda

SpectroGame depends on the Sadda engine. The split:

- **Sadda engine** owns all general phonetics primitives: DSP (spectrogram, formants, pitch, MFCC, intensity), audio I/O, corpus model (Project / Bundle / Session / Tier / Interval / Point / Reference / DerivedSignal), and any future primitives that a researcher unrelated to games would also want — notably articulatory/vocal-tract synthesis, source-filter synthesis, and programmatic stimulus-continuum generation. These are missing from Sadda today but are general phonetics primitives, not game-specific.
- **SpectroGame** owns game-specific concerns: scoring, progression, spaced repetition over phonetic features, exercise definitions, UI/UX, audience-tiered difficulty curves, and the authoring/extensibility layer (see below).

Rule of thumb: **if it's useful to a researcher with no interest in games, it belongs upstream in Sadda. Otherwise it stays in SpectroGame.**

**Pre-alpha coupling risk:** Sadda is in active Phase 1 development. Depending on a moving target will cause breakage. Mitigation: pin to specific Sadda versions, batch upgrades, and run game-driven feature requests through Sadda's roadmap rather than around it. Revisit as Sadda approaches v1.

**Feature request flow (initial sketch — to be refined):**
- A SpectroGame need that fits Sadda's scope is filed as a Sadda issue, prioritized alongside Sadda's other work.
- SpectroGame work that's blocked on a Sadda primitive either waits, stubs against a planned API, or implements a temporary in-tree shim flagged for removal once Sadda lands the real thing.
- Game-specific primitives never go upstream.

### Front-end stack

**Decision: Rust, with egui + wgpu, matching Sadda's planned desktop app stack.**

Trade-offs considered:
- *Python on Sadda's PyO3 bindings* — fastest prototyping, but bad for real-time subgames (tube synth, low-latency categorical-perception trials) and awkward to distribute as an end-user app.
- *Rust + egui/wgpu* (chosen) — real-time-capable, single-binary distribution on all desktop platforms, rendering and UI primitives transfer with Sadda's `app` crate. Higher dev cost than Python.
- *Web / WASM* — best reach, plausible eventual target since Sadda's core is Rust, but UniFFI is mobile-only and a wasm path is net-new bring-up work. Deferred; not a now-question.

### Extensibility (community-authored content)

**Commitment: phoneticians should be able to author their own challenges/games with their own stimuli, and where appropriate, contribute them back to the project for others. This is a first-class design goal, not an afterthought.**

Tentative tiering (proposal — to be refined in a future entry):

- **Tier 1 — Custom stimuli for built-in game types.** An instructor drops in a directory of audio + annotations (a Sadda project, or a compatible manifest) plus an exercise manifest specifying which built-in game type consumes them. Most realistic short-term target; lowest barrier to authorship.
- **Tier 2 — Custom exercises with parameters.** Authors define, e.g., a VOT continuum with specific step sizes, masking conditions, target/distractor distributions, scoring rubrics. Manifest format extends Tier 1.
- **Tier 3 — Custom game types.** Authorable subgame logic, not just stimulus content. Hardest; likely needs a scripting interface — Sadda's `script-engine` crate may be the right shared layer here, which is another argument for keeping the front-end on Sadda's Rust stack. Far future.

Open extensibility design questions:
- Manifest format — TOML vs YAML vs JSON? Sadda's conventions should set the default once they're established.
- Stimulus packaging — single-directory layout vs archive (`.zip` / a custom extension)? How are existing Sadda projects referenced from exercise manifests vs being self-contained?
- Contribution path — monorepo of contributed packs vs an index repo pointing at external packs vs a registry? Quality gating mechanism (review, automated checks, community ratings)?
- Versioning — how do exercise manifests pin to the engine and game API versions they were written against?

### Repository home

SpectroGame will live as its own repo under the [`sadda-speech`](https://github.com/sadda-speech) GitHub organization. Separate codebase, separate release cadence; shared engine dependency.

### Open questions (to be resolved in future entries)

- **Project naming.** "SpectroGame" reads narrower than scope; eventual product name TBD.
- **First subgame (the wedge into v0.1).** Spectrogram identification is the obvious anchor; tube synthesis is the most ambitious. Decision deferred to a future slicing entry.
- **Stimulus sourcing strategy.** Synthesized-only at first, or corpus-based from the start (which corpora, what licensing)?
- **Progress / mastery model.** Per-subgame scoring vs per-phonetic-feature mastery tracking. Latter is much more pedagogically powerful but needs a feature taxonomy locked in early.
- **Sadda upstreams required before v0.1.** At minimum some form of real-time audio playback and stimulus generation; exact list depends on the v0.1 wedge choice.

---

## 2026-05-21 — Initial subgame brainstorm

Goal: cast a wide net across phonetics training tasks before narrowing. Catalog is not a commitment — it's the option space the v0.1 wedge gets chosen from.

### Seed ideas

1. **Spectrogram reading** — identify acoustic phonetic features visually. Natural core anchor; built-in difficulty progression (vowels → manner → place → coarticulation → speaker effects); immediate visual feedback.
2. **Tube-based vocal tract synthesis** — manipulate area function to hit target sounds. Most ambitious of the three. Kelly-Lochbaum or area-function models are tractable in real time, but designing intuitive controls is the real game-design problem.
3. **Acoustic filter chain puzzle** — given input + output, infer filters applied. Has a search-space problem; constrain to a small palette of filter primitives (lowpass, notch, formant shift, …) so the inverse stays tractable. Becomes "match the EQ" rather than open-ended.

### Articulatory subgames

- **Articulator puzzle** — drag tongue / lips / velum / glottis to hit a target IPA symbol. Reveals feature geometry by construction.
- **IPA chart darts** — hear a sound, place it on the IPA chart. Adaptive narrowing toward confused features.
- **Coarticulation predictor** — given target + context (e.g. `/i_u/`), predict assimilation effects on tongue position or formants.
- **MRI / ultrasound match** — silent vocal-tract video clip, pick the utterance. Pro-level.
- **Airstream / phonation ID** — pulmonic egressive vs ejectives vs implosives vs clicks, by sound and by articulatory diagram.

### Acoustic subgames

- **Formant darts** — click F1 / F2 / F3 on a spectrogram, or place a vowel in F1×F2 space from audio alone.
- **VOT calipers** — measure voice onset time on a waveform. Cross-language stop contrasts (English /p/ ≠ Spanish /p/ ≠ Hindi /pʰ/ ≠ Hindi /b/).
- **Spectral slice quiz** — identify a sound from a single FFT frame. Forces attention to spectral shape vs dynamics.
- **Source–filter splitter** — separately adjust glottal source (F0, jitter, spectral tilt) and filter (formants) to match a target. Teaches the decomposition viscerally.
- **Build-a-sound** — additive / subtractive synthesis sandbox with a target waveform or spectrogram to match.

### Perception subgames

- **Categorical perception calibration** — play a /ba/–/pa/ or /r/–/l/ continuum, find the user's category boundary, then probe sensitivity near vs far from it. Doubles as a research-style demo.
- **Non-native contrast trainer** — minimal pairs from contrasts the user's L1 lacks (Hindi dental/retroflex, Mandarin tones, Korean three-way stops, Zulu clicks). Use high-variability multi-talker training — the evidence-based approach.
- **Sine-wave speech / noise-vocoded speech** — degraded-signal recognition; "pop-out" moments teach top-down processing.
- **McGurk lab** — mismatched audio + video, observe the illusion, then probe what features dominate.
- **Speech-in-noise** — word ID at varying SNRs; teaches masking and the role of redundancy.

### Cross-cutting / integrative

- **Allophone hunt** — hear many tokens of /t/ across positions (aspirated, flapped, glottalized, unreleased) — group them and articulate why each surfaces.
- **Sociophonetic ID** — regional vowel shifts (Northern Cities, Canadian Raising), identify the dialect.
- **Reverse engineering** — sound → predict spectrogram → predict articulation → check ground truth. Whole pipeline in one task.
- **Prosody puzzles** — mark stress / intonational phrase boundaries on real utterances.

### Audience-scaling notes

- **Natural scalers** (work across the full intro → pro range): spectrogram reading, formant darts, VOT calipers, ear-training discrimination, allophone hunt, categorical perception calibration. Same task, harder stimuli.
- **Level-anchored** (strongest at intro–intermediate; risk of boring pros): articulator puzzle, IPA chart darts, airstream ID. Mitigation: timed / speeded variants for higher levels.
- **Pro-leaning**: source–filter splitter, sociophonetic ID, forensic speaker comparison, difficult-spectrogram drills (glides, nasalized vowels, creak, breathy voice), connected-speech phenomena, disordered / clinical speech.

### Sandbox vs challenge structure

A **lab/sandbox + challenge** split works well: free-exploration sandboxes (tube synth, filter chain, build-a-sound) for intuition-building; targeted exercises for skill drill. Sandboxes can spawn challenges naturally. The extensibility tiering above (Tier 1 / 2 / 3) tracks this distinction — most authorable content will be challenges over built-in mechanics; sandboxes are harder to make extensible.
