The `master` and `develop` branch shall have the following workflows:

1. All `develop-*` pulls to `develop` shall be validated.
1. The `develop` branch shall be pulled to `master`.
1. The `develop` pull to `master` shall be validated before it is deployed.
1. The `develop` branch shall be deployed to https://tess-dev.org/`
1. The `master` branch shall be validated before it is deployed.
1. The `master` branch shall be deployed to `https://tess.org/`
