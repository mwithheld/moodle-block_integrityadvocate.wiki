**Integrity Advocate Moodle plugins wiki**  
Overview and installation

## On this page
[TOC]


## Wiki pages

* [Table of Contents / Home](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Home)
* [Overview and installation](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Overview%20and%20installation)
* [Setup and usage](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Setup%20and%20usage)
* [Restrict access to an activity depending on Integrity Advocate results](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Restrict%20access%20to%20an%20activity%20depending%20on%20Integrity%20Advocate%20results)
* [View user proctoring results](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/View%20user%20proctoring%20results)
* [Walkthrough for students](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Walkthrough%20for%20students)


## Overview
[Integrity Advocate](https://integrityadvocate.com/) is a tool for online identity verification and participation monitoring.  You can use it as an online exam proctor.  Online proctoring monitors a test taker using a webcam, mic and access to the screen of the candidate.

Use of this plugin requires purchasing a paid service - please visit [IntegrityAdvocate](https://integrityadvocate.com/) to get the credentials needed to be able to use this plugin.

The Integrity Advocate plugins allow Moodle to show a proctoring interface to students, interact with the Integrity Advocate service, and show proctoring results to instructors.

The [IntegrityAdvocate block plugin](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/downloads/moodle-block_integrityadvocate.zip) can be added to Moodle activities and makes the IntegrityAdvocate proctoring interface show up for students, and gives instructors a way to view IntegrityAdvocate results.  See also [What are Moodle blocks?](https://docs.moodle.org/en/Blocks)

The [IntegrityAdvocate resrict access plugin](https://bitbucket.org/mwebv/moodle-availability_integrityadvocate/downloads/moodle-availability_integrityadvocate.zip) can be added to a Moodle activities and prevents access to activities and resources depending on the IntegrityAdvocate results in another activity.  It requires the [IntegrityAdvocate block plugin](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/downloads/moodle-block_integrityadvocate.zip).  See also [What are activity restrictions?](https://docs.moodle.org/38/en/Using_restrict_access)


## Support
Please visit [Support for Integrity Advocate](https://support.integrityadvocate.com/hc/en-us)

## Bugs / Issue Tracker
We welcome reports of bugs, code contributions via the Bitbucket repos for [block_integrityadvocate](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/issues) and [availability_integrityadvocate](https://bitbucket.org/mwebv/moodle-availability_integrityadvocate/issues).  

We take privacy and security seriously.  Any security issues can most responsibly be disclosed to admin@integrityadvocate.com


## Privacy

These plugins do not store any data in Moodle.
In order to function properly, these plugins sends data to the Integrity Advocate API.  This data includes:

* User: full name, email, Moodle user id number;
* Enrolment: course-module id;
* Video session: identification card image, session start, session end, video of the user completing the activity;
* Override: override date, overrider full name, override reason, override status.

This info is sent using 256-bit encryption (the same used by major financial institutions), meaning your data is kept safe and secure. Integrity Advocate also restricts access by insecure web browsers to ensure data security.

Please see [Integrity Advocate Privacy](https://integrityadvocate.com/Home/Privacy?lang=en) for more info.


## Requirements for installation
 - Purchase an API key and App ID from [Integrity Advocate](https://integrityadvocate.com/).
 - Moodle 3.4 and above - see [What version of Moodle am I using?](https://docs.moodle.org/en/Moodle_version#What_version_of_Moodle_am_I_using)
 - You need administrator privileges in your Moodle instance.
 - Completion must be enabled at the site level and course level - see [Enabling course completion](https://docs.moodle.org/en/Course_completion_settings#Enabling_course_completion).
 - Moodle cron must be running often, ideally every minute or two - see [Setting up cron on your system](https://docs.moodle.org/en/Cron#Setting_up_cron_on_your_system).


## Requirements for students
 - A recent browser version.
 - Disable all browser ad blockers (e.g. uBlock) and privacy plugins (e.g. Privacy Badger) - see [How to Disable AdBlock on Chrome, Safari, Firefox, Edge or Opera](https://www.softwarehow.com/disable-adblock/).


## Download
There are **two components** to download and install:

The [block](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/downloads/moodle-block_integrityadvocate.zip) can be added to Moodle activities and makes the IntegrityAdvocate proctoring interface show up for students, and shows instructors an overview button so they can view IA results.  See also [What are Moodle blocks?](https://docs.moodle.org/en/Blocks)

The optional [availability restriction (condition)](https://bitbucket.org/mwebv/moodle-availability_integrityadvocate/downloads/moodle-availability_integrityadvocate.zip) prevents access to a course module depending on the IA results in another module.


## Installation
Download the [block](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/downloads/moodle-block_integrityadvocate.zip) **and** optionally the [availability restriction (condition)](https://bitbucket.org/mwebv/moodle-availability_integrityadvocate/downloads/moodle-availability_integrityadvocate.zip) plugin zip files.

Important: **Install the moodle-block_integrityadvocate.zip first!!** Then go back and install the moodle-availability_integrityadvocate.zip.

(1) Login to your Moodle site as an administrator

(2) Navigate to Site administration > Plugins > Install plugins

![mceclip0-1-[1].png](https://bitbucket.org/repo/nkyjoK9/images/3723747576-mceclip0-1-%5B1%5D.png)
![mceclip1-1-[2].png](https://bitbucket.org/repo/nkyjoK9/images/2734266354-mceclip1-1-%5B2%5D.png)

(3) Within the plugin installer, simply drag and drop the zip file and click where it says "Install plugin from the ZIP file"
![mceclip2-1-[1].png](https://bitbucket.org/repo/nkyjoK9/images/3400057195-mceclip2-1-%5B1%5D.png)

**Repeat** the install steps to install the moodle-availability_integrityadvocate.zip.

There is no Moodle-wide configuration.

For more information on installing plugins, see [Moodle docs for Installing contributed plugins](https://docs.moodle.org/38/en/Installing_plugins#Installing_via_uploaded_ZIP_file)


### Alternative installation method

See [Installing manually at the server](https://docs.moodle.org/38/en/Installing_plugins#Installing_manually_at_the_server)

* [Download the plugin(s) as above](#markdown-header-download).
* The block unzips into blocks/integrityadvocate/
* The availability restriction unzips into availability/condition/

------
Continue to [Setup and usage](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Setup%20and%20usage).  
Copyright © Integrity Advocate Support. All Rights Reserved.