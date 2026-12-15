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
summary: "Created a functional, interactive website for UH Manoa students, within ICS 314's parameters."
---

## Finding lunch between classes

If I have $10 and 25 minutes before my next class, where can I grab lunch and still make it back on time? This is a common problem that many college students face, especially at UH Manoa. With limited budgets, busy schedules, and different dietary preferences, finding somewhere to eat can become surprisingly difficult.

For our ICS 314 final project, our group developed Fuel for Thought, a web application designed to help students find affordable and accessible meals around campus. Students can search for meals based on price, nutritional information, walking distance, and dietary preferences. They can also explore nearby restaurants through an interactive map, compare menu items, and generate meal recommendations based on their personal goals.

We wanted to create an application that students could realistically use throughout their college experience. By bringing all of this information together, we hoped to make choosing where to eat a little easier.

<figure class="my-4">
  <a href="/img/LP.png"><img class="img-fluid rounded border" src="/img/LP.png" alt="Find food near Mānoa with a search field, meal filters, and nearby dining options"></a>
  <figcaption class="mt-2">The Find food page lets students narrow their choices before looking through individual menus.</figcaption>
</figure>

## What I built

Throughout this project, I contributed to several different areas of development, starting with the initial working prototype. I helped establish the overall appearance and functionality of the application, along with creating mockups for the sign-in process, personal goals, and individual restaurant pages.

One of my biggest contributions was developing the Community section of the application. This was an interactive feature that allows students to share their experiences, recommend meals, and interact with other students through posts and comments. I implemented features such as creating posts, replying to comments, saving recommendations, and reporting inappropriate content.

I also developed the user profile page, where students could manage their account information, adjust their settings, and access previously saved posts. Connecting these features required me to understand how information was stored, retrieved, and displayed across different parts of the application.

Another area I worked on was administrative functionality. I implemented moderation tools that allowed administrators to manage user accounts, review reported content, and maintain a positive environment for students using the application.

Throughout development, I also worked with my teammates through GitHub, where we organized tasks, created issues, developed features on separate branches, and merged our individual contributions into the main application.

<figure class="my-4">
  <img class="img-fluid rounded border" src="https://raw.githubusercontent.com/fuel-for-thought/fuel-for-thought.io/main/assets/mockups/COM.png" alt="Community feed showing student meal reviews, a search field, and topic filters">
  <figcaption class="mt-2">Students can search the Community feed for recommendations from classmates.</figcaption>
</figure>

## What I learned

Before taking ICS 314, most of my programming experience involved smaller assignments where I was responsible for writing and understanding my own code. Working on Fuel for Thought gave me a better understanding of what it takes to develop a larger software application alongside other developers.

One of the biggest lessons I learned was the importance of communication and organization. Since multiple people were working on different features simultaneously, changes made by one person could affect another person's work. Using GitHub issues, branches, and pull requests helped us keep track of our progress and manage those changes.

I also gained a better understanding of how front-end and back-end development work together. Something as simple as saving a community post requires several processes to happen behind the scenes. The application needs to identify the user, store the correct information in the database, and retrieve that information when the user returns. Developing these features helped me appreciate how much work goes into functionality that users often take for granted.

Another important lesson was learning how to approach development from the user's perspective. While a feature might work correctly from a programming standpoint, it still needs to be intuitive and easy to navigate. This encouraged me to pay closer attention to layout, consistency, accessibility, and the overall user experience.

Overall, Fuel for Thought gave me valuable experience working through the software development process, from brainstorming and designing mockups to implementing features, testing, and deploying a functional application. It also gave me more confidence in my ability to contribute to a team and develop software that addresses real-world problems.


[Try Fuel for Thought](https://fuel-for-thought.vercel.app/) · [GitHub organization](https://github.com/fuel-for-thought) · [Source code](https://github.com/fuel-for-thought/fuel-for-thought) · [Project guide](https://github.com/fuel-for-thought/fuel-for-thought.io/blob/main/index.md)
