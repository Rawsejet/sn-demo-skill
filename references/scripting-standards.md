# ServiceNow Scripting Standards for Demo Data

## Bypass Settings

When creating demo data, always use these four bypass settings to control system behavior and allow custom timestamps:

```javascript
gr.setWorkflow(false);      // Skip business rules (no notifications, no cascading logic)
gr.autoSysFields(false);    // Allow manual sys_created_on, sys_updated_on
gr.setUseEngines(false);    // Skip engines
gr.setRunEngine(false);     // Skip the run engine
```

Use all four when:
- Creating historical records with backdated timestamps
- Setting up demo scenarios with specific date sequences
- Avoiding notification triggers during data setup

## Complete Script Include Template

```javascript
var FeatureNameDemoData = Class.create();
FeatureNameDemoData.prototype = {
    initialize: function() {
        this.DEMO_USER = gs.getUserID();
        // Add any configuration constants here
    },

    // === Public Methods: Record Creation ===

    createSomeRecord: function() {
        // Always check for existing records to prevent duplicates
        var existingGr = new GlideRecord('table_name');
        existingGr.addQuery('number', 'DEMO123');
        existingGr.query();

        if (existingGr.next()) {
            gs.info('Record already exists: ' + existingGr.sys_id);
            return existingGr.sys_id.toString();
        }

        var gr = new GlideRecord('table_name');
        gr.initialize();
        gr.setWorkflow(false);
        gr.autoSysFields(false);
        gr.setUseEngines(false);
        gr.setRunEngine(false);

        gr.setValue('short_description', 'Demo record description');
        gr.setValue('state', '1');
        gr.setValue('assigned_to', this.DEMO_USER);
        gr.setValue('sys_created_on', this._getDateDaysAgo(5).getValue());
        gr.setValue('sys_updated_on', this._getDateDaysAgo(1).getValue());

        var sysId = gr.insert();
        gs.info('Created record: ' + sysId);
        return sysId;
    },

    // === Reset Method ===

    resetDemo: function() {
        gs.info('=== Starting Demo Reset ===');

        // Step 1: Delete child records first (tasks, comments, etc.)
        this._deleteRecords('incident_task', 'parent.short_description', 'STARTSWITH', 'DEMO');

        // Step 2: Delete parent records
        this._deleteRecords('incident', 'short_description', 'STARTSWITH', 'DEMO');

        // Step 3: Recreate fresh demo data
        this.createSomeRecord();

        gs.info('=== Demo Reset Complete ===');
    },

    // === Helper Methods (prefixed with underscore) ===

    _deleteRecords: function(table, field, operator, value) {
        var gr = new GlideRecord(table);
        gr.addQuery(field, operator, value);
        gr.query();
        var count = 0;
        while (gr.next()) {
            gr.deleteRecord();
            count++;
        }
        gs.info('Deleted ' + count + ' records from ' + table);
    },

    _getUser: function(userName) {
        var gr = new GlideRecord('sys_user');
        gr.addQuery('user_name', userName);
        gr.query();
        if (gr.next()) return gr.sys_id.toString();
        gs.info('User not found: ' + userName + ', using demo user');
        return this.DEMO_USER;
    },

    _getGroup: function(groupName) {
        var gr = new GlideRecord('sys_user_group');
        gr.addQuery('name', groupName);
        gr.query();
        if (gr.next()) return gr.sys_id.toString();
        gs.info('Group not found: ' + groupName);
        return null;
    },

    _getDateDaysAgo: function(days) {
        var gdt = new GlideDateTime();
        gdt.addDaysLocalTime(-days);
        return {
            getGlideDateTime: function() { return gdt; },
            getValue: function() { return gdt.getValue(); }
        };
    },

    _getDateHoursAgo: function(hours) {
        var gdt = new GlideDateTime();
        gdt.addSeconds(-hours * 3600);
        return gdt;
    },

    _getDateFromNow: function(days) {
        var gdt = new GlideDateTime();
        gdt.addDaysLocalTime(days);
        return {
            getGlideDateTime: function() { return gdt; },
            getValue: function() { return gdt.getValue(); }
        };
    },

    _addComment: function(table, sysId, comment, daysAgo) {
        var gr = new GlideRecord(table);
        if (gr.get(sysId)) {
            gr.comments = comment;
            gr.autoSysFields(false);
            if (daysAgo) {
                gr.setValue('sys_updated_on', this._getDateDaysAgo(daysAgo).getValue());
            }
            gr.update();
        }
    },

    _addWorkNote: function(table, sysId, note, daysAgo) {
        var gr = new GlideRecord(table);
        if (gr.get(sysId)) {
            gr.work_notes = note;
            gr.autoSysFields(false);
            if (daysAgo) {
                gr.setValue('sys_updated_on', this._getDateDaysAgo(daysAgo).getValue());
            }
            gr.update();
        }
    },

    type: 'FeatureNameDemoData'
};
```

