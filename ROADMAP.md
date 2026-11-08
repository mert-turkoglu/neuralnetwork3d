# Roadmap

nn3d works today for Keras 3 models (see the README). The next milestones make it
dependable to install, test and extend. Issues are linked from the
[milestones page](../../milestones).

## 0.2 — Tests and CI

- Unit tests for the schema, the Keras adapter (weight reduction per layer type) and the
  server's event stream
- Smoke test: build a tiny model, start the server, receive the first frame
- GitHub Actions on Linux, macOS and Windows across supported Python versions
- One version scheme for PyPI and GitHub releases (PyPI is `0.1.1`, the GitHub release is
  `2026.0901.0`)

**Done when:** every push runs the tests on three operating systems.

## 0.3 — Release automation

- Build the viewer and the wheel in CI, so the committed `static/index.html` cannot drift
  from `viewer/`
- Publish to PyPI from tagged releases with trusted publishing
- Changelog

## 0.4 — PyTorch support

- Adapter for `torch.nn` models (`Linear`, `Conv2d`, `LSTM`, `GRU`, normalisation layers)
- Training-loop hook equivalent to `nn3d.Monitor`
- Example notebook

## Later

- Recording a training run and replaying it without the model
- Export of a frame as an image
