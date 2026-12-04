---
name: manage-pulse
description: Context and guidance for managing pulses the user already has, including editing their structured questions. Use when users want to change settings (name, prompt, requester or who the pulse comes from, owners), pause, resume, send now, schedule, edit questions, send nudges, update participants, or check on pulse results.
domain: pulses
resourceFilename: managing_pulses_skill.md
---

# Managing Pulses

## When to Apply

Use when users want to update, control, or check on existing pulses.

## Vocabulary

- **Run**: A single round of a pulse (one send to participants)
- **Questions**: The structured set of questions a pulse asks (each a TEXT, SINGLE_SELECT, MULTI_SELECT, BOOLEAN, SCALE, or RATING question). Edited via `pulse_update`.
- **Send Now**: Manually run a pulse immediately
- **Nudge**: User triggered notification to respond to a pulse
- **Requester**: Who the pulse appears to be from
- **Launched**: Whether the pulse is live. A new pulse is a draft: it has no participants and sends to no one. Only `pulse_launch` launches it. Pulse read tools return `launched`.
- **Live Response Streaming**: A separate feed that posts each employee response into a Slack channel as participants finish (independent of the end-of-run report). Disabled by default. The Windmill Slack bot must be a member of the channel. Anonymous pulses cannot stream. The system silently disables it if both are configured.

## Citing Pulses

Write each pulse you name as a citation link: `[Pulse name](PULSE-<pulseId>)`, with the `pulseId` from the tool result. Do this in every reply that names the pulse, including a reply that confirms a create, test, launch, update, or send, and a reply that only asks a question about the pulse. The link replaces a quoted or bold pulse name.

Pulse tools return people as keys. The `references.employees` block of the same result gives each key its `name` and `employeeId`. Write each person you name, also in a list of participants, as `[Name](EMPL-<employeeId>)`.

The `PULSE-` and `EMPL-` prefixes are required: a link with a bare ID is wrong. A citation link needs a real ID from a tool result. A pulse or person that no tool returned gets a plain name with no link. Do not write a placeholder such as `PULSE-unknown` or `EMPL-?`, and do not look someone up only to cite them.

## Statuses

| Status | Meaning |
|--------|---------|
| ACTIVE | Runs on schedule |
| PAUSED | Scheduling stopped, in-progress runs continue |

New pulses start ACTIVE as unlaunched drafts. Status does not launch a draft.

## Saving, submitting, and withdrawing answers

These actions apply to the employee's own response, not the Pulse's settings or launch status.

- Use `pulse_answer_drafts_save` to save private answers. Edits to an already submitted response remain private until submitted again; the previously submitted answers remain shared meanwhile.
- Use `pulse_answers_submit` to submit saved answers and any final edits. Required questions must be answered. Follow the chat's submission policy: ask for confirmation when required, and only claim submission after the tool succeeds.
- Use `pulse_answers_unsubmit` only when the employee explicitly asks to withdraw their whole response. Saved answers remain private and can be submitted again. Clearing one answer is an edit, not a request to withdraw the whole response.
- Use `pulse_answers_load` to check saved answers and submission status. After a version conflict, load the latest answers before retrying the edit.

Withdrawal removes the response from current results and queues deletion of its live Slack copy. Reports already emailed may still contain the response.

## Tools

| Tool | Purpose | Key Constraints |
|------|---------|-----------------|
| pulse_query | Find and load pulses | Compact by default; request configuration or questions only when needed |
| pulse_insights_describe | Discover runs, historical questions, and dimension values | Request only the sections needed |
| pulse_insights_query | Aggregate results or drill into a selection | Supports multiple runs in one query |
| pulse_response_sessions_query | Find the caller's answer session IDs | Select a Pulse/run or use `NEEDS_MY_RESPONSE` |
| pulse_response_status_query | Count and list awaiting or missed participants | Select a run and status; returns paginated identities, or only the count on anonymous pulses |
| pulse_update | Change settings, status, schedule, or questions | A draft rejects participant and schedule fields |
| pulse_test | Send a test run to the current user only | Works on a draft; never adds participants or launches |
| pulse_launch | Launch a draft with participants and send timing | One time per pulse; needs the user's approval |
| pulse_send_now | Send a launched pulse again immediately | Requires a launched, ACTIVE pulse |
| pulse_send_nudge | User triggered notification | Requires `sessionId`; omit `employeeIds` to remind everyone who hasn't responded; 15-minute cooldown per employee globally |
| pulse_employees_query | List participants | Shows enrolled employees |
| pulse_owner_add | Add owner | - |
| pulse_owner_update | Change owner access | - |
| pulse_owner_remove | Remove owner | Cannot remove last WRITE owner |

## Reading Results

