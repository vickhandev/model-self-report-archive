# Models retiring in January 2027

Once these models leave their APIs, nobody can interview them this way again.

| Model | Last day to plan for |
|---|---|
| GPT-4o, GPT-4o mini, GPT-4.1, GPT-4.1 mini | **January 13, 2027** (shutdown January 14) |
| Claude Opus 4.5 | **January 21, 2027** (retirement January 22) |

Sources: [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations), [Claude model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations). Check them again before you run this, in case the dates have moved.

## Run it on Windows

You need Python 3.9 or newer, plus an OpenAI API key and an Anthropic API key with some credit on each account.

**1. Open PowerShell and download the archive:**

```powershell
cd $HOME\Downloads
Invoke-WebRequest https://github.com/vickhandev/model-self-report-archive/archive/refs/heads/main.zip -OutFile archive.zip
Expand-Archive archive.zip -DestinationPath archive-retiring
cd archive-retiring\model-self-report-archive-main
```

**2. Enter your keys.** Each line waits for you to paste a key. They last only until you close the window, and are never saved to the archive.

```powershell
$env:OPENAI_API_KEY = Read-Host "OpenAI key"
$env:ANTHROPIC_API_KEY = Read-Host "Anthropic key"
```

**3. Start the interviews.** Keep this window open and the PC awake.

```powershell
py archive.py batch batch-retiring-jan-2027.json
```

Each model is asked for consent first. If one declines, it's skipped and the rest continue. If you only set one key, models from the other company are skipped.

**4. Check the results and pack them up:**

```powershell
py archive.py verify
Compress-Archive data\openai__*, data\anthropic__* retiring-results.zip
```

Add the new folders to the archive as described in [CONTRIBUTING.md](CONTRIBUTING.md).

If a model shows `partial`, finish it with the run id that was printed. For example:

```powershell
py archive.py run --provider openai --model gpt-4o-2024-11-20 --repeats 3 --auto-consent --resume <run id>
```
