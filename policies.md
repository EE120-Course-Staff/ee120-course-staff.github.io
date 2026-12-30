---
layout: page
title: Policies
nav_order: 2
description: >-
    Course policies and information.
---

{%- if site.under_construction -%}
<p class="warning">
This site is under construction. All dates and policies are tentative until this message goes away.
</p>
{%- endif -%}

# Policies
{:.no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.854 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue Jan 17 2023 10:48:16 GMT-0800 (PST)
* Source doc: Syllabus
----->

## Berkeley Honor Code
*“As a member of the UC Berkeley community, I act with honesty, integrity, and respect for others.”*

## Tentative List of Topics

Over the course of the semester, we tentatively plan to cover the following topics (in this general order):
1. Discrete-time (DT) signals, impulse and step functions
2. Linearity, time-invariance, DT-LTI systems, convolution, LCCDE, and DAG block diagrams
3. Complex exponentials, eigenfunctions of LTI systems, frequency response, and magnitude/phase plots
4. BIBO stability, causality, DT state-space representation, and internal stability
5. Continuous-time (CT) signals, Dirac delta, CT-LTI systems, convolution, frequency response, BIBO stability, LCCDE, IAG block diagrams, CT state space, and feedback systems
6. Vector spaces and Hilbert spaces of functions
7. Fourier analysis for DT and CT periodic (DTFS, CTFS) and aperiodic (DTFT, CTFT) signals, DFT, and modulation
8. Sampling theorem, reconstruction, aliasing, oversampling, sub-sampling, and A/D conversion
9. Z-Transform
10. Laplace Transform


## Communication

All official course communication will be through <mark>Ed</mark> and email. <mark>bCourses</mark> and <mark>Gradescope</mark> are for resource storage and assignment submission. We will also maintain the course website for your convenience.

To contact the professor and head TAs directly, please send an email to [<mark>ee120-staff@berkeley.edu</mark>](mailto:ee120-staff@berkeley.edu).


## Lecture

**Time**: Mon/Wed 1 PM - 3 PM

**Location**: Gateway 1220

<mark><strong>Recordings</strong>: Lecture recordings will be posted to the Media Gallery on bCourses. However, we reserve the right to withhold recordings if attendance drops too low.</mark>

<mark><strong>Lecture Threads</strong>: There will be an Ed thread for each lecture where you can ask questions about lecture topics.</mark>


## Discussion

<mark>There are three discussion sections, all on Friday.</mark> **You can attend any discussion time you would like as long as there's enough room for everyone to sit comfortably.**

Discussions will be in-person, but we will post the worksheet and solutions for review. Going in-person is strongly encouraged, as just reading the solutions is not a substitute for the active learning that takes place in class.  

<mark>Discussion worksheets will be posted on bCourses by Friday morning.</mark>

<!-- worksheet walkthrough videos after the discussion. Walkthrough videos will be available in the Media Gallery on bCourses. The videos are not a substitute for the active learning that takes place in class. 

We will post the worksheet to bCourses and Ed on Friday mornings. -->

### Times and Locations
<mark>TBD</mark>

<!-- Fall 2026 sections:
* Friday 11 AM - 12 PM:     Wheeler 130         - taught by Melodie Ebrahimi
* Friday 12 PM - 1 PM:      Dwinelle 182        - taught by Roman Silivra 
* Friday 1 PM - 2 PM:       Social Sciences 140 - taught by Ethan Lau
-->


### Attendance

Attendance for discussion is not required. <mark>However, you will receive one bonus point (on the scale of 100) if you attend at least 7 discussions.</mark>

Nevertheless, we highly recommend that you attend lecture and discussion as frequently as possible to stay caught up with the material, and also for the staff to get to know you.


### Illness

**If at any time you are feeling ill, please do NOT come to live lecture or discussion.** You can review the lecture recordings and discussion materials instead, and email us promptly at [<mark>ee120-staff@berkeley.edu</mark>](mailto:ee120-staff@berkeley.edu) if you would like further support.

## Assignments

All assignments will be submitted through <mark>Gradescope</mark>. **Students who join the class late will not be provided extra accommodations.**

## Homework

<mark>To enhance and gauge your fluency with the course content, we will have two types of homework assignments: problem sets and labs (<a href="https://jupyter.org/">Jupyter notebook</a>-based coding assignments). You can expect <strong>approximately one problem set per week</strong>, and <strong>five labs</strong> throughout the semester.</mark>


### Problem Set Logistics

**Release**: <mark>Problem sets will typically be released on Friday. We will also announce on Ed when problem sets are released.</mark>

**Submission**: Problem sets are due one week after release on <mark><strong>Friday at 11:59 PM</strong>, with a two-day grace period until <strong>Sunday at 11:59 PM</strong></mark> (see the Grace Period section below).

You will submit your work through <mark><strong>Gradescope</strong></mark> (use bCourses navigation to access). You have several options for scanning and submitting your work:

1. Print out the homework document and write your solutions on the printout. Then upload a PDF file of the scan.
2. Write your solutions on this PDF file using a tablet device. Then upload a PDF file.
3. Use your own sheets of paper, but demarcate clearly the space for each problem, part, and subpart. You must not exceed the amount of space allotted in this official problem set document. Then upload a PDF file.

<!-- **The first problem set will be shorter and have a shorter turnaround time: release and due dates TBD.** -->


### Lab Logistics

Labs are interactive assignments that utilize Jupyter notebooks, an interactive web-based tool for running Python code. Labs provide an opportunity to see real-world applications of EE 120 material.

**Release**: Labs will be released on **Datahub**, an online platform for running Jupyter notebooks; we will provide a Datahub link for each lab.

<mark>We will also provide zip files of lab materials via bCourses if you want to work locally.</mark> Please note that we will have limited support for technical issues that arise while running labs locally.

**Submission**:

1. Run all cells before the grader.export() cell
2. Save the notebook (ctrl-s or cmd-s should work)
3. Run the grader.export() cell
4. Download the zip file produced by grader.export()
5. Upload the zip file to the Gradescope.

<!-- Labs will be due about two weeks after they are released, on Friday at 11:59pm, with a two day grace period until Sunday at 11:59pm (same as problem sets). -->


**Notes on Autograding**:

* You will be able to see whether you passed the public tests, but not your full score, directly after the autograder finishes running.
* **If tests pass locally but not on Gradescope:**
    * _Double-check that you saved the notebook._
    * _Make sure you did not add any print statements that we did not ask you to add. This interferes with the autograder._
    * Due to a bug, you might see "Failed Tests: Public Tests" in red on the right-hand side of the screen. **Disregard this; you're fine as long as you see "All test cases passed!" for each public test** on the autograder output.
* There may be private tests. You will not see your grade for the private tests until after scores are released. _We will, however, do our best to make public tests comprehensive._
* <mark>We'll release full autograder scores during the week after the lab is due.</mark>

### Drops

<mark><strong>We will automatically drop the lowest problem set score and the lowest lab score from your final grade</strong>. We will also drop an additional problem set score if you fill out the midsemester feedback form.</mark> Note that these drops are provided in case of emergencies such as illness.

### Grace Period

<mark>You may submit problem sets up to <strong>two days</strong> after the official due date (until Sunday at 11:59 PM) and labs up to <strong>one day</strong> after the official due date with no penalty.</mark> Please keep the following in mind:

1. This grace period is intended to account for technical issues or minor unexpected delays.
2. Staff support will be limited during the grace period.
3. Late assignments are not accepted after the grace period, and extensions are only granted for DSP accommodations (otherwise, please use your drops).

### Collaboration

We encourage you to collaborate with up to five other current EE 120 students on each assignment, but each person must submit their own work. For problem sets, please write down the names of your collaborators on the appropriate location on the first page of the assignment. You need not indicate your collaborators for labs.


## Self-Grades

<mark>You will self-grade your problem sets. Labs will have both autograded and self-graded components. <strong>Warning: Not submitting a self-grade will result in a 0 on the corresponding self-graded portion of the assignment.</strong></mark>

As assignments exist to encourage learning, not to punish small mistakes, the self-graded portion of each assignment will be scaled up by 1.25 and capped out at full credit. This means an 8/10 on a self-grade will be scaled up to a 10/10.

The purpose of the self-grade assignments strategy is to encourage you to look over the solutions and use it to check your answers.  We hope it offers a chance to self-assess your understanding of the class content to prepare better for exams. As an oversight measure against inflationary self-grading, we conduct random checks at our discretion, and without notice.

<!-- Self grades will be released, along with assignment solutions, when the grace period for the assignment ends. **Self-grades for both homeworks and labs will be due a week after the end after the corresponding assignment grace period.** Homework self-grades will usually be due on Sundays and lab self-grades will usually be due on Fridays. -->

### Instructions

1. When we release solutions for each assignment, we will create a Gradescope assignment where you can input your self grades. You can find this link on the “Solutions Released” Ed post.
    <!-- 1. This form produces a JSON file, which you will then upload to gradescope. -->
    1. For transparency, we will release the number of points associated with each problem. This should not influence your self grades.
2. Using the rubric below, give each problem a score from the choices and input your scores into the form. If you give yourself a 2, 5, or 8 for any subpart, provide reasoning why you gave yourself that score.
<!-- 3. Download the file generated by pressing the button at the bottom of the form, and upload that file to the self-grade assignment on Gradescope. -->
    <!-- 3. Ensure that the autograder runs properly. Contact course staff through a private post on Ed if you are having issues. -->
3. <mark>In the week after self grades are due, we will check a subset of self-graded problems.</mark>
    3. If there is a **large discrepancy** found between your self grade and the course staff-determined score, you run the risk of having that homework rescored, and having your other self grades reviewed as well.

### Rubric

* 0: Didn't attempt or very wrong
* 2: Got started and made some progress, but went off in the wrong direction or with no clear direction
* 5: Right direction and got halfway there
* 8: Mostly right but a minor thing missing or wrong
* 10: 100% correct, with full effort and work shown. Complete work must be shown for full credit!

**Note: If you give yourself a 2, 5, or 8 for any subpart, provide reasoning why you gave yourself that score.**

## Exams

* **Midterm 1**: Wednesday, March 3, 7:00 PM - 9:00 PM (Latimer 120 and Moffitt 101)
* **Midterm 2**: Wednesday, April 7, 7:00 PM - 9:00 PM (Latimer 120 and VLSB 2060)
* **Final Exam**: Tuesday, May 11, 8:00 AM - 11:00 AM (<mark>location TBD</mark>)

You will be allowed one handwritten, double-sided cheatsheet for MT1, two for MT2, and three for the final. You may print a cheatsheet if it is handwritten on a tablet.

We will release more exam logistics in Ed posts before each exam.

### Clobber Policy

We have a clobber policy where your final can replace your grade for either MT1 or MT2, but not both. Your lower midterm score in terms of z-score will be clobbered by the final based on z-score, allowing you to miss a midterm. This policy is meant to cover conflicts such as medical emergencies or exam conflicts.

You will be eligible for the clobber policy if you complete **both** of the clobber assignments, which entails completing the exam again without time constraint. More information will be provided on Ed on its release.

## Office Hours

Office hours times and locations are <mark>TBD</mark>.

<!-- Fall 2026 office hours (Cory 299):
* Wednesdays from 5:00 PM - 6:30 PM
* Thursdays  from 4:00 PM - 5:00 PM
-->


## Grading

<mark>Midterm 1: 15% total</mark>

<mark>Midterm 2: 25% total</mark>

<mark>Final: 35%</mark>

<mark>Problem Sets: 15% (We drop the lowest score + another for filling out the final course evaluations)</mark>

<mark>Labs: 10% (We drop the lowest score)</mark>

## DSP
UC Berkeley is committed to creating a learning environment that meets the needs of its diverse student body, including students with disabilities. If you anticipate or experience any barriers to learning in this course, please feel welcome to discuss your concerns by emailing [ee120-staff@berkeley.edu](mailto:ee120-staff@berkeley.edu). If you need academic accommodations, you can work with the Disabled Students' Program (DSP), the campus office responsible for authorizing disability-related accommodations in cooperation with students and instructors. You can find more information about the DSP application process [here](https://dsp.berkeley.edu/students/new-students/application-process). We are available if you have any questions or concerns about your accommodations, but in the event of a disagreement, the proper procedure is for you to work with your DSP Specialist and your DSP Specialist to work with us toward a resolution.

**Please submit your DSP letters of accommodation through email to [ee120-staff@berkeley.edu](mailto:ee120-staff@berkeley.edu) as soon as possible.** If you are uncertain as to whether you will use the accommodation, it is much better to have the accommodation in place than to scramble at the last minute should you need it. Accommodations are not retroactive, so course staff is not responsible for providing accommodations prior to the receipt of an accommodation letter (although if you have extenuating circumstances, we may be able to make temporary adjustments). The more lead time that you provide admin staff, the easier it is for us to arrange your accommodations. Contact us through the admin email for any DSP-related concerns, including but not limited to assignments and exams. Be mindful that it might not be possible to accommodate last-minute requests, depending on your accommodation needs.


## Optional Course Materials

There is no official textbook or set of course notes for EE 120. EE 120 is a self-contained course in that the lectures, discussions, and labs contain all of the material you are responsible for knowing. However, if you would like additional information beyond what is covered in lectures, homeworks, and labs, you can look at these three textbooks:


* [Signals and Systems by Oppenheim and Willsky](https://github.com/gigahidjrikaaa/Engineering-Books/blob/main/Signals%20and%20Systems/Oppenheim%2C%20Willsky%2C%20Nawab%20-%20Signals%20%26%20Systems%20%5B2nd%20Edition%5D.pdf)
* [Signals and Systems, Theory and Applications by Fawwaz T. Ulaby, Andrew E. Yagle](https://ss2-2e.eecs.umich.edu)
* [Signals and Systems by Hwei P Hsu](https://electronicsbookcafe.files.wordpress.com/2015/08/signals-and-systems-2nd-edition-schaums-outline-series-hwei-hsu.pdf)

As a disclaimer, EE 120 does not directly follow these textbooks, so they will differ from the course material in terms of content, emphasis, notation, scope, and order. We may provide associated readings for each lecture, but these do not necessarily directly correspond to the topic being taught. Nothing is a substitute for attending lecture and discussion, and watching (and rewatching) the videos. 
