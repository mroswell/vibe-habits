# Daily Habits — Botanical Garden 🌿

A single-page daily habit tracker with a botanical garden aesthetic. Track your time habits, spending, chores, and errands — all in one place.

## Features

### 🌿 Today's Habits
Eight built-in habits across four categories to guide your day:

| Habit | Category |
|-------|----------|
| Review tomorrow's schedule tonight | Time |
| Plan today's top 3 priorities | Time |
| No screens 30 min before sleep | Time |
| Check in: did I stick to the budget? | Money |
| Log all spending before bed | Money |
| 15-min tidy before leaving the house | Chores |
| Take out trash on collection days | Chores |
| Batch errands into one trip | Errands |

Click any habit to mark it complete. Completed habits are visually crossed out.

### 🌼 Spending Log
Add daily purchases with a description and dollar amount. The panel shows each entry and a running total for the day. Entries can be deleted individually.

### 🪴 Chore Rotation
Eight household chores with suggested frequencies:

| Chore | Frequency |
|-------|-----------|
| Dishes | Daily |
| Wipe counters | Daily |
| Laundry | 2×/week |
| Vacuum | Weekly |
| Bathrooms | Weekly |
| Mop floors | Weekly |
| Groceries | Weekly |
| Take out bins | Weekly |

Click a chore to mark it done.

### 🌻 Errands
Add one-off errands on the fly by typing and pressing **Enter** or clicking **+ Add**. Click an errand to check it off, or use the **✕** button to remove it entirely.

### 🕐 Time Blocks
Eight two-hour time blocks spanning 6 AM–10 PM. Click into any block to type your plan for that time. Blocks with content are highlighted.

### Day Progress
A progress bar at the bottom of the page tracks the combined completion of habits, chores, and errands as a percentage.

### KPI Cards
Four summary cards at the top of the page give an at-a-glance view of:
- **Time** — time-category habits completed (shows 🔥 All when every one is done)
- **Money** — total spending logged today
- **Chores** — number of chores completed
- **Errands** — number of errands checked off

## Usage

No build step or server required. Open `index.html` directly in any modern browser:

```bash
open index.html
# or double-click the file in your file manager
```

All state is held in memory and resets when the page is refreshed.

## Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — no frameworks or build tools
- **Google Fonts** — [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) (headings) and [Source Sans 3](https://fonts.google.com/specimen/Source+Sans+3) (body)
- Responsive layout (two-column grid collapses to single column below 800 px)

## Design

The color palette draws from a botanical garden:

| Name | Hex |
|------|-----|
| Fern | `#4a7c59` |
| Fern Dark | `#2d5240` |
| Marigold | `#f9a620` |
| Terra Cotta | `#b7472a` |
| Cream | `#f5f3ed` |
