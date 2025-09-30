> [!WARNING]
> Several RDHPCS had machine downtime the week of Sept. 22: 
> - **Gaea C6** (Sept. 22-24, for OS upgrade; Sept. 26 for spack-stack reinstallation)
> - **Orion/Hercules** (Sept. 23-25 for machine and filesystem maintenance)
> 
> This has slowed down WM PR testing/processing. Testing has resumed, but the Commit Queue timeline has been pushed back by approximately one week. 

# UFS Weather Model Commit Queue
* For live tracking of the commit queue schedule and review status, visit the [UFS Weather Model Project Board](https://github.com/orgs/ufs-community/projects/70/views/4).
* The issue numbers and pull request number below refer to the issues/PRs in the GitHub repository.
* We will go in order from top to bottom.
* Older PRs get priority. Special priority will be discussed bi-weekly.

## Top of commit queue (meets requirements)
| PR # | CM Assigned| Submitted by.	| Testing On | Status | New Input Data? | BL Changes? | Component/Pre-test Review | Comment |
| :--  | :---       | :---              | :---       | :---   | :---            | :---        | :---    | :---    | 
| [#2826](https://github.com/ufs-community/ufs-weather-model/pull/2826) | Fernando  |  Keston  | 09/19 | In Testing (combined into #2444) |No |Yes|   | bug fixes ww3 parallel field output     |
| [#2886](https://github.com/ufs-community/ufs-weather-model/pull/2886) | Gillian  | Mike   | 09/22 | Merged |No |Yes|   |   high priority   |
| [#2889](https://github.com/ufs-community/ufs-weather-model/pull/2889) | Jong  | Nick   | 09/23 | Merged |No |No|   |   high priority   |
| [#2406](https://github.com/ufs-community/ufs-weather-model/pull/2406) | Jong  |  Dusan  | 09/24 | Open |No |No|   |      |
| [#2660](https://github.com/ufs-community/ufs-weather-model/pull/2660) | Jong  |  Grant  | 09/25 | Open |No |Yes|   |      |
| [#2823](https://github.com/ufs-community/ufs-weather-model/pull/2823) | Gillian  |  Dustin  | 09/29 | Open |No |Yes|   |      |
| [#2880](https://github.com/ufs-community/ufs-weather-model/pull/2880) | Fernando  |  Dom  | 09/30 | Open |No |Yes|   |      |
| [#2881](https://github.com/ufs-community/ufs-weather-model/pull/2881) | Gillian  |  Dustin  | 10/01 | Open |No |Yes|   |      |
| [#2882](https://github.com/ufs-community/ufs-weather-model/pull/2882) | Fernando  |  Grant  | 10/02 | Open |No |No|   |      |

## Planned
| PR # | CM Assigned| Submitted by.	| Testing On | Status | New Input Data? | BL Changes? | Comment |
| :--  | :---       | :---              | :---       | :---   | :---            | :---        | :---    |
| [#2749](https://github.com/ufs-community/ufs-weather-model/pull/2749) |   |  Daniel  |  | Open |Yes |Yes|     weekly run   |
| [#2766](https://github.com/ufs-community/ufs-weather-model/pull/2766) |   |  Nick  |  | Open |No |No|       |
| [#2807](https://github.com/ufs-community/ufs-weather-model/pull/2807) |   |  Ufuk  |  | Open |Yes |Yes|       |

## PRs to Process/Evaluate
[Table tracking other PRs](https://github.com/orgs/ufs-community/projects/70/) and their status to prepare them for the commit queue. 