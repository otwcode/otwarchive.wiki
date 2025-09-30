Issues affecting the development of the Archive of Our Own software are tracked in [Jira](https://otwarchive.atlassian.net/projects/AO3/issues).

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
| *To Do* | The issue has been approved for work and is waiting for someone to work on it. | The creation of a new issue in Jira | AD&T |
| *Pending Review* | The issue needs information before it can be worked on. The assigned AD&T Senior Volunteer is responsible for updating the issue. | Manually | AD&T |
| *In Progress* | The issue has been picked up by a developer and is being worked on. | Manually | Developer |
| *In Review* | A pull request has been submitted for this issue and is waiting to be [reviewed by developers and merged by AD&T](https://github.com/otwcode/otwarchive/wiki/Commit-Policy#merging). | The creation of a pull request mentioning this issue | Developer (automatic) |
| *Merged* | The pull request has been reviewed and merged into the Archive code base and is waiting for the AD&T QA supervisor to confirm it has been deployed to our staging environment and is ready for testing. | The merging of the pull request mentioning this issue | AD&T (automatic) |
| *QA* | The code for the issue has been deployed to our staging environment and is waiting to be tested by the Archive QA team. | Manually | AD&T |
| *Ready for Release* | The code for the issue has been verified by the Archive QA team and it is waiting to be deployed to the live Archive. | Manually | QA (AD&T) |
| *Broken on Test* | The code for this issue has failed QA and needs additional action from the original developer. (If the developer is unavailable, a new coder may be assigned.) | Manually | QA (AD&T) |
| *Broken on Test-SPR* | A pull request has been submitted to address the issue that caused the code to fail QA. The pull request is waiting to be reviewed by other developers, merged by AD&T, and set back to QA by the QA supervisor. | The creation of a pull request mentioning the issue, if the issue currently has Broken on Test status | Developer (automatic) | 
| *Deployed* | The code has been deployed and is now part of the Archive. This status also closes the issue with the resolution "Deployed to Beta." | Manually | AD&T | 

### Additional statuses
For issues which do not involve development or don't require a release to the live Archive, or which are not valid to begin with, there are two extra statuses:

| Status | Meaning |
|--------|---------|
| *Done* | The task in the issue is complete but doesn't require reviewing, testing, and/or a code deploy to the Archive. |
| *Closed* | The issue does not need to be worked on and/or completed (e.g., because it is invalid or duplicates another issue). |
