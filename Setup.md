# Setup

`markdown-elearnjs` was developed using
[Visual Studio Code](https://code.visualstudio.com/) with following extensions:

* [TSLint](https://marketplace.visualstudio.com/items?itemName=eg2.tslint) -
TypeScript linting
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) -
JavaScript linting
* [Live Sass Compiler](https://marketplace.visualstudio.com/items?itemName=ritwickdey.live-sass) -
Compiling Sass/Scss on the fly
* (optional) [Coverage Gutters](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters) -
display test coverage in VSCode

Also `node.js v10.5.0` or greater was set up with the following global packages:

* `eslint` JavaScript linting (used by VSCode ESLint)
* `typescript` actual TypeScript support (used by VSCode TSLint)
* `tslint` necessary for linting of TypeScript code in VSCode (used by VSCode TSLint)
* `nyc` for test coverage generation
* (optional) `npm-check-updates` used for automated dependency updates

Other packages necessary are contained in the `package.json`.
