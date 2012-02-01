There are a number of ways in which you can add libPusher to your project. This page documents how to get up and running with libPusher as quickly as possible.

## Downloading libPusher

First of all, you need to decide whether or not you want to use the latest version from source or download a pre-compiled static library. Downloading a pre-compiled static library is the quickest way to get up and running, however depending on how you manage your project (e.g. if you use [CocoaPods](https://github.com/CocoaPods/) or git submodules) you may want to use one of the alternative methods below.

## Using a pre-compiled static library

On [the project Downloads page](http://github.com/lukeredpath/libPusher/downloads), you'll find a couple of different packages to download. Most people will want to grab the latest stable release, however there is also an automated nightly build if you want to run a bleeding-edge version.

Contained within each download package are a number of static libraries and a collection of header files. For more information, read the README file contained within the download.

Most people will want to use the combined fat static library. Simply copy `libPusher-combined.a` and the contents of the `headers` directory into your Xcode project.

Under the Build Phases tab for your target, expand "Link Binary With Libraries" and if libPusher-combined.a isn't there already, click the + symbol and add it.

Finally, locate the "Other Linker Flags" build setting for your target and add `-all_load`.

You should now be able to build your project.