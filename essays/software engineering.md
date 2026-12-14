---
layout: essay
type: essay
title: "More Than Just Websites"
date: 2026-12-14
published: true
labels:
  - Software Engineering
  - Agile Project Management
  - Configuration Management
  - Coding Standards
---

## I. Introduction

When I started ICS 314, I thought it was going to be a web development class. And on the surface, it kind of was. We spent most of the semester working with HTML, Bootstrap, React, and Next.js, and our final project, UH Mānoa Lost & Found, was a full web application. But looking back, the websites were mostly the thing we practiced on. The bigger ideas behind the class were about how to build software in a way that is organized, consistent, and works with other people.

As a computer engineering student, most of my other work isn't web development at all. I've worked on drone hardware with UH Drone Technologies, written C code for an operating system in my Pintos labs, programmed an Arduino in CircuitPython, and worked on a team medical device proposal in ECE 480. In this essay, I want to look at three topics from ICS 314, Agile Project Management, Configuration Management, and Coding Standards, and explain why I think they apply to all of those projects too, not just websites.

## II. Agile Project Management and Issue Driven Project Management

Agile Project Management is a way of running a project where you build things in small pieces and check your progress often, instead of planning everything up front and hoping it works at the end. The idea is that requirements change, mistakes happen, and it is easier to fix things when you find them early. In ICS 314, we used a specific version of this called Issue Driven Project Management (IDPM). In IDPM, every piece of work becomes an "issue," which is basically a small task written down on GitHub. Each issue is assigned to someone, worked on in its own branch, and closed when it's done. The project is split into milestones, which are checkpoints where a working version of the project is due.

For our final project, my first issues were building the Report Item page and the Item Details page. Later issues were things like connecting the Item Details page to the database and adding a Contact Finder button. Because every task was small and written down, it was easy to see who was working on what and what was left before each milestone. Before this class, I usually just started working and kept the plan in my head, which works fine alone but falls apart quickly on a team.

I think IDPM would work just as well for a hardware project. When I was on the UHDT hardware subsystem, there were a lot of tasks happening at the same time, like checking requirements for flight time and payload, assembling parts, and testing. Each of those could have been an issue with an owner, and the competition deadlines could have been milestones. Even for my ECE 480 project, the Ankle Band Stress Sensor, tasks like picking sensors, writing the proposal sections, and building the budget could be issues on a board so the whole team could see where things stood. The tool doesn't have to be GitHub. The important part is breaking the work into small tasks that are written down, assigned, and checked often.

## III. Configuration Management

Configuration Management is the process of keeping track of changes to a project over time, so you always know what changed, who changed it, and how to go back if something breaks. In software, this is usually done with version control, and the tool we used in ICS 314 was Git. Git saves "commits," which are snapshots of the project at a point in time. It also lets you make "branches," which are separate copies of the project where you can work on something without affecting the main version. When the work is done, you "merge" the branch back into the main version.

On our final project, configuration management was what kept four people from overwriting each other's work. Our team had rules like never working directly on main, merging main into my branch before opening a pull request, and asking in the group chat before touching shared files like the navbar. I didn't fully understand why these rules mattered until I saw how quickly things could break when two people changed the same file.

I think configuration management matters even more outside of web development. In my Pintos labs, I'm writing C code for an operating system, where one small change in the thread or memory code can break things that were working before. Having commits to go back to makes that a lot less stressful. The same goes for my Arduino labs, where I kept changing the same CircuitPython code for each new sensor or motor. Configuration management isn't only for code either. For a hardware project like the drone, keeping track of which version of a design or wiring diagram is the current one is the same idea. If you can't tell what changed between the version that worked and the version that doesn't, you end up guessing.

## IV. Coding Standards

Coding Standards are a set of rules for how code should be written and formatted, like how to name variables, how to indent, and what patterns to avoid. The point isn't to make code look pretty. It's to make code easier to read, easier to review, and less likely to have bugs. In ICS 314, we used ESLint, which is a tool that automatically checks your code against a set of rules and shows you warnings when you break them. At first, ESLint felt annoying, because it would flag things in code that already worked. But over time, I realized that a lot of the warnings were catching real problems, like unused variables or code that would behave differently than I expected.

On our team, running `npm run lint` before pushing was one of our rules. Since everyone's code followed the same standards, it was much easier for me to read my teammates' pages and for them to read mine.

Outside of web development, I think coding standards might be even more important. In C, which is what I use in Pintos, the language lets you get away with a lot, and small mistakes with pointers or memory can cause bugs that are really hard to track down. Following a consistent style and using tools that check for problems helps catch those mistakes earlier. Embedded code, like what I wrote for the Arduino, is often short and quick to write, but it's also the kind of code that gets copied from lab to lab and changed over and over. If it isn't written consistently, it becomes hard to tell what any part of it does a few weeks later.

## V. Conclusion

Looking back, I think the most useful things I learned in ICS 314 weren't specific to React or Next.js. Those tools will probably change in a few years. What I'll actually keep using is the process: breaking work into small tasks, keeping track of every change, and writing code that other people can read. These ideas helped our final project come together, and I think they would have made my drone, Pintos, and Arduino work easier if I had been using them from the start.

As a computer engineering student, I expect a lot of my future work to involve both hardware and software, usually on a team. I think Agile, configuration management, and coding standards will matter just as much there as they did in a web application, maybe even more, because mistakes in hardware and low-level code are usually harder to fix.

## Use of AI

I used Claude to help organize and draft this essay from my own experiences in ICS 314 and my other engineering classes, and to match the writing style of my other essays. I reviewed and edited the draft to make sure it reflects my own experience.
