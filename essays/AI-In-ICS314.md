---
layout: essay
type: essay
title: "Could I Explain It Without ChatGPT?"
# All dates must be YYYY-MM-DD format!
date: 2026-12-11
published: true
labels:
  - Artificial Intelligence
  - ChatGPT
  - Software Engineering
  - ICS 314
---

I could follow a programming solution while ChatGPT explained it. Opening a blank file the next day was a better test. Could I still choose the right array method, explain a comparison, or spot the input that would break my solution?

I used ChatGPT throughout my software engineering course for practice problems, quizzes, writing, and a team project. Three examples changed how I decide when to ask for help.

## Ask for a hint, then close the chat

In one practice problem, I had to select records from a list of jobs without writing a loop or an `if` statement. I asked for a hint. Learning that `filter` keeps the records that pass a test gave me a starting point. I still had to write the test.

During a timed quiz about carbon dioxide readings, I asked ChatGPT which readings should count at a cutoff of 350 parts per million. The hard part was deciding what to do with exactly 350. A single character changes the answer.

```typescript
const readings = [349, 350, 351];
const above = readings.filter(value => value > 350);
const atLeast = readings.filter(value => value >= 350);
```

The first result contains only 351. The second also includes 350. I can check both by hand. To decide which one belongs in the program, I have to go back to the wording of the problem. The time limit made me quick to ask for help, and that made it harder to tell what I could do independently.

## Pick a case that could prove the answer wrong

In a Project Euler exercise, I needed to add numbers divisible by three or five. I asked ChatGPT to walk through what happens at 15. Two separate checks could each add 15, turning one contribution into 30. That example taught me more than a walkthrough of the whole loop because I could see the mistake on paper.

I tried a similar check when ChatGPT helped me draft a function to score a blackjack hand. Two aces and a nine should give 21. One ace counts as eleven and the other as one. A function that always gives both aces the same value will get that hand wrong.

## Ask where the menu comes from

While building [Fuel for Thought](/projects/fuel-for-thought.html), our team’s meal finder for UH Mānoa students, I asked ChatGPT how a website could collect restaurant menus automatically. I thought I was asking a database question. The conversation left me with questions for anyone supplying the data. How often do prices change? Does each item have nutrition information? Are we allowed to use it?

<img src="/img/larp2.png" class="img-fluid rounded my-3" width="680" alt="Food Truck Row menu and location in Fuel for Thought">

I also used ChatGPT to draft parts of our README and divide a milestone among three teammates. A draft could make a planned feature sound available. A task list could put someone to work on a page before the data it needed existed. Checking those suggestions meant comparing them with the running application and talking to the people doing the work.

## What I’d do differently

I used AI for writing outlines and editing, too. Some early sentences in my [essay about ESLint](/essays/eslint-and-code-review.html) could have come from anyone. Describing the unused variable I kept leaving behind gave me a way to explain why the warning mattered to me.

If I were starting again, I’d try each problem on my own first, ask for a hint once I could name the part that confused me, and come back later to solve a similar problem from scratch. A week after I write a program, I want to be able to open it and explain why it works.

*I used AI to help reorganize and revise this essay.*
