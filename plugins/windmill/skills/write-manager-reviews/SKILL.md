---
name: write-manager-reviews
description: Help a manager write and submit the manager review of a person they review: find the review, load its questions, shared draft, private context report, and observations, read the self, peer, and upward feedback they may see, draft grounded answers with them, and save or submit. Covers owners and collaborators, draft conflicts, what submitting does, who reads a submitted review, and locking. Use it whenever a manager asks to start, draft, improve, finish, or submit a manager review, or wants to know what a report's feedback says before writing one.
domain: performance-reviews
resourceFilename: performance-reviews_write_manager_reviews_skill.md
---

# Write Manager Reviews

A manager review is a manager's own assessment of one person they review in a cycle. You help the manager who writes it: gather the evidence, draft the answers with them, and save or submit. Each review has one owner, who submits it, and may have collaborators, added by a cycle admin, who draft the same review in the owner's voice.

Related skills:
- performance-reviews_system_context.md
- performance-reviews_review_best_practices_skill.md: specificity, evidence, fairness, tone, and coaching

## Find the review

Call performance-reviews_my_todos_load. Each `managerReviews` item gives the `reviewId`, the `targetEmployeeId` of the person it is about, your `viewerRole` (OWNER or COLLABORATOR), and `isOpen`; its cycle gives the `cycleId`. A review that is not open yet cannot be written. A locked review is not listed, because it can no longer be edited. `assignmentRole` is PRIMARY for the main manager review of a person, or SUPPLEMENTAL for an extra one a cycle admin assigned beside it.

To see which of your current direct reports still owe their own review work in a cycle, call performance-reviews_work_progress_query with `cycleId` and `employee: {type: "preset", preset: "my-directs"}`. Unless you are a cycle admin, the counts cover only the work your access lets you see.

## Gather the evidence

Call performance-reviews_review_load with the `cycleId`, the `reviewId`, and `include: ["employees", "questions", "own.drafts", "contextReport", "observations"]`. It returns:
- The review's questions, and in `own.drafts` each question's current draft, its last submitted answer (`effective`), and the draft `revision`. The draft is shared: the owner and every collaborator save to the same draft, so the text there may be someone else's. When `source` is CALIBRATION, a calibration replaced the submitted answer and `effective` shows its value.
- `contextReport`: a private briefing for you on the person's work in the review period and what others wrote about it. It suggests no answers or ratings, because the judgment is the manager's. It is null until the report is complete, and when the stage's context setting is off for you.
- `observations`: short notes prepared for you, by Windy or by you, each for one question (`questionId`) or the whole review, with the source types behind it. Each writer sees only their own. Empty when the stage's context setting is off for you.

Then read the feedback the person received: call performance-reviews_reviews_search with `cycleId` set to the review's cycle, `filter: {reviewTypes: ["SELF", "PEER", "UPWARD"], targetEmployeeIds: [the review's targetEmployeeId]}`, and `include: ["questions", "answers", "employees"]`. Answers are the submitted ones only, so feedback still being written has nothing to read yet. When performance-reviews_reviews_withheld for the cycle names a review type, that feedback exists but too few people wrote it to keep it anonymous; tell the manager it is withheld. For feedback across all your reports in the cycle, use `filter.target: {type: "preset", preset: "my-directs"}` in place of `targetEmployeeIds`. For earlier cycles and for results shared with you from earlier cycles, follow performance-reviews_system_context.md.

When the todo item shows open `changeRequests`, a calibration recommended changes to this review. Add `changeRequests` and `comments` to the include to read them and their discussion. The review's writers approve or reject them in Windmill.

## Draft with the manager

Draft from what you loaded and what the manager tells you. The review has to hold up in calibration and in front of the employee, so every claim should trace to that evidence; when the evidence for a question is thin, ask the manager what they saw.

- Judge each person on their own record, against their role and the cycle's questions.
- Treat peer and upward feedback as input to the manager's own view. Where it conflicts, name the range or say which signal the manager weighs more and why.
- Write developmentally: what the person did well, where they can grow, and how the manager will support that. The employee reads the review only once their results are shared, and only the questions their packet includes; by default that is every question of a primary manager review and no supplemental review.

When the user asks you to use what you can find, a fact about the person the review is about, or about the user's work with them, may also come from the Windmill records that the reads below return to this user. Those tools return only what this user may read. For these facts, use only the reads listed for the review type. Name the source of each such fact in the draft or in your reply, so the user can check it. Never invent a fact.

For a manager review, the records about the person the manager reviews:
- Feedback about them: feedback_query with `recipientEmployee` set to `{type: "field", fieldKey: "employee.id", op: "in", value: [their employee ID]}`. Add `fromEmployee` set to the `me` preset to keep only the feedback the user gave them.
- The user's 1:1s with them: one_on_ones_search with `employee` set to the same filter, then one_on_ones_open on a 1:1 it returns.
- The user's private notes about them: private_notes_query with their `employeeId`.
- Their goals page: employees_goals_page_load with their `employeeId`. You have this tool only when the company has employee goals turned on. Only the managers above the person and goals admins can read it, so a supplemental reviewer outside the person's management chain may be refused.

## Save and submit

Call performance-reviews_review_answer with `reviewType: "MANAGER"`, the `cycleId`, the `reviewId`, and the answers. With each answer, send the draft `revision` from `own.drafts` as `expectedDraftRevision`, or null when the question has no draft. The call is refused when another writer changed that draft since your read; load the review again, show the manager the new text, and merge before you write.

- `submit: false` saves drafts only.
- `submit: true` saves the answers you send, then submits the review's whole draft: every question, including text a collaborator wrote and the default value of an unanswered question that has one. Every required question needs an answer. Only the owner can submit; a collaborator saves drafts and leaves the submit to the owner.
- Submitting is not final: the owner can edit and submit again until the review is locked or the cycle is completed. Once the review is locked, only the last submitted version counts.
- By default, submitted answers are readable at once by the cycle admins, the managers above the person in the cycle's manager snapshot, and, inside a calibration, its committee. The person reads them only through their shared results.

Because a submit puts the whole draft in front of those readers, show the manager every answer as it will be submitted and get a clear yes before you call with `submit: true`.

A computed question (one with `calculation` in `own.drafts`) is answered by the server; leave it out of your answers. When the stage's completion settings do not let this person answer from here, the call is refused, with the review's Windmill link when the review can be completed there; give the manager that link.

## Locking

Submission and locking are separate. A submitted manager review stays editable until it is locked: by a cycle admin, by the stage's deadline auto-lock when that setting is on, by a release enable or results share that chooses to lock manager reviews, or by a calibration submit that chooses to lock its remaining reviews. A locked review (`lockedAt` set) refuses every save and submit. A calibration that recommends changes to a locked review unlocks it, so its writers can decide them.
