# Packaging module input data

This page is for **module contributors**: people adding a new module to the FACTS2 ecosystem whose module needs input data. It explains how to organize, package, and publish that data so it fits the [download instructions](../getting_started/downloading_input_data.md) FACTS2 users already follow.

## Prerequisites  
Before completing these steps, you should have the following:  

- A working module CLI application that ingests set input data (ie. files do not need to be substituted or updated before the module is ready for use),  
- An [entry](module_requirements.md#5-an-entry-in-the-facts-module-registry) in the FACTS module registry

## Overview
This page has three parts:

1. **[Start-up steps](#part-1-start-up-steps):** These include the steps you would take to setup a project directory and organize input data as a FACTS user (configuring and running experiments) so that your data can be seamlessy added alongside data for existing modules.

2. **[Guidelines](#part-2-guidelines):** An overview of [how users get module data](#how-users-get-module-data) and the guidelines your data must follow. 

3. **Preparing and submitting your data:** [Get your data into place](#get-your-data-into-place), using the tab that matches where your data is now: new data, an existing Zenodo record, or data from a stand-alone module. Then write your [download block](#the-download-block): the commands users copy to download your data. Finally, [test your download block](#test-your-download-block) and [open your pull requests](#open-your-pull-requests). The [final checklist](#final-checklist) at the end summarizes what reviewers look for in your data and pull requests.

!!! note
    The examples on this page use `feb` for short. If you run FEB with `uvx`, as in [Getting started](../getting_started/index.md#1-install-the-required-software), replace `feb` with `uvx --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb`.

---

## Part 1: Start-up steps

Several steps below check your data against the input files declared in your **module YAML**, so you need a FACTS workspace with your module's YAML in it.

### Set up a FACTS workspace

These are the same steps as [Getting started, steps 1–2](../getting_started/index.md#1-install-the-required-software), which has more detail.

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) (which runs FEB) and git (which `feb init` uses to clone the module registry). To run your module end to end, you also need Docker. See [Installation](../getting_started/installation_instructions.md) for links to installation guides.
2. Confirm that FEB runs. You don't need to install it: `uvx` downloads and runs it from GitHub on demand.
   ```bash
   uvx --refresh --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb --help
   ```
3. Create a workspace directory, move into it, and run `feb init`. This creates an `experiments/` directory and clones the [facts-module-registry](https://github.com/fact-sealevel/facts-module-registry) into `facts-module-registry/`.
   ```bash
   mkdir facts-workspace
   cd facts-workspace
   uvx --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb init
   ```

**✓ Checkpoint:** `feb --help` printed a list of FEB commands, and your workspace contains `experiments/` and `facts-module-registry/`. Run the commands on the rest of this page from your workspace root.

### Add your module YAML to the new workspace

If your module's YAML is already merged into `facts-module-registry`, `feb init` cloned it, so skip this step.

Otherwise, copy your module's registry entry directory (directory named after your module containing the module YAML described in the [module requirements](module_requirements.md#5-an-entry-in-the-facts-module-registry)) into your workspace's copy of the registry, so `feb` can find it. From your workspace root:
   ```bash
   cp -r <path-to-your-facts-module-registry-clone>/my-module facts-module-registry/
   ```

---

## Part 2: Guidelines

### How users get module data

Your data should fit into the steps users already follow:

1. The user creates two directories, usually inside their workspace, and downloads the [shared input data](../getting_started/downloading_input_data.md#shared-input-data) into `shared_input_data/` (see [Getting started, step 4](../getting_started/index.md#4-download-input-data)):
   ```
   data/
   ├── module_specific_input_data/
   │   ├── fair-temperature/
   │   ├── larmip-ais/
   │   └── my-module/            <- your data goes here
   └── shared_input_data/
       ├── FPRINT/
       └── location.lst
   ```
2. For each module, they make a subdirectory under `module_specific_input_data/`. Then they `curl` one or more `.tgz` archives from Zenodo into it and run `tar -xzf` on them **in place**. Users copy these commands from the module's section of the [module-specific input data](../getting_started/downloading_input_data.md#module-specific-input-data) list (for example, [larmip-ais](../getting_started/downloading_input_data.md#larmip-ais)).

    Your [docs pull request](#open-your-pull-requests) adds your module to that list.

3. They run `feb check-data`, which compares what is on disk with the input files declared in **your module YAML** (see [Getting started, step 5](../getting_started/index.md#5-check-your-input-data)).
4. At run time, FEB mounts `module_specific_input_data/my-module/` into your container at `/mnt/module_specific_in`, and `shared_input_data/` at `/mnt/shared_in`.

So your data is correctly packaged when this is true:

> After a user runs `mkdir`, `curl`, and `tar -xzf` in `module_specific_input_data/my-module/`, every file and directory your module YAML expects under `/mnt/module_specific_in` is at the right path, with no extra steps.

### Rules

Your data must meet the format requirement below and rules 1–6. If your data is already on Zenodo, the format requirement and rules 1–4 matter most; rules 5 and 6 are about building new archives.

!!! Important "Use stable, portable file formats"
    The data in your Zenodo record must read the same way on every platform and with any reasonable version of the software that reads it. That way, a user who downloads it years from now, on a different machine, gets the same results.

    - **Suitable:** open, documented formats with stable specifications, such as NetCDF (`.nc`), HDF5, CSV, and plain text. For modules written in Python, NumPy `.npy` files of numeric arrays are also fine.
    - **Model files** saved in a library's documented, non-executable format (such as XGBoost or LightGBM JSON) are fine, if your container pins the library version and your Zenodo description names that library and version.
    - **Not suitable:** language-specific serialized objects whose behavior can depend on the version of the software or packages that wrote or read them, such as Python `pickle` / `joblib` files or R `.rds` / `.RData` files. If your module currently reads one of these, convert the data to a portable format and update the module to read that instead.

#### 1. Name the directory after your module

Name the directory under `module_specific_input_data/` after your module's `module_name` in kebab-case (for example `larmip-ais`).

**Exception: modules with several commands that share data.** If several registry entries run the same container with different commands and need the same data, set `input_dir_name` in each of their YAMLs to the shared name. FEB then mounts that directory for all of them. For example, `ipccar5-glaciers` and `ipccar5-icesheets` both set `input_dir_name: "ipccar5"`. The shared name must be a prefix of every module name followed by `-` (`ipccar5` → `ipccar5-*`), because `feb check-data` uses that prefix to match the directory to its modules.

#### 2. Archive paths must match your module YAML

`feb check-data` builds each expected path as `module_specific_input_data/my-module/<value>`. The value comes from the YAML entry for each input that has `container_path: "/mnt/module_specific_in"`:

| Input `type` | Value used for the path |
|---|---|
| `file` | `filename` (a string or a list) |
| `dir` | `default_value` |

For example, `larmip-ais` declares:

```yaml
- name: "scaling-coefficients-dir"
  type: "dir"
  default_value: "ScalingCoefficients"
  mount:
    container_path: "/mnt/module_specific_in"
- name: "r-functions-dir"
  type: "dir"
  default_value: "RFunctions"
  mount:
    container_path: "/mnt/module_specific_in"
```

So after extraction, its data directory must contain exactly:

```
module_specific_input_data/larmip-ais/
├── RFunctions/
└── ScalingCoefficients/
```

Files can be in subdirectories. Give the path relative to your module's data directory in `filename`:

```yaml
- name: "mean-model-file"
  type: "file"
  filename: "models/mean_model.json"
  mount:
    container_path: "/mnt/module_specific_in"
```

The file must then be at `module_specific_input_data/my-module/models/mean_model.json`, and your module receives `--mean-model-file /mnt/module_specific_in/models/mean_model.json`.

!!! warning
    Don't set `transform: "filename"` on the mount of a module-specific input that's in a subdirectory. That transform keeps only the file name, so your module would receive `/mnt/module_specific_in/mean_model.json`.

#### 3. Don't wrap the contents in an extra top-level folder

Build the archive from **inside** your module's data directory, so that extracting it puts files directly into your module's data directory, not into a subfolder.

Do this:
```
$ tar -tzf my_module_data.tgz
input_file_a.nc
input_file_b.csv
lookup_tables/
lookup_tables/table1.txt
```

Not this:
```
$ tar -tzf my_module_data.tgz
data/input_file_a.nc          <- users would end up with my-module/data/input_file_a.nc
...
```

**If you've already published an archive with a top-level folder**, you can keep that Zenodo record instead of publishing a new one. Add a line to your module's [download block](#the-download-block) that moves the contents up a level after extracting. For example, for an archive that wraps everything in `data/`:

```bash
tar -xzf data/module_specific_input_data/my-module/my_module_project_data.tgz -C data/module_specific_input_data/my-module
mv data/module_specific_input_data/my-module/data/* data/module_specific_input_data/my-module/ && rmdir data/module_specific_input_data/my-module/data
```

#### 4. Ship only module-specific data

- **Don't put new files in `shared_input_data/`.** Everything your module needs that isn't already shared goes in your module's archive. Your module *can* use existing shared inputs: the fingerprint directory (`FPRINT`) and the user's location file are mounted at `/mnt/shared_in`. Leave them out of your archive.
- **Don't include files produced by other modules at run time**, such as a `gsat.nc` file from the climate step. These come from the output volume (`external_volume: true` / `climate_step_output`), not from input data. `feb check-data` skips them.

#### 5. Use gzipped tarballs with descriptive names

- Use `.tgz` (gzipped tar), the same format as the existing modules.
- We suggest naming archives `<module_name_snake_case>_<purpose>_data.tgz`, for example `fair2_climate_project_data.tgz` or `tlm_sterodynamics_preprocess_data.tgz`. This isn't required, but a descriptive name tells users what they're downloading.
- You can split data into several archives, for example by preprocess / fit / project stage, or to keep one very large file separate. Each archive must extract into your module's data directory, and two archives must never contain the same path.

#### 6. Keep archives free of junk files

On macOS, `tar` can add `._*` AppleDouble files. Leave out `.DS_Store`, `__MACOSX/`, and other scratch files. The commands in the **New data** tab handle this.


---

## Part 3: Preparing and submitting your data

### Get your data into place

Choose the tab that matches where your data is now. Each one ends with what you need to write your [download block](#the-download-block).

=== "New data"

    Your data isn't on Zenodo yet. You'll arrange it, check it, package it, and publish it.

    #### Step 1: Arrange the data locally exactly as users will have it

    Make a test data tree that mirrors a user's tree:

    ```bash
    mkdir -p test-data/module_specific_input_data/my-module
    mkdir -p test-data/shared_input_data
    # copy your files into test-data/module_specific_input_data/my-module/
    # at the paths your module YAML declares
    ```

    #### Step 2: Check the layout against your module YAML

    `feb check-data` reads module YAMLs from the registry in your workspace, so this step uses the YAML you added in [Before you start](#add-your-module-yaml-to-the-workspace). From your workspace root, run:

    ```bash
    feb check-data --data-dir test-data
    ```

    Every module-specific input should show ✓, and your directory should **not** be listed as unrecognized. If it is listed as unrecognized, the directory name doesn't match your `module_name` or `input_dir_name` (see [rule 1](#1-name-the-directory-after-your-module)).

    !!! note
        `feb check-data` skips inputs whose path it can't work out without an experiment config, such as inputs whose filename depends on options. Check those by hand, or by running an experiment that uses your module (step 5).

    #### Step 3: Build the archive(s)

    Run `tar` from **inside** your module's data directory so the paths in the archive start at the right level ([rule 3](#3-dont-wrap-the-contents-in-an-extra-top-level-folder)):

    ```bash
    cd test-data/module_specific_input_data/my-module
    # COPYFILE_DISABLE=1 stops macOS tar from adding ._* metadata files
    COPYFILE_DISABLE=1 tar --exclude='.DS_Store' -czf ../../../my_module_project_data.tgz *
    cd -
    ```

    `../../../` is three levels up from your module's data directory, so the archive is written to your workspace root, next to `test-data/` rather than inside it. That keeps the archive out of the data you're packaging. `cd -` takes you back to the workspace root.

    If you split the data into several archives, list the specific files and directories for each one instead of `*`.

    Look at the contents. Each path should start with one of your own files or directories, not with a wrapping folder such as `data/` ([rule 3](#3-dont-wrap-the-contents-in-an-extra-top-level-folder)), and there should be no junk files ([rule 6](#6-keep-archives-free-of-junk-files)). A `./` at the start of each path is harmless.

    ```bash
    tar -tzf my_module_project_data.tgz | head
    ```

    #### Step 4: Test a fresh extraction

    Run the exact commands a user would run, in a clean directory, then check again:

    ```bash
    mkdir -p roundtrip/module_specific_input_data/my-module roundtrip/shared_input_data
    tar -xzf my_module_project_data.tgz -C roundtrip/module_specific_input_data/my-module
    feb check-data --data-dir roundtrip
    ```

    #### Step 5 (recommended): Run your module end to end

    Using the extracted `roundtrip/` data, set up and run a small experiment that includes your module (see [Getting started, step 6](../getting_started/index.md#6-configure-an-experiment)). This catches path problems that `feb check-data` can't, such as option-dependent filenames. `feb setup-experiment` needs **absolute** paths to the data directories, so from your workspace root pass:

    ```bash
    --module-specific-input-data "$(pwd)/roundtrip/module_specific_input_data" \
    --shared-input-data "$(pwd)/roundtrip/shared_input_data"
    ```

    If your module uses another module's output, such as `gsat.nc` from a climate step, the experiment has to include that module as well, and `roundtrip/` needs that module's input data too. A page of example FACTS data for module development (climate, sea-level and totaled outputs) is planned. This step will link to it once it exists.

    <!-- TODO: shared_input_data/ is empty in roundtrip/. Decide what (if anything) contributors need there for a run once the fingerprint data moves into its own module, then update this step. -->
    <!-- TODO: link to the FACTS Example Data page once it exists. -->

    #### Step 6: Publish to Zenodo

    1. Create a new upload on [Zenodo](https://zenodo.org), upload your `.tgz` file(s), add a title, description, authors, and license, then **publish**. In the description, include or link to instructions for generating the data (required; see [Module requirements](module_requirements.md#4-publicly-archived-input-data)).

        !!! tip "No Zenodo account?"
            We're happy to upload the record for you in the fact-sealevel Zenodo community. Reach out on GitHub or in the FACTS Slack workspace.

    2. Copy the download URL of each file. Use this form:
       ```
       https://zenodo.org/records/<record-id>/files/<archive-name>.tgz
       ```

    Each new **version** of a Zenodo record gets its own record ID. If you update your data later, publish a new version and update the URLs in your module YAML and on the docs site at the same time.

    Next, continue to [The download block](#the-download-block), using your record's URL(s).

=== "Existing Zenodo record"

    Your data is already published in a Zenodo record, for example for an earlier version of your module. You don't need to package it again, unless the record breaks one of the [rules](#rules).

    1. **Check the record.** The files must use [portable formats](#rules), and the record's description must include or link to instructions for generating the data ([requirement 4](module_requirements.md#4-publicly-archived-input-data)). If the record doesn't meet these, publish a new version of it by following the **New data** tab.
    2. **Look inside each archive without extracting it:**
        ```bash
        curl -fL https://zenodo.org/records/<record-id>/files/<archive-name>.tgz | tar -tzf - | head
        ```
        Each path should start with a file or directory that your module YAML declares ([rule 2](#2-archive-paths-must-match-your-module-yaml)). If every path starts with the same extra folder, such as `data/`, the archive has a top-level folder: your download block will need the `mv` line from [rule 3](#3-dont-wrap-the-contents-in-an-extra-top-level-folder).

    Next, continue to [The download block](#the-download-block), using the record's URL(s).

=== "Data from a stand-alone module"

    Your module already runs on its own, and its README tells users how to download and extract its data, so you already have the data on disk. For example, the [lin26-ais README](https://github.com/perhapscalive/lin26-ais/blob/main/README.md) extracts its Zenodo archive into a `data/` directory in the module repository:

    ```text
    lin26-ais/            <- module repository
    └── data/
        ├── models/
        └── posterior/
    ```

    In a FACTS workspace, the **contents** of that directory go into your module's data directory, `data/module_specific_input_data/my-module/`.

    1. **Check the formats.** The files must use [portable formats](#rules). If they don't, convert them, publish a new Zenodo version, and follow the **New data** tab.
    2. **Copy the data into your workspace.** From your workspace root, copy the contents of the directory your README extracts to (here, `data/`), not the directory itself:
        ```bash
        mkdir -p data/module_specific_input_data/my-module data/shared_input_data
        cp -R <path-to-module-repo>/data/. data/module_specific_input_data/my-module/
        ```
        For lin26-ais, this gives `data/module_specific_input_data/lin26-ais/models/` and `.../lin26-ais/posterior/`.
    3. **Check the layout against your module YAML:**
        ```bash
        feb check-data --data-dir data
        ```
        Every module-specific input should show ✓. If one shows ✗, the path in your module YAML doesn't match the layout. Each `filename` or `default_value` must be relative to your module's data directory ([rule 2](#2-archive-paths-must-match-your-module-yaml)), for example `models/mean_model.json`. Fix the YAML, copy it into your workspace's registry again, and re-run the check.
    4. **Look inside each archive** to see where its paths start:
        ```bash
        curl -fL https://zenodo.org/records/<record-id>/files/<archive-name>.tgz | tar -tzf - | head
        ```
        A stand-alone README often extracts at the repository root, so the archive's paths start with a folder such as `data/`. The lin26-ais archive does this (`data/models/mean_model.json`). In that case, your download block needs the `mv` line from [rule 3](#3-dont-wrap-the-contents-in-an-extra-top-level-folder).

    Next, continue to [The download block](#the-download-block), using the Zenodo URL(s) from your README. Users of your module in FACTS will download from Zenodo, not copy from your repository, which is why you'll [test the block](#test-your-download-block) after writing it.

### The download block

Users copy a **download block** from the [module input data](../getting_started/downloading_input_data.md) page to download and extract a module's data. Write one for your module using this template. You'll add it to that page in [Open your pull requests](#open-your-pull-requests).

````markdown
### my-module

Download size: 12 MB

```bash
mkdir -p data/module_specific_input_data/my-module
curl -L https://zenodo.org/records/<record-id>/files/my_module_project_data.tgz -o data/module_specific_input_data/my-module/my_module_project_data.tgz
tar -xzf data/module_specific_input_data/my-module/my_module_project_data.tgz -C data/module_specific_input_data/my-module
```
````

- Make the heading your module's `module_name` exactly, and link to this heading from your module's README.
- The download size is the compressed size of your archive(s). If there is more than one, give the total and each part, for example `31 MB (two downloads: 6.8 MB + 24.2 MB)`. Zenodo shows each file's size on the record page.
- Repeat the `curl` and `tar` lines for each extra archive. If your module uses a shared `input_dir_name`, use that name in the paths.
- If your archive has a top-level folder, add the `mv` line from [rule 3](#3-dont-wrap-the-contents-in-an-extra-top-level-folder) after its `tar` line.
- Keep each command on one line, and use paths relative to the workspace root (`data/module_specific_input_data/...`) so they match the rest of the page.

### Test your download block

Run your download block exactly as you'll submit it, in a clean directory, so that leftover files can't hide a problem. From your workspace root:

```bash
mkdir -p block-test/data/shared_input_data
cd block-test
# Paste your download block's commands here, unchanged.
feb check-data --data-dir data --module-registry ../facts-module-registry
```

Every module-specific input for your module should show ✓. If not, fix the block (or the archive, or your YAML) and run it again in a new clean directory.

Keep two things for your pull request descriptions:

- The `feb check-data` output.
- A listing of each archive:
  ```bash
  tar -tzf data/module_specific_input_data/my-module/<archive-name>.tgz | head -20
  ```

Then go back to your workspace root (`cd ..`). You can delete `block-test/` once your pull requests are merged.

### Open your pull requests

You'll open up to two pull requests: first update your module's registry entry, then add your download block to the docs site. The registry pull request is merged first.

#### Update your registry entry

Your module YAML in `facts-module-registry` must list the same URL(s) in the comment block at the top, the same way the existing modules do:

```yaml
# Input data archive:
# https://zenodo.org/records/<record-id>/files/my_module_project_data.tgz
```

For several archives, list one URL per line.

- **If you haven't opened a registry pull request yet,** open one now that adds your module YAML with the URL(s) in its header. Include the details in the next bullet in its description.
- **If your registry pull request is still open** (the draft from [Before you start](#add-your-module-yaml-to-the-workspace)), add the URL(s), and mark it ready for review. In its description, include the Zenodo record link and DOI, the license, the archive listing, and the `feb check-data` output from [Test your download block](#test-your-download-block). A pull request template for registry submissions is in progress.
- **If your module's YAML is already merged** and its header already lists these URLs, you don't need a registry pull request.
- **If it's merged but the URLs are missing or different,** open a registry pull request that updates the header.

#### Add your block to the docs site

Open a pull request to this docs site ([fact-sealevel.github.io](https://github.com/fact-sealevel/fact-sealevel.github.io)) that changes **only** [`docs/getting_started/downloading_input_data.md`](https://github.com/fact-sealevel/fact-sealevel.github.io/blob/main/docs/getting_started/downloading_input_data.md). Paste your download block at the end of the **Module-specific input data** section, which is the end of the file, with a blank line before it.

=== "In your browser"

    1. Open the page [in GitHub's editor](https://github.com/fact-sealevel/fact-sealevel.github.io/edit/main/docs/getting_started/downloading_input_data.md). If you can't edit the repository directly, GitHub offers to fork it for you.
    2. Paste your download block at the end of the file.
    3. Select **Commit changes**, enter a message such as `Add download instructions for my-module`, and select **Propose changes**.
    4. Select **Create pull request**. Copy the pull request description template (below) into the description box, fill it in, and create the pull request.

=== "From the command line"

    1. Fork and clone the repository, and create a branch. With the [GitHub CLI](https://cli.github.com/):
        ```bash
        gh repo fork fact-sealevel/fact-sealevel.github.io --clone
        cd fact-sealevel.github.io
        git switch -c add-my-module-data
        ```
    2. Paste your download block at the end of `docs/getting_started/downloading_input_data.md`.
    3. Commit and push:
        ```bash
        git add docs/getting_started/downloading_input_data.md
        git commit -m "Add download instructions for my-module"
        git push -u origin add-my-module-data
        ```
    4. Open this link, replacing `<your-username>` and the branch name. It opens a pull request with the description template already filled in:
        ```text
        https://github.com/fact-sealevel/fact-sealevel.github.io/compare/main...<your-username>:add-my-module-data?quick_pull=1&template=module_input_data.md
        ```

In the pull request description, link to your module's registry entry or registry pull request.

??? example "Pull request description template"

    ````markdown
    --8<-- ".github/PULL_REQUEST_TEMPLATE/module_input_data.md"
    ````

### Final checklist

- [ ] The data uses stable, portable file formats (no `pickle`, `joblib`, `.rds`, or `.RData` files)
- [ ] The data directory name matches `module_name`, or a shared `input_dir_name` that is a prefix of each module name
- [ ] Every module-specific `file` / `dir` input in the YAML exists at `module_specific_input_data/my-module/<filename or default_value>` after extraction
- [ ] The archive has no extra top-level folder (or, for an already-published archive, the download commands include the `mv` line from rule 3) and no `.DS_Store`, `._*`, or `__MACOSX` files
- [ ] No new files in `shared_input_data/`, and no files that another module produces at run time
- [ ] `feb check-data` passes after running your download block in a clean directory
- [ ] The Zenodo record is published, and the URL(s) work without logging in
- [ ] Instructions for generating the data are in, or linked from, the Zenodo description
- [ ] The URL(s) are listed in the module YAML header comment in `facts-module-registry`
- [ ] Download commands are added to `docs/getting_started/downloading_input_data.md` on the docs site

Questions? We are happy to help with this process! Please don't hesitate to raise an issue on GitHub or ask a question in the FACTS Slack workspace!
