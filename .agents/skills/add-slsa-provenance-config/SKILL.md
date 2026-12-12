---
name: add-slsa-provenance-config
description: Add SLSA provenance config to a package entry.
---

Look into project release assets
to see from which version onwards SLSA provenance is available.
The provenance is typically in a `*.intoto.jsonl` file.

Place the added `slsa_provenance` entries last within the
appropriate version override entry or after `github_artifact_attestations`
or `cosign` in alphabetical order if they are present.

If adding a version override for a package that previously did not have any,
place the version override at the end of file.

Use a `<` version override semver boundary in cases where the first version
with attestations is a major/minor semver bump, otherwise `<=`.

Add a `pkg.yaml` entry for the last version without the SLSA provenance config.
`pkg.yaml` is in descending order by version, honor that.
The convention is to use split name and version syntax for all entries except the latest.

Make sure to be in a `feat/OWNER-PROJECT-slsa-provenance` branch,
branched off `main`.

Use `argd t --recreate OWNER/PROJECT` to verify the package entry before committing.

`argd t` regenerates top level `registry.yaml` on success.
Make sure to include it in the commit.

If the addition seems ok, commit changes using the template

```
feat(OWNER/PROJECT): SLSA provenance config

https://github.com/OWNER/PROJECT/releases
```

This project recommends adding AI agent attributions,
add one for yourself as a co-author in the commit.

Do not touch `.cache/signing-candidates-exclusions.txt`,
but do note if there is an `slsa_provenance` entry for the package in it.

Do not wander off -- SLSA provenance is typically just about
the `*.intoto.jsonl` file as a `type: github_release` asset.

Never do full filesystem searches like `find /` or `grep ... /`.
All needed information is available in the `aqua-registry` project dir.
