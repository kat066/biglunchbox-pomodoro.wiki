# CI/CD Pipeline

This page describes some key tools used for continuous integration and deployment. **As tested, all the below tools are working as intended**.

## Linting and code style

1. ESLint - Static code analysis tool on Javascript code. Used to ensure a coherent JS code standard across the codebase. ESLint VSCode plugin is installed on developer machines to aid the detection and correction of coding standards.

2. Husky - Tool (NPM package) used to improve Git commit quality. Integrates with ESLint by automatically linting and fixing JS code on commit.

3. Prettier - Opinionated code formatter. May use in future phases.

## Code quality

1. CodeFactor - Automatic code analysis.

## Unit test

Jest - JS unit testing. Integrates with GitHub Actions to run unit tests and update coverage report on new PR.

## Documentation

1. JSDocs - Annotate JS source code and auto-generate documentation. Integrates with GitHub Actions to generate docs on new PR.

## Pipeline Diagram

[[image/Pipeline_Diagram.jpg|Pipeline_Diagram]]

## Pipeline Video


_[Pipeline Video](https://user-images.githubusercontent.com/63212870/171967558-1208ae58-5634-4e34-bc77-195bc9908f2b.mp4)_


