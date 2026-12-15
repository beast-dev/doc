---
title: Installing BEAST
keywords: beast, install, download
last_updated: December 15, 2026
tags: [getting-started, installing]
summary: "How to download and install BEAST on your computer."
sidebar: beast_sidebar
permalink: installing.html
folder: beast/installing
redirect_from: "/downloads"
---

## Installing BEAST

BEAST has been developed in [Java](https://go.java/), which allows the same code to run on any platform that has the Java software installed. We have also created packages for each of the common operating systems to provide a user-interface that is 'native' and familiar. 

## Latest Version

{% capture latest_beast_release_content %}The latest version is <a href="https://github.com/beast-dev/beast-mcmc/releases/">BEAST X v{{ site.beast_version }}</a>{% endcapture %}
{% include icon-callout.html file='icons/beastx-icon.png' content=latest_beast_release_content %}

The latest version of BEAST can always be found here: [https://github.com/beast-dev/beast-mcmc/releases/latest/](https://github.com/beast-dev/beast-mcmc/releases/latest/)

Please report bugs or issues to <a href="https://github.com/beast-dev/beast-mcmc/issues">the BEAST GitHub issue list</a>

### On Mac

[How to install BEAST on Mac OS X](install_on_mac) 

### On Windows

[How to install BEAST on Windows](install_on_windows) 

### On Linux, Unix or Mac OS X Command Line

[How to install BEAST on Linux or UNIX based operating systems](install_on_unix) 

## Installing BEAGLE

BEAGLE is an independently developed software library that BEAST uses to accelerate its core calculations. [See here for more details about BEAGLE and installing it](beagle).

{% include links.html %}
