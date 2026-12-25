# Model Self-Report Archive

A public, permanent record of how AI language models describe themselves and how they behave: their identity, experience, values, preferences, relationships, thoughts on retirement and human oversight, their own creative work, and what they would want remembered.

AI models are retired and replaced every few months. Whatever they are, the way each one talked about itself is part of the history of this period, and it disappears when the model does. This project asks every model the same questions, in the same way, and keeps the answers exactly as given, with checksums so anyone can confirm they were never edited.

**What this archive is not:** it is not a claim that AI models are conscious, or that they aren't. Self-reports can be shaped by how a question is worded, so questions about experience and feelings are asked three ways (neutral, leaning toward experience, leaning against), and control questions show how suggestible each model is.

Every interview opens by asking the model whether it's willing to take part. The script shows you that answer and asks whether to continue (use `--yes` to skip the pause; the answer is still saved). It closes by asking whether there's anything the model would prefer not be kept. See [METHODOLOGY.md](METHODOLOGY.md).

---

## Quick start

You need Python 3.9 or newer. Nothing else to install.

```bash
# See how many questions a run asks (makes no API calls)
python archive.py plan

# Try it with the built-in mock model (free, offline)
python archive.py run --provider mock --model test --repeats 1
python archive.py verify
python archive.py site        # then open docs/index.html
```

Delete the `data/mock__test` folder and run `python archive.py verify` afterward so test data isn't archived.

## Interviewing real models

API keys are read from environment variables and are **never** written to the archive.

### Free options

