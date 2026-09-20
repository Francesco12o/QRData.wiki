# QRData Installation Guide

Welcome to the QRData Installation Guide.

This page explains how to download, configure, build, install, and verify QRData from source.

QRData uses GNU Autotools and is designed for Unix-like systems.

## Installation Overview

The complete installation process is:

```text
Install dependencies
        |
        v
Clone QRData using HTTPS
        |
        v
Enter the QRData directory
        |
        v
Check the source tree
        |
        v
Configure the build
        |
        v
Compile QRData
        |
        v
Test the executable
        |
        v
Install QRData
        |
        v
Verify the installation
```

## Requirements

QRData requires a C development environment.

The main build requirements are:

```text
Git
C compiler
make
pkg-config
libqrencode development files
libjpeg development files
```

The optional decoder requires:

```text
zbarimg
Python 3
```

The encoder and decoder are separate components.

You can build the encoder without installing the decoder tools.

## Git

Git is required to clone the QRData repository.

Check whether Git is installed:

```bash
git --version
```

If Git is available, continue to the repository installation section.

## C Compiler

QRData is written in C.

Check for a compiler:

```bash
cc --version
```

You can also check GCC:

```bash
gcc --version
```

Clang is also suitable:

```bash
clang --version
```

At least one working C compiler is required.

## Make

The project uses Make through Automake.

Check:

```bash
make --version
```

A working Make installation is required before compiling QRData.

## pkg-config

QRData uses pkg-config to locate its external libraries.

Check:

```bash
pkg-config --version
```

The command should return the installed pkg-config version.

## libqrencode

QRData uses libqrencode to generate QR codes.

The development package is required.

Check whether pkg-config can find it:

```bash
pkg-config --modversion libqrencode
```

You can also inspect its compiler and linker flags:

```bash
pkg-config --cflags --libs libqrencode
```

If the command fails, install the appropriate libqrencode development package for your operating system.

## libjpeg

QRData uses libjpeg to create JPEG output images.

Check:

```bash
pkg-config --modversion libjpeg
```

Inspect its build flags:

```bash
pkg-config --cflags --libs libjpeg
```

If the command fails, install the appropriate JPEG development package.

## Decoder Requirements

The current QRData decoder uses `zbarimg`.

Check:

```bash
command -v zbarimg
```

The decoder also uses Python 3.

Check:

```bash
python3 --version
```

Both are required for the practical decoder workflow.

## Get the QRData Source

QRData can be obtained from its Git repository.

This guide uses HTTPS cloning.

Clone the repository with:

```bash
git clone https://github.com/Francesco12o/QRData.git
```

Git will create:

```text
QRData/
```

in the current directory.

## HTTPS Clone

The recommended clone command is:

```bash
git clone https://github.com/Francesco12o/QRData.git
```

This uses HTTPS rather than SSH.

After cloning:

```bash
cd QRData
```

## Verify the Clone

Check the repository:

```bash
git status
```

Check the current branch:

```bash
git branch --show-current
```

Check the configured remote:

```bash
git remote -v
```

The HTTPS remote should point to the QRData repository.

## Inspect the Repository

List the top-level files:

```bash
ls
```

A normal source checkout contains files such as:

```text
README.md
LICENSE
configure
configure.ac
Makefile.am
Makefile.in
aclocal.m4
config.h.in
build-aux/
m4/
api/
src/
```

## Source Directory

The main encoder source is:

```text
src/qrdata.c
```

The practical decoder is:

```text
src/decode.sh
```

The API sources are:

```text
api/libwritesimplify.c
api/libhelloworld.c
api/libzacklaunch.c
```

## Build System

QRData uses GNU Autotools.

Important build files include:

```text
configure.ac
configure
Makefile.am
Makefile.in
aclocal.m4
config.h.in
build-aux/
m4/
```

The generated `configure` script is already included in the repository.

A normal checkout therefore does not require regenerating the Autotools files before building.

## Configure

From inside the QRData directory, run:

```bash
./configure
```

The configure script checks the local build environment.

It searches for:

```text
C compiler
installation tools
pkg-config
libqrencode
libjpeg
```

If all required components are found, configuration should complete successfully.

## What Configure Does

The configuration process is approximately:

```text
./configure
    |
    +--> Detect compiler
    |
    +--> Detect installation tools
    |
    +--> Detect pkg-config
    |
    +--> Detect libqrencode
    |
    +--> Detect libjpeg
    |
    +--> Generate configuration
    |
    +--> Generate Makefiles
```

