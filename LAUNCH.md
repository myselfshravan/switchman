# Launch post draft

## X / Twitter

Work Chrome. Personal Brave. Same GitHub, same Google, different accounts. Every link opens in the wrong one.

So I built Switchman: a macOS browser picker that learns.

It watches which browser you pick and writes precise rules for you: by domain, path, Google `authuser`, even which app the link came from. Mixed domains keep asking.

Day one, it seeds itself from your Chrome and Brave history.

github.com/myselfshravan/switchman

## LinkedIn

**I stopped opening links in the wrong browser. Switchman learns where every link belongs.**

If you keep work in one browser and personal in another, you know the pain: the same GitHub, Google and Notion links, different accounts, and macOS sends every click to one default.

Switchman becomes your default browser and routes every link to the right real one:

- **Rules first.** An ordered `rules.json`, first match wins, every decision explained in the menu bar.
- **A picker when it doesn't know.** Pops up at your cursor; press 1–9 and you're done.
- **It learns.** Every choice is logged locally. The suggestion engine splits mixed domains by subdomain, path prefix, Google account (`authuser`) and source app until each part is at least 90% one browser, then proposes the rule.
- **It knows what it doesn't know.** Genuinely ambiguous domains stay on "always ask".
- **Day-one smart.** Imports your Chrome and Brave history to suggest rules before you click a single link.
- **One-key correction.** ⌃⌥⌘O re-opens the last link in the other browser and counts it against the rule that got it wrong.

Native Swift, menu-bar app, a CLI to explain any routing decision, 115 tests at 98.7% core line coverage. Open source, MIT.

https://github.com/myselfshravan/switchman
