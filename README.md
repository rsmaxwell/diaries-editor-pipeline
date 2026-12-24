# diaries-editor-pipeline

This repository contains the Jenkins pipeline that tests the Diaries Editor and builds and publishes its image
`docker.io/rsmaxwell/diaries-editor`.

## Inputs

- Source: the Diaries parent repository `rsmaxwell/diaries` (`main`), checked out with its submodules; the Editor
  is the `diaries-editor` submodule.
- Pipeline files: `Jenkinsfile`, `KubernetesPod.yaml`.

## Stages

1. `prepare` (container `tools`): check out the parent with submodules into `project/` and run
   `scripts/prepare.sh` (version and build information).
2. `test` (container `node`, `node:26-bookworm-slim`): `diaries-editor/scripts/test.sh` installs Chromium,
   runs `npm ci`, then runs the whole Karma suite once headlessly with `karma-ci.conf.js`. The JUnit report
   `diaries-editor/test-results/karma-results.xml` is recorded in Jenkins. A failing test fails the build here,
   so no image is built or pushed.
3. `image` (container `buildkitd`): `diaries-editor/scripts/image.sh` builds `scripts/files/Dockerfile`
   (`npm ci`, production `ng build`, nginx runtime) and pushes `0.0.9-build-<BUILD_ID>` and `integration`.

## Output

- Image `docker.io/rsmaxwell/diaries-editor:<version>` (also tagged `integration`). Production uses the tag set in
  the Playbooks repository (`roles/diaries`).
