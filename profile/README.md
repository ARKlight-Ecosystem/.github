<table width="100%">
<tr>
<td width="180" valign="middle" align="center">

<img src="https://raw.githubusercontent.com/ARKlight-Ecosystem/ARKlight/main/ARKlight-logo.png" alt="Rei">

</td>
<td valign="middle">
<div align="center">

# ARKlight Ecosystem

**Write Python. Ship plain dependency free Website. A ecosystem where developers work with a structured component API, while the output remains ordinary, dependency-free `Hyper Text Markup Language` `Cascading Style Sheets` `JavaScript`. and the tools that grow around it.**

Motto: **Write Once, Compile Everywhere**



[![PyPI](https://img.shields.io/pypi/v/arklight?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/project/arklight/)
[![Python](https://img.shields.io/badge/python-%3E%3D3.10-3776AB?style=flat-square&logo=python&logoColor=white)](https://pypi.org/project/arklight/)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Farklight.arklight-compiler.workers.dev%2F&style=flat-square&label=website)](https://arklight.arklight-compiler.workers.dev/)
[![GitHub Stars](https://img.shields.io/github/stars/ARKlight-Ecosystem/ARKlight?style=flat-square&logo=github)](https://github.com/ARKlight-Ecosystem/ARKlight)
[![Website Source](https://img.shields.io/badge/website-source-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ARKlight-Ecosystem/ARKlight.dev)



</div>
</td>
</tr>
</table>

---

## What is ARKlight?

ARKlight lets you describe a website in Python and compiles it to standard, dependency-free
HTML, CSS, and JavaScript. **The browser never executes Python.**

```python
# include <stdlib.ARKlight>

site = Site()

@site.page("/")
def home():
    return Page(
        Heading("ARKlight"),
        Text("Build websites with Python."),
        Button("Get Started"),
    )
```

```bash
arklight build site.py         # writes ARK/index.html
arklight pack ARK -o site.ark   # one portable .ark bundle
```

## Repositories

| Repository | What it is | License |
|---|---|---|
| [**ARKlight**](https://github.com/ARKlight-Ecosystem/ARKlight) | The Python compiler and CLI: source → AST → validated, backend-independent IR → HTML / CSS / JS backends. The stable channel (`main`), the repo PyPI releases are published from. | GPL-3.0-or-later |
| [**ARKlight-Alpha**](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha) | The in-development channel, formerly the `alpha` branch of ARKlight and now its own repo. New language and compiler work, and the full docs set, land here before they are stable enough for `main`. | GPL-3.0-or-later |
| [**C_ARKlight**](https://github.com/ARKlight-Ecosystem/C_ARKlight) | The compiler core in C (`libcarklight`): a small, dependency-free library behind a stable ABI that builds sites from the `.arklight` encoding of the IR. Work in progress. | GPL-3.0-or-later |
| [**ARKlight.dev**](https://github.com/ARKlight-Ecosystem/ARKlight.dev) | The public ARKlight website — built in ARKlight itself, source and build step both public. | MIT |
| [**IDE-Plugins**](https://github.com/ARKlight-Ecosystem/IDE-Plugins) | Editor integrations, all thin clients over ARKlight's own `arklight search --serve` endpoint: component autocomplete, hover docs, typo-tolerant lookups. VS Code is the reference build; JetBrains, Neovim, Sublime Text, and Zed are planned. | Apache-2.0 |
| [**Skills**](https://github.com/ARKlight-Ecosystem/Skills) | ARKlight Skill Collections: Agent Skills that teach Claude (or any SKILL.md-compatible agent) how to actually build with ARKlight. | MIT |
| [**ARKlight Viewer for Android**](https://github.com/ARKlight-Ecosystem/ARKlight-Viewer-for-Android-Devices) | Tap a `.ark` bundle and browse the whole multi-page site offline, with no server. Sealed and passphrase-protected bundles supported. Android 7.0+. | Apache-2.0 |
| [**ARKlight Component Collections**](https://github.com/ARKlight-Ecosystem/ARKlight-Component-Collections) | ACC: the planned package and distribution system for ARKlight components, actions, styles, and other extensions. Early design stage. | Apache-2.0 |
| [**Data_Viz_With_ARKlight_Alpha_Compiler**](https://github.com/ARKlight-Ecosystem/Data_Viz_With_ARKlight_Alpha_Compiler) | A worked example, not just a write-up: an 11-page "ARKlight vs. traditional frontend frameworks" comparison site, built in ARKlight about ARKlight, shipped as a sealed `.ark` bundle. | MIT |
| [**.github**](https://github.com/ARKlight-Ecosystem/.github) | This repo: the org profile, the [ecosystem-wide docs index](https://github.com/ARKlight-Ecosystem/.github/blob/main/Docs/Readme.md), and where to send cross-project feature proposals. | MIT |

## How the pieces fit

```text
Python source
   │
   ▼
ARKlight (Python) ── AST → IR → HTML / CSS / JS ──▶ static site ──▶ .ark bundle
   │                                                                     │
   │ .arklight (encoded IR)                                              ▼
   ▼                                                              ARKlight Viewer
C_ARKlight: the same outputs, built in                                (Android)
dependency-free C behind a stable ABI

ACC: extension packages that plug into ARKlight
```

## Design principles

- **Intent, not markup.** The IR models what a site *means*; HTML is just one backend's
  rendering of it, so CSS, JS, and future targets all run over the same tree.
- **Static output.** What ships is plain files. No runtime, no framework, no server required.
- **Fast frontier, slow core.** ARKlight in Python moves quickly and defines what's next. The
  C core deliberately trails it, picking up only what has shipped and stayed stable.

## Status 

```text 
As of when this Readme was done
```

Early and moving fast. ARKlight is at `0.70.2` (main) and `0.70.6` (`ARKlight-Alpha`,
the dedicated repo for in-development work). C_ARKlight tracks an earlier, frozen
ARKlight release by design. The Android viewer builds APKs in CI, and ACC is still on
the drawing board.

## Try it

```bash
git clone https://github.com/ARKlight-Ecosystem/ARKlight.git
cd ARKlight
ARKLIGHT_ACCEPT_LICENSE=1 pip install -e .   # Python 3.10+; accepts the license terms once
arklight build examples/hello_site/site.py
```

More in the [ARKlight README](https://github.com/ARKlight-Ecosystem/ARKlight#readme).
More in the [ARKlight Ecosystem Docs index](https://github.com/ARKlight-Ecosystem/.github/blob/main/Docs/Readme.md)
