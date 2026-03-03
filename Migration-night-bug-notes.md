---
date created: Tuesday, February 24th 2026 - 21:27:42
created: 2026-02-24
weekly note: "[[Weekly Notes/2026/Weekly Note - 2026-W09]]"
tags:
  - "#date/<% tp.file.creation_date('YYYY/MM/DD') %>"
  - "#week/<% tp.file.creation_date('gggg-[W]ww') %>"
  - "#date/2026/02/24"
  - "#week/2026-W09"
---
## Admin panel font
The default font rendering in the admin portal makes text hard to read. It's ok for the header, but shouldn't be used for the rest of the UI. Additionally not everyone has all the fonts used in the page, should be switched over to an internet font.
## Bouncing header in admin panel resizes page
The header element in the admin portal causes the page to resize/jump as it animates or renders, shifting content around.
## Lack of PS1 branding/logo
Neither portal has Pumping Station: One branding or a logo. At quick glance it doesn't seem like it's part of PS1.
## Admin panel doesn't list all users on login
After logging in to the admin portal, the member list isn't populated automatically — you have to search first. Unsure if pagination exists right now?
## Admin panel can't just create users
There's no way to create a new member directly from the admin portal. You can only view/edit existing members. Unsure if this is as designed. I know Ron is making a lot of db edits by hand.
## [[Search in admin panel doesn't do fuzzy matching](https://github.com/pumpingstationone/deepharbor/issues/89)](https://github.com/pumpingstationone/deepharbor/issues/89)
Search requires exact matches. Typos or partial names don't return results.
## Search might not cover email or username
Search may only match against name fields and not email addresses or other member identifiers. Needs more testing.
## Version isn't listed on the bottom of the page
No version number or build info displayed in the portal footer. Useful for dev/debugging to know which build is running.
**Resolved:** PR #35 — "Added endpoint for determining version that is currently live" (Feb 23). Backend endpoint exists; UI integration to display it in the portal footer still TBD.
## Member portal needs a useful links list for members
Since the only entry point into the online world of PS1 members have to know about is the membership portal, it would be great if there was a curated list of useful links (wiki, calendar, Discord invite, etc.) for them to find.
## Member portal doesn't need an edit button
Too many members got mixed up with not knowing how to edit AND save their membership info in the portal. An "edit toggle" button should be removed, replaced with just editable fields and a save button. If it's really important to not have that page be initially editable, then having an "edit profile" link to another page with a "SAVE" button at the bottom would be better and more intuitive.
## ~~[[Gray out fields if not in edit mode in admin panel](https://github.com/pumpingstationone/deepharbor/issues/85)](https://github.com/pumpingstationone/deepharbor/issues/85)~~
Form fields should appear grayed out / read-only when not actively editing, to make the view vs. edit state visually clear. Currently you can click inside of them and get a blinking cursor even though it's not editable.
## RFID key list doesn't need "Action" header
The RFID key list table has an "Action" column header that's unnecessary and misleading.
## Setup some icons
Add icons throughout the portals for better visual affordance and navigation.
## Make the dev banner appear on every page
The dev mode banner (indicating you're in a non-production environment) should be visible on every page, not just the landing page.
## Run a deep audit DHStatus and ST2DH
From Ron asking for help from Claude:

Insofar as they are the two services that affect whether a member is active or not one thing that is on the list of things to do is when someone changes a role that allows them to stop paying, they'll cancel their membership in stripe, fine, and stripe will send a "cancelled" message to DH and it'll send an email (Happy Trails To You) and turn everything off
## Is there really a need to run the command to create the network outside the compose file?

## Member panel field descriptions
Shit is confusing
## Member panel auths disclaimer that their auths may not show up
And if they should or should not care if it doesn't show up.
## Admin panel field descriptions
What are all the fields in the member profiles?
## Add in "First ten digits" description to the RFID section

## Rename RFID section to "RFID Key"

## [[No workflow step for getting a password setup](https://github.com/pumpingstationone/deepharbor/issues/24)](https://github.com/pumpingstationone/deepharbor/issues/24)
This is a mess
Thoughts: ID check completion automatically triggers a password reset
There needs to be a lot more hand holding on how to do this, blasting it in an email that no one takes the time to read when they're rushing through sign up during a Tuesday open house isn't working.
## Need a fob testing device upstairs
Since the front door is left in its unlock state, testing with the front door is misleading. New members then need to test with the back door, which is a pain. James said he wanted to build a dummy door upstairs to test fobs with.
## Member panel RFID field is tiny

## Bug, the waiver date was in the wrong format
The waiver functionality is present but disabled. They would sign up with a waiver through Waiver Forever, info is sent to DH, stored into a table.
When they sign up with the same email address then it'll figure it out
Legacy waivers we need a marker to say the account is legacy
For legacy users, the waiver field should be updated with a known "old" date to signify that the user as been assumed to have signed the waiver prior to the DH migration
## Update wiki
There are a million places in the wiki that link the old member portal, and also provide howtos. They need to get weeded out and updated.
## Admin status field 
The description or title of this field needs more fleshing out to not be confusing
dh status service controls status, like active or not on accounts, at the end of the day all the other aspects of the status field are decorative or informational. The actual membership status element is the most important thing
## Bug, the rfid reader isn't syncing
Workaround fix, try sending the RFID update twice, a few seconds apart
## [[ID check flow screen](https://github.com/pumpingstationone/deepharbor/issues/16)](https://github.com/pumpingstationone/deepharbor/issues/16)
A stand alone page where an ID checker can use rapidly.
## Connect canvas to deep harbor

## Stats info in the admin panel
Ron asked for this I think, I don't remember what would go into it. I don't remember if it was its own page or part of the footer. Could contain info like total number of records, total number of active members, etc.