This quick guide will explain the basic steps to run _rar2fs_ on Windows using _WinFSP_ and _Cygfuse_.
The instructions are written primarily for use with WinFSP and 64-bit Windows 10 but most of the guide should work also for e.g. _Dokany_ and other Windows versions, including 32-bit.

***

# Step 1. Download and install Cygwin

Download _Cygwin_ from here https://www.cygwin.com/.

You install by running _setup-x86_64.exe_ (64-bit installation) or _setup-x86.exe_ (32-bit installation).
To complete the build and run _rar2fs_ requires at least the following packages to be installed:

* automake (install wrapper + latest version)
* autoconf (install wrapper + latest version)
* binutils
* gcc-core
* gcc-g++
* make
* git
* wget

After the installation of Cygwin completes, startup the _Cygwin64_ or _Cygwin32_ _Terminal_.

# Step 2. Download rar2fs

In the _Cygwin Terminal_ run the following commands. In this and following sections the output presented are examples only. The actual output may deviate slightly but should otherwise look very similar or something is most certainly wrong.
```
$ git clone https://github.com/hasse69/rar2fs.git
Cloning into ‘rar2fs’…
remote: Counting objects: 773, done.
remote: Total 773 (delta 0), reused 0 (delta 0), pack-reused 773
Receiving objects: 100% (773/773), 548.34 KiB | 684.00 KiB/s, done.
Resolving deltas: 100% (555/555), done.
$ cd rar2fs/
$ autoreconf -fi
configure.ac:20: installing ‘config/compile’
configure.ac:8: installing ‘config/config.guess’
configure.ac:8: installing ‘config/config.sub’
configure.ac:9: installing ‘config/install-sh’
configure.ac:9: installing ‘config/missing’
Makefile.am: installing ‘./INSTALL’
Makefile.am: installing ‘config/depcomp’
```

# Step 3. Download and build UnRAR source library

From the _rar2fs_ folder run _wget_ to download the latest version of _UnRAR source_.
In the example below the latest version at that time was 5.6.5. You can find the 
most recent version here https://www.rarlab.com/rar_add.htm.
```
$ wget https://www.rarlab.com/rar/unrarsrc-5.6.5.tar.gz
–2018-09-01 13:00:18-- https://www.rarlab.com/rar/unrarsrc-5.6.5.tar.gz
Resolving www.rarlab.com (www.rarlab.com)… 5.135.104.98
Connecting to www.rarlab.com (www.rarlab.com)|5.135.104.98|:443… connected.
HTTP request sent, awaiting response… 200 OK
Length: 226296 (221K) [application/x-gzip]
Saving to: ‘unrarsrc-5.6.5.tar.gz’

unrarsrc-5.6.5.tar.gz 100%[========================================================================>] 220.99K --.-KB/s in 0.1s

2018-09-01 13:00:18 (1.73 MB/s) - ‘unrarsrc-5.6.5.tar.gz’ saved [226296/226296]
$ tar -zxf unrarsrc-5.6.5.tar.gz
$ cd unrar
$ make lib
```
After building the library, sitting in the _unrar_ folder, double check that the following file was created
```
$ ls -l libunrar.a
-rw-r--r-- 1 User None 408K Aug  8 21:34 libunrar.a
```
# Step 4. Install WinFSP and Cygfuse

Now it is time to install _WinFSP_. Download latest stable version from here https://github.com/billziss-gh/winfsp/releases and run the installer. Select both _fuse_ and _core_ for installation. The _development_ part is not needed unless you plan to write your own WinFSP enabled file systems.
From a Cygwin-terminal, change to the WinFSP cygfuse installation folder and run _install.sh_.
```
$ cd /cygdrive/c/Program\ Files\ \(x86\)/WinFsp/opt/cygfuse
$ ./install.sh
FUSE for Cygwin installed.
```
Now double check that all necessary files were installed (the below comes from a more recent version of _WinFSP_).
```
$ find / -name *fuse*
/bin/cygfuse-2.8.dll
/bin/cygfuse-3.2.dll
/lib/libfuse-2.8.dll.a
/lib/libfuse-3.2.dll.a
/lib/libfuse.dll.a
/lib/libfuse3.dll.a
/lib/pkgconfig/fuse.pc
/lib/pkgconfig/fuse3.pc
/usr/include/fuse
/usr/include/fuse/fuse.h
/usr/include/fuse/fuse_common.h
/usr/include/fuse/fuse_opt.h
/usr/include/fuse/winfsp_fuse.h
/usr/include/fuse3
/usr/include/fuse3/fuse.h
/usr/include/fuse3/fuse_common.h
/usr/include/fuse3/fuse_opt.h
/usr/include/fuse3/winfsp_fuse.h
/usr/libexec/git-core/mergetools/diffuse
/usr/bin/cygfuse-2.8.dll
/usr/bin/cygfuse-3.2.dll
/usr/lib/libfuse-2.8.dll.a
/usr/lib/libfuse-3.2.dll.a
/usr/lib/libfuse.dll.a
/usr/lib/libfuse3.dll.a
/usr/lib/pkgconfig/fuse.pc
/usr/lib/pkgconfig/fuse3.pc
```
Note that if you chose to install `Dokany` instead the set of files and their names will differ slightly.
That does not matter, `rar2fs` is clever enough to pick up the correct files automatically.
The important thing to remember here is that `WinFSP` and `Dokany` should never co-exist. Chose one or the other.
Otherwise there is a huge risk for conflicts.

