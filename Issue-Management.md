REX-Ray Issue Management
========================

Purpose
=======

The REX-Ray project aims to efficiently and transparently deal with Issues filed in GitHub. We do this by striving to achieve these high-level goals:

 - Issue labels reflect current state of the issue, and do not linger indefinitely
 - Newly filed Issues are triaged quickly, with a goal of within 2 working days
 - Issues are tracked against realistic milestones, such that anyone visiting the GitHub repo can gain an accurate expectation for when a new feature or bugfix is going to be released

This document lays out the process the team uses to meet those goals.

Methodology
===========

 - New Issues are to be triaged within 1-2 business days. New Issues are identified by their lack of any labels. To triage an Issue, a team member shall apply appropriate label to identify the subsystem/component that is *most likely* relevant. If an Issue is a question from the community, a *question* label should be replied, and an initial response given. The Issue should also be assigned to a core team member. This team member may not be the individual to make an eventual fix, but is responsible for moving the issue along. Unless an Issue is **labeled and assigned**, the Issue has not been triaged.
 - The assigned individual takes action on the Issue, taking into account their current task priorities.  Actions could be: engage user on a debugging quest, re-assign to appropriate team member for further inspection, recreating a real problem, pointing out resolution in existing docs, or fleshing out a new feature. Once it is known where a commit will need to occur to address the Issue, if it is determined that the commit will occur within the *libStorage* project instead of REX-Ray, then the Issue must be moved to libStorage. If commits are going to happen in both project, copy the Issue, and then edit the Issue description to reflect what needs to happen within the repo the Issue is filed against. Copying/Moving an issue should be done via ZenHub. At this point, the Issue should be fully classified by adding appropriate labels.
 - The Issue is now considered part of the project backlog, and should be moved to the backlog Pipeline within ZenHub. It is now up to the engineering team in conjunction with Product Management (PM) to assign a sprint/milestone, make a complexity estimate, and assign a priority for the Issue. If the Issue is destined for the next sprint/milestone, the Issue is moved to the TODO pipeline, and is again checked that it has the appropriate individual assigned to do the work.
 - A team member starts working on an Issue by taking their highest priority item from the TODO pipeline and moving it to the In Progress pipeline. The "in progress" label must be applied at this time, to indicate that the Issue is actively being worked on.
 - When a Pull Request is submitted to resolve the Issue, team member is to use the “Closes #” syntax to auto-close the Issue on Merge. Team member should request at least one review from another team member, and generally should not merge their own work, though exceptions are expected. The issue should be moved to the Review pipeline. The Pull Request should also be attached to the issue via ZenHub.
 - If a Pull Request is a “work in progress” (i.e. not ready for merge, but up for early review/feedback) it should be labeled as such. Additionally, the PR should include a markdown checklist of additional work/features to be done so that the scope of additional work can be seen.
 - Once the PR is merged, the Issue is considered Done.

ZenHub
======

This project uses ZenHub as an enhancement to GitHub's native issue management tools. The primary enhancements we take advantage of are the ability to track multiple projects in a single place, make Issue estimates and use the project boards to set priorities.

One of the reasons ZenHub was chosen is that no status/tracking information about an Issue is hidden from a user who does not have the ZenHub browser extension installed. While the Project Boards that show pipelines are not visible unless an organization member is using the extension, all the same information can be gathered from the GitHub repo itself, via labels, Issues, and Milestones. Again, it is the project's goal to track everything in the most public, transparent way possible.