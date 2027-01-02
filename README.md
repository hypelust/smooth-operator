# Smooth Operator

A skill for Claude that makes websites and web apps feel crafted, not generated.

![Two versions of the same landing page. Before: purple gradient, emoji, an AI badge and a hype headline. After: a plain headline, one green button and the real invoice screen.](assets/before-after.webp)

*Same made-up product, two versions built for this page. Rules used on the right: Say what it does, One accent used with intent, Real content over generic, Words not only color, Tabular numbers, Space before lines.*

Smooth Operator gives Claude a set of named rules for motion, loading states, UX, forms, phones, dashboards, photos and the small visual details, plus an "Unslop" pass that strips out the usual tells of AI-generated design. It applies to every website task: building, editing, redesigning or reviewing a page, a component or a live URL.

## What it does

- **Asks for direction first.** It asks for the top three websites you like and what you like about them, then writes a 5 line direction before designing.
- **Picks motion per screen.** It chooses the patterns that fit each screen, with strict timing and easing rules and at most 1 or 2 signature animations, so nothing moves just for decoration.
- **Applies the always-on basics.** UX basics, spacing, detail polish, loading and speed, phone fixes, real data checks and the Unslop pass go into every site.
- **Makes slow apps fast.** It measures first and fixes the slowest step: database searches, requests that wait for each other, files sent too big, code the page does not need, and work that can wait until after the reply.
- **Adds dashboard rules on data screens.** Lead with what changed, put the key chart first, and give every number a direction and a source.
- **Avoids pages that go out of date.** Every block should fill itself from content you already publish, so nothing needs updating by hand.
- **Keeps the brand first.** It never replaces a site's own colors or fonts. It removes the generic patterns around them, and picks colors and type only when no brand is set.
- **Works for everyone.** The page can be used with a keyboard only, pictures have descriptions, contrast is measured and moving things can be paused.
- **Keeps later pages matching.** It writes the approved look into a DESIGN.md file in your project and follows it on every later change.
- **Looks before handing over.** Claude opens the page in a real browser, checks it from phone to desktop width and clicks through it.
- **Ends with a checklist.** Every build or edit finishes with a quick review checklist, so the result is checked before it's handed over.
- **Names every pattern.** You can ask for one by name, and when Claude briefs another AI tool or a developer, it names the patterns so they actually get built.

## What's inside

The skill has 250 named patterns. Each one has a one-line rule and a concrete example, and many include a CSS snippet or build hint.

| Section | Covers | Patterns |
|---|---|---|
| Global rules | Timing, easing, reduced motion, frequency of use, the 400 ms response rule | |
| 1. Feedback and confirmation | Pulse to confirm, Button to progress, Hold to confirm | 3 |
| 2. Continuity | Expand the same element, Origin-aware menu, The bar becomes the menu, Fly to the cart, Product switch and more | 14 |
| 3. Micro-interactions | Toggle squash, Magnetic button, Flick to dismiss, Rubber band past the edge, Cards that lift, Cursor with a word and more | 11 |
| 4. Attention and layout laws | Stage the focus, Fitts's law, Hick's law, Doherty threshold, Squint test, Grey first, color last, Familiar places and more | 9 |
| 5. Detail transitions | Number odometer, Dark-mode wipe, Smooth accordion, Delete collapse, Route draw, The others step back and more | 30 |
| 6. UX basics: buying and navigation | Sticky action bar, One primary button, Total price upfront, Buy without an account, The discount applies itself, The cart stays open, Ask at a good moment, The address remembers, Strong ending and more | 23 |
| 7. UX basics: forms and states | Labels above inputs, Errors explain the fix, Say done only when it is done, All mistakes in one list, Pick many, act once, Works without a mouse, Say it to screen readers too, Permission when it is needed, Readable contrast and more | 32 |
| 8. Shape and spacing | Concentric corners, Space before lines, Button proportions, Headings hug their text, Room to breathe, Room for big screens and more | 14 |
| 9. Detail polish | Tabular numbers, Optical centering, Layered shadows, Sizes from one base, Greys from one family, Values louder than labels, A font with every letter you need, Smooth glass and more | 24 |
| 10. Unslop pass | A list of slop signs to remove, plus One layer at a time, Three shares of color, Say what it does, Words that give AI away, One look, written down and more | 17 |
| 11. Dashboard data | Lead with the news, Most important first, Every number has a direction, One thing needs you, The chart fits the question, Show how fresh it is, Matching category colors and more | 11 |
| 12. Loading and speed | Fix the slowest step first, Find it fast, Ask together, Do not wait forever, Only what this page needs, Optimistic UI, The right loader for the wait and more | 28 |
| 13. Phones | No stuck hover, Instant tap, No zoom on inputs, Right keyboard, Tables that fit a phone, Rows that snap, Big numbers on one line and more | 11 |
| 14. Real data | Worst-case test, Ready for right to left, Pages that run themselves, Look before handing over and more | 6 |
| 15. Photos and page rhythm | Pictures prove the words, Crop for the subject, One light, Quiet parallax, big scroll effects such as Text as a window and Cards that stack, footers and more | 17 |

