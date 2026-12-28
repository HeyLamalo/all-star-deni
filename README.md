# All-Star Deni
**[מדריך התקנה בעברית](GUIDE-HE.md)**

A Claude skill that gets your daily NBA All-Star 2027 ballot ready, with Deni Avdija on it. Claude fills in the picks. You tick "I'm not a robot" and submit.

You don't need Claude Code or any coding. It works in the regular Claude desktop app.

## What you need

- The Claude desktop app, on a paid Claude plan
- Chrome with the [Claude in Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) extension, signed in to the same Claude account
- A free NBA ID, signed in at [vote.nba.com](https://vote.nba.com/) in that Chrome

## Install

1. Download `all-star-deni.zip` from this page. Don't unzip it.
2. Drag it into a new chat in the Claude desktop app and say **Run All-Star Deni**. If there is a **Cowork** button by the message box, select it first.
3. Answer two questions and approve the ballot.

If that doesn't work, install it by hand: **Customize > Skills > + > Create skill > Upload a skill**, then say **All-Star Deni** in a new chat.

Claude Code users can copy the `skills/all-star-deni` folder into `.claude/skills/` in their home folder instead.

## How it works

The first time, Claude asks you two things:

1. What time each day are you at your computer and free to vote?
2. Is there anyone besides Deni you want on your ballot?

It fills the other places with bench players who have almost no chance of being All-Stars, so your votes don't help Deni's competition. You approve the full ballot before anything is scheduled.

Then, every day at your time, Claude opens vote.nba.com in your Chrome, fills in the ballot, and tries to notify you. **Your vote counts only after you tick the CAPTCHA and press Submit Votes.** It takes about 10 seconds.

Your computer has to be on and awake at that time, with Claude and Chrome open. If the scheduled task has a **Require this computer** setting, keep it on.

Voting runs through January 19, 2027. Votes count three times on Dec 22, Dec 25, Dec 29, Jan 5, Jan 12 and Jan 18.

## Change or stop it

Say **All-Star Deni** again and tell Claude what to change.

## Good to know

- It prepares one ballot a day for your own NBA ID. It won't use several accounts, sign in for you or touch the CAPTCHA.
- The NBA publishes only the top vote-getters, so the other picks are chosen by role and stats, not from a list of who has the fewest votes.
- If the NBA changes its voting page, the skill may stop working. You can always vote by hand.
- This is a fan project, not affiliated with or endorsed by the NBA. You are responsible for following the NBA's voting terms.
