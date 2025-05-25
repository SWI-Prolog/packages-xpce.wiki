General

  - Checkout the packages/xpce directory of the Prolog tree to the branch `sdl`
  - Install the dependencies, notably SDL3 and Cairo
  - Configure using `cmake -DSDL=ON ...`

Using the default setup, thus should work for first installation:

```
git clone https://github.com/SWI-Prolog/swipl-devel.git
cd swipl-devel
git submodule update --init
cd packages/xpce
git checkout sdl
cd ../..
mkdir build.sdl
cd build.sdl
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
cd ../../build.sdl
ninja
```

# Dependencies

## Linux

  - Fedora (42)
    - `dnf install SDL3-devel SDL3_image-devel cairo-devel`

