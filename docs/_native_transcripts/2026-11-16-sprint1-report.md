# 2026-11-16 - Sprint 1 Report


Files changed: docs/report.md


## 2026-11-17T02:42:14.252Z - User

Finish docs/report.md as our Sprint 1 report using the files now in the repo. Don't change any code or the wording of any transcript.

- Use case diagram section: embed docs/diagrams/use-case-diagram.png and keep the actor notes.
- Class diagram section: embed docs/diagrams/inherited-class-diagram.png under the heading "Inherited structure", then docs/diagrams/proposed-class-diagram.png under "Proposed design (State pattern)".
- Pattern rationale section: copy in docs/diagrams/pattern-rationale.md with these fixes: change the sentence about policy being split with the router to say the role checks are in app/services/listings.py and the transition rules are in app/services/lifecycle.py; replace the open question about Inactive with the fact that it is the status "inactive" with flag_active set to 0; remove anything from "Before you submit" onward.
- Requirements section: make sure the table matches docs/requirements.md exactly.
- Under the Group Members table add: "Calliste's commits appear under his second GitHub account, madmancharlo-png."
- Trello invite link: https://trello.com/invite/b/6afa14e50c61eaff6fe541ca/ATTIe681ab9ba7da000f241b3afd0602f0c681B3A252/comp-3613-bits-giggles

- Sprint 1 Report. Fill the Planned Tasks table (owner, task number and title) and the Review table (owner, task, status, comments) with exactly these:
  #1 Set up repository - Kirese - Completed - repo forked, collaborators added, link attached
  #2 Create project doc draft - Kirese - Completed - docs/report.md linked on card
  #3 Conduct exploratory interviews (Job Board, Career Advising) - Kirese - Completed - transcripts attached
  #4 Conduct Student Accommodation interview (Campus Admin) - Kirese - Completed - transcript attached
  #5 Write requirements list - Keon - Completed - first version pushed by Kirese in pull request #1, updated by Keon
  #6 Draw use case diagram - Keon - Completed - image in docs/diagrams
  #7 Draw class diagrams and write pattern rationale - Calliste - Completed - merged via pull request
  #8 Write Sprint 1 report - Kirese - Completed - compiled from the group's deliverables
  #9 Conduct Student Accommodation interview (Landlord) - Raymond - Completed - transcript attached
  #10 Conduct Student Accommodation interview (Student Seeker) - Keon - Completed - transcript attached

- Retrospective: write one short paragraph from these notes, keeping my wording where you can.
  Went well: we interviewed all three Student Accommodation personas plus two exploratory scenarios, so every requirement ties back to a stakeholder statement. The requirements, use case diagram and class diagram ended up consistent after review. We identified the State pattern from the defects in the inherited code.
  Went badly: most of the work happened in the last two days due to timing issues with group members and thus we needed the extension. Transcripts were not added to the repo early on, so the requirements list had to be redone. Members also had issues with Git's pull requests, as pull requests defaulted to the lecturer's repo, one member pushed straight to main, and one member's commits appeared under a second account. The use case diagram went through three versions because it was drawn before the requirements were settled.
  Changes for Sprint 2: start immediately with a check-in every 1-2 days, one branch and one pull request per Trello card with a different member reviewing, protect main and fix Git account settings.

- Planning for Sprint 2: a table of owner and task, using exactly these:
  Implement ListingState base class and InvalidTransitionError - Kirese
  Implement PendingState - Kirese
  Implement ListingLifecycle context - Kirese
  Update ListingsService.transition to check ownership, delegate, record and save - Kirese
  Write coverage summary and Sprint 2 report - Kirese
  Implement ProvisionallyAcceptedState - Keon
  Implement RejectedState - Keon
  Remove the four flags from the Listing model and seed data - Keon
  Integration tests for the transition API, ownership, history and visibility - Keon
  Implement VerifiedState - Raymond
  Implement ActiveState - Raymond
  Add ListingRepository - Raymond
  Make student browse use the state's visibility - Raymond
  Implement InactiveState - Calliste
  Implement SuspendedState - Calliste
  Add ListingStatusChange model - Calliste
  Unit tests for allowed and illegal transitions per state - Calliste
  Update class diagram if the design changes - Calliste

- Remove every TODO that is now resolved, and list any that are left when you're done.

## 2026-11-17T02:42:19.850Z - Copilot

I’ll inspect the report and its source documents/assets, then update only the report and check for remaining TODOs.

## 2026-11-17T02:42:51.106Z - Copilot

The requirements table already appears to match the source, and the transcript sections are intact. I’m replacing only the report’s unresolved placeholders and sprint sections, leaving transcript text untouched.

## 2026-11-17T02:43:33.821Z - Copilot

The report content is filled in. I’m checking that the requirements table is an exact match, diagram links resolve, no report placeholders remain, and the transcript files were not touched.

## 2026-11-17T02:44:48.998Z - Copilot

Completed [docs/report.md](</C:/Users/kires/Documents/comp3613-student-accommodation/docs/report.md>) with the diagrams, corrected pattern rationale, Sprint 1 task and review tables, retrospective, and Sprint 2 plan.

The requirements table matches [docs/requirements.md](</C:/Users/kires/Documents/comp3613-student-accommodation/docs/requirements.md>) exactly. All report TODOs are resolved; none remain. Transcript wording was left unchanged. Validation confirmed the diagram files exist and `git diff --check` passes.

## 2026-11-17T02:48:17.909Z - User

A few fixes in docs/report.md. Don't change the wording of any stakeholder question or answer.
- Add the "Out of scope" section from docs/requirements.md after the requirements table.
- In the pattern rationale, move the sentence about Inactive being the status "inactive" with flag_active set to 0 into the "Inherited weakness" paragraph. Add back a short "Assumptions" list: ProvisionallyAccepted and Suspended come from the interviews, Pending may go straight to Verified, and reinstate() returns the listing to Active.
- In the Job Board transcript, remove the "We interviewed stakeholders..." paragraph and the file header line at the top of the block.
- In the Job Board and Career Advising transcripts, remove the "Controls / Shared interview budget" UI text at the end.
- Change the cover date to 17 Nov 2026.

## 2026-11-17T02:48:22.480Z - Copilot

I’ll update the cover date and scope/rationale sections, then remove only the specified non-transcript text around the Job Board and Career Advising blocks.

## 2026-11-17T02:48:54.382Z - Copilot

The requested text edits are in place. I’m verifying the copied out-of-scope section, checking for leftover UI/header text, and reviewing the diff to confirm stakeholder dialogue wasn’t edited.

## 2026-11-17T02:49:36.286Z - Copilot

Updated [docs/report.md](</C:/Users/kires/Documents/comp3613-student-accommodation/docs/report.md>) with the out-of-scope section, rationale changes, transcript cleanup, and cover date.

The out-of-scope section matches the source exactly, no interview questions or answers were changed, and `git diff --check` passes.
