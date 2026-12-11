---
layout: essay
type: essay
title: "10 dollars, 25 minutes, and a dream!"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: true
labels:
  - Questions
  - Design Patterns
  - Software Engineering
  - Javascript
---

## 10 Dollars and 25 Minutes
Say you just got out of class at UH Manoa. There's twenty five minutes before my next class and only ten dollars to my name for the day. I could open a map and look for the closest restaurant, but that still leaves me searching for a menu and guessing whether I have time to get there and back. That’s the problem my team wanted to solve with Fuel for Thought. On our Find food page, students can search for a dish, filter by price or dietary preference, and check where the results are on a map. Opening a place gives them a closer look at its menu, nutrition information, and estimated travel time.

Building these two pages brought up a different kind of problem. How do we keep the site feeling familiar when each page has a different job? A design pattern is a reusable approach to a problem during projects. It gives developers a way to decide which parts of the code should work together and which parts should be able to change independently.

<img src="/img/LP.png"
     alt="Smart Stack Overflow Question"
     width="300"
     style="float: left; margin-right: 20px; margin-bottom: 10px;">


## Same navigation, different job
The Find food page helps the user narrow down their choices. If they open Down to Earth, the place page lets them look through the menu and switch between walking, biking, driving, and taking the bus. Even though they're doing something different, the navigation stays in the same place, and they still have access to the same Help button and sign-in controls.

As developers, get that consistency through template composition. In build.mjs, the build script puts each page’s content into a shared HTML template. The template includes the navigation, footer, Help guide, and sign-in dialog, and it loads a page-specific script when one is needed. Find food uses food.js to handle the search and results. The place page uses place.js to handle the details for a single location. If we add a link to the main navigation, we can update the shared header in one place and rebuild both pages. View the page templates.

<img src="/img/SHOP.png"
     alt="Smart Stack Overflow Question"
     width="300"
     style="float: left; margin-right: 20px; margin-bottom: 10px;">

## Different map services, one set of pins
On Find food, the map uses gold pins for places with menus in Fuel for Thought and green dots for other nearby places. The nearby results can come from Geoapify, Yelp, or OpenStreetMap through Overpass, depending on how the app is configured. Each service organizes its data differently. For example, Geoapify provides coordinates in longitude-first order. Our map code needs coordinates it can read as separate lat and lng fields.

This is where we use the Adapter pattern. The geoapifyPlace() function reads a Geoapify result and translates it into the shape our app expects, with fields such as name, lat, lng, and category. It also rejects results that lack a name or usable coordinates. The nearby API can return a list of places in a consistent format even when the source changes. If Geoapify changes how it supplies coordinates, that translation has a clear place to be fixed. View the Geoapify adapter.

## What I’ll look for next time
The part of design patterns I’ll take into my next project is the habit of asking what might change. On Fuel for Thought, the page content changes as a student goes from browsing to checking a menu, so we give each page its own content inside a shared template. The map provider can change based on configuration, so we put the translation at the API boundary. For someone looking for lunch before class, those choices are easy to miss. They can just check what’s nearby, open a menu, and decide whether they have time to go.

*AI use: I used ChatGPT for grammatical review, help with structuring my sentences, and assisting me to looking at code and identifying examples of design patterns. AI also gave me a quick essay outline for me to follow.*

