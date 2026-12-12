---
layout: essay
type: essay
title: "Could I explain it without Chatgpt?"
# All dates must be YYYY-MM-DD format!
date: 2026-12-11
published: true
labels:
  - Artificial Intelligence
  - Chatgpt
  - Software Engineering
  - ICS 314
---

## I. Introduction
During the development of my website, "Fuel for Thought", the final project for ICS 314, I asked ChatGPT how a real website typically gets restaurant data without someone entering every menu by hand. I started with what sounded like a database question, but turned into a question about where the information would come from, how often it would change, and what our team could realistically build. That conversation reflected the part of AI I found most useful this semester. A quick simple question could take me from knowing what I wanted to understanding what I would have to do to get there.

In education, a tool like ChatGPT gives students a place to ask questions as they come up. In software engineering, it can also produce code, meaning it can do the same work a student is trying to learn. ChatGPT is the main tool that I utilized during ICS 314. I used it to talk through programming problems, organize writing, and explore decisions about our team project.

## II. Personal Experience with AI
### 1. Experience Quizzes
“If someone orders a medium drink, how should the Drink, Order, Store, and Inventory classes work together so the right amounts are deducted?”

For the Jamba Juice experiences, I used ChatGPT to check how I thought the TypeScript classes should work together. I focused on what happens to the inventory when someone orders a medium drink. Following one order from the selected size to the ingredients helped me see which class was responsible for each step. I already had an idea of how to solve it, so the value was in checking my reasoning. The assignment’s quantities and rules still mattered more than whatever example ChatGPT came up with.

### 2. Practice Quizzes
“What array method can I use to keep certain Green Jobs records if I can’t use a for loop or an if statement? Give me a hint before showing a full solution.”

For practice quizzes like Green Jobs, I used ChatGPT to get unstuck when I couldn’t see which array method fit the restrictions. A hint about how to keep certain records gave me somewhere to start while leaving me to work out the condition. Looking back, I would have given myself more time to work through it first. Getting unstuck quickly felt good at the time, but it also made it harder to tell how much I’d remember on a timed quiz.

### 3. Quizzes
“How do I use 350 ppm as the cutoff when checking the CO₂ records? How do I tell whether to include a reading of exactly 350?”

On a quiz involving CO₂ data, I used ChatGPT to think through which records should count around the 350 ppm cutoff. It helped me focus on the comparison before writing the code. The tricky case was the value right at 350, since one character in the comparison could change whether it counted. The time limit made me quicker to turn to AI whenever I got stuck. That’s where I felt the cost of asking for help so early in practice.

### 4. Essays
“Help me outline a reflection about what ESLint taught me about coding standards and how those standards make code easier for teammates to review.”

I used ChatGPT for outlines, grammar, and sentence structure. In my coding standards essay, “More Than Just Making Code Look Nice,” it helped me turn a broad topic about ESLint into a point about how teammates read and review code. Some of the early sentences could have come from anyone in the class. I had to go back, choose examples that matched my experience, and put the ideas in words I would actually use.

### 5. Final Project
“How would a real website automatically get restaurant data without developers typing everything in? How difficult would that be for a project like ours?”

For Fuel for Thought, ChatGPT helped me explore what it would take to collect restaurant information automatically. I started thinking about what our app would need after launch, like keeping prices up to date and finding a source that actually includes nutrition information. That made it easier to distinguish what we could build for the milestone from what a live service would need. I still would have had to check what data a provider offered and whether we could use it before building around it.

<img src="/img/larp2.png"
     alt="Smart Stack Overflow Question"
     width="300"
     style="float: left; margin-right: 20px; margin-bottom: 10px;">

<img src="/img/larp.png"
     alt="Smart Stack Overflow Question"
     width="300"
     style="float: left; margin-right: 20px; margin-bottom: 10px;">

<div style="clear: both;"></div>

### 6. Learning a Concept / Tutorial
“Explain how filter() works in plain language using a short TypeScript example. Show what gets returned after the condition is checked.”

Learning concepts was probably my biggest use of AI. Functional programming is one example. When a tutorial felt too abstract, I used ChatGPT to break down what methods like filter() do with an example I could follow. It was easier to see what came back from the method when I could look at a few records at a time. That saved me some time searching through forums and videos. The simplified explanation helped me get started, but I still had to apply it to the assignment’s data to see whether I really understood it.

### 7. Answering a Question in Class or in Discord
I wasn’t very active in the class Discord and rarely answered questions in class, so I didn’t use AI for this. If I did answer someone, I’d want to tell them what I actually tried as a student working through the same assignment. That would give them more context about why a fix worked for me and when it might apply to their setup.

### 8. Asking or Answering a Smart-Question
“I’m trying to figure out which Markdown file controls what people see on our GitHub Pages site. How do index.md and README.md relate to the project homepage?”

A smart-question gives someone enough information to help, including what I expected, what happened, and what I already tried. When I was confused about how the homepage, index.md, and the README fit together on our project site, I used ChatGPT to work through it privately. That experience showed me what I’d need to include in a question for someone else, such as which file I edited and which page I expected to change. AI helped me organize those details. I still had to check them against the site.

### 9. Coding Example
One small coding example came out of my Project Euler One question. The request was essentially, “Show me what happens with 15 when the code checks whether it’s divisible by 3 or 5.” A minimal TypeScript example of the condition is n % 3 === 0 || n % 5 === 0. I could try 15 and see that both divisibility checks were true, and then try 7 and see that neither was true.

