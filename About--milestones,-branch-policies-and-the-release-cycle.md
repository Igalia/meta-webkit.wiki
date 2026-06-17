# About milestones, branch policies and the release cycle

The Yocto Project does two releases per year (usually **April** and **October**).

* Yocto Project release activity:  https://wiki.yoctoproject.org/wiki/Releases

The `meta-webkit` layer tries to keep aligned the development cycle with the Yocto Project.

Some considerations to have in mind regarding how this layer is aligned with the Yocto Release:

* `main` is always compatible with the current stable Yocto release as much as reasonably possible.
* A branch for the `next-stable` is created immediately once a new layer codename is available in the Yocto Poky `master` branch.
* For each Yocto LTS release, we maintain two branches:
  * `<codename>`: stable, frozen branch that only receives backported fixes.
  * `<codename>-latest`: LTS “rolling” branch, following the latest stable WebKit that still supports that Yocto LTS and acting as a backward‑compatibility target for `main`.

## Milestones

Schema: `<Year&Month yocto release date>_<yocto release number>_<yocto release name>[_final][_r<number of iteration>]`

| Milestone                        | Branch        | Date       |
| -------------------------------- |:-------------:| :----------|
| 202004_3.1_dunfell_final         | dunfell       | 2021-01-04 |
| 202010_3.2_gatesgarth            | main          | 2021-01-04 |
| 202010_3.2_gatesgarth_final      | gatesgarth    | 2021-03-30 |
| 202104_3.3_hardknott             | main          | 2021-03-30 |
| 202104_3.3_hardknott_final       | hardknott     | 2021-10-27 |
| 202110_3.4_honister              | main          | 2021-10-27 |
| 202110_3.4_honister_final        | honister      | 2022-12    |
| 202204_4.0_kirkstone             | main          | 2022-06    |
| 202204_4.0_kirkstone_final       | kirkstone     | 2022-12    |
| 202210_4.1_langdale              | main          | 2024-01    |
| 202210_4.1_langdale_final        | langdale      | 2024-01    |
| 202304_4.2_mickledore            | main          | 2024-01    |
| 202304_4.2_mickledore_final      | mickledore    | skip       |
| 202311_4.3_nanbield              | main          | 2024-01    |
| 202311_4.3_nanbield_final        | nanbield      | 2024-04    |
| 202404_5.0_scarthgap             | main          | 2024-03-28 |
| 202404_5.0_scarthgap_final       | scarthgap     | 2024-10?   |
| 202410_5.1_styhead               | main          | 2024-10?   |
| 202410_5.1_styhead_final         | styhead       | 2025-04?   |
| 202505_5.2_walnascar             | main          | 2025-05    |
| 202505_5.2_walnascar_final       | walnascar     | 2025-10    |
| 202510_5.3_whinlatter            | main          | 2025-10?   |
| 202510_5.3_whinlatter_final      | whinlatter    | 2026-04?   |
| 202604_6.0_wrynose               | main          | 2026-04    |
| 202604_6.0_wrynose_final         | wrynose       | 2026-10    |

## Branches and branch policies

* `main`: The default branch. It tracks the current development, targets the next Yocto stable release and, via the current `<LTS>-latest` branch, keeps backward compatibility with the latest Yocto LTS as long as this is technically feasible.
* `main-next` (temporary / rebased from `main`): Temporarily created to adapt `main` to the new Yocto stable release. This branch can be rebased against `main` by the maintainers. The life cycle of this branch is bounded to the **Release Process**.
* `develop/feature/change` branches: Temporary branches where relevant changes are integrated. These branches can be rebased against `main` by the maintainers.
* Release branches (`hardknott`, `honister`, `scarthgap`, `wrynose`, ...): Branches associated with a Yocto release. These branches are the result of the **Release Process**. For LTS releases, the plain `<codename>` branch is stable and frozen, receiving only backported fixes.
* LTS latest branches (`<codename>-latest`):
  * For the current Yocto LTS, `<codename>-latest` is a sync‑mirror of `main`, used as the CI and compatibility target for that LTS.
  * When a new LTS is branched, the previous `<codename>-latest` is **frozen** and moves to patch‑only maintenance until the Yocto LTS reaches EOL.
  * At any given time, there is at most one `<codename>-latest` branch that actively follows `main`.
* Non‑LTS release branches: We may create branches for non‑LTS Yocto releases for historical reasons, but they **do not** receive active maintenance beyond what maintainers can reasonably provide.

### Example histogram 

