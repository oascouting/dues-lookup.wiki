# About OA Dues Lookup

Welcome!

OA Dues Lookup is a Wordpress plugin to allow your Order of the Arrow lodge members look up whether their dues are paid or not.  It currently works in conjunction with data exported from [OA LodgeMaster](http://lodgemaster.oa-bsa.org/), however, if you have some other system that can export data in a machine-readable way (Excel spreadsheet, CSV, etc), file an issue requesting it and I'll try to make it work.

* [Download and Installation](#download-and-installation)
* [Design Goals](#design-goals)
* [How to get help or report problems](#how-to-get-help-or-report-problems)
* [Screenshots](#screenshots)
* [OALM Setup/Export/Import Instructions](https://github.com/justdave/oadueslookup/wiki/OALM-Export)

# Download and Installation

You can download the plugin from [https://github.com/justdave/oadueslookup/releases/latest](https://github.com/justdave/oadueslookup/releases/latest)

To install it: in the Wordpress admin, go to Plugins > Add New > Upload, and give it the zip file.  Click "Activate Plugin" after it finishes installing.  Then go to Settings > OA Dues Lookup to find the settings for it.  This is also where you upload the file exported from OALM.

It defaults to using /oadueslookup as the URL.  Feel free to make it something simple like /dues or whatever else suits you.

There currently is no update mechanism (it won't show up in the updates panel when there's a new version) because wordpress.org makes you host it in their subversion repo if you want to make use of that, and I'd rather use github.  So you'll need to check back here from time to time to see if there's a new version.  There are ways to make the update mechanism work without depending on wordpress.org, but they're complicated. I'm thinking about it. :-)

Because of not being tied into the update system, if you already have it installed, you need to deactivate **and delete** the existing version before installing the new one.  It will keep your config, don't worry.

# Design Goals

My design goals in creating this (mostly to deal with privacy concerns) were:

1. To look up whether your dues are paid or not, you need to know your member ID.  This is a piece of information that's generally not out there and won't really be of use to an identity thief anyway.
1. Nobody can view the entire list.  You can only look it up by member ID, one ID at a time.
1. The result the member gets to look at doesn't include any names.  It only has the date they last paid dues, and what year they're paid up through.
1. If we don't have their BSA Member ID on file, they can't look up their dues.  We're not allowed to renew their membership without it now anyway (at least in my council), so if we don't have it on file, they're not technically a member, even if they paid up. If someone tries to look up an ID that's
not in the list, it will suggest how to submit their ID to us.

As you probably noticed because this is hosted on Github, the plugin is open source.  If programming is your thing and you want to help maintain this, feel free to fork it and send me pull requests (or put a patch in a ticket).  I'm also open to trying to make this work for people, so if you want it to do something it doesn't, feel free to file tickets in the [issue tracker](https://github.com/justdave/oadueslookup/issues).

# How to get help or report problems

Use the [issue tracker](https://github.com/justdave/oadueslookup/issues). Or email me at the address in the screenshots below.

# Screenshots

The main page looks like this:

![Intro Screen](http://www.justdave.net/oadueslookup/intro-screen.png)

From there you can look up a member ID and hopefully get a result like this:

![Paid Results Screen](http://www.justdave.net/oadueslookup/good-results.png)

Or maybe one like this:

![Unpaid Results Screen](http://www.justdave.net/oadueslookup/unpaid-results.png)
