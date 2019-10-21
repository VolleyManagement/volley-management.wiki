# How To: Create new test

This article will guide you through the process of creating new test project.

## Benefits

We have a set of classes which help to properly instantiate test infrastructure so author of the test can focus test logic.

Features:

- instantiate IoC Container as close to production as possible including all dependency registrations used by system

- pick up all AutoMapper configurations

- detect test target and provide facilities to properly initialize and manage lifecycle of the fixture

## Create Test Project

1. Create regular test project for xUnit

2. Add following references:

   - `SpecFlow`
   - `SpecFlow.Tools.MsBuild.Generation`
   - `SpecFlow.xUnit`

   `Version>=3.1.42-beta`

   Example:
   
   > `<PackageReference Include="SpecFlow" Version="3.1.42-beta" />`<br/>
   > `<PackageReference Include="SpecFlow.Tools.MsBuild.Generation" Version="3.1.42-beta" />`<br/>
   > `<PackageReference Include="SpecFlow.xUnit" Version="3.1.42-beta" />`

3. Add `test-config.json` file to provide required configuration. ([Example](https://github.com/VolleyManagement/volley-management/blob/master/tests/unit-tests/VolleyM.Domain.IdentityAndAccess.UnitTests/test-config.json))

## Create `<Context>StepsBase.cs` class

1. Create base class for all steps: `<Context>StepsBase.cs`.
2. Inherit from `SpecFlowBindingBase` class. ([Example 2](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs#r334988406))
3. Add OneTimeSetup call. ([Example 3](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs#r334990506)).
   * If you don't need one time setup logic you still need this hook but line 18 can be omitted.
4. Add OneTimeTearDown call. ([Example 4](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs#r334991936))
5. Provide `IAssemblyBootstrapper` instances used by your code. ([Example 5](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs&hide-deleted-files=true#r334993628))

### If you need test fixture for each scenario

1. Implement `ITestFixture` interface for each target. ([Example 6](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs&file-filters%5B%5D=.yml&hide-deleted-files=true#r335288766)).
2. In `<Context>StepsBase.cs` override `BeforeEachScenario` to instantiate and setup fixture. ([Example 7](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs&file-filters%5B%5D=.yml&hide-deleted-files=true#r335286600))

### If you need Integration tests

1. Implement `IOneTimeTestFixture` interface for each target. ([Example 8](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs&hide-deleted-files=true#r335005581))
2. Provide `IOneTimeTestFixture` instance factory before `base.OneTimeSetup`. ([Example 3 (line 18)](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs#r334990506))
3. If you don't have one time setup logic use empty implementation. ([Example 9](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs&file-filters%5B%5D=.yml&hide-deleted-files=true#r335007390))

## Create feature file

1. Add manually or use VS menu to add new item.
2. Describe feature using Gherkin.

## Implement steps

1. Right click inside a feature file => `Generate Step Definitions`
2. Save file
3. Inherit created class from `<Context>StepsBase`
4. Add `Scope` attribute so SpecFlow won't try to reuse similar step definitions from different features. ([Example 12](https://github.com/VolleyManagement/volley-management/pull/447/files#r335298286))
5. Override `BeforeEachScenario` method to set initial state for scenario. ([Example 10](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs&file-filters%5B%5D=.yml&hide-deleted-files=true#r335286961))
6. If you need to clean state after each scenario, e.g. clean state after each integration test, you can override `AfterEachSceanrio`. ([Example 11](https://github.com/VolleyManagement/volley-management/pull/447/files?file-filters%5B%5D=.cs&file-filters%5B%5D=.yml&hide-deleted-files=true#r335287008))