The generated configuration is then used by Make.

## Configure Output

A successful configure operation should finish without a fatal error.

It may generate files such as:

```text
config.status
config.log
config.h
Makefile
```

These are generated build files.

They are not required to be manually edited.

## Configuration Log

If configuration fails, inspect:

```bash
less config.log
```

You can also search for errors:

```bash
grep -n "error" config.log
```

The configuration log often contains more detailed information than the final configure message.

## Default Prefix

The normal Autotools installation prefix is:

```text
/usr/local
```

A default installation may therefore place:

```text
qrdata
```

under:

```text
/usr/local/bin/
```

and libraries under:

```text
/usr/local/lib/
```

## Custom Prefix

A user-local installation can be configured with:

```bash
./configure --prefix="$HOME/.local"
```

The executable will then normally be installed under:

```text
$HOME/.local/bin/
```

Libraries will normally be installed under:

```text
$HOME/.local/lib/
```

## Why Use a Custom Prefix?

A custom prefix is useful when:

- You do not want a system-wide installation.
- You do not have administrator privileges.
- You want to keep QRData inside your home directory.
- You want to test different QRData installations.
- You want to avoid modifying system directories.

## Configure for User Installation

Run:

```bash
./configure --prefix="$HOME/.local"
```

Then:

```bash
make
```

Then:

```bash
make install
```

## Check the Prefix

You can inspect the generated Makefile:

```bash
grep '^prefix' Makefile
```

The configured prefix should correspond to the value supplied to `./configure`.

## Build QRData

After configuration succeeds, compile the project:

```bash
make
```

The build compiles the main QRData encoder and the API libraries.

## Parallel Build

A parallel build can be used:

```bash
make -j4
```

or:

```bash
make -j8
```

The appropriate value depends on the machine.

For easier debugging, a normal build is sometimes preferable:

```bash
make
```

## Successful Build

A successful build should produce the QRData executable:

```text
qrdata
```

The executable is normally located in the repository's build directory.

Check:

```bash
ls -l qrdata
```

## Test the Built Executable

Before installing QRData, test the freshly built executable.

Run:

```bash
./qrdata --version
```

The current release should report:

```text
qrdata 0.1.0
```

Then:

```bash
./qrdata --help
```

If both commands work, the main executable has been built successfully.

## Test Mode

QRData provides an encoder test mode.

Run:

```bash
./qrdata INPUT -t
```

For example:

```bash
./qrdata data.zip -t
```

This checks whether the input can be processed by the encoder.

## Encode Test

After the test succeeds, perform an actual encode:

```bash
./qrdata data.zip -e -o data.jpg
```

Check the generated image:

```bash
ls -lh data.jpg
```

The resulting file is the multi-QR JPEG.

## Verbose Encoding

For more information:

```bash
./qrdata data.zip -e -o data.jpg -v
```

Verbose mode is useful while testing.

## Force Overwrite

If the output already exists, use:

```bash
./qrdata data.zip -e -o data.jpg -f
```

Without `-f`, existing output should not be overwritten unintentionally.

## Install QRData

Once the build and tests succeed:

```bash
make install
```

If the configured prefix is `/usr/local`, administrator privileges may be required.

On systems where appropriate:

```bash
sudo make install
```

Do not use `sudo` for a user-local installation.

## User-Local Installation

If you configured:

```bash
./configure --prefix="$HOME/.local"
```

install with:

```bash
make install
```

No system administrator privileges should normally be required.

## Find the Installed Executable

Run:

```bash
command -v qrdata
```

A system-wide installation may return:

```text
/usr/local/bin/qrdata
```

A user-local installation may return:

```text
/home/USER/.local/bin/qrdata
```

The exact path depends on the selected prefix.

## PATH

If QRData was installed into:

```text
$HOME/.local/bin
```

but the shell cannot find it, check:

```bash
echo "$PATH"
```

Temporarily add the directory:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then:

```bash
command -v qrdata
```

## Verify the Installed Version

Run:

```bash
qrdata --version
```

Expected:

```text
qrdata 0.1.0
```

Then:

```bash
qrdata --help
```

If these work, the installed executable is accessible.

## Verify the Executable

You can inspect the executable:

```bash
file "$(command -v qrdata)"
```

You can also inspect its runtime dependencies:

