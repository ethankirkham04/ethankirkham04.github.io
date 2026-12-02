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

If you have ever walked into a lost-and-found office, you already know how it works without anyone explaining it. Someone drops off an item, it gets logged, it gets a tag, and it goes on a shelf with other things like it. When the owner shows up, they describe what they lost, someone checks the log, and the item is handed back. It doesn't matter if the office is at UH Mānoa, an airport, or a grocery store. The details change, but the *shape* of the process is the same everywhere, because that shape solves a problem that keeps coming up.

That is basically what a design pattern is. A design pattern is a reusable, proven solution to a problem that shows up over and over in software design. It isn't a piece of code you copy and paste. It's more like the lost-and-found process itself: a general idea of how to organize things that you adapt to your own situation. The term became popular from the "Gang of Four" book, *Design Patterns: Elements of Reusable Object-Oriented Software*, which named patterns like Singleton, Observer, Composite, and Factory so developers would have a shared vocabulary.

I didn't really appreciate this until my team built an actual lost-and-found app for our final project in ICS 314: **UH Mānoa Lost & Found**, a centralized website where students can report and search for lost items on campus. While working on it, I noticed that a lot of the decisions we made, or that our framework made for us, were design patterns hiding in plain sight.

## One Logbook, Not Five (Singleton)

Imagine if every staff member at the lost-and-found desk kept their own separate logbook. One person writes down a blue Hydro Flask, another person has no idea it exists, and the owner gets told "sorry, we don't have it." The whole system depends on there being **one** shared log.

The Singleton pattern solves the same problem in code. It makes sure there is only one instance of something and gives everyone the same access point to it. In our project, the database connection works this way. Like most Next.js apps that use Prisma, we create a single Prisma client and reuse it everywhere instead of opening a new connection every time a page loads:

```ts
import { PrismaClient } from '@prisma/client';

const globalForPrisma = global as unknown as { prisma: PrismaClient };

export const prisma = globalForPrisma.prisma || new PrismaClient();

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

Without this, the development server's hot reloading would keep creating new database connections until it ran out of them. With it, every page in the app reads from and writes to the same "logbook."

## Same Office, Different Shelves (Composite)

Every lost-and-found office has the same building around it: the front counter, the sign on the door, the hours posted on the wall. What changes is what's on the shelves. You don't rebuild the whole office every time a new box of umbrellas comes in.

Our app follows this idea through React's component structure, which is a form of the Composite pattern. In Composite, small pieces and groups of pieces are treated the same way, so you can build a big structure out of smaller ones. In Next.js, `layout.tsx` is the "building," and each page is just the contents that get placed inside it:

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

When I built the **Report Item** page and the **Item Details** page, I never had to think about the navbar or footer. I only wrote what went on my shelf. The pages themselves are also made of smaller components, like `BrowseItemCard.tsx`, that get combined into larger views. Our team even made a rule that components are named with their page as a prefix, which kept the "shelves" organized so nobody grabbed someone else's file by accident.

## Paging the Front Desk (Observer)

At a real lost-and-found, when someone turns in an item that matches a description on file, the staff doesn't wait for the owner to wander back in a month later. Ideally, someone gets notified. Things that care about a change should hear about it when it happens.

That's the Observer pattern: an object keeps a list of "subscribers," and when its state changes, they all get updated automatically. React is built on this idea. On my Report Item page, the form fields are tied to state, and whenever the user changes something, React notices and re-renders the parts of the page that depend on it:

```tsx
const [category, setCategory] = useState('');

<Form.Select value={category} onChange={(e) => setCategory(e.target.value)}>
  <option value="">Select a category</option>
  <option value="electronics">Electronics</option>
  <option value="bottles">Water Bottles</option>
</Form.Select>
```

I never wrote code that says "now go update the screen." I just changed the state, and everything watching that state reacted. Once I saw it that way, React's behavior made a lot more sense to me.

## Following the Map Instead of Drawing One (Convention Over Configuration)

Not every pattern in our project came from the Gang of Four book. Next.js uses file-based routing, where the folder structure *is* the map of the site. Putting a file at `src/app/report/page.tsx` automatically creates the `/report` route, and `src/app/items/[id]/page.tsx` creates a page for any individual item. This is the "convention over configuration" idea: instead of every team inventing their own routing setup, everyone follows the same layout.

This is a lot like how every lost-and-found office has a counter in the front and storage in the back. Nobody needs a guide to find where to go. It's also why our team had a rule to never rename or move the page folders. Moving a folder would be like moving the shelves without telling anyone. Things would technically still exist, but nobody, including our tests, would be able to find them.

## The Annoying Part

To be honest, design patterns can feel like extra work at first. When I first saw the Prisma singleton code, it looked like a weird workaround for something that should just work. And sticking to strict folder and naming rules felt unnecessary when I just wanted to get my page running. But every time we skipped the structure, it came back to bite us, usually as a merge conflict or a page that suddenly couldn't find its data. The patterns felt slow until I saw what happened without them.

## What I Learned

The biggest thing I took away is that design patterns aren't something you add to a project at the end to make it look professional. They're already there, built into the tools we use and the habits that keep a team project from falling apart. A lost-and-found office works because everyone follows the same process, not because any one person is especially organized. Software is the same. Patterns give a team a shared way to put things where they belong, so when someone comes looking for something later, whether it's a lost water bottle or a bug in `page.tsx`, they can actually find it.

## Use of AI

I used Claude to help draft and organize this essay based on my own project and experience. I reviewed, edited, and verified the final version, including checking that the code examples match our project.
