* `/` (Root directory) <sub>[1](#note1)</sub>
  * `Devices` <sub>[2](#note2)</sub>
  * `Caches`
  * `Developer`
  * `Local`
  * `Network`
    * `Applications`
    * `Library`
  * `Startup`: the [startup domain](Filesystem-domains) <sub>[1](#note1)</sub>
  * `Talisker`: the [system domain](Filesystem-domains) <sub>[3](#note3)</sub>
  * `Volumes`: contains mount points for available volumes <sub>[2](#note2)</sub>
    * _`(start-up volume name)`_
  * `Users`

Notes:

1. <a id="note1"></a>The initial contents of the root directory are loaded from the [Startup archive](Startup-archive).
2. <a id="note2"></a>The `Volumes`, `Devices`, and `Network` trees are created automatically at boot by `Startup.app`.
3. <a id="note3"></a>The system domain (`/Talisker`) is a symbolic link to the `Talisker` directory at the root of the start-up volume (i.e., the Talisker installation being booted), and is automatically created by `Startup.app`.