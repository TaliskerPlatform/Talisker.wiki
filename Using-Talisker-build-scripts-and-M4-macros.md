## Using build support files from `/Developer/Library`

### Add copies of macros and auxiliary files to the local source tree

Once `TAL_*` macros have been used in `configure.ac`, you can add them to your source tree with the following (this assumes you keep your in-tree macros in an `M4` directory and your auxiliary files in `BuildScripts`):

```
$ ACLOCAL_PATH=/Developer/Library/M4 aclocal -I M4 --install
aclocal: installing 'M4/tal-domains.m4' from '/Developer/Library/M4/tal-domains.m4'
aclocal: installing 'M4/tal-m4.m4' from '/Developer/Library/M4/tal-m4.m4'
$ cp /Developer/Library/BuildScripts/tal-m4.mk BuildScripts
$ autoreconf -i
```

In future, `autoreconf` will handle this by default on a Talisker system, but for now these additional steps are necessary. You should keep these files in your source tree so that other developers don't need to run them just to get a working `configure` script.

### Enable the `m4-update` rule

The Talisker M4 macros define a Makefile fragment which helps to keep your local macros up to date with the versions in `/Developer/Library`. To use this, simply add a line to your top-level `Makefile.am` reading:

```
@tal_m4_update@
```

(You can safely add this fragment to other `Makefile.am` files as well)

### Update local copies of files from versions in `/Developer/Library`

```
$ make m4-update
tal-domains.m4: up to date
tal-m4.m4: up to date
tal-m4.mk: up to date
```