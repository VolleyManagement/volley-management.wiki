# Solution Architecture

## Solution Context

[[img_vm_system_context.png]]

Volley Management system addresses needs of two major consumers.

👾 Users will be interacting with the system through UI.

💻 volley.org.ua site will be using system to read current standings and schedule in order to display it in embedded way.
Other sites might potentially use it the same way.

## Solution Decomposition

[[img_vm_container_diagram.png]]

VolleyManagement system consists of three main parts.

1. VolleyManagement.API - Hosts domain logic, exposes REST API

2. VolleyManagement.SPA - Provides user interface for users to interact with. Calls API.

3. DB - Azure Table Storage persistence layer.
