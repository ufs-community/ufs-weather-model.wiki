## Prerequisites
-  NCEPLIBS and third party libraries need to be installed on the new platform
-  An example can be seen [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files) for `Expanse intel`
 
## Files to be changed/added
### ufs-weather-model
- `modulefiles/ufs_<machine>.<compiler>`, an example can be seen [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files#diff-2a13f49f29662cc97229cdcc2b69668980b9920e4b6ddb08b4796d7e1f2d3503)
- `modulefiles/ufs_<machine>.<compiler>_debug`, an example can be seen [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files#diff-56c125efa63b947b04bbd789cc57a3d3fbd1661d980f57f045de33f04433ff06)
- `cmake/configure_<machine>.<compiler>.cmake` if necessary, an example can be seen [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files#diff-2a13f49f29662cc97229cdcc2b69668980b9920e4b6ddb08b4796d7e1f2d3503)
- `tests/detect_machine.sh`, an example can be seen [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files#diff-ba51bc885d1d3ab974294b540115871708f266e15ec6d7dee5df104000fd24ce)
- `tests/default_vars.sh`, an example is [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files#diff-f210e8888fa80a62c647407f0a53a367f0a2f92ed00129246e2e5258166333a8)
- `tests/fv3_conf/fv3_(job scheduler).IN_<machine>`, an example can be seen [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files#diff-8373c85ad3ab3826643162c7559aee78838fbea0d8c55f8b90309012624d04ae)
- `tests/rt.sh`, an example can be seen [here](https://github.com/ufs-community/ufs-weather-model/pull/850/files#diff-953c07cd9162aeb534aa2c0a5f579e3bd5c037ea9c1ffb5870845f3432ccc5f0)

### WW3
- `WW3/model/esmf/Makefile`
- `WW3/model/bin/w3_setup`
- `WW3/model/bin/cmplr.env`
- An example can be seen [here](https://github.com/NOAA-EMC/WW3/pull/485/files) for `Expanse`

### NEMS
- `NEMS/src/conf/module-setup.sh.inc`
- `NEMS/src/conf/module-setup.csh.inc`
- An example can be seen [here](https://github.com/NOAA-EMC/NEMS/pull/110/files) for `Expanse`