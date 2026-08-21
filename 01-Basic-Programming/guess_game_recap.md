# Recap: Concepts learned from the Guessing Game exercise

Quick revision notes — concepts, not the program itself.

## 1. Loops
- **`while` loop**: repeats *while* a condition stays `True`; checked *before* each pass.
- **`for` loop with `range()`**: repeats a fixed number of times — `range(0, remaining_life)`.
- **Python has no `do-while`.** Simulate "run at least once" with:
  ```python
  while True:
      ...
      if condition:
          break
  ```

## 2. `if` / `elif` / `else` syntax
- Colon (`:`) is **mandatory** after `if`/`else`/`while`/`for`/`def` — marks the start of the indented block.
- Parentheses around the condition are **optional** — Python doesn't need them (unlike Java/C/JS), though they're sometimes added for readability when combining conditions.
- Indentation **is** the block structure in Python — no `{}` braces. Wrong indentation silently changes what's inside/outside a block (this caused a real bug in this exercise: a line meant to be inside an `else` ended up outside it).

## 3. Boolean logic: `and` vs `or`
- `and` → both sides must be `True`.
- `or` → at least one side must be `True`.
- Classic mistake made here: `x > 100 and x < 0` — impossible, no number is both. Range/rejection checks need `or`: `x > 100 or x < 0`.

## 4. `input()` always returns a string
- There's no way to restrict `input()` to only accept numbers at the input step itself.
- `int(input(...))` converts the string *after* it's captured — and crashes with `ValueError` if the text isn't a valid number (e.g. empty string, letters).
- Fix: wrap in `try` / `except ValueError` to handle bad input gracefully instead of crashing.

## 5. Ternary expression (Python vs other languages)
- Other languages: `condition ? valueIfTrue : valueIfFalse`
- Python: `valueIfTrue if condition else valueIfFalse`
- Python has no `?:` operator — using it is a `SyntaxError`.

## 6. String quoting inside f-strings
- An f-string delimited by `"..."` cannot contain another **unescaped** `"..."` inside its `{}` expression — the inner quote closes the outer string early.
- Fix: use the *other* quote style inside, e.g. outer `"..."`, inner `'...'`.

## 7. Variables can't be declared without a value
- Python has no empty declaration like `int x;` (Java/C).
- Convention: use `None` as a placeholder meaning "no value yet" — distinct from `0`, `False`, or `""`.

## 8. Function scope: local vs global variables
- If a function only **reads** an outer-scope variable, that's fine.
- If a function **assigns** to a variable of the same name *anywhere* in its body, Python treats that name as **local to the function for the whole function** — even on lines before the assignment. Reading it before that point then raises `UnboundLocalError`.
- Two ways to fix this:
  1. **Pass values in as parameters** (and return results) — function is self-contained, doesn't depend on outside state. Generally the better habit.
  2. **`global` keyword** — declared at the top of the function, tells Python to use/modify the actual outer variable instead of creating a local one. Works, but makes the function secretly depend on and mutate outside state — harder to trace as code grows.
- With `global`, changes made inside the function **persist** after the function returns — the outer variable keeps the last value it was set to inside the function call.

## 9. Naming conventions (PEP 8)
- Filenames and variables: lowercase + underscores (`snake_case`) — e.g. `guess_game.py`, `is_the_guessed_number_greater`.
- Avoid hyphens in filenames meant to be imported as modules — hyphens aren't valid in Python identifiers.

## 10. Environment / tooling (not Python language, but part of this setup)
- `python3` vs `python`: macOS ships no plain `python` command by default; only `python3`.
- **pyenv**: a version manager (like `nvm` for Node) that lets a specific folder pin its own Python version via a `.python-version` file, independent of the system-wide default.
- Jupyter notebooks (`.ipynb`): code runs in independent, re-runnable **cells** with output shown inline, rather than running a whole file top-to-bottom at once like a `.py` script.
