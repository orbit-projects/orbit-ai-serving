# Development guide

This repository is pre-alpha. Its README and architecture guide describe intended inference
serving boundaries; they do not establish that routing, batching, endpoint, or health integrations
are implemented. Check the source, tests, and changelog before documenting available behavior.

## Environment and checks

Use Python 3.11 through 3.14. From the Orbit workspace root, install sibling AI contracts and this
package's development tools:

```bash
python -m pip install --upgrade pip
python -m pip install 'setuptools>=84.1,<85'
python -m pip install -e ./orbit-ai -e './orbit-ai-serving[dev]'
```

Run the same checks as CI from `orbit-ai-serving`:

```bash
python -m pytest -q
python -m ruff check src tests
python -m ruff format --check src tests
python -m mypy
python -m build
pip-audit --skip-editable --progress-spinner off
```

CI runs these checks on Python 3.11, 3.12, 3.13, and 3.14. Dependency auditing excludes editable
workspace packages and audits installed non-editable dependencies.

## Serving contracts and operational boundaries

- Keep inference request/response contracts separate from vendor engines and cloud deployment
  clients. Put vendor-specific transports and error translation in optional adapters.
- Document ownership of concurrency limits, request queues, cancellation, timeouts, retries, and
  shutdown. Bound request sizes, queue depth, and resource use wherever an implementation accepts
  them.
- Define health/readiness semantics precisely. A local contract test does not prove that a model
  is loaded, a remote endpoint is reachable, or a deployment is ready.
- Treat prompts, completions, credentials, and provider errors as sensitive untrusted data. Do not
  log raw request/response content. Make data transmission and paid inference explicit.
- Keep default tests deterministic with fake engines and local clients. Live endpoints, model
  downloads, cloud deployments, and provider credentials must be opt-in and documented.
- State supported engine/API versions and deployment evidence separately from local contract test
  results. Avoid claiming production throughput or availability without measured evidence.
- Update the changelog and compatibility guidance when public request, response, routing, or
  lifecycle contracts change.

## Release readiness

The project has not been published to PyPI. Before a release, verify implemented behavior against
the docs, run the full Python matrix, build and inspect wheel and source archive contents, and review
dependency and engine compatibility. Do not advertise PyPI installation until a published artifact
is verified there.
