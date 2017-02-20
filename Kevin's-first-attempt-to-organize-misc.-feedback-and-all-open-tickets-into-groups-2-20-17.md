## Quality Assurance/Validation

_Users don't know what to do when they have questions or concerns about items they encounter in the workflow. They'd like what other users already did and why. They'd like to be able to add their own notes and questions to an item. They'd like to be able to direct problem items somewhere to be resolved, without worrying whether the item and their input will be lost. --Kevin_

***

Display a history of users who have checked out or edited a ticket. Even better, record each change and the user who made it.

***

Have designated "approver" role for certain users who are trusted to answer questions and resolve ambiguous situations, and indicate a user's role in the UI.

***

the researcher thought that some of the content wasn't crawlable, but i've checked and it was crawled already @liblaura is there a better place to move those notes to? thanks! something like a "comments" section for each URL would probably help

***

Hi harvesters, we came across a data set that a bunch of pdfs, but was missing the pictures/diagrams. We are wondering if there is a script or modification of the node script used make sure the pictures included. We have sent the Url back to harvesting for now (see here http://www.archivers.space/urls/D4348AFC-C57A-4153-B4EE-E7206BC1C434 for more details).

***

I think we just realized... if baggers are entering notes in bagger notes and unchecking a previous box/sending a UUID back to someone earlier in the workflow because of a problem... they probably can't see our notes, right?

***

Add a separate checkbox for bag validation #71
Add a separate checkbox for bag validation, saying: “Bag validated after downloading it back from S3?” This should appear before the "I certify" checkbox.
https://github.com/b5/pipeline/issues/71

***

Have a button to flag "problem URLs" #70
Have a button to flag "problem URLs", so that they get quarantined into a separate list and could be easily reviewed by an expert/admin. The button could be actioned regardless of the specific step the URL is in.
https://github.com/b5/pipeline/issues/70

***

Missing Harvest URL/Location in Bag section #67
A number of URLs that appear ready to be bagged do not have the Zip URL under “Harvest URL/Location”. For instance: http://www.archivers.space/urls/0C87975E-C222-4BD2-8516-B4E623EB67CB
https://github.com/b5/pipeline/issues/67

***

temporarily remove Ann Arbor questionables from list #60
Is it possible to filter out the ann arbor questionables from the actively-displayed records for this weekend? If so that would be a big help to the SF event, i think.
https://github.com/b5/pipeline/issues/60

***

Add Proper Checker Phase #59
Need to pull checker aspects out of the bagger phase and provide a proper method for bouncing archives that need improvement back out for re-harvesting & association.
https://github.com/b5/pipeline/issues/59

***

Question: Is there any way for Harvesters/Baggers to check that the upload of their file was successful? #51
https://github.com/b5/pipeline/issues/51

## Metadata

_Most of the items I've collected here concern requests for individual fields or bits of data, but from my experiences as a harvester yesterday I think there's a larger architectural issue to consider. The app is structured to track actions taken on individual URLs, but comments on a single URL may not be the best way to track the overall effort to archive a certain site, or a certain pool of data on a site. Some URLs refer to pages that in themselves are nothing but portals to collections of resources, and sometimes there are other URLs in the queue that are children of these portal pages. So there can be a lot of ambiguity about the scope of an item: Are we concerned simply with the resources at that one path, or with all of the resources linked from that path? It would be helpful to be able to query a given domain name and get an overview of what's going on there: what has been archived, what still needs work, what's known about the technology and data model in use, and so on. --Kevin_

***

Hey, if I can suggest a topic that would really benefit from an in-depth discussion: metadata and how we handle it throughout the workflow (json vs. gui fields, etc.). --khdelphine
Yes! A major priority is unifying names within our projects and among other projects we are aware of but not yet actively coordinating with. Your thoughts and suggestions based on your experience so far are welcome! --dallan

***

There are a couple different URLs in the harvest pipeline that point to the same hash number. 0B68F974-820B-4C66-9E97-70393693EF4A is assigned to both
https://ozoneaq.gsfc.nasa.gov/data/toms
https://ozoneaq.gsfc.nasa.gov/data/omi/,
You can see them in the list of URLs here:
http://harvest-pipeline.herokuapp.com/urls?phase=harvest
Clicking on the /toms issue brings up the /omi/, link about every third time. Toms, toms, omi. In addition, the /omi url is malformed - there’s a trailing comma.

***

89206268-2466-4AEF-8578-6855B3C37685 Broke down into more accurate sub-tasks; harvest skipped. So in this case the original UUID was split up into many component UUIDs; maybe it would make sense to link them together somehow in case it's helpful to retain an idea of how this was originally approached as a bigger project. Certainly this UUID should be "done" when the components it's been split up into are "done". Maybe there should be a function to split a UUID into component parts upfront?
Splitting a parent into children would also make me feel better as someone working further down the workflow that all the component parts are actually accounted for, that seems like a good place to introduce human error and accidentally miss creating 1 or 2

***

Frequent question here at DC is about what to do if there's something in the app that turns out to be fully captured by the Internet Archive and does not need further work. Is there a particular way that should be noted in the app?

***

Add hashes to json file #57
Again, not a super high priority, but I told the IPFS folks that I'd be into adding hashes to the records for these in their public display. I would indeed. But, seems like something that could be done whenever bagging happens, I hope. For the future, but worth doing .
https://github.com/b5/pipeline/issues/57

***

Need to associate users with events #18
I've modeled the event-to-url association backwards. We should get users to check off that they're attending an event, add to some sort of user-events join collection (or maybe on the user collection).
If we have a better association between users and events, we know which users were at which event (wildly useful), and derive the url's event from the user that last updated the url, this'll also very useful in tracking down who attended / onboarded at which event.
https://github.com/b5/pipeline/issues/18

***

What is the use case for the "Agencies" and "Events" detail pages? #12
All I'm seeing is the agency/event title, e.g. http://harvest-pipeline.herokuapp.com/agencies/Q9qF7gxvf5jTDa4aT is "ENVIRONMENTAL PROTECTION AGENCY
EPA"
Do we want or need these to be clickable from the summary pages for now?
http://harvest-pipeline.herokuapp.com/agencies
http://harvest-pipeline.herokuapp.com/events
https://github.com/b5/pipeline/issues/12

***

Update research to reflect changes to Nomination Chrome Extension #9
See edgi-govdata-archiving/presidential-harvest-nomination-tool#7.
https://github.com/b5/pipeline/issues/9

## Workflow and Usability

_Most of these are requests for UI enhancements to clarify things that are already part of the workflow and data model. --Kevin_

***

Indicators for status and collapsible menus are not clear. For instance, in the "Done" tab, it is not obvious that you can click on "Bag" to see the URL for the bag since there is no hover indication.

***

Relatedly: 8B9437BC-1882-4C85-ACA6-96C9CC9F1583 has another URL in the "Link URLs if they are closely related and would be most easily tackled as a group" field. As a bagger, I wasn't sure if that was included in the zip URL; I searched for it in the main list of URLs and it's still in the research stage. So... I won't be tackling them together if I bag this UUID -- not sure who that note is meant for.
...aka at what point in the workflow that note is meant to be taken into account

***

Indicators for status and collapsible menus are not clear. For instance, in the "Done" tab, it is not obvious that you can click on "Bag" to see the URL for the bag since there is no hover indication.

***

I discovered that the dataset I checked out was already archived on archive.org. It would be great if the archivers app offered a link to the archive.org page, perhaps under the "Crawled by Internet Archive:" section. Since there was no link, I: 1. Copied the URL 2. Opened up a new tab 3. Pasted the dataset page link into the search box 4. Removed the 's' in the https link (after figuring out that that worked), and pressed enter 5. found the most recent crawl, and clicked on it (And then repeated, because the notes suggested also scraping another URL.
A link would replace steps 1 - 4 Remember to remove the 's' in https links, since archive.org doesn't seem to find them.

***

Clarify "can it be crawled?" language under Research #64
From #54:
remove the "can it be crawled?" language, and make this flag an explicit Do not harvest option, meaning this url contains no harvestable information, and should be ignored.
https://github.com/b5/pipeline/issues/64

***

"Crawlable" phase --> What does that mean exactly? #58
https://github.com/b5/pipeline/issues/58

***

Add names of datasets #56
I may be missing something key, but while obviously everything has to have a UUID that we can see, would it be desirable to use the name of the dataset rather than the UUID in the main tracking screens to show the list? I'm pretty sure the name does come through the chrome app, as we used it in all the spreadsheets. There may be harvesters who are more moved to harvest data based on its content, I'm assuming, and the URL isn't all the info about that we have.
https://github.com/b5/pipeline/issues/56

***

Harvest step: encourage the entry of alternate entry points #53
“If this will be handed off to someone else to harvest, pass on any useful info here.” → add “, including any alternate URLs people should use as entry points.”
Or alternately have a separate field for people to enter harvestable URLs (like we had in the spreadsheet)
https://github.com/b5/pipeline/issues/53

***

“Done” section: have world-viewable view? #50
Would show the final location of the bag in the case of a harvest
And would show metadata fields (if available from Describe step)
https://github.com/b5/pipeline/issues/50

***

Bagging: Add an upload button to upload the bag in the final S3 bucket (IMPORTANT) #47
Also remove “Bag Url / Location” → Not useful, right? Or am I missing something?
I mean, why not do the upload directly inside the app, as we do for the Harvesters?
https://github.com/b5/pipeline/issues/47

***

Add Describers section? #49
Add a Describe step before Done?
It seems to me that it would not be very complicated to do: just add the metadata fields listed here (in Col B) for the Describers to fill out.
If we do that, the Done section could provide pretty much the same view/functionality as CKAN (at least as a short term solution). What do you think?
https://github.com/b5/pipeline/issues/49

***

Research tab should stay open so that Harvesters read it #38
... or at least make it more obvious that the pane is expandable. Via Lou on Slack.
https://github.com/b5/pipeline/issues/38

***

Describer role specs #27
Describer should open bag, look at json file to confirm, create metadata in ckan (as ckan admin) and mark complete.
Describers should apply for credentials and approved by Data Rescue organizers. Same application as baggers, but event organizers can't grant describer status. They need ckan username and password from a very small list of people who've agreed on the credentials for ckan.
https://github.com/b5/pipeline/issues/27

***

Bagger role specs #26
Bagger should confirm that they've checked the contents, should create bags, and should upload bags to new location, and indicate location.
Baggers need to apply for credentials to take on the bagger process. Event organizers should be able to grant bagger priviliges (to librarians or information professionals) after review. Baggers need to give email addresses, and jobs in the information, data science, digital preservation, library, or archival professions.
https://github.com/b5/pipeline/issues/26

***

Checker role specs #25
Checker role:
Answers three questions:
Does the data match what's on the website (and how did you test that?)
Are all of the files there that need to be?
What changes did you make? (record to json)
Need Re-uploader to harvester bucket for changes
People should not get checker role without having approval from someone further up the chain. An organizer should sign off on checker credentials.
https://github.com/b5/pipeline/issues/25

***

Provide password recovery mechanism #5
https://github.com/b5/pipeline/issues/5

## Automation

Is there an easier way to download the ZIP package on a command line box with wget, etc? robinpc: Scp works but we're already in the land of wget ...

***

Automatically check back in URLs after they have been checked out for two days #69
Could we automatically check back in URLs after they have been checked out for two days?
And perhaps add a comment in the note field like “This URL was automatically checked back in after two days so that it can be processed expeditiously.”
https://github.com/b5/pipeline/issues/69

***

Automatically seed submitted URLs to the IA #65
From #54:
all urls that are submitted to the app are automatically seeded to the Internet Archive (this is not currently the case, but I think it should be for preservation & comparison purposes).
https://github.com/b5/pipeline/issues/65

***

include a command-line invocation when generating an AWS token for harvesting #62
When an AWS burner token is generated (for upload after harvesting), would it be possible to also include a script or one-liner that a user could run trivially on a remote VM? Asking mostly for those of us who have no AWS experience, Even if not downloadable, such a script could at least be documented & put in the harvesting-tools.
https://github.com/b5/pipeline/issues/6

***

change "crawled by Internet Archive" from binary to datetime #42
the chrome extension currently queries the IA db already; it could pass a timestamp to the app if we can get to #40.
https://github.com/b5/pipeline/issues/42

***

Feed pipeline directly from chrome extension #40
If we could feed the pipeline directly from the chrome extension, seeders at events could provide dataset URL's for use on that day, even if @b5 and @danielballan are not physically present. So... that seems like a very substantial improvement. Here' are some todo items for that -- happy to add to README if feature seems attainable/worth pressing towards.
implement a GET interface that accepts an entry from the Chrome extension & creates a new mongodb record
implement a security model for dealing w/ extension users -- either by marking URL's as chrome-seeded, or by adding authentication to the extension
decide whether we want the app to handle all nominations, even URLS going only to the IA. If so, figure out how to manage the IA seeds. If not, decide on criteria for sending URL to one storage location, the other, or both.
I'm sleepy! hope y'all are getting some rest!
https://github.com/b5/pipeline/issues/40

## Bugs/Code Quality

Add license and contributor guidelines to the code #55
https://github.com/b5/pipeline/issues/55

***

Need to suppress/resolve Meteor warnings in console #19
Just looks bad to all our friends who start to poke around with the app 😃
https://github.com/b5/pipeline/issues/19

***

Fix formatting for URL detail screen #6
Small alignment issue in AgencyForm.js:
https://github.com/b5/pipeline/issues/6