# Claude Limit Planner

A one-page planner that shows how Claude's **5-hour session windows** and **weekly limit** fall across your day, in your own time zone. Use it to schedule heavy work and automated task runs so they land on a fresh window, not a nearly empty one.

It is a single `index.html` file with no build step, no tracking and no server. Open it in a browser, or use the GitHub Pages link once Pages is turned on.

![Timeline of 5-hour windows across a day](docs/timeline.png)

## Features

### 24-hour timeline of your windows
Set when you send your **first message** (a one-line warm-up message is enough) and when you **stop using Claude**. The ruler then draws each 5-hour window back to back and shows when it refills. It also marks:

- **Busy hours** (hatched): the reported weekday hours when sessions drain faster, converted to your time zone
- **Not using Claude** (grey): outside your chosen hours
- **Now** (yellow): the current time, with the window you're in outlined

Four cards under the ruler sum it up: how many fresh windows you get, when the first refill lands, how many windows touch busy hours, and when to start heavy work.

### Day, week, month and year views
Tabs above the timeline switch between four views. They all use your sliders and country, and the page remembers the last tab you used.

- **Day**: the 24-hour timeline above.
- **Week**: the next 7 days as mini timelines, with weekday busy hours hatched and a yellow mark at your weekly reset.
- **Month**: a calendar with one square per window. Striped squares touch busy hours, and weekly reset days are tagged.
- **Year**: one bar per month comparing windows on your schedule with the clock maximum if you used Claude non-stop (4.8 a day, 1,752 a year).

![Week view](docs/view-week.png)
![Month view](docs/view-month.png)
![Year view](docs/view-year.png)

The counts repeat the same daily schedule every day. In practice the weekly limit caps you before the clock does.

### Plan yours: plan tasks and get a ready-made prompt
Click the yellow **Plan yours** button next to the view tabs. A planning panel opens on the right (full screen on a phone) and turns your plan into scheduled tasks:

1. List what you want Claude to do on its own. Give each task a name, a size (**Light** or **Heavy**), how often it repeats (every day, weekdays, weekly or once), a time or **Auto**, and the instructions.
2. The planner places each task. Heavy tasks start right as a window refills and stay out of weekday busy hours. Light tasks go late in a window you're already using, so they spend time you'd otherwise lose. Weekly tasks land on the first day after your weekly reset. An optional warm-up ping at your first-message time starts the day's first window.
3. It writes a prompt with your time zone, each task's schedule and its instructions. Click **Copy prompt** and paste it into the Claude app or Claude Code. Claude creates the scheduled tasks and lists them back for you to check.

Your tasks are saved in your own browser.

![Plan yours panel open beside the timeline](docs/view-automate.png)

### Country and time zone picker
Click the country under the title to open a searchable list of about 100 countries and regions, each with its UTC offset. The page picks your country from your device's time zone, with no location permission prompt. If you choose a different one, the page remembers it.

Everything on the page moves with the country you pick: the ruler, the busy hours, the "now" marker, the weekly reset day and time, the cards and the tips.

![Searchable country picker](docs/country-picker.png)

### Weekly limit pacing
Enter your weekly reset day and time from [Settings > Usage](https://claude.ai/settings/usage). A 7-day strip starts at your reset and shows an even pace of about one-seventh of the weekly cap per day. If you're ahead of that pace mid-week, move big runs to after the reset.

### Documented vs. reported vs. assumed
Every rule the planner uses is labelled by where it came from, with links to the sources:

![Weekly pacing and labelled rules](docs/weekly-and-sources.png)

| Rule | Status |
|---|---|
| A 5-hour window starts at your first message and refills in full five hours later | Documented by Anthropic |
| The weekly limit resets at a fixed day and time assigned to your account | Documented by Anthropic |
| claude.ai, Claude Code and the desktop app share the same limits | Documented by Anthropic |
| Weekdays 5–11 AM US Pacific, sessions drain faster | Reported (a Claude Code engineer's post, March 2026), not on a help page |
| Windows run back to back with no gaps | Planner assumption |

### Scheduling tips that follow your settings
The tips at the bottom change as you move the sliders. They cover warm-up timing, which refill times suit long scheduled runs, avoiding busy hours, weekly pacing, and how an overnight scheduled task shifts your morning resets.

### Works on a phone
The layout stacks on narrow screens, and light and dark mode follow your system setting.

<img src="docs/phone.png" alt="Planner on a phone" width="320">

## Which plans does this apply to?

The timing rules come from Anthropic's general usage-limits page for paid plans, so they apply to Pro and Max. Plans differ in **how much** you can use per window, not **when** windows start and refill. Anthropic says verified Ultra accounts have no 5-hour limit, so the timeline doesn't apply there. I found no Team- or Enterprise-specific rules. Check Settings > Usage for your own numbers.

## Sources

- [How do usage and length limits work?](https://support.claude.com/en/articles/11647753-usage-and-length-limits), Claude Help Center
- [What is a limit reset?](https://support.claude.com/en/articles/17007452), Claude Help Center
- [Claude is limiting usage more aggressively during peak hours](https://www.techradar.com/ai-platforms-assistants/claude/claude-is-limiting-usage-more-aggressively-during-peak-hours-heres-what-changed), TechRadar, March 2026

Checked 2 December 2026. Anthropic can change limits at any time, so trust Settings > Usage over this page.

## Run it

```bash
git clone https://github.com/spacingouty09/claude-limit-planner.git
open claude-limit-planner/index.html   # or double-click the file
```

Your settings are stored only in your own browser (`localStorage`).

This is an unofficial community tool and is not affiliated with Anthropic.
