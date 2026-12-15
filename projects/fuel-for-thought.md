---
layout: project
type: project
image: img/LP.png
title: "Fuel for Thought"
date: 2026
published: true
labels:
  - ICS 314
  - JavaScript
  - PostgreSQL
summary: "My team built a meal finder for UH Mānoa students. I focused on developing the prototype, student profiles, and Community reviews."
---

## Finding lunch between classes

If I have $10 and 25 minutes before my next class, where can I grab lunch and still make it back on time? My ICS 314 team built Fuel for Thought to help UH Mānoa students answer that question. Students can filter meals by price, walking time, and dietary preferences, then open a location to compare menu items and see how to get there from Campus Center.

<figure class="my-4">
  <a href="/img/LP.png"><img class="img-fluid rounded border" src="/img/LP.png" alt="Find food near Mānoa with a search field, meal filters, and nearby dining options"></a>
  <figcaption class="mt-2">The Find food page lets students narrow their choices before looking through individual menus.</figcaption>
</figure>

## What I built

I built our first working prototype and sketched out how students would sign in and set their goals. Later, I worked on the Community feed, where students can post meal reviews and reply to each other. I also built the profile page and connected it to the feed so students could save a recommendation and find it again the next time they needed lunch.

One thing I liked about working on the Community feed was that students could answer questions a menu leaves out. A menu might tell me a plate lunch costs $9, but I’d still want to know how long the line gets at noon. I added threaded replies so students could ask follow-up questions like that and keep the answers with the original review.

I also added reporting and moderation tools so students could flag posts and administrators could review them.

<figure class="my-4">
  <img class="img-fluid rounded border" src="https://raw.githubusercontent.com/fuel-for-thought/fuel-for-thought.io/main/assets/mockups/COM.png" alt="Community feed showing student meal reviews, a search field, and topic filters">
  <figcaption class="mt-2">Students can search the Community feed for recommendations from classmates.</figcaption>
</figure>

## What I learned

Working on saved posts taught me to think through what happens after someone clicks a button. A student might save a review in the feed, leave the site, and come back later through their profile. I learned to follow that whole sequence when checking my work, including whether the right account could still see the saved review after signing back in.

I also learned how shared templates make teamwork easier. Our team could change the sign-in dialog in one place and keep it consistent across the food search, Community, and profile pages.

That changed how I approach a new page. I now start by looking at what the rest of the team has already built. On a page like Community, reusing the navigation and sign-in controls leaves me more time to work on details like making it clear which comment someone is replying to.

[Try Fuel for Thought](https://fuel-for-thought.vercel.app/) · [GitHub organization](https://github.com/fuel-for-thought) · [Source code](https://github.com/fuel-for-thought/fuel-for-thought) · [Project guide](https://github.com/fuel-for-thought/fuel-for-thought.io/blob/main/index.md)
