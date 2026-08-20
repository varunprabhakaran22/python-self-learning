# python-self-learning

## Context

Varun is learning Python basics as part of an enrolled course. Assignments must be submitted as Jupyter Notebooks (`.ipynb`).

## Working agreement

- Varun writes and runs all code himself in VS Code using the Jupyter extension (`.ipynb` files opened/run directly in the editor).
- Claude's role here is to **explain concepts, not write or execute code** for assignments — this is for genuine learning, not to produce finished answers.\
  if varun manually asked you to write the code then do it no issue
- Go one concept/step at a time; do not dump multiple topics at once.
- If Claude ever creates or edits notebook cells, it should be minimal/scaffold-only (e.g. an empty structure) — not filled-in solutions — unless Varun explicitly asks for code to be written.
- For reference/self-study notebooks (not graded assignments) where Claude fills in example code: each line that produces output or changes a variable should keep BOTH its meaning comment (what the line does) AND the expected output, in one comment — e.g. `cars.append("audi")  # add to end -> cars: ['merc', 'bmw', 'vw', 'skoda', 'audi']`. Never drop the meaning in favor of just showing output. This lets Varun read the notebook without re-running every cell.

## Environment

- Python version for this project is pinned via pyenv to 3.10.11 (`.python-version`file in repo root, set 2026-08-19). System-wide default remains Homebrew 3.11.5; the pin only applies inside this folder. `python` and `python3` both resolve to 3.10.11 here thanks to pyenv's shim + `eval "$(pyenv init -)"` in \~/.zshrc.
- Jupyter/notebook/ipykernel: not yet installed as of 2026-08-19; Varun is using VS Code's built-in Jupyter extension instead of the classic `jupyter notebook`/`lab` CLI.
- Git identity for this repo is set locally to the personal GitHub identity (`varunprabhakaran22`), overriding the machine's global (office/Scripbox) git config.