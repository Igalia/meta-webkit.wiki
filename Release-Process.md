# Release Process

> [!NOTE]
>
> For every Yocto release (twice a year, April and October), maintainers first **decide whether the layer supports it**; intermediate (non‑LTS) releases can be skipped. For a supported release, they go through three phases:
>
> 1. **Prepare**, about one month before the release: create the milestone, create `main-next` from `main`, and adapt the layer in a Pull Request (`LAYERSERIES_COMPAT` lists the upcoming release and the current LTS; CI uses the new release name).
> 2. **Release**, when Yocto publishes it: fast-forward-merge `main-next` into `main` and create the release branch (frozen for an LTS, optional and best effort for a non‑LTS).
> 3. **LTS handover**, only for LTS releases, about one month after: create `<LTS>-latest` as a mirror of `main`. The old `<LTS>-latest` stops following `main` and becomes patch‑only, or receives backports if its rolling date is extended.
>
> When a release reaches its Yocto EOL, its milestones are closed.

This page covers adapting `main` to the upcoming release, creating the release branches and, for LTS releases, handing over the rolling `<LTS>-latest` branch. See [Branches](branches) for what each branch is for, [Milestones](milestones) for the milestone names and dates of each release, and [Maintenance Policy](maintenance) for what each branch receives afterwards.

The [Yocto Project does two releases](https://wiki.yoctoproject.org/wiki/Releases) per year (usually **April** and **October**). Every two years, the April release is an LTS (Dunfell, Kirkstone, Scarthgap, Wrynose).

Our layer tries to keep aligned the development cycle with the Yocto Project. At any time, `main` targets the upcoming Yocto release while staying compatible with the current stable release and, via the active `<LTS>-latest` branch, with the current Yocto LTS.

## List of tasks to do during a release

The process has three phases, which match the dates in [Milestones](milestones): **prepare** (about one month before the Yocto release), **release** (when the Yocto release is published) and, for LTS releases only, **LTS handover** (about one month after the Yocto release).

### 1. Prepare (about one month before the Yocto release)

The phase starts once the new release codename is available in Poky (`master` branch).

0. **Decide whether the layer supports the new release.** This is a maintainers' decision, taken release by release. Intermediate (non‑LTS) releases can be ignored and directly not supported. If the release is skipped, stop here: there is no milestone, no `main-next`, no release branch, and `LAYERSERIES_COMPAT` is not changed; `main` goes on targeting the next Yocto release.

1. Create the `<release>` milestone, following the schema `<Year&Month yocto release date>_<yocto release number>_<yocto release name>` (for example, `202604_6.0_wrynose`).
2. Create the temporary `main-next` branch from `main`, and open a Pull Request from `main-next` to `main` to work on the adaptations needed for the upcoming release. `main-next` can be rebased against `main` by the maintainers while the work goes on.
3. In the Pull Request, update the compatibility mark (`LAYERSERIES_COMPAT`) in `conf/layer.conf`:
   1. Add the upcoming Yocto release.
   2. Keep the **current Yocto LTS**, which `main` supports through the active `<LTS>-latest` branch.
   3. Remove any other release. The current non‑LTS stable release is dropped at this point, because it stops being the current stable once the upcoming release is published. It stays available only in its own release branch, without guarantees.
4. In the Pull Request, update the Yocto release name references with the new release name. This includes the CI workflows, the CI manifests and the sync-mirror task of the active `<LTS>-latest` branch, among other files.

### 2. Release (when the Yocto release is published)

5. Once the Yocto release is published and the Pull Request passes the CI tasks, integrate it in `main` (**fast-forward-merge**) and delete `main-next`.
6. Create the `<release>` release branch from `main`:
   * **LTS release:** `<release>` is a stable, frozen branch that only receives backported fixes until the Yocto EOL.
   * **Non‑LTS release:** creating the branch is optional, and the maintainers decide it case by case. When created, it is kept for history and bisectability, with best-effort maintenance only (for example, there is no `whinlatter` branch).

### 3. LTS handover (LTS releases only)

7. Create the `<release>-latest` milestone (for example, `202604_6.0_wrynose-latest`).
8. Create the `<release>-latest` branch from `main` and set it up as the sync-mirror of `main`. From now on it is the CI and compatibility target for this LTS.
9. Stop syncing the `<old-LTS>-latest` branch with `main`. Only one `<LTS>-latest` branch follows `main` at a time. Then decide what it receives:
   * **Default:** freeze it and move it to patch‑only maintenance until its Yocto EOL.
   * **Extended rolling date:** when it is technically possible, maintainers can decide, case by case, to keep updating it until a later date (up to its Yocto EOL at most). The branch receives backports from `main` of the newer versions of recipes (for example, new WebKit versions), adapted to the old LTS when needed. Record the new date as `(extended)` in [Milestones](milestones) and in the Current status table of [Maintenance Policy](maintenance). See [Extended rolling date](maintenance#extended-rolling-date).
10. Keep the `<old-LTS>` branch under backport maintenance until its Yocto EOL.

### Ongoing: at the Yocto EOL of a release

* When a Yocto release reaches its EOL (the **Milestone End Date** in [Milestones](milestones)), close its milestones. Its branches become best-effort or archived.
*  When an `<old-LTS>-latest` branch reaches its extended rolling date before its Yocto EOL (or upstream constraints end the extension early), stop backporting newer recipe versions and move it to patch‑only maintenance, as in the default case of step 9, and update [Milestones](milestones) and [Maintenance Policy](maintenance).
* When upstream constraints make an older Yocto release impossible to support (for example, a WebKit version that requires a newer GCC), remove it from `LAYERSERIES_COMPAT`, keep it only in its historical branches, and update [Milestones](milestones) and [Maintenance Policy](maintenance).
