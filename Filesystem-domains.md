A Talisker system consists of a number of distinct _filesystem domains_: each conforms to the same basic structure, but enforces a separation between resources from different origins.

## Contents

* [Available domains](#Available-domains)
  * [`/Talisker`](#System-domain)
  * [`/Local`](#Local-domain)
  * [User domains](#User-domains)
  * [`/Network`](#Network-domain)
  * [`/Developer`](#Developer-domain)
  * [`/Start-up`](#Start-up-domain)
* [Domain structure](#Domain-structure)
* [Non-domain locations](#Non-domain-locations)

## Available domains

### System domain

The system domain, `/Talisker`, contains resources which form part of the distributed Talisker system itself. This domain may be mounted from a read-only filesystem; other than package updates, no users or applications should ever write to the system domain.

`Start-up.app` ensures that `/Talisker` exists as a symbolic link to the corresponding directory on the mounted start-up volume.

### Local domain

The local domain, `/Local`, contains resources which are not provided as part of Talisker but should be available system-wide. This includes third-party applications, shared media, common desktop wallpaper, and so on. The local domain is also used to store system-wide settings and configuration information. Initially the local domain contains a number of placeholder directories which can be populated by an administrator.

`Start-up.app` ensures that `/Local` exists as a symbolic link to the corresponding directory on the local volume (which is typically, but may not be, the start-up volume).

### User domains

User domains, typically `/Users/_name_` for a local user, contain per-user configuration, applications, media, and other resources. The path of a user's domain is their home directory.

### Network domain

The network domain provides resources which are shared over a local network. By default only placeholders are provided which can be used as mount points for network shares.

`Start-up.app` ensures that `/Network`, as well as `/Network/Applications` and `/Network/Library`, exist as directories ready for use as mount-points.

### Developer domain

The [developer domain](https://github.com/TaliskerPlatform/Developer), `/Developer`, contains Talisker developer tools, applications, frameworks, documentation, and so on. As with the system domain, `/Developer` may be part of a read-only filesystem, and third-party components should not be installed there (use the user, local or network domains instead, as appropriate).

A `/Developer` link is *not* created automatically at boot by `Startup.app`. Instead, the Developer Toolkit personality creates it at pre-activation time (which, depending upon configuration, may be during system start-up, or later on-demand).

### Start-up domain

The start-up domain, `/Start-up`, contains any applications (specifically, `Start-up.app`), kernel extensions, and failsafe tools which are required to mount the start-up volume and launch the Talisker userland.

The contents of the start-up domain are included in the start-up archive, a RAM disk image containing a bootable root filesystem.

As the start-up domain is part of the root RAM disk, modifications to `/Start-up` will not persist beyond reboots. Instead, a new start-up archive must be created and the system booted with that instead.

## Domain structure

Each filesystem domain consists of the same basic filesystem layout, although typically subdirectories will only be present when they are not empty.

* _Domain_
  * `Applications`
    * `Demos`
    * `Games`
    * `Utilities`
  * `Cloud` <sub>[3](#note3)</sub>
  * `Desktop` <sub>[1](#note1)</sub>
  * `Downloads` <sub>[1](#note1)</sub>
  * `Documents` <sub>[1](#note1)</sub>
  * `Documentation`
    * `Manual Pages`
  * `Library`
    * [`BuildScripts`](https://github.com/TaliskerPlatform/Developer/tree/develop/Library/BuildScripts)
    * `Color Schemes`
    * `Color Palettes`
    * `Containers`
    * `Displays`
    * `Databases`
    * [`Desktop Pictures`](https://github.com/TaliskerPlatform/DesktopPictures)
    * `Extensions`
    * [`Frameworks`](https://github.com/TaliskerPlatform/Frameworks)
    * [`Fonts`](https://github.com/TaliskerPlatform/Fonts)
    * [`Icons`](https://github.com/TaliskerPlatform/Icons)
    * `Input Methods`
    * `Kernels`
      * `Linux.kernel`
      * `NetBSD.kernel`
      * `Odin.kernel`
    * `Keyboard Layouts`
    * `Keyrings`
    * [`M4`](https://github.com/TaliskerPlatform/Developer/tree/develop/Library/M4)
    * [`Personalities`](https://github.com/TaliskerPlatform/Personalities)
    * `Printers`
    * `Preferences`
    * `Platforms`
    * [`Sounds`](https://github.com/TaliskerPlatform/Sounds)
    * `Startup Archives` <sub>[2](#note2)</sub>
    * `Toolchains`
    * [`User Pictures`](https://github.com/TaliskerPlatform/UserPictures)
    * `User Template`
  * `Media` <sub>[1](#note1)</sub>
  * `Public` <sub>[1](#note1)</sub>
    * `Drop box`
  * [`Stationery`](https://github.com/TaliskerPlatform/Stationery)
  * `Tools`
    * _`(target system)`_

Notes:

1. <a id="note1"></a>Only generally applicable to the user or local domains.
2. <a id="note2"></a>_Not_ applicable to the user domain.
3. <a id="note3"></a>Only applicable to the user domain.

## Non-domain locations

Some directories exist separately from the filesystem domains described above:

* `/Devices`: contains device nodes
* `/Volumes`: contains mount points
* `/Caches`: contains transient and persistent caches
* `/Users`: contains home directories (which are themselves [user domains](#User-domains))

Personalities may create their own directories and symbolic links as part of their activation processes.