meta-webkit 
===========

This layer provides recipes of WebKit based runtimes and browsers for use with OpenEmbedded and/or Yocto.

This layer depends on:

    URI: git://git.openembedded.org/openembedded-core
    branch: master
    revision: HEAD


    URI: git://git.openembedded.org/meta-openembedded 
    branch: master
    revision: HEAD

For Yocto releases prior to thud we highly recommend users to add the meta-gstreamer1.0 layer to their distro:

    URI: https://github.com/OSSystems/meta-gstreamer1.0.git
    branch: rocko or sumo
    revision: HEAD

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