```bash
ldd "$(command -v qrdata)"
```

The exact `ldd` output depends on the operating system.

## Check for Missing Libraries

Look for:

```text
not found
```

in the `ldd` output.

For example:

```bash
ldd "$(command -v qrdata)" | grep "not found"
```

If nothing is printed, there are no dependencies reported as missing by that command.

## `/usr/local/lib`

A default installation may place QRData libraries in:

```text
/usr/local/lib
```

Inspect:

```bash
ls -la /usr/local/lib
```

The exact filenames depend on the platform and Libtool.

## Library Search Path

If a shared library is installed but the runtime linker cannot locate it, test with:

```bash
LD_LIBRARY_PATH=/usr/local/lib qrdata --version
```

For a user-local installation:

```bash
LD_LIBRARY_PATH="$HOME/.local/lib:$LD_LIBRARY_PATH" qrdata --version
```

If this works, the library exists but the runtime linker does not currently search that directory.

## Decoder Installation

The decoder is optional.

To use it, verify:

```bash
command -v zbarimg
```

and:

```bash
python3 --version
```

If both are available, continue.

## Decoder Script

The decoder is located at:

```text
src/decode.sh
```

Check its permissions:

```bash
ls -l src/decode.sh
```

If required:

```bash
chmod +x src/decode.sh
```

Then:

```bash
./src/decode.sh --help
```

## Decoder Version

Run:

```bash
./src/decode.sh --version
```

This confirms that the decoder script is executable and functioning.

## Decoder Test

After generating:

```text
data.jpg
```

run:

```bash
./src/decode.sh data.jpg -d -o recovered.zip --verify -v
```

A successful operation should report QRData decoding and CRC32 verification.

## Complete Encode and Decode Test

The complete test is:

```text
Input archive
      |
      v
QRData encoder
      |
      v
JPEG containing QR codes
      |
      v
QRData decoder
      |
      v
Recovered archive
      |
      v
Archive integrity test
```

Example:

```bash
./qrdata data.zip -e -o data.jpg
```

Then:

```bash
./src/decode.sh data.jpg -d -o recovered.zip --verify -v
```

Then:

```bash
unzip -t recovered.zip
```

## Verify a ZIP Recovery

The command:

```bash
unzip -t recovered.zip
```

tests the recovered ZIP without extracting it.

If the archive is valid, the ZIP tool should report successful testing.

This validates more than the QRData CRC alone.

## Raw QR Testing

The QRData payload can also be extracted using `zbarimg`:

```bash
zbarimg --quiet --raw --oneshot -Sbinary data.jpg > decoded.bin
```

Inspect the beginning:

```bash
xxd -l 64 decoded.bin
```

The first 34 bytes represent the QRData header.

## QRData Header Size

The QRData header is:

```text
34 bytes
```

The payload begins immediately after those 34 bytes.

For a single-chunk test, the payload can therefore be extracted with:

```bash
dd if=decoded.bin of=recovered.bin bs=1 skip=34 status=none
```

## Common Configuration Error

If `./configure` cannot find libqrencode, run:

```bash
pkg-config --modversion libqrencode
```

If this fails, the dependency is unavailable to pkg-config.

Install the correct development package and rerun:

```bash
./configure
```

## Common JPEG Error

If `./configure` cannot find libjpeg, run:

```bash
pkg-config --modversion libjpeg
```

If this fails, install the appropriate development package.

Then rerun:

```bash
./configure
```

## Dependency Path Problems

A library may exist while pkg-config cannot find it.

Check the pkg-config search path:

```bash
pkg-config --variable pc_path pkg-config
```

If a custom dependency installation provides `.pc` files elsewhere, add that directory:

```bash
export PKG_CONFIG_PATH="/custom/path/lib/pkgconfig:$PKG_CONFIG_PATH"
```

Then retry:

```bash
pkg-config --modversion libqrencode
```

## Compiler Problem

If `./configure` reports that a compiler cannot be found, check:

```bash
command -v cc
```

Then:

```bash
command -v gcc
```

Then:

```bash
command -v clang
```

At least one supported compiler must be available.

## Make Problem

Check:

```bash
command -v make
```

Then:

```bash
make --version
```

If Make is missing, install the appropriate build utility for your operating system.

## Linker Problem

If compilation succeeds but linking fails, inspect the final linker error.

Check dependency flags:

