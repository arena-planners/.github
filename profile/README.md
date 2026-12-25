# Arena Planners

Navigation planners for [Arena](https://github.com/voshch/Arena), each in its own environment.

<a href="https://github.com/arena-planners/arena_planners#data-flow">
<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arena-planners/arena_planners/charts/flow-phone-dark.svg">
<source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/arena-planners/arena_planners/charts/flow-phone-light.svg">
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arena-planners/arena_planners/charts/flow-dark.svg">
<img src="https://raw.githubusercontent.com/arena-planners/arena_planners/charts/flow-light.svg" width="100%" alt="Data flow of arena_planners: sources, observations, bridge, planners, actions, robot">
</picture>
</a>

Code: [observations](https://github.com/arena-planners/arena_planners/blob/jazzy/arena_planners/arena_planners/observations), [people tracking](https://github.com/arena-planners/arena_planners/blob/jazzy/arena_planners/arena_planners/people_tracker.py), [social cost](https://github.com/arena-planners/arena_planners/blob/jazzy/arena_social_cost_layer), [bridge](https://github.com/arena-planners/arena_planners/blob/jazzy/arena_planners/arena_planners/bridge), [planner SDK](https://github.com/arena-planners/arena_planners/blob/jazzy/arena_planners/arena_planners/sdk.py), [trace](https://github.com/arena-planners/arena_planners/blob/jazzy/arena_planners/arena_planners/trace.py)

```sh
arena feature planners add drlvo
arena launch robot.planner:=drlvo
```

## Crowds

| Planner | Paper | Input | Output |
| :-- | :-- | :-- | :-- |
| [**HMPNav**](https://github.com/arena-planners/hmpnav) | [HRI 2026](https://arxiv.org/abs/2601.09856) | lidar, people | differential |
| [**HEIGHT**](https://github.com/arena-planners/height) | [T-ASE 2026](https://arxiv.org/abs/2411.12150) | lidar, people | differential |
| [**GenSafeNav**](https://github.com/arena-planners/gensafenav) | [CoRL 2025](https://arxiv.org/abs/2508.05634) | people | omnidirectional |
| [**CrowdSurfer**](https://github.com/arena-planners/crowdsurfer) | [ICRA 2025](https://arxiv.org/abs/2409.16011) | lidar, people | differential |
| [**HeR-DRL**](https://github.com/arena-planners/her-drl) | [RA-L 2025](https://arxiv.org/abs/2403.10083) | people | differential |
| [**SCOPE**](https://github.com/arena-planners/scope) | [T-RO 2025](https://arxiv.org/abs/2407.00144) | lidar | differential |
| [**SICNav**](https://github.com/arena-planners/sicnav) | [T-RO 2024](https://arxiv.org/abs/2310.10982) | people, walls | differential |
| [**AttnGraph**](https://github.com/arena-planners/attngraph) | [ICRA 2023](https://arxiv.org/abs/2203.01821) | people | omnidirectional |
| [**NaviSTAR**](https://github.com/arena-planners/navistar) | [IROS 2023](https://arxiv.org/abs/2304.05979) | people | omnidirectional |
| [**DRL-VO**](https://github.com/arena-planners/drlvo) | [T-RO 2023](https://arxiv.org/abs/2301.06512) | lidar, people | differential |
| [**CD-SARL**](https://github.com/arena-planners/cd-sarl) | [NeurIPS workshop 2023](https://arxiv.org/abs/2308.14947) | people | omnidirectional |
| [**RL-RVO**](https://github.com/arena-planners/rlrvo) | [RA-L 2022](https://arxiv.org/abs/2203.10229) | people | differential |
| [**DS-RNN**](https://github.com/arena-planners/dsrnn) | [ICRA 2021](https://arxiv.org/abs/2011.04820) | people | differential |
| [**NavRep**](https://github.com/arena-planners/navrep) | [ICRA 2021](https://arxiv.org/abs/2012.04406) | lidar | omnidirectional |
| [**CoHAN (HATEB)**](https://github.com/arena-planners/hateb) | [IROS 2021](https://doi.org/10.1109/IROS51168.2021.9636613) | people, costmap | Nav2 controller |
| [**KDMA**](https://github.com/arena-planners/kdma) | [IROS 2021](https://arxiv.org/abs/2103.10000) | people | omnidirectional |
| [**GA3C-CADRL**](https://github.com/arena-planners/cadrl) | [IROS 2018](https://arxiv.org/abs/1805.01956) | lidar, people | differential |

## Camera

| Planner | Paper | Input | Output |
| :-- | :-- | :-- | :-- |
| [**SocialNav**](https://github.com/arena-planners/socialnav) | [CVPR 2026](https://arxiv.org/abs/2511.21135) | RGB | waypoints |
| [**NavDP, X-NavDP**](https://github.com/arena-planners/navdp) | [ICRA 2026](https://arxiv.org/abs/2505.08712), [arXiv 2026](https://arxiv.org/abs/2607.28560) | RGB, depth | waypoints |
| [**CityWalker**](https://github.com/arena-planners/citywalker) | [CVPR 2025](https://arxiv.org/abs/2411.17820) | RGB | waypoints |
| [**X-Mobility**](https://github.com/arena-planners/xmobility) | [ICRA 2025](https://arxiv.org/abs/2410.17491) | RGB, route | differential |
| [**ViPlanner**](https://github.com/arena-planners/viplanner) | [ICRA 2024](https://arxiv.org/abs/2310.00982) | RGB, depth | waypoints |
| [**iPlanner**](https://github.com/arena-planners/iplanner) | [RSS 2023](https://arxiv.org/abs/2302.11434) | depth | waypoints |

## Language

| Planner | Paper | Input | Output |
| :-- | :-- | :-- | :-- |
| [**OmniVLA**](https://github.com/arena-planners/omnivla) | [ICRA 2026](https://arxiv.org/abs/2509.19480) | RGB, text, goal pose | waypoints |
| [**OmniVLA-edge**](https://github.com/arena-planners/omnivla-edge) | [ICRA 2026](https://arxiv.org/abs/2509.19480) | RGB, text, goal pose | differential |
| [**StreamVLN**](https://github.com/arena-planners/streamvln) | [ICRA 2026](https://arxiv.org/abs/2507.05240) | RGB, text | discrete steps |
| [**Uni-NaVid, NaVid**](https://github.com/arena-planners/navid) | [RSS 2025](https://arxiv.org/abs/2412.06224), [RSS 2024](https://arxiv.org/abs/2402.15852) | RGB, text | discrete steps |
| [**NaVILA**](https://github.com/arena-planners/navila) | [RSS 2025](https://arxiv.org/abs/2412.04453) | RGB, text | discrete steps |
| [**&pi;0.5**](https://github.com/arena-planners/pi05) | [arXiv 2025](https://arxiv.org/abs/2504.16054) | RGB, text | velocity sequence |
| [**CMA**](https://github.com/arena-planners/cma) | [ECCV 2020](https://arxiv.org/abs/2004.02857) | RGB, depth, text | discrete steps |

## Add a planner

[Template](https://github.com/arena-planners/template#new-planner) | [Contract](https://github.com/arena-planners/arena_planners/blob/jazzy/planners/README.md) | [SDK](https://github.com/arena-planners/arena_planners) | [People detectors](https://github.com/arena-planners/arena_planners#people-perception) | [Docs](https://docs.arena-rosnav.org/en/latest/arena_planners/) | [Robots](https://github.com/arena-robots) | [Arena](https://github.com/voshch/Arena)
