# Module Template Overview

The FACTS project provides a GitHub template repository that can be used to build repositories for new FACTS modules. This template contains a number of files to help get started when creating a new module. On this page, you'll find an overview of each piece of the module template and what it does. For a walkthrough of building a module from the template, see the [module-building tutorial](build_facts_module_tutorial.md).

## src/module_template
This is the codebase of your module. It holds Python scripts. **Important:** Must also have a `__init__.py` file. You'll rename this folder to match your module's name.

### cli.py
A stub for your module's command-line entrypoint, built with Click. You add an option for every parameter, input file and output file, and pass them to a `main()` function. For a finished example, see [`cli.py`](https://github.com/fact-sealevel/gopher-buckets/blob/main/src/gopher_buckets/cli.py) in the gopher-buckets module.

### io.py
Functions for reading and writing the projections used in a FACTS experiment, for climate, global mean sea-level (GMSL) and relative sea-level (RSL) projections. Examples include `read_climate()`, `write_gmsl_projections()` and `write_rsl_projections()`. Use these functions, or equivalents, so that your module's outputs match those of other modules. They use Xarray, which you add with `uv add` (see [tutorial step 5](build_facts_module_tutorial.md#5-add-module-dependencies)).

The template doesn't include a `utils.py`. Add your own helper modules as needed. (The `make_gmsl_projection_ds()` function used in the build tutorial is in the gopher-buckets module, not the template.)

## Dockerfile
Instructions for building your module's Docker container image. Replace `module-template` with your module's name where marked. Once you enable the GitHub Actions workflows, the `container` workflow uses this file to build and publish the image.

## .github/inactive-workflows
Two GitHub Actions workflows, kept in this folder so they don't run until you're ready:

- `container.yaml` builds your module's container image and publishes it to GitHub Packages.
- `pythonpackage.yaml` runs linting and formatting checks.

To enable them, rename the folder to `.github/workflows` (see [tutorial step 12](build_facts_module_tutorial.md#12-enable-github-actions)).

## .dockerignore
Similar to `.gitignore`, files to be ignored when creating the Docker container image

## .gitignore
Files to ignore in this repository for git tracking

## .python-version
Specifices the Python version used in this project.

## CHANGELOG.md
Used for tracking changes associated with this module. We recommend the [Keep a changelog](https://keepachangelog.com/en/1.1.0/) approach for maintaining organized, readable changelogs. 

## README.md
Your module's about page. We recommend following the example laid out in the module template and other modules in the FACTS2 module ecosystem. 

## justfile
This is used to run linting, formatting, tests and other automatic processes. 

## pyproject.toml
The main file defining your project. It is created by running `uv init` but comes pre-populated when you create a new repository from the module template. It includes Click as a dependency; add Xarray and any other packages your module needs with `uv add`. The `[project.scripts]` section defines your module's command as `package.cli:main` (in the template, `module-template = "module_template.cli:main"`).

## uv.lock
A lock file for your project's dependencies.