```bash
pkg-config --cflags --libs libqrencode libjpeg
```

Possible causes include:

```text
missing development package
incorrect library path
architecture mismatch
pkg-config path problem
```

## Architecture Problems

Check the operating system architecture:

```bash
uname -m
```

Check the compiler target:

```bash
cc -dumpmachine
```

External libraries must be compatible with the architecture being built.

Do not mix libraries from unrelated architectures.

## Reconfigure After Changes

If you install a missing dependency after configuration failed, rerun:

```bash
./configure
```

Then:

```bash
make
```

This allows the configuration system to detect the newly installed dependency.

## Change Installation Prefix

To change from the default prefix to a user-local prefix:

```bash
./configure --prefix="$HOME/.local"
make
make install
```

If the project was already configured with another prefix, rerunning configure with the new prefix updates the configuration.

## Clean Build

A normal clean build is:

```bash
make clean
```

Then:

```bash
make
```

This removes compiled build output and rebuilds the project.

## Rebuild

After modifying source code:

```bash
make
```

After modifying configuration:

```bash
./configure
make
```

After changing dependencies:

```bash
./configure
make
```

## Reinstall After Changes

After rebuilding:

```bash
make install
```

Then verify:

```bash
qrdata --version
```

## Uninstall

If the generated Makefiles provide the uninstall target:

```bash
make uninstall
```

Run this from the same configured build tree used for installation.

## Do Not Delete Random Files

Do not manually delete unrelated files from:

```text
/usr/local
```

or:

```text
$HOME/.local
```

unless you know exactly which files belong to QRData.

Use the generated uninstall target when available.

## Installation Checklist

Before considering QRData installed, verify:

```text
[ ] Git works
[ ] HTTPS clone works
[ ] QRData source directory exists
[ ] C compiler works
[ ] make works
[ ] pkg-config works
[ ] libqrencode is detected
[ ] libjpeg is detected
[ ] ./configure succeeds
[ ] make succeeds
[ ] ./qrdata --version works
[ ] ./qrdata --help works
[ ] test mode works
[ ] encoding works
[ ] make install works
[ ] qrdata is found in PATH
[ ] installed qrdata --version works
```

For the decoder:

```text
[ ] zbarimg is installed
[ ] Python 3 is installed
[ ] decode.sh is executable
[ ] decode.sh --help works
[ ] decode.sh --version works
[ ] QRData image can be decoded
[ ] CRC32 verification succeeds
[ ] recovered file passes its own integrity test
```

## Quick Installation

For a normal installation:

```bash
git clone https://github.com/Francesco12o/QRData.git
cd QRData
./configure
make
./qrdata --version
make install
qrdata --version
```

## Quick User Installation

For installation under your home directory:

```bash
git clone https://github.com/Francesco12o/QRData.git
cd QRData
./configure --prefix="$HOME/.local"
make
./qrdata --version
make install
export PATH="$HOME/.local/bin:$PATH"
qrdata --version
```

If required by the runtime linker:

```bash
export LD_LIBRARY_PATH="$HOME/.local/lib:$LD_LIBRARY_PATH"
```

Then:

```bash
qrdata --version
```

## Recommended First Workflow

Start with a small archive.

Build:

```bash
./configure
make
```

Check:

```bash
./qrdata --version
```

Test:

```bash
./qrdata test.zip -t
```

Encode:

```bash
./qrdata test.zip -e -o test.jpg
```

Install:

```bash
make install
```

Verify:

```bash
qrdata --version
```

Decode:

```bash
./src/decode.sh test.jpg -d -o recovered.zip --verify -v
```

Test the recovered archive:

```bash
unzip -t recovered.zip
```

## Installation Complete

At this point QRData should be installed and ready for use.

The encoder provides:

```text
binary input
    |
    v
chunking
    |
    v
QRData records
    |
    v
QR encoding
    |
    v
multi-QR JPEG
```

The optional decoder provides:

```text
multi-QR JPEG
    |
    v
QR recognition
    |
    v
QRData records
    |
    v
chunk reconstruction
    |
    v
CRC32 verification
    |
    v
original file
```

## Next Documentation

After installation, continue with:

```text
Quick Start
CLI Reference
QRData Format
Encoding
Decoding
Testing
Architecture
API Reference
Development
Troubleshooting
```

QRData is now ready to build, install, encode, decode, and verify.

**QRData 0.1.0 — installation complete.**