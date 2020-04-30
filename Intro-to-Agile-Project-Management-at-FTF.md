## Overview

At FTF, we carefully manage the flow of work through our software development process in order to maximize our chances of success. Our goal is to ship value at a cadence our business can rely upon. We've landed on a way of working that embraces process and ceremony when it works, and disregards it when it doesn't.


## Process

1. ⏰  We work in two-week cycles, each of which is designed to deliver business value.
2. 🗒️  We set the scope of work for each cycle at kickoff. While we listen to requests that would increase scope mid-cycle, our bias is to execute our plan and to avoid changing it.  
3. 👋  We check-in as a team daily to monitor the pulse of work and to identify obstacles quickly.
4. ✅  We review our work - and our processes - at the end of each cycle.
5. 💪  We demo our work to our internal teams.


## Key Tools
1. **ZenHub** serves as a layer on top of GitHub. It provides a visual representation of our issues and lets us group and filter them by repo, by pipeline, by label, by assignee, or by milestone. 
2. **GeekBot** collects and publishes daily check-ins, so we all get insight into our team's progress and obstacles.
3. **Slack** ingests notifications from Zenhub, so that nothing actionable is ever relegated to email.
4. **Loom** makes it easy to quickly record your screen, along with your voice, and to share these videos. We use Loom to document bugs, to illustrate issues, and for demos.
5. **Miro** enables visual collaboration. We find it particularly useful for creating and sharing technical designs.

## Glossary
We work best as a team when we speak the same language. The following terms make up our basic vocabulary.

- **Cycle**
A cycle is a period of work with a begin/end date, usually spanning two weeks. Others might say sprint.
- **Issue**
An issue is a description of the smallest unit of work that will create value. [Here is how we write them](https://github.com/FundThatFlip/ftf-issues/blob/master/.github/CONTRIBUTING.md). 
- **Epic**
An epic is a collection of related issues. We use epics to organize issues that, while similar in theme, may be worked on during separate cycles.
- **Dependency**
Dependencies are issues that block each other from being completed. In ZenHub's terminology, when issue A is _Blocking_ issue B, issue B is _Blocked by_ issue A.
- **Labels**
Labels categorize issues. [Here are the labels we use](https://github.com/FundThatFlip/ftf-issues/labels).
- **Board**
A ZenHub board contains all the issues for a repo or group of repos.
- **Pipeline**
A pipeline is a column on a ZenHub board that reflects where an issue is in our workflow (e.g. `Backlog`, `In Progress`). Every issue will move through each pipeline on the board until it is closed.
- **Milestones**
Milestones are named deadlines to which issues can be assigned. The issues assigned a given milestone constitute a cycle.
- **Backlog**
The backlog is an umbrella term referring to every issue in the repo that is not yet being worked on. The Backlog pipeline is a roughly prioritized list of of issues that might be worked on in a future milestone.

## Start with Good Issues
Issues are the building blocks of our process. It's worth the time and effort involved in making sure issues are properly structured and clearly written.

- **Issues are where you structure your ideas**, first alone and later in collaboration. Start an issue with a well-defined concept and then edit it to reflect insights/decisions gleaned from discussion with the team.
- **Issues are where collaboration happens and is recorded**. Default to using an issue's comments for collaboration. When we write publicly, we are more apt to write well and to consider our arguments carefully. It's fine to discuss issues in person or in Slack, but always document relevant discussions and decisions on the issue.
- **Issues are reference material**. An issue and its comments represent the single source of truth for that specific topic or unit of work. This keeps everyone on the same page now and in the future, when issues are consulted as informative artifacts.

## Think in Milestones
- Our two-week cycles align with milestones. Milestones are delivery dates, and immutable. All the issues that belong to a milestone should be completed by that date, and while issues can be and sometimes are removed from a milestone, a milestone's deadline will not change.
- Once a cycle is underway, the scope of milestone should remain fixed. Exceptions should be rare.

## Work the Pipeline

<img width="1440" alt="pipelines" src="https://user-images.githubusercontent.com/216835/36234952-e39b0010-11bb-11e8-8176-26a40911335f.png">

We utilize the following pipelines: New Issues, Icebox, Backlog, In Progress, QA, and Closed. Here's a breakdown of each:

#### New Issues

Issues land here by default upon creation. Unless handling/organizing new issues is your responsibility, you can minimize this pipeline and avoid distraction. Product and tech leads will watch this pipeline and route its issues appropriately.

#### Icebox

This is where potentially valuable issues go that are not a priority and will not be worked on soon. Product and tech leads are responsible for regularly triaging issues in the Icebox. 

#### Backlog

What appears in the Backlog pipeline depends upon whether you have filtered your board by a milestone.

- When no milestone filter is applied, the Backlog includes all issues that are not yet being worked on.

- When a milestone filter is applied, the Backlog only includes issues *assigned to that milestone* that are not yet being worked on

The Backlog pipeline can be used to view issues with no milestone (the "Product Backlog"), as well as to view issues assigned to a particular milestone (the "Cycle Backlog"). 

In most cases, you'll be most interested in the issues in the "Cycle Backlog", as this gives you a way of filtering the board 

which is essentially a to-do list for the current

contains two types of issues: ones with a milestone, and ones without.

What you usually want is to see the *cycle backlog*, which is basically the to-do list for the current milestone. Use the board's `Milestones` filter to limit the issues you see to your current milestone.<br>
*The backlog is sorted by priority, with the most important issues at the top.*

Note: at the moment we're experimenting with `Product Backlog` and `Cycle Backlog` pipelines as a way of surfacing relevant issues when there are hundreds. We'll see how that goes. Zenhub is also releasing a feature that will let users define pipelines for their view/board only, in which case our approach may change.

#### In Progress

The **in progress** pipeline represents what is being worked on at the moment. Developers accept assignment of issues, and then put work on their own plate by pulling issues from the **backlog** to **in progress**, after being assigned an issue or assigning an issue to themselves.

If an issue does not need QA, then it stays in **in progress** through code review, and until it is deployed and moved **closed**.

#### QA

Issues are put in the **QA** pipeline when the developer believes the work is complete, but wants the issue's acceptance criteria to be tested or double-checked. When moving an issue to this pipeline:
  - ping them with an `@-mention`
  - clearly list where they should do the QA and what you are asking them to check
  - list these QA tasks 👆in the primary issue comment, not buried in a thread (for non-trivial features consider creating a QA issue that blocks the development issue, and link to it where tasks would otherwise be listed)

When issues pass QA, they are given the `QA Complete` label, and the person doing the QA must also make a comment to this effect so the developer will know the issue is ready to be deployed and closed.

When issues need to be QA'd in production, they are given the `QA in Production` label. The issue's owner is responsible for making sure this happens, and adding the `QA Complete` label afterwards.

Issues stay in **QA** with the `QA Complete` label until they are deployed and moved **closed**.

#### Closed

Issues are closed when they pass QA and are deployed to production. It should be immediately clear when looking at a closed issue:

  - the cycle it belongs to
  - the state of it's QA (e.g. `QA Complete`)

Issues are also sometimes closed when they represent work that has no immediate value.
Don't be afraid to close issues - they can always be re-opened later.
