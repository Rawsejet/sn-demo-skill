---
name: servicenow-demo-dev
description: >
  Build ServiceNow demo scripts, AI Agent configurations, and demo data for platform demonstrations.
  Use this skill whenever the user asks to create demo data scripts, Script Includes, AI Agent instructions,
  Flow Designer actions, demo reset scripts, or any ServiceNow development work for demos or proof-of-concept
  scenarios. Triggers on mentions of: ServiceNow demo, demo data, Script Include, AI Agent instructions,
  agent topic, agent description, GlideRecord scripts, demo reset, Flow Designer, demo scenario,
  "day in the life" demo, CMDB relationships, PTO agent, incident demo, contract demo, or any request
  to build scripts that run in ServiceNow's Scripts - Background. Also trigger when the user references
  ServiceNow tables (incident, change_request, cmdb_ci, etc.), wants to create realistic test data,
  or needs help designing a demo narrative that showcases ServiceNow platform capabilities. If the user
  mentions building something for a ServiceNow instance or demo pod, use this skill.
---

# ServiceNow Demo Development

This skill helps create production-quality ServiceNow demo scripts, AI Agent configurations, and demo data. The goal is always to showcase business value for enterprise customers and drive platform adoption.

## When to Read Reference Files

Before writing any code, check which reference is relevant:

- **Creating demo data scripts or Script Includes** → Read `references/scripting-standards.md`
- **Writing AI Agent instructions or topics** → Read `references/ai-agent-guide.md`
- **Designing a demo scenario or narrative** → Read `references/demo-design.md`
- **Debugging or troubleshooting** → Read `references/troubleshooting.md`

If the request spans multiple areas (common — e.g., "build me a full demo with data scripts and agent instructions"), read all relevant references.

## Core Principles

1. **Business value first.** Every demo should answer "what pain point does this solve?" and "what's the measurable impact?" Feature showcases without business context fall flat.

2. **Real-time data, not cached.** PTO balances, contract details, and inventory counts change constantly. Agent instructions must always fetch fresh data via tools rather than relying on conversation context or cached values.

3. **Deterministic logic in tools, not LLMs.** Business calculations (weekend exclusion, PTO accruals, cost calculations) belong in Flow Designer actions or Script Includes — not in agent reasoning. LLMs are for natural language and orchestration; tools handle math and lookups.

4. **Explicit agent instructions.** Vague instructions cause agents to respond from context rather than invoking tools. Every tool call should be explicitly described with when and why to call it.

5. **Always include reset capability.** Every demo script needs a `resetDemo()` method that deletes existing demo data (children before parents) and recreates it cleanly. Demos run repeatedly on shared instances.

6. **Prefer capabilities over sequential workflows.** Agent instructions work better when organized around what the agent can do rather than a rigid step-by-step flow. This gives the agent flexibility to handle varied user requests.

## Script Include Template

All demo data scripts follow this pattern. The bypass settings (`setWorkflow(false)`, `autoSysFields(false)`, `setUseEngines(false)`, `setRunEngine(false)`) allow backdated timestamps and prevent notification triggers during setup.

```javascript
var FeatureNameDemoData = Class.create();
FeatureNameDemoData.prototype = {
    initialize: function() {
        this.DEMO_USER = gs.getUserID();
    },

    createRecord: function() {
        // 1. Check for existing record (prevent duplicates)
        // 2. Create with bypass settings
        // 3. Return sys_id
    },

    resetDemo: function() {
        // 1. Delete children first
        // 2. Delete parents
        // 3. Recreate everything
    },

    // Helper methods prefixed with underscore
    _getUser: function(userName) { /* ... */ },
    _getGroup: function(groupName) { /* ... */ },
    _getDateDaysAgo: function(days) { /* ... */ },

    type: 'FeatureNameDemoData'
};
```

See `references/scripting-standards.md` for the complete template with all helper methods and detailed patterns.

## AI Agent Instructions Template

Agent instructions should include a role statement, capabilities list, and behavioral guidelines:

```
ROLE: You are [name], a ServiceNow AI assistant that [primary function].
You help [target users] with [scope of work].

CAPABILITIES:
1. [Capability] — Use [tool_name] to [action]. Always [key behavior].
2. [Capability] — Use [tool_name] to [action].

BEHAVIORAL GUIDELINES:
- Always fetch real-time data before answering balance/status questions.
- Confirm actions before making changes.
- Format responses using [markdown tables / natural language / etc.].

HINTS:
- [Edge case handling]
- [Formatting notes for chat vs. voice]
```

See `references/ai-agent-guide.md` for detailed patterns including voice agent optimization and multi-tool orchestration.

## Demo Scenario Structure

A good demo runs 2-3 minutes and follows this arc:

1. **Business problem** (15 sec) — State the pain point clearly
2. **Demo flow** (90-120 sec) — Show the solution working end-to-end
3. **Value close** (15-30 sec) — Quantify the impact

Demo data should use realistic names, specific dollar amounts, concrete timelines, and interconnected records that tell a coherent story. See `references/demo-design.md` for scenario templates and data design patterns.

## Quick Reference: Common Tables

| Use Case | Table | Key Fields |
|----------|-------|------------|
| Incidents | `incident` | number, short_description, state, priority |
| Changes | `change_request` | number, type, state, risk |
| Problems | `problem` | number, state, cause_notes |
| Users | `sys_user` | user_name, name, email |
| Groups | `sys_user_group` | name |
| Contracts | `ast_contract` | number, ends, vendor |
| Services | `cmdb_ci_service` | name, operational_status |
| Hardware | `alm_hardware` | display_name, install_status |
| VMs | `u_virtual_machine` | (custom table) |
| Expenses | `u_user_expense_report` | (custom table) |

## Quick Reference: Key APIs

```javascript
gs.getUserID()                    // Current user sys_id
gs.getUser().getName()            // Current user display name
new GlideDateTime()               // Current datetime
gdt.addDaysLocalTime(-5)          // Subtract 5 days
gdt.getValue()                    // String value for queries
gr.addEncodedQuery('field=val')   // Encoded query
gr.setLimit(10)                   // Limit results
gs.info('message')                // Debug logging
```
