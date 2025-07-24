General

  - Checkout the packages/xpce directory of the Prolog tree to the branch `sdl`
  - Install the dependencies, notably SDL3 and Cairo
  - Configure using `cmake -DEPILOG=ON ...`

Using the default setup, thus should work for first installation:

```
git clone https://github.com/SWI-Prolog/swipl-devel.git
cd swipl-devel
git submodule update --init
cd packages/xpce
git checkout sdl
cd ../..
mkdir build.epilog
cd build.epilog
../scripts/configure
ninja
```

To __update__

```
cd /path/to/swipl-devel
git pull
git submodule update
git packages/xpce
git checkout sdl
git pull
cd ../../build.epilog
ninja
```

# Platform notes

## Linux

Fedora 42 is the main development environment.

### Dependencies for linux distros with SDL3

  - Fedora (42)
    - `dnf install SDL3-devel SDL3_image-devel cairo-devel pango-devel`
  - Debian based systems (Ubuntu, Mint, ...)
    - Ubuntu 25.04 (plucky)
      - `apt-get install install libcairo2-dev libpango1.0-dev libedit-dev libsdl3-dev libsdl3-image-dev`
    - Other Debian based systems
      - `apt-get install libcairo2-dev libpango1.0-dev libedit-dev`
      - Except for some bleeding edge distros, you have to build SDL3 and SDL3_image from source (see next section).

### Porting to linux distros __without__ SDL3

This implies finding backport packages for SDL3 and SDL3_image, creating these or building the dependencies from source.   The sources are at 

  - https://github.com/libsdl-org/SDL.git
  - https://github.com/libsdl-org/SDL_image

For the _flatpak_ version, we compiled these using the following version and options.  It is advised to try to latest available release tag first.

  - SDL
    - Tag: `release-3.2.18`
    - `cmake -S . -B build -DSDL_TEST=OFF -DSDL_SHARED=ON -DCMAKE_BUILD_TYPE=Release -G Ninja`
    - `cmake --build build --parallel`
    - `cmake --install build`
  - SDL_image
    - Tag: `release-3.2.4`
    - `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DSDLIMAGE_BACKEND_IMAGEIO=ON -DSDLIMAGE_BACKEND_STB=ON -DSDLIMAGE_JPG=ON -DSDLIMAGE_PNG=ON -DSDLIMAGE_WEBP=OFF -G Ninja`
    - `cmake --build build --parallel`
    - `cmake --install build`

## MacOS

Compilation works on MacOS.  There are several problems

  - [x] Resizing the _epilog_ terminal terminal sometimes causes memory errors.  This is a bit weird as the Fedora version passes with ASAN enabled.
  - [x] The terminal content writes over the scrollbar
  - [x] The fonts look rather rough.
  - [ ] Color glyphs such as emoji are not yet supported.  Cairo does not seem to support these using Quartz as backend.
    - This holds for the Macports dependencies
    - Color glyphs work fine using the self-compiled dependencies (see `scripts/macos-deps.sh`)

### Dependencies

  - Macports
    - `port install SDL3 SDL3_image cairo pango`
  - Homebrew
    - `brew install sdl3 sdl3_image cairo pango libedit pkgconf`

## Windows

MinGW64 provides packages for SDL3, Cairo and Pango, both static and dynamic.  Note that XPCE no longer supports 32 bit platforms due to the switch to doubles as primary representation for numbers.

### Plan

  - [ ] Build XPCE for Windows
    - [x] Create build environment.  See https://github.com/SWI-Prolog/docker-swipl-build-mingw
    - [x] Use a [modified version of libedit](https://github.com/SWI-Prolog/winlibedit) to provide commandline editing
    - [x] Make xpce basics work
    - [ ] Replace poll()-based I/O stream multiplexing
      - [x] Wait on console.  Note that this can only work in raw mode and using ReadConsoleInput() as now done using the modified libedit commandline editor.
      - [x] Wait on pipes.  We need that to communicate with the Prolog threads running inside Epilog.  This is now based on named pipes using overlapped I/O.
      - [ ] Wait on sockets.
    - [ ] Replace POSIX Pty by Windows pseudo consoles
      - [x] Works when attaching a _process_ to the console.
      - [ ] It seems we cannot connect a thread to the PseudoConsole :cry: So, it seems we must
        - [x] Use pipes.  That is ok as we already have these for the PseudoConsole code.
        - [x] Connect a Prolog thread to the other side of these pipes.
        - [x] Wrap libedit into this picture.   This requires
          - [x] Make libedit read from a pipe
          - [x] Writing is probably unaffected as it uses `WriteFile()` to a `HANDLE` already
          - [x] Sync window size notion using some alternate communication.
        - [ ] Change `shell/1`, and `create_process/3` to create a PseudoConsole for the new process when running inside Epilog.
     - [ ] Checkout static linking to SDL+Cairo+Pango.

### Build instructions

Building currently only works using cross-compilation on Linux using a Docker build environment.

  - Clone https://github.com/SWI-Prolog/docker-swipl-build-mingw and build the Docker image
  - Build using the instructions there as normal.  All dependencies are now in the Docker image.

       `cp $MINGW64_ROOT/bin/*.dll src`

    
