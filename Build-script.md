# Introduction
build is a Python script to ease keeping builds of plaso and dfVFS dependencies up to date (or in build).

# Getting the script
```
git clone https://github.com/log2timeline/l2tdevtools.git
```

Before running build make sure to customize data/projects.ini to fit your needs.

# Running the script
Make sure your build environment is set-up correct.

**TODO add test/dry run parameter to the script for this?**

## Build target: download
The download build target can be used to download the latest versions and remove older versions.

To run:
```
PYTHONPATH=. python scripts/build.py download
```

The resulting packages can be found in the current working directory.

To customize your dpkg build the following scripts can be used:
* post-download.sh; to run after the download step.

## Build target: dpkg
The dpkg build target can be used to build deb files. For this the build script uses "dpkg-buildpackage" and relies on "debhelper".

Make sure that build dependencies are installed on your build system at the moment the build script does not install these for you and the batch build will be interrupted.
```
sudo apt-get install build-essential autoconf automake autopoint libtool gettext pkg-config debhelper devscripts fakeroot quilt autotools-dev zlib1g-dev libbz2-dev libssl-dev libfuse-dev libfuse-dev python-dev python-setuptools
```

To run:
```
PYTHONPATH=. python scripts/build.py dpkg
```

To customize your dpkg build the following scripts can be used:
* prep-dpkg.sh; to run to prepare the dpkg building step, e.g. changing the changelog
* post-dpkg.sh; to run after the dpkg building step, e.g. for signing packages.

The build script expects these scripts to be located in the current working directory.

The resulting packages can be found in the current working directory.

## Build target: dpkg-source
The dpkg-source build target can be used to build source deb files. For this the build script uses "debuild" and relies on "debhelper".

To run:
```
PYTHONPATH=. python scripts/build.py dpkg-source
```

The dpkg-source build targed is similar to the dpkg build target and therefore the `prep-dpkg.sh` and `post-dpkg.sh` scripts can be used to prepare the dpkg packaging files and upload it to a PPA e.g.

prep-dpkg.sh
```
export NAME="Joachim Metz";
export EMAIL="joachim.metz@gmail.com";

PROJECT=$1;
VERSION=$2;
VERSION_SUFFIX=$3;
DISTRIBUTION=$4;
ARCHITECTURE=$5;

dch -v ${VERSION}-1${VERSION_SUFFIX}~${DISTRIBUTION} --distribution ${DISTRIBUTION} --urgency low "Modifications for PPA release."
```

post-dpkg.sh
```
PROJECT=$1;
VERSION=$2;
VERSION_SUFFIX=$3;
DISTRIBUTION=$4;
ARCHITECTURE=$5;

dput ppa:gift/testing ../${PROJECT}_${VERSION}-1${VERSION_SUFFIX}~${DISTRIBUTION}_${ARCHITECTURE}.changes
```

**Note that the source package needs to be signed and therefore a GPG key needs to be set for "${NAME} <${EMAIL}>".**

The dpkg-source option will build source dpkg packages for multiple distributions by default: trusty, precise. At the moment this is hard coded in the build script.

## Build target: git
The git build target can be used to build the source from git repositories.

**Note that this feature is still work in progress.**

## Build target: pkg
The pkg build target can be used to build Mac OS X package files. For this the build script uses "pkgbuild".

To run:
```
PYTHONPATH=. python scripts/build.py pkg
```

The resulting packages can be found in the current working directory.

## Build target: rpm
The rpm build target can be used to build rpm files. For this the build script uses "rpmbuild". 

Make sure that build dependencies are installed on your build system at the moment the build script does not install these for you and the batch build will be interrupted.

To run:
```
PYTHONPATH=. python scripts/build.py rpm
```

The resulting packages can be found in the current working directory.

## Build target: vs2008
The vs2008 build target can be used to build 32-bit Windows XP (WINVER 0x0501) compatible binaries. For this the build script uses Visual Studio 2008 and MSBuild.exe, which is part of .Net 3.5.

To run:
```
C:\Python27\python.exe scripts\build.py vs2008
```

The script looks for MSBuild in:
```
C:\Windows\Microsoft.Net\Framework\v3.5\MSBuild.exe
```

A MSI is created of the python bindings.

The resulting MSI file can be found in the current working directory but the executables are currently left in the msvscpp\Release sub directories of the individual libraries.

## Build target: vs2010
The vs2010 build target can be used to build 32-bit and 64-bit Windows Vista (WINVER 0x0600) binaries. For this the build script uses Visual Studio 2010 and MSBuild.exe, which is part of .Net v4.0.30319.5.

If you are running Visual Studio 2010 express make sure to also have Windows SDK 7.1 (for 64-bit support) installed and working.

For a 32-bit build using Visual Studio 2010 run the build script from the Visual Studio Command Prompt.

For a 64-bit build using Visual Studio 2010 run the build script from the Windows SDK 7.1 Command Prompt.

To run:
```
C:\Python27\python.exe scripts\build.py vs2010
```

The script looks for MSBuild in:
```
C:\Windows\Microsoft.Net\Framework\v4.0.30319\MSBuild.exe
```

A MSI is created of the python bindings.

The resulting MSI file can be found in the current working directory but the executables are currently left in the msvscpp\Release sub directories of the individual libraries.

### Microsoft Visual Studio 2010 express and 64-bit compilation
Microsoft Visual Studio 2010 express does not offer 64-bit compilation by default. For this you'll need to install the Windows SDK and make Visual Studio use the 64-bit MSC compiler that is included in the SDK.

Some relevant links:
* http://msdn.microsoft.com/en-us/library/vstudio/9yb4317s(v=vs.100).aspx
* http://support.microsoft.com/kb/2519277

## Build target: vs2012
The vs2012 build target can be used to build 32-bit and 64-bit Windows Vista (WINVER 0x0600) binaries. For this the build script uses Visual Studio 2012 and MSBuild.exe, which is part of .Net v4.0.30319.5.

For a 32-bit build using Visual Studio 2012 run the build script from the Visual Studio x86 Native Tools Command Prompt.

For a 64-bit build using Visual Studio 2012 run the build script from the Visual Studio x64 Cross Tools Command Prompt.

To run:
```
C:\Python27\python.exe scipts\build.py vs2012
```

The script looks for MSBuild in:
```
C:\Windows\Microsoft.Net\Framework\v4.0.30319\MSBuild.exe
```

A MSI is created of the python bindings.

The resulting MSI file can be found in the current working directory but the executables are currently left in the msvscpp\Release sub directories of the individual libraries.

## Build target: vs2013
**TODO experimental**