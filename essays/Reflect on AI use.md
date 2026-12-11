---
layout: essay
type: essay
title: "Learning With AI in the Room"
date: 2026-12-10
published: true
labels:
  - Artificial Intelligence
  - Software Engineering
  - ChatGPT
  - Claude
---

## I. Introduction

When I started college, AI tools were just becoming something everyone used. Now it feels like almost every student has ChatGPT open in another tab while doing homework. In software engineering, this matters even more, because AI can write, explain, and fix code, which are the exact skills a class like ICS 314 is trying to teach. That makes AI both really helpful and kind of a problem, depending on how you use it.

This semester, the two AI tools I used were ChatGPT and Claude. Looking back at my experience logs, I used ChatGPT for almost everything in the first half of the semester, from the TypeScript experiences to the HTML, CSS, and Bootstrap ones. Starting around the Island Snow React experience (E40), I switched to Claude, and I kept using it for the Next.js experiences, my essays, and the final project. In this essay, I want to be honest about how I actually used AI in ICS 314, what helped, what didn't, and what I think it did to my learning. The prompts included throughout this essay are paraphrased examples of what I asked.

## II. Personal Experience with AI

### 1. Experience Quizzes

I used AI on almost every experience this semester, and I started tracking it in my logs as "AI Prompt/Verification Time." For E18, I used ChatGPT to help me understand how to use `reduce()` and `filter()` and to check that my output matched the expected results. A prompt I used was something like, "How do I use reduce and filter in TypeScript to get the total from a list of objects?" My first attempt took 18 minutes and had errors because my test data wasn't set up correctly, but after fixing it, my second attempt took 11 minutes.

In E19 and E20, I used ChatGPT to help with functional programming on the UH campus data, asking things like, "How do I use functional programming to calculate the total degrees for each campus and find the highest one?" I verified my answers in the TypeScript Playground by checking that `maxDegrees()` returned 3042. AI helped me get through these faster, but the cost was that I didn't always fully understand the functional methods until I had done a few attempts.

### 2. Practice Quizzes

For the practice quizzes in E34a, we had to recreate Bootstrap navbars, like the Boardroom navbar and the two-row Morning Brew navbar. I used ChatGPT to help me understand the Bootstrap navbar structure, with prompts like, "How do I make a two-row Bootstrap navbar with a logo on top and menu items centered underneath?"

I then checked my work in Live Preview to make sure the background color, logos, icons, and spacing matched the example. Both practice quizzes took a few minutes longer than I estimated. AI helped me figure out the structure, but I think the practice quizzes would have helped me more if I had tried them without AI first, since that is the point of practicing.

### 3. Quizzes

For quizzes, I also used AI, mostly to check syntax or get unstuck on a step I couldn't remember. One example was the Murphy's Bar and Grill React pair-programming quiz, where we had to recreate our previous Bootstrap website using React. I asked ChatGPT for help setting up the Next.js project and separating the website into React components. My questions were along the lines of, "How do I convert the Murphy's Bar and Grill Bootstrap website into separate React components?"

AI helped me understand how to organize the components and get the website running. However, I also realized that relying on AI under time pressure doesn't necessarily build the skill. If I already knew the answer, I would have been faster without it. Looking back, I think I should have used AI more when practicing and less during the actual quizzes.

### 4. Essays

I used AI on most of my essays this semester. For my Coding Standards and UI Frameworks essays, I used ChatGPT to help write and organize a draft, fix grammar, and explain some of the pros and cons of tools like ESLint and Bootstrap. For my Design Patterns essay, I used Claude to help draft it from my own project experience and to match the writing style of my earlier essays.

A prompt I used was something like, "Help me write a technical essay on design patterns using my final project as an example, in the same style as my other essays." AI helped a lot with organizing my ideas and getting started, which is usually the hardest part for me. The cost is that the first drafts didn't always sound like me, so I had to go back and change the wording and add my own experience. I also made sure to include a "Use of AI" section in each essay.

### 5. Final Project

For our final project, UH Mānoa Lost & Found, I used Claude a lot. I was responsible for the Report Item page and the Item Details page, and I used AI to help build the pages, run Git commands in the terminal, create branches, and merge main into my branch before making pull requests.

A prompt I used was something like, "Create the Report Item page at src/app/report/page.tsx with a Bootstrap form for item name, category, location, date, and description, and keep the page title 'Report a Lost or Found Item' because the tests check it."

I also gave Claude our team rules, like only editing my own page files and running `npm run lint` before pushing, so it wouldn't mess up anyone else's work. This saved a lot of time and helped me avoid Git mistakes. The tradeoff is that I had to review everything carefully, because AI doesn't always know how the rest of the team's code fits together.

