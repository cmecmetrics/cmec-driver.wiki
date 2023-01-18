This page documents all of the steps to release a new version of cmec-driver on conda-forge.

### Release new version in GitHub
Merge all required changes to the main branch.

Go to the [Releases](https://github.com/cmecmetrics/cmec-driver/releases) page. 
1. Click "Draft a new release".
2. Click "Choose a tag" and type the version number of the new release. If the new tag does not yet exist, click on "Create new tag" in the drop-down menu. 
3. In the release title bar, type the version number with a leading "v". For example, the title for version 1.1.9 is "v1.1.9". 
4. Add information about the new release in the text box. 
5. Keep the "Set as latest release" button checked, unless otherwise needed.
6. Click "Publish release" to publish the release.

### Get the SHA256 sum  
Once the new release is available, download the tar.gz file for that release. In a terminal, use the following command after editing the cmec-driver version:
`openssl SHA256 cmec-driver-version.tar.gz`

Save this hash for updating the conda feedstock.

### Update the conda feedstock

The cmec_driver conda feedstock is here: https://github.com/conda-forge/cmec_driver-feedstock

Note that the conda package is "cmec_driver" (with an underscore).

If you do not already have a fork of the cmec_driver conda feedstock, create one now.

Make sure your fork is synced with the parent conda-forge feedstock.

In your fork, open the recipe/meta.yaml in a text editor. You will change two lines.

1. Update [the version](https://github.com/conda-forge/cmec_driver-feedstock/blob/main/recipe/meta.yaml#L2) with the new version number.
2. Update [the SHA256 hash](https://github.com/conda-forge/cmec_driver-feedstock/blob/main/recipe/meta.yaml#L10) with the SHA256 sum for the new version.

Commit your changes in a **new branch**.

Open a pull request to the main branch of the parent feedstock on conda-forge. Follow the directions in the pull request. When all of the requirements are met, you can merge the pull request.

### Verify
Check the [conda-forge page](https://anaconda.org/conda-forge/cmec_driver) for cmec_driver to verify that the new version is available. It may take several hours to appear after merging the pull request.