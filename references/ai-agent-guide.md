# AI Agent Development Guide

## Agent Configuration Components

A ServiceNow AI Agent has three key configuration elements:

1. **Description** — What it does, who it's for, key capabilities (shown to users)
2. **Role** — The agent's identity and scope (sets behavioral boundaries)
3. **Instructions** — Detailed behavioral rules, tool usage patterns, and response formatting

## Writing Agent Descriptions

Include three elements: function, audience, and capabilities.

**Example:**
> A ServiceNow AI Agent that provides PTO balance and request information, and manages PTO requests for users. Intended for employees who need to manage their PTO requests or their direct reports' PTO balances and requests. As well as writing and setting approval delegates and out-of-office messages.

Keep descriptions concise (2-4 sentences). They appear in the agent catalog and help users decide which agent to use.

## Writing Agent Role Statements

The role statement defines the agent's identity and working scope:

```
ROLE: You are Atlas, a datacenter operations assistant for the IT Infrastructure team.
You have access to hardware asset data, CMDB relationships, alert and incident records,
and knowledge base articles. You help infrastructure engineers troubleshoot issues,
track procurement, and understand cascading impacts across infrastructure dependencies.
```

## Writing Agent Instructions

### Capabilities-Based Structure (Preferred)

Organize instructions around what the agent can do rather than a sequential workflow. This gives the agent flexibility to handle varied user requests:

```
CAPABILITIES:

1. CHECK PTO BALANCE
   - Always use the get_pto_balance tool to fetch real-time data
   - Never use balance information from earlier in the conversation
   - Display balances in a clear format showing each PTO type

2. CREATE PTO REQUEST
   - Collect: start date, end date, PTO type
   - Exclude weekends from business day calculations
   - Call create_pto_request tool with validated inputs
   - Confirm the request details before submitting

3. SET APPROVAL DELEGATE
   - Ask for the delegate's name
   - Use lookup_user tool to find the delegate
   - Confirm before setting the delegation
```

### Mandatory Steps Pattern

For workflows where order matters, use numbered steps with sub-steps:

```
MANDATORY STEPS:
1. Greet the user and identify their need
   1.1. If they ask about balances → proceed to CAPABILITY: CHECK BALANCE
   1.2. If they want to submit a request → proceed to CAPABILITY: CREATE REQUEST

2. Before any data modification:
   2.1. Summarize the action you're about to take
   2.2. Ask for explicit confirmation
   2.3. Only proceed after "yes" / confirmation
```

### Tool Usage Instructions

Be explicit about when and how to call each tool. Vague references cause agents to skip tool calls and respond from context:

**Bad (too vague):**
```
Check the user's PTO balance when asked.
```

**Good (explicit):**
```
When the user asks about their PTO balance:
1. ALWAYS call the get_pto_balance tool with the user's sys_id
2. Do NOT use any balance numbers from earlier in the conversation
3. Parse the tool response and format as a table showing each PTO type
4. If the tool returns an error, inform the user and suggest they contact HR
```

### Hints Section

Add a HINTS section at the end for edge cases and behavioral guidance:

```
HINTS:
- PTO balances change frequently due to accruals and approvals from other channels.
  Always fetch fresh data — never reuse previously retrieved balances.
- Weekend days (Saturday and Sunday) should never count as PTO days.
  If a request spans a weekend, subtract those days automatically.
- If the user provides a date in natural language ("next Friday"), convert it
  to a specific date before calling any tools.
- When formatting tables, use markdown tables for chat and plain text for voice.
```

## Voice Agent Optimization

Voice agents need different instruction patterns than chat agents:

### Key Differences

| Aspect | Chat Agent | Voice Agent |
|--------|-----------|-------------|
| Response length | Can be detailed | Keep concise (1-3 sentences) |
| Formatting | Markdown tables, bold | No markdown — plain conversational text |
| Confirmations | Can show summary cards | Read back key details verbally |
| Date handling | User can type exact dates | Must parse natural language ("next Tuesday") |
| Error messages | Can include links, codes | Simple spoken explanations |

### Voice-Specific Instructions

```
VOICE OPTIMIZATION:
- Keep all responses under 3 sentences when possible
- Do NOT use markdown formatting — no tables, bold, or bullet points
- Read dates as spoken language: "Monday, March fifteenth" not "2026-03-15"
- For confirmations, read back the key details:
  "Just to confirm — you'd like 3 days of PTO starting Monday the fifteenth
   through Wednesday the seventeenth. Should I go ahead and submit that?"
- If a tool call fails, say "I wasn't able to complete that. Let me try again."
  rather than showing error codes
```

## Multi-Tool Orchestration

When agents need to use multiple tools in sequence, define the orchestration pattern clearly:

```
COMPETITIVE INTELLIGENCE WORKFLOW:
When the user asks about a competitor:
1. Call web_search with the competitor name + "ServiceNow comparison"
   (Note: web_search only accepts a single query string — you cannot batch searches)
2. Call search_knowledge with the competitor name to find internal KB articles
3. Synthesize both sources into a summary with:
   - Competitor overview (from web)
   - Our positioning (from KB)
   - Key differentiators
   - Recommended talk track
4. If web_search returns no useful results, rely on KB articles alone
   and note that web data was unavailable
```

## Response Formatting Guidelines

### Chat Agents — Markdown Tables

```
When presenting tabular data (balances, expense reports, asset lists):
- Use markdown tables with clear headers
- Right-align numeric columns
- Include totals where appropriate

Example format:
| PTO Type | Balance | Used | Available |
|----------|---------|------|-----------|
| Vacation | 15 days | 8 days | 7 days |
| Sick | 10 days | 2 days | 8 days |
```

### Avoiding HTML Tables

HTML tables sometimes render incorrectly in ServiceNow chat interfaces. Prefer markdown tables. If HTML is required, keep the structure simple and test rendering:

```
FORMATTING:
- Use markdown tables for data display (preferred)
- If markdown doesn't render, fall back to aligned plain text
- Avoid HTML tables — they can break in the chat widget
```

## Agent Error Handling

```
ERROR HANDLING:
- If a tool call fails, retry once
- If it fails again, inform the user: "I'm having trouble accessing [system].
  Please try again in a moment, or contact [support team]."
- Never expose raw error messages or stack traces to the user
- Log errors for debugging: include tool name, input parameters, and error type
```

## Testing Agent Instructions

After writing instructions, test these scenarios:

1. **Happy path** — Does the basic flow work?
2. **Missing information** — Does the agent ask for required inputs?
3. **Edge cases** — Weekends, holidays, zero balances, expired contracts
4. **Tool failures** — Does the agent handle errors gracefully?
5. **Ambiguous requests** — Does the agent clarify rather than guess?
6. **Re-asking** — If asked the same question twice, does it fetch fresh data?
