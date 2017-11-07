A Talisker system consists of a number of distinct _filesystem domains_: each conforms to the same basic structure, but enforces a separation between resources from different origins.

## Available domains

### System domain

The system domain, `/Talisker`, contains resources which form part of the distributed Talisker system itself. This domain may be mounted from a read-only filesystem; other than package updates, no users or applications should ever write to the system domain.

`Startup.app` ensures that `/Talisker` exists as a symbolic link to the corresponding directory on the mounted start-up volume.

## Domain structure

Each filesystem domain consists of the same basic filesystem layout, although typically subdirectories will only be present when they are not empty.

* _Domain_
  * `Applications`
    * `Demos`
    * `Games`
    * `Utilities`
  * `Desktop` <sub>[1](#note1)</sub>
  * `Downloads` <sub>[1](#note1)</sub>
  * `Documentation`
    * `Manual Pages`
  * `Library`
    * `Color Schemes`
    * `Color Palettes`
    * [`Desktop Pictures`](https://github.com/TaliskerPlatform/DesktopPictures)
    * `Extensions`
    * [`Frameworks`](https://github.com/TaliskerPlatform/Frameworks)
    * [`Fonts`](https://github.com/TaliskerPlatform/Fonts)
    * `Kernels`
      * `Linux.kernel`
      * `NetBSD.kernel`
      * `Odin.kernel`
    * `Preferences`
    * `Startup archives` <sub>[2](#note2)</sub>
  * `Media` <sub>[1](#note1)</sub>
  * `Public` <sub>[1](#note1)</sub>
    * `Drop box`
  * [`Stationery`](https://github.com/TaliskerPlatform/Stationery)
  * `Tools`
    * _`(target system)`_

Notes:

1. <a id="note1"></a>Only generally applicable to the user or local domains.
2. <a id="note2"></a>Not applicable to the user domain.