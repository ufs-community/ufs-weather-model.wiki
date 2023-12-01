# [UFS-Weather-Model] Code Development


## TABLE OF CONTENTS
* [Intro](#intro)
    * [Build Scructure and Submodules](#build-structure-and-submodules)
        * [UFS Repository Structure](#ufs-repository-structure)
        * [UFS Submodules](#ufs-submodules)
        * [Notes](#notes)
* [First step](#first-step)
* [Setting up for development](#setting-up-for-development)
    * [Before you start](#before-you-start)
    * [Why use a fork?](#why-use-a-fork?)
    * [Fork and Clone](#fork-and-clone)
    * [Checkout and update](#checkout-and-update)
    * [Creating branch and committing](#creating-branch-and-committing)
* [Building with CMake](#building-with-cmake)
    * [Why CMake?](#why-cmake?)
    * [UFS CMake Structure](#ufs-cmake-structure)
    * [Building UFS with CMake](#building-ufs-with-cmake)
    * [Adding a New Subcomponent](#adding-a-new-subcomponent)
* [Developing in subcomponents](#developing-in-subcomponents)
    * [Bringing in your changes](#bringing-in-your-changes)
* [Regression Testing](#regression-testing)
    * [Adding a new test in rt.conf](#Adding-a-new-test-in-rt.conf)
* [Pushing code and PR's](#pushing-code-and-pr's)
    * [Setting up remotes](#setting-up-remotes)
    * [Pushing Changes](#pushing-changes)
    * [Syncing latest HEAD](#syncing-latest-head)
    * [Creating GitHub Issues for UFS](#creating-github-issues-for-ufs)
    * [Pull Requests](#pull-requests)
        * [Before making a UFS PR](#before-making-a-ufs-pr)
        * [Creating a PR](#creating-a-pr)
        * [PR Labeling](#pr-labeling)
        * [Code review](#code-review)
        * [Code Commit](#code-commit)
* [Specifics for NOAA staff](#specifics-for-noaa-staff)
    * [Setting up a Github account](#setting-up-a-github-account)
* [Questions/suggestions](#questions/suggestions)
* [Documentation](#documentation)

## Introduction
The development process for the [UFS-Weather-Model] has been structured to make the best use of the tools git/github provides for code development. Here is a brief summary of what's included in this page:

* Intro
    * Repository Structure
    * Submodules
* First step
    * Creating a GitHub [Issue] for feature or bugfix
* Obtaining code and committing changes
    * Forking
    * Cloning and setup
    * Committing
* Developing in subcomponents
    * Bringing in your changes from subcomponents
* Regression Testing
    * Steps for proper regression testing
* Pushing and [PR]'s
    * Setting up remotes
    * Pushing Changes
    * Creating a [PR]
        * Before making a [PR]
        * Creating a [PR]
        * Code review
* Specifics for NOAA Staff

## Intro
### Build structure and submodules
The [UFS-Weather-Model] uses a CMake build environment which parallels well with the hierarchical code structure used in the repository.
#### UFS Repository Structure
* Model build files:
    * CMakeLists.txt -- Top level build instructions for CMake.
    * cmake/ -- Files used by CMake in building [UFS-Weather-Model].
* System setup:
    * conf/ -- model specific flag and variables for multiple machine types
    * modulefiles/ -- machine specific libraries and tools required for build.
* Testing:
    * tests/* -- Regression testing files.
* GIT specific files:
    * .gitmodules -- Defines the submodules needed for proper build of [UFS-Weather-Model].
#### UFS Submodules
* [AQM](/NOAA-EMC/AQM)
* **CDEPS-interface**
  * [CDEPS](/NOAA-EMC/CDEPS)
* [fv3atm](/NOAA-EMC/fv3atm)
  * [GFDL_atmos_cubed_sphere](/NOAA-EMC/GFDL_atmos_cubed_sphere)
  * [ccpp-framework](/NCAR/ccpp-framework)
  * [ccpp-physics](/NCAR/ccpp-physics)
  * [upp](/NOAA-EMC/UPP)
* [GOCART](/GEOS-ESM/GOCART)
* **HYCOM-interface**
  * [HYCOM](/NOAA-EMC/HYCOM-src)
* [stochastic_physics](/noaa-psd/stochastic_physics)
* [WW3](/NOAA-EMC/WW3)
* **MOM6-interface**
  * [MOM6](/NOAA-EMC/MOM6)
* **NOAHMP-interface**
  * [NOAHMP](/NOAA-EMC/noahmp)
* **CICE-interface**
  * [CICE6](/NOAA-EMC/CICE6)
* **CMEPS-interface**
  * [CMEPS](/NOAA-EMC/CMEPS)
#### Notes
* The model and its subcomponents are housed in authoritative (official) repositories. The [UFS-Weather-Model] uses git submodules to manage its subcomponents.
* All the authoritative repositories are read-only for users.
* Branches under the authoritative repositories include main develop (master) branch, production branches, and public release branches.
* Branches under the authoritative repositories are protected.

## First step
All development on the [UFS-Weather-Model] repository **MUST** have a corresponding GitHub [Issue] created. This allows the code managers and the community to discuss the proposed development importance and timeline as it fits best into our development cycle. It is possible to fix multiple issues with a single Pull Request ([PR]) which is why every [PR] must be linked with at least one issue

## Setting up for development
### Before you start
* Setup a GitHub Account. Go to https://github.com and create an account. [EMC Staff](#setting-up-a-github-account)
### Why use a fork?
* A fork is a copy of an original repository on your GitHub account. You manage your own fork.
* Forks let you make changes to a project without affecting the original repository.
* You can fetch updates from the original repository.
* You can submit changes to the original repository with [PR]'s.
* For more details, please see [Working with forks](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/working-with-forks).
### Fork and Clone
* Create a fork via github:  
    * Login to your personal GitHub account  
    * Go to the official code repository website (e.g. https://github.com/ufs-community/ufs-weather-model)
    * Click on “fork” on the top right corner.  You will see the repository in your own GitHub account.
* Cloning a repository creates a copy on to your local machine. To clone your fork:
    ```shell
    git clone https://github.com/<your_github_username>/ufs-weather-model
    cd ufs-weather-model
    ```
### Checkout and update
* Checking out the develop branch:
    ```shell
    git checkout develop
    ```
    * NOTE: You can check which branch you are using at any time by typing `git branch -a` in the top level of your repository.
* Retrieve submodule files:
    ```shell
    git submodule update --init --recursive
    ```
    * NOTE: --init will initialize any submodule you have not already initialized.
    * NOTE: --recursive will make sure to get submodules inside the submodules listed in your .gitmodules file.
### Creating branch and committing
* Creating a feature branch to make changes in:
    ```shell
    git checkout -b feature/newfeaturename
    ```
    * NOTE: We typically use feature and bugfix (i.e. feature/addfunction or bugfix/missingtags)
    * You can confirm you are using the new branch name by typing `git branch` in the top level of your repository
* Make your change or edit or fix.
* After each change or edit or fix:
    ```shell
    git add <filename(s)>
    git commit -m "Type an explanation of the change or edit or fix here"
    ```
    * NOTE: Committing after each change or edit or fix gives the code maintainers a very detailed understanding of what you're doing after you submit your [PR]. Commits are local to your machine until pushed to a repository.
## Building with CMake
### Why CMake?
* Cross-platform support
* Easy to port to newer systems
* Less maintenance (number of makefiles), etc.
* Integrated testing via ctest
* Parallel builds
* Alternative builds to GNUmake (e.g. Ninja)
* Easy to deploy packages (and find them)
* Provides compile time characteristics (e.g. compile definitions) transitively
### UFS CMake Structure
* CMake is a hierarchical structured build system
* Top-level CMakeLists.txt:
    * Contains all the instructions for the project and where to find each subcomponent
    * Typically treated as a default setup, edit build options externally
* cmake/ directory
    * Contains all compiler specific flags and definitions for the project
* Each subcomponent has their own CMakeLists.txt specific to its own build/ and cmake/ directory containing its own compiler specific flags and definitions
### Building UFS with CMake
* Model Prerequisites:
    ```shell
    MACHINE_ID=<machine>
    source ./module-setup.sh
    module use $PWD/modulefiles
    module load ufs_<machine>.<compiler> (i.e. ufs_orion.intel, ufs_hera.intel, ufs_hera.gnu)
    ```
* Setting flags:
    * Export before the call to build.sh,
    ```shell
    export CMAKE_FLAGS="-DS2S=ON -DDATM=ON"
    export CCPP_SUITES="FV3_GFS_2017_coupled,FV3_GFS_v15p2_coupled"
    ./build.sh
    ```
    * on the same line as build.sh w/o export call
    ```shell
    CMAKE_FLAGS="-DS2S=ON" CCPP_SUITES="FV3_GFS_2017_coupled,FV3_GFS_v15p2_coupled" ./build.sh
    ```
*If you edit source code files, just run the same command again. CMake does not need to be cleaned (as much).
### Adding a New Subcomponent
* Gather list of files (\<component\>_files.cmake)
    * Keep file chunks separated if they need different compile flags/definitions
* Create CmakeLists.txt
    * Add compiler specific flags (cmake/)
* Test build
    * Refer to [Building UFS with CMake](#building-ufs-with-cmake)
* Edit top-level CMakeLists.txt

## Developing in subcomponents
While developing in subcomponents, the process of forking into your account, cloning it, committing and pushing is identical to what is represented above. The steps that follow pertain to what needs to be done inside your forked [UFS-Weather-Model] repository to bring in the changes you have made to subcomponents.
### Bringing in your changes
* If you haven't cloned your fork yet using `git clone`:
    * On your fork in GitHub edit your .gitmodules file.
    * If you made changes in fv3atm that you want to bring in to test in [UFS-Weather-Model] you would edit:
        ```
        [submodule "FV3"]
        path = FV3
        url = https://github.com/NOAA-EMC/fv3atm
        branch = develop
        ```
    * such that you comment out the url and branch lines and add the appropriate information from your personal fork of fv3atm to look like this:
        ```
        [submodule "FV3"]
        path = FV3
        #url = https://github.com/NOAA-EMC/fv3atm
        #branch = develop
        url = https://github.com/<your_github_username>/fv3atm
        branch = <your branch name>
        ```
    * then `clone`, `checkout` and `submodule update` as previously instructed.
* If you have already used `clone` and `submodule update` locally:
    * You should update your .gitmodules file as instructed above.
    * cd into your FV3:
        ```cd FV3```
    * update your remotes
        ```
        git remote rename origin upstream
        git remote add origin https://github.com/<your_github_username>/fv3atm
        ```
    * checkout your branch
        ```
        git fetch origin
        git checkout origin/<your_branch_name>
        ```
        * NOTE: You can verify your branch by typing in `git branch`.

## Regression Testing
* Regression testing is your way to prove to us that the changes you are proposing through a [PR] do not change the build or operation of the model in a negative way. When development work is done, users need to sync their feature branch with the latest develop/master branch in official repository and run the regression tests:
    ```
    setenv RT_COMPILER GNU
    cd tests
    ./rt.sh -fe -l rt_gnu.conf
    ```
    * NOTE: This example is for those that are using the GNU compiler. 
* For an in-depth tutorial on Regression Testing please see the [Regression Testing](Running-regression-test-using-rt.sh) section.  

### Adding a new test in rt.conf
rt.conf contains test cases with operational or pre-operational model configurations. All the tests in rt.conf will be tested in every code update. Below are the requirements to add a feature test in rt.conf:  
*  The feature is based on the latest version of operation model and is targeting for future operational model implementation.
*  The test case has been tested successfully on the platforms developers have access to. Details on how to conduct the test and testing results should be provided in their issue or PR. 
*  The test case has been tested successfully on at least one of operational platforms and at least one NOAA R&D machine. Developers can contact UFS code managers if they don't have access to the operational or NOAA R&D platforms.
 
## Pushing code and PR's 
Once all of your commits have been completed and you've passed all the regression tests (if applicable) you will need to push those changes to your fork on GitHub inside the branch you created

### Setting up remotes
1. Check to see if you already have an origin and upstream remote location set up
    ```shell
    git remote -v
    ```
    * You should see something like the following if it is already setup correctly:
    ```shell
    upstream        https://github.com/ufs-community/ufs-weather-model (fetch)  
    upstream        https://github.com/ufs-community/ufs-weather-model (push)  
    origin  https://github.com/your_github_account/ufs-weather-model (fetch)  
    origin  https://github.com/your_github_account/ufs-weather-model (push)
    ```  
1. If you are missing upstream then you need to setup your remotes to add the authoritative repository:
    ```shell
    git remote add upstream https://github.com/ufs-community/ufs-weather-model
    ```
   Upstream remote may be used to sync your feature branch with the latest develop/master branch in official repository
1. Last you should check again to make sure your remotes look like above.
    
### Pushing Changes
* Push all your commits to your fork.
    ```shell
    git push origin feature/newfeaturename
    ```
    * NOTE: Make sure you choose the remote of origin as that is where your personal fork of the authoritative repository is.
    * NOTE: Make sure to match the branch name you created earlier (i.e. feature/newfeaturename).
### Syncing latest HEAD
1. Add a remote pointing to the authoritative repository, if you haven't done so already:
   ```shell
   git remote add upstream https://github.com/ufs-community/ufs-weather-model
   ```
2. Fetch the authoritative repository using:
   ```shell
   git fetch upstream
   ```
3. Merge the upstream/develop branch into your branch:
   ```shell
   git merge upstream/develop
   ```
4. Push back to your fork:
   ```shell
   git push origin BRANCH_NAME
   * where BRANCH_NAME is the name of the branch that you are actively working
   ```
5. Moving forward, you can use:
   ```shell
   git remote update
   ```
to update the upstream branches and resync.
### Creating GitHub Issues for UFS
* All the development work needs to have an issue associated with it.
* Two categories:
    * Please full up all the information in  the issue template
    * Bug report 
        * Please detailed description and explain why it is a bug
        * List all the steps to reproduce the case
        * If a solution is provided, please show some results (plots etc) and create a branch to show the code changes 
    * Feature request:
        * Please provide a clear and concise description of the feature
        * Please indicate the benefits of the new feature and make suggestions on who may work on it
* NO emails!
* Please provide further information if requested. Issues will be closed if no response for three months


### Pull Requests
A [PR] tells the code managers that your code changes from your feature branch are ready to be merged into the develop branch in the official repository. Users need to make a [PR] for each of the repository that you changed in the .gitmodule. You can start from the subcomponent repository, then make [PR] to each repository up to the [UFS-Weather-Model] application repository   

#### Before making a UFS PR
* Create an issue which will be resolved by the PR. This is mandatory.
* All interactions with code managers regarding the PR must occur on Github. This is mandatory.
* The user's feature branch must be up-to-date with the the corresponding branch in the authoritative repository with all of the conflicts resolved. This is mandatory.
* Regression test needs to be passed on all of the supported platforms.
    * Code manager(s) will run the regression test on the required platforms that users don’t have access to. 
    * If a user needs a test run on a system they do not have access to, then please note this in the PR. 
* It is strongly encouraged that developers create a new regression test for any feature added and test with utest for reproducibility besides running regression test 

#### Creating a PR
* Go to the your_github_account repository, choose your branch, then click on “new pull request”.
* In the next page, choose base repository and base branch. By default, PR's are based on the parent repository default branch, click “create pull request”.
* Provide a Title. If the PR is for production or release branch, put the production or release branch at the beginning of the title. E.g. “Release/public-v2: update build script.”
* Fill out the template
* Click on “Create Pull Request” or “Create Draft Pull Request” button.

#### PR Labeling
Labeling helps the code managers manage the commit queue. 
* Baseline impact : Labels of "no change" or "change"
* Category: “bug”, “feature”, “documentation”
* Status: Label of "draft", "ready for review", "ready for commit"
    * Draft : draft PR serves as notice that the PR will be ready within ~10 days. It allows the code managers to start planning the commit sequence for all upcoming PRs.  It is the responsibility of the PR author to continue to merge all commits made to develop while in Draft. It is suggested to add ‘skip-ci” in commit message to skip CI test for draft PR
    * Ready for review : The PR is open and is considered complete by the author. It is current with the develop branch for all components which are not specifically relevant to the PR. Review may lead to additional changes therefore baselines tests have not yet been run.
    * Ready for commit : The PR is has been reviewed and changes, if needed, have been made and committed. Baselines are ready to be run.


#### Code review
* Reviews allow collaborators to comment on the changes proposed in pull requests, approve the changes, or request further changes before the pull request is merged.
* Anyone with read access can review and comment on the changes it proposes.
* Developers are expected to address the comments made by the reviewers. 
* Reviewers are expected to review the code promptly so that the commit will not be delayed. 

#### Code Commit
* After the code changes are reviewed and approved by at least one code reviewer, code code can be merged.
* It is recommended that code managers also review and approve the code changes before the code is merged to the develop branch.
* A commit queue is available at: 
    * https://github.com/ufs-community/ufs-weather-model/wiki/Commit-Queue
* Developers will be contacted by the code managers when it is their turn to commit the code.

## Specifics for NOAA staff
### Setting up a Github account
* [Setting up a Github account](https://docs.google.com/document/d/1FpoMOPZnVSzGq3E5yr1oYufbw9eCnhbJEaN6lPcnk2I/edit#heading=h.t3ggfsy5fsm5)
* EMC staff can also refer to Kate Friedman’s document: [EMC GitHub Transition](https://docs.google.com/document/d/1FpoMOPZnVSzGq3E5yr1oYufbw9eCnhbJEaN6lPcnk2I/edit#heading=h.pm01yasqs65f)
    * EMC Staff can use their personal GitHub account
    * Suggested 
* [Get added to the NOAA-EMC org people list](https://docs.google.com/document/d/1FpoMOPZnVSzGq3E5yr1oYufbw9eCnhbJEaN6lPcnk2I/edit#heading=h.8w6uqmrbvpyg)
* [GitHub at EMC](https://docs.google.com/presentation/d/16XIq0mniV1JjhrxGQ2E00mFpnzd_w9CUnpaY4_Ogi2E/edit#slide=id.p)

## Questions/suggestions
Please create an [Issue] if you have any questions/suggestions.

## Documentation
[ReadTheDocs](https://ufs-weather-model.readthedocs.io/en/ufs-v1.1.0/InputsOutputs.html#model-configuration-files)

<!--- URL SHORTCUTS/LINKS HERE --->
[UFS-Weather-Model]: https://github.com/ufs-community/ufs-weather-model
[PR]: ../pulls
[Issue]: ../issues