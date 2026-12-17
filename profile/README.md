<div align="center">

<br>

<a href="https://astra-spec.org">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/astra-project/brand/main/logo/astra-lockup-descriptor-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/astra-project/brand/main/logo/astra-lockup-descriptor.svg">
    <img alt="ASTRA: Agentic Schema for Transparent Research Artifacts" src="https://raw.githubusercontent.com/astra-project/brand/main/logo/astra-lockup-descriptor.svg" width="560">
  </picture>
</a>

<br>
<br>

*An open, declarative format for scientific analyses: what you want to learn, the choices you made along the way, and the evidence behind them.*

<a href="https://astra-spec.org"><img src="https://img.shields.io/badge/docs-astra--spec.org-334155?style=for-the-badge" alt="Documentation"></a>
<a href="https://astra-spec.org/latest/getting-started/"><img src="https://img.shields.io/badge/get_started-quick_start-426b78?style=for-the-badge" alt="Getting started"></a>
<a href="https://astra-spec.org/latest/specification/"><img src="https://img.shields.io/badge/read-the_specification-5b6b7f?style=for-the-badge" alt="Specification"></a>
<a href="https://discord.gg/EbG6JKuyAx"><img src="https://img.shields.io/badge/discord-%23astra-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord #astra"></a>

</div>

---

## What is ASTRA?

Scientific results depend on methodological choices: which data to include, how to handle outliers, which prior to assume, which model to fit. In ordinary research code those choices end up scattered across notebooks, scripts, comments and memory, so by the time a result is published it is hard to say which choices produced it, which alternatives were considered, or why.

ASTRA gives every one of those choices an explicit place. An `astra.yaml` records an analysis's:

- **Inputs and outputs**: the data an analysis reads and the results it produces, with the recipe that builds each one.
- **Decisions**: each methodological choice, with the options that were considered and the rationale for them.
- **Insights and evidence**: the prior claims an analysis builds on and the findings it concludes, each backed by evidence: a paper (by DOI, down to the page or the quoted passage) or one of the analysis's own results.
- **Universes**: one option picked per decision, and so one complete, reproducible set of results. An analysis can carry many universes, which makes the space of defensible alternatives part of the record rather than a footnote.

AI agents are expanding the scale and speed of research, which moves the bottleneck from *producing* results to *trusting* them. ASTRA is the structured record that agents and people can both follow, check and extend. It is deliberately agnostic to how the analysis is executed: an agent, a workflow runner, a notebook or a human can all read the same spec and produce the results.

```yaml
# astra.yaml
spec_version: "0.1.0"
label: Iris Classification

outputs:
  accuracy:
    type: metric
    format: json
    decisions: [scaling, model]
    recipe:
      command: >-
        python src/evaluate.py --scaling {decisions.scaling}
        --model {decisions.model} --out {output}

decisions:
  scaling:
    label: Feature Scaling
    options:
      none:     { label: No Scaling }
      standard: { label: StandardScaler }
  model:
    label: Classification Model
    options:
      random_forest: { label: Random Forest }
      svm:           { label: Support Vector Machine }
      knn:           { label: k-NN, excluded: Sensitive to scaling and high-dimensional noise }

universes:
  baseline:
    decisions: { scaling: standard, model: random_forest }
  svm_focused:
    derived_from: baseline
    decisions: { model: svm }
```

Try it:

```bash
uv tool install astra-tools        # installs the `astra` CLI
astra init my-analysis && cd my-analysis
astra validate
astra view baseline
```

