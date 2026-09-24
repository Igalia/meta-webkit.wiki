This layer provides recipes of WebKit based runtimes and browsers for use with OpenEmbedded and/or Yocto.


Branches, milestones and the release cycle
---------------------------------------------------------

This layer is aligned with Yocto Project releases. This pages descrive which branch to use, how releases are made, and how long each branch is maintained.

* [Branches and branch policies](branches.md): what each branch is for and which one to build from.
* [Maintenance Policy](maintenance.md): what each branch receives maintenance and for how long.
* [Release Process](release-process.md): the maintainer checklist for each new Yocto release (_for developers_).
* [Milestones](milestones.md): milestone names and dates for each Yocto release (_for developers_).

Check [[About--milestones,-branch-policies-and-the-release-cycle]]

Dependencies
------------

Depending on the branch you are using `meta-webkit` depends on different layers. You can find the dependencies in the `README.MD` of each branch. ([main](https://github.com/Igalia/meta-webkit/blob/main/README.md), [hardknott](https://github.com/Igalia/meta-webkit/blob/hardknott/README.md),...)


Building an image with WPE
--------------------------

Check [[WPE]]


Building an image with WebKitGTK+
---------------------------------

Check [[WebKitGTK]]


Performance tips
----------------

Check [[PerformanceTips]]

Further info
------------

 The following resources contain useful information:
  * All the resources available on this Wiki (look at the top-right for the index)
  * Old blog post introducing this meta-webkit layer: http://blog.neutrino.es/2015/meta-webkit-yocto-layer
