# Milestones

> [!NOTE]
>
> * Every Yocto release the layer supports has a milestone named `<YYYYMM>_<version>_<codename>`, for example `202604_6.0_wrynose`. LTS releases also get a `-latest` milestone, for example `202604_6.0_wrynose-latest`.
> * A `<release>` milestone starts about **one month before** the Yocto release, to adapt `main` to it. A `-latest` milestone starts about **one month after**, to track the LTS rolling branch.
> * The maintainers decide whether each new Yocto release is supported; **a skipped intermediate release gets no milestone**.
> * Milestones end at the **Yocto EOL** of their release. Development always happens on `main`; each release then has its own maintenance branch (non‑LTS ones are best effort only).

These milestones are intended for `meta-webkit` developers and maintainers. They drive the layer's internal release cycle, from adapting `main` to an upcoming Yocto release to maintaining the layer once that release is published, and they define the maintenance life cycle of each release branch until the Yocto release reaches its EOL.

Each `meta-webkit` milestone tracks a Yocto Project release that the layer supports. The maintainers decide, release by release, whether a new Yocto release is supported; an intermediate (non‑LTS) release can be skipped, and then it has no milestone and no row in the table below. See [Release Process](release-process) for when milestones are created and closed, [Branches](branches) for the associated branches and [Maintenance Policy](maintenance) for what is maintained and for how long.

Schema: `<Year&Month yocto release date>_<yocto release number>_<yocto release name>[-latest][_r<number of iteration>]`

| Milestone                   | Yocto Release Date | Milestone Start Date | Milestone End Date | Follows `main` Until                        | Dev Branch | Maintenance Branch         |
| --------------------------- | :----------------- | :------------------- | :----------------- | :------------------------------------------ | :--------: | :------------------------: |
| 202004_3.1_dunfell          | 2020-04            | 2020-03              | 2024-05            | 2020-10                                     | `main`     | `dunfell`                  |
| 202010_3.2_gatesgarth       | 2020-10            | 2020-09              | 2021-05            | 2021-04                                     | `main`     | `gatesgarth` (best effort) |
| 202104_3.3_hardknott        | 2021-04            | 2021-03              | 2022-04            | 2021-10                                     | `main`     | `hardknott` (best effort)  |
| 202110_3.4_honister         | 2021-10            | 2021-09              | 2022-05            | 2022-05                                     | `main`     | `honister` (best effort)   |
| 202204_4.0_kirkstone        | 2022-05            | 2022-04              | ~2026-04           | 2022-10                                     | `main`     | `kirkstone`                |
| 202210_4.1_langdale         | 2022-10            | 2022-09              | 2023-05            | 2023-05                                     | `main`     | `langdale` (best effort)   |
| 202304_4.2_mickledore       | 2023-05            | 2023-04              | 2023-12            | 2023-11                                     | `main`     | `mickledore` (best effort) |
| 202311_4.3_nanbield         | 2023-11            | 2023-10              | 2024-04            | 2024-04                                     | `main`     | `nanbield` (best effort)   |
| 202404_5.0_scarthgap        | 2024-04            | 2024-03              | 2028-04            | 2024-10                                     | `main`     | `scarthgap`                |
| 202404_5.0_scarthgap-latest | 2024-04            | 2024-05              | 2028-04            | 2026-05; backports until 2028-04 (extended) | `main`     | `scarthgap-latest`         |
| 202410_5.1_styhead          | 2024-10            | 2024-09              | ~2025-05           | 2025-05                                     | `main`     | `styhead` (best effort)    |
| 202505_5.2_walnascar        | 2025-05            | 2025-04              | 2025-11            | 2025-12                                     | `main`     | `walnascar` (best effort)  |
| 202510_5.3_whinlatter       | 2025-12            | 2025-11              | ~2026-05           | 2026-04                                     | `main`     | no date                    |
| 202604_6.0_wrynose          | 2026-04            | 2026-03              | 2030-04            | 2026-10                                     | `main`     | `wrynose`                  |
| 202604_6.0_wrynose-latest   | 2026-04            | 2026-05              | 2030-04            | 2028-04                                     | `main`     | `wrynose-latest`           |
| 202610_6.1_blacksail        | 2026-10            | 2026-09              | 2027-04            | 2027-04                                     | `main`     | no date                    |
| 202704_6.2_garburn          | 2027-04            | 2027-03              | 2027-10            | no date                                     | `main`     | no date                    |

## Legend

* **Milestone**: milestone name, following the schema above.
  * `<release>`: development milestone that adapts the layer to the upcoming Yocto release.
  * `<release>-latest`: only for LTS releases. Milestone that tracks the progress of the rolling release for that LTS once the Yocto release has been published.
* **Yocto Release Date** (`YYYY-MM`): real or planned date the Yocto release is published.
* **Milestone Start Date** (`YYYY-MM`):
  * `<release>` milestones: about one month before the Yocto Release Date, close to the release, to prepare the adaptations that enable the upcoming Yocto release on `main`.
  * `<release>-latest` milestones: about one month after the Yocto Release Date, once the `<release>` milestone has taken place. By then the `<release>` maintenance branch exists, and we create the `<release>-latest` branch as a mirror of `main`.
* **Milestone End Date** (`YYYY-MM`): real or expected EOL of the Yocto release.
  * For `<release>-latest` milestones this is the EOL of the branch. The branch only follows `main` until the date in **Follows `main` Until**; after that it is frozen and patch‑only until the EOL, unless it has an extended rolling date (see below).
* **Follows `main` Until** (`YYYY-MM`): until when `main` supports the release. `main` targets the upcoming Yocto release and, at the same time, stays compatible with the current stable one.
  * `<release>` milestones: date the next Yocto release is published. Until then this is the current stable release, and `main` stays compatible with it.
  * `<release>-latest` milestones: by default, the start of the next LTS's `-latest` milestone. Until then the branch is a sync‑mirror of `main`; after that it stops following `main` and, by default, is frozen.
  * `(extended)`: extended rolling date. When it is technically possible, maintainers can decide, case by case, to keep updating an `<old-LTS>-latest` branch beyond the date it stops following `main`, up to its Yocto EOL at most. During the extension it does not follow `main`: it receives backports from `main` of the newer versions of recipes. For example, `scarthgap-latest` stopped following `main` in 2026-05, and receives backports until the Scarthgap EOL (2028-04).
  * `no date`: not known yet, because the next release (or next LTS) is not planned.
* **Dev Branch**: branch where development for the milestone happens. This is always `main`, with the adaptation to a new Yocto release prepared in the temporary `main-next` branch (see [Branches](branches)).
* **Maintenance Branch**: branch that holds the maintained state of the layer for that Yocto release.
  * `<release>` milestones: the `<release>` release branch. For LTS releases it is a stable, frozen branch that receives backported fixes.
  * `(best effort)`: non‑LTS release branch. It is kept for history and bisectability, with no active maintenance (see [Maintenance Policy](maintenance)).
  * `<release>-latest` milestones (LTS only): the `<release>-latest` rolling branch.
  * `no date`: there is no such branch in the layer, either because the maintainers decided not to create it or because the release is not published yet.
* `~`: approximate date. The [Yocto Releases](https://wiki.yoctoproject.org/wiki/Releases) page marks the release as EOL without an exact date; the date shown is estimated from the last point release and the Yocto support policy.