# Step 5. Configure and install rar2fs
From a Cygwin-terminal enter the _rar2fs_ folder
```
$ cd rar2fs
$ ./configure --with-fuse=/usr/include/fuse
…
<lots of output>
…
configure: creating ./config.status
config.status: creating Makefile
config.status: creating config.h
config.status: executing depfiles commands
$ make
$ make install
$ which rar2fs
/usr/local/bin/rar2fs
$ rar2fs
Usage: rar2fs source mountpoint [options]
Try rar2fs -h' or rar2fs --help’ for more information.
```
Now you have a working _rar2fs_ executable possible to run from a Cygwin-terminal.
To integrate _rar2fs_ fully as a Windows (net) service you need to read up on the _WinFSP_ documentation.
But one source of information is here https://github.com/billziss-gh/winfsp/wiki/WinFsp-Service-Architecture

***

The _WinFSP/Cygwin_ build of _rar2fs_ introduces a few different mount options compared to legacy _FUSE_, most of which you normally do not need to worry about. The `rar2fs --help` command will always show the latest set of options available to you. Here is an example of the _WinFSP/Cygfuse_ specific options available at time of writing:
```
WinFsp-FUSE options:
    -o umask=MASK              set file permissions (octal)
    -o create_umask=MASK       set newly created file permissions (octal)
    -o uid=N                   set file owner (-1 for mounting user id)
    -o gid=N                   set file group (-1 for mounting user group)
    -o rellinks                interpret absolute symlinks as volume relative
    -o volname=NAME            set volume label
    -o VolumePrefix=UNC        set UNC prefix (/Server/Share)
        --VolumePrefix=UNC     set UNC prefix (\Server\Share)
    -o FileSystemName=NAME     set file system name
    -o DebugLog=FILE           debug log file (requires -d)

WinFsp-FUSE advanced options:
    -o FileInfoTimeout=N       metadata timeout (millis, -1 for data caching)
    -o DirInfoTimeout=N        directory info timeout (millis)
    -o VolumeInfoTimeout=N     volume info timeout (millis)
    -o KeepFileCache           do not discard cache when files are closed
    -o ThreadCount             number of file system dispatcher threads
```
What is important is to set the _uid_ and _gid_ to -1. This will make sure the mount is performed with credentials belonging to current user and group rather than _System_, which is otherwise the default.
Another thing to remember is how _Cygfuse_ works with mount points. If you chose to mount to a folder that folder must *not* exist under Cygwin prior to the mount (compare with Linux for which the folder must exist or else the mount will fail). It is also possible to mount to a Windows drive letter instead of a local folder. Below is an example of such a mount to drive P:
```
$ rar2fs /cygdrive/x/files/ p: -ouid=-1,gid=-1
``` 
The P: drive can now be accessed as any other drive from the Windows explorer or from _Cygwin_ as _/cygdrive/p_.

***

# Step 6. Enable rar2fs to run from Windows
It is possible to run _rar2fs_ and mount folders and/or drives directly from the Windows environment / Command Prompt. You do not need to run it through the _Cygwin_ shell. Actually, to be able to setup the Windows service and explorer integration later you must make sure _rar2fs_ can run outside of the _Cygwin_ environment. To allow this there is only one thing you need to do and that is to add the path to some required DLLs to the _Windows System Path_.

Here are a few simple steps to do that on Windows 10 and Windows 8.
1. In Search, search for and then select: _Control Panel_
2. Select _System and Security_ and then select _System_
2. Click the _Advanced System Settings_ link.
3. Click _Environment Variables_. In the section _System Variables_ (not _User Variables_), find the _Path_ environment variable and select it. Click Edit. If the _Path_ environment variable does not exist, click New. 
4. In the _Edit system variable_ (or _New system variable_) window, specify the value of the _Path_ environment variable. For a _Cywgin_ 64-bit default install, the value to add is _%SYSTEMDRIVE%\cygwin64\bin_
5. Click OK. Close all remaining windows by clicking OK.

To verify that is works, start the Windows Command Prompt (In search, search for _cmd_).
```
Microsoft Windows [Version 10.0.18362.295]
(c) 2019 Microsoft Corporation. All rights reserved.

C:\Users\User>cd c:\cygwin64\home\User\rar2fs

c:\cygwin64\home\User\rar2fs>rar2fs.exe
Usage: rar2fs source mountpoint [options]
Try `rar2fs -h' or `rar2fs --help' for more information.

c:\cygwin64\home\User\rar2fs>
```
If you get the same output as shown above when trying to execute _rar2fs.exe_ then everything is ready to go.


