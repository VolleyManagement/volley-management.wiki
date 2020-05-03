# Solution Architecture

## Solution Context

[[img_vm_system_context.png]]
[[img_vm_system_context_legend.png]]

Volley Management system addresses needs of two major consumers.

👾 Users will be interacting with the system through UI.

💻 volley.org.ua site will be using system to read current standings and schedule in order to display it in embedded way.
Other sites might potentially use it the same way.

## Solution Decomposition

[[img_vm_container_diagram.png]]
[[img_vm_container_diagram_legend.png]]

VolleyManagement system consists of three main parts.

1. VolleyManagement.API - Hosts domain logic, exposes REST API

2. VolleyManagement.SPA - Provides user interface for users to interact with. Calls API.

3. DB - Azure Table Storage persistence layer.

### Principles for highly composable architecture

First step - read this [article](https://herbertograca.com/2019/06/05/reflecting-architecture-and-domain-in-code)

This article describes common principles on how to build a flexible architecture.

It will address [[QA-10|Architectural-Drivers#qa-10-modifiability-system-should-be-able-to-integrate-completely-different-user-interface-within-1-month-of-development-effort]]. Which will allow us to run experiments with different technologies.

### VolleyManagement.API

[[img_vm_api_component_diagram.png]]
[[img_vm_api_component_diagram_legend.png]]

Package naming scheme:

> VolleyManagement.\<Part>.\<Module>[.\<SubModule>]

where:

* Part - is one of `Client`, `Domain` or `Infrastructure`
* Module - Functional module or Bounded context name it addresses
* SubModule - _[optional]_ additional level to address specific concerns

Examples: see diagram above

### VolleyManagement.SPA

No specific design yet.