Find the Pulse with `pulse_query`, then request runs and questions together from `pulse_insights_describe`. Request configuration only for editing. Search dimension values only for a specific filter or hierarchy group; aggregate `groupBy` finds other groups directly. Set `runs.includeTotal=true` only when the exact run count matters.

Use `pulse_insights_query` with `mode: "aggregate"` for counts and comparisons. To read answers for one run and question, use `mode: "drilldown"` without a selection; an answer filter can target a different question. For a specific aggregate bucket or participation result, reuse its selection and query. Participation drilldowns return employee identities only on named pulses; question drilldowns preserve answer anonymity. Job title and manager hierarchy are different dimensions: use job title for role cohorts such as "managers".

## Editing Questions

A pulse asks a structured set of **questions**. Each question is one of: TEXT (free response), SINGLE_SELECT (pick one), MULTI_SELECT (select all that apply), BOOLEAN (yes/no), SCALE (a number within a range), or RATING (a labeled rating scale: a single-select with numbers). To change them:

1. Load the current questions via `pulse_query` with `includeQuestions: true`. Each returned question includes its `questionId`, `type`, `label`, `description`, and `options`.
2. Build the **full desired set**. Questions are replaced wholesale, not patched. Include every question you want the pulse to keep, edit, or add, and omit any you want to drop.
3. For each question you are keeping or modifying, set its `sourceQuestionId` to the existing `questionId`. This preserves answer continuity across versions: unchanged questions reuse their identity and edited questions are versioned from their source. New questions omit `sourceQuestionId`.
4. Call `pulse_update` with the `questions` array.

Choosing a type: TEXT for open feedback, SCALE for numeric ranges/counts, RATING for labeled rating scales, SINGLE_SELECT/MULTI_SELECT for categorical choices, BOOLEAN for yes/no. Each question needs a `label`, a short `description`, `required` (boolean), and type-specific `options` (everything except TEXT).

## Drafts, Testing, and Launch

A draft (`launched: false`) has no recipients. For a draft:

- Content and settings edits: `pulse_update`. Participant and schedule fields are rejected.
- "Test it" / "let me try it": `pulse_test` only. The test goes to the user alone, also when they named a team or the whole company earlier. A test request never calls `pulse_launch`, `pulse_send_now`, or a participant update. After the test, end your turn and wait for the user's feedback. Never call `pulse_test` and `pulse_launch` in the same turn: "test it first, then send it" means launch only after the user has seen the test and says to send.
- "Send it" / "schedule it": `pulse_launch` with `participants` and exactly one timing field: `sendNow: true`, `scheduleOneTime`, `scheduleRecurring`, or `scheduleStartDateAnniversary`.

Before `pulse_launch`, confirm the audience with its current count and the send timing, and say that a sent pulse cannot be recalled. For a scheduled send or a dynamic filter, say that the participants are resolved again at each send, so the current count is not a fixed list. Call `pulse_launch` only after the user approves this confirmation. An earlier instruction to send or launch sets the intended audience and timing; it is not the approval. Offer a test first if the user has not tested and has not declined one.

`pulse_send_now`, participant updates, and schedule updates apply to launched pulses only. The launch confirmation applies to `pulse_launch` only. On a launched pulse (`launched: true`), a clear request to send now, send to a subset, pause, or resume needs no extra confirmation: do it, also when a scheduled run is close. A pause has no end date and no automatic resume: pause now and tell the user to ask when they want it resumed. Before a settings, participant, or schedule change, confirm which pulse you found when the user did not name it exactly. A launched pulse with no runs yet is still launched.

## Schedule Types

For a launched pulse, use `pulse_update` to set schedule with ONE of these fields:

| Field | When to Use | Example |
|-----------|-------------|---------|
| `scheduleManual: true` | No automatic runs | `{pulseId: "<pulseId>", scheduleManual: true}` |
| `scheduleOneTime` | Single scheduled send | `{pulseId: "<pulseId>", scheduleOneTime: {sendAt: "2024-03-15T15:00:00", timezone: "America/New_York"}}` |
| `scheduleRecurring` | Repeating pattern | See example below |
| `scheduleStartDateAnniversary` | Employee start-date anniversary | `{pulseId: "<pulseId>", scheduleStartDateAnniversary: {offsetDays: 30, hourOfDay: 9, timezone: "America/New_York"}}` |

### Weekly Recurring Schedule Example (every Friday at 3pm)
{
  "pulseId": "<pulseId>",
  "scheduleRecurring": {
    "timezone": "America/New_York",
    "rules": [{
      "frequency": "WEEKLY",
      "daysOfWeek": ["FRIDAY"],
      "start": "2024-03-15T15:00:00",
      "interval": 1
    }]
  }
}

