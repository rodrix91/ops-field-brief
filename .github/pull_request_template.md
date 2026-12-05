## Summary

- What changed, in one or two sentences.

## Checks

- [ ] `PYTHONPATH=src python -m unittest discover -s tests` passes.
- [ ] Existing commands keep the same behavior. Defaults stay comma and utf-8.
- [ ] README and CHANGELOG mention the change if a user can see it.

## Dependency changes (when applicable)

- [ ] Direct pins and generated SHA-256 lock agree (`python scripts/check_dev_lock.py`).
- [ ] Lock preview passed; unrelated pins and hashes reviewed.
- [ ] Full CI passed, not just the lock preview. Hash enforcement remains enabled.

## Notes

Keep the change additive. Do not delete or rewrite existing work.