## Test Script Pattern

Every Script Include should have a corresponding test script:

```javascript
// Test Script - Run in Scripts > Background
// Description: Tests the FeatureNameDemoData script include

var demo = new FeatureNameDemoData();

gs.info('=== Starting Demo Data Test ===');

// Test reset first (clean slate)
demo.resetDemo();

// Test individual creation methods
var recordId = demo.createSomeRecord();
gs.info('Created record: ' + recordId);

gs.info('=== Test Complete ===');
```

## Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Demo data scripts | `[Feature]DemoData` | `PostIncidentReviewDemoData` |
| Utility scripts | `[Feature]Utils` | `CallAnAgentUtils` |
| Ajax processors | `[Feature]Ajax` | `PasswordResetAjax` |
| Test scripts | Comment header only | `// Test: PostIncidentReviewDemoData` |

## Date Manipulation Patterns

```javascript
// Relative dates for realistic timelines
var twoDaysAgo = this._getDateDaysAgo(2).getValue();
var threeHoursAgo = this._getDateHoursAgo(3).getValue();
var nextWeek = this._getDateFromNow(7).getValue();

// Specific business hours (e.g., 9 AM two days ago)
var gdt = new GlideDateTime();
gdt.addDaysLocalTime(-2);
gdt.setValue(gdt.getDate().getValue() + ' 09:00:00');
```

## Record Relationships

When creating interconnected demo data, maintain a creation order that respects dependencies:

1. **Users and Groups** — Look up or create first
2. **Configuration Items / Services** — Infrastructure layer
3. **Parent records** — Incidents, Problems, Changes
4. **Child records** — Tasks, Comments, Related records
5. **Relationships** — CMDB relationships, related incidents

For deletion (reset), reverse this order: children first, then parents.

## CMDB Relationship Creation

```javascript
_createRelationship: function(parentTable, parentSysId, childTable, childSysId, type) {
    var gr = new GlideRecord('cmdb_rel_ci');
    gr.initialize();
    gr.setValue('parent', parentSysId);
    gr.setValue('child', childSysId);
    gr.setValue('type', this._getRelType(type));
    return gr.insert();
},

_getRelType: function(typeName) {
    var gr = new GlideRecord('cmdb_rel_type');
    gr.addQuery('name', typeName);
    gr.query();
    if (gr.next()) return gr.sys_id.toString();
    return null;
}
```

## Programmatic Skill Invocation

For calling AI Agent skills from scripts:

```javascript
var result = sn_one_extend.OneExtendUtil.execute(
    'skill_sys_id',          // The skill's sys_id
    'input text here',       // User input
    gs.getUserID()           // User context
);
```

## Flow Designer Integration

```javascript
// Trigger a flow from a script
var flowId = 'flow_sys_id';
var inputs = {
    'input_variable': 'value'
};
sn_fd.FlowAPI.startFlow(flowId, inputs);
```