The example was useful because I could check it by hand before putting the condition back into the larger program. It only showed which values qualified. I still had to check the loop’s range and where the addition happened. A correct condition can still be part of an incorrect solution.

### 10. Explaining Code
“Walk me through what happens when Project Euler One reaches 15. Would checking divisibility by 3 and 5 separately add it twice?”

For Project Euler One, ChatGPT helped me work through what happens when a number is divisible by both 3 and 5. Tracing the number 15 made it clear why two separate checks that each add to the total would count it twice. That short explanation was enough because I could verify it by hand. A walkthrough of the whole program would have buried the one detail I was trying to understand.

### 11. Writing Code
“Help me write the function that scores a Blackjack hand. How should the function handle an ace when counting it as 11 takes the hand over 21?”

For Blackjack, I used ChatGPT to draft the function that scores a hand. The tricky part was deciding when an ace should count as one. A hand with two aces and a nine is a good case for checking the logic because one ace can count as 11 and the other as one for a total of 21. The draft gave me a place to start. I still needed to make sure it fit the way my program represented cards and understand where the ace values changed so I could trace the result if something went wrong.

### 12. Documenting Code
“Help me write the Fuel for Thought README using our project goals and mockups. Explain how a UH Mānoa student could use the app to find meals.”

I used ChatGPT to help draft parts of the Fuel for Thought README. We had a list of features about budget, diet, fitness, and distance, and AI helped me explain why a student might use them. Someone deciding where to eat between classes, for example, might care most about finding something cheap within walking distance. I still had to compare the wording with our mockups and our progress. A sentence about comparing prices or nutrition can make a planned feature sound like it’s already available.

### 13. Quality Assurance
I used ChatGPT as a second check on my logic in Project Euler One. The divisibility example gave me a case I could use to review the code: 15 should contribute 15 to the total exactly once. That check was useful because it targeted a mistake that could leave the program running while producing the wrong sum. The tradeoff is that checking one number only tells me about that one case.

Working with ESLint gave me a way to think about how I’d check an AI-generated fix. If ChatGPT suggested rewriting a loop as an array method, I’d run ESLint again to see whether the original warning was gone. I’d also compare the output for a normal input, an empty array, and an array where nothing matches. Those checks answer different questions about the change. My example here is hypothetical. An example of what I would ask is, “What does this ESLint warning mean, and what is the smallest change that fixes it without changing the result?” The lint output would tell me which rule was flagged. I’d still need to verify the behavior myself.

### 14. Other Uses in ICS 314
“Break these milestone requirements into three to-do lists, one for each person on our team.”

I also used ChatGPT to help divide a milestone into three to-do lists for our three team members. Seeing the work laid out made it easier to spot dependencies, like a page that needed data another teammate was responsible for. We still had to decide which tasks should come first and whether the workload made sense for each person. The lists gave us a starting point for that conversation.

## III. Impact on Learning and Understanding
ChatGPT helped most when I narrowed the problem down enough to ask about one thing. With an array method, I could follow a small example, change one record, and try to predict whether the output would change. That gave me a way to see if I could use the idea again on my own.

When I had AI choose the method and explain the whole answer at once, it was easier to feel like I understood because I could follow along. Starting from a blank file felt different. By the end of the class, I got more out of ChatGPT when I came to it with something I had tried and one part I still couldn’t explain.

## IV. Practical Applications
My internship on a React Native competition tracker gave me an example of where AI could help outside class. Thinking back to the app’s offline behavior, I could use it to brainstorm what to test when a staff member enters a score and the connection drops. Two cases worth checking are the app closing before it reconnects and an upload being retried. I’m looking at that as a possible use of AI for the project.

One actual use outside ICS 314 was getting help working through a probability homework problem. Asking for the steps helped me see where the calculation came from, and I could verify the result by doing the calculation again. On a software project, I’d use the same habit of asking for a way to check the work. The useful part would be getting ideas for cases I might overlook. I’d still need to test the app and check what was saved on the phone and what reached the backend. That’s where I’d find out if the app behaved the way staff needed it to.

## V. Challenges and Opportunities
The biggest challenge was that a confident answer could leave out an important detail. A code sample might assume a different library version, and a milestone plan might overlook that one person’s task has to be finished before someone else can start. The time I saved getting an answer was sometimes time I spent checking it afterward.

One exercise I think would help is giving students AI-generated code with a subtle error and having them write a test that exposes it. They’d have to decide what behavior to expect and explain what the test proved.

## VI. Comparative Analysis
Lectures and course examples gave me a starting point I could discuss with classmates. ChatGPT was useful when I got stuck on a specific line and wanted another example right away. That kept me engaged when I might have spent a long time staring at the same error. The timed quizzes made it clear that I remembered more when I’d had to work through the idea myself.

If I took the class again, I’d try the practice problem on my own, get a hint once I could name where I was stuck, and come back later to solve a similar problem from scratch. That last step would tell me whether I could carry the skill into another assignment.

## VII. Future Considerations
I expect AI tools to get better at using the context of a whole repository, which could make their suggestions fit a team’s code more closely. It also means there’s more to review when a suggestion changes several files. I think future courses could ask students to show an AI suggestion they accepted and one they rejected, then explain what evidence went into each decision.

## VIII. Conclusion
ChatGPT helped me think through code, get started on essays, and see what Fuel for Thought would need as a real service. I learned the most when I took its answer back to the problem and checked it myself. I’d keep AI available in future courses and pair it with short independent attempts and a chance to explain how a suggestion was verified. A week after I write a program, I want to be able to open it and figure out why it works or where to look when it doesn’t.
