# Branches and branch policies

> [!NOTE]
>
> * Latest WebKit on a Yocto LTS: use `<LTS>-latest`, for example `wrynose-latest`.
> * Frozen WebKit with backported fixes only on a Yocto LTS: use `<LTS>`, for example `wrynose`.
> * Upcoming Yocto release: use `main`. It targets the next Yocto release and stays compatible with the current stable release and the current LTS.
>
> Only one `<LTS>-latest` follows `main` at a time. When a new LTS arrives, the old one becomes patch‑only, or receives backports from `main` if its rolling date is extended. **Non‑LTS release branches are best effort only, and the maintainers can decide not to support an intermediate release at all**.

The `meta-webkit` layer tries to keep aligned the development cycle with the Yocto Project. This page describes the branches of the `meta-webkit` layer: what each branch is for, how branches relate to Yocto Project releases, and how long they are maintained. It is useful for choosing which branch to build from and for maintainers following the [Release Process](release-process).

See [Milestones](milestones) for the dates of each release and branch, and [Maintenance Policy](maintenance) for what each branch receives.

Some considerations to have in mind regarding how this layer is aligned with the Yocto Release:

* **`main` is always compatible with the current stable Yocto release** as much as reasonably possible.
* Once a new release codename is available in the Yocto Poky `master` branch, the maintainers **decide whether the layer supports that release**. If it does, a temporary `main-next` branch is created to adapt `main` to it. Intermediate (non‑LTS) releases can be skipped: they get no adaptation, no milestone and no release branch.
* For each **Yocto LTS release, we maintain two branches**:
  * `<codename>`: stable, frozen branch that only receives backported fixes.
  * `<codename>-latest`: LTS “rolling” branch, following the latest stable WebKit that still supports that Yocto LTS and acting as a backward‑compatibility target for `main`.

## Branches

