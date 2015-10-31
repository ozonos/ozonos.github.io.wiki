This is a page where we've answered some of the frequently asked questions we get. If you don't find the answer you're looking for please report it [here](https://github.com/ozonos/ozon-wiki/issues). Please note that this is **not** the documentation or a place to get technical support. Q&As are sorted into the following categories:

* [Ozon](https://github.com/ozonos/ozonos.github.io/wiki/FAQ#ozon)
* [Atom](https://github.com/ozonos/ozonos.github.io/wiki/FAQ#atom-es)
* [Gaming](https://github.com/ozonos/ozonos.github.io/wiki/FAQ#gaming)
* [Development](https://github.com/ozonos/ozonos.github.io/wiki/FAQ#development)
* [Hardware](https://github.com/ozonos/ozonos.github.io/wiki/FAQ#hardware)
* [Other](https://github.com/ozonos/ozonos.github.io/wiki/FAQ#other)



----
# Ozon

Ozon is the name we've given to our operating system, a distribution of [Linux](https://en.wikipedia.org/wiki/Linux). You can see a demo [on YouTube](https://www.youtube.com/watch?v=4Q9YazKJeTM).


====
##### What Linux distribution does Ozon OS use as a base?

Linux From Scratch, of course! Ok, ok, we kid - we use [Fedora 21](https://getfedora.org/) as a solid base for our distribution.


====
##### Why is it not based on Ubuntu, Arch, etc?

Jakub Steiner threatened to lock us in a broom closet unless we used Fedora! Nah, it wasn't that. Fedora is simply an amazing base if one is going to be building on top of the GNOME Stack and with Ozon we do just that. Every distribution has pros and cons, but for our case we firmly believe Fedora is the best choice.


====
##### Why Fedora when it has poor font rendering, driver support and media codecs?

Regarding font rendering, while it's true that it's an area Fedora is known to have problems with, Ozon will ship with [FreeType](http://freetype.org/) and our own custom wizardry to remedy this. As for drivers we will do our best to offer a simple and straightforward way to install Vendor Drivers in future versions of Ozon. We've also added pre-installed codecs to cover a wide variety of video and audio formats so you will be able to watch movies and listen to music out of the box.


====
##### What default apps does Ozon ship with?

We debated long and hard over this but finally came up with [this list](https://github.com/ozonos/ozon-wiki/wiki/Default-Applications) of pre-installed applications. You might notice that a few of the usuals such as an email client and office suite are missing: we don't believe an OS should come with more pre-installed apps than needed. If you are looking for additional apps you can find anything your heart desires via 'Software'.

But wait, there's more! In the final release we will have a application that will offer you an even easier way to install the most common software out there. Stay tuned for more information!


====
##### What's your release schedule?

Ozon follows the "When It's Ready" agenda, so we're not working on a given deadline. We're only a small team and unfortunately don't have the resources to work full time on the project. If we set a release date and we can't keep it we're putting an unmanageable amount of pressure on ourselves, but even worse we'd be letting our users down.


====
##### What are the system requirements?

Minimum:
* 1GHz Processor
* 1GB System Memory
* 10GB unallocated drive space
* 3D-accelerated GPU

Recommended:
* 2GHz or faster Processor
* 2GB or more System Memory
* 20GB or more unallocated drive space
* 3D-accelerated GPU


----
# Atom ES

Atom is the name we've given to our custom desktop shell (aka desktop environment) that Ozon will be running.


====
##### Isn't Atom just a bunch of themes?

No, definitely not! Atom is a collection of GNOME Shell extensions that not only alter the appearance but also modify and add functionality. Coupled with our custom themes and wallpapers this means Ozon ships with an entire custom built desktop shell on top of the GNOME we all know.


====
##### Does this mean that you forked GNOME?

It's not a fork either. Open source is already balkanised enough without us forking a major software stack like GNOME!


====
##### Why are you using GNOME as a base?

We believe the GNOME team makes high quality open source software when it comes to both design and code, and their extension capability makes an excellent base for us as we've mentioned above.


====
##### Why create an entirely new OS rather than just the desktop shell?

Atom will be getting just as much love as Ozon, and because of its extension based nature it can be used on any operating system from the get go. There are a few reasons we decided to make an operating system too:

* Ozon will feature gaming optimisations and post install utility applications
* Having an OS allows us to show people our vision for what Atom should look like
* A full fledged distro gains more traction and gains it faster than just a desktop shell
* We are planning to sell hardware too and for that we need an entire OS


====
##### Wait... I'll be able to use Atom on other operating systems‽

¡Sí Señor! Because Atom works using extensions they can just be downloaded and installed on top of an existing GNOME installation.


----
# Gaming

Ozon is going to be a gaming focused distro, so here's some information on that.


====
##### Why a focus on a gaming OS?

When [Valve](https://en.wikipedia.org/wiki/Valve_Corporation) announced [Steam OS](https://en.wikipedia.org/wiki/SteamOS) we got very excited about the prospect of gaming coming to Linux in a big way. Rather than just replicating their Steam Machines though, we wanted to give our own spin on the concept with more of a design focus. From that idea Ozon was born.


====
##### Why does the gaming focus make it better for gaming than any other OS?

First, lets get one thing straight: Ozon isn't going to make your potato run Portal. We will however be shipping software and optimisations out of the box that many others don't which will let you get your game on straight away.


====
##### Are you cooperating with game developers and publishers?﻿

Not yet.


====
##### What games will it ship with out of the box?

When you install Ozon you'll find a grand total of zero games installed. We recognise that everyone has different taste and so rather than bloat your machine with stuff you don't want we've installed [Steam](http://store.steampowered.com/), a great cross platform store which will give you access to a wide variety of games from every genre you can think of.






----
# Development

It wouldn't be opensource if user contributions weren't welcome. Here's some information regrading how you too can get involved.


====
##### What does Beta mean?

The term Beta in software means that a product is incomplete and needs further testing before becoming a stable product.

Ozon Beta is exactly that - incomplete. You won't find much in the way of gaming optimisations, some apps and parts of the desktop experience might be missing, the artwork will be incomplete, and we don't recommend letting your cat browse the web just yet.

However that doesn't mean the beta is not usable - it is stable and polished enough for fearless users, so feel free to give it a whirl at your own risk.


====
##### Where is the source code hosted?

All the source code for Ozon is maintained on [our GitHub page](https://github.com/ozonos/).


====
##### Why is it not on [Launchpad](http://launchpad.net/)?

GitHub is more popular than Launchpad, and it's also more accessible to new users. The developers on our team also prefer `git` to `bzr`, the former of which Launchpad doesn't support.


====
##### Who are the developers for Ozon?

Currently we have just one - [Micheal Harker](https://plus.google.com/104260301997466434567/posts). We had more in the past, but they left.


====
##### How do I get involved contributing code?

You wanna help us? Ace! If there's a specific issue which you have in mind just submit a pull request and after it has been checked over we'll merge it in. If you want to get involved with more general development just shoot us an email on ozonosproject@gmail.com with subject "Applying for Ozon developer" and we will talk from there.


====
##### How do I get involved contributing artwork?

This depends on what type of artwork you want to contribute - icons or wallpapers. If you want to do icons, [read this](https://github.com/ozonos/ozon-icon-theme#user-contributions). If you want to contribute wallpapers, [read this](https://www.flickr.com/groups/2722613@N23/rules/) and then submit them to [this flickr group](https://www.flickr.com/groups/2722613@N23).



----
# Hardware

Some general hardware questions as well as some stuff on our own hardware.


====
##### What are the minimum requirements for running Ozon?

We've not yet tested this, but as the programs being used are pretty much the same we imagine it'll be similar to those of Fedora. 


====
##### Can I use Ozon in Virtual Box?

As of Ozon OS Beta it's not possible to use the OS in Virtualbox. This is because of a bug with the Gnome Shell extension `user-themes` crashing when *any* theme but the default is selected. Therefore the OS will likely crash due to Ozon using a custom theme.


====
##### Can I install Ozon using CD/DVD/USB?

Ozon can't be installed on CDs because it is too big, but it's still smaller than Fedora. However you can install it from DVD or USB perfectly fine.


====
##### When will you give more details on the hardware you'll be selling?

All in good time my friends, all in good time.



----
# Other

Some more general questions about the Ozon OS project.


====
##### Why isn't this called Numix OS?

Ozon is a joint project between [Numix](https://numixproject.org/) and [Nitrux](http://nitrux.in/).


====
##### Where did the naming schemes come from? Why is Ozone spelled wrong?

Because branding reasons. "Ozone" is more recognisable as the chemical compound that consists of 3 oxygen atoms connected in the following way: ... wait, we shouldn't confuse you with chemistry information. Now let us continue. However "Ozon" can be much more recognisable as something else – in our case – a Linux distribution. Once upon a time when we were deciding about the distro and desktop shell name we narrowed it down to two possibilities. Possibility 1 "Ozon OS" with "Atom ES" desktop shell and OS version 1 - "Hydrogen", 2 - "Helium", 3 - "Lithium" and so on and so forth, you know how the periodic table goes. Possibility 2 - "Asgard OS", with "Valhalla" desktop shell and versions named after Norse gods. Possibility 1 won and as wise people say ... the rest is history.


====
##### Is this a continuation of [Fuduntu](https://en.wikipedia.org/wiki/Fuduntu)?

No, it is not. While there are similarities between the two, the development teams are completely different and we have a completely different vision for what we want our OS to be. 