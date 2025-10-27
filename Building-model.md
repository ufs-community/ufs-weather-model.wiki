## How to build the UFS Weather Model

The most straightforward way to run the UFS WM is to use the regression testing (RT) framework. The RT framework will load modulefiles, build (compile) the desired WM configuration, and run the test(s).  

### 1) load the required modules
```
  module use modulefiles
  module load ufs_${platform}.${compiler}
```

* NOTE: On platform GAEA, you must first set up the lmod environment:
```
   source /lustre/f2/pdata/esrl/gsd/contrib/lua-5.1.4.9/init/init_lmod.sh
```
### 2) Build command, one line or multi-line

The UFS Weather Model can be built in one of several configurations see the [configuration options](https://ufs-weather-model.readthedocs.io/en/develop/ConfigParameters.html#configuration-options) in the Users Guide (UG)  for common options. The CMAKE_FLAGS environment variable specifies which configuration to build using the -DAPP and -DCCPP_SUITES variables. Users set which components to build using -DAPP. Users select the CCPP suite(s) by setting the CCPP_SUITES environment variable at build time in order to have one or more CCPP physics suites available at runtime. Multiple suites can be set. Additional variables, such as -D32BIT=ON, can be set if the user chooses.

   * export before the call to build.sh, for example: 
```
  export CMAKE_FLAGS="-DAPP=S2S -DCCPP_SUITES=FV3_GFS_v17_coupled_p8"
  ./build.sh
```
  * build using one-line command, for example:

Build the ufs-weather-model ATMW app (standalone ATM with waves):

```
    CMAKE_FLAGS="-DAPP=ATMW -DCCPP_SUITES=FV3_GFS_v17_p8" ./build.sh > output 2>&1 &
```

In each case, the executable will be build/ufs_model. The CCPP_SUITES file used must be an existing SDF. To ensure you are using a current SDF, refer to the available options in tests/rt.conf or check the files in ``ufsatm/ccpp/suites``.

## compile.sh
- File location is `ufs-weather-model/tests`
- Sets up environment variables and calls build.sh
- Used by ufs-weather-model/tests/rt.sh
- Most useful for debugging purposes, when repetitive compilation is desired for use within a sandbox (run directory).

## How to feed build options to compile.sh
- For examples, see the second column of rows that start with `COMPILE` in `ufs-weather-model/tests/rt.conf`
- Specify components to build, e.g.,
  - `-DAPP=ATM` (include ATM)  
  - `-DAPP=ATMW` (include ATM, WAVES)  
  - `-DAPP=ATMAERO` (include ATM, GOCART)  
  - `-DAPP=S2S` (include ATM, MOM6, CICE, CMEPS)
  - `-DAPP=S2SW` (include ATM, MOM6, CICE6, WAVES, CMEPS)
  - `-DAPP=S2SWA` (include ATM, MOM6, CICE6, WAVES, GOCART, CMEPS)
- Specify CCPP suite name, e.g.,
  - `-DCCPP_SUITES=FV3_GFS_v16`
  - `-DCCPP_SUITES=FV3_GFS_v16_coupled_p8`
- Build in debug mode
  - `DDEBUG=ON`
- Putting build options together, e.g.,
  - `-DCCPP_SUITES=FV3_GFS_v16_coupled_p8 -DAPP=S2SWA`

 Example:

```
./compile.sh hera.intel '-DAPP=S2SWA -DCCPP_SUITES=FV3_GFS_v16_coupled_nsstNoahmpUGWPv1,FV3_GFS_v17_coupled_p8' '' YES NO 2>&1 | tee compile.log
```

This will compile the S2SWA application on Hera using the Intel compiler and two SDFs. It will clean the entire build directory prior to starting compilation, but will not clean the build directory afterwards. 



