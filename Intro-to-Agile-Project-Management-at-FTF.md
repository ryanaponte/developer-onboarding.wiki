## Contents
- [Overview](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#overview)
- [Know the Fundamentals](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#know-the-fundamentals)
- [Master the Tools](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#master-the-tools)
- [Talk the Talk](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#talk-the-talk)
- [Start with Good Issues](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#start-with-good-issues)
- [Think in Milestones](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#think-in-milestones)
- [Work the Pipeline](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#work-the-pipeline)
- [Run a Cycle](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#run-a-cycle)
- [Close a Cycle](https://github.com/ryanaponte/developer-onboarding/wiki/Intro-to-Agile-Project-Management-at-FTF#close-a-cycle)

## Overview

In FTF Engineering, we carefully manage the flow of work through our software development process in order to maximize our chances of success. Our goal is to ship value at a cadence our business can rely upon and plan around. 

We've landed on a way of working that embraces process and ceremony when it makes us more effective, and disregards it when it doesn't. We'll keep this document updated as our methods change.


## Know The Fundamentals

1. ⏰  We work in two-week cycles, and each cycle delivers business value.
2. 🗒️  We set the scope of work for each cycle at kickoff. While we listen to requests that would increase scope mid-cycle, our bias is to execute our plan and to avoid changing it.  
3. 👋  We check-in as a team daily to monitor the pulse of work and to quickly address obstacles.
4. ✅  We review our work - and our processes - at the end of each cycle, and try to improve them.
5. 💪  We demo our work across teams.


## Master the Tools
1. **ZenHub** serves as a layer of additional data and organization on top of GitHub. It provides a visual representation of our issues and lets us group and filter them by repo, by pipeline, by label, by assignee, or by milestone. 
2. **Geekbot** collects and publishes daily stand-ups, so we all get insight into our team's progress and obstacles.
3. **Slack** ingests notifications from Zenhub, so that nothing actionable is ever relegated to email.
4. **Loom** makes it easy to quickly record your screen, along with your voice, and to share these videos. We use Loom to document bugs, to illustrate issues, and for demos.
5. **Miro** enables visual collaboration. We find it particularly useful for creating and sharing technical designs.

## Talk the Talk
We work best as a team when we speak the same language.

- **Cycle**
A cycle is a period of work with a start date and an end date, usually spanning two weeks. Others might call this a sprint.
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
A pipeline is a column on a ZenHub board that reflects where an issue stands in our workflow (e.g. Backlog, In Progress). 
- **Milestones**
Milestones are deadlines to which issues are assigned. The issues we assign to a given milestone constitute a cycle.
- **Backlog**
The "Product Backlog" refers to every issue on the board that is not yet being worked on. The "Cycle Backlog" refers to the issues in a particular milestone that are not yet being worked on.

## Start with Good Issues
Issues are the building blocks of our process. It's worth the time and effort involved in making sure issues are properly structured and clearly written.

When you create a new issue, [our issue template](https://github.com/FundThatFlip/ftf-issues/wiki/Product-Check-in-Template) will help you follow best practices. 

- **Issues are where you test your ideas**, first alone and later in collaboration. Start an issue with a well-defined concept and then edit it to reflect insights/decisions gleaned from discussion with the team.
- **Issues are where collaboration happens and is recorded**. Default to using an issue's comments for collaboration. When we write publicly, we are more apt to write well and to consider our arguments carefully. It's fine to discuss issues in person or in Slack, but always document relevant discussions and decisions on the issue.
- **Issues are reference material**. An issue and its comments represent the single source of truth for that specific topic or unit of work. This keeps everyone on the same page now and in the future, when we are likely to consult past issues as informative artifacts. 

## Think in Milestones
- Our two-week cycles align with milestones. Milestones are delivery dates, and are immutable. All the issues that belong to a milestone should be completed by that date, and while issues sometimes are removed from a milestone, a milestone's deadline will not change.
- Once a cycle is underway, the scope of the milestone should remain fixed.

## Work the Pipeline

We utilize the following pipelines: New Issues, Icebox, Backlog, In Progress, QA, and Closed. 

<img width="1440" alt="pipelines" src="https://user-images.githubusercontent.com/216835/36234952-e39b0010-11bb-11e8-8176-26a40911335f.png">

### New Issues

When you create a new issue, it lands in the New Issues pipeline by default. Unless handling/organizing new issues is your responsibility, you can minimize this pipeline and avoid distraction. Product and tech leads will watch this pipeline and route its issues appropriately.

### Icebox

This is where potentially valuable issues go that are not a priority and will not be worked on soon. Product and tech leads are responsible for moving issues here and for regularly "cleaning out" the Icebox. 

### Backlog

The Backlog pipeline contains a prioritized list of issues that are not yet being worked on. This is either a full or partial list, depending on whether you are filtering the board by a milestone.

- When you **are not** filtering the board by a milestone, the Backlog includes all issues that are not yet being worked on. This is referred to as the "Product Backlog".

- When you **are** filtering the board by a milestone, the Backlog includes issues *assigned to that milestone* that are not yet being worked on. This is referred to as the "Cycle Backlog".

In most cases, you'll be interested in looking at the "Cycle Backlog", as this gives you a way of viewing the board as a list of issues that need to be completed during the current cycle.

### In Progress

The In Progress pipeline contains the issues that are currently being worked on. You can put work on your own plate by moving issues from the "Cycle Backlog" to the In Progress pipeline.

### QA

Put issues in the QA pipeline when you believes the work is complete, but want the issue's acceptance criteria to be tested or double-checked. When moving an issue to the QA pipeline:

  - Ping a QA engineer with an `@-mention`
  - Link to the appropriate review app or staging server  
  - List the criteria to test against in the primary issue comment, not buried in a thread 

You can use a Loom video in lieu of a review app in many QA scenarios. This approach has the added benefit of producing an artifact that can be used later for demo purposes.

When an issue passes QA, a QA engineer assigns it the QA Complete label, at which point the issue is ready to be closed. When one of your issues has the QA Complete label, you are free to move it to the Closed pipeline and submit a pull request. 


### Closed

Issues aren't only moved to the Closed pipeline when they have passed QA. Sometimes issues are closed when they represent work that has no immediate value. Don't be afraid to close issues - they can always be re-opened later.

## Run a Cycle 

### Grooming

Cycles kickoff with a grooming meeting. The purpose of this meeting is to review and confirm the issues in the milestone, assign them to a developer, and provide an estimate. Developers should be engaged throughout the planning process so that the grooming meeting is never the first time they are asked for input on an issue.


### Stand-Ups

These asynchronous check-ins happen in the morning in the #geekbot Slack channel. Any significant discussion they trigger should take place in #webteam or on the relevant issue.

### Work through Issues

- ZenHub is the development dashboard
- While working, filter the board by the `milestone:current` - these are the issues that matter during the current cycle
- Work on one issue at a time
- Make use of labels and pipelines, and drag and drop issues into the correct places as we make progress
- The board should be an accurate reflection of where things stand during the cycle - when it isn't, we erode trust in our process

### Pull Requests

- Try to create 'single responsibility' pull requests instead of globbing lots of work together
- Add a title that describes what will happen when it’s merged
- Reference the issue(s) your pull requests, e.g. `fixes fundthatflip/ftf-issues#33`

## Close a Cycle

### Retro

Team leads will create a retrospective issue and use the first comment to open discussion about cycle that just ended:

  - Points to discuss 
  - Things to start doing
  - Things to stop doing
  - Things to continue doing
  - Action items and responsible parties

If you only do one thing in retro, identify something that's working and think about how this success can be repeated and scaled. 

### Demo

At the end of a cycle, we share demo videos in the #releases channel for the benefit of the company at large. These demos can often be the Loom videos that were used for QA.

### Breathe

Always recharge at the end of a cycle. All work and no play is a recipe for burnout.
