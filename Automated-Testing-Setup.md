# Automated Testing

Read [[Test Automation Strategy|Test-Automation-Strategy]] page before reading this.

## Unit Tests

Project uses xUnit framework.

* Run tests using `dotnet`

> `dotnet test src/VolleyManagement.sln --filter Category=@unit`

_Note: You can skip `filter` parameter as all tests are applicable for unit tests right now. This is added for cases when we need Integration test which has no corresponding unit test workflow._

* Run using Visual Studio UI

_Note: Tests are configured to output all logs into Debug, and `test-run.log` file._

Checkout [[guide|How-To-Create-New-Test]] on how to write test to leverage project specific test setup.

## Integration Tests

Integration tests are built on top of the same infrastructure as unit tests use. Given current requirements we can reuse it. Once it grows we will address the difference.

In order to run tests you need to perform 2 steps:

1. Tell test runner to run tests for specific category.

Below are instructions how to do it for various test run options.

  * Run tests using `dotnet`

  > `dotnet test src/VolleyManagement.sln --filter Category=@azurecloud`

  _Note: supported categories are: `@azurecloud`, `@onpremsql`._

  * Run using Visual Studio UI

  Group Test Explorer view by Traits. Run tests for required trait.

2. Configure infrastructure to run fixture for integration tests.

  * For specific test project locate `test-config.json` file.

      Valid targets are: `AzureCloud`, `OnPremSql`

  * OR set environment variable `VOLLEYM_TESTTARGET`. Same values are applicable.
    _Note: Environment variable will affect all test projects_

_Note: Tests are configured to output all logs into Debug, and `test-run.log` file._

## API Tests

Project uses [Karate](https://github.com/intuit/karate) to test API.

Before you run them you need to run application locally.

1. Open `karate-tests` VS Code workspace
  
  * install recommended extensions

2. Download Karate Standalone using script.

> `.\get-karate.ps1`

3. Install latest Java Runtime.

4. Set Environment variables required to run locally:

> `.\set-dev-envirronment.ps1`

_Note: You might need to restart VS Code in order for variable to take effect_

5. Run all tests:

> `java -jar karate.jar -e dev .`

6. You can use Karate Runner extension to run any particular test as well.
