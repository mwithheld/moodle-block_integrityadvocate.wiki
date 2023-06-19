**Integrity Advocate Moodle plugins wiki**  
Setup and usage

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
The general process is: 

* Add the IntegrityAdvocate block to an **activity page**.
* Configure the block with the API key and App ID.
* Optionally [restrict access to another activity depending on Integrity Advocate results](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Restrict%20access%20to%20an%20activity%20depending%20on%20Integrity%20Advocate%20results).

## What do the pieces do?

### The block

* Shows the proctoring UI to students
* Does interaction with the IA API
* Show IA results to teachers

See also [What are Moodle blocks?](https://docs.moodle.org/en/Blocks)

### The availability restriction

* Prevents access to a module (usually a certificate) until the student has completed the block's module (usually a quiz).  See this [wiki page](Restrict%20access%20to%20an%20activity%20depending%20on%20Integrity%20Advocate%20results)
* In most cases you will want to add another availability restriction for completed/passed the quiz. See also [Restriction access settings](https://docs.moodle.org/38/en/Restrict_access_settings#Restricting_activity_access)

See also [What are activity restrictions?](https://docs.moodle.org/38/en/Using_restrict_access)

In this example below we will use IntegrityAdvocate to proctor a quiz.


## Add the IntegrityAdvocate block to a quiz
When added to a Moodle activity like a quiz, the IntegrityAdvocate:

* Shows students in that quiz a proctoring interface; and
* Shows instructors in that quiz an overview button so they can view IA results. 

In other words, Admins/instructors will not see the video proctoring interface.  Login with a student role to see it.

See also [What are Moodle blocks?](https://docs.moodle.org/en/Blocks).


### Part 1: Configure the quiz to show blocks

(1) Navigate to your course

(2) Click into the quiz, then edit quiz settings

![mceclip0-2-[1].png](https://bitbucket.org/repo/nkyjoK9/images/3332589242-mceclip0-2-%5B1%5D.png)
![mceclip1-3-[1].png](https://bitbucket.org/repo/nkyjoK9/images/771988998-mceclip1-3-%5B1%5D.png)

(3) Scroll down and look for Appearance, click it then click "Show more..."

![mceclip2-1-[1].png](https://bitbucket.org/repo/nkyjoK9/images/664889149-mceclip2-1-%5B1%5D.png)

(4) Set "Show blocks during quiz attempts" to Yes

![mceclip3-1-[1].png](https://bitbucket.org/repo/nkyjoK9/images/1420745814-mceclip3-1-%5B1%5D.png)

(5) At the bottom of the page, click the "Save and return to course" button.


### Part 2: Add the block to the quiz

(6) In the course, enable editing mode.

(7) Click into the quiz again, click the "Preview quiz now" button (sometimes it says "Attempt quiz now" or "Continue last attempt").

(8) Scroll the left-hand menu bar down, then click "Add a block".  

(9) In the popup, click IntegrityAdvocate to add the block to that page.  

(8) Find the IntegrityAdvocate  block on the page, click the configure icon on the upper right of the block. In the block configuration page, set the API key and AppID you got when you purchased.  Then scroll down and make sure "Where this block appears" > "Display on page types" is set to "Attempt quiz page".

![block-add-to-quiz.gif](https://www.dropbox.com/s/9xftz7kz9b1u0rz/block-add-to-quiz.gif?raw=1)

### If you only add the block to the quiz attempt page
Instructors will only see the IntegrityAdvocate block with the Overview button by going back in to the quiz attempt page.
Students will not see their proctoring results anywhere.  If you wish, you can add the IntegrityAdvocate block to the course page so students can see their proctoring results -- see just below for how to do this.


## Bonus tip for instructors: Overview button on the course page
You can place the IntegrityAdvocate block on the course home page if you want.  It won't cause the IntegrityAdvocate proctoring interface to show up anywhere.  
Instructors will only see the Overview button.  Click it to [view IntegrityAdvocate results for all course users](View user proctoring results).  
Students will see a summary of their own IntegrityAdvocate session info.  
See also [Add a block to the course home page](https://docs.moodle.org/en/Course_homepage#Blocks)

If you add the block to the course home page per the above section, the IntegrityAdvocate block will automatically also show a summary of the student's IntegrityAdvocate session info on the **course user-profile page** (e.g. with url /user/view.php?id=827&course=42) -- instructors can get to this page from the course [Participants page](https://docs.moodle.org/en/Participants) and clicking a user's name.  This page is visible to the teacher and to the student.
Disambiguation: This is a different page than the sitewide user profile page (e.g. url /user/profile.php?id=827) that you see by clicking User menu > Profile.


------
Continue to [Restrict access to an activity depending on Integrity Advocate results](https://bitbucket.org/mwebv/moodle-block_integrityadvocate/wiki/Restrict%20access%20to%20an%20activity%20depending%20on%20Integrity%20Advocate%20results).  
Copyright © Integrity Advocate Support. All Rights Reserved.