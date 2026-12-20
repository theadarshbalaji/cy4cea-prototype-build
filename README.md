<div align="center">

<img src="docs/banner.svg" alt="Cy4CEA prototype build simulator: seedlings in NFT channels under purple grow lights" width="100%"/>

**An interactive 3D, step-by-step plan for building the first hydroponic NFT prototype in Iowa State's Cy4CEA grow lab**

[![Open the simulator](https://img.shields.io/badge/▶%20Open%20the%20simulator-a21caf?style=for-the-badge)](https://theadarshbalaji.github.io/cy4cea-prototype-build/)

![three.js](https://img.shields.io/badge/three.js-0.160-7e22ce?style=flat-square&logo=threedotjs)
![Single file](https://img.shields.io/badge/single%20HTML%20file-no%20build%20step-16a34a?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-a21caf?style=flat-square&logo=github)

</div>

<img src="docs/step0_measure.jpg" alt="Step 0 of the simulator: the bare rack with measurement labels" width="100%"/>

## What it is

The build of the first prototype pair (two NFT cassettes at tier 3 of bay A1) is laid out as **21 steps, from site measurements to the first crop**. Each step adds its parts to a 3D model of the rack and lists:

- **Do this:** the tasks for that step
- **Check before moving on:** the acceptance test that has to pass before going further
- **Components** and **specs** used in that step, with the workplan section and target week

Step back and forth with the buttons or the **← / →** keys, drag to rotate the model, and switch between *Focus this step* and *Whole bay*. Colours show what was just added, what was built earlier, and what comes later.

<img src="docs/step20_first_crop.jpg" alt="Final step: the completed cassette pair with seedlings under lights" width="100%"/>

<div align="center"><sub>Step 20, first crop: 32 seedlings under 16 h of light, with pH and EC targets to hold for two weeks</sub></div>

## By the numbers

| | |
|---|---|
| Cassettes in the prototype | 2 (tier 3, bay A1) |
| Plants | 32 at 8 in spacing |
| Build steps | 21 (step 0 to step 20) |
| Time to first crop | about 7 weeks |

## Sources

Specs come from the Cy4CEA Assembly Guide, Build Spec and Lab Setup Workplan (rev S.3), the 18 Dec 2026 order list and prototype approval, and the Phase 1 sensing references. Values marked **≈** are approximations; the page's *Approximations* section explains each one.

## Run locally

It's one self-contained `index.html` (three.js loads from jsDelivr):

```bash
git clone https://github.com/theadarshbalaji/cy4cea-prototype-build.git
cd cy4cea-prototype-build
python3 -m http.server 8000      # then open http://localhost:8000
```

---

<sub>Built by <a href="https://www.linkedin.com/in/theadarshbalaji/">Adarsh Balaji</a>, Undergraduate Research Assistant, Translational AI Center (TrAC), Iowa State University.</sub>
