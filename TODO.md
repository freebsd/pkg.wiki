**This brain dump is courtesy of bapt from AsiaBSDCon 2016**

## Duplicate package handling for the Kernel
_brd@ is looking at this one_
- pkg.conf:
	- duplicatenumber: 2
	- duplicate: { FreeBSD-kernel-*: 3, clibs: 5 }
- Drop unique index on packages(name) or make it on name,version
- annotation saveme
- Upgrade:
	- get_local_pkg()
		- check saveme
		- ensure only one
	- in summary: check for saveme annotation, change to install
- pkg_add()
	- check for saveme annotation, remove upgrade flag



## Automatic CompatX
- manifest has provided libs, see pkg-shlib(8)
- generate new pkg for pkg-compat-version with just the .so.X
	- flag new package as automatic




## Transaction Pkg install: pkg_add.c: do_extract()
- Tar loop
	- Check sha from new package (if no change skip, check creds & save)
	- Extract to randomname.file
	- Track file and randomname.file
	- Set creds
	- if control-c (remove randomname.file)
- Permission set loop
	- Rename into place
	- Set chflags