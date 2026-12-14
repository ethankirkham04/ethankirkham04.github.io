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

At UH Mānoa, lost items get reported through a mix of different offices, social media pages, and group chats, which makes it hard for anyone to actually get their stuff back. UH Mānoa Lost & Found is a web application that puts everything in one place. Users can post lost or found items with photos, descriptions, categories, and locations, then browse and filter posts to find a match and contact the person who posted it.

I built this application with a team of four (Riki Sanehira, Sammie Lin, Jeremy Molina, and me) as the final project for ICS 314, Software Engineering. We used Next.js, React, TypeScript, Bootstrap 5, Prisma, and PostgreSQL, and deployed the app on Vercel. We managed the work over three milestones using Issue Driven Project Management, where every task was a GitHub issue worked on in its own branch and merged through a pull request.

## My contributions

For the first milestone, I built the Report Item page, where users submit a lost or found item, and the Item Details page, which shows everything about a single post. In later milestones I connected the Item Details page to the database instead of sample data, added a Contact Finder button that shows the poster's email, saved the photos users upload on the Report page, and added a campus map so users can pick the location where an item was lost or found. I also added realistic sample items with photos, updated the home page for the final milestone, collected feedback on the app from people outside the class, and worked on the User Guide and Developer Guide on our project home page.

## What I learned

This was my first time building a full-stack web application with a team, and the biggest lesson was how much coordination it takes. Working in separate branches, merging main into my branch before opening a pull request, and agreeing on rules like who is allowed to edit shared files such as the navbar or global styles kept us from overwriting each other's work. Breaking the project into small issues also made it easier to see what was left and to merge small and often instead of all at once at the end.

On the technical side, I learned how a Next.js page gets its data from a PostgreSQL database through Prisma, how to handle file uploads, and how to keep code clean with ESLint before pushing. Moving the Item Details page from hard-coded sample data to real database records showed me how the front end, back end, and database all fit together in a real application.

Source: [Project home page](https://uhm-laf.github.io/) · [GitHub organization](https://github.com/uhm-laf) · [Application repository](https://github.com/uhm-laf/lost-and-found) · [Live app](https://lost-and-found-eight-flax.vercel.app/browse)
