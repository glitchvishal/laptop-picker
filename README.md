# Laptop picker

A single-file HTML app that helps a first-time buyer in India pick a laptop from 40 listings.

## How to run

Open `laptop-picker.html` by double-clicking it. No server, no build, no install.
The seller's data is embedded in the file, so it works offline.

The Next.js files in this repo (`app/`, `package.json`, and so on) are leftover scaffolding
from before the brief. They are not used. The deliverable is `laptop-picker.html`.

## What it does

- Choose a budget and what you will mostly use the laptop for: school or college, office work,
  gaming or video editing, or not sure.
- The top laptop is marked "Best match". Every card has a plain "Why it fits" line, and a
  "Things to know" line when there is at least one warning.
- Five laptops show at first. "Show more" adds five at a time. "More details" opens the specs
  and what buyers say.
- Tick up to 3 laptops to compare them side by side. The winner of each row is highlighted, and
  each laptop gets a plain "Pick the ... if ..." line.
- Two columns on wide screens (filters on the left, results on the right). One column on phones.

## How the messy data is handled

`normalize()` cleans each row once, when the page loads.

- Text prices ("₹54,990", "Rs 64,990") become numbers. A price of 0 means "Price not available":
  that laptop is shown separately and never ranked.
- Weights in grams become kg. Screens in cm or "15.6 inch" become inches.
- RAM, storage and weight hidden in a nested `specs` object are read from there.
- Stock spellings (yes, Yes, in_stock, no, unknown, null) become in stock, out of stock or unknown.
- Missing values are never guessed. They show as "not listed".
- Listings whose specs contradict each other (for example a non-Apple laptop with an Apple chip)
  are kept and flagged "verify before buying".
- The discount is only displayed. It is never subtracted, because the data does not say whether
  the price already includes it.

## How ranking works

1. Only laptops within the budget are listed. In-stock laptops come first, out-of-stock last.
2. Clean laptops come before flagged ones and ones with fewer than 50 reviews. Those are ranked
   lower and are never the "Best match".
3. Then the fit score for the chosen use (for example weight and battery for school, memory and
   storage for office, a separate graphics card for gaming). Things like "no Windows included"
   take points off.
4. Ties go to the cheaper laptop.

## What I left out

- Sorting options, a brand filter, saved choices and images.
- A loading state, because the data is embedded and there is nothing to wait for.
- Testing in Safari, Firefox and on a real phone. I tested in Chrome, including a 360px phone
  width and keyboard-only use.

## What I would do next

- Skip a single broken row instead of failing the whole list.
- Test on real devices and with real first-time buyers, then adjust the fit rules.
- Remove the unused Next.js scaffolding.
