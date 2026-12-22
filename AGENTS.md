# Solve Open Problems checking tools

The public client, standalone scoring packages and Lean checking rules for [Solve Open Problems](https://solveopenproblems.com). This repository is public: keep internal links, names and plans out of it.

## Layout

- `client/` is the command line client ([guide](client/README.md)).
- `scoring/` holds one folder per problem: `problem.json`, `verify.py`, `baseline.txt` and tests ([contract](scoring/README.md)). Verifiers use only the Python 3 standard library.
- `docs/` holds the [Lean checking rules](docs/checking-rules.md).

## Rules

- Files carry different licenses. Check [NOTICE](NOTICE) before moving, copying or adding a file, and keep it current.

## Checks

From the problem's folder under `scoring/`:

```sh
python3 -I -S -B -m unittest discover -s . -p test_verify.py
```
