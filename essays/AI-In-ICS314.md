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
The Jamba Juice experiences gave me a concrete way to think about TypeScript classes. The part I found most interesting was how ordering a medium drink would change the inventory. Following one order from the selected size to the ingredients makes the roles of the different classes easier to see. The explanation still has to match the quantities and rules in the assignment, so I would trace a sample order myself before trusting it. I thought I had a firm grasp on how to solve the problem, bit used AI to confirm my thinking.

### 2. Practice Quizzes
The Green Jobs exercise is a good example of what I’d want from AI during practice. I’d use ChatGPT for a hint about which array method could keep certain records under the quiz’s restrictions. A hint would get me moving while leaving me to write and test the condition. Seeing the full function early would make it harder to tell whether I could solve a similar problem from scratch. However, if I could go back and do it again, I would abstain from using AI, because I think letting myself struggle to the absolute limit before asking for help, woudld've been best for my education.

### 3. Quizzes
One quiz topic I brought to ChatGPT was the CO₂ dataset and the 350 ppm threshold. Talking through the threshold helped me focus on which records should count before working out the code. A suggested condition can still get the boundary wrong, so I would check values below, at, and above 350 against the wording of the question. Once again, I used ChatGpt to Assist me during quizzes, because I felt under pressure due to the time limit. If I quickly faced a problem I didn't know how to do I would resort to asking AI. This goes back to not struggling enough in the practice quizzes.

### 4. Essays
I frequently used AI in my essays for help in grammar, sentence structures, and making an outline. An example is in my coding standards essay, “More Than Just Making Code Look Nice,” I used ChatGPT to develop a reflection about ESLint. AI helped me turn a broad topic into an argument about how teammates read and review code. The original examples and sentences AI generated sounded like something anyone in the class could have written. I had to decide which examples reflect my own experience and revise the wording so it sounds like my voice.

### 5. Final Project
For Fuel for Thought, I used ChatGPT to explore how developers could collect restaurant data automatically and how much work that would take. The conversation helped me think about the difference between what our app needed for a class milestone and what a live service would need to keep information current. A possible data source is only useful if it actually has the details users care about, such as prices or nutrition, and allows the app to use them. ChatGPT gave me ways to investigate that problem. The conversation itself didn’t establish that any particular source would work for our project, but it did give me a few tips on how to approach that problem.

### 6. Learning a Concept / Tutorial
I would say this was the biggest thing I used AI for. ChatGpt was able to simplify a lot of concepts and systems for me to understand. Rather than spending a lot of time researching on google, reading through forums, or watching videos, AI was able to compact and explain concepts to me in a simple and timely manner. I think during some tutorials, I was a little hesitant on what I was reading and asked AI to explain it to me like I was a 5 year old. By using simple metaphors, I was able to get a form grasp on the core concept. 

### 7. Answering a Question in Class or in Discord
I wasn't very active in the class discord nor did I really answer questions in class. So my use of AI for this field isn't really applicable. However, if I were to answer questions in the discord, I wouldn't really use to answer other people's questions. Everyone has access to AI and are able to look it up themselves, I would want to answer their questions as a relatable peer that its the same situation as them, that has almost nearly the same experience to give a more genuine answer.

### 8. Asking or Answering a Smart-Question
A smart-question gives someone enough context to help, including the expected result, the actual result, and what I’ve already tried. When I was figuring out how our project site used its Markdown files, I used ChatGPT to understand how the project homepage, index.md, and the README were connected. Including the page I was looking at and the file I’d edited would make the question easier to answer. AI can help organize those details, although I’m the one who has to check that they’re accurate.

### 9. Coding Example
The Green Jobs exercise made me think about when a small coding example is helpful. Since the exercise restricted the use of for loops and if statements, I had to find another way to select the records I wanted. A short TypeScript example with three objects would let me predict the result before running it. I could see how filter() keeps an object when the condition returns true and leaves it out when the condition returns false.

That kind of AI-generated example would give me a manageable way to learn the method before working with the larger dataset. I would still need to inspect the real records because the example might assume a different property name or data type. 

### 10. Explaining Code
Project Euler One is a good example of how ChatGPT helped me understand a particular decision in my code. The part worth tracing is what happens when a number is divisible by both 3 and 5. With 15, I can see how two separate checks that each add the number to the total would add it twice. A single condition using || lets the program add 15 once because it only needs to know whether at least one of the two conditions is true.

I find that kind of explanation easier to follow because I can check each step by hand. A walkthrough of the entire program would take longer when my confusion is about one condition. 

### 11. Writing Code
For the Blackjack exercise, I usde ChatGPT to draft the part of the program that scores a hand. The tricky part is that the value of an ace depends on the other cards. A draft could save me time getting started, but I would still need to check those cases and make sure the function fits how the rest of the program represents cards. I’d want to understand where the code adjusts the ace values so that if a test fails, I can trace the calculation myself and fix it.

