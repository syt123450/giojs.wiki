We are excited that you would like to contribute to open source projects like we do!

- [Pull Request Guidelines](#pull-request-guidelines)
- [Project Structure](#project-structure)
- [Development Setup](#development-setup)

## Pull Request Guidelines
Dont's:
1. DO NOT submit PR against master branch.
2. DO NOT check into `build` folder in commits.

Do's:
1. Checkout a new branch from a relevant branch for development.
2. Run `npm test` and make sure all tests pass before submitting a PR.

If you are going to:
- Refactor/Optimization/Bug fix
  - Put `(<title> fix #<issue-id>)`in your PR title for a better release log, e.g. `update entities encoding/decoding (fix #3899)`.
  - Provide detailed description in the PR.
  - Add relevant tests
  - Run tests. Make sure newly added code does not break existing functionalities
  ```shell
  git checkout -b i-found-a-bug
  
  # ... fix the bug ...
  
  # only continue to next step if all tests passed
  npm test 
  
  git add <relevant-files-that-have-been-modified>
  
  git commit -m 'update entities encoding/decoding'
  
  git push origin i-found-a-bug
  ```
  - Don't forget to submit a pull request :P
  
- New feature
  - "Provide convincing reason to add this feature. Ideally you should open a suggestion issue first and have it greenlighted before working on it."
  - Create a new branch
  - Add test cases
  - Submit pull request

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

Unit tests for each module of the source file. Help NEEDED here.
 
- **`website`**: 

Source code for the official website of Gio.js. 

## Development Setup
Node.js (version) is required.

1. `Fork` the repo to your Github account.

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
yarn install
```