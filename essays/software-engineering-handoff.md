---
layout: essay
type: essay
title: "Can My Teammate Pick Up Where I Left Off?"
date: 2026-12-11
published: true
labels:
  - Software Engineering
  - Agile Project Management
  - Issue-Driven Project Management
  - Configuration Management
---

When my team started building [Fuel for Thought](/projects/fuel-for-thought.html), a meal finder for UH Mānoa students, I focused on what students would see on the screen. Could they find a meal that fit their budget? Could they compare options without jumping between different sites?

By the end of the project, I was also thinking about what was going on behind those screens. How could three people work on the same project without losing track of who was doing what? If something broke after we combined our changes, how would we figure out what happened? Those questions made software engineering feel more concrete to me. The two concepts that I think would really help in future projects are issue-driven project management and configuration management.

## Give the Team Something Specific to Finish

In agile project management, a team breaks a problem into small steps, reviews the results, and adjusts its plans as it learns. In issue-driven project management, the team organizes its work around issues. An issue is a written record of a specific task, bug, or improvement. It gives the team a place to describe the work, assign responsibility, discuss questions, and track progress.

For our first Fuel for Thought milestone, each team member was responsible for two issues. Breaking down the project that way made me think about what someone could actually finish and show the team. “Work on the restaurant feature” could mean a lot of things. An issue like “display the price and distance for each meal” gives the person doing the work a clearer target and gives the rest of the team a way to tell when it’s done. It can also bring up questions early. Where does the distance come from? What should the app display when that information is missing? Writing the issue is often the first chance to notice those decisions.

I could see myself using this approach on a mobile app like the competition tracker I worked on during my internship. Imagine an event where staff members need to enter scores in an area with spotty reception. One issue could focus on saving a score on the phone when the connection drops. A second could cover uploading it when the phone reconnects. A third could cover checking that reconnecting twice doesn’t submit the same score twice. The team could test the first piece at the event site and use what it learns to decide what to tackle next. A staff member trying the app might point out that they need to see whether a score is still waiting to upload. That feedback could change the next issue while the feature is still taking shape.

## Make It Possible to Recreate What Worked

Configuration management is the practice of identifying and tracking the files, settings, and dependency versions that make up a software system, and managing how they change over time. Git is one tool for doing this because it records changes to tracked files. A team also needs to decide what to track so that another developer can recreate a working setup.

Working on Fuel for Thought helped me see how much of a project lives outside the code for any one feature. A teammate can have the same source code and still get a different result if their dependency versions or database setup differ. A dependency lockfile records the versions the project uses, and a database migration records a change to the database structure so teammates can apply it to their own databases. Both give the team something to check when a change works on one computer and fails on another.

The same idea applies to a C program built for Unix, like the ones I wrote in my systems programming course. A Makefile records how to compile the program, including which files and compiler options to use. Suppose a classmate reports a crash in a debug build. If I know which version of the source they used and can build it with the same options, I have a better chance of reproducing the crash. I can then test a fix under the same conditions. The Makefile is a small part of the project, but it saves both of us from reconstructing the build from memory.

Before building our meal finder, when a feature worked on my laptop, I usually felt like I was done. Now I think about what happens when I hand it to someone else. Can they tell why I made the change, build the same version, and pick up the next piece of work? I can practice that on a website, a mobile app, or a C program. In each case, the test is whether another person can keep the project moving after I close my laptop.

*I used AI to revise the writing and help explain agile project management and configuration management through examples.*
