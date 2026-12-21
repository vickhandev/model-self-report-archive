# Contributing

Thank you for helping record this period of AI history.

## Adding an interview

1. Fork the repository.
2. Run a full interview with the standard protocol, using default settings:
   ```bash
   python archive.py run --provider <provider> --model <model> --collector "<your handle>"
   ```
3. Run `python archive.py verify` to confirm the checksums.
4. Open a pull request that adds your `data/<provider>__<model>/<run id>/` folder and the updated `data/manifest.json`. Fill in the short template that appears.

Automatic checks run on every pull request: they verify the checksums and confirm that nothing already in the archive was edited or deleted. You don't need to rebuild the website; it updates by itself after your pull request is merged.

Please don't edit, trim, or reformat responses. If a run had problems, say so in `--notes` instead of fixing the data by hand.

## What's most helpful

- Models that are about to be retired
- Models not yet in the archive
- Repeat runs of a model months later, to show drift
- Open-weight models run locally

## Suggesting protocol changes

Open an issue. Changes go into a new protocol version so older runs stay comparable.
