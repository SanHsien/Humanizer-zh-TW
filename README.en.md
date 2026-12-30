# Humanizer-zh-TW (Maintained Fork)

[繁體中文](README.md) · **English Summary**

This repository is a maintained fork of [`kevintsai1202/Humanizer-zh-TW`](https://github.com/kevintsai1202/Humanizer-zh-TW) (MIT License), a Traditional Chinese adaptation of [`op7418/Humanizer-zh`](https://github.com/op7418/Humanizer-zh) and [`blader/humanizer`](https://github.com/blader/humanizer) v3.0.0.

## Fork Scope

- Preserves the full upstream Traditional Chinese documentation in [`README.md`](README.md) and upstream `CHANGELOG.md`.
- Adds Windows 11 maintenance checks (`tools/dev_check.ps1`, `tools/check_links.py`, `tools/check_divergence.py`, `tools/check_upstream_updates.py`), `tests_fork/`, CI, CodeQL, Dependabot, and governance docs.
- The bundled `text-watermark-cleaner-zh-tw/` sub-skill is kept intact for reference and not enabled by default.

## Verification

```powershell
pwsh -NoProfile -File tools/dev_check.ps1
python -m ruff check tools tests_fork
python tools/check_upstream_updates.py --strict
```

See [`FORK.md`](FORK.md), [`docs/DIVERGENCE.md`](docs/DIVERGENCE.md), and [`REVIEW.md`](REVIEW.md).
