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

## Publishing

Publishing versions of the package is done using basic `npm` functions
`npm version` and `npm publish`.

## Continuous Integration

The continuous integration server is a private Raspberry Pi 3 Model b using
Jenkins. Jenkins was configured to react on GitHub Webhooks to automatically
build and test new commits on the `master`, `develop` or on Pull-Request
branches.
Additionally Jenkins uses the Pipeline plugin to do the steps described in the
`Jenkinsfile`.
Also a specific *badge generation API* was developed to generate the npm
version, test result and test coverage badges in the README. This is closed
source and hard coded to point to certain URLs.

### Raspberry Pi Specifics

Since `Puppeteer` does not provide a `chromium` build for arm architectures,
the Raspbian Chromium-Browser is used. Thus the tests include specific
alternatives for a not found bundled version by using `chrome` or
`chromium-browser` as `executablePath` values.

### Jenkins Setup

Jenkins was installed from a stable release repository. 
The job is a GitHub Repository (Multibranch Pipeline) job. It was setup to only 
run on `master`/`develop` as well as all pull requests from origin and pull requests
from forks only for `users with Admin or Write permission`. Also the repository is
wiped out and cloned everytime, to make sure old files are gone.

It was configured with
following Plug-Ins (not sure if complete or everything still necessary):
* [Email Extension Plugin](https://wiki.jenkins.io/display/JENKINS/Email-ext+plugin) - sending emails about Build Status to the committing user (and maybe additional static people)
* [embeddable-build-status](https://wiki.jenkins-ci.org/display/JENKINS/Embeddable+Build+Status+Plugin) - embeddable build status for the package README
* [GitHub plugin](http://wiki.jenkins-ci.org/display/JENKINS/Github+Plugin)
* [GitHub Api Plugin](https://wiki.jenkins-ci.org/display/JENKINS/GitHub+API+Plugin)
* [HTML Publisher plugin](http://wiki.jenkins-ci.org/display/JENKINS/HTML+Publisher+Plugin) - publish coverage and Typedoc
* [Pipeline](https://wiki.jenkins-ci.org/display/JENKINS/Pipeline+Plugin) - Pipeline support, build information from `Jenkinsfile`
* [Pipeline: GitHub](https://wiki.jenkins.io/display/JENKINS/Pipeline+Github+Plugin)
* [Role-based Authorization Strategy](https://wiki.jenkins.io/display/JENKINS/Role+Strategy+Plugin) - used to make only specific parts readable, if not logged in
* [Simple Theme Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Simple+Theme+Plugin) - theme Jenkins
* [ThinBackup](https://wiki.jenkins-ci.org/display/JENKINS/thinBackup) - automated backups

Some of these are explicitly used in the `Jenkinsfile`.