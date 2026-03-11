# ServiceNow Demo Troubleshooting

## Common Issues and Solutions

### GlideRecord Not Returning Results

**Symptom:** Query runs but returns no records, even though records exist.

**Causes and fixes:**
- **Wrong user context in background scripts**: Background scripts run in global scope. Use `gs.getUserID()` for sys_id comparisons, not `gs.getUser()` which returns a GlideUser object.
- **Encoded query syntax errors**: Validate encoded queries by testing in a list filter first. Common mistake: using `=` instead of `LIKE` for partial matches.
- **Table access controls**: The running user may not have ACL access. Try running as admin or check table ACLs.
- **Scoped vs global**: If the Script Include is in an application scope, it may not be able to query global tables without cross-scope access.

### Journal Entries (Comments/Work Notes) Not Appearing

**Symptom:** Comments or work notes don't show up after script runs.

**Fixes:**
- Try inserting without bypass settings on `sys_journal_field`
- Use `setValue('comments', text)` on the parent record directly then call `update()`
- If using `autoSysFields(false)`, the journal might not fire. Try setting it to true just for the comment update.
- Check if business rules are intercepting or transforming the entry.

### Flow Designer Validation Errors

**Symptom:** Flow actions fail with validation errors when called by AI Agents.

**Fixes:**
- Return structured data with boolean flags (`is_valid`, `is_sufficient`) for the agent to interpret
- Include human-readable messages alongside technical responses
- Validate date formats before processing — agents sometimes pass natural language dates
- Ensure all required input variables have default values

### HTML Tables Not Rendering in Chat

**Symptom:** AI Agent responses with HTML tables show raw HTML tags in the chat widget.

**Fix:** Use markdown tables instead of HTML. If markdown doesn't render either, fall back to aligned plain text or comma-separated values.

### Agent Responds from Context Instead of Calling Tools

**Symptom:** Agent provides answers based on earlier conversation rather than fetching fresh data.

**Causes:**
- Instructions are too vague about when to call tools
- No explicit "ALWAYS call [tool]" directive
- Missing instruction to "never reuse previously retrieved data"

**Fix:** Make tool invocation instructions extremely explicit. Include the word "ALWAYS" and specify the exact tool name.

### Demo Data Created with Wrong Timestamps

**Symptom:** Records show current timestamp instead of backdated times.

**Fix:** Ensure `autoSysFields(false)` is set BEFORE calling `setValue` on sys_created_on or sys_updated_on. The order matters — set it on the GlideRecord object before populating fields.

### Duplicate Demo Data on Re-run

**Symptom:** Running the script twice creates duplicate records.

**Fix:** Always check for existing records before creating:
```javascript
var existing = new GlideRecord('table');
existing.addQuery('number', 'DEMO001');
existing.query();
if (existing.next()) {
    return existing.sys_id.toString(); // Already exists
}
// Proceed with creation
```

## Debugging Approach

1. **Add gs.info() logging** at every significant step
2. **Check for null/undefined** values before using them in queries or setValue calls
3. **Verify record existence** before update operations — use `gr.get(sysId)` and check the return value
4. **Test in isolation** — run each method independently before combining
5. **Check the system log** — Navigate to System Logs > System Log > All to see gs.info output
6. **Use try-catch** around risky operations when needed:

```javascript
try {
    var sysId = gr.insert();
    if (!sysId) {
        gs.error('Insert failed for table: ' + gr.getTableName());
    }
} catch (e) {
    gs.error('Error creating record: ' + e.message);
}
```

## Environment-Specific Notes

### Shared Demo Pods (platformdemopod##.service-now.com)
- Multiple users share the instance — use user-specific markers in demo data
- Password reset portals exist for shared environments
- A "Demo Users" group may exist for managing access
- Clean up demo data after presentations to avoid confusion

### Background Script Execution
- Scripts > Background runs in global scope
- Maximum execution time may be limited — break large operations into batches
- Output appears in the script execution log, accessible via gs.info()
- Scripts run synchronously — long operations block until complete
