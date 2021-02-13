# Release process

The Yocto Project does two releases per year (usually **April** and **October**).

* Yocto Project release activity:  https://wiki.yoctoproject.org/wiki/Releases

The `meta-webkit` layer tries to keep aligned the development cycle with the Yocto Project.

Some considerations to have in mind regarding how this layer is aligned with the Yocto Release:

* `main` is always compatible with the current stable Yocto release
* a branch for the `old-stable` is created inmediatelly a new release is released

## Milestones:

Schema: `<Year&Month yocto release date>_<yocto release number>_<yocto release name>_i<number of iteration>`

```
...
202010_3.2_gatesgarth_r1 
202104_3.3_hardknott_r1 (due date 2021-07-01)
202110_3.4_honister_r1 (due date 2022-01-01)
```

## List of task to do during a release:

1. The release process starts once the new Yocto release is released
1. Create a new Pull Request from the `main` branch to work in the required adaptations in layer to make it work with the new stable release
1. Create new milestone using this schema: `<Year&Month yocto release date>_<yocto release number>_<yocto release name>_i<number of iteration>`
1. In the Pull Request, add the compatibility mark is added in the `conf/layer.conf` 
   1. We will try to keep the compatibility and the support in master/main for the lastest 4 releases
   1. Other releases not matching with this criteria will be removed from the `LAYERSERIES_COMPAT` variable.
1. In the Pull Request, update the Yocto release name references with the new release name (this includes the CI files)
1. Once the Pull Request passes the CI tasks:
   1. Create a new branch from the `main` branch and named as the old-stable branch name
   1. Integrate the Pull Request in `main`
   1. Close the current milestone (the name should include the name of the already *old-stable* Yocto Release)
