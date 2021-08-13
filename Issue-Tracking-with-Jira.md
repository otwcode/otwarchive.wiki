Issues affecting the development of the Archive of Our Own software are tracked in [Jira](http://otwarchive.atlassian.net).

## Jira concepts
| Term | Description |
|------|-------------|
| Issue | A single issue affecting AO3: bug, new feature, task, improvement... |
| Status | Where that issue currently sits in the workflow |
| Workflow | The semi-automated process of getting an issue from its creation when it is first created in Jira to its closure when the code that addresses the issue is deployed to the [live Archive](https://archiveofourown.org) |

## Workflow overview
[[images/Archive-Workflow-Oct-2015.png]]

## Status guide
| Status | Meaning | Triggered by | Who puts an issue into this state |
|------|-------------|------------|-----------------------|
| *To Do* | An issue which has been approved for work (see [Creating issues](#creating-issues) below) but is waiting for someone to work on it | The creation of a new issue in Jira | AD&T |
| *In Progress* | The issue has been picked up by a developer and is being worked on | If smart commits are enabled: The creation of a new branch for the issue or commits being made with its issue number | Developer |
| *In Review* | A pull request has been submitted for this issue and it is waiting for review by a member of the AD&T committee | If smart commits are enabled: The creation of a pull request mentioning this issue | Developer/automatic |
| *Merged* | The pull request has been reviewed and merged into the Archive code base and is waiting to be deployed to our Staging environment for testing | If smart commits are enabled: The merging of the pull request mentioning this issue | AD&T/automatic |
| *QA* | The code for the issue has been deployed to our Staging environment and is waiting to be tested | Has to be done manually; might one day be automated as part of the "Deploy to Test" script | AD&T |
| *Ready for Release* | The code for the issue has been passed by the Archive QA team and it is waiting to be deployed to the live Archive | Done manually by the QA team | QA |
| *Deployed* | The code has been deployed and is now part of the Archive - this status also closes the issue with the resolution "Deployed to Beta" | Manually | AD&T/Systems | 

See below for "smart commits" that can trigger automatic workflow changes.

### Additional statuses
For issues which do not involve development or don't require a release to the live Archive, or which are not valid to begin with, there are two extra statuses:

| Status | Meaning |
|--------|---------|
| *Done* | The task in the issue is complete but doesn't require reviewing, QA and/or a code deploy to the Archive |
| *Closed* | An issue which does not need to be worked on and/or completed (for example, because it is invalid or a duplicate of another issue |

## Creating issues
Only official AO3 volunteers can do this. If you would like to work on an issue which is not already logged in Jira, please email otw-coders@transformativeworks.org, explaining the problem you want to solve and how you intend to go about it. If it sounds like something we want to integrate to the Archive, we will create an issue and you can start work.

## "Smart" commits

When coding, always include the number of the issue you are working on in the commit messages, e.g.:

```
AO3-98999 Fix work skin
AO3-98999 Refactor work.rb
```

## AD&T Instructions
Enabling the connection to GitHub