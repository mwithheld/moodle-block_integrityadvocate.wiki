**Integrity Advocate Moodle plugins wiki**  
Restrict access to an activity depending on Integrity Advocate results

## On this page
[TOC]

## Wiki pages

* [Table of Contents / Home](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Home)
* [Overview and installation](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Overview%20and%20installation)
* [Setup and usage](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Setup%20and%20usage)
* [Restrict access to an activity depending on Integrity Advocate results](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Restrict%20access%20to%20an%20activity%20depending%20on%20Integrity%20Advocate%20results)
* [View user proctoring results](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/View%20user%20proctoring%20results)
* [Walkthrough for students](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Walkthrough%20for%20students)



## Requirements
The availability condition plugin *REQUIRES* the moodle-block_integrityadvocate plugin is installed and *active in an activity* in the current course. See [Overview and installation](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Overview%20and%20installation) and [Setup and usage](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Setup%20and%20usage) for the block.


## Overview

In this example below we will:

* Use IntegrityAdvocate to proctor a quiz, **and** 
* Restrict access to the certificate until the IntegrityAdvocate proctoring result is valid.


## Set up availability restriction

Ref [Moodle Restricting Activity Access](https://docs.moodle.org/38/en/Restrict_access_settings#Restricting_activity_access)


(1) In the quiz, [setup the IntegrityAdvocate block](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Setup%20and%20usage).

(2) Click into the certificate module and...:

  - Click the "Actions menu" then "Edit settings".
  - On the Settings page, Scroll down and expand the "Restrict Access" section.
  - Click the "Add restriction..." button, then on the popup click the "Integrity Advocate" button.
  - Under the Choose... option, select the quiz that uses the IntegrityAdvocate block.
  - At the bottom of the form, click "Save and return to course".

![availability-add-to-quiz.gif](https://www.dropbox.com/s/dkdrg66zby2a4bt/availability-add-to-quiz.gif?raw=1)


Once the proctoring result comes back as "Valid", the IntegrityAdvocate block marks the quiz as complete.  
Students will not be allowed to access the certificate until the proctoring result comes back as "Valid".


The **ONLY** thing this availability condition does is check the IntegrityAdvocate result status.  This does **NOT** check other completion criteria like "Require a passing grade" or "Student viewed the activity".  Instructors can also add other activity restrictions like "Require a passing grade" if desired.  [Docs](https://docs.moodle.org/38/en/Restrict_access_settings#Restricting_activity_access)

------
Copyright © Integrity Advocate Support. All Rights Reserved.