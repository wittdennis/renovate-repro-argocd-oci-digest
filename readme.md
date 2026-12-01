# Argo CD native OCI source: digest in `targetRevision`

## Current behavior

Argo CD v3.1 and later support native OCI sources: an `oci://` `repoURL` without a `chart` field.
Their `targetRevision` accepts `<tag>@<digest>`.

Renovate's `argocd` manager reads the whole `targetRevision` as the version and forces `pinDigests: false`:

- `apps/tag-only.yaml`: `5.26.0` is never pinned, although `pinDigests` is enabled.
- `apps/tag-and-digest.yaml`: `5.21.0@sha256:...` is treated as the version, so Renovate skips it with `skipReason: invalid-value`.

## Expected behavior

- `apps/tag-only.yaml`: Renovate opens a pin PR that changes `5.26.0` to `5.26.0@sha256:ed199fff9f727777762762496c5663047d46fc208889ba568420e3f11e490539`.
- `apps/tag-and-digest.yaml`: Renovate opens an update PR that changes the tag and the digest together, for example to `5.26.0@sha256:ed199fff9f727777762762496c5663047d46fc208889ba568420e3f11e490539`.

## Link to the Renovate PR

https://github.com/renovatebot/renovate/pull/48528
