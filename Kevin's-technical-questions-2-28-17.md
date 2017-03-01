Who is available to do dev work?
* I can still provide user support on Slack and tackle a couple PRs a week, but my main focus is shifted to coordinating work on web-monitoring. - @dallan

How much dev work on the app should we plan to do between our weekly check-ins?
* I propose adjusting the pace of the checkins depending on how much we get done per week. - @dallan

Who are our main stakeholders for setting priorities?
* I'll let @b5 field this one.

Who reviews pull requests?
* Right now all merges flow through @b5 because he is the only one with comprehensive knowledge of the app. It will be easier to expand the list of committers with confidence once we have some tests in place.

What's the hosting arrangement?
* @b5 is personally hosting it on Herouku -- @dallan

What's our stack: OS? web server?
* I believe Heroku runs Ubuntu exclusively, but @b5 will have to confirm the specifics.

Who has access to the machine?
* Only @b5 -- @dallan

How should we deploy?
* Up to this point, it has made sense to me that all changes flow through @b5 since is the guy people flock to in the event of a problem. But for his sake it might be worth revisiting that. Or spacing out deployments more. - @dallan

Who is doing administration/troubleshooting?
* Meaning user support? We are collectively fielding questions on the Archivers Slack. We try to direct people to #app-issues, but during an event questions come in from everywhere. - @dallan

How is data backed up?
* The uploaded data is managed by UPenn. The archivers.slack MongoDB, I'm not sure. @b5 may be backing it up. - @dallan

How do we get at and analyze mongo data?
* Regular automated backup to an S3 where a couple of us can see it for testing/analysis would be nice. - @dallan