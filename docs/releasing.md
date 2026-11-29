# Releasing to PyPI

Releases are published by GitHub Actions ([`release.yml`](../.github/workflows/release.yml))
whenever a `v*` tag is pushed. No API token is stored anywhere: PyPI trusts this
repository's workflow directly ("trusted publishing").

## One-time setup

1. Create an account on [pypi.org](https://pypi.org) and turn on two-factor authentication.
2. On PyPI, open **Account settings → Publishing → Add a new pending publisher** and enter:
   - PyPI project name: `forehear`
   - Owner: `sagarthegreat`
   - Repository name: `Infinity`
   - Workflow name: `release.yml`
   - Environment name: `pypi`
3. On GitHub, open **Settings → Environments → New environment** and create one named `pypi`.
   (Optionally add yourself as a required reviewer so every release waits for your approval.)

## Every release

1. Update the version in **both** `pyproject.toml` and `src/forehear/__init__.py`.
   The workflow refuses to publish if they disagree with the tag.
2. Merge to `main` and make sure CI is green.
3. Tag and push:

   ```bash
   git tag v0.1.0
   git push origin v0.1.0
   ```

4. Watch the **Release** workflow in the Actions tab. When it finishes,
   `pip install forehear` installs the new version.

## Benchmark data

The data files are not in the wheel (about 7 MB). `forehear bench` downloads
them on first use from the release tag (`.../v<version>/data/`), falling back to
`main`, and checks their SHA-256 against `_SHA256` in
`src/forehear/bench/data.py`. If you regenerate the data, update those
checksums in the same commit.

## Trying it first (optional)

Repeat the one-time setup on [test.pypi.org](https://test.pypi.org) and publish
there by hand:

```bash
python -m build
twine upload --repository testpypi dist/*
pip install --index-url https://test.pypi.org/simple/ forehear
```
