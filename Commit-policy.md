## Scary Legal Stuff

* Please be aware that any code you commit to our projects becomes the property of the OTW and will be licensed under [The GNU General Public License](http://creativecommons.org/licenses/GPL/2.0/). No take-backs. :) Don't commit code if you're not willing for it to be shared forever! 
* Never commit code you didn't write yourself or code that doesn't have a suitable license. If you are adding code written by someone else (for instance a third-party Rails plugin), it must have been released under a license that is the same or *more* permissive than our own license. Please do specify in your commit message how the plugin is licensed. 
* Never remove licensing info from code.
* Never use a decompiler or disassembler to look at proprietary code.

## Commit Rules

* Start every commit message with the id of [the JIRA issue](https://otwarchive.atlassian.net/projects/AO3/issues) you are working on, e.g.: `AO3-99999 Fix typo in work.rb`.
* One thing at a time. Don't commit unrelated changes together, or a change and a fix at the same time.
* Make sure that you are committing only the files you need.
* Make sure your code matches the [[Coding Standards]].
* Send in your code as a pull request on GitHub.

## Commit Steps

* Make sure master is up-to-date first.
   git checkout master 
   git pull upstream master

* Merge your branch with master. Resolve any conflicts.
   git checkout your_branch_name
   git merge master

* Run all tests on your branch before submitting a pull request. 
   bundle exec cucumber features
   bundle exec rspec spec

* When committing, include the [issue number](https://otwarchive.atlassian.net/projects/AO3/issues) and [a meaningful explanation](http://chris.beams.io/posts/git-commit/).

* When submitting the pull request, include the issue number in the subject line and a link to the Jira issue.

* The Jira issue will update automatically (within an hour) when you submit a pull request to the otwcode/otwarchive repo. If this doesn't happen for some reason, set the issue manually to "Pull Request Submitted" (in the *Workflow* dropdown on the issue) and its status should change to In Review.

* Do something nice for yourself! :)

## Good Practice

* Merge with the master branch frequently to catch any conflicts early
* If you are fixing or changing something without an issue, open one so that your change can be tested and tracked.
* After you have created a migration and it has been tested, run
 rake schema:dump
and commit the resultant db/schema.rb file

## Merging

Our code reviewers with merge permissions are ariana-paris, elzj, enigel, sarken, scottsds, shalott, and zz9pzza. Drive-by code review and discussion of anybody else's code is always welcome - we can all learn more - but please remember to keep it constructive.