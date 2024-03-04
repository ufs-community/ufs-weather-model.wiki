# WCOSS2 (Dogwood/Cactus) and Acorn (spackstack) Library Status

| Library        | Acorn             | WCOSS2           | Acorn_TESTING | WCOSS2_TESTING    |
| -------------  | ----------------- | ---------------- | ------------- | ----------------- |
| Spack-Stack    | 1.5.1             | N/A              | 1.6.0         | N/A               |
| Intel          | 2022.2.0.262      | 19.1.3.304       |               |                   |
| craype         | 2.7.13            | 2.7.13           |               |                   |
| cray-mpich     | 8.1.9             | 8.1.12           |               |                   |
| cmake          | 3.23.1            | 3.20.2           |               |                   |
| jasper         | 2.0.32            | 2.0.25           |               |                   |
| zlib           | 1.2.13            | 1.2.11           |               |                   |
| libpng         | 1.6.37            | 1.6.37           |               |                   |
| hdf5           | 1.14.0            | 1.14.0 (hdf5-B)  |               |                   |
| netcdf-c       | 4.9.2             | 4.9.2 (netcdf-B) |               |                   |
| netcdf-fortran | 4.6.0             | N/A              | 4.6.1         |                   |
| parallelio     | 2.5.10            | 2.5.10 (pio-B)   |               |                   |
| esmf           | 8.5.0             | 8.5.0 (esmf-B)   |               | 8.6.0             |
| fms            | 2023.02.01        | 2023.02.01       | 2023.04       | 2023.04           |
| bacio          | 2.4.1             | 2.4.1            |               |                   |
| crtm           | 2.4.0             | 2.4.0            |               |                   |
| g2             | 3.4.5             | 3.4.5            |               |                   |
| g2tmpl         | 1.10.2            | 1.10.2           |               |                   |
| ip             | 4.3.0             | 3.3.3            |               |                   |
| sp             | 2.3.3             | 2.3.3            | 2.5.0         |                   |
| w3emc          | 2.10.0            | 2.9.2            |               |                   |
| gftl-shared    | 1.6.1             | 1.6.1            |               |                   |
| mapl           | 2.40.3-esmf-8.5.0 | 2.40.3 (mapl-B)  |               | 2.40.3-esmf-8.6.0 |
| scotch         | 7.0.4             | 7.0.4            |               |                   |
| ifi | 20230118-intel-19.1.3.304 | N/A |               |               |

## Acorn Testing
| Issue # | PR # | Library | Version | Stage | Notes |
| ------- | ---- | ------- | ------- | ----- | ----- |
| [2036](https://github.com/ufs-community/ufs-weather-model/issues/2036) |      | ESMF    | 8.6.0   |         | |
| [2037](https://github.com/ufs-community/ufs-weather-model/issues/2037) |      | FMS     | 2023.04 |         | |

## Process For Libraries on WCOSS2 
1. Library request issue created in UFSWM Git
1. Request library install on Acorn through (method here)
1. Library installed on HPC-Stack on Acorn
1. Library testing with full RT suite on Acorn using HPC-Stack
1. Library install request on WCOSS2
1. New library install request package request sent to NCO/GDIT
1. New library installed on WCOSS2
1. New library tested with full RT suite on WCOSS2