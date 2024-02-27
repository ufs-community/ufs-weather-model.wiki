# Welcome to the UFS Weather Model wiki!

The `ufs-weather-model` repository contains the model code and external links needed to build the Unified Forecast System (UFS) atmospheric model and associated components, including the WaveWatch III model. This weather model is used in several of the UFS applications, including the Medium-Range Weather Application and the Short-Range Weather Application.

This wiki includes a [Getting Started](https://github.com/ufs-community/ufs-weather-model/wiki/Getting-Started) section that leads you through a quick example. It also includes a [Graduate Student Test](https://github.com/ufs-community/ufs-weather-model/wiki/Graduate-Student-Test%3A-Weather-Model-CCN-Experiment) based on that example. The Graduate Student Test is a way for students, postdocs and others to provide feedback on the usability of the code by running through a series of experiments and then filling out a questionnaire about the experience.

## Documentation and User Support
The UFS Weather Model (WM) User's Guide has more comprehensive information than this wiki, including links to scientific descriptions of the code and more thorough technical instructions.

Depending on what you are doing, you may need different versions of the User's Guide:

| Version | Description |
| :---    | :--- |
| [Latest]( https://ufs-weather-model.readthedocs.io/en/latest/ ) | Documentation for the head of the development. This may have gaps and errors. | 
| [Tag ufs-srw-v2.2.0-doc]( https://ufs-weather-model.readthedocs.io/en/ufs-srw-v2.2.0-doc/) | Documentation for the version of the UFS WM used in the most recent [UFS Short-Range Weather App release (v2.2.0)](https://github.com/ufs-community/ufs-srweather-app/releases/tag/ufs-srw-v2.2.0) |
| [Tag ufs-srw-v2.1.0]( https://ufs-weather-model.readthedocs.io/en/ufs-srw-v2.1.0/) | Documentation for the version of the UFS WM used in the [UFS Short-Range Weather App v2.1.0 release](https://github.com/ufs-community/ufs-srweather-app/releases/tag/ufs-srw-v2.1.0) |
| [Tag ufs-srw-v2.0.0]( https://ufs-weather-model.readthedocs.io/en/release-public-v3/) | Documentation for the version of the UFS WM used in the [UFS Short-Range Weather App v2.0.0 release](https://github.com/ufs-community/ufs-srweather-app/releases/tag/ufs-srw-v2.0.0) |
| [Tag ufs-v2.0.0]( https://ufs-weather-model.readthedocs.io/en/ufs-v2.0.0) | Documentation for the version of the UFS WM used in the [UFS Short-Range Weather App v1.0.0 release](https://github.com/ufs-community/ufs-srweather-app/releases/tag/ufs-v1.0.0) |
| [Tag ufs-v1.1.0]( https://ufs-weather-model.readthedocs.io/en/ufs-v1.1.0) | Documentation for the version of the UFS WM used in the [Medium-Range Weather App v1.1.0](https://github.com/ufs-community/ufs-mrweather-app/releases/tag/ufs-v1.1.0), the [Getting Started](https://github.com/ufs-community/ufs-weather-model/wiki/Getting-Started) section, and the [Graduate Student Test](https://github.com/ufs-community/ufs-weather-model/wiki/Graduate-Student-Test%3A-Weather-Model-CCN-Experiment). |

You can also get expert help through a user support forum set up specifically for the UFS Weather Model.

<a href="https://github.com/ufs-community/ufs-weather-model/discussions"><img width="700" alt="image_2002_wm_support_forum" src="https://user-images.githubusercontent.com/3519281/74348202-8ec1de00-4d6f-11ea-8fda-6ae11c0f080b.png"></a>

## The ufs-weather-model Hierarchical Repository Structure

The `ufs-weather-model` repository supports several UFS applications. It contains atmosphere, ocean, sea ice, NEMS data atmosphere, CDEPS, stochastic physics, CMEPS mediator and wave components along with some infrastructure components. Each of these components has its own repository. All the repositories are currently located in GitHub with public access to the broad community. Below is the `ufs-weather-model` hierarchical repository structure:

<img src='images/WMHierarchicalRepositoryStructureDiagram.png' width='75%'>

| Hierarchy of repositories        |      Authoritative repo URL      |
| :--- | :--- |
|ufs-weather-model        |              [https://github.com/ufs-community/ufs-weather-model](https://github.com/ufs-community/ufs-weather-model)|
|\|── CMEPS-interface | [https://github.com/NOAA-EMC/CMEPS](https://github.com/NOAA-EMC/CMEPS) |
|\|── fv3atm                    |        [https://github.com/NOAA-EMC/fv3atm](https://github.com/NOAA-EMC/fv3atm)|
|      └── atmos_cubed_sphere|           [https://github.com/NOAA-GFDL/GFDL_atmos_cubed_sphere](https://github.com/NOAA-GFDL/GFDL_atmos_cubed_sphere)|
|      └──  ccpp/ccpp-framework         |      [https://github.com/NCAR/ccpp-framework](https://github.com/NCAR/ccpp-framework)|
|      └── ccpp/ccpp-physics            |        [https://github.com/ufs-community/ccpp-physics](https://github.com/ufs-community/ccpp-physics)|
|\|── CDEPS-interface/CDEPS       |      [https://github.com/NOAA-EMC/CDEPS](https://github.com/NOAA-EMC/CDEPS)|
|\|── MOM6-interface/MOM6         |      [https://github.com/NOAA-EMC/MOM6](https://github.com/NOAA-EMC/MOM6)|
|\|── CICE-interface/CICE         |      [https://github.com/NOAA-EMC/CICE](https://github.com/NOAA-EMC/CICE)|
|\|── WW3                         |      [https://github.com/NOAA-EMC/WW3](https://github.com/NOAA-EMC/WW3)|
|\|── GOCART                      |      [https://github.com/GEOS-ESM/GOCART](https://github.com/GEOS-ESM/GOCART)|
|\|── HYCOM-interface/HYCOM       |      [https://github.com/NOAA-EMC/HYCOM-src](https://github.com/NOAA-EMC/HYCOM-src)|
|\|── NOAHMP-interface/NOAHMP     |      [https://github.com/NOAA-EMC/noahmp](https://github.com/NOAA-EMC/noahmp)|
|\|── stochastic_physics          |      [https://github.com/noaa-psd/stochastic_physics](https://github.com/noaa-psd/stochastic_physics)|
|\|── CMakeModules                |      [https://github.com/NOAA-EMC/CMakeModules](https://github.com/NOAA-EMC/CMakeModules)|

In the table, the left column shows the component names and the right column shows links to the components' authoritative repositories. The `ufs-weather-model` currently uses git submodules to manage the subcomponents. Developers may need to work with several components at the same time and need to get their changes committed to the components' authoritative repositories. To do that, developers need to follow the code management practices of the authoritative repositories. Once the components' authoritative repositories have been updated, the changes will be brought into the `ufs-weather-model` repository by its code managers.

### Users who only need to check out the latest code or certain tags can clone the repository without having a GitHub account:
```
% git clone https://github.com/ufs-community/ufs-weather-model
% cd ufs-weather-model
% git checkout develop (or tags)
% git submodule update --init --recursive
```
Developers who are making code changes will need to refer to the [Weather Model User's Guide](https://ufs-weather-model.readthedocs.io/en/latest/). They will need to [create a GitHub account](https://github.com/ufs-community/ufs/wiki/Creating-a-GitHub-Account-for-Development-Work) if they do not already have one.

