# testing-action-adapter

Shared GitHub Actions for ioBroker testing workflows: Adapter tests

## Inputs

| Input                      | Description                                                                                                                                                                                          | Required?  |           Default            |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|:----------------------------:|
| `node-version`             | Node.js version to use in tests. Should be LTS.                                                                                                                                                      | ✔          |              -               |
| `engine-strict`            | Activate npm checking of engine requirements for all packages including dependencies.                                                                                                                | ❌          |           `'true'`           |
| `install-command`          | Overwrite the default install command. When changing this, `package-cache` may need to be disabled.                                                                                                  | ❌          |          `'npm ci'`          |
| `package-cache`            | For which package manager dependencies should be cached. Set to `'false'` or `''` to disable caching. More documentation [here](https://github.com/actions/setup-node#caching-global-packages-data). | ❌          |           `'npm'`            |
| `os`                       | The operation system to use                                                                                                                                                                          | ✔          |              -               |
| `build`                    | Set to `'true'` when the adapter needs a build step before testing                                                                                                                                   | ❌          |          `'false'`           |
| `build-command`            | Overwrite the default build command                                                                                                                                                                  | ❌          |      `'npm run build'`       |
| `extra-tests`              | Add an additional command to run before ioBroker's tests                                                                                                                                             | ❌          |              -               |
| `unit-test-check-pattern`  | Unit tests only run if the output of `npm run` contains this pattern                                                                                                                                 | ❌          |        `'test:unit'`         |
| `unit-test-command`        | Overwrite the default unit test command                                                                                                                                                              | ❌          |    `'npm run test:unit'`     |
| `integration-test-command` | Overwrite the default integration test command                                                                                                                                                       | ❌          | `'npm run test:integration'` |
| `screenshots-path`         | Optional path to screenshots that must be saved as archive (artifact `artifacts-<os>-<node-version>`), like `tmp/screenshots/**/*.png`                                                               | ❌          |              -               |

## Usage

```yml
# ... rest of your workflow ...

jobs:
  adapter-tests:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        node-version: [22.x, 24.x]
        os: [ubuntu-latest, windows-latest, macos-latest]

    steps:
      - uses: ioBroker/testing-action-adapter@v1
        with:
          node-version: ${{ matrix.node-version }}
          os: ${{ matrix.os }}
          # build: 'true' # optional

  # ... other jobs
```

The action uses Node.js 24 based actions (`actions/checkout@v7`, `actions/setup-node@v7`, `actions/upload-artifact@v7`). Self-hosted runners must be at least version 2.327.1.

## Changelog

### **WORK IN PROGRESS**
- (GermanBluefox) Updated `actions/checkout`, `actions/setup-node` and `actions/upload-artifact` to v7
- (GermanBluefox) `package-cache: 'false'` now also disables the automatic caching of `actions/setup-node`
- (GermanBluefox) The screenshot artifact is now named `artifacts-<os>-<node-version>`, so the jobs of an OS/Node.js matrix no longer fail with a name conflict
- (GermanBluefox) Updated the usage example to Node.js 22.x and 24.x

### 1.1.2 (2026-06-19) 
- (@mcm1957) Dependencies have been updated
