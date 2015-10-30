#Reporting Problems

##I have problems with my Installation (Sytem Bugs)

As of the BETA we have not gone in to much fiddling with the OS most technical aspects, thus, if you have problems with the installer which is that of Fedora's or with something else. We'll first check with a Fedora 21 install and see whether it happens there too.

If it does that's an upstream issue. And it'd be better to report it to Fedora directly. If it doesn't happen on Fedora then it's an issue caused by us and we'll attempt to fix it after you've reported it here: https://github.com/ozonos/bug-tracker-BETA/issues

##I have Problems with Gnome Shell (Atom Extensions)

* Go to Github: https://github.com/ozonos
* Find the Extension Repository
* Use SEARCH and check if the Issue was reported already, this might save you severe pains and frustration.

If there isn't a suitable Bug Report, do the following:

* Disable all extensions except ONE that is making problems.
* Run this in a Terminal : journalctl /usr/bin/gnome-session -f -o cat
* Try to recreate the problem (by enabling/disabling the Extensions, clicking or whatever made it happen for you).
* Check the Terminal for any relevant output, if there is some, please open a new bug in the corresponding github for the Extension, you can find all of them here: https://github.com/ozonos

Repeat for any other Extension that makes problems. And only ONE BUG REPORT for each issue. You can also run this with all Extensions enabled but the log might blow up with messages in no particular order, so to make some sense of the log try to do it with just one Extension at a time.

##I have no freaking clue what you are talking about!!!

* Find our Community on Google Plus: https://plus.google.com/communities/103750614177857644566
* Write a post describing your Problem
* Wait for friendly Users or Mods to help you :)