Welcome to the team!

# Getting Started

## Prerequisites

1. Node v12+ and NPM

## Set up local dev project

1. Clone this repository with `git clone`
2. `cd` into the repository's `/source` folder and run `npm install` to install all project dependencies.

## Running the app

You could either run `npm start` or use VSCode's [live server plugin](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer).

# Get to know the code

The first place you should visit is our [JSDocs page](https://jackie1342.github.io/cse110-w21-group13/docs/) which contains detailed description of functions and their usage.

## Project structure

Here we describe key folders and their purposes:

1. `/src`: Contains source code of the app. Inside the folder you can find web components inside the `/components` folder, general JS scripts inside `/scripts` folder, and CSS styles inside the `/styles` folder. The `/instrumented` folder contains auto-generated instrumented JS files that allow Cypress (our end-to-end testing tool) to generate coverage reports. You do not need to worry about this folder as it is generated automatically.
2. `/tests`: Contains Jest unit tests. Subfolders `/cross_browser` and `/manual` contain cross-browser and manual test results, respectively.
3. `/cypress`: Contains Cypress configuration files and integration tests under the `/integration` folder.

# Contributing

Here we will talk about the step-by-step contributing guidelines and best practices.

1. Create a new branch for your contribution, ensure that the name of the branch represents what you plan on contributing.
2. Before changing code, run `npm run watch`. Make changes to the codebase on the branch and commit. To run the app locally, run `npm start`.
3. Right before committing, Husky will run ESLint on all JS files to enforce consistent code standards. Your commit will be blocked if there are any errors and it is *your* responsibility to fix them before committing again.
4. Once committed, push branch and your changes to our remote GitHub repository and create a new pull request. Request at least one reviewer to examine your code. If your PR is associated with an issue, link the issue number in the PR as well so the issue can be automatically closed when the PR is merged.
5. Our CI workflow will also be triggered upon new PRs to make sure there are no lining errors and regressions.
6. Once all reviewers approved your code, you are free to merge to master and delete your feature branch. Our CD workflow will generate new JSDocs and coverage reports based on your changes and deploy them to the `gh-pages` deployment branch. Congrats!