It also includes a short list of reference sites for inspiration and a quick review checklist.

## Install

### Claude app (claude.ai and desktop)

1. [Download smooth-operator.zip](https://github.com/hypelust/smooth-operator/releases/latest/download/smooth-operator.zip). There is no need to unzip it.
2. Open **Plugins** (claude.ai/plugins), choose **Add**, then **Upload plugin** (some menus say **Upload skill**), and select the zip.
3. Make sure it's turned on. Claude then uses it on website tasks by itself, or you can type `/` in a chat and pick it.

Some accounts still show this under Customize instead of Plugins. On Team and Enterprise plans, an owner may need to allow skills first.

### Claude Code

Get the repo, then copy the inner `smooth-operator` folder (the one with `SKILL.md` in it) into your personal skills folder:

```bash
git clone https://github.com/hypelust/smooth-operator.git
mkdir -p ~/.claude/skills
cp -r smooth-operator/smooth-operator ~/.claude/skills/
```

To share it with a team through a project instead, put the inner folder in `.claude/skills/` inside the repository.

### Other AI tools

`smooth-operator/SKILL.md` is plain Markdown. You can paste it into any tool that takes custom instructions or project rules.

## How to use

Work on websites as usual and the skill applies itself. For example:

- "Build a landing page for my coffee brand."
- "Review https://example.com and list what to fix, most important first."
- "Redesign this checkout so more people finish it."
- "Unslop this dashboard."

Tip: you can ask for any pattern by name, for example "use an origin-aware menu and a tab pill glide".

## Principles

- **Every animation must explain something:** where an element came from, what changed, or that an action worked.
- **Timing:** small elements take 150 to 250 ms, panels 250 to 350 ms, and nothing goes over 500 ms.
- **Reduced motion:** when the device asks for less motion, movement becomes a simple fade.
- **Fast response:** every tap gets visible feedback in under 400 ms.
- **Frequency of use:** the more often something is used, the less it should animate.

## Works well with

- [SEO Scout](https://github.com/hypelust/seo-scout), for getting found on Google and in AI answers.
- [Ads That Stick](https://github.com/hypelust/ads-that-stick), for social media ads people remember.
- [Boost Your Mac](https://github.com/hypelust/boostyourmac), for a clean and quick Mac without a paid cleaner app.

## Contributing

Suggestions are welcome through issues and pull requests. Keep the format the skill uses: a pattern name, a one-line rule and a concrete example, plus a CSS snippet or build hint where it helps.

## Credits

Parts of the Unslop pass are adapted from [unslop](https://github.com/heydamir/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes were made.

Other rules are based on ideas from these skills, rewritten in our own words:

- [Skills for Design Engineers](https://github.com/emilkowalski/skills) by Emil Kowalski, MIT License
- [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx, MIT License
- [Impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus, Apache License 2.0
- [Frontend Design](https://github.com/anthropics/skills) and the [Design plugin](https://github.com/anthropics/knowledge-work-plugins) by Anthropic, Apache License 2.0
- [Rad Spacing](https://github.com/nolanperk/rad-spacing) by Nolan Perkins
- [Hallmark](https://github.com/Nutlope/hallmark) by the Hallmark contributors, MIT License
- [UX Engine](https://designmotionhq.com/patterns) by designmotionhq, only its public list of patterns
- [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) by Next Level Builder, MIT License

## License

MIT. See [LICENSE](LICENSE). The parts adapted from unslop stay under CC BY 4.0, so keep the credits above in any copy.
