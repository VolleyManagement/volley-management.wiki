# Development Environment Setup Guide

🏗 UNDER CONSTRUCTION 🏗

This page describes all required steps you need to perform to get you up and running with development environment

## Product

### Backend

TBD

Have to mention SQL server, local IIS

### Frontend

## Angular development environment setup ##

### Set up the Development Environment ###
You need to set up your development environment before you can do anything.
Install [Node.js](https://nodejs.org/en/download/) and [npm](https://nodejs.org/en/download/) if they are not already on your machine.
Verify that you are running at least node 6.9.x and npm 3.x.x by running 'node -v' and 'npm -v' in a terminal/console window. Older versions produce errors, but newer versions are fine.
Then install the Angular CLI globally
'npm install -g @angular/cli'.

### Restore npm packages ###
Go to the project directory (src\VolleyManagement.WebClient\spa).
Run 'npm install'

### Serve the application ###
Go to the project directory (src\VolleyManagement.WebClient\spa) and launch the server
'ng serve --open'.
The ng serve command launches the server, watches your files, and rebuilds the app as you make changes to those files.
Using the --open (or just -o) option will automatically open your browser on http://localhost:4200/.
Another option is to run 'npm start' from the project directory it will run 'ng serve'.

#### Local JSON metadata for VOU integration development

VOU integration uses JSON files which contain metadata about what information to display. In production we use Azure Blob Storage to serve those files.

In order to support development workflow you could configure local environment to help you.

1. Install Azure Storage Emulator. [Dwonload link](https://go.microsoft.com/fwlink/?linkid=717179&clcid=0x409)
2. Install Azure Storage Explorer. [Download link](https://azure.microsoft.com/en-us/features/storage-explorer/)
3. Create blob container named "volleymanagement".
4. Upload metadata files into it.
5. Profit!

**Note:** Check out `environment.json` inside WebClient to check if your path matches. Or if you want to deviate from defaults.

## Supporting

### App Secrets

We integrate with a couple of external systems. In order to support development environment you have to obtain appropriate credentials and deploy it locally.

In order to avoid sensitive information disclosure we store secrets outside of repository.

**IMPORTANT:** DO NOT COMMIT ANY ACCESS KEYS/PASSWORDS/ETC INTO SOURCE CONTROL. ESPECIALLY PUBLIC REPOS.

First of all you have to create file to store values. Copy [template](https://github.com/VolleyManagement/volley-management/blob/master/dev-env/AppSettingsSecrets-template.config) file into folder one level above root repository. See WebConfig.xml configuration in VolleyManagement.UI project as a guide.

#### Google OAuth

1. Follow next [steps](https://developers.google.com/youtube/analytics/registering_an_application#Create_OAuth2_Tokens) to create credentials
   1. Enter `https://localhost:44300` as Authorized JavaScript origins
   2. Enter `https://localhost:44300/signin-google` as Authorized redirect URIs
2. Google will generate 2 values: Client Id and Client Secret.
3. Add those as values into config file with following keys: `GoogleClientId` and `GoogleClientSecret`

#### reCaptcha

1. Log into your Google account.

2. Go to [reCAPTCHA](https://www.google.com/recaptcha) click on 'Get reCAPTCHA'.

3. Choose the type of reCAPTCHA. Select 'reCAPTCHA V2'. Add 'localhost' into Domains.

4. Click "Register"

5. Save Site key and Secret key

6. Click "Save Changes"

7. Open AppSettingsSecrets.config in editor.

8. Add those as values into config file with following keys: `RecaptchaSiteKey` and `RecaptchaSecretKey`

#### SendGrid

We use SendGrid for production. For development there is service which writes email to the debug log.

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