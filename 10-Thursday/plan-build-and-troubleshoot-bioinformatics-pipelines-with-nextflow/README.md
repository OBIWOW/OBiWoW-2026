# Plan, build and troubleshoot bioinformatics pipelines with Nextflow

**Instructor:** Mats Asakskogen Landfald
**When:** Thursday 10 December 2026

You connect ready-made processes into a pipeline in Nextflow, in a browser,
with no installation. Four levels, from four processes in a row to a long-read
pipeline with side branches, and then a pipeline of your own.

## Learning objectives

After the workshop you can:

- plan a pipeline as steps with inputs and outputs, and say which file type goes where
- read and write the basic Nextflow syntax: processes, channels, a workflow and published results
- connect existing modules into a pipeline, with side inputs such as a reference and a gene panel
- read a Nextflow error and find which step got the wrong input
- start a pipeline of your own that runs real tools in containers

## Live troubleshooting session

There is no session before the workshop. Nothing has to be installed.

## Software requirements

- A laptop with a modern browser
- A free [GitHub](https://github.com) account

Nextflow and everything else is installed in the Codespace.

## Running the code

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/matsalan/obiwow-nextflow)

The exercises, the data, the solutions and the start of your own pipeline are in
**[matsalan/obiwow-nextflow](https://github.com/matsalan/obiwow-nextflow)**.

1. Open the link on a laptop, sign in with GitHub and choose **Create codespace**.
   The first start takes a few minutes.
2. Follow the README that opens. Each level has a `main.nf` to finish, and
   `./check.sh 1` tells you whether the pipeline found the target variant.
3. Stuck? `solutions/` has one working answer for each level.

The Codespace runs on GitHub's servers, so use the data that comes with it or
other public data, and don't upload anything sensitive. Stop or delete the
Codespace when you are done at <https://github.com/codespaces>.

## Slides

[obiwow-nextflow.pptx](obiwow-nextflow.pptx)

## External resources

- Nextflow: <https://nextflow.io>, with training at <https://training.nextflow.io>
- nf-core, ready-made pipelines and modules: <https://nf-co.re>
- BioContainers, containers for bioinformatics tools: <https://biocontainers.pro>
