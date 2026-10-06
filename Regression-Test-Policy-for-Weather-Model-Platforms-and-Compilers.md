The regression test policy for the UFS Weather Model (WM) follows the general principles outlined in the [Regression Test Policy for UFS Platforms and Compilers](https://github.com/ufs-community/ufs/wiki/Regression-Test-Policy-for-UFS-Platforms-and-Compilers). The details for the UFS Weather Model are outlined below.

Currently, the UFS WM supports the Tier-1 platforms listed below. 

# Tier-1 platforms
Note that EPIC program support for Jet has ended. See the announcement [here](https://github.com/ufs-community/ufs-weather-model/discussions/2593). Additionally, support for Gaea C5 has ended. 

| Platform  | Responsibility for tests | Test coverage | Status |
| ----------| ------------------------ | ------------- | ------ |
| NOAA WCOSS2 with default Intel 19 software stack | EMC | EMC-PROD tests (rt.conf) | Implemented |
| NOAA RDHPC **Ursa** with default Intel OneAPI 2024.2.1 software stack| EPIC/EMC | EMC-PROD tests (rt.conf) | Implemented |
| NOAA RDHPC **Ursa** with GNU 12.4.0 software stack | EPIC/EMC | EPIC/EMC-PROD tests (rt.conf) | Implemented |
| NOAA RDHPC **Hercules** with default Intel 2021.9.0 software stack| EPIC/EMC | EMC-PROD tests (rt.conf) | Implemented |
| NOAA RDHPC **Hercules** with GNU 12.2.0 software stack | EPIC/EMC | EPIC/EMC-PROD tests (rt.conf) | Implemented |
| NOAA RDHPC **Gaea (C6)** with default Intel 2023.2.0 software stack | EPIC/EMC | EMC-PROD tests (rt.conf) | Implemented |
| MSU **Orion** with default Intel 2021.9.0 software stack | EPIC/EMC | EPIC/EMC-PROD tests (rt.conf) | Implemented |
| AWS with docker container using GNU 9.3.0 software stack | EPIC/EMC | EMC-PROD tests (rt.conf) | Implemented |

# Status of supported software library stack 
| Platforms   | WCOSS2          | Ursa                  | Hercules     | Gaea             | Orion      | AWS   |
| :---        | :---            | :---                  | :---         | :---             | :---       | :---  |
| Compiler    |Intel 19.1.3.304 | Intel OneAPI 2024.2.1 |Intel 2021.9.0| Intel 2023.2.0   |intel 2021.9.0| GNU 9.3.0 |
| MPI         |cray mpich 8.1.12| impi 2021.13          | impi 2021.9.0| Cray MPICH 8.1.25|impi 2021.9.0 |     |
| Python      |3.12.0           | 3.9.2                 | 3.9.12       | 3.9.12           |3.9.7         |     |      
| Compiler    |                 | GNU 12.4.0            | GNU 12.2.0   |                  |              |     |
| MPI         |                 | openmpi 4.1.6         |mvapich2 2.3.7|                  |              |     |
| Python      |                 | 3.9.2                 |              |                  |              |     |

For the most recent modules used in the UFS WM, refer to the [ufs_common.lua](https://github.com/ufs-community/ufs-weather-model/blob/develop/modulefiles/ufs_common.lua) modulefile. Individual machine [modulefiles](https://github.com/ufs-community/ufs-weather-model/tree/develop/modulefiles) will contain overrides for specific platforms of interest. 

# Tier-2 platforms

| Platform  | Responsibility for tests | Test coverage | Status |
| ----------| ------------------------ | ------------- | ------ |
| NCAR CISL **Derecho** with default Intel 2021.10.0 software stack | EPIC/EMC | EMC-PROD tests (rt.conf) | Implemented |

# Tier-3 platforms

| Platform  | Responsibility for tests | Test coverage | Status |
| ----------| ------------------------ | ------------- | ------ |
| Linux platforms with GNU 9.1.0 compiler and MPICH 3.3.1 MPI library (cloud platforms?) | TBD | TBD | Implemented |
| Linux platforms with Intel 19 compiler and MVAPICH2 2.3.2 MPI library (cloud platforms?) | TBD | TBD | Implemented |
| macOS platforms with LLVM clang 9.x.y + GNU gfortran 9.m.n compiler and mpich 3.r.s MPI library | TBD | TBD | Implemented |
| macOS platforms with GNU gcc+gfortran 9.x.y and mpich 3.r.s MPI library | TBD | TBD  | Implemented |

# Tier-4 platforms

* Linux platforms with other combinations and/or other versions of the Intel or GNU compiler and MPI libraries than those listed above.
* NAG compiler.
* clang/flang compiler: currently an open source development, the flang compiler is designed as a Fortran front-end for the LLVM clang compiler and may provide an interesting alternative in the future if/once matured (see [this link](https://github.com/flang-compiler/flang/wiki/Roadmap) for more information)

