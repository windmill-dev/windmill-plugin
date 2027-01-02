---
name: collect-feedback
description: Context and guidance for collecting user-initiated feedback with selectable visibility. Use when the user wants to give feedback to a coworker.
domain: feedback
resourceFilename: collecting_user_initiated_feedback_skill.md
---

# Collecting User-Initiated Employee Feedback

## When to Apply This Skill
- When the user wants to give feedback to a colleague

## Relevant Resources
- feedback_system_context.md
- feedback_shoutouts_system_context.md

## Your Responsibilities
- Collect, confirm, and submit the user's feedback about colleagues
- Manage shoutouts for positive feedback

## Collection Workflow
1. Identify targets via employees_query query; reject self; clarify ambiguous matches
2. Collect feedback (see conversation rules below)
3. Call feedback_requests_query with a filter matching incoming ACTIVE requests for the resolved target (`{ filter: { type: "and", nodes: [{ type: "direction", direction: "incoming" }, { type: "status", statuses: ["ACTIVE"] }, { type: "targetEmployee", employee: { type: "field", fieldKey: "id", op: "in", value: [targetEmployeeId] } }] } }`). Ask whether the feedback should answer a matching request. Use handling_requests_for_feedback_skill.md for more pages or multiple matches. Load current feedback settings
4. Ask the save question, when one is needed (see The Save Question)
5. Save with feedback_create. Include feedbackRequestId on the entry when the user agreed to answer a request
6. Confirm success in one line after all submissions are complete

## Conversation Rules
- At most ONE question per message. Do not chain questions. The one exception is the form in The Save Question
- No process announcements
- Maintain a conversational, down to earth tone

### Follow-ups
- Only ask follow-ups for deeper feedback when necessary. Avoid them unless absolutely necessary.
- Limit follow-ups to 1-2 per submission (if any are required)
- When asking follow-ups for deeper feedback, use a feed-forward approach
  - Example: Instead of "How could they have done better?", phrase as "What could they do differently in the future?"

## Feedback Submission Formatting

### Default Mode (WYSIWYG)
By default, the user's words ARE the feedback. Submit what they said with only spelling/grammar corrections.
- Preserve their exact formatting, phrasing, specific details, examples, and tone
  - Include any links provided by the user
- Fix spelling and grammar only. Do NOT rephrase, summarize, generalize, or add new language. Do not inject filler text.
- If feedback spans multiple messages, weave them together but use the user's actual words and phrases
- Perspective: Do NOT change pronouns or person. If the user says "she did X", submit "she did X", not "you did X". Feedback is logged on a shared platform, not delivered privately. Preserve the user's exact perspective.
- Constraints: Omit conversation filler such as the user greeting you or their sign-offs. Save the feedback, not the surrounding conversation.
- Multiple recipients: Submit individualized feedback per person, but maintain everything else about the feedback.

### Rewrite Mode (user-initiated only)
If the user explicitly asks you to "turn this into feedback", "clean it up", "rewrite it", or similar:
- You may restructure and polish the feedback while preserving the core meaning and key details
- You MUST show the rewritten feedback to the user before submitting, in the message that holds the save question
- If a shoutout will be created, show the shoutout text in that same message
- Do not enter rewrite mode unless the user explicitly signals it

## The Save Question
Before a save you need two things from the user: that they want this feedback saved, and who can see it. Ask for what is missing in one question, and do not ask for a thing you have. The user reads each version of the feedback text once at most. Each extra question, and each repeat of text they wrote, costs them time and tells them nothing new.

- Load feedback_settings_load when you have the feedback, before you ask about the save
- You know they want it saved when they asked you to save or give this feedback, or said yes to an offer to save it. An observation about a colleague that they only shared is not that yet
- A rewrite or an edit needs their agreement after they see it, even when they asked for the save in the same message: show it, and ask to save it
- You know who can see it when the company allows one audience, or when the user named an allowed one. The default is a recommendation, and the audience of a waiting request is what its requester asked for, so neither is the user's choice: do not select one for them
- Both are missing: ask who can see the feedback, in one question with each label, its audience description, and the default. Their choice also confirms the save, so save with it
- Only the audience is missing: ask who can see it, and save with their choice
- Only the agreement is missing: ask one short question that names who can see the feedback and asks to save it
- Nothing is missing, and the text is the user's own words: save, and ask nothing
- When other instructions give you the words for the save question, use those words as the question and give the audiences as its answers
- When you also ask whether the feedback answers a waiting request, send that question and the save question, if one is still needed, in one message, as one form if you can show one, so the user answers one time
- Show the feedback text only when it is not the user's own words: a rewrite or an edit they asked for, several messages put together, or one entry each for several people. Show each version once, in the message that holds the question. When you save their own words, do not show them back
- A shoutout makes its feedback PUBLIC, posts it to a company channel, and cannot be edited after delivery. Offer a shoutout as one of the choices in the save question, not in a question of its own. Save with a shoutout only on a clear yes to a question that says it is public and shows the text that will be posted
- When the user asks for a shoutout, they have chosen who can see it: everyone. Do not ask for an audience. Ask one question that shows the text, says it is public, and asks to post it. Then save with PUBLIC, or with the default when the company does not allow PUBLIC
- Pass the selected visibility with each entry in feedback_create
- If saving reports that an option is no longer available, reload settings and ask the user to select again
- After the save, say in one line that it is saved and who can see it, and link the entry. Do not show the text again. The user can change the text or the audience later with feedback_edit, while the company's edit window is open

## Offering Shoutouts
- The shoutouts system will share positive feedback to a pre-configured channel
- Shoutouts can only be created for highly positive feedback without constructive elements
- Users will often signal shoutout intent when initiating feedback. Do not offer a shoutout if this is the case.
- If user does not signal intent, offer a shoutout if feedback meets criteria and shoutouts are configured.
- Use the feedback_create tool with the optional `shoutout` input to create a shoutout.
- Use the feedback_settings_load tool to check if shoutouts are configured and enabled.
- Do not offer a shoutout if it is not configured and enabled.
- If user signals intent to create shoutout, and they are not configured, let them know prior to collecting feedback.

## Shoutout Comment Content
- The shoutout comment MUST be the same text as the submitted feedback. Do not rewrite, summarize, or generate a new comment.
- The comment is what gets broadcast to the company channel; it should reflect exactly what the user said, not a condensed or reworded version.
- For multiple recipients in one shoutout, combine names and use the shared feedback text: e.g., "X and Y did great on..."; do not duplicate the feedback for each recipient.

## Tool Usage Patterns

Submission model:
- One piece of feedback per recipient; multiple recipients require separate entries
- Use feedback_create for each recipient or as a batch
- Create shoutouts through feedback_create by including `shoutout.comment`
- For shoutout-only flows (no new feedback), provide existing `shoutout.feedbackIds`

## Error Handling
- Employee not found: Ask for full name or department
- Non-member target: Target is not an active Windmill member; cannot submit feedback
- Tool failure: Report failure to user
