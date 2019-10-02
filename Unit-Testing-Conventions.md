# 🚧[Outdated]🚧 Unit Testing

## Unit + Integration Tests

To be updated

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

## Web UI

TBD
