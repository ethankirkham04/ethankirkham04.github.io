Layout

essay

Type

essay

Title

What I Learned From Not Tracking My Time

Date

2026-12-13

Published

true

Labels

Software Engineering, Effort Estimation, Project Management

I. Introduction

At the start of our final project, UH Mānoa Lost & Found, we were asked to estimate how long each issue would take and then track how long it actually took, both for coding and non-coding work. It sounded simple enough, and I figured I would just fill in the numbers at the end. That turned out to be the biggest mistake I made with effort estimation this semester, and most of this essay is about why.

My issues across the three milestones were the Report Item page (#7) and Item Details page (#8) in M1, loading the Item Details page from the database (#22) and the User Guide (#23) in M2, and saving uploaded photos (#50), the Developer Guide (#55), and the M3 home page update (#56) in M3. I also worked with the whole team on adding realistic items with photos (#53) and getting community feedback (#54).

II. Making My Estimates

Honestly, I did not write down estimates for my issues when they were added to the project board. When I picked up an issue, I had a rough idea in my head, something like "this page should take an hour or two," but I never recorded it anywhere. When it came time to fill out our effort spreadsheet, the instructions said that if no estimate was recorded, we should leave it blank, so that is what I did.

Looking back, the rough guesses I had in my head were mostly based on the experiences from earlier in ICS 314. For example, the Report Item page was mostly a Bootstrap form, and I had already done a lot of Bootstrap and React work in experiences like Island Snow (E40) and the Next.js ones, so I assumed it would be quick. I did not use any historical data, and I did not break the issues into smaller steps before guessing.

III. Tracking Actual Effort

I also did not track my actual effort while I was working. I did not use a timer, WakaTime, or Toggl, and I did not leave start and stop comments on my issues. The only record I really have is my GitHub history and my Claude conversations, since I used Claude to help build most of my pages and run my Git commands.

When I went back to try to reconstruct my time, I ran into a problem. My commit timestamps show when I finished something, not when I started it. For example, my Report Item and Item Details commits on November 18 were only ten minutes apart, and my Developer Guide and M3 home page commits on December 7 all happened within about half an hour. But because most of my issues were a single commit, GitHub can't tell me how long I spent before that commit. It just shows the end.

Some of my issues were also harder to trace. The database work for the Item Details page was actually committed under different issue numbers (#30 and #31) instead of #22, and the User Guide from #23 ended up being added in the #56 pull request. Saving uploaded photos (#50) was done while pair programming on Jeremy's computer, so the commit only shows his account. The group issues, like adding items with photos and community feedback, had no commits at all.

Because of this, I could only enter numbers I could actually back up, and I left the rest marked as not tracked. Our spreadsheet said that made-up numbers would count as fabrication, and I think that rule made sense. It would have been easy to type in a "2" next to every issue, but that number would not mean anything.

IV. Was Estimating and Tracking Helpful?

Even though I didn't do it well, I can see why it would have been useful. My teammates who did track their time, even approximately, could compare their estimates to their actual effort and see patterns, like small front-end changes taking longer than expected. I can't do that comparison, because I don't have either side of it for most of my issues.

The other thing I noticed is how much of my work was not coding. Writing the Developer Guide, taking screenshots for the User Guide, adding realistic items with photos, and collecting feedback from people outside ICS 314 all took real time, and none of it shows up in a commit. If I had tracked non-coding effort, I think it would have been a much bigger part of my total than I expected.

I also think working with AI makes tracking harder in a specific way. A lot of my coding time was really prompting Claude, reading what it gave me, and checking it in the browser. That counts as coding effort according to our instructions, but it doesn't leave the same trail as typing code myself, so it's easy to forget how long it took.

V. What I Would Change

The first thing I would change is writing down my estimate the moment I take an issue, even if it is just a number in the issue description. It takes ten seconds, and it is the only way to have something to compare against later.

The second thing is tracking time while I work, not after. The simplest version for me would be a start comment and a stop comment on the GitHub issue, since I already have the issue open. Another option would be noting the start time in my Claude conversation, since I usually open a new one for each task anyway.

The third thing is making more than one commit per issue. Committing as I go would leave a much better timeline of my work, and it is a better Git habit in general.

Lastly, I would keep the issue numbers consistent. When the work for one issue gets committed under another issue number, it makes it harder for the whole team to match the spreadsheet to the project board.

VI. Use of AI

I used Claude to help organize this essay and match the writing style of my previous essays. I also used Claude to pull the commit and pull request timestamps from our GitHub repository so I could see what records I actually had. The reflection on what I did and didn't track is my own.

VII. Conclusion

The main thing I learned from effort estimation in this project is that the tracking only works if you do it during the work, not after. I went into the project thinking the numbers were just something to fill out at the end, and by the end there was nothing reliable to fill them out with. For my next team project, whether it is my senior design project or a job, I want to start recording estimates and actual time from the first issue, because that is the only way to actually get better at estimating.
