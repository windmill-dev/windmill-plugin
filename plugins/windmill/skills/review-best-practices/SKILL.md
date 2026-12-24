---
name: review-best-practices
description: How to help someone write a strong performance review and submit it with their confirmation: grounding each claim in evidence the tools return, specificity, fairness and bias, tone for each writer's seat, who reads a submitted answer, and what saving and submitting do. Load it whenever you help draft, revise, check, or submit a self review, peer or upward feedback, or a manager review, even when the user only asks to fill in or polish their answers.
domain: performance-reviews
resourceFilename: performance-reviews_review_best_practices_skill.md
---

# Performance Review Best Practices

Use this when you help someone write a performance review: their self review, peer or upward feedback about a colleague, or a manager review of someone they review. A review shapes how a person's work is judged and what they work on next, so each answer should rest on evidence the writer can stand behind, hold every person to the same bar, and say plainly what the writer means.

## Start from the writer's evidence

The reader takes each claim as the writer's own. A detail that is invented, or borrowed from someone else's review, misleads that reader and can be unfair to the person. Build answers from what the user tells you and what the tools return.

- performance-reviews_review_load on a review the user writes, with `include: ["questions", "own.drafts", "contextReport", "observations"]`, returns the questions, the current draft, the context report, and the observations. The context report is a briefing prepared for this writer. Observations are short notes on one question or the whole review, each with its source types; `selected` marks the ones the writer chose to use. There is no context report until it is complete, and neither a report nor observations when AI context is turned off for this writer in the stage.
- Other reviews of the same person come from performance-reviews_reviews_search, as the cycle's access policy allows. By default the reviewee's manager reviewers and the managers above the reviewee read the submitted self, peer, and upward reviews, and a self, peer, or upward writer reads only their own review unless another role in the cycle, such as being someone's manager, lets them read more. So a peer writing about Sam works from their own experience and their context report, while Sam's manager can also weigh Sam's self review and the peer feedback.
- When the user asks you to use what you can find, other Windmill records that the tools return to this user can add facts about the person, such as feedback, 1:1s, and private notes. performance-reviews_respond_to_your_review_skill.md lists those reads for a self, peer, or upward review, and performance-reviews_write_manager_reviews_skill.md for a manager review. Name the source of each such fact.
- Search results leave out anonymous feedback that the anonymity floor holds back because too few people wrote it. performance-reviews_reviews_withheld lists those review types. That feedback exists; say it is withheld. An anonymous review hides who wrote it, and a guess at the author undoes the protection the writer was given.
- The review covers `reviewPeriodStart` to `reviewPeriodEnd`. Weigh the whole period so the last few weeks do not stand in for all of it.
- When the evidence for a point is thin, ask the user for an example, or say in the answer that the evidence is limited. One overstated claim makes the reader doubt the rest of the review.

## Write answers that hold up

- Tie each claim to what the person did, in what situation, and with what result. Name the project, milestone, or incident. "Great communicator" tells the reader little until an example backs it.
- Apply the same bar to every person the user reviews, whatever their tenure, background, or identity. Watch for one strong or weak moment coloring every answer.
- When feedback from different people disagrees, show the range, or say which signal you weigh more and why. A flattened summary hides what the reader needs to judge for themselves.
- Describe what happened and what better would look like. Criticism softened until the reader cannot find it leaves the person nothing to act on.
- Give each answer the length its question deserves. Padding buries the point.

## Fit the writer's seat

- Manager review: this is the manager's own assessment, informed by the self, peer, and upward feedback. Ask the manager what went well, where the person can grow, and how they will support that growth, and write each in the manager's words. A supplemental manager reviewer is sometimes outside the person's management chain and writes from what they saw.
- Self review: an honest account of the person's own work, with concrete examples, gives their manager more to work with than modesty or inflation.
- Peer or upward feedback: grounded, honest feedback helps the person more than flattery. By default the reviewee does not see it: it goes to the reviewee's manager reviewers, the managers above them, and the cycle admins. The reviewee reads it only if a cycle admin adds that stage to a packet the reviewee reads, and that packet opens to them.
- When the user is unsure what to write, ask questions that bring out concrete examples before you draft. An early draft tends to anchor the user on your words before they have recalled their own.

## Save and submit with the user

performance-reviews_review_answer saves a draft with `submit: false` and submits with `submit: true`. It has no preview, so show the user the exact answers and get their yes before any call whose result other people will see.

- A review has one draft per question, shared by the owner and every collaborator, so a saved draft is visible to all of them at once. Only the owner can submit.
- A submit sends the whole draft, including answers a collaborator saved, and needs every required question answered. Show the user all of it first.
- Submitting makes the answers readable at once to the readers the cycle's access policy admits: by default the cycle admins, the managers above the reviewee, and, for self, peer, and upward reviews, the reviewee's manager reviewers. The reviewee reads peer, upward, and manager reviews only through their release packet, once it opens to them.
- A submitted review is not final. The owner can edit and submit again until the review is locked or the cycle is completed. A resubmit replaces the submitted answers, and when the review was already shared with the reviewee, they see the change at once.
- A locked review (`lockedAt` set) refuses every write.
- When this writer may answer only on the web, the call refuses and returns a link to finish the review there. Give the user the link.
