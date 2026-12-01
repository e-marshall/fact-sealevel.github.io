# Packaging module input data

This page is for **module contributors**: people adding a new module to the FACTS2 ecosystem whose module needs input data. It explains how to organize, package, and publish that data so it fits the [download instructions](../getting_started/downloading_input_data.md) FACTS2 users already follow.

This page covers **data** only. For other topics related to FACTS module development, see the [module contributor guide](index.md).

!!! note
    The examples on this page use `feb` for short. If you run FEB with `uvx`, as in [Getting started](../getting_started/index.md#1-install-the-required-software), replace `feb` with `uvx --from git+https://github.com/fact-sealevel/facts-experiment-builder@main feb`.

---

## Before you start

Several steps below check your data against the input files declared in your **module YAML**, so write a draft YAML before you package anything. The overall order is:

1. **Set up a FACTS workspace** (below), if you don't already have one.
2. **Draft your module YAML** and open a draft pull request in `facts-module-registry` (below).
3. **Package and test your data locally** (steps 1–5).
4. **Publish it** on Zenodo (step 6).
5. **Finish your pull requests** (step 7).

### Set up a FACTS workspace

These are the same steps as [Getting started, steps 1–2](../getting_started/index.md#1-install-the-required-software), which has more detail.

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) (which runs FEB) and git (which `feb init` uses to clone the module registry). To run your module end to end in step 5, you also need Docker. See [Installation](../getting_started/installation_instructions.md) for links to installation guides.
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

### Draft your module YAML

1. Write your module YAML by following [Submitting a module to the FACTS module registry](submit_module_to_fmr_tutorial.md). Use placeholders for the `# Input data archive:` URL(s); you'll fill them in at step 7.
2. Open a **draft** pull request in [facts-module-registry](https://github.com/fact-sealevel/facts-module-registry) that adds your YAML in a directory named after your module's `module_name`, for example `my-module/my_module_module.yaml`.
3. Copy your module's directory into your workspace's copy of the registry, so `feb` can find it. From your workspace root:
   ```bash
   cp -r <path-to-your-facts-module-registry-clone>/my-module facts-module-registry/
   ```
   If you change your YAML later, copy it again.

---

## How users get module data

Your data should fit into the steps users already follow:

1. The user creates two directories, usually inside their workspace, and downloads the [shared input data](../getting_started/downloading_input_data.md#shared-input-data) into `shared_input_data/` (see [Getting started, step 4](../getting_started/index.md#4-download-input-data)):
   ```
   data/
   ├── module_specific_input_data/
   │   ├── fair-temperature/
   │   ├── larmip-ais/
   │   └── <your-module>/        <- your data goes here
   └── shared_input_data/
       ├── FPRINT/
       └── location.lst
   ```
2. For each module, they make a subdirectory under `module_specific_input_data/`. Then they `curl` one or more `.tgz` archives from Zenodo into it and run `tar -xzf` on them **in place**. Users copy these commands from the module's section of the [module-specific input data](../getting_started/downloading_input_data.md#module-specific-input-data) list (for example, [larmip-ais](../getting_started/downloading_input_data.md#larmip-ais)).

    Step 7 below adds your module to that list.

3. They run `feb check-data`, which compares what is on disk with the input files declared in **your module YAML** (see [Getting started, step 5](../getting_started/index.md#5-check-your-input-data)).
4. At run time, FEB mounts `module_specific_input_data/<your-module>/` into your container at `/mnt/module_specific_in`, and `shared_input_data/` at `/mnt/shared_in`.

So your data is correctly packaged when this is true:

> After a user runs `mkdir`, `curl`, and `tar -xzf` in `module_specific_input_data/<your-module>/`, every file and directory your module YAML expects under `/mnt/module_specific_in` is at the right path, with no extra steps.

---

## Rules

!!! Important "Use stable, portable file formats"
    The data in your Zenodo record must read the same way on every platform and with any reasonable version of the software that reads it. That way, a user who downloads it years from now, on a different machine, gets the same results.

    - **Suitable:** open, documented formats with stable specifications, such as NetCDF (`.nc`), HDF5, CSV, and plain text. For modules written in Python, NumPy `.npy` files of numeric arrays are also fine.
    - **Model files** saved in a library's documented, non-executable format (such as XGBoost or LightGBM JSON) are fine, if your container pins the library version and your Zenodo description names that library and version.
    - **Not suitable:** language-specific serialized objects whose behavior can depend on the version of the software or packages that wrote or read them, such as Python `pickle` / `joblib` files or R `.rds` / `.RData` files. If your module currently reads one of these, convert the data to a portable format and update the module to read that instead.

### 1. Name the directory after your module

Name the directory under `module_specific_input_data/` after your module's `module_name` in kebab-case (for example `larmip-ais`).

**Exception: modules with several commands that share data.** If several registry entries run the same container with different commands and need the same data, set `input_dir_name` in each of their YAMLs to the shared name. FEB then mounts that directory for all of them. For example, `ipccar5-glaciers` and `ipccar5-icesheets` both set `input_dir_name: "ipccar5"`. The shared name must be a prefix of every module name followed by `-` (`ipccar5` → `ipccar5-*`), because `feb check-data` uses that prefix to match the directory to its modules.

### 2. Archive paths must match your module YAML

`feb check-data` builds each expected path as `<module dir>/<value>`. The value comes from the YAML entry for each input that has `container_path: "/mnt/module_specific_in"`:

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

Files can be in subdirectories. Give the path relative to your module directory in `filename`:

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

### 3. Don't wrap the contents in an extra top-level folder

Build the archive from **inside** your data directory, so that extracting it puts files directly into the module directory.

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

An extra top-level folder forces every user to run a `mv` after extracting, so please avoid it.

**If you've already published an archive with a top-level folder**, you can keep that Zenodo record instead of publishing a new one. Add a line to your module's download commands (step 7) that moves the contents up a level after extracting. For an archive that wraps everything in `data/`:

```bash
tar -xzf data/module_specific_input_data/my-module/my_module_project_data.tgz -C data/module_specific_input_data/my-module
mv data/module_specific_input_data/my-module/data/* data/module_specific_input_data/my-module/ && rmdir data/module_specific_input_data/my-module/data
```

This isn't ideal, because it's an extra step for every user, so please use a clean archive for new data and for your next Zenodo version. [oelsmann24-verticallandmotion](../getting_started/downloading_input_data.md#oelsmann24-verticallandmotion) currently does this. When you test the extraction (step 4), run the same `mv` line so `feb check-data` sees the final layout.

### 4. Ship only module-specific data

- **Don't put new files in `shared_input_data/`.** Everything your module needs that isn't already shared goes in your module's archive. Your module *can* use existing shared inputs: the fingerprint directory (`FPRINT`) and the user's location file are mounted at `/mnt/shared_in`. Leave them out of your archive.
- **Don't include files produced by other modules at run time**, such as a `gsat.nc` file from the climate step. These come from the output volume (`external_volume: true` / `climate_step_output`), not from input data. `feb check-data` skips them.

### 5. Use gzipped tarballs with descriptive names

- Use `.tgz` (gzipped tar), the same format as the existing modules.
- We suggest naming archives `<module_name_snake_case>_<purpose>_data.tgz`, for example `fair2_climate_project_data.tgz` or `tlm_sterodynamics_preprocess_data.tgz`. This isn't required, but a descriptive name tells users what they're downloading.
- You can split data into several archives, for example by preprocess / fit / project stage, or to keep one very large file separate. Each archive must extract into the **same** module directory, and two archives must never contain the same path.

### 6. Keep archives free of junk files

On macOS, `tar` can add `._*` AppleDouble files. Leave out `.DS_Store`, `__MACOSX/`, and other scratch files. The commands below handle this.

---

## Step by step

### Step 1: Arrange the data locally exactly as users will have it

Make a test data tree that mirrors a user's tree:

```bash
mkdir -p test-data/module_specific_input_data/my-module
mkdir -p test-data/shared_input_data
# copy your files into test-data/module_specific_input_data/my-module/
# at the paths your module YAML declares
```

### Step 2: Check the layout against your module YAML

`feb check-data` reads module YAMLs from the registry in your workspace, so this step uses the draft YAML you copied there in [Before you start](#draft-your-module-yaml). From your workspace root, run:

```bash
feb check-data --data-dir test-data
```

Every module-specific input should show ✓, and your directory should **not** be listed as unrecognized. If it is listed as unrecognized, the directory name doesn't match your `module_name` or `input_dir_name` (see rule 1).

!!! note
    `feb check-data` skips inputs whose path it can't work out without an experiment config, such as inputs whose filename depends on options. Check those by hand, or by running an experiment that uses your module (step 5).

### Step 3: Build the archive(s)

Run `tar` from **inside** your module's data directory so the paths in the archive start at the right level (rule 3):

```bash
cd test-data/module_specific_input_data/my-module
# COPYFILE_DISABLE=1 stops macOS tar from adding ._* metadata files
COPYFILE_DISABLE=1 tar --exclude='.DS_Store' -czf ../../../my_module_project_data.tgz *
cd -
```

`../../../` is three levels up from your module's data directory, so the archive is written to your workspace root, next to `test-data/` rather than inside it. That keeps the archive out of the data you're packaging. `cd -` takes you back to the workspace root.

If you split the data into several archives, list the specific files and directories for each one instead of `*`.

Look at the contents. Each path should start with one of your own files or directories, not with a wrapping folder such as `data/` (rule 3), and there should be no junk files (rule 6). A `./` at the start of each path is harmless.

```bash
tar -tzf my_module_project_data.tgz | head
```

### Step 4: Test a fresh extraction

Run the exact commands a user would run, in a clean directory, then check again:

```bash
mkdir -p roundtrip/module_specific_input_data/my-module roundtrip/shared_input_data
tar -xzf my_module_project_data.tgz -C roundtrip/module_specific_input_data/my-module
feb check-data --data-dir roundtrip
```

### Step 5 (recommended): Run your module end to end

Using the extracted `roundtrip/` data, set up and run a small experiment that includes your module (see [Getting started, step 6](../getting_started/index.md#6-configure-an-experiment)). This catches path problems that `feb check-data` can't, such as option-dependent filenames. `feb setup-experiment` needs **absolute** paths to the data directories, so from your workspace root pass:

```bash
--module-specific-input-data "$(pwd)/roundtrip/module_specific_input_data" \
--shared-input-data "$(pwd)/roundtrip/shared_input_data"
```

If your module uses another module's output, such as `gsat.nc` from a climate step, the experiment has to include that module as well, and `roundtrip/` needs that module's input data too. A page of example FACTS data for module development (climate, sea-level and totaled outputs) is planned. This step will link to it once it exists.

<!-- TODO: shared_input_data/ is empty in roundtrip/. Decide what (if anything) contributors need there for a run once the fingerprint data moves into its own module, then update this step. -->
<!-- TODO: link to the FACTS Example Data page once it exists. -->



### Step 6: Publish to Zenodo

1. Create a new upload on [Zenodo](https://zenodo.org), upload your `.tgz` file(s), add a title, description, authors, and license, then **publish**. In the description, include or link to instructions for generating the data (required; see [Module requirements](module_requirements.md#4-input-data-must-be-archived-and-publicly-available-such-as-a-zenodo-record)).

    !!! tip "No Zenodo account?"
        We're happy to upload the record for you in the fact-sealevel Zenodo community. Reach out on GitHub or in the FACTS Slack workspace.

2. Copy the download URL of each file. Use this form:
   ```
   https://zenodo.org/records/<record-id>/files/<archive-name>.tgz
   ```
   Zenodo also shows other forms, such as `https://zenodo.org/api/records/<record-id>/files/<archive-name>.tgz/content`. Use the form above in your YAML and download commands so every module looks the same.
3. Check that the URL works without logging in. `-f` makes `curl` stop with an error if the URL is wrong, instead of saving an error page that `tar` then fails on:
   ```bash
   curl -fL https://zenodo.org/records/<record-id>/files/<archive-name>.tgz -o /tmp/check.tgz && tar -tzf /tmp/check.tgz | head
   ```

Each new **version** of a Zenodo record gets its own record ID. If you update your data later, publish a new version and update the URLs in your module YAML and on the docs site (step 7) at the same time.

### Step 7: Add the download instructions

**a. Module YAML (in `facts-module-registry`).** List your archive URL(s) in the comment block at the top of your module YAML, the same way the existing modules do:

```yaml
# Input data archive:
# https://zenodo.org/records/<record-id>/files/my_module_project_data.tgz
```

We prefer the URL on its own line, as above. Putting it on the same line (`# Input data archive: https://...`) is also accepted. For several archives, list one URL per line.

**b. This docs site ([fact-sealevel.github.io](https://github.com/fact-sealevel/fact-sealevel.github.io)).** Open a pull request that adds a section for your module to [`docs/getting_started/downloading_input_data.md`](../getting_started/downloading_input_data.md), under **Module-specific input data**. This is the only place users copy download commands from. Use this template:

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
- The download size is the compressed size of your archive(s). If there is more than one, give the total and each part, for example `31 MB (two downloads: 6.8 MB + 24.2 MB)`.
- Repeat the `curl` and `tar` lines for each extra archive. If your module uses a shared `input_dir_name`, use that name in the paths.
- If your archive has a top-level folder, add the `mv` line from [rule 3](#3-dont-wrap-the-contents-in-an-extra-top-level-folder) after its `tar` line.
- Keep each command on one line, and use paths relative to the workspace root (`data/module_specific_input_data/...`) so they match the rest of the page.
- In the description of this PR, link to your registry PR (c). Your registry PR is merged first, so users never see download commands for a module that isn't in the registry yet.

**c. Include relevant material in your `facts-module-registry` pull request.** In your registry PR (the draft from [Before you start](#draft-your-module-yaml)), add the Zenodo URL(s) to the YAML header and mark the PR ready for review. In the PR description, include the Zenodo record link and DOI, the license, a `tar -tzf` listing of each archive, and `feb check-data` output from a fresh extraction (step 4). A pull request template for registry submissions is in progress.

---

## Checklist for your pull request

- [ ] The data uses stable, portable file formats (no `pickle`, `joblib`, `.rds`, or `.RData` files)
- [ ] The data directory name matches `module_name`, or a shared `input_dir_name` that is a prefix of each module name
- [ ] Every module-specific `file` / `dir` input in the YAML exists at `<module dir>/<filename or default_value>` after extraction
- [ ] The archive has no extra top-level folder (or, for an already-published archive, the download commands include the `mv` line from rule 3) and no `.DS_Store`, `._*`, or `__MACOSX` files
- [ ] No new files in `shared_input_data/`, and no files that another module produces at run time
- [ ] `feb check-data` passes on a fresh extraction of the published Zenodo archive(s)
- [ ] The Zenodo record is published, and the URL(s) work without logging in
- [ ] Instructions for generating the data are in, or linked from, the Zenodo description
- [ ] The URL(s) are listed in the module YAML header comment in `facts-module-registry`
- [ ] Download commands are added to `docs/getting_started/downloading_input_data.md` on the docs site

Questions? We are happy to help with this process! Please don't hesitate to raise an issue on GitHub or ask a question in the FACTS Slack workspace! 