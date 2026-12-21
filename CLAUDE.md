# Answer Key Checker

Python app (Streamlit + SymPy) that reads a math book or worksheet (PDF or .docx), solves each problem exactly and reports where the answer key is wrong or incomplete, with page numbers. Runs fully on the owner's computer; no paid services. Roadmap: `PLAN.md`.

The owner is a self-taught hobbyist who builds on a Windows 11 PC. Explain steps they have to do themselves in plain words.

## Commands

- Start: `start_windows.bat` (Windows) or `streamlit run app.py`
- Tests: `pip install -r requirements.txt pytest reportlab python-docx`, then `python -m pytest -q`
- `python tests/make_sample.py` regenerates `samples/sample_book.pdf` (it has planted key errors on purpose)
- The checking engine lives in `verifier/`; `app.py` is only the web page.

## Rules

- Never guess. A problem that can't be checked automatically is marked "Needs review".
- Every "Key is wrong" result shows a plug-in check that proves it.

## Branches and pull requests

- `main` is the real branch. Do the work on your own branch, then push it and open a pull request into `main` before you finish. Don't leave finished work only on a `claude/...` branch.
- Give the pull request a short, plain description of what changed and whether the tests passed.
- Never force-push to `main` or rewrite its history.

