# Teams Generator & Games Tracker

An app to help organize pickup games and make sure everyone gets a fair number of turns to play.

## What it does

**Pick your group**

Choose a preloaded roster (Monday, Tuesday, Thursday, Thursday Glen Oaks, Saturday, Sunday, or Stelton) from the dropdown, or pick Custom (Empty) and add your own players. When the app opens, it automatically selects today's roster and marks it with a "Today" badge. On days without a roster (Wednesday and Friday), it opens on the empty Custom roster.

Switching rosters starts a new session. If the current session has anything to lose, the app asks first, and Cancel keeps you where you were.

**Never lose a session to a reload**

Your session is saved as you go. If the page reloads, or your phone closes the app while you're pasting teams into a group chat, it picks up right where you left off. Saved sessions are kept for 6 hours after the app was last used, so each new day of play starts fresh. Choosing a roster or tapping Reset always starts a new session.

**Add players easily**

Type a name (up to 16 characters) and tap Add. New players slot into the list alphabetically so they're easy to find. Duplicate names are caught, ignoring capitalization, so "alex" can't be added next to "Alex."

Added someone by mistake? Tap the × next to their name to remove them. The × is available until a player has been present for a game. After that, removing them would change everyone else's numbers, so just uncheck them instead.

**Mark who's here**

Check the box next to each player as they show up. The time they arrived appears in the Since column. Uncheck anyone who's resting or has left, and check them again when they're back. The checkbox in the header marks everyone available, or everyone unavailable, in one tap.

**See where everyone stands**

The player list shows each player's stats in columns:

- **Since** – when the player became available
- **GPO** (games played offset) – credit for games the player missed, plus any manual adjustment made with the -/+ buttons
- **GP** – games actually played
- **EGP** (effective games played) – GP plus GPO, the basis for fair selection
- **Strk** (streak) – games played in a row (+2) or sat out in a row (-2). A latecomer who just arrived shows "New."

Tap any column header to sort by it, and tap it again to reverse the order. The "Sort by Player Priority" button lists available players in the exact order they'd be picked next. The list opens in this order.

**Fair play, built in**

When you generate teams, the app picks players in this order:

1. Players who've sat out the most games in a row
2. Among those, players who haven't played a game yet
3. Then players with the fewest effective games played

Exact ties are broken randomly.

Latecomers are folded in fairly. A player who arrives after the first game is ranked level with those who sat out the last game. This gets them into a game quickly without making anyone else wait three games in a row to make room. For every game a player missed, whether they arrived late or took a break, they're credited with a typical share of a game. That puts them roughly where they'd be if they had been there all along, so they don't jump the line or get held back unfairly.

If someone needs a nudge, use the -/+ buttons in the GPO column to adjust their offset by hand. A lower offset gives them more priority.

**Generate teams in one tap**

Set the number of players per team (1 to 5; 5 by default) and tap "Generate Teams Preview" to get two teams instantly. Don't love the mix? Tap again for a new draw.

The app also avoids putting 3 or more players on the same team together again if they've already been teammates earlier in the session. When that can't be avoided, it uses the split with the least overlap and lets you know.

If anyone's availability changes while a preview is showing, the preview is cleared so you never accept teams picked from an outdated list.

**Share and track every game**

Tap Copy Teams to copy the lineup as text, ready to paste into a group chat. When you're happy with the teams, tap Accept and the game is logged with a timestamp. The Games Played History lists every game, newest first. Made a mistake? Delete any game, and everyone's games played, streaks, and credits are corrected automatically. The app always asks before deleting, since it can't be undone.

**Start fresh anytime**

The Reset button clears the current roster's session: availability, games played, adjustments, history, and any players you added or removed. It also sets players per team back to 5, giving you a clean slate for a new day of play. If the session has anything to lose, the app asks first, since a reset can't be undone.

**Install it like an app**

The app can be added to your phone's home screen and works offline. The current version number is shown at the bottom of the page.

## Why it's useful

It takes the mental math and arguments out of "who sits out next." The app tracks that automatically so game organizers can focus on the game, not the spreadsheet.