<img class="img-fluid rounded mx-auto d-block my-3" style="max-width: 500px;" src="../img/lost-and-found.png" alt="UH Mānoa Lost & Found browse page">

*Our final project, UH Mānoa Lost & Found, which I built parts of with help from Claude.*

### 6. Learning a Concept / Tutorial

AI was really helpful for learning new concepts, especially classes in TypeScript. In E13, I used ChatGPT to compare my code to the requirements and make sure I was using the Drink and Order classes correctly. In E14, the Inventory class was new to me, so I asked something like, "Explain how an Inventory class and a Store class should work together so the ingredients go down when an order is made."

My first attempt took 33 minutes because I was still learning how it worked, but after I understood it, my third attempt took 20 minutes. Being able to ask follow-up questions helped me understand things faster than rereading the same material. The only problem is that AI sometimes explains things confidently even when they are slightly wrong, so I always tested the code myself in the TypeScript Playground.

### 7. Answering a Question in Class or in Discord

I didn't answer many questions in class or on Discord, and I generally did not use AI to answer other students' questions. Most of my AI use on Discord was to help me word my own questions so they were clearer. For example, I might ask, "Help me rewrite this question so it's clear what I already tried."

This helped me communicate my problems better, but I think answering other students' questions using my own understanding would have been a better way to reinforce what I learned. Looking back, I could have participated more instead of relying mostly on AI whenever I had a question.

### 8. Asking or Answering a Smart-Question

For smart-questions, I used AI to help me phrase my questions so they followed the smart-question format, with a clear title, what I tried, and what error I got. A prompt might be, "Turn this into a smart question: npm install keeps failing when I set up my TypeScript project and I don't know why."

A lot of the time, while AI was helping me write the question, it also answered it, so I never had to post it. That is helpful, but it also means I asked fewer questions to real people and had fewer opportunities to learn from other students.

### 9. Coding Example

I used AI often to get coding examples. Instead of searching through documentation, I would ask something like, "Give me a simple example of using reduce in TypeScript to add up an array of numbers," which is what I ended up using for the functional version in my Sum of Numbers experience (E26).

For the browser history experiences (E30 to E32), I asked for examples like, "Show me how to make a three-column layout with a navigation bar using just HTML and CSS." Short examples like these were one of the most useful ways I used AI, because I could see the idea quickly and then change it for my own code. The downside was that I sometimes relied on these examples instead of reading the documentation and figuring out how the functions worked on my own.

### 10. Explaining Code

When I didn't understand code, I would paste it into AI and ask, "Explain what this code does line by line." One example was my functional Zip List solution in E27. My first attempt was a DNF because I had trouble understanding how to alternate the values from the two lists, and the reduce version with the spread operator (`[...result, item, list2[index]]`) was confusing to me at first, so I asked ChatGPT to explain how the result array was built on each step.

This also happened a lot with the Next.js template code in E46 and E48, where I asked Claude to explain what each folder and file was for, and later with the Prisma code in the final project. This helped me understand unfamiliar code, but sometimes the explanations were more complicated than necessary, and I had to ask additional questions before I fully understood them.

### 11. Writing Code

I used AI a lot for writing code. Early on, I used ChatGPT to help write the TypeScript functions for Sum of Numbers and Zip List. Later, I used Claude for the React experiences. In E40, I used Claude to convert my old Island Snow HTML into React-Bootstrap components, with a prompt like, "Convert this Island Snow HTML and CSS into React-Bootstrap components for a Next.js page."

That task took me only 5 minutes even though I estimated 20. In E46, I used Claude to split my components into separate files and clean up `layout.tsx`. This made me much faster, but I also noticed that if I let AI write too much, I didn't fully understand my own code. The best results came when I wrote part of the code first, like the loop version of Zip List, and used AI to help with the parts I didn't know yet.

### 12. Documenting Code

I used AI a little for documentation, mainly for comments and README text. For example, "Write a short comment explaining what this function does," which is where comments like "Combines two lists using Array functions" in my code came from, or "Help me write the README section describing how to run the project locally."

This was useful because documentation is something I usually skip, and AI made it quick to do. I still had to make sure the comments were actually correct and not just generic.

### 13. Quality Assurance

AI was really helpful for fixing setup problems, ESLint errors, and bugs. In E26, my first attempt was a DNF because I had trouble setting up Node.js, npm, and the project files. I used ChatGPT to troubleshoot the installation, explain Git and GitHub errors, and understand the ESLint errors, with prompts like, "npx eslint sumofnumbers.ts is giving me this error, what does it mean and how do I fix it?"

I verified the fixes by running `npx tsc`, checking the browser console, and running ESLint again before pushing to GitHub. In E30, I used ChatGPT to find duplicate HTML code in my browser history page that was breaking the layout.

