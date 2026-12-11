---
layout: essay
type: essay
title: "Learning With AI in the Room"
# All dates must be YYYY-MM-DD format!
date: 2026-12-10
published: true
labels:
  - Software Engineering
  - AI
  - ICS 314
---

<img class="img-fluid rounded mx-auto d-block mb-4" style="max-width: 600px;" src="../img/lost-and-found.png" alt="UH Mānoa Lost & Found browse page">

## I. Introduction

When I started college, AI tools were just becoming something everyone used. Now it feels like almost every student has ChatGPT open in another tab while doing homework. In software engineering, this matters even more, because AI can write, explain, and fix code, which are the exact skills a class like ICS 314 is trying to teach. That makes AI both really helpful and kind of a problem, depending on how you use it. This semester, the two AI tools I used were **ChatGPT** and **Claude**. Looking back at my experience logs, I used ChatGPT for almost everything in the first half of the semester, from the TypeScript experiences to the HTML, CSS, and Bootstrap ones. Starting around the Island Snow React experience (E40), I switched to Claude, and I kept using it for the Next.js experiences, my essays, and the final project. In this essay, I want to be honest about how I actually used AI in ICS 314, what helped, what didn't, and what I think it did to my learning.

## II. Personal Experience with AI

### 1. Experience Quizzes

I used AI on almost every experience this semester, and I started tracking it in my logs as "AI Prompt/Verification Time." For E18, I used ChatGPT to help me understand how to use `reduce()` and `filter()` and to check that my output matched the expected results. A prompt I used was something like, *"How do I use reduce and filter in TypeScript to get the total from a list of objects?"* My first attempt took 18 minutes and had errors because my test data wasn't set up correctly, but after fixing it, my second attempt took 11 minutes. In E19 and E20, I used ChatGPT to help with functional programming on the UH campus data, asking things like, *"How do I use functional programming to calculate the total degrees for each campus and find the highest one?"* I verified my answers in the TypeScript Playground by checking that `maxDegrees()` returned 3042. AI helped me get through these faster, but the cost was that I didn't always fully understand the functional methods until I had done a few attempts.

### 2. Practice Quizzes

For the practice quizzes in E34a, we had to recreate Bootstrap navbars, like the Boardroom navbar and the two-row Morning Brew navbar. I used ChatGPT to help me understand the Bootstrap navbar structure, with prompts like, *"How do I make a two-row Bootstrap navbar with a logo on top and menu items centered underneath?"* I then checked my work in Live Preview to make sure the background color, logos, icons, and spacing matched the example. Both practice quizzes took a few minutes longer than I estimated. AI helped me figure out the structure, but I think the practice quizzes would have helped me more if I had tried them without AI first, since that is the point of practicing.

### 3. Quizzes

During the quizzes, I also used AI, mostly to check syntax or get unstuck on a step I couldn't remember. A prompt might be something like, *"How do I write a React component that maps over an array and renders a Bootstrap card for each item?"* It helped me finish within the time limit, but it also showed me that relying on AI under time pressure doesn't build the skill. If I already knew the answer, I would have been faster without it. Looking back, I think I should have used AI more when practicing and less during the actual quizzes.

### 4. Essays

I used AI on most of my essays this semester. For my Coding Standards and UI Frameworks essays, I used ChatGPT to help write and organize a draft, fix grammar, and explain some of the pros and cons of tools like ESLint and Bootstrap. For my Design Patterns essay, I used Claude to help draft it from my own project experience and to match the writing style of my earlier essays. A prompt I used was something like, *"Help me write a technical essay on design patterns using my final project as an example, in the same style as my other essays."* AI helped a lot with organizing my ideas and getting started, which is usually the hardest part for me. The cost is that the first drafts didn't always sound like me, so I had to go back and change the wording and add my own experience. I also made sure to include a "Use of AI" section in each essay.

### 5. Final Project

For our final project, **UH Mānoa Lost & Found**, I used Claude a lot. I was responsible for the Report Item page and the Item Details page, and I used AI to help build the pages, run git commands in the terminal, create branches, and merge main into my branch before making pull requests. A prompt I used was something like, *"Create the Report Item page at src/app/report/page.tsx with a Bootstrap form for item name, category, location, date, and description, and keep the page title 'Report a Lost or Found Item' because the tests check it."* I also gave Claude our team rules, like only editing my own page files and running `npm run lint` before pushing, so it wouldn't mess up anyone else's work. This saved a lot of time and helped me avoid git mistakes. The tradeoff is that I had to review everything carefully, because AI doesn't always know how the rest of the team's code fits together.

### 6. Learning a Concept / Tutorial

AI was really helpful for learning new concepts, especially classes in TypeScript. In E13, I used ChatGPT to compare my code to the requirements and make sure I was using the Drink and Order classes correctly. In E14, the Inventory class was new to me, so I asked something like, *"Explain how an Inventory class and a Store class should work together so the ingredients go down when an order is made."* My first attempt took 33 minutes because I was still learning how it worked, but after I understood it, my third attempt took 20 minutes. Being able to ask follow-up questions helped me understand things faster than rereading the same material. The only problem is that AI sometimes explains things confidently even when they are slightly wrong, so I always tested the code myself in the TypeScript Playground.

### 7. Answering a Question in Class or in Discord

I didn't answer many questions in class or on Discord, but when I did post, I sometimes used AI to help me word my message so it was clearer. For example, I might ask, *"Help me rewrite this question so it's clear what I already tried."* This helped me post better questions, but I think I could have participated more by answering other students' questions myself, which would have helped me learn too.

### 8. Asking or Answering a Smart-Question

For smart-questions, I used AI to help me phrase my questions so they followed the smart-question format, with a clear title, what I tried, and what error I got. A prompt might be, *"Turn this into a smart question: npm install keeps failing when I set up my
