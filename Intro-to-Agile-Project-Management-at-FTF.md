## Overview

At FTF, we carefully manage the flow of work through our software development process in order to maximize our chances of success. Our goal is to ship value, with a degree of consistency our business can rely upon. We've landed on a way of working that embraces process and ceremony when it works, and disregards it when it doesn't.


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
A pipeline is a column on a board that reflects where an issue is in our workflow (e.g. `Backlog`, `In Progress`). Every issue will move through each pipeline on the board until it is complete.
- **Milestones**
Milestones are named deadlines to which issues can be assigned. The issues assigned a given milestone constitute a cycle.
- **Backlog**
The *backlog* or the *product backlog* is an umbrella term referring to every issue in the repo that is not yet being worked on.

## Start with Good Issues
Issues are the building blocks of our process. It's worth the time and effort involved in making sure issues are properly structured and clearly written.

- **Issues are where you structure your ideas**, first alone and later in collaboration. Start an issue with a well-defined concept and then edit it to reflect insights/decisions gleaned from discussion with the team.
- **Issues are where collaboration happens and is recorded**. Default to using an issue's comments for collaboration. When we write publicly, we are more apt to write well and to consider our arguments carefully. It's fine to discuss issues in person or in Slack, but always document relevant discussions and decisions on the issue.
- **Issues are reference material**. An issue and its comments represent the single source of truth for that specific topic or unit of work. This keeps everyone on the same page now and in the future, when issues are consulted as informative artifacts.