Most of the time AI found the problem quickly, and it was good at explaining why each ESLint rule existed instead of just making the warning go away. However, not every suggested fix worked, so I still had to test the changes and sometimes go through multiple attempts before everything worked correctly.

### 14. Other Uses in ICS 314

I also used AI for project setup, which was one of the most time-consuming parts of the class. In E40, I used Claude to walk me through `create-next-app`, and when I forgot to push Task 1, it helped me fix my `.gitignore` and recommit. I used it again to set up the Next.js template and database in E46 and for the template, Bowfolios, and Digits experiences (E48 to E49).

Outside of coding, I used Claude to help with my professional portfolio, like fixing the YAML front matter so my essays showed up on the Essays page, cropping screenshots, and fixing image formatting. A prompt I used was along the lines of, "Why is my essay not showing up on my GitHub portfolio, and is there something wrong with my YAML front matter?"

I also used AI to help me understand assignment instructions before submitting. This saved me time troubleshooting and helped me stay organized, but I still had to verify the changes and compare my work to the original assignment instructions before submitting.

## III. Impact on Learning and Understanding

Overall, I think AI had both a positive and negative impact on my learning. On the positive side, it helped me get past setup problems and confusing concepts that might have made me give up. My logs show that my attempt times almost always went down, like E14 going from 33 minutes to 20, and E18 going from 18 to 11. I think part of that is because AI helped me understand what I was doing wrong after the first attempt.

On the negative side, I noticed that the things I relied on AI for the most were the things I remembered the least. For example, I understand the loop versions of Sum of Numbers and Zip List much better than the functional versions, because I wrote the loops myself. I think AI helped my problem-solving most when I used it to explain things and least when I used it to just give me answers.

## IV. Practical Applications

Outside of ICS 314, I use AI in my other classes and projects. In my operating systems class, I used AI to help me understand the Pintos labs and set up VS Code over SSH to my Ubuntu virtual machine, which saved me a lot of time on setup.

My senior design project is actually about AI security, where I work on benchmarking local language models with AgentDojo, specifically on prompt injection attacks against AI agents. This made me think more carefully about how much I trust AI tools, because I have seen how they can be tricked into doing things they shouldn't.

In real-world software engineering, I think AI is very effective for speeding up repetitive work, setup, explaining unfamiliar code, and debugging, but it still needs a person who understands the system to check its work.

## V. Challenges and Opportunities

One of the biggest challenges I had with AI was knowing when its answers were wrong. Sometimes it would give me code that used an older version of a library or suggest a fix that broke something else. Another challenge was that AI doesn't know the full context of a team project, so it could suggest changes to files my teammates were working on. I also struggled with balancing speed and learning, since it was tempting to let AI do everything when I was busy with other classes.

As for opportunities, I think tracking "AI Prompt/Verification Time" in our experience logs was actually a good idea, because it made me notice how much I was relying on AI. I think software engineering classes could go further by teaching how to write good prompts, how to review AI-generated code, and how to tell when an answer doesn't make sense.

## VI. Comparative Analysis

Traditional teaching, like readings, lectures, and practicing problems by hand, is slower, but I think it helps with knowledge retention. When I struggled through a problem myself, I remembered it much longer. AI-enhanced learning is faster and more engaging, because I could get help right away instead of waiting for office hours or a Discord reply.

For practical skills, I think AI helped me build more working projects than I would have built otherwise, especially with setup-heavy experiences like the Next.js ones, but traditional practice helped me actually understand them. I think the best approach is a mix of both, where students learn the basics without AI and then use it to speed up work they already understand.

## VII. Future Considerations

I think AI will become a normal part of software engineering education, the same way IDEs and tools like ESLint are now. In the future, AI tools will probably become better at understanding entire projects instead of just individual files, which would make them even more useful for team projects.

The challenge will be making sure students still learn the fundamentals and don't become developers who can only work with AI. I think classes will need to change how they test students, maybe focusing more on explaining and reviewing code instead of only writing it. Courses could also teach AI security, since AI agents that can run commands and edit files can be risky if they are not used carefully.

## VIII. Conclusion

Looking back at this semester, AI was a big part of how I worked in ICS 314. It helped me finish experiences, get through difficult setup, understand confusing code, fix ESLint errors, write essays, and build my part of our final project. At the same time, I learned that using AI too much can make it feel like you understand something when you really don't.

For future courses, I would recommend allowing AI but teaching students how to use it responsibly, such as continuing to have students log their AI time, requiring them to explain AI-generated code, encouraging AI for practice and explanations instead of relying on it for graded work, and having assignments where students first try problems on their own.

I think AI is a tool that can make students much better software engineers, but only if they still put in the effort to understand what it gives them.
