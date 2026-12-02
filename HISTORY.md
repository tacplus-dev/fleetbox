# History: fleetbox

Append-only: add entries at the end, never edit or remove one (CI enforces it). One line each:
`- <YYYY-MM-DD> <who: looper|agent|jody> <kind: issue|decision|release|deploy> <one line> (<links>)`

- 2026-11-22 jody decision Created, from the fleet-in-a-box direction of 2026-11-08 (tacplus-dev/roadmap decisions/fleetbox-2026-11-22.md)
- 2026-11-22 looper issue The supervisor: a Rust PID 1 that runs a fleet's services from the fleet build's manifest (#1)
- 2026-11-24 looper issue Pinned images behind their lines: relock (Dockerfile: rust:1.100.0-slim-trixie → rust:1.100.0-slim-trixie) (#7)
- 2026-11-25 looper issue Pinned images behind their lines: relock (Dockerfile: rust:1.100.0-slim-trixie → rust:1.100.0-slim-trixie) (#8)
- 2026-11-26 looper issue Pin the build image: a build.lock, before looper#73 retires the unpinned path (#9)
- 2026-11-28 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261126-57a6521 → ghcr.io/tacplus-dev/tacplus/build:20261128-7319ce5) (#12)
- 2026-11-29 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261128-7319ce5 → ghcr.io/tacplus-dev/tacplus/build:20261128-336b3fa, and 1 more) (#13)
- 2026-11-30 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261128-336b3fa → ghcr.io/tacplus-dev/tacplus/build:20261129-d295f75) (#14)
- 2026-12-01 looper issue build.lock follows tacplus build 2.6; 2.7 is released (v2.7.0), its build image not yet published (#11)
- 2026-12-01 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261129-d295f75 → ghcr.io/tacplus-dev/tacplus/build:20261130-d295f75) (#15)