### 12. Documenting Code
I used ChatGPT to help draft README sections for Fuel for Thought. Our group had ideas about finding meals based on budget, diet, fitness goals, and distance from campus. AI helped me turn that list into an explanation of what a UH Manoa student might actually use the app for. For example, a student deciding where to eat between classes might want to know what’s affordable and close enough to walk to. That example made the project’s purpose easier to understand. I still had to check the wording against the mockups and what our team had built. A sentence about comparing nutrition or distance can make that feature sound ready to use even if it only appears in a mockup.

### 13. Quality Assurance
Working with ESLint made me think about what I would need to verify after accepting an AI suggestion. For example, if ChatGPT suggested replacing a loop with an array method, I could run ESLint again to check whether the change addressed the original warning. Then I could run both versions with the same inputs to see whether they produced the same results. An empty array and an array where nothing matches are two cases I could check alongside a typical input.

AI could help me understand the warning and think of cases I might miss. The extra work is checking whether the proposed fix changed more than it needed to. If the original issue is small, a large rewrite creates more code to review and more chances to change how the program behaves. That’s why I’d try the smallest fix I can explain and verify it against the behavior I expect.

### 14. Other Uses in ICS 314
Other uses of AI in ICS 314 included divide milestones into three to-do lists for our three team members. Seeing the requirements written out that way made it easier to spot tasks that depended on one another, such as a page that needs data another teammate is responsible for. And just in general organizing my thoughts for different projects or tasks.

## III. Impact on Learning and Understanding
ChatGPT helped most when I could ask a follow-up that narrowed the problem. In TypeScript, a question about functional programming can lead to a long explanation. Asking what a specific array method returns for three sample records gives me something I can check immediately. I can then change one record and predict whether the output will change. That would be a better measure of my understanding than recognizing a working solution when I see it.

The tradeoff is that an answer can arrive before I’ve spent enough time on the problem to see where I’m stuck. If I let AI choose the method, write the condition, and explain the result all at once, I lose track of which part I could do on my own. I get more out of the conversation when I bring one thing I’ve tried and one thing I still don’t understand.

## IV. Practical Applications
During my internship, I worked on a React Native competition tracker. Thinking back to the app’s offline behavior gives me a concrete example of where AI could help outside class. I could describe a scenario in which someone enters a score while disconnected and ask for cases to test when the phone reconnects. AI might suggest checking what happens if the app closes before the score uploads or if the upload is retried. Those are useful scenarios to think through before testing.

The app itself would still have to settle the question. I’d need to check what was stored on the device and what eventually reached the backend. On a project like that, I’d judge the value of AI by whether it helped me find a case I hadn’t considered and verify it more efficiently.

## V. Challenges and Opportunities
The biggest challenge is that a confident answer can leave out a detail that matters. A code sample can assume a different library version. A project plan can assign two people work that depends on the same unfinished feature. Giving AI the relevant requirements and a small example helps, but checking the response takes time too. A short answer that needs several rounds of correction can take longer than reading the assignment or trying a small example myself.

One way to teach that judgment would be to give students a plausible AI-generated solution with a subtle error and ask them to design a test that exposes it. The exercise would make verification part of the assignment and give students practice explaining the evidence behind a fix.

## VI. Comparative Analysis
Lectures and course examples give me a shared starting point with the instructor and other students. Practice quizzes show whether I can recall the steps when I’m working under time pressure. ChatGPT is more interactive when I’m stuck on one line because I can ask it to slow down, change the example, or explain a term. That immediate feedback keeps me engaged when I might otherwise spend a long time looking at the same error.

I remember more when I have to retrieve the idea myself. My ideal workflow would be to try a practice problem, ask for a hint when I can name the part I’m stuck on, and then solve a similar problem later from a blank file. That last attempt would show me whether I could carry the skill into another assignment.

## VII. Future Considerations
I expect AI tools to get better at using the context of an entire repository. That could make their suggestions more relevant to a team’s code and conventions. It also makes review more important because a change can touch several files and the reason for each edit may be hard to see at a glance.

Future software engineering courses could ask students to explain a change they accepted from AI, a suggestion they rejected, and the evidence behind both decisions. That would let students practice with tools they may use at work while still showing their own reasoning.

## VIII. Conclusion
ChatGPT helped me get started on essays, think through code, and ask better questions about what Fuel for Thought would need as a real service. The moments that taught me the most were the ones where I took the answer back to the problem and checked it myself. I’d recommend that future courses combine AI-assisted work with short independent attempts and ask students to show how they verified one suggestion. When I come back to a program a week later, I want to be able to open the file, explain why it works, and know where to look when it doesn’t.
