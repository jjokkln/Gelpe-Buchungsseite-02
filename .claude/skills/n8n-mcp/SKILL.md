---
name: n8n-mcp
description: Build, inspect, or modify n8n workflows for this project (e.g. booking notifications, Stripe/Supabase automations, reminder emails) using the connected n8n MCP server (github.com/czlonkowski/n8n-mcp). Use whenever the user asks to create/update an n8n workflow, wire up an automation, or connect this app's events (bookings, payments, contact forms) to n8n.
---

# n8n MCP Skill

This project has an `n8n` MCP server connected (backed by
[czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)), exposing tools
prefixed `mcp__n8n__*` for building and managing n8n workflows programmatically
via the n8n Workflow SDK. Use it instead of hand-writing raw n8n workflow JSON.

## Required order of operations

Do not skip steps or guess SDK syntax/parameter names — the server is
authoritative and wrong guesses produce invalid workflows.

1. **Read the SDK reference** — call `mcp__n8n__get_sdk_reference` before
   writing any workflow code.
2. **Get best practices** — call `mcp__n8n__get_workflow_best_practices` once
   per relevant technique (e.g. "webhook", "scheduling", "error handling").
   Call it with `technique="list"` first if unsure which techniques apply.
3. **Discover nodes** — call `mcp__n8n__search_nodes` with queries for the
   services/utilities involved (e.g. `["webhook", "supabase", "stripe",
   "gmail", "if", "set"]`). Note the resource/operation discriminators
   returned.
4. **Get exact type definitions** — call `mcp__n8n__get_node_types` with every
   node ID (including discriminators) you plan to use. Never invent
   parameter names.
5. **Ground dynamic values** — for any parameter with a
   `@searchListMethod`/`@loadOptionsMethod` annotation, call
   `mcp__n8n__explore_node_resources` with a real `credentialId` from
   `mcp__n8n__list_credentials` to resolve real IDs instead of inventing them.
6. **Write the workflow** with `mcp__n8n__create_workflow_from_code` (new) or
   `mcp__n8n__update_workflow` (existing), following the SDK guidelines and
   design guidance sections.
7. **Validate** with `mcp__n8n__validate_workflow` /
   `mcp__n8n__validate_node_config` before publishing.
8. **Test** with `mcp__n8n__test_workflow` /
   `mcp__n8n__prepare_test_pin_data` /
   `mcp__n8n__search_executions` / `mcp__n8n__get_execution` to confirm
   behavior, then `mcp__n8n__publish_workflow` once satisfied.

## Useful lookup tools

- `mcp__n8n__search_workflows` / `mcp__n8n__get_workflow_details` — find and
  inspect existing workflows before creating duplicates.
- `mcp__n8n__search_projects` / `mcp__n8n__search_folders` /
  `mcp__n8n__list_tags` — locate where a workflow should live.
- `mcp__n8n__search_data_tables` / `mcp__n8n__create_data_table` /
  `mcp__n8n__add_data_table_rows` — n8n Data Tables for lightweight storage
  between workflow runs.
- `mcp__n8n__archive_workflow` / `mcp__n8n__unpublish_workflow` — retire a
  workflow instead of deleting it outright.

## Project context to consider

This app (`pferdetransporter-vermietung`) is a Next.js booking site backed by
Supabase and Stripe. Likely automation targets when asked to "wire up n8n" are:
- New booking / payment confirmation notifications (Stripe webhook → n8n →
  email/Slack).
- Booking reminder or follow-up emails.
- Syncing booking/contact-form data into external tools (CRM, calendar).

Confirm the actual trigger source and destination with the user before
building a workflow — don't assume unstated credentials or endpoints.
