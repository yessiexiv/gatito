# Gatito · Cat Health Book

A calm, hand-drawn health journal for your cat. Log meals, water, litter box visits, vomiting, and behavior, then see the day at a glance and how things change over time.

**Use it here:** https://yessiexiv.github.io/gatito/

![Gatito Cat Health Book](screenshot.png)

## What it does

- **Log it:** pick a category (wet food, kibble, water, vomiting, urination, stool, behavior, litter care), then add the date, time, food or observation, amount, and notes. Meals can be marked as refused.
- **Today:** counts for the day compared with the day before, with a small red flag on days with vomiting or refused meals.
- **The day before:** a short summary of the previous day.
- **Timeline:** every entry for the day in order, opened only when you want it.
- **Behavior & notes:** behavior and care observations for the day.
- **Events over time:** a lollipop chart with one stem per category per day. Switch between 7, 14, and 30 days, or show everything.
- **Ledger:** the full data table. Search, sort, edit, delete, and export or import your log.

## Your data stays with you

Gatito has no accounts and no server. Everything you log is saved in your own browser on your own device. Nobody else can see it, including the site owner.

Because of that:

- Your entries appear only in the browser and device where you logged them.
- Clearing your browser's site data deletes them.
- **Export a backup now and then:** Ledger → Export CSV or Export JSON.
- To move to another browser or device, export there and import in the new one: Ledger → Import.

## Import format (CSV)

Exports from Gatito import back exactly as they were. To prepare a file by hand, use these columns:

| Date | Time | Category | Food / observation | Amount | Notes | Refused |
|---|---|---|---|---|---|---|
| 2026-12-03 | Breakfast | Wet food | Pure Cravings tuna loin | Small portion | Ate slowly | false |
| 2026-12-03 | 7:31 am approx. | Urination | Litter box | Normal amount | Observed | false |

- **Date:** `2026-12-03` works best. Spreadsheet formats like `12/3/2026` are accepted too. Leave it blank for undated notes.
- **Time:** free text. Approximate times like "Morning" or "3–5 pm approx." are fine.
- **Category:** one of Wet food, Kibble, Water, Vomiting, Urination, Stool, Behavior, Litter care. Capitalization doesn't matter.
- **Refused:** `true` or `false`. Refused meals are kept in the log but not counted as meals.

Importing **replaces** the current log, so export first if you want to keep what is there.

## Good to know

- A blank day in the chart means nothing was logged, which is not proof that nothing happened.
- Works in current versions of Chrome, Edge, Firefox, and Safari, on desktop and mobile.
- The handwriting font loads from Google Fonts. Without internet, the page uses your device's fonts.
- Gatito is a personal journal and is not veterinary advice. Bring your log to your vet when something worries you.

## About

Human-creative tool built with AI-generated art and code. Style inspired from Japanese art journals.

The whole app is a single file, `index.html`, with the illustrations embedded in it. To update the live site, upload a new `index.html` to this repository.

© 2026 Gatito. All rights reserved.
