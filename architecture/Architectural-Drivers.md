# Architectural Drivers

## Solution Goals

[Defining Διαχειριπη scope](https://diachenko.info/defining-diakheiripe-scope-2/)

## Major Features

### F-1 Tournament creation and scheduling

### F-2 Enter game results

### F-3 Tournament rankings

### F-4 Player Management

### F-5 Team Management

### F-6 External Sites integration

### F-7 Game scheduling

### F-8 Multitenant support

## Use Case Model

High-level feature breakdown

[[img_vm_feature_breakdown.PNG]]

[Source](https://miro.com/app/board/o9J_kxNKQFo=/)

## Domain Model

Event model with domains described [here](https://miro.com/app/board/o9J_kxWO_dQ=/).

[[img_vm_event.model.png]]

## Quality Attributes

### QA-1 [Availability] System should be available 99.5% of the time

### QA-2 [Perfromance] System should be able to handle 100 user sessions per minute

session: login - view standings - view schedule - logout

### QA-3 [Scalability] System should scale to handle 1000 simultaneous requests to standings within 30 seconds

### QA-4 [Security] OWASP Top 10 attacks should be mitigated

### QA-5 [Security] System should detect DDoS attack within 30 mins

### QA-6 [Usability] User should be able to achieve their goal within 10 actions

excluding login

### QA-7 [Usability] System should allow perform all actions from mobile browser

### QA-8 [Accessibility] User Interface should conform to WAI-ARIA 1.0 standard

### QA-9 [Observability] System should detect SLA degradation within 10 minutes

#### QA-9-1 Logs should be available for monitoring within 5 minutes after event occurred

#### QA-10 [Modifiability] System should be able to integrate completely different user interface within 1 month of development effort

Excluding effort for developing new interface itself.
