# Migrating your module to the FACT-sealevel organization

!!! note "This step is optional"
    **Your module does not need to be in the fact-sealevel GitHub organization to work in FACTS.** A module in a repository under your own GitHub account works exactly the same way, as long as it meets the [module requirements](module_requirements.md).

    Migrating is an option for modules that are already part of FACTS, so that FACTS modules can live in one place. You can do it at any time, or not at all. If you're still building or submitting your module, finish those steps first and come back to this page later, if you decide to migrate.

Migrating moves your module's GitHub repository into the [fact-sealevel organization](https://github.com/fact-sealevel). You keep maintaining the module: you'll have access to the repository after it moves, and you still make releases and open registry pull requests as before.

Moving the repository itself is quick, and GitHub keeps its history, issues and releases. The main thing to manage is your module's **container image**. The image doesn't move with the repository, so the steps below publish it under the organization and point your module's registry entry at the new location.

## Before you start
Contact the FACTS development team to say that you'd like to migrate. To transfer a repository into the organization, you need permission to create repositories there, so the team will set that up with you. The team will also check that the organization is set up to publish and host your module's container image.

You'll need:

- Admin access to your module's repository.
- Your module's current image path, for example `ghcr.io/<your-username>/<module-name>`, and its released version tags.

## Step 1: Transfer the repository
1. In your module's repository, go to **Settings → General**. Under **Danger Zone**, select **Transfer ownership**.
2. Enter `fact-sealevel` as the new owner and confirm.

The repository is now at `github.com/fact-sealevel/<module-name>`. GitHub redirects links, clones, fetches and pushes from the old location. However, **don't create a new repository with the same name under your account**: that permanently deletes the redirects.

## Step 2: Update links to the repository
Redirects keep old links working, but update them where you can:

- **Local clones**: point each one at the new location.
  ```bash
  git remote set-url origin git@github.com:fact-sealevel/<module-name>.git
  ```
- **Repository links in your module's files**, such as `README.md`, `pyproject.toml` and `CHANGELOG.md`.
- **Your module's Zenodo record**, if it links to the repository. You can edit the record's metadata without publishing a new version.

## Step 3: Publish the container image under the organization
Your existing images stay at `ghcr.io/<your-username>/<module-name>`. They don't move with the repository. The module template's `container` workflow names images after the repository's owner, so from now on it publishes to `ghcr.io/fact-sealevel/<module-name>`.

1. Push a commit to `main`, or re-run the `container` workflow from the repository's **Actions** tab. The workflow publishes the image to `ghcr.io/fact-sealevel/<module-name>` with the `edge` tag.
2. **Make the new package public.** GitHub creates new packages as private, even when the repository is public. Ask a member of the FACTS development team to change its visibility, or follow [Make the container image public](build_facts_module_tutorial.md#make-the-container-image-public) if you have access.
3. Confirm that anyone can pull the image:
   ```bash
   docker logout ghcr.io
   docker pull ghcr.io/fact-sealevel/<module-name>:edge
   ```

## Step 4: Publish a versioned image
The module registry refers to images by version tag, so publish a versioned image under the organization. You can do this in either of two ways:

- **Issue a new release.** Push a version tag (for example, `v0.2.1`) and the `container` workflow publishes `ghcr.io/fact-sealevel/<module-name>:0.2.1`.
- **Copy an existing version.** If you don't want to make a new release, copy the image you already published. This keeps the image identical (same digest), including all of its platforms. You need permission to publish packages in the organization; otherwise, ask the FACTS development team to run it.
  ```bash
  docker login ghcr.io
  docker buildx imagetools create \
      --tag ghcr.io/fact-sealevel/<module-name>:<version> \
      ghcr.io/<your-username>/<module-name>:<version>
  ```
  Repeat for any earlier versions you want available under the organization.

## Step 5: Update your module's registry entry
In the [FACTS module registry](https://github.com/fact-sealevel/facts-module-registry), change `container_image` in your module YAML to the new image path and version:

```yaml
container_image: "ghcr.io/fact-sealevel/<module-name>:<version>"
```

Open a pull request with the change, following the [registry tutorial](submit_module_to_fmr_tutorial.md). Once it's merged, new experiments set up with FEB use the image from the organization.

## Step 6: Keep your old images
**Don't delete the package under your own account.** Experiments that were set up before the migration still point to `ghcr.io/<your-username>/<module-name>`, and they only keep working while those images exist.

If you'd like to delete your old package eventually, first copy every version that existing experiments use into the organization (step 4), and check with the FACTS development team.

## After migrating
You keep maintaining your module as before. Make changes in the repository at its new location, issue releases, and update the registry entry as described in [Updating your module](index.md#updating-your-module).