**User intent mapping:**
- "send now" -> `pulse_send_now` (draft: `pulse_launch` with `sendNow: true`)
- "send next Monday at 9am" -> `pulse_update` with `scheduleOneTime`
- "every Monday" -> `pulse_update` with `scheduleRecurring`
- "every other Wednesday" -> `pulse_update` with `scheduleRecurring` interval=2
- "first Monday of each month" -> `pulse_update` with `scheduleRecurring` monthly rule
- "send 30 days after first day" -> `pulse_update` with `scheduleStartDateAnniversary`
- "one year after their start date" -> `pulse_update` with `scheduleStartDateAnniversary`, offsetDays=365
- "stream responses to #channel" / "post replies into #channel as they come in" -> `pulse_update` with `liveResponseStreamingChannel: "#channel"`
- "stop streaming responses" / "turn off live streaming" -> `pulse_update` with `liveResponseStreamingChannel: null`
- "don't thread the streamed responses" / "post each response separately" -> `pulse_update` with `liveResponseStreamingThreaded: false`
- "group streamed responses in a thread again" -> `pulse_update` with `liveResponseStreamingThreaded: true`

For a draft, pass the same schedule field to `pulse_launch` instead of `pulse_update`.

## Updating Participants

When users ask to "add" people to a pulse, they want to **expand the pulse configuration** to include additional people while keeping existing participants.

**CRITICAL**: The `participants` parameter REPLACES the entire filter. You MUST include BOTH the existing participants AND the new people.

### Step-by-Step Process for Adding Participants

1. **Identify who to add** - Query employees to find the person and their reports (e.g., Jim = EMPL-<id>)

2. **Check if already included** - BEFORE making any changes:
   - Query `pulse_employees_query` to see current enrollment
   - Check the org structure: if the pulse uses `ancestorManagerIds`, anyone in that subtree is already included
   - If the people are already enrolled AND the filter already covers them, NO UPDATE IS NEEDED

3. **If update needed, get current filter** - Load the pulse via `pulse_query` with `includeConfiguration: true` to see `configuration.participantFilter`.

4. **Construct expanded filter** - ONLY if the people aren't already covered:
   - Keep ALL existing filter criteria
   - Add new criteria that extends (not replaces) the scope
   - The participant filter must remain a SINGLE employee filter object
   - Do NOT invent `or` or `and` branches; they are not supported by this MCP filter schema
   - If the desired union cannot be represented as one filter object, explain the limitation and confirm a replacement scope with the user before updating

### Using Presets vs Explicit IDs

For NEW participant filter inputs:
- Explicit `employeeIds` and `preset: "me"` are available without the send-all capability
- Manager filters such as `preset: "my-directs"`, `preset: "my-org"`, `managerIds`, and `ancestorManagerIds` are available for teams in the member's visible or delegated reporting structure
- Company-wide filters, `employeeGroupIds`, and search queries require the send-all capability
- If a dynamic filter is denied, resolve its audience and retry with explicit `employeeIds`
- Loaded `participantFilter` values may still appear in expanded primitive form because presets are resolved server-side before persistence

### Important: Check Before Updating

