## Prerequisites
-  NCEPLIBS and third party libraries need to be installed on the new platform
-  An example can be seen [here](https://github.com/ufs-community/ufs-s2s-model/pull/213/files#diff-d5a6f6c488061ae89c0bc5bf95df88ad)
 
## Files to be changed/added
### ufs-weather-model
- `modulefiles/ufs_<machine>.<compiler>`
- `modulefiles/ufs_<machine>.<compiler>_debug`
- `cmake/configure_<machine>.<compiler>.cmake` if necessary
- An example can be seen [here](https://github.com/ufs-community/ufs-s2s-model/pull/213/files) for `stampede.intel`

### WW3
- `WW3/model/esmf/Makefile`
- `WW3/model/bin/w3_setup`
- `WW3/model/bin/cmplr.env`
- An example can be seen [here](https://github.com/NOAA-EMC/WW3/pull/256/files) for `stampede`

### NEMS
- `NEMS/src/conf/module-setup.sh.inc`
- `NEMS/src/conf/module-setup.csh.inc`
- An example can be seen [here](https://github.com/NOAA-EMC/NEMS/pull/63/files) for `stampede`