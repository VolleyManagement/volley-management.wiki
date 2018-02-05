# Development Environment Setup Guide

🏗 UNDER CONSTRUCTION 🏗

This page describes all required steps you need to perform to get you up and running with development environment

## Product

### Backend

TBD

Have to mention SQL server, local IIS

### Frontend

TBD

## Supporting

### App Secrets

TBD

### Cake build

TBD

### SonarLint

We use Sonar as code quality tool. Therefore we use SonarLint as a local development tool to keep code clean.

This section gives a high level overview of steps required for you to perform to get it configured for your local Visual Studio

1. Get SonarLint extension for Visual Studio. See [SonarLint for VS](https://www.sonarlint.org/visualstudio/) page.
2. Get SonarCloud token
   1. Login to [sonarcloud.io](https://sonarcloud.io/)
   2. Go to My Account -> Security
   3. Generate token to be used by SOnarLint to authenticate
   4. Copy that token - you won't be able to see it anymore.
3. Connect SonarLint
   1. Go to VS: Menu 'Analyze' > 'Manage SonarQube Connections'
   2. Enter following data:
      1. SonarQube server: `https://sonarcloud.io/`
      2. Username/Token: token you generated at one of the previous steps
4. Profit!