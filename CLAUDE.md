# rose

One Python script (`rose`) with offline tests (`test_rose.py`) and a README.

## Workflow

- **Every change goes through a pull request.** Never commit or push directly to `main`, and never merge
  locally into `main`. Branch from `origin/main`, push the branch, and open a PR with `gh pr create`.
- **Run `/code-review` on every PR before it is merged.** Fix the real findings, push the fixes and
  run it again until it comes back clean.
- **Merge only when the tests pass and `/code-review` is clean.** Merge on GitHub (`gh pr merge`),
  not locally.
- Keep the README up to date with every user-facing change: commands, flags and what they do.

## Tests

```
python3 -I test_rose.py                      # the whole suite (about 3 minutes)
python3 test_rose.py RoseTest.test_name      # a single test
```

The tests use fake `claude` and `codex` executables: no real login, model request or network access happens.
Add a test for each new behavior.
