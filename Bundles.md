Talisker makes extensive use of *bundles*—filesystem directories which are intended to be treated as a self-contained unit. Talisker bundles are equivalent to (and aim to be interoperable with) bundles on macOS, iOS, GNUstep, OPENSTEP, and so on.

## Structure of a bundle

* `NAME`.`EXT`
    * `mimetype`
    * `manifest.rdf`
    * `Contents`
        * `Info.plist`
        * `PkgInfo`
        * *binary-directory*
        * `Plug-Ins`
        * `Frameworks`
        * `Resources`
        * `Versions`
            * *`Current`*
                * *binary-directory*
                * `Resources`
                * `Headers`
                * `Plug-Ins`
                * `Frameworks`
    * `META-INF`
        * `manifest.xml`
    * `Thumbnails`
        * *`Thumbnail.png`*

## Specific bundle structures

* [`.app`](.app-Bundles)
* [`.book`](.book-Bundles)
* [`.framework`](.framework-Bundles)
* [`.icon`](.icon-Bundles)
* [`.kernel`](.kernel-Bundles)
* [`.startuparchive`](.startuparchive-Bundles)
