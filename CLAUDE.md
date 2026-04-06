# CLAUDE.md - Salesforce Personal Project

## Project Overview
Personal Salesforce project for learning and testing. Deploys to work sandbox environments.

## Project Structure
- SFDX project (source format)
- Source path: `force-app/main/default/`
- Config: `sfdx-project.json`

## Commands
- Deploy to sandbox: `sf project deploy start --target-org <alias>`
- Retrieve from sandbox: `sf project retrieve start --target-org <alias>`
- Run all tests: `sf apex run test --target-org <alias> --wait 10`
- Run specific test: `sf apex run test --target-org <alias> --test-level RunSpecifiedTests --tests <TestClassName>`
- Create scratch org: `sf org create scratch --definition-file config/project-scratch-def.json --alias <name>`

## Naming Conventions
- Apex classes: PascalCase (e.g. `AccountService`, `OpportunityTriggerHandler`)
- LWC components: camelCase (e.g. `accountList`, `caseTracker`)
- Triggers: `<ObjectName>Trigger` (one trigger per object)
- Test classes: `<ClassName>Test` (e.g. `AccountServiceTest`)
- Custom fields: Snake_Case__c (e.g. `Total_Amount__c`)
- Custom objects: Snake_Case__c (e.g. `Case_Tracking__c`)
- Flows: `<Object>_<Action>_Flow` (e.g. `Account_Update_Flow`)

## Coding Standards - Apex
- Always use `with sharing` unless explicitly needed otherwise
- Bulkify all code (no SOQL/DML inside loops)
- All classes must have a corresponding test class with 85%+ coverage
- Use custom metadata types (CMDT) for configuration, not hardcoded values
- Handle exceptions properly, never swallow errors silently
- Add comments in English

## Coding Standards - LWC
- Use @wire for data access when possible
- Prefer Lightning Data Service over Apex for simple CRUD
- Use custom labels for user-facing text
- Keep components small and reusable

## Coding Standards - Flow
- Add descriptions to every Flow element
- Use fault paths for error handling
- Prefer before-save flows over after-save when possible
- Follow Automation Champion best practices

## Governance
- No destructive operations without explicit confirmation
- Admin-only access for destructive flows
- Audit trail for sensitive operations
- Never hardcode org-specific IDs
