---
name: all-star-deni
description: Set up a daily NBA All-Star 2027 fan ballot for Deni Avdija plus any other players the user wants. Asks once for a daily time and extra picks, then schedules a task that fills the ballot at vote.nba.com in the user's own Chrome each day and leaves the CAPTCHA and final submit to them. Use whenever the user says "All-Star Deni" in any spelling ("allstar deni", "AllStarDeni", "All Star Denny", "אולסטאר דני"), even with nothing else, or says "vote for Deni", "NBA All-Star voting" or "set up my daily vote", or wants to change the time or picks of, pause, or stop that daily vote.
---

# All-Star Deni

Reply in the user's language. If they write in Hebrew, do the whole setup in Hebrew.

"All-Star Deni" on its own is a complete request. If no daily ballot task exists yet, start the first-time setup. If one exists, show its time and picks, and ask what they want: prepare today's ballot, change something, or stop it.

The user may have attached this skill to a chat as a zip instead of installing it. That works too: if they ask to run or install it, unzip it, read `references/daily-task.md` from the same folder, and go straight to the setup. The scheduled task holds its own full instructions, so the daily vote doesn't need the skill to be installed. If this app lets you save it as a skill, offer that at the end, and don't make them do it first.

The setup creates one scheduled task that prepares the user's own All-Star ballot once a day. The user finishes each vote by ticking the CAPTCHA and pressing Submit Votes.

Facts for 2027:
- Voting runs through January 19, 2027, by US Eastern date. One ballot per NBA ID per day, up to 5 players per conference, any position.
- Triple-vote days: Dec 22, Dec 25, Dec 29, Jan 5, Jan 12, Jan 18.

If voting has closed, say so and stop. These dates and the site steps are for 2027 only, so don't reuse them for another season.

## What to tell the user up front

Keep it to a few lines:
- Claude fills in the ballot. They tick "I'm not a robot" and submit, about 10 seconds a day. A ballot nobody finishes does not count.
- They need the Claude desktop app on a paid plan, Chrome with the Claude in Chrome extension connected, and a free NBA ID already signed in at vote.nba.com in that Chrome. Claude never signs in or handles passwords.
- The computer must be on and awake with the Claude app and Chrome open at the chosen time.

## First-time setup

### 1. Check the tools and any existing task

Find the tools this app offers for two jobs, loading them with ToolSearch if they are deferred:

- **Chrome:** the Claude in Chrome tools, usually named `mcp__claude-in-chrome__*`. If they are missing, ask the user to install and connect the Claude in Chrome extension, then continue.
- **Scheduling:** a tool that creates scheduled tasks. In the desktop app's Code tab it is `mcp__scheduled-tasks__create_scheduled_task`. In Cowork the name can differ.

The task has to run on the user's own computer, because a cloud run can't rely on reaching their signed-in Chrome. If the scheduler has a "Require this computer" setting, it must be on. If you can't set it yourself, tell the user to turn it on in the task's settings.

If there is Chrome but no scheduler, for example in the Chrome side panel, say that the daily schedule needs the Claude desktop app. Offer to prepare today's ballot now: do steps 2 to 4 without the time question or the scheduling, then follow `references/daily-task.md` in this session. They can say "All-Star Deni" again each day.

If there is neither, explain what to install and stop.

List the scheduled tasks. If one already prepares an All-Star ballot, under any name, offer to change it instead of creating another. Two tasks would compete for the same daily vote.

### 2. Ask two questions

Ask both together, using AskUserQuestion if it is available, and wait for the answers:

1. **What time each day are you at your computer, signed in and free to vote?** Use their local time.
2. **Besides Deni Avdija, is there anyone else you want on your ballot?** "Just Deni" is a fine answer.

Then check the answers:
- **Time:** runs can start up to about 15 minutes late. If the time is within 30 minutes of midnight US Eastern, suggest moving it, so that a late start doesn't fall on the wrong voting day.
- **Players:** confirm each one's full name, current team and conference with a web search. Ask if a name is ambiguous. The West has room for 4 besides Deni and the East for 5. If they name too many, ask who to drop.

Deni and the players they named are the **priority picks**.

### 3. Choose the fillers

Fill the remaining places with players who have almost no chance of being All-Stars, so those votes don't help the priority picks' competition.

The NBA publishes only the top vote-getters, not who has the fewest votes. So choose the least likely players by role, and don't tell the user that they are literally last in the voting. A good filler:
- is on a current roster in the right conference
- comes off the bench for few minutes and averages under about 8 points
- is not in any published All-Star voting returns
- is not a star, a likely starter, a hyped rookie or a player with a viral voting campaign

Search for current rosters and stats. These worked in December 2026 and are a starting point, but check that they still fit:
- West: Josh Okogie, Kyle Filipowski, Svi Mykhailiuk (all Jazz)
- East: Will Riley, Bub Carrington, Felix Okpara, Anthony Gill, Justin Champagnie (all Wizards; not Julian Champagnie of the Spurs)

Choose more if needed, so each conference has 5.

### 4. Confirm, then schedule

Show the ten picks, marking which are priority picks and which are fillers, and the daily time. Ask for a yes. The user is approving a task that will act in their browser every day, so don't create it before they answer.

After the yes:
1. Read `references/daily-task.md`. Replace every `{{PLACEHOLDER}}` and use everything below its divider line as the task prompt. Each run starts with no memory of this conversation, so nothing may be left unfilled.
2. Create the task with ID `all-star-deni`, the title "All-Star Deni", and a daily cron expression in the user's local time (9:30 PM is `30 21 * * *`).
3. Tell the user when the first run is and how to change it: say "All-Star Deni" again.

### 5. Offer a first run now

Offer to prepare today's ballot now, by following the same daily instructions in this session. This lets the user approve Chrome's access to vote.nba.com while they are watching, and shows any sign-in problem early. If they already voted today, skip it.

## Changing or stopping it

Find the existing task and read its prompt for the current picks. Then update it with the scheduling tools:
- **Time:** update only the cron expression.
- **Picks:** repeat steps 2 to 4 for the players, and replace the prompt.
- **Pause or stop:** turn the task off.

## Limits that keep the vote valid

- One person, one NBA ID, one ballot a day. Decline to set up several accounts or repeat votes.
- The CAPTCHA asks for proof of a human, so the human does it. Never click, solve or work around it.
- Never type a password, sign in or create an NBA ID for the user.
