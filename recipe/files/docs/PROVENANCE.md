# Provenance — kube-proxy (`v1.36.6-CE-ubuntu24.04-r8`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/kubernetes/kubernetes
- Revision built: `v1.36.6` (commit `1b2171b110bb2a2542e1322035c6583ec86eb976`)
- Source tree: `803692e6a7661d2d72c4cdf0a2a2459bdf6646e2b6c955ed7362f279ee4fa004` over 29206 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797071057` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/kubeproxy:v1.36.6-CE-ubuntu24.04-r8` — index digest `sha256:bcbfd0b9fce2b94488315a9801e61386e211f38f58a3c5a23a793783d59993ab` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:9db91b38ced4d9b94d7de395f9ba57b5d8b82044dd576b07d3ac392e77b50036` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kubeproxy:v1.36.6-CE-ubuntu24.04-r8`

## Pinned inputs, and why

- 35 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 16, components from other repositories 2, pins in the kit's dockerfiles 5, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-kubeproxy-v1.36.6-CE-ubuntu24.04-r8.trail.json`, published beside this archive and signed with the release key (`ReadyStack-kubeproxy-v1.36.6-CE-ubuntu24.04-r8.trail.json.sigstore`), and readable at https://readystack.dev/products/kubeproxy/trail/v1.36.6-CE-ubuntu24.04-r8.

