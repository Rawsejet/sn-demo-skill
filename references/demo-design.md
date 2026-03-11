# Demo Scenario Design Guide

## Demo Structure

Every demo should run 2-3 minutes and follow this arc:

1. **Business Problem Statement** (15 seconds)
   - What pain point does this solve?
   - Who experiences this pain?
   - What's the cost of the status quo?

2. **Demo Flow** (90-120 seconds)
   - Show the solution working end-to-end
   - Use a realistic persona and scenario
   - Highlight platform capabilities naturally within the story

3. **Business Value Close** (15-30 seconds)
   - Quantify the impact (time saved, cost reduced, risk mitigated)
   - Connect back to the business problem

## "Day in the Life" Narrative Pattern

The most effective demos tell a story through a persona's workday. This creates emotional connection and shows how multiple platform capabilities connect.

**Example narrative arc:**
> Sarah, an IT Manager, starts her day by checking her dashboard. She sees an alert about
> a server issue. She asks the AI Agent to investigate. The agent pulls CMDB data, identifies
> the impacted services, and creates an incident. Sarah reviews the AI-generated summary,
> approves the recommended actions, and the platform automates the resolution workflow.

### Building a Narrative

1. **Define the persona** — Name, role, team, what they care about
2. **Set the scene** — Time of day, what triggered the interaction
3. **Create tension** — A problem that needs solving now
4. **Show resolution** — Platform capabilities addressing the problem
5. **Land the value** — What would have taken hours now takes minutes

## Demo Data Design Principles

### Use Realistic Details

- **Real-sounding names** — "Acme Global Solutions", not "Test Company 1"
- **Specific numbers** — "$50K contract expiring in 58 days", not "a contract expiring soon"
- **Concrete timelines** — "2 days ago at 3:47 PM", not "recently"
- **Believable relationships** — Servers host services, services support business units

### Create Interconnected Records

Demo data should tell a story through connected records:

```
Major Incident (INC0012345)
  ├── Child Incident 1 (INC0012346) — App team impact
  ├── Child Incident 2 (INC0012347) — Database team impact
  ├── Incident Task 1 — Run diagnostics
  ├── Incident Task 2 — Notify stakeholders
  ├── Related Change (CHG0005678) — The change that caused it
  ├── Emergency Change (CHG0005679) — Rollback change
  └── Problem (PRB0001234) — Root cause investigation
```

### Timestamp Strategy

Create a believable timeline by backdating records:

| Record | Timing | Purpose |
|--------|--------|---------|
| Change request | 5 days ago | Shows planned change |
| Change implementation | 3 days ago | Change was executed |
| First alert | 2 days ago, 3:47 PM | Issue detected |
| Major incident created | 2 days ago, 4:02 PM | Response started |
| Investigation comments | 2 days ago through today | Shows progress |
| Resolution | Today or "in progress" | Demo landing point |

### Demo Data Volume

Keep demo data focused — enough to be realistic, not so much that it's overwhelming:

- **Incidents**: 3-5 related records
- **CMDB items**: 5-10 interconnected assets
- **Comments/journal entries**: 4-8 entries showing investigation timeline
- **Tasks**: 2-4 action items
- **Knowledge articles**: 1-2 relevant articles for the scenario

## Common Demo Scenario Templates

### Post Incident Review
- Major incident with 2-3 child incidents
- Related change requests (one caused the issue, one for emergency rollback)
- Problem record tracking root cause
- Incident tasks for action items
- Timeline of investigation comments showing the story

### Contract Renewal / Management
- Contract expiring within X days
- Associated vendor and service records
- Usage and payment history data
- AI Agent that analyzes contract and recommends action
- Automated workflow for renewal tasks

### PTO / HR Self-Service
- Employee with specific PTO balances across types
- Pending requests at various states (approved, pending, denied)
- AI Agent handling balance checks, request creation, delegate setup
- Out-of-office message generation

### IT Asset Management
- Servers, GPUs, cooling units with CMDB relationships
- Alerts and incidents tied to specific hardware
- Procurement workflows for replacements
- Cascading impact analysis across infrastructure

### Expense Management
- Expense reports at various states
- Multiple expense lines per report
- AI Agent that checks status, summarizes spending, finds reports
- Manager approval workflows

## Demo Reset Script Design

Every demo needs a reset that can run repeatedly:

```javascript
resetDemo: function() {
    gs.info('=== Starting Demo Reset ===');

    // Phase 1: Delete in dependency order (children first)
    this._deleteRecords('incident_task', 'parent.short_description', 'STARTSWITH', 'DEMO');
    this._deleteRecords('incident', 'short_description', 'STARTSWITH', 'DEMO');
    this._deleteRecords('change_request', 'short_description', 'STARTSWITH', 'DEMO');
    this._deleteRecords('problem', 'short_description', 'STARTSWITH', 'DEMO');

    // Phase 2: Recreate demo data
    var incidentId = this.createMajorIncident();
    this.createChildIncidents(incidentId);
    this.createRelatedChange(incidentId);
    this.addInvestigationTimeline(incidentId);

    gs.info('=== Demo Reset Complete ===');
}
```

### Reset Identification Strategy

Use a consistent marker to identify demo data for cleanup:

- **Prefix short_description**: "DEMO - Server outage in DC-East"
- **Custom field**: Set a u_demo_data flag to true
- **Specific number range**: Use DEMOnnnn numbering
- **Created by**: Filter by the demo user's sys_id

## Operator Documentation

For shared demos used by sales teams, include:

1. **Pre-demo checklist** — What needs to be true before starting
2. **Reset instructions** — How to run the reset script
3. **Talk track** — What to say at each step
4. **Fallback plan** — What to do if something goes wrong
5. **Instance details** — URL, credentials, environment notes

## Innovating Beyond Templates

The templates above are starting points. The best demos come from identifying a compelling new business scenario rather than rehashing existing ones. When designing a new demo, think about:

- What's a real problem that keeps coming up in customer conversations?
- What ServiceNow capabilities haven't been well-showcased yet?
- Can we combine multiple platform features in a way that tells a stronger story?
- What would make a prospect say "I need that"?
