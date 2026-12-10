---
name: add-cosign-config
description: Add Cosign config to a package entry.
---

Look into project release assets
to see from which version onwards Cosign data is available.

Modern Cosign data is in a `*.sigstore.json` or `*.bundle` file.
If found, that is to be configured using a cosign `bundle:` entry.

If a bundle is not found, a `*.sig`/`*.pem` pair may be present.
Those need to be configured using `--signature` and `--certificate`
entries in cosign `opts:` array.

Prefer literal `--certificate-identity` over `--certificate-identity-regexp`.
If a regexp version is needed, write it as an unquoted YAML string.

Do not add redundant arguments in `opts:`.

Place the added `cosign` entries last within the
appropriate version override entry.

If adding a version override for a package that previously did not have any,
place the version override at the end of file.

Use a `<` version override semver boundary in cases where the first version
with cosign is a major/minor semver bump, otherwise `<=`.

Add a `pkg.yaml` entry for the last version without the cosign config.
`pkg.yaml` is in descending order by version, honor that.
The convention is to use split name and version syntax for all entries except the latest.

Make sure to be in a `feat/OWNER-PROJECT-cosign` branch,
branched off main.

Use `argd t --recreate OWNER/PROJECT` to verify the package entry before committing.

`argd t` regenerates top level `registry.yaml` on success.
Make sure to include it in the commit.

If the addition seems ok, commit changes using the template

```
feat(OWNER/PROJECT): Cosign config

https://github.com/OWNER/PROJECT/releases/tag/BOUNDARY_VERSION
```

This project recommends adding AI agent attributions,
add one for yourself as a co-author in the commit.

Do not touch `.cache/signing-candidates-exclusions.txt`,
but do note if there is a `cosign` entry for the package in it.

Never do full filesystem searches like `find /` or `grep ... /`.
All needed information is available in the `aqua-registry` project dir.
