---
layout: project
type: project
image: img/lost-and-found-square.png
title: "UH Mānoa Lost & Found"
date: 2026-12-12
published: true
labels:
  - Software Engineering
  - Next.js
  - React
  - TypeScript
  - PostgreSQL
summary: "A team-built web app that gives the UH Mānoa community one place to report, search for, and recover lost and found items on campus."
---
<div class="text-center p-4">
  <img width="600px" src="../img/lost-and-found.png" class="img-thumbnail" >
</div>

## Overview

If you lose something at UH Mānoa right now, it's kind of hard to get it back. Lost items get reported through different offices, social media pages, and group chats, so you never really know where to look. UH Mānoa Lost & Found is a web app that puts everything in one place. Users can post lost or found items with a photo, description, category, and location, then search and filter through the posts to find their item and contact the person who posted it.

This was our final project for ICS 314. I built it with Riki Sanehira, Sammie Lin, and Jeremy Molina using Next.js, React, TypeScript, Bootstrap 5, Prisma, and PostgreSQL, and we deployed it on Vercel. We split the work into three milestones using Issue Driven Project Management, so every task was its own GitHub issue, worked on in its own branch, and merged into main through a pull request.

## My Contributions

For the first milestone, I was responsible for the Report Item page, where users submit a lost or found item, and the Item Details page, which shows all the information about a single post. At first, the Item Details page just read from sample data, so in the next milestone I connected it to the database so it showed real posts.

After that, I added a Contact Finder button that shows the poster's email, made the Report page save the photos users upload, and added a campus map so users can pick where they lost or found an item. Toward the end, I added realistic sample items with photos, updated the home page for the final milestone, got feedback on the app from people outside of ICS 314, and worked on the User Guide and Developer Guide on our project home page.

## What I Learned

This was my first time building a full web app with a team, and the biggest thing I learned was how much coordination it takes. Early on, we made team rules, like only editing our own page files, asking in the group chat before touching shared files like the navbar or global styles, never working directly on main, and merging main into our branch before making a pull request. Looking back, these rules are a big reason we didn't overwrite each other's work. Breaking everything into small issues also helped, because it was easy to see what was left and we could merge small changes often instead of all at once at the end.

On the technical side, I learned how a Next.js page gets its data from a PostgreSQL database through Prisma, how to handle file uploads, and how to use ESLint to keep my code clean before pushing. Switching the Item Details page from sample data to real database data was when it really clicked for me how the front end, back end, and database all work together. I also used AI tools to help build my pages and run Git commands, which saved a lot of time, but I still had to review everything carefully since AI doesn't always know how the rest of the team's code fits together.

Source: [Project home page](https://uhm-laf.github.io/) · [GitHub organization](https://github.com/uhm-laf) · [Application repository](https://github.com/uhm-laf/lost-and-found) · [Live app](https://lost-and-found-eight-flax.vercel.app/browse)
