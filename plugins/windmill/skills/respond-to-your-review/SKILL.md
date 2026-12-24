---
name: respond-to-your-review
description: Use when an employee wants to see or work on the performance reviews they write: their self review, upward reviews of their manager, and peer feedback they were asked to give. Covers finding review to-dos and deadlines, loading a review with its questions, drafts, and context report, saving draft answers, submitting or resubmitting, bringing back an earlier answer, and where to choose peer reviewers when the cycle lets reviewees nominate. Load it for requests like "what reviews do I owe", "help me write my self review", or "submit my peer feedback for Carl", even when the user does not say "review to-do".
domain: performance-reviews
resourceFilename: performance-reviews_respond_to_your_review_skill.md
---

# Write Your Self, Peer, and Upward Reviews

In a performance review cycle, an employee writes a self review, upward reviews of their manager, and peer feedback for colleagues. This skill takes one of those reviews from the to-do list to submitted answers. Manager reviews follow performance-reviews_write_manager_reviews_skill.md. For feedback about the user that has been shared with them, in this cycle or an earlier one, read it with performance-reviews_reviews_search in the PACKET context, as performance-reviews_system_context.md describes.

Before you draft, load performance-reviews_review_best_practices_skill.md for evidence, fairness, tone, and helping someone think through their own self review.

## Find what the user owes

performance-reviews_my_todos_load lists the user's review to-dos in every active cycle, in `selfReviews`, `upwardReviews`, `peerFeedback`, and `managerReviews`. Each item has its `reviewId`, `status`, `deadlineAt` already in the user's time zone, a `url` to the form in Windmill, `isOpen`, and `viewerRole`. On a self, upward, or peer item, `status` is NOT_STARTED, IN_PROGRESS, or COMPLETED.

- Submitted reviews stay in the list as COMPLETED, because the owner can still change and resubmit them. Locked reviews are left out: nobody can write to them.
- `isOpen` is false until the review starts. Until then no answer can be saved, and the review's questions and drafts come back null.
- `viewerRole` OWNER writes and submits the review. COLLABORATOR helps write it in the owner's voice and cannot submit it.

When the user only asks what they owe, list the items with their links and deadlines. The to-do list is the user's assigned work, so enrollment and stage-assignment lookups add nothing here.

## Load the review

Call performance-reviews_review_load with the item's `cycleId` and `reviewId` and `include: ["employees", "questions", "own.drafts"]`. `employees` names who the review is about, `questions` is the form, and `own.drafts` gives each question's current draft, its last submitted answer, and the `revision` you send back when you save.

- Add `contextReport` for the report Windy prepares for the writer about the reviewee's work in the review period. It is null until the report is complete, and when the stage's context setting is off for the user.
- For peer feedback, add `nomination` for the nomination behind it.
- When `questions` or `own.drafts` comes back null, its reason is in `denied`. Tell the user that reason.

Draft from what the user tells you and what this load returns. An answer built on assumptions puts words in the user's mouth under their name.

When the user asks you to use what you can find, a fact about the person the review is about, or about the user's work with them, may also come from the Windmill records that the reads below return to this user. Those tools return only what this user may read. For these facts, use only the reads listed for the review type. Name the source of each such fact in the draft or in your reply, so the user can check it. Never invent a fact.

For a self review, the records about the user:
- Feedback they received: feedback_query with `recipientEmployee` set to the `me` preset.
- Their 1:1s: one_on_ones_search, then one_on_ones_open on a 1:1 it returns.
- Their private notes: private_notes_query.
- Their goals page: employees_goals_page_load with their `employeeId`. You have this tool only when the company has employee goals turned on.

For a peer or upward review, the records about the colleague or manager the review is about:
- Feedback about them: feedback_query with `recipientEmployee` set to `{type: "field", fieldKey: "employee.id", op: "in", value: [their employee ID]}`. Add `fromEmployee` set to the `me` preset to keep only the feedback the user gave them.
- The user's 1:1s with them: one_on_ones_search with `employee` set to the same filter, then one_on_ones_open on a 1:1 it returns.
- The user's private notes about them: private_notes_query with their `employeeId`.

Their goals page is not one of these reads: only the person, the managers above them, and goals admins can read it.

## Save drafts and submit

performance-reviews_review_answer saves answers to the review's draft (`submit: false`) or submits the review (`submit: true`). Each answer carries its `questionId`, the `answer`, and `expectedDraftRevision`: the `revision` from `own.drafts`, or null when the question has no draft yet.

```json
{"reviewType": "PEER", "cycleId": "…", "reviewId": "…", "submit": false,
 "answers": [{"questionId": "…", "answer": {"value": "Carl planned the data migration and…"}, "expectedDraftRevision": 3}]}
```

- The draft is shared: the owner and every collaborator save to the same draft of each question. A save with an old revision is refused; load the review again and work from the newer draft, so you do not overwrite another writer's text.
- A computed question has a `calculation` on its draft row. The server calculates its answer, and you cannot write it.
- A submit saves the answers in the call, then submits all of the review's saved drafts. It needs every required question answered, and only the owner can submit.
- Submitting is not final: the owner can edit and submit again until the review is locked or the cycle is completed. Readers see each submission at once, so show the user the answers you will submit and get a clear yes first.
- When the stage does not take answers from this connection, the call is refused, with the review's Windmill link when the review can be completed there. Give the user that link.

By default, the cycle admins, the managers above the reviewee, and the reviewee's manager reviewers read a submitted review at once. The person a peer or upward review is about reads it only through their release packet, once it opens to them.

## Earlier drafts and submissions

performance-reviews_review_answer_history_query returns the answer versions of the review, newest first, from every writer, with who or what wrote each one: a person, AI, a calibration change request, or a calculation. Pass `cycleId` and `reviewId`, a `questionId` to read one question, and `kinds` (DRAFT or SUBMITTED) to read only drafts or only submissions. To bring an earlier answer back, save its text with performance-reviews_review_answer at the current `revision` from `own.drafts`; a version ID is not a revision.

## Choose peer reviewers

When performance-reviews_my_todos_load shows `peerNominationProgress` with `audience: SELF` for a cycle, the user chooses their own peer reviewers in Windmill: give them that object's `url`. When only managers or cycle admins create nominations, the user has no nomination step.
