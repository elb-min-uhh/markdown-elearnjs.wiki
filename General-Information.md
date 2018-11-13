# General Information

General information about the package and how it should be handled are given
here.

## Dependencies and elearn.js bundling

Besides the `elearn.js` all dependencies are defined in the `package.json`
and should be updated regularly. This can be done for example using 
`ncu -a --packageFile PATH/TO/package.json` (check [Setup](Setup#setup)).

The `elearn.js` and its extensions are statically bundled. They can be
automatically updated by using the `update_assets.sh` script but this script
will only update known files. If additional files are added to the remote
repositories, they need to be added manually to the script.
The script is located under `scripts/update_assets.sh`. To get usage
information run the script with `--help` or `-h`. When using `-b develop`
the branch `development` will automatically selected for `clickimage.js`
and `timeslider.js`.

You should always run tests after updating the dependencies or bundled
`elearn.js` versions. Check the [Tests Wiki](Tests).

## Updating Workflow

So the expected workflow is:

1. Update `elearn.js` or one of the bundled extensions
2. Update `elearn.js` in `markdown-elearnjs` using `./scripts/update_assets.sh`
(with additional parameters if necessary)
3. Commit updated version
4. Publish updated version (`npm version patch`, `npm publish`, `git push`, `git push --tags`)
5. Update `atom-elearnjs` and `vsc-elearnjs` dependencies so `markdown-elearnjs` is updated.
This can be done for example using `ncu -a --packageFile PATH/TO/package.json` (check [Setup](Setup#setup))
6. Publish updated versions, check corresponding Wikis on how to do so