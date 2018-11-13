# Developer Setup Guide

## Who's this guide for?
This guide is for anyone working on contributing to the development and implementation of Pocket Core. This guide will evolve alongside the development of this project and will be kept updated if any major changes that affect this setup process.

# Go environment
To get started find out how to install the following pre-requisites for your current system:

- Go version: 1.11 [https://golang.org](https://golang.org).
- Correct GOPATH setup [https://github.com/golang/go/wiki/SettingGOPATH](https://github.com/golang/go/wiki/SettingGOPATH).
- Install [dep](https://github.com/golang/dep) for dependency management.

## (Optional) Using symlinks to setup GOPATH
You can always setup symlinks if you want to have control over your directory structure while developing for any GO project. Just create a symlink from your projects directory to the `$GOPATH/src/github.com/pokt-network/pocket-core` directory and you should be good to go.

# Installing dependencies
The project uses the [dep](https://github.com/golang/dep) package management system, so to install dependencies you only need to run:

`dep ensure`

# Running the project
Currently the main entrypoint for running the Pocket Core application is through the cmd package, so you can run it like this (from the root directory of the project):

`go run cmd/pocket_core/main.go`

# Code style and formatting
The project is adhering to the official golang style guidelines found [here](https://github.com/golang/go/wiki/CodeReviewComments). This will be taken into consideration when performing Pull Request reviews and it will be helpful to save the Pocket Core Team review time if your code is already formatted to standard.

## (Optional) Use EditorConfig
Pocket Core is already configured to use [EditorConfig](https://editorconfig.org/) to help your favorite text editor to format your code up to the project standard and helping maintain the overall structure and readability the same for all files.