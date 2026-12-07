# Contributing to BYTE X

Thanks for your interest in improving BYTE X. Contributions should keep the project safe, maintainable, and transparent about what is implemented.

## Before you start

- Open an issue to describe substantial changes before starting work.
- Use synthetic datasets or data you are explicitly authorized to process. Never commit real subscriber, personal, location, or investigative records.
- Do not include credentials, API keys, private keys, database files, or environment files.
- Keep claims in documentation aligned with functionality that exists in the code.

## Pull requests

1. Create a focused branch for your change.
2. Explain the problem and the proposed solution.
3. Include steps to reproduce or verify the change.
4. Update documentation when behavior or setup changes.
5. Confirm that no sensitive data or generated local files are included.

## Development checks

Backend: install `backend/requirements.txt` in a virtual environment and run the API locally.

Frontend: run `npm install` and `npm run build` from `frontend/`.

Automated test suites are not currently included in Phase 1; please describe any manual verification performed.
