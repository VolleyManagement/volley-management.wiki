# Volley Management Deployment configurations

||Azure Cloud|On Premises SQL|
|---|---|---|
|Status|💚Supported|⌛Planned|
|Key|`azurecloud`|`onpremsql`|
|Description|Default target used for prod|Alternative for learning purposes|
|Deployment Target|Azure App Service|`TBD`|
|Web UI|Angular|`TBD`|
|Persistence|Azure Table Storage|SQL Server|
|Mail|SendGrid|`TBD`|
|AuthN|Auth0|`TBD`|
|CI/CD|Azure Pipelines|AppVeyor|

## Reasoning

It's not a necessity, but we have a possibility to try some of extensibility features provided by selected architecture. Main idea is that single application core can be deployed in several configurations to support different infrastructure components.

Also, a cost-effective solution is to store data in Azure Table Storage. But that slightly negates learning benefit for ITA students, which could leverage MS SQL experience better.
