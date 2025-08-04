General

  - This version is the only supported route for SWI-Prolog 9.3.27 and later
  - Install the dependencies, notably SDL3, Cairo and Pango
  - As of SWI-Prolog 9.3.27, the general build instructions apply again.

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

Finally, run `sudo ldconfig` to make sure the new libraries can be found.

## MacOS

Compilation on MacOS works normally.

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

### Build instructions

Building currently only works using cross-compilation on Linux using a Docker build environment.

  - Clone https://github.com/SWI-Prolog/docker-swipl-build-mingw and build the Docker image
  - Build using the instructions there as normal. 