👉 **[Getting started](https://astra-spec.org/latest/getting-started/)** walks through a full analysis.

## About this organization

The **ASTRA Project** is the home of the ASTRA v0.1 open standard and its reference tooling.

ASTRA is stewarded by [Lightcone Research](https://lightconeresearch.org), anchored in the [Berkeley Institute for Data Science (BIDS)](https://bids.berkeley.edu/) at UC Berkeley and the [CNRS AI for Science and Science for AI (AISSAI) Center](https://aissai.cnrs.fr/). From the start, the goal has been for ASTRA to evolve as a **community-owned standard** rather than belonging to any single vendor or model provider: a format for scientific records in the agentic era should be open, federated, and built to outlive the tools of the moment. This organization provides a neutral home for the specification and reference tools, independent of any single execution platform.

## Repositories

| Repository | What it is |
|---|---|
| [**astra-spec**](https://github.com/astra-project/astra-spec) | The specification: the LinkML schema, generated JSON Schemas, conformance suite, RFCs, and documentation at [astra-spec.org](https://astra-spec.org). |
| [**astra-tools**](https://github.com/astra-project/astra-tools) | The Python SDK and `astra` CLI (`init`, `validate`, `view`, `status`): validation, plan inspection, provenance auditing, and evidence verification. [`uv tool install astra-tools`](https://pypi.org/project/astra-tools/) |
| [**astra-typescript**](https://github.com/astra-project/astra-typescript) | The TypeScript SDK for validating and resolving ASTRA analyses in Node and the browser with zero Python dependency. [`npm install @astra-spec/sdk`](https://www.npmjs.com/package/@astra-spec/sdk) |
| [**MySTRA**](https://github.com/astra-project/MySTRA) | A [MyST](https://mystmd.org) plugin to write living papers backed directly by ASTRA analyses, pulling decisions, outputs, and numbers by reference. |
| [**astra-theme**](https://github.com/astra-project/astra-theme) | MyST book theme styled for ASTRA living papers and reports. |
| [**astra-ui**](https://github.com/astra-project/astra-ui) | Composable, themable React components for displaying ASTRA analyses. |
| [**astra-action**](https://github.com/astra-project/astra-action) | GitHub Action for validating ASTRA analyses in CI. |
| [**brand**](https://github.com/astra-project/brand) | The ASTRA logo, colors, typography, and usage rules, with light and dark versions of every asset. |

### Built on ASTRA

ASTRA is designed to be implemented and consumed in many different ways. If you build a tool, viewer, or integration on top of ASTRA, open an issue or pull request on this repository and we will list it here.

- [**Lightcone CLI & agent plugin**](https://docs.lightconeresearch.org/) by [Lightcone Research](https://lightconeresearch.org) *(early development)*: a CLI and coding-agent plugin for authoring, running, and inspecting ASTRA analyses with full provenance records.
- [**Valency Hub**](https://blog.valency.io/posts/publications-now-connect-with-proofs-and-workflows/): an open publishing platform that lets authors cryptographically pin ASTRA records alongside code, datasets, and formal proofs.

### Real-world examples

- **Trans-Neptunian object `2010 WD81`** ([Live MySTRA view](https://mystviewer.org/NolanKoblischke/dwarf-planet-archival-search) · [GitHub](https://github.com/NolanKoblischke/dwarf-planet-archival-search)): Nolan Koblischke's AI-assisted archival dwarf-planet discovery reconstructed as an ASTRA v0.1 repository with full decision and audit trails.
- **UNIONS-3500 weak lensing B-mode validation** ([Live MySTRA paper](https://cailmdaley.github.io/unions-bmodes-mystra/)): Cail Daley's full published study and live ASTRA record.

## Get involved

ASTRA v0.1 is designed to evolve with the community. Three kinds of contribution are especially valuable right now:

- **Real-analysis attempts.** Take an analysis you actually ran and express it in ASTRA. Tell us what fits, what doesn't, and where you had to invent a workaround.
- **Schema review.** Read the [specification](https://astra-spec.org/latest/specification/) with an adversarial eye and report ambiguities or missing constraints.
- **Downstream tooling.** Build something that reads or produces an `astra.yaml`: a runner, a renderer, a retrieval index, an editor, or a platform integration.

Where to go:

- **Questions, ideas, and sharing analyses**: the `#astra` channel on the [Lightcone Research Discord](https://discord.gg/EbG6JKuyAx).
- **Schema and specification**: [astra-spec issues](https://github.com/astra-project/astra-spec/issues).
- **CLI and Python SDK**: [astra-tools issues](https://github.com/astra-project/astra-tools/issues).
- **TypeScript SDK**: [astra-typescript issues](https://github.com/astra-project/astra-typescript/issues).
- **Living papers**: [MySTRA issues](https://github.com/astra-project/MySTRA/issues).
- **Significant or contested changes** (new schema concepts, breaking changes, conventions): the [RFC process](https://astra-spec.org/latest/rfc-process/).

See the [Community page](https://astra-spec.org/latest/community/) and each repository's `CONTRIBUTING.md` for the details.

## Governance

All development happens in public, and significant decisions and their rationale are recorded as RFCs so the evolution of the standard stays auditable. ASTRA follows an open [community governance model](https://astra-spec.org/latest/governance/) with a steering council open to expanding as outside contributors join, maintainers who earn that role through sustained contribution, and a transparent RFC acceptance process. Governance changes are themselves made by RFC.

## License and citation

- **Schema**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Code**: [BSD 3-Clause](https://opensource.org/license/bsd-3-clause)

Both allow unrestricted academic and commercial use. If you use ASTRA in your research or tooling, please cite it with the **"Cite this repository"** button on [astra-spec](https://github.com/astra-project/astra-spec), and include the schema version you targeted.
