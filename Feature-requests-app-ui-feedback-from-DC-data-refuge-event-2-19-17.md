Frequent question here at DC is about what to do if there's something in the app that turns out to be fully captured by the Internet Archive and does not need further work. Is there a particular way that should be noted in the app?

***

Is there an easier way to download the ZIP package on a command line box with wget, etc? robinpc: Scp works but we're already in the land of wget ...

***

89206268-2466-4AEF-8578-6855B3C37685 Broke down into more accurate sub-tasks; harvest skipped.
So in this case the original UUID was split up into many component UUIDs; maybe it would make sense to link them together somehow in case it's helpful to retain an idea of how this was originally approached as a bigger project. Certainly this UUID should be "done" when the components it's been split up into are "done". Maybe there should be a function to split a UUID into component parts upfront?

Splitting a parent into children would also make me feel better as someone working further down the workflow that all the component parts are actually accounted for, that seems like a good place to introduce human error and accidentally miss creating 1 or 2

***

I checked the app and it didn’t have any ‘reset password’ mechanism.

In queue: https://github.com/b5/pipeline/issues/5

***

I discovered that the dataset I checked out was already archived on archive.org. It would be great if the archivers app offered a link to the archive.org  page, perhaps under the "Crawled by Internet Archive:" section.
Since there was no link, I:
1. Copied the URL
2. Opened up a new tab
3. Pasted the dataset page link into the search box
4. Removed the 's' in the https link (after figuring out that that worked), and pressed enter
5. found the most recent crawl, and clicked on it
(And then repeated, because the notes suggested also scraping another URL.

A link would replace steps 1 - 4
Remember to remove the 's' in https links, since archive.org  doesn't seem to find them.

***

There are a couple different URLs in the harvest pipeline that point to the same hash number.
0B68F974-820B-4C66-9E97-70393693EF4A
is assigned to both
```
https://ozoneaq.gsfc.nasa.gov/data/toms
https://ozoneaq.gsfc.nasa.gov/data/omi/,
```
You can see them in the list of URLs here:
```
http://harvest-pipeline.herokuapp.com/urls?phase=harvest
```
Clicking on the /toms issue brings up the /omi/,   link about every third time.  Toms, toms, omi.
In addition,  the  /omi url is malformed - there’s a trailing comma.

***

Indicators for status and collapsible menus are not clear. For instance, in the "Done" tab, it is not obvious that you can click on "Bag" to see the URL for the bag since there is no hover indication.

***

Relatedly: 8B9437BC-1882-4C85-ACA6-96C9CC9F1583 has another URL in the "Link URLs if they are closely related and would be most easily tackled as a group" field. As a bagger, I wasn't sure if that was included in the zip URL; I searched for it in the main list of URLs and it's still in the research stage. So... I won't be tackling them together if I bag this UUID -- not sure who that note is meant for.

[2:25]  
...aka at what point in the workflow that note is meant to be taken into account

***

I think we just realized... if baggers are entering notes in bagger notes and unchecking a previous box/sending a UUID back to someone earlier in the workflow because of a problem... they probably can't see our notes, right?

***

Hi harvesters, we came across a data set that a bunch of pdfs, but was missing the pictures/diagrams. We are wondering if there is a script or modification of the node script used make sure the pictures included. We have sent the Url back to harvesting for now (see here http://www.archivers.space/urls/D4348AFC-C57A-4153-B4EE-E7206BC1C434 for more details).

***

Indicators for status and collapsible menus are not clear. For instance, in the "Done" tab, it is not obvious that you can click on "Bag" to see the URL for the bag since there is no hover indication.

***

the researcher thought that some of the content wasn't crawlable, but i've checked and it was crawled already
@liblaura is there a better place to move those notes to?
thanks! something like a "comments" section for each URL would probably help