# renovate-config

## `uv` preset

For Python projects managed with [uv](https://docs.astral.sh/uv/), where
`pyproject.toml` declares dependency ranges and `uv.lock` pins the exact
versions. Add it next to the default preset:

```json
{
  "extends": [
    "github>osism/renovate-config",
    "github>osism/renovate-config:uv"
  ]
}
```

It sets two things:

- `rangeStrategy: update-lockfile` for the `pep621` manager: an update
  that fits the declared range only changes `uv.lock`. An update outside
  the range rewrites the range in `pyproject.toml`.
- Weekly `lockFileMaintenance`, which refreshes the dependencies that are
  only in `uv.lock` (dependencies of dependencies).