```
Yocto      (202010_3.2_gatesgarth)                                                             (202104_3.3_hardknott)
                   |                                                                                   |
        ----------(R)---------------------------------------------------------------------------------(R)-----------------           


                                               develop/feature/change (B) ----------(S)
                                                                       |             |
                                            (202010_3.2_gatesgarth)    |             |                                          (202104_3.3_hardknott)
                                                    |                  |             |                                                  |
        main-next (B) -----------------------------(M)                 |             |      main-next (B) -----------------------------(M)
                   |                                |                  |             |                 |                                |
                   |                                |                  |             |                 |                                |
main    ---------------------------------------(M)(FFM)----------------------------(FFM)-------------------------------------------(M)(FFM)-------------->                 
                                                |                                                                                    |
                                                |                                                                                    |
                                       dunfell (B)------------------------------------------------------------------------------x    |
                                                |                                                                                    |
                                               (202010_3.1_dunfell_final)                                                            |
                                                                                                                         hardknott  (B)--------------------------------->
                                                                                                                                     |
                                                                                                                                     (202010_3.2_gatesgarth_final)
```

* `(B)`: Branch
* `(M)`: Milestone
* `(S)`: Stable
* `(FFM)`: Fast-Forward-Merge

## Release Process

### List of tasks to do during a release

1. The Release Process starts once the new Yocto release is available in Poky (`master` branch).
2. Create a new Pull Request from the `main` branch to work on the required adaptations in the layer to make it work with the _next-stable_ release.
3. Create a new milestone using this schema: `<Year&Month yocto release date>_<yocto release number>_<yocto release name>`.
4. In the Pull Request, update the compatibility mark in `conf/layer.conf`:
   1. We focus `main` and the active `<LTS>-latest` branch on:
      * the upcoming Yocto release (_next-stable_), and
      * backward compatibility with the **current Yocto LTS**.
   2. Other releases not matching this criterion are removed from the `LAYERSERIES_COMPAT` variable or kept only in their dedicated release branch without guarantees.
5. In the Pull Request, update the Yocto release name references with the new release name (this includes the CI workflows, the CI manifests and the current release sync-mirror task, among other files).
6. When the new release is an LTS:
   1. Create the `<new-LTS>` and `<new-LTS>-latest` branches.
   2. Keep the previous `<old-LTS>` branch under patch maintenance until its Yocto EOL.
   3. Freeze the `<old-LTS>-latest` branch and move it to patch‑only maintenance (no longer a sync‑mirror of `main`).
7. Once the Pull Request passes the CI tasks:
   1. Integrate the Pull Request in `main` (**fast-forward-merge**).
   2. Close the current milestones associated with branches that reach EOL.

## Maintenance Policy

* Decision making for maintenance prioritizes Yocto **LTS** branches.
* Active maintenance is provided for LTS branches (`<codename>` and `<codename>-latest`) that are still alive within the Yocto Project support window.
* For each active LTS we offer:
  * `<codename>`: a stable, frozen branch where we accept backported patches.
  * `<codename>-latest`: a rolling LTS branch where we release the latest stable WebKit that still supports that Yocto LTS (toolchain and dependency constraints apply).
* Updates to WebKit recipes are prioritized in:
  * `main` and the current `<LTS>-latest` branch, which are generally synchronized and covered by CI, and
  * the plain `<LTS>` branch for critical fixes.
* Maintenance patches are accepted for branches associated with an active Yocto LTS release. Once Yocto declares a given LTS EOL, related branches become best-effort or archived.
* Non‑LTS branches do not have guaranteed active maintenance. They may receive occasional fixes on a best‑effort basis but are primarily kept for history and bisectability.
* Due to upstream constraints (for example, WebKit versions that require newer compilers and drop support for older GCC releases), some older Yocto releases cannot be supported indefinitely. When this happens, affected releases are removed from `LAYERSERIES_COMPAT` and kept only in their historical branches.

## Motivation for the `<codename>-latest` branches

The motivation for introducing dedicated `<codename>-latest` branches and tightening the support matrix is:

* To provide users with a stable, meaningful target branch per LTS (`<codename>-latest`) instead of asking them to track `main` directly. This gives a clear “latest WebKit on this LTS” pointer.
* To limit the scope of each branch. Supporting many Yocto releases from a single branch quickly becomes unmanageable and hard to test; most layers in the ecosystem only support a single Yocto release per branch.
* To avoid a combinatorial explosion when trying to support multiple Yocto LTS releases and toolchain configurations at once. Some upstream WebKit releases drop support for older toolchains (for example, requiring GCC versions that are not available on older Yocto LTS), making it impossible to keep all combinations building.
* To simplify the support model to:
  * the **next Yocto release** (`main`, `main-next`), and
  * **backward compatibility with the latest Yocto LTS** via `<LTS>-latest`,
  while still offering:
  * a frozen, patch‑only branch for that LTS (`<LTS>`), and
  * a frozen `<old-LTS>-latest` branch once the next LTS arrives.
* To use CI and bots in a more rational way by focusing testing on `main`, the active `<LTS>-latest`, and the current release branches, instead of trying to test an unbounded set of Yocto / WebKit combinations.
