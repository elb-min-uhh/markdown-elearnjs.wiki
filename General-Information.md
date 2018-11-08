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
