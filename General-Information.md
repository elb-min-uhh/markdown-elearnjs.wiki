# General Information

General information about the package and how it should be handled are given
here.

## Dependencies and elearn.js bundling

Besides the `elearn.js` all dependencies are defined in the `package.json`
and should be updated regularly.

The `elearn.js` and its extensions are statically bundled. They can be
automatically updated by using the `update_assets.sh` script but this script
will only update known files. If additional files are added to the remote
repositories, they need to be added manually to the script.
The script is located under `scripts/update_assets.sh`. To get usage
information run the script with `--help` or `-h`. When using `-b develop`
the branch `development` will automatically selected for `clickimage.js`
and `timeslider.js`.

You should always run tests after updating the dependencies or bundled
`elearn.js` versions. Check the [Tests Wiki](Tests)