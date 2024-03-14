# WCOSS2 (Dogwood/Cactus) and Spack-Stack Library Status

| Library        | Spack-Stack (SS)    | WCOSS2           | SS_TESTING        | WCOSS2_TESTING    | SS_version available on WCOSS2? |
| -------------  | ----------------- | ---------------- | ----------------- | ----------------- | ------------------------------- |
| Spack-Stack    | 1.5.1             | N/A              | 1.6.0             | N/A               | N/A              |
| Intel          | 2022.2.0.262      | 19.1.3.304       |                   |                   | YES              |
| craype         | 2.7.13            | 2.7.13           |                   |                   | ---              |
| cray-mpich     | 8.1.9             | 8.1.12           |                   |                   | ---              |
| cmake          | 3.23.1            | 3.20.2           |                   |                   | NO               |
| jasper         | 2.0.32            | 2.0.25           |                   |                   | NO               |
| zlib           | 1.2.13            | 1.2.11           |                   |                   | NO               |
| libpng         | 1.6.37            | 1.6.37           |                   |                   | ---              |
| hdf5           | 1.14.0            | 1.14.0 (hdf5-B)  |                   |                   | ---              |
| netcdf-c       | 4.9.2             | 4.9.2 (netcdf-B) |                   |                   | ---              |
| netcdf-fortran | 4.6.0             | N/A              | 4.6.1             |                   | N/A              |
| parallelio     | 2.5.10            | 2.5.10 (pio-B)   |                   |                   | ---              |
| esmf           | 8.5.0             | 8.5.0 (esmf-B)   | 8.6.0             | 8.6.0             | ---              |
| fms            | 2023.02.01        | 2023.02.01       | 2023.04           | 2023.04           | ---              |
| bacio          | 2.4.1             | 2.4.1            |                   |                   | ---              |
| crtm           | 2.4.0             | 2.4.0            |                   |                   | ---              |
| g2             | 3.4.5             | 3.4.5            |                   |                   | ---              |
| g2tmpl         | 1.10.2            | 1.10.2           |                   |                   | ---              |
| ip             | 4.3.0             | 3.3.3            |                   |                   | NO (4.1.0 avail) |
| sp             | 2.3.3             | 2.3.3            | 2.5.0             |                   | NO (2.4.0 avail) |
| w3emc          | 2.10.0            | 2.9.2            |                   |                   | NO               |
| gftl-shared    | 1.6.1             | 1.6.1            |                   |                   | ---              |
| mapl           | 2.40.3-esmf-8.5.0 | 2.40.3 (mapl-B)  | 2.40.3-esmf-8.6.0 | 2.40.3-esmf-8.6.0 | ---              |
| scotch         | 7.0.4             | 7.0.4            |                   |                   | ---              |
| ifi            | 20230118-intel-19.1.3.304 | N/A      |                   |                   | N/A              |

## Library Testing
| Issue # | PR # | Library | Version | Stage | Notes |
| ------- | ---- | ------- | ------- | ----- | ----- |
| [2036](https://github.com/ufs-community/ufs-weather-model/issues/2036) |      | ESMF/MAPL | 8.6.0/2.40.3   | 5 |  |
| [2037](https://github.com/ufs-community/ufs-weather-model/issues/2037) |      | FMS     | 2023.04 | 5 |  |

### Notes
* Coming back from the latest outage on Acorn there were issues with regression testing the current develop branch and the last hash where Acorn was tested. We are looking into the issue. 

## Process For Libraries on WCOSS2 
1. Library request issue created in UFSWM Git
2. Request library install on Acorn through (method here)
3. Library installed on HPC-Stack on Acorn
4. Library testing with full RT suite on Acorn using HPC-Stack
5. Library install request on WCOSS2
6. New library install request package request sent to NCO/GDIT
7. New library installed on WCOSS2
8. New library tested with full RT suite on WCOSS2