* `main`: The default branch. It tracks the current development, targets the next Yocto stable release and, via the current `<LTS>-latest` branch, keeps backward compatibility with the latest Yocto LTS as long as this is technically feasible.
* `main-next` (temporary / rebased from `main`): Temporarily created to adapt `main` to the new Yocto stable release. This branch can be rebased against `main` by the maintainers. The life cycle of this branch is bounded to the [Release Process](release-process).
* `develop/feature/change` branches: Temporary branches where relevant changes are integrated. These branches can be rebased against `main` by the maintainers.
* Release branches (`hardknott`, `honister`, `scarthgap`, `wrynose`, ...): Branches associated with a Yocto release. These branches are the result of the [Release Process](release-process). For LTS releases, the plain `<codename>` branch is stable and frozen, receiving only backported fixes.
* LTS rolling branches (`<codename>-latest`):
  * For the current Yocto LTS, `<codename>-latest` is a sync‑mirror of `main`, used as the CI and compatibility target for that LTS.
  * When a new LTS is branched, the previous `<codename>-latest` stops following `main`. By default, it is **frozen** and moves to patch‑only maintenance until the Yocto LTS reaches EOL.
  * At any given time, there is at most one `<codename>-latest` branch that actively follows `main`.
  * **Extended rolling date:** when it is technically possible, maintainers can decide, case by case, to keep updating the previous `<codename>-latest` beyond that default, up to its Yocto EOL at most. The branch does not follow `main`; it receives backports from `main` of the newer versions of recipes, such as new WebKit versions. For example, `scarthgap-latest` receives these backports until 2028-04. See [Maintenance Policy](maintenance#extended-rolling-date).
* Non‑LTS release branches: The maintainers decide, for each non‑LTS Yocto release, whether it is supported and whether it gets a release branch (for example, Whinlatter was supported but has no branch). When created, these branches are kept for historical reasons and **do not** receive active maintenance beyond what maintainers can reasonably provide.

### Motivation for the `<codename>-latest` branches

Without `<codename>-latest`, a user on a Yocto LTS has two options, and neither is a good fit:

* The plain `<LTS>` branch is stable, but it is frozen on the WebKit version available when the LTS was released and only gets backported fixes.
* `main` has the latest WebKit, but it targets the *next* Yocto release. Its support for older releases can be dropped at any Release Process, for example when a new WebKit requires a GCC version the LTS does not ship.

The main motivation for `<codename>-latest` is **to give users a stable, meaningful target branch per LTS instead of asking them to track `main` directly**: a clear "latest WebKit on this LTS" pointer.

For each Yocto LTS, users can choose:

| Branch | WebKit version | What it receives | Use it when |
| ------ | -------------- | ---------------- | ----------- |
| `<LTS>` | Version at the time of the LTS release | Backported fixes only, until the Yocto EOL | You need the fewest possible changes. |
| `<LTS>-latest` (current LTS) | Latest stable WebKit that still builds on that LTS | Everything that lands in `main`, since it is a sync‑mirror of `main` | You want new WebKit releases and fixes without leaving your LTS. |
| `<old-LTS>-latest` (after the next LTS arrives) | Last version synced from `main` before the freeze. With an extended rolling date, it keeps getting newer versions backported from `main` until that date. | Patches only, until the Yocto EOL | You stay on the older LTS and want the newest WebKit it got. |

Only one `<codename>-latest` branch follows `main` at a time; an `<old-LTS>-latest` with an extended rolling date gets backports instead. This keeps the support matrix small: `main` and the active `<LTS>-latest` are built and tested together in CI, instead of an ever-growing set of Yocto and WebKit combinations.

## Example histogram

The example covers one full LTS-to-LTS cycle, from Scarthgap (5.0 LTS) to Wrynose (6.0 LTS). Dates and milestone names come from [Milestones](milestones). Walnascar and Whinlatter are left out (`~~~`); they follow the same cycle as Styhead, except that Whinlatter has no release branch.

```
                   2024-03     2024-04   2024-05           2024-09     2024-10         2025-05                 2026-03     2026-04   2026-05
time              ----+-----------+---------+-----------------+-----------+---------------+----~~~~~~~~~~~~~~-----+-----------+---------+-------------------->
                                                                                                walnascar,
                          scarthgap 5.0 LTS                          styhead 5.1                whinlatter             wrynose 6.0 LTS
Yocto             ---------------(R)-------------------------------------(R)-------------------~~~~~~~~~~~~~~----------------(R)----------------------------->

           (202404_5.0_scarthgap)                   (202410_5.1_styhead)                                (202604_6.0_wrynose)
                      |                                       |                                                   |
main-next            (B)----------+                          (B)----------+                                      (B)----------+
                      |           |                           |           |                                       |           |
                      |           |   develop/feature/change  |           |                                       |           |
                      |           |         (B)---------+     |           |                                       |           |
                      |           |          |          |     |           |                                       |           |
main              ----+---------(FFM)--------+--------(FFM)---+---------(FFM)------------------~~~~~~~~~~~~~~-----+---------(FFM)---------------------------->
                                  |         |                             |                                                   |         |
wrynose-latest                    |         |                             |                                                   |        (B)==================>
                                  |         |                             |                                                   |        (202604_6.0_wrynose-latest): follows main
                                  |         |                             |                                                   |
wrynose                           |         |                             |                                                  (B)---------------------------->
                                  |         |                             |                                                  (202604_6.0_wrynose): frozen, backports only, EOL 2030-04
                                  |         |                             |
styhead                           |         |                            (B)..............x
                                  |         |                            (202410_5.1_styhead): best effort, EOL 2025-05
                                  |         |
scarthgap-latest                  |        (B)=========================================================================================(E)******************>
                                  |        (202404_5.0_scarthgap-latest): follows main until 2026-05, then backports from main until its EOL, 2028-04
                                  |
scarthgap                        (B)------------------------------------------------------------------------------------------------------------------------>
                                 (202404_5.0_scarthgap): frozen, backports only, EOL 2028-04
```

* `(R)`: Yocto release.
* `(B)`: branch created. `main-next` is created from `main` when the milestone starts, about one month before the Yocto release.
* `(FFM)`: fast-forward merge into `main`: `main-next` once the adaptation passes CI, or a `develop/feature/change` branch.
* `(<milestone>)`: milestone associated with the branch (see [Milestones](milestones)).
* `---`: frozen branch that only receives backported fixes (LTS `<codename>`), or a frozen `<LTS>-latest` in patch-only maintenance.
* `===`: `<LTS>-latest` branch acting as a sync-mirror of `main`. At most one branch follows `main` at any given time.
* `***`: `<old-LTS>-latest` with an extended rolling date. It does not follow `main`, but receives backports of newer recipe versions from `main`.
* `...`: non-LTS release branch, best-effort maintenance only.
* `(E)`: `<old-LTS>-latest` stops following `main`, when `<new-LTS>-latest` starts. By default the branch is frozen here and moves to patch-only maintenance. In this example `scarthgap-latest` has an extended rolling date, so it receives backports from `main` until its EOL.
* `x`: Yocto EOL of the release; the branch is archived.
* `>`: the branch continues beyond.
* `~~~`: releases left out of the example.


See also: [Milestones](milestones), [Release Process](release-process), [Maintenance Policy](maintenance).

