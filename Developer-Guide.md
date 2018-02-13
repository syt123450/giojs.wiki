We are excited that you would like to contribute to open source projects like we do!

- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Pull Request Guidelines](#pull-request-guidelines)

## Development Setup
Node.js (version) is required.

1. `Fork` the repo.

2. Clone your copy of Gio.js repo to your local machine.
```shell
git clone https://github.com/<your-github-id>/Gio.js.git
```
3. Install dev tools/libs
- Option 1: npm
```Shell
npm install 
```
- Option 2: yarn
```Shell
yarn add
```

## Project Structure
- **`assets`**: 

Static resource and production dependencies (stat.min.js & three.min.js)

- **`build`**: 

Contains files for distribution. This folder will only be updated if there is a new release. Latest development is reflected in branches.

- **`examples`**: 

Carefully selected examples to illustrate major functionalities of the API.

- **`src`**: 

Source code.

- **`test`**:

Unit tests.
 
- **`website`**: 

Source code for the official website of Gio.js. 

## Pull Request Guidelines
- Refactor/Optimization/Bug fix
  - Add `(fix #xxxx[,#xxx])` (#xxxx is the issue id) in your PR title for a better release log, e.g. `update entities encoding/decoding (fix #3899)`.
  - Provide detailed description in the PR.
  - Add relevant tests
  - Run tests. Make sure newly added code does not break existing functionalities
  ```shell
  npm test
  ```
- New feature
  - "Provide convincing reason to add this feature. Ideally you should open a suggestion issue first and have it greenlighted before working on it."
  - Create a new branch
  ```shell
  git checkout -b my-new-feature
  git commit -am 'Description for new feature'
  git push origin my-new-feature
  ```
  - Add test cases
  - Don't forget to submit a pull request :P
(This only contains simplest, copy from https://markvis.js.org/#/?id=motivation, we may add more to this page)