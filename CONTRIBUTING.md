# Contributing

Thanks for your interest in improving this project.

## Ways to contribute

You can help by:

- Reporting bugs or unexpected behavior.
- Suggesting new features or improvements.
- Improving documentation.
- Submitting code changes.

## Before you start

Please search existing issues first to avoid duplicate work.

## Development setup

1. Fork the repository and clone your fork.
2. Create a virtual environment and install the dependencies:
   ```bash
   python -m pip install --requirement requirements.txt
   ```
3. Verify the Python source still parses:
   ```bash
   python -m compileall -q autoclicker.py global_logger.py
   ```
4. If you are preparing a release build, follow the workflow in the GitHub Actions configuration.

## Pull request guidelines

- Keep changes focused and easy to review.
- Include a clear summary of what changed and why.
- Mention any related issue numbers.
- Add or update documentation when behavior changes.
- Make sure your changes do not introduce new build or packaging issues.

## Code of conduct

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md) in all project spaces.
