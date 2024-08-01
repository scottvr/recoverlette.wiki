# The Why and Wherefore

### TLDR
Taking my hands off the keyboard to control a pointer device is disruptive. I'm old and when I need to context switch and make minor changes to an existing document and then get back to the tortuous "enter everything again in this html form even though you just attached your resume and we claimed we would parse and import it" application process, my mind first thinks something like:

```
sed -e ... | mailx ...
``` 

rather than something like:

- open a browser tab
- get out the 2FA 
- click a whole lot 
- rage at the unnecessary cloud storage and web application for editing text
- edit text
- export to PDF
- export to local file, download it, upload it, ... 

and so forth. When I finally thought I was just going to have to accept that process while job hunting and was just about to submit, I instead "woke up and chose violence" - well, in a manner of speaking. 

The product of my rage was created when the experience of all that listed above pushed me over the edge I had been balancing on of "yeah, I need this right now and though it would save time and angst in the future, it will surely take me longer to automate this than to just do it one more time manually". The resulting tool is recoverlette.

### The long rant I didn't set out to write
Microsoft (and every other software vendor, of course, but our tool requires attention to how Microsoft is doing things, so they get called out) has been slowly and steadily forcing users into the Cloud (specifically, their Cloud - that is, Azure) by making it increasingly difficult with every minor Office update to manage your own files on your local disk, making it so uncomfortable to do what is necessary to avoid using OneDrive, to try to keep control and ownership of your own data, to set your own privacy policy, or generally just edit and save text in a ubiquitous file format using your own naming schemes and opting for whatever revision control or file management scheme you prefer, that fatigue from it all will (they hope) wear you down to a point of surrender. 

A victory is nearly ensured for them when their enemies (their users, apparently) don't have the capability to buy a version of the word processor to run locally on their machines, editing files locally, and stickingt with that version that works for them if they so wish. Nope, there are no more one-time purchases or real ownership in this  dystopic everything-as-a-service, everything in the cloud, online security nightmare world where everything is offered only in a recurring, auto-renewing paid subscription model. Just what we always wanted. Rejoice, the future is here!

Well, friend, let me tell you... I was just to the point of my belly yellowing and my spirit giving up the fight. I was ready to fully surrender in shame and defeat, resigned to my cloud enslavement. But.. The stakes were high. I was actively applying for jobs and time is money, or lack of it. And as if they intended for me to muster my strength to rally, they struck their final blows...

Even after giving in and reactivating my microsoft ID so I could use the Office365 family subscription my wife signed us up for while she was in law school, and then further capitulating and enabling OneDrive so that when I use the file upload dialog in the Office portal, the files I upload actually go somewhere that I can access them (yeah, prior to that the files seemingly uploaded successfully insofar as the http file upload dialog indicated, but the files themselves were nowhere to be found when using Word. *shrug*) after resigning to having to accept their workflow and revision control... and auto-saving... and all such nonsense _(sure, there may be some way to be a Word "power user" and learn configuration tips and tricks to make this experience less shitty, but Office productivity app expertise is just not something I have much desire to invest a whole lot of time on searching reading complaining etc. It's a me problem I know.)_

Where was I? Oh yes... even after all of that acquiescence to the Borg, I found the process of actually using the O365 Word interface to be unequivocally enshittified over the old local Windows application. And due to the slow and steady feature migration from their native app incarnations to the cloud versions and such, we also have an inconsistent experience from Windows to Mac, or from one version to the next if "installed locally" (which is probably just an Electron version of their cloud hosted offering, but further lacking feature-wise), even on two different Macs. So, to recap... I had given in and accepted their forced cloudfuckery only find that there are features that haven't made it to the cloud they sent us to yet! Again let us rejoice in the blessings of our bountiful gifts. 

Additionally, the implementation of Styles (just for one specific example) is a - for lack of a better word - destructive operation from which there is no undo. No kidding; try it. Oh, well maybe don't. Thanks to the timely autosaving feature, it's permanent destruction for all practical purposes that you must know how to manually replace with what you had before. Luckily, paranoia had me implement an ad hoc brutish version control by exporting the files (that is, downloading a local copy) with some name with a string in the filename identifying the revision to me at a glance, so that I could revert to a known good state after experiencing the non-intuitive mayhem that Styles box can unleash. (Again, I am self-aware enough to know that it is more than likely that I am a shitty business productivity app user, and that other people love these "enhancements.")

But I do not love them, not at all. I long ago ceded to the fact that I can't just keep an ascii text file - maybe even marked up with html or markdown - edit it in vim, or better yet, from the command-line, sedding and awking it just right before /usr/ucb/mailing it do the hiring manager. I know this is silly to even wish for, as the presentation - the fonts and such - tidiness afforded us by the likes of Microsoft and Adobe file formatting can look just great and (most) things can usually (or used to be) done in a mostly intuitive manner without having to read manuals or study the internals.

[to be cont'd?]
