# History: website

Append-only: add entries at the end, never edit or remove one (CI enforces it). One line each:
`- <YYYY-MM-DD> <who: looper|agent|jody> <kind: issue|decision|release|deploy> <one line> (<links>)`

- 2026-10-28 looper issue justfile: no `gates` recipe, so `just gates` fails on main (#1, a3cffbb)
- 2026-11-15 looper issue build.lock pins tacplus build 2.6.1: the 2.6 line is at 2.6.12 (DSA-6628-1 rebuild), so the pinned image fails the security scan and no longer matches the digest its header follows (#3, ee3220f)
- 2026-11-15 looper issue Pin the build: a committed build.lock naming this repository's build image by digest (#2)
- 2026-11-16 looper issue build.lock pins tacplus build 2.6.12: build:2.6 now resolves to v2.6.13, so the pin no longer follows the line's latest patch as its header says (#4)
- 2026-11-20 looper issue Site is dated: kmaker (archived) still listed, letsencrypt drawn as a fleet service; say config and cert come from the pipeline (#5)
- 2026-11-23 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:2.6.13 → ghcr.io/tacplus-dev/tacplus/build:2.6.14) (#7)
- 2026-11-27 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261123-57a6521 → ghcr.io/tacplus-dev/tacplus/build:20261126-57a6521) (#9)
- 2026-11-28 looper issue build.lock's build:2.6.13 ships docker-buildx with containerd v2.4.1 (CVE-2026-95839, HIGH): move to v2.6.14 once tacplus#933 cuts it (#6)
- 2026-11-28 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261126-57a6521 → ghcr.io/tacplus-dev/tacplus/build:20261128-7319ce5) (#10)
- 2026-11-29 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261128-7319ce5 → ghcr.io/tacplus-dev/tacplus/build:20261128-336b3fa) (#11)
- 2026-11-30 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261128-336b3fa → ghcr.io/tacplus-dev/tacplus/build:20261129-d295f75) (#13)
- 2026-12-01 looper issue build.lock follows the tacplus 2.6 line; 2.7 is released (v2.7.0), and its build image waits on v2.7.1 (#12)
- 2026-12-01 looper issue Pinned images behind their lines: relock (build.lock: ghcr.io/tacplus-dev/tacplus/build:20261129-d295f75 → ghcr.io/tacplus-dev/tacplus/build:20261130-d295f75) (#14)
