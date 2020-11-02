This page is under construction
## build.sh
- File location is `ufs-weather-model`
- Simple wrapper that calls CMake build system

## How to build using build.sh
-

## compile.sh
- File location is `ufs-weather-model/tests`
- Sets up environment variables and calls build.sh
- Used by ufs-weather-model/tests/rt.sh

## How to feed build options to compile.sh
- For examples, see the second column of rows that start with `COMPILE` in `ufs-weather-model/tests/rt.conf`
- Specify components to build, e.g.,
  - `S2S=Y` (include MOM6, CICE, CMEPS)
  - `WW3=Y`
- Specify CCPP suite name, e.g.,
  - `CCPP=Y SUITES=FV3_GFS_2017`
  - `CCPP=Y SUITES=FV3_GFS_2017_coupled`
- Build in debug mode
  - `DEBUG=Y`
- Putting everything together, e.g.,
  - `CCPP=Y SUITES=FV3_GFS_2017_coupled S2S=Y WW3=Y`