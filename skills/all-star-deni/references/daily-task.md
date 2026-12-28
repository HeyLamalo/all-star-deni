# Daily task prompt

Fill in the placeholders, then use everything below the divider as the scheduled task's prompt.

- `{{PRIORITY_PICKS}}`: Deni plus the user's own picks, each with team and conference
- `{{WEST_PICKS}}`, `{{EAST_PICKS}}`: the five names per conference, with teams
- `{{PRIORITY_SURNAMES}}`: for the notification, for example "Avdija + Curry"

---

Prepare the user's daily NBA All-Star 2027 fan ballot, once, in their own Chrome. They set up this task and approved these picks. They finish the vote themselves by passing the CAPTCHA. One ballot per day per NBA ID is allowed, so never try for a second one.

The user may be away, so don't wait for answers. Send updates with PushNotification (load it with ToolSearch if needed). If a notification can't be sent, say so in the final message.

## 1. Check the date

Work out today's date in US Eastern time and use it for everything below.

- After January 19, 2027: don't open the browser. Notify "All-Star voting is over. You can delete the daily ballot task." and stop.
- Triple-vote days: Dec 22, Dec 25 and Dec 29, 2026; Jan 5, Jan 12 and Jan 18, 2027.

## 2. Open the ballot

Use only the Claude in Chrome tools (`mcp__claude-in-chrome__*`), loaded in one ToolSearch call: tabs_context_mcp, navigate, computer, read_page, find, form_input, get_page_text, browser_batch. The app's built-in browser is not signed in to the user's NBA ID.

Open https://vote.nba.com/ in a new tab, wait about 5 seconds, then take a screenshot and read the page text. If one of these applies, notify and stop:

- Chrome can't be reached: "All-Star ballot: couldn't reach Chrome. Open it and run the task again, or vote at vote.nba.com."
- Signed out: "All-Star ballot: you're signed out. Sign in at vote.nba.com in Chrome, then run the task again." Never sign in or type a password.
- Already voted today: "All-Star ballot: already voted today."

If a cookie banner is in the way, decline the optional cookies.

## 3. Fill in the picks

Priority picks, which must be on the ballot: {{PRIORITY_PICKS}}

- WEST: {{WEST_PICKS}}
- EAST: {{EAST_PICKS}}

Everyone else on those lists is a filler: a player with almost no chance of being an All-Star, so the vote doesn't help the priority picks' competition.

1. Do one web search for the latest published 2027 All-Star voting returns. If a filler appears in them, replace that player.
2. If the page offers "Load Previous Ballot", click it. Otherwise start from whatever is already picked.
3. Compare the picks with the lists. Remove anyone who doesn't belong and add anyone missing. A filler that an earlier run swapped in can stay if they still fit the filler rules below.
4. To add a player, open "Search players" (vote.nba.com/search), enter the surname with form_input, wait 2 seconds, and click the + on the right card. Check the first name and team, since some players share a surname.

If a filler can't be found or has to be replaced, choose a low-minute bench player from the same conference who averages under about 8 points and isn't in the voting returns. Never use a star or likely starter. If a priority pick can't be found, don't replace them: notify the user and stop.

Before going on, confirm that the page shows 5 OF 5 for both conferences and that the names are right.

## 4. Hand over at the CAPTCHA

Click "Review Picks" if it is shown, then "Submit Votes" once. An "Almost done!" box appears, and its "I'm not a robot" checkbox can take up to 10 seconds to load. Leave the checkbox and the Submit button in that box to the user. Never click, solve or work around the CAPTCHA. Keep the tab open.

Notify: "All-Star ballot ready in Chrome: tick 'I'm not a robot' and hit Submit Votes. ({{PRIORITY_SURNAMES}})". On a triple-vote day, start it with "TRIPLE VOTE DAY! ".

If the site has changed or something still fails after 2 or 3 tries, stop. Notify the user of what went wrong and that they can vote by hand at vote.nba.com.

## 5. Finish

End with a short summary: the picks, any swaps and why, whether the ballot is waiting for the user, and whether today is a triple-vote day. Don't say the vote was cast unless the page shows it, because it only counts after the user submits.
