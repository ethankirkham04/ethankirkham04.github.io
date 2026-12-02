---
layout: essay
type: essay
title: "Patterns Worth Repeating"
# All dates must be YYYY-MM-DD format!
date: 2026-11-30
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Next.js
---

<img class="img-fluid rounded mx-auto d-block mb-4" style="max-width: 600px;" src="../img/lost-and-found.png" alt="UH Mānoa Lost & Found browse page">

## A Desk Full of Water Bottles

When I first heard the term "design patterns," I thought it was something only experienced developers needed to worry about. It sounded like a list of complicated rules that I would have to memorize.

After working on my final project for ICS 314, I started to realize that I had been using design patterns the whole time without really knowing it.

Our project is **UH Mānoa Lost & Found**, a website where students can report and search for items lost on campus. While working on it, I started thinking about how a real lost-and-found office works.

Someone drops off an item. It gets logged, it gets a tag, and it goes on a shelf with other things like it. When the owner shows up, they describe what they lost, someone checks the log, and the item is handed back.

It does not really matter if the office is at UH Mānoa, an airport, or a grocery store. The details might be different, but the overall process is the same, because it solves a problem that keeps coming up.

I think that is basically what a design pattern is.

A design pattern is a reusable solution to a problem that shows up over and over in software design.

It is not code that you copy and paste. It is more like a general idea of how to organize something, which you then adapt to your own project.

The term became popular from the book *Design Patterns: Elements of Reusable Object-Oriented Software*, written by four authors known as the "Gang of Four." The book gave names to patterns like Singleton, Observer, Composite, and Factory, so developers could talk about the same ideas using the same words.

When I looked back at our project, I found a few of these patterns.

## One Logbook (Singleton)

Imagine if every worker at a lost-and-found desk kept their own separate logbook. One person writes down a blue Hydro Flask, and another person has no idea it exists. When the owner comes in, they might get told the bottle isn't there.

The system only works if there is **one** shared log.

The Singleton pattern solves the same problem in code. It makes sure there is only one instance of something, and everyone uses that same instance.

In our project, the database connection works this way. We create one Prisma client and reuse it everywhere instead of making a new connection every time a page loads:

```ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const prisma = globalForPrisma.prisma || new PrismaClient();

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

When I first saw this code, it looked like a strange workaround. Later I learned that without it, the development server could keep creating new database connections every time it reloaded. With it, every page reads from and writes to the same "logbook."

## Same Office, Different Shelves (Composite)

Every lost-and-found office has the same basic setup: a front counter, a sign on the door, and the hours posted on the wall. What changes is what is on the shelves.

Our website works in a similar way because of how React components are built. This is related to the Composite pattern, where small pieces are combined to build bigger structures.

In Next.js, `layout.tsx` is like the building, and each page is what goes inside it:

```tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        {children}
        <Footer />
      </body>
    </html>
  );
}
```

When I worked on the **Report Item** page and the **Item Details** page, I did not have to worry about the navbar or the footer. I only had to build what went inside my page.

The pages are also made from smaller components, like the item cards on the Browse page. Each card is its own component, and the page combines them together.

## Getting Notified (Observer)

At a lost-and-found, it would be nice if the owner got notified as soon as their item was turned in, instead of having to keep checking.

That is the idea behind the Observer pattern. When something changes, everything that depends on it gets updated automatically.

React works a lot like this. On my Report Item page, the form fields are connected to state. When the user changes something, React updates the parts of the page that depend on it:

```tsx
const [category, setCategory] = useState('');

<Form.Select value={category} onChange={(e) => setCategory(e.target.value)}>
  <option value="">Select a category</option>
  <option value="electronics">Electronics</option>
  <option value="bottles">Water Bottles</option>
</Form.Select>
```

I never had to write code that tells the page to update. I just changed the state, and React handled the rest.

The Browse page works the same way. When someone types in the search bar or changes a filter, the list of items updates on its own.

Once I thought about it this way, React made a lot more sense to me.

## Following the Map (Convention Over Configuration)

Not every pattern in our project came from the Gang of Four book.

Next.js uses file-based routing, where the folder structure decides the pages on the website. For example, putting a file at `src/app/report/page.tsx` creates the `/report` page, and `src/app/items/[id]/page.tsx` creates a page for each individual item.

This is called "convention over configuration." Instead of every team setting up their routes differently, everyone follows the same structure.

I think this is similar to how most lost-and-found offices have the counter in the front and the storage in the back. You do not need someone to explain where to go.

This is also why our team had a rule to never rename or move the page folders. Moving a folder would be like moving the shelves without telling anyone. Everything would still exist, but nobody, including our tests, would be able to find it.

## The Annoying Part

To be honest, some of these patterns felt like extra work at first.

The Prisma code looked confusing, and following strict folder and naming rules felt unnecessary when I just wanted to get my page working.

However, every time we did not follow the structure, it usually caused problems later, like merge conflicts or a page that could not find its data.

I think the patterns only felt slow until I saw what happened without them.

## Why Design Patterns Matter

I think design patterns are especially important when working on a team.

Our project had four people working on different pages at the same time. If everyone organized their code in their own way, it would have been much harder to combine everything.

Design patterns give everyone a common structure to follow. When someone else opens your code, they can understand how it works more quickly because it follows a pattern they already know.

This reminds me a lot of coding standards and ESLint. At first, the rules can feel annoying, but they help everyone write code that is more consistent and easier to maintain. It is also similar to Bootstrap, where everyone uses the same components instead of building their own.

In all three cases, there is a shared way of doing things that makes working together easier.

## What I Learned

Before this project, I probably would have said design patterns were something I would learn about later in my career.

Now I think they are already part of almost everything I build. They are built into frameworks like React and Next.js, and into the habits that help a team project stay organized.

The biggest thing I learned is that a lot of software problems have already been solved before. Instead of figuring everything out from scratch, I can use solutions that other developers have already tested.

A lost-and-found office works because everyone follows the same process, not because one person is extremely organized. I think software works the same way.

Going forward, I want to learn more of the Gang of Four patterns and get better at recognizing them in the code I write. I think that will help me write code that is easier for other people to understand and work with.

## Use of AI

I used Claude to help me write and organize a draft of this essay, explain some of the design patterns, and match the writing style of my previous essays. I reviewed and edited the final version and checked that the examples match my team's project.