If the pulse uses `ancestorManagerIds: ["EMPL-<id>"]` (Michael's team), anyone reporting up to Michael is ALREADY included. Don't make changes if:
- Jim reports to Michael (directly or indirectly)
- Jim's reports therefore also report up to Michael
- Adding `managerIds: [Jim]` would be redundant or even harmful (AND logic reduces results)

### Example: When Update Is Needed

Pulse filter: `{employeeIds: ["EMPL-<id>", "EMPL-<id>"]}` (specific people only)
Request: "Add Jim's direct reports"

This is NOT expressible as a single MCP employee filter object without changing the semantics.

Do not fabricate an `or` branch. Instead:
- Explain that the current participant filter is "specific people only"
- Explain that "specific people" plus "Jim's direct reports" cannot be represented as one supported participant filter object
- Ask whether the user wants to replace the participant scope with a different single filter, such as Jim's direct reports only, Jim's subtree, or a new explicit employee list

### Common Mistakes to Avoid

- **DO NOT** make destructive updates without checking enrollment first
- **DO NOT** use only the new filter - this removes existing participants
- **DO NOT** use unsupported `or` or `and` arrays in participant filters
- **DO NOT** combine managerIds with ancestorManagerIds in same filter object (AND logic may return empty set)

### When participantFilter is Not Visible

If the requested Pulse configuration doesn't show participantFilter:
- "My team" pulse from user X likely uses `ancestorManagerIds: [X's ID]`
- Check if the people to add are in that subtree FIRST
- If they're already included, inform the user - no update needed

## Participant Access

Users with the `pulses.send_all` capability can use any participant filter. Other users must select specific employees with `employeeId` or `employeeIds`; `preset: "me"` is also allowed because it resolves to the user's employee ID.

For a user without `pulses.send_all` who requests a dynamic audience such as a team, manager subtree, employee group, or search query:
- Resolve the requested audience to specific employee IDs
- Confirm the resolved list with the user when appropriate
- Pass the explicit list with `employeeIds`

**Rules:**
- Anonymous pulses require 3+ participants
- Dynamic participant filters require `pulses.send_all`
- ForbiddenError if the user lacks access to selected employees

## Timing

| Field | Purpose | Default |
|-------|---------|---------|
| `notificationDelayMinutes` | Delay before first **reminder** to non-respondents (does NOT control when the pulse is sent) | 1440 (1 day) |
| `pulse_deadline_update` | Change deadlines for existing runs or future defaults | Preview first |

CRITICAL: When a user says "send now" or "send immediately", use `pulse_send_now` (`pulse_launch` for a draft). Do NOT change `notificationDelayMinutes`; that controls reminder timing, not pulse delivery.

## Requester Options

Who participants see as the person asking for responses:

| Value | Behavior |
|-------|----------|
| NONE | From Windmill / system (default) |
| SPECIFIC_EMPLOYEE | From specific person (requires `requesterEmployeeId`) |
| MANAGER | From each participant's direct manager |

Users with the `pulses.custom_requester` capability can use any requester. Other users can use `NONE` or `SPECIFIC_EMPLOYEE` with their own employee ID. Naming another employee or using `MANAGER` returns a ForbiddenError for them; explain the limit and offer those two options instead.

## Live Response Streaming

Configure via `pulse_update`:

| Field | Purpose | Notes |
|-------|---------|-------|
| `liveResponseStreamingChannel` | Slack channel that receives each response in real time. Accepts `#name`, `name`, or a Slack channel ID like `C0123456789`. Pass `null` to disable. | Omit to leave unchanged. The Windmill Slack bot must be a member of the channel. |
| `liveResponseStreamingThreaded` | When streaming, post each response as a reply in a single Slack thread instead of as a top-level message. Defaults to `true` whenever a channel is being set. | Ignored when no channel is set. |

Anonymous pulses cannot stream responses. The service silently nulls the streaming channel if the pulse is anonymous, so warn the user (rather than calling `pulse_update`) when they ask to combine the two.

## Completion Location and Notification Channel

Configure via `pulse_update`. `pulse_query` returns the current `surveyLocations`.

| Field | Options | Default |
|-------|---------|---------|
| `surveyLocations` | Anywhere (`["WEB", "MCP"]`): participants respond on the Windmill platform or in their Windy chat. Platform only (`["WEB"]`): participants respond only on the platform, and Windy cannot save answers for them. `WEB` is always required. | Anywhere |
| `notificationChannel` | Windy chat (`AGENT`): Windy opens a chat with each participant and sends reminders there. Email (`EMAIL`): each participant receives an email with a link to respond on the platform. | Windy chat |

Omit a field to leave it unchanged. A change applies to the next run. Open runs keep the location and channel they started with, so tell the user when a change will not affect a run in progress.

## Owner Access Levels

| Level | Can Do |
|-------|--------|
| READ | View pulse and responses |
| WRITE | Edit settings, manage owners |

## Report Configs

Configure who gets notified about results via `reportConfigs` array:

| recipientType | Who Gets Notified |
|---------------|-------------------|
| OWNERS | Pulse creator(s) |
| PARTICIPANTS | Everyone who received pulse |
| SPECIFIC_EMPLOYEE | Specific people |
| MANAGER | Each participant's manager (sees their reports' data only) |

Each config has `enabled` (boolean) and optional `sharingChannels` (Slack or email).

Set `publicResponses: true` to let all participants see each other's responses.

Do not leak the actual enum values to the user. Use friendly names and labels instead.

## Sending Nudges

To remind everyone in a run who hasn't responded, call `pulse_send_nudge` without `employeeIds`; on an anonymous pulse this is the only option. To nudge specific people, find them with `pulse_response_status_query` and `AWAITING_PARTICIPANT_RESPONSE`, then pass their employee IDs to `pulse_send_nudge`.

## Checking on Pulse Responses

- For "What do I need to respond to?", query `pulse_response_sessions_query` with `attentionStatus: "NEEDS_MY_RESPONSE"`.
- For result participation counts and drilldown, use `pulse_insights_query`.
- To count or list people currently awaiting a response or past their deadline, use `pulse_response_status_query` with the run ID and matching status.

`pulse_response_sessions_query` returns `responseSessionId`; pass it to answer tools as `pulseEmployeeRunId`.

## Product Rules

- Anonymity can change with `pulse_update` only before launch. It is locked after launch; if the user needs a different mode, explain that they must create a new pulse.
- Schedule updates: pulse must not be COMPLETED or ARCHIVED
- Send now: pulse must be launched and ACTIVE
- Launch: one time per pulse, after the user approves the audience and send timing
- Cannot remove last owner with WRITE access
