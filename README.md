<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Ben%20Gershenovich&fontSize=62&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Math%20and%20Computer%20Science%20at%20Boston%20University&descAlignY=58&descSize=20" width="100%" alt="Ben Gershenovich: Math and Computer Science at Boston University"/>

<a href="https://github.com/benjivolt"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=2600&pause=900&color=36BCF7&center=true&vCenter=true&width=720&lines=Full-stack+developer%3A+React%2C+Node%2C+FastAPI;Building+AI+tools+with+MediaPipe+and+LLM+APIs;Modeling+epidemics+and+hospital+networks;B.A.+Math+%26+CS+%40+Boston+University+%2730" alt="Full-stack developer, AI tools, epidemic and hospital-network modeling, B.A. Math and CS at Boston University"/></a>

<p>
  <a href="https://rapidroutines.org"><img src="https://img.shields.io/badge/RapidRoutines-rapidroutines.org-1f6f9f?style=for-the-badge" alt="rapidroutines.org"/></a>
  <a href="https://resilinet-gztw.onrender.com/"><img src="https://img.shields.io/badge/ResiliNet-live%20demo-2c5364?style=for-the-badge" alt="ResiliNet live demo"/></a>
  <a href="https://www.bgcalisthenics.com/"><img src="https://img.shields.io/badge/BG%20Calisthenics-website-203a43?style=for-the-badge" alt="bgcalisthenics.com"/></a>
</p>

</div>

##  About me

```python
class Ben:
    school    = "Boston University, B.A. Mathematics & Computer Science (2030)"
    based_in  = "Boston, MA"
    building  = ["RapidRoutines", "Catalyst Propagation Agent", "ResiliNet"]
    interests = ["full-stack apps", "applied ML", "math modeling", "calisthenics"]

    def now(self):
        return "Open to software engineering and CS + math roles"
```

I build web apps and AI tools end to end, from the database and API to the interface people use. Most of my projects start from something I care about outside of code: calisthenics, biotech, and public health.

##  Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [ResiliNet](https://github.com/benjivolt/resilinet)
<a href="https://github.com/benjivolt/resilinet"><img src="assets/resilinet.gif" width="100%" alt="ResiliNet stepping through eight simulated weeks of an outbreak in Boston"/></a>

**When one hospital fills up, who loses access to care?** Outbreak-surge simulator for 230 Boston census tracts and 9 hospitals, built at the BU Spark! DS+X Hackathon 2026. I built the weekly SEIR bed-need pipeline, distance-weighted hospital allocation with overflow rerouting, and the closure and bed-cut scenarios.

[▶ Live demo](https://resilinet-gztw.onrender.com/) · [Demo video](https://youtu.be/zNkBcC58YjI) · [Code](https://github.com/benjivolt/resilinet)

`Python` `NumPy` `SciPy` `FastAPI` `SvelteKit` `Docker`

</td>
<td width="50%" valign="top">

### [RapidRoutines](https://github.com/benjivolt/rapidroutines)
<a href="https://rapidroutines.org"><img src="assets/rapidroutines.jpg" width="100%" alt="RapidRoutines home page: a 3D figure squats while the page counts the rep and reads the knee angle"/></a>

**Free camera coach for bodyweight training, with 300+ users.** RepBot counts and scores reps for 30 exercises, HoldBot times 9 skill holds and stops the clock when your position breaks, and Mobility Scan runs 6 joint tests. After each set the coach finds the rep where form broke and sets your next target. MediaPipe pose tracking runs in the browser, so video never leaves the device, and the homepage demo is a live Three.js figure. Featured in Newton Beacon and Fig City News.

[Live site](https://rapidroutines.org) · [Code](https://github.com/benjivolt/rapidroutines)

`React` `Three.js` `MediaPipe` `Node.js` `Express` `MongoDB` `Gemini API`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Catalyst Propagation Agent](https://github.com/benjivolt/catalyst-propagation-agent)

**Biotech news monitor that traces read-through.** Polls SEC EDGAR, FDA, ClinicalTrials.gov, PubMed and news for trial readouts, FDA decisions and deals, then reports how each event reads through to the drug target, the indication and peer companies. Every claim is tied to a quoted source.

```mermaid
flowchart LR
  A[7 sources] --> B[Detector]
  B --> C[Adaptive scheduler]
  C --> D[LLM analysis]
  D --> E[Evidence checks]
  E --> F[Human review]
  F --> G[Alerts]
```

`Python` `FastAPI` `SQLite` `OpenAI API` `pytest` `Docker`

</td>
<td width="50%" valign="top">

### [Inverted Balance](https://github.com/benjivolt/inverted-balance)
<a href="https://github.com/benjivolt/inverted-balance"><img src="assets/inverted-balance.jpg" width="100%" alt="Inverted Balance: seven moments of a handstand spread out in time, with the tracked hands, shoulders, hips and center of mass"/></a>

**Is a handstand really one stiff piece?** My own research paper. It splits the sway of a handstand between the hands and the shoulders with one phone video, and compares each hold with 500 made up stiff bodies. My shoulders kept moving by 1 to 2 degrees, and in most holds the trunk did not go along with the arms.

[Read the paper](https://github.com/benjivolt/inverted-balance/blob/main/paper/main.pdf) · [Code](https://github.com/benjivolt/inverted-balance)

`Python` `MediaPipe` `OpenCV` `NumPy` `SciPy` `PyVista`

</td>
</tr>
</table>

**Smaller projects:** [SkillMax](https://github.com/benjivolt/trying_flutter) (Flutter and Firebase prototype) · [exercise pose dataset](https://github.com/benjivolt/exercises) (labeled MediaPipe poses for rep counting)

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,js,html,css,react,nodejs,express,svelte,tailwind,vite,flutter&perline=11" alt="Python, JavaScript, HTML, CSS, React, Node.js, Express, Svelte, Tailwind, Vite, Flutter"/>
  <br/>
  <img src="https://skillicons.dev/icons?i=fastapi,mongodb,sqlite,firebase,docker,git,github,githubactions,vscode,linux&perline=10" alt="FastAPI, MongoDB, SQLite, Firebase, Docker, Git, GitHub, GitHub Actions, VS Code, Linux"/>
</p>

| | |
|---|---|
| **Languages** | Python, JavaScript, SQL, HTML/CSS, Dart |
| **Frameworks** | React, Node.js, Express, FastAPI, SvelteKit, Tailwind CSS, Flutter |
| **Data & AI** | NumPy, SciPy, pandas, MediaPipe, ResNet-18, OpenAI and Gemini APIs, MongoDB, SQLite |
| **Math & modeling** | SEIR epidemic models, Bayesian MAP estimation, probability calibration, dependency networks |
| **Tooling** | Git, GitHub Actions, Docker, pytest, Render |

## 🐍 Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/benjivolt/benjivolt/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/benjivolt/benjivolt/output/github-snake.svg"/>
  <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/benjivolt/benjivolt/output/github-snake.svg"/>
</picture>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=110&section=footer" width="100%" alt=""/>
