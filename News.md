### 20210514

PR#534 was merged to the ufs-weather-model repository to speed up compiling the model executable. The FMS submodule has been moved out of the ufs-weather-model repository, it is built as a library and used as a prebuilt library in ufs-weather-model build system. This code update significantly reduced the compile time in many UFS applications.   

Developers are encouraged to merge their branches to the top develop branch to take advantage of this new feature.  Currently the FMS library is available on the tier-1 UFS support platforms and tier -2 NCAR cheyenne system. Developers using these systems should be able to build the model after the merge without additional code changes. Developers using other platforms will need to build the FMS library before building the model executable.

### 20200717

To report a bug or start a new feature, please click on new issue and two issue templates will show up. Please follow the relevant tabs to fill up the details.

* Template for pull request is available. Please fill in information when creating pull request.