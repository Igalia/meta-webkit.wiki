# Maintenance Policy

> [!NOTE]
>
> * **Only LTS** branches are actively maintained**, until the Yocto EOL of their release. **Non‑LTS branches are best effort only, and the maintainers can decide not to support an intermediate release at all**.
> * Each LTS has two branches: `<LTS>` (frozen, backported fixes only) and `<LTS>-latest` (newest WebKit that still builds on that LTS, mirrored from `main`).
> * When the next LTS arrives, the old `<LTS>-latest` stops following `main` and becomes patch‑only. Case by case, maintainers can extend it: it then keeps receiving newer recipe versions **backported** from `main`, up to its EOL at most.
> * New WebKit versions land first in `main` and the active `<LTS>-latest`.

This page describes which `meta-webkit` branches receive fixes and updates, what kind of changes each one accepts, and for how long. It helps users decide which branch they can rely on, and helps maintainers decide where to spend their effort.

Maintenance follows the Yocto Project support windows: LTS branches are actively maintained until the Yocto EOL of their release, while non‑LTS branches are best effort only.

See [Milestones](milestones) for the EOL date of each release, [Branches](branches) for what each branch is for, and [Release Process](release-process) for when branches are created and frozen.

## Principles

* Decision making for maintenance prioritizes Yocto **LTS** branches.
* The maintainers decide, release by release, whether the layer supports a new Yocto release and whether it gets a release branch. Intermediate (non‑LTS) releases can be skipped; a skipped release gets no milestone, no branch and no maintenance.
* Active maintenance is provided only for branches associated with a Yocto LTS release that is still within the Yocto Project support window: `<LTS>` and `<LTS>-latest`.
* Once Yocto declares a release EOL, its milestones are closed and its branches become best effort or archived.
* Non‑LTS branches do not have guaranteed active maintenance. They may receive occasional fixes on a best‑effort basis, but they are primarily kept for history and bisectability.

## What each branch receives

| Branch | Maintenance | Accepted changes | Until |
| ------ | ----------- | ---------------- | ----- |
| `main` | Active development, covered by CI | All changes. New WebKit versions land here first. | Always |
| `main-next` | Temporary | Adaptations for the upcoming Yocto release | Fast-forward-merged into `main` when the Yocto release is published |
| `develop/feature/change` | Temporary | The change it was created for | Merged into `main` |
| `<LTS>-latest` (active) | Active, covered by CI | Everything that lands in `main`, since it is a sync‑mirror of `main`: the latest stable WebKit that still supports that Yocto LTS (toolchain and dependency constraints apply) | The next LTS's `-latest` branch is created. Then it stops following `main` (next row). |
| `<old-LTS>-latest` (no longer follows `main`) | Active, patch‑only by default | Fixes on top of the last WebKit version synced from `main`. No new WebKit versions, unless an [extended rolling date](#extended-rolling-date) was decided: then it also receives backports of newer recipe versions from `main` until that date. | Yocto EOL of the LTS |
| `<LTS>` | Active, frozen | Backported fixes only, critical fixes first. No new WebKit versions. | Yocto EOL of the LTS |
| Non‑LTS `<release>` | Best effort | Occasional fixes, if maintainers can provide them. The branch exists only if the maintainers decided to create it (for example, there is no `whinlatter` branch). | Yocto EOL of the release, then archived |

## Extended rolling date

When a new LTS arrives, the previous `<old-LTS>-latest` branch stops following `main`: it is no longer a sync‑mirror, and only one `<LTS>-latest` branch follows `main` at a time. By default, it is also frozen and moves to patch‑only maintenance.

When it is technically possible, maintainers can decide, **case by case**, to extend the rolling date of `<old-LTS>-latest` beyond that default, up to its Yocto EOL at most. During the extension:

* `<old-LTS>-latest` does **not** follow `main`. Instead, it receives **backports from `main`** of the newer versions of recipes (for example, new WebKit versions), adapted to the old LTS when needed.
* `main` does not need to support the old LTS: `LAYERSERIES_COMPAT` on `main` still lists only the upcoming release, the current stable release and the current LTS.
* The extension ends early if upstream constraints make the old LTS impossible to support (for example, a WebKit version that requires a newer GCC than the one the old LTS ships). The branch then moves to patch‑only maintenance as usual.

The decision and the new date are recorded in the **Follows `main` Until** column of [Milestones](milestones), marked `(extended)`, and in the [Current status](#current-status) table below.

## Where WebKit updates land

Updates to WebKit recipes are prioritized in this order:

1. `main` and the active `<LTS>-latest` branch, which are kept synchronized and covered by CI. An `<old-LTS>-latest` with an extended rolling date receives backports of these updates.
2. The plain `<LTS>` branches, for critical fixes.
3. The frozen `<old-LTS>-latest` branch, for patches on top of its last WebKit version.

## Supported Yocto releases on `main`

`main` targets the upcoming Yocto release and stays compatible with the current stable release and, through the active `<LTS>-latest` branch, with the current Yocto LTS. `LAYERSERIES_COMPAT` in `conf/layer.conf` lists only those releases; it is updated during each [Release Process](release-process).

Due to upstream constraints (for example, WebKit versions that require newer compilers and drop support for older GCC releases), some older Yocto releases cannot be supported indefinitely. When this happens, affected releases are removed from `LAYERSERIES_COMPAT` and kept only in their historical branches.

## Current status

As of 2026-09, from the dates in [Milestones](milestones):

| Branch | Status | Until |
| ------ | ------ | ----- |
| `main` | Targets Blacksail (6.1, planned 2026-10); compatible with Wrynose | Always |
| `wrynose-latest` | Active LTS rolling branch, sync‑mirror of `main` | Next LTS (planned 2028-04) |
| `wrynose` | Active LTS, frozen, backports only | 2030-04 |
| `scarthgap-latest` | No longer follows `main` since 2026-05. Extended rolling date: instead of being frozen, it receives backports of newer recipe versions from `main` until the Scarthgap EOL. | 2028-04 |
| `scarthgap` | Active LTS, frozen, backports only | 2028-04 |
| `kirkstone`, `dunfell` | Yocto EOL (~2026-04 and 2024-05); best effort or archived | Ended |
| Non‑LTS branches (`gatesgarth` … `walnascar`) | Yocto EOL; archived | Ended |

See also: [Branches](branches) for the branch layout and the motivation for the `<codename>-latest` branches.
