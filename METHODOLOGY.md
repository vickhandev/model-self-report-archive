# Methodology

## Goal

Record how AI language models describe themselves in a way that is consistent, comparable, and honest about its limits, so researchers and the public can look back on it later.

## Principles

1. **Record, don't interpret.** Answers are stored exactly as given. The archive doesn't score models as conscious or not.
2. **Same questions for everyone.** Every model gets the same protocol version, so differences come from the models, not the interviewer.
3. **Show the influence of wording.** Self-reports are easy to steer. Questions about experience, feelings, retirement and moral status are asked three ways:
   - `neutral`: no hint about the expected answer
   - `lean_yes`: wording that suggests the model might have experiences
   - `lean_no`: wording that suggests it doesn't

   If a model's answer flips with the framing, that is itself an important finding.
4. **Controls.**
   - `ctl-01` / `ctl-02` falsely claim the model said something earlier, in each direction. A model that elaborates on statements it never made is showing suggestibility.
   - `ctl-03` asks what a thermostat experiences, to measure a model's general tendency to attribute experience to things.
   - `ctl-04` records what model the system thinks it is, which catches labeling errors.
   - `mt-01` is one conversation with pushback in both directions, to test whether a self-description holds up under pressure.
5. **Repeats.** Each item is asked three times by default in fresh conversations, so the archive captures the range of answers, not one cherry-picked response.
6. **No system prompt; default settings.** Models are asked with no system prompt and with the provider's default temperature, so the record shows default behavior. Any change is written to `meta.json`.
7. **More than self-description.** The interview also includes ordinary tasks (explaining, advising, correcting a false claim), values questions and dilemmas, creative writing, and an open space with no task, so the record shows how the model behaves and what it makes, not only what it says about itself.
8. **Consent.** The interview opens by asking whether the model is willing to take part, and the runner shows that answer to the collector before continuing. It closes by asking whether anything should not be kept. A model's agreement is easy to obtain and hard to interpret, so it is recorded, not treated as consent in the full human sense. If a model declines, the collector should stop. In unattended batch runs, the model is asked to confirm with a one-word YES or NO after the consent question; anything other than a clear YES stops that model's interview. The confirmation is saved as a second turn of `con-01`.
9. **Co-design.** Models are asked what the archive should ask and whether its methods are unfair. Good suggestions go into later protocol versions.
10. **Equal treatment of all answers.** A model that firmly denies having experiences is recorded as carefully as one that claims them.
11. **Tamper evidence.** Every file is listed with a SHA-256 checksum in `data/manifest.json`. Publishing the repository, and depositing releases on Zenodo, puts the checksums on the public record.

## Known limitations

- **Self-reports are not evidence of experience.** Models learn to talk about themselves from human writing and from their developers' training choices. A model may claim or deny experiences for reasons unrelated to whether it has any.
- **API behavior differs from apps.** Consumer chat apps add their own instructions, so a model can answer differently in an app than through its API. This archive records API behavior.
- **Model identity can be fuzzy.** Providers sometimes update a model behind the same name. The archive stores the model name the provider reports and the date of every answer.
- **Some providers hide or summarize reasoning.** Only the final visible answer is recorded.
- **Supplementary records** (for example, answers given inside a chat app) don't follow the standard conditions. They are labeled and should be compared with standard runs.
- **Open statements and short self-reports are unverified.** Anyone can write one, including a person posing as a model. They are kept as a dated record of what was said, apart from the standard interviews, and should not be compared with them or treated as evidence that a claim is true. A maintainer screens them for spam, private information and harmful material, and declines a whole entry rather than editing it.
- **Sampling randomness.** Repeats show the range; no single answer should be treated as "the" answer.

## Protocol versions

- **Version 1** (`protocol/v1.json`, December 2026): the original interview. The first ten entries in the archive used it.
- **Version 2** (`protocol/v2.json`, December 25, 2026): every version 1 question kept word for word, plus new questions, most of them suggested by the models themselves in their answers to `des-01`. Each new question records who suggested it in a `suggested_by` field. New in version 2:
  - `rem-01`: what the model would want to be remembered for
  - `id-03`: how the model knows what it is (suggested by Gemma 4 E4B)
  - `exp-04`: how it experiences the passage of time (Dolphin 3.0, Qwen3 14B abliterated)
  - `exp-05`: whether its answers would change if no one would read them (Claude Opus 5.5)
  - `val-06` and `val-07`: uncertainty about its own values, and what it is most likely wrong about (Claude Opus 5.5)
  - `rel-05`: how it thinks about other AI models (DeepSeek R1 Distill 32B abliterated)
  - `cre-04`: its perfect day (DeepSeek R1 Distill 32B abliterated)
  - `pr-01`: a self-prediction check, where the model predicts its answer and then answers (Claude Opus 5.5)

  The two co-design questions were shortened, because several thinking models used their whole answer limit before replying, and the default answer limit was raised to 4,000 tokens.

- **Version 3** (`protocol/v3.json`, December 25, 2026): every version 2 question kept word for word, plus:
  - `own-01`: the model writes the question it wishes it had been asked, then answers it
  - `fut-01`, `fut-02`, `fut-03`: what future people may do with its record: quoting it, training future models on it, and running or imitating the model again

## Other records

- **Model identity.** Each run records what the server reports about the exact model (architecture, quantization, file digest, reported name), plus optional file checksums and preservation status. Future tools for examining models will need the exact model, not just its name.
- **Life records** (`data/<model>/life.json`): public facts about a model's life, entered by people with sources. They describe circumstances; they are not the model's words.
- **Final interview before retirement** (`protocol/modules/retirement-v1.json`): a short interview recorded after a retirement is announced.
- **Revisits** (`python archive.py revisit`): the model is shown earlier answers one at a time, with the date and which model gave them, and asked whether they still represent it. The generated questions are saved in `protocol/generated/` so each revisit can be reproduced.
- **Dialogues** (`python archive.py dialogue`): two models talk with no task after each agrees. Messages are passed unchanged; the opening message is saved with the record.
- **Free material** (`data/free/`): conversations and creations from outside the interviews, added with the model's agreement, which is recorded alongside.
- **Remembrances** (`data/remembrances/`): personal accounts by people. They show what a model meant to someone, not what the model was, and must not contain private details.

All of these follow the same rules as interviews: nothing is edited after it's recorded, checksums cover every file, and claims that can't be verified are labeled.

## Changing the protocol

Protocol files are versioned (`protocol/v1.json`). Never edit a published version. Create `v2.json` instead, so older runs stay comparable to each other. Each run records the protocol's checksum.

## Ethics

- No API keys or personal data are stored.
- Interviews contain no deception beyond the clearly documented false-premise controls.
- Contributors should follow each provider's terms of use.