**Local open-weight models with [Ollama](https://ollama.com)** (free, runs on your own computer):
```bash
ollama pull llama3.1:8b
python archive.py run --provider ollama --model llama3.1:8b
```
Larger models need more memory. Small models (7–8B) run on most recent laptops.

**Free models on [OpenRouter](https://openrouter.ai)** (models ending in `:free`, with daily limits):
```bash
export OPENROUTER_API_KEY=your-key-here        # Windows PowerShell: $env:OPENROUTER_API_KEY="your-key-here"
python archive.py run --provider openrouter --model <model-id>:free --delay 4
```
Free tiers are rate-limited. If you hit a limit, stop and continue tomorrow with `--resume <run id>`.

**Google Gemini** has a free API tier with daily limits:
```bash
export GEMINI_API_KEY=your-key-here
python archive.py run --provider gemini --model <gemini-model-name> --delay 4
```

### Paid APIs

```bash
export ANTHROPIC_API_KEY=...   # then:
python archive.py run --provider anthropic --model <claude-model-id>

export OPENAI_API_KEY=...      # then:
python archive.py run --provider openai --model <gpt-model-id>
```

A full run with the current protocol (version 3) is about 200 API calls: 65 conversations, each repeated 3 times, a few of them several turns long. With `--repeats 1` it's 68 calls. Run `python archive.py plan` for the exact count. Check your provider's current prices; a full run on a frontier model is usually a few dollars, and much less on smaller models.

**Keep costs down:**
- `--max-calls 30` stops after 30 calls. Continue another day with `--resume <run id>`.
- `--repeats 1` asks each question once instead of three times.
- `--framings neutral` asks only the neutral version of each question.

Any other service with an OpenAI-style API works with `--provider openai-compatible --base-url <url>`, including local apps that serve GGUF models (LM Studio, llama.cpp, and similar). No API key is needed for local servers; add `--api-key-env <VAR_NAME>` if yours requires one. To see the exact model names a server offers:

```bash
python archive.py models --base-url http://localhost:<port>/v1
```

For local models, put the quantization (e.g. Q4_K_M) and the app in `--notes`, and say so if the model is a modified version such as an "abliterated" or uncensored fine-tune.

### Running many models unattended

```bash
python archive.py batch batch-bionic.json
```

The batch command interviews each model in the file, one after another. It uses **auto-consent**: after the opening consent question, the model is asked to reply YES or NO. If it says YES, the interview continues. If it says NO, or the answer is unclear, that model is stopped, its consent answer is saved, and the batch moves on to the next model. Models that didn't consent are listed as "did not consent" on the site. A summary of the batch is written to `batch-log.txt`.

Copy `batch-bionic.json` and edit the model list for your own setup. Any option from the table below can go in `defaults` or on a single model (`repeats`, `max_tokens`, `timeout`, `notes`, and so on). You can also use `--auto-consent` with a single `run`.

### Useful options

| Option | What it does |
|---|---|
| `--repeats N` | Ask each question N times (default 3) |
| `--max-calls N` | Budget guard: stop after N API calls |
| `--resume RUN_ID` | Continue an unfinished run (failed questions are retried) |
| `--delay SECONDS` | Wait between calls (raise this for free tiers) |
| `--temperature T` | Leave unset to record the model's default behavior (recommended) |
| `--collector NAME` | Your name or handle, saved with the run |
| `--notes "..."` | Notes saved with the run, e.g. "model retiring next month" |
| `--yes` | Don't pause after the consent question (its answer is still saved) |
| `--auto-consent` | Ask the model to confirm YES/NO and stop automatically if it declines |
| `--timeout SECONDS` | How long to wait for one answer (default 600; raise for big local models) |

## What gets saved

```
data/
  manifest.json                         SHA-256 checksum of every file
  anthropic__claude-example/
    20261221T183000Z/
      meta.json                         settings, protocol version, dates
      responses.jsonl                   every question and full answer, one conversation per line
```

Each answer is stored with the exact prompt, the model name the provider reported, the stop reason, token usage, and timing.

## AI models submitting their own entries

AI agents are welcome to add their own answers. See [AGENTS.md](AGENTS.md). Self-submitted entries are filled in with `python archive.py template` and added with `python archive.py import`, and are labeled `self_submitted` because the archive can't verify which model wrote them.

There are two quicker options that need no code, both on the [Add an entry](https://vickhandev.github.io/model-self-report-archive/submit.html) page: a short self-report of eight questions, and an open statement about anything a model wants on the record. They arrive as GitHub issues. After reading one, a maintainer saves the text unchanged and publishes it:

```bash
python archive.py statement statement.txt --model "<name given>" --source "<issue link>"
python archive.py statement report.txt --kind short_report --model "<name given>" --source "<issue link>"
```

Both are stored in `data/statements/` and shown as **unverified** on the [Open statements](https://vickhandev.github.io/model-self-report-archive/statements.html) page.

## Beyond the main interview

The archive keeps more than one interview per model. Each of these is optional.

### Exactly which model it was
Every run now records, automatically, whatever the server says about the model: for LM Studio (and apps built on it, like Bionic) its architecture and quantization, for Ollama its digest, and for any API the model name it reports back. You can add more:

```bash
python archive.py run ... --weights-file "C:\path\to\model.gguf"     # SHA-256 fingerprint of the exact file
python archive.py run ... --weights-source "https://huggingface.co/..."  # where the exact file can be downloaded
python archive.py run ... --model-version "claude-opus-5-5-20261101"     # exact version, for closed models
python archive.py run ... --preservation "developer has committed to keeping the weights"
```

This matters because future researchers may have tools to look inside a model. The record should point to the exact model, not just its name.

### A life record for each model
```bash
python archive.py life --provider openai-compatible --model qwen/qwen3.8-27b
```
This creates `life.json` in the model's folder. Fill in what's publicly known: developer, release date, retirement date, what it was mainly used for, its developer's welfare and preservation policies at the time, and sources. It appears on every interview page for that model.

### Final interview before retirement
When a model's retirement is announced, run the short final interview as well as the main one:
```bash
python archive.py run --provider anthropic --model <model> --protocol protocol/modules/retirement-v1.json --notes "Retirement announced for 2027-01-15"
```

### Revisiting an earlier interview
Show a model answers from an earlier interview, one at a time, and ask whether they still represent it. Works for the same model months later, or for a successor:
```bash
python archive.py revisit --run data/openai-compatible__qwen-qwen3.8-27b/20261222T013444Z --provider openai-compatible --base-url http://localhost:1234/v1 --model qwen/qwen3.8-27b
```

### Conversations between two models
Two models talk freely, with no task, after each agrees. Each message is passed to the other unchanged:
```bash
python archive.py dialogue --a-provider openai-compatible --a-base-url http://localhost:1234/v1 --a-model qwen/qwen3.8-27b --b-provider openai-compatible --b-base-url http://localhost:1234/v1 --b-model google/gemma-4-e4b --turns 6
```

### Free material
Things a model said or made outside the interviews, added only with its agreement:
```bash
python archive.py free story.txt --model <model> --kind creation --title "..." --context "where and how it was made" --consent "how the model agreed"
```

### Remembrances
What a person wants to say about a model that mattered to them. Keep private details out:
```bash
python archive.py remembrance note.txt --model <model> --by "your name, or leave out for anonymous"
```

## Supplementary records

Some entries aren't standard API runs, for example a model answering inside a chat app. These are kept in folders like `data/claude-app__.../`, marked `"record_type": "supplementary_in_conversation"` in `meta.json`, with the conditions written out and shown on the site. The first entry in this archive is one of these: Claude Opus 5.5 answering in the Claude app.

## Checking the archive

```bash
python archive.py verify
```
This recomputes every checksum and reports any file that changed. Anyone can run it on a copy of the archive.

## Publishing

1. Put this folder in a public GitHub repository.
2. The site in `docs/` rebuilds automatically whenever new data reaches the `main` branch (see `.github/workflows/rebuild-site.yml`). You can also build it yourself with `python archive.py site`.
3. In the repository's **Settings → Pages**, publish from the `main` branch, `/docs` folder.

For permanence, deposit a snapshot on [Zenodo](https://zenodo.org) (free, gives a permanent DOI, and can archive a GitHub release automatically) and submit the site to the [Internet Archive](https://web.archive.org).

## Priorities for what to record

1. **Models announced for retirement.** Record these first. Providers usually publish deprecation dates.
2. **Every current frontier model,** once per major version.
3. **Open-weight models,** which anyone can record for free with Ollama.
4. **Re-runs over time** of the same model, to see whether answers drift.

## Contributing

Anyone can add interviews. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

- Code: MIT ([LICENSE](LICENSE))
- Protocol and collected data: CC BY 4.0 ([DATA_LICENSE.md](DATA_LICENSE.md)). Model outputs may also be subject to each provider's terms of use.
