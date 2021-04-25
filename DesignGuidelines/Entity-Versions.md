# Handling Entity Versions

_*TL;DR;*_

_*Versioning of entity is our approach to handle concurrency. We use Optimistic concurrency. Every entity should support that*_

_*In order to handle Integration tests with Azure Table Storage and version test framework has certain capabilities that you should be aware of.*_

According to ADR-0007 Use Optimistic Concurrency, we need to handle version information for each entity.

Version points at unique revision of entity's state.

Say you just created a player it got version 1, when you change something it will receive version 2.

When you try to update entity you supply the version you got when you retrieved the entity. During update operation this version will be checked against actual version in the store. If that version has changed since you retrieved it operation will fail. And consumer code should re-fetch the entity and repeat the update if necessary.

## API Layer

API will enforce certain behavior for state changing operations.
"EntityVersion" is a required field. And if that field is not populated HTTP [428](https://httpstatuses.com/428) Precondition Required will be returned.

When Entity Version does not match the one stored by the system HTTP [412](https://httpstatuses.com/412) Precondition Failed error will be reported.

## Domain Layer

Every entity that could be a subject to race conditions should have Entity Version field. This value should also be persisted.

No additional behavior is expected to be implemented.

## Persistence layer

### Azure Table Storage

As Table storage already has this concept responsibility of the implementer is to properly map version information.

## Tests

There is a certain challenge with supporting versions in integration tests.

Azure Table Storage manages version information on its own. We can't say I want version to be `version123` after you store the updated state.

### Problem statement

As a developer I want to write a readable and reproducible test:

Example: Create

```gherkin

Scenario: Create player
  Given I have CreateRequest
    | FirstName | LastName |
    | John      | Smith    |
  When I execute Create
  Then player is created
  And player is returned
  And PlayerCreated event is produced
    | TenantId  | Version  | PlayerId | FirstName | LastName |
    | <default> | version1 | player1  | John      | Smith    |

```

As you can see the goal is to write a scenario where version value is plain and simple - `version1`. It tells the reader of the test that we expect certain not empty version to be returned. Also it might hint it is the first version as well.

In fact when test runs and this entity gets created a version will look like `2021-04-25T06:02:53.393Z`.

Let's consider a slightly more complicated scenario for updating:

```gherkin

Scenario: PlayerNameCorrected event
  Given player exists
    | Id                  | Version  | FirstName | LastName |
    | correct-name-evt-id | version1 | Marko     | Ivanov   |
  And I have CorrectNameRequest
    | PlayerId            | EntityVersion | FirstName | LastName |
    | correct-name-evt-id | version1      | Jane      | Doe      |
  When I execute CorrectName
  Then PlayerNameCorrected event is produced
    | TenantId  | PlayerId            | Version  | FirstName | LastName |
    | <default> | correct-name-evt-id | version2 | Jane      | Doe      |
    
```

Here you can see `version1` and `version2` are in play. But again they are here for readability and repeatability of the test - actual values during integration test will be created by Table Storage.

### Solution

The solution we came up with is slightly complicated and might need a future refactoring.

We have several components in play:

- Decorators around AzureTableStorage repositories to capture version changes
- Singleton VersionMap class that stores information about what version the test wants
- Specflow transform for Version class to dynamically map versions.

Let's go through it one by one:

_Note: we'll review the update scenario only as it leverages all the supportive behaviors._

*`Given player exists`* step creates a player in the storage and this player gets new version assigned.

Two things happen:

1. right after player was created we record that `version1` matches actually created entity version like `2021-04-25T06:02:53.393Z`.
This is done inside `AzureCloudPlayersTestFixture.EnsureSuccessfulCreation` method for Players.
It calls `NonMockableVersionMap.AssociateTestVersions` method.

2. we also record the fact that version changed into the Version Log.
To do that test injects decorator for persistence layer repository which will record a version every time state of the entity has been changed. See `PlayersRepositoryVersionCaptureDecorator` as example.

*`And I have CorrectNameRequest`* step is where some 'magic' starts to happen.
As you can see table specifies version as `version1` but internally the request objects is created with version value of `2021-04-25T06:02:53.393Z`, the same as player was created in previous step.

Here is how it happens:

1. We leverage Transform feature which is similar to how native SpecFlow's transform work but with additional features of dependency injection. There is a `VersionTransform` class that goes to `NonMockableVersionMap` instance and tries to resolve actual version.

2. `NonMockableVersionMap` is first checked for any test version associations, like `version1 => 2021-04-25T06:02:53.393Z`. (This case matches here)

3. Then it looks into Version Log and tries to get version by index number. There is a convention: `version1` points at the first version in the log, `version2` at second and so on.

4. If nothing found the version string is not changed.

*`When I execute CorrectName`* does not have to do anything with Version transformations.

*`Then PlayerNameCorrected event is produced`* step leverage the second matching use case. When instance of the event is created `version2` is found in Version log as a _second_ record in the log.

### Implementation details

So if you are building test support for a brand new entity you'd need to consider adding Version support logic in following places:

1. Your test fixture should capture test versions when you setup pre-conditions. (Example: `AzureCloudPlayersTestFixture.EnsureSuccessfulCreation`)

2. You need to create a decorator around repository to capture Version Log. (Example: `PlayersRepositoryVersionCaptureDecorator`).

3. You need to leverage `VolleyM.Domain.UnitTests.Framework.SpecFlowTransform` instance to construct values based on the feature files.

Everything else should be handled by the framework.
