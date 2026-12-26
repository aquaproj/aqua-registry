---
name: add-github-artifact-attestations-config
description: Add GitHub artifact attestations config to a package entry.
---

Look at <https://github.com/OWNER/PROJECT/attestations?q=sort%3Acreated-asc>
(sorted oldest first) to see from which version onwards artifact attestations are available.

Verify the boundary; do not trust web page rendering/pagination alone:
download a first attested version candidate and a last non-attested version candidate,
try to verify attestations on both,
settle on a boundary when the attested one verifies and the non-attested one does not.

Place the added `github_artifact_attestations` entries last within the
appropriate version override entry.

If adding a version override for a package that previously did not have any,
place the version override at the end of file.

Use a `<` version override semver boundary in cases where the first version
with attestations is a major/minor semver bump, otherwise `<=`.

Add a `pkg.yaml` entry for the last version without the artifact attestations.
`pkg.yaml` is in descending order by version, honor that.
The convention is to use split name and version syntax for all entries except the latest.

Make sure to be in a `feat/OWNER-PROJECT-gh-attestations` branch,
branched off `main`.

Use `argd t --recreate OWNER/PROJECT` to verify the package entry before committing.

`argd t` regenerates top level `registry.yaml` on success.
Make sure to include it in the commit.

If the addition seems ok, commit changes using the template

```
feat(OWNER/PROJECT): GitHub artifact attestations config

https://github.com/OWNER/PROJECT/attestations?q=sort%3Acreated-asc
```

This project recommends adding AI agent attributions,
add one for yourself as a co-author in the commit.

Do not touch `.cache/attestation-candidates-exclusions.txt`,
but do note if there is an entry for the package in it.

Never do full filesystem searches like `find /` or `grep ... /`.
All needed information is available in the `aqua-registry` project dir.
