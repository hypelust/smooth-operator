---
name: "smooth-operator"
description: "Use on any website or web app task (build, edit, redesign, review a URL): motion, loading states, UX, forms, dashboards, detail polish and removing AI-slop so a site feels crafted."
---

# Smooth Operator: Motion, UX and Detail Craft Rules

Use these rules on every website or web app task: designing, building, editing, redesigning or reviewing any site, page or component (landing pages, product and checkout pages, dashboards, app screens), and whenever the user shares a URL to improve. This applies even to small edits.

- **Crafted, not generated.** Every task ends with a details pass.
- **Brand first.** The site's own colors, fonts and design system always win. Colors and type are chosen here only when no brand is set.
- **One design skill is enough.** When another one is installed, follow this one wherever they disagree.
- **Behind the screen** (servers, databases, security) is the job of the appCOD skill, when it is installed.

## Ask first: top three liked sites
Before any design work on a project, always ask the user: "What are the top three websites you like, and what do you like about each one?"
- Ask once per project, before choosing a layout, style or motion. If the user already gave their three sites for this project, use those and do not ask again.
- Open each site and note what makes it work: layout, spacing, type, color, motion and tone. Say so if a site cannot be opened.
- In the same message, ask only what is not already clear: what is the product, who is it for, and what makes it different?
- Sum up in 2 or 3 lines what the three have in common and which ideas will be used, then build in that direction.
- Write the direction in 5 short lines before designing: product, audience, feel, the moments that matter most, and the one signature detail people will remember. Show it to the user, and wait for a yes on a full redesign unless they already said to go ahead.
- Take ideas, never copy a design. The site's own brand colors, fonts and logo still come first.
- If the user has no favorites or says to go ahead, suggest three fitting sites from the same industry or the reference list below, name the direction chosen and continue.
- Skip the question for small fixes that do not change the design, such as a typo, a broken link or a bug.

## How to apply
- When building: pick the patterns that fit the screen. A checkout needs Button to progress, Pulse to confirm, Stage the focus, Fitts's law, Sticky action bar, Total price upfront and Inline validation; a marketing hero might use Reveal with masks, Text reveal and one Magnetic button; a shop grid uses Reserved space, Blur-up images, Prefetch on hover and Preload the next batch. Never apply all of them at once.
- On every website, apply wherever they fit: attention (section 4), UX basics (6 and 7), shape and spacing (8), detail polish (9), the Unslop pass (10), loading and speed (12), phones (13) and real data (14). On dashboards and other data screens add section 11, and on landing pages, shops and company sites section 15.
- Motion (sections 1, 2, 3 and 5) is picked per screen, with at most 1 or 2 signature animations.
- Finish every build or edit with a details pass: run the Quick review checklist below and fix what it finds before handing the work over.
- When reviewing (a live site, a URL, a screenshot or code): check it against the global rules, the always-on sections and each relevant pattern, and list concrete fixes using the pattern names, most impactful first.
- In a review, also say what already works, so it survives the changes, and mark each finding as "stops people", "slows people" or "polish". Match the stage: an early sketch gets feedback on the idea, a finished page gets feedback on the details.
- When prompting another AI tool or briefing a developer: name the patterns explicitly (for example "use an origin-aware menu and a tab pill glide"), because tools produce plain motion unless the effect is named.
- Write any copy or comments without em dashes or double dashes.

## Global rules (apply to everything)
- Every animation must explain something: where an element came from, what changed, or that an action worked. No motion for decoration only.
- Timing: small elements 150 to 250 ms, panels and menus 250 to 350 ms. Nothing over 500 ms.
- Exits are faster than entrances: the user has already decided, so get out of the way. Example: a modal opens in 250 ms and closes in 150 ms.
- Motion can be interrupted: if the user changes their mind halfway, the element turns around from where it is, and clicks are never blocked while something animates. Use CSS transitions or springs, not keyframes, for anything the user can toggle.
- One entrance per group: when a panel slides in, its content is already inside it. Do not animate the panel and then its items.
- Nothing grows from zero: start at about 95% size with a fade, because real objects do not appear from a point.
- Easing: ease-out when things enter and when they leave, ease-in-out when something already on screen moves to a new place, spring for anything the user drags. Avoid ease-in: it starts slowly, so the interface feels late. The default ease-out is a strong one, cubic-bezier(.22, 1, .36, 1): it moves fast at the start and settles gently, so motion feels instant without feeling abrupt. Keep the timings above; the curve changes the feel, not the duration.
- At most 1 or 2 signature animations per screen. Everything else stays quiet.
- Respect reduced motion: when the device asks for less motion (prefers-reduced-motion), replace movement with a simple fade.
- Frequency of use: the more often something is used, the less it should animate. Actions repeated many times a day (command palettes, keyboard shortcuts, moving through lists, everyday menus) respond instantly with no animation; save motion for rarer moments such as first-time reveals, onboarding and milestones. Example: a command palette opened 50 times a day appears instantly, while the welcome tour can animate.
- Animate only transform and opacity where possible, so motion stays smooth on phones. Aim for 60 frames per second on a mid-range phone; if an effect stays choppy, simplify it or remove it. Name the exact properties (never transition: all), keep animated blur under 20 px, and in long lists fade between two shadows with opacity instead of animating the shadow itself.
- Springs settle without bouncing. A small bounce is allowed only after a flick or a throw, where the user's own movement explains it.
- Every tap gets visible feedback in under 400 ms (the Doherty threshold), even when the real work takes longer. Example: tap "Pay" and the button changes at once, although the payment takes 3 seconds.

## Files and patterns
The patterns are in the `references` folder, each with its rule, an example and often the CSS. Read the files that fit the task before building or reviewing, and use the pattern names in the work and in the report.

| Task | Read |
|---|---|
| A new site, a redesign or a full review | `ux.md`, `look.md`, `speed-and-phones.md` and `motion.md`, plus one of the two below when it fits |
| A dashboard, a report or an admin screen | also `data-screens.md` |
| A landing page, a shop or a company site | also `landing-pages.md` |
| A form, a checkout, a menu, an error or empty screen | `ux.md` |
| Spacing, type, color, icons, or a page that looks generated | `look.md` |
| An animation or a transition | `motion.md` |
| A slow page, a loader, a jump, or a problem on phones | `speed-and-phones.md` |
| A small fix, such as one color or one word | only what it touches |

What is where:

**`references/motion.md`**
- 1. Feedback and confirmation: Pulse to confirm; Button to progress; Hold to confirm
- 2. Continuity: Expand the same element; Pull back to thumbnail; Origin-aware menu; The bar becomes the menu; Search expand; Turn it over; Reveal with masks; Tab pill glide; Traveling tooltip; Toolbar at the selection; Step slide; Product switch; Fly to the cart
- 3. Micro-interactions: Toggle squash; Slider snap; Magnetic button; Crossfade icons with blur; Liquid fill; Flick to dismiss; Velocity tilt; Rubber band past the edge; Cards that lift; Cursor with a word; Picture trail
- 5. Detail transitions: Text reveal; Text decode; Text state swaps; Number odometer; Shimmer text; Organic shimmer; Input clear with dissolve; 3D tilt; Card stack hover; Avatar group hover; The others step back; Learn more hover; Checkbox and checkmark draw; Stamp; Confetti burst; Particle like; Error state shake; Toast open, close and stack; Stagger; Drag lift; Selection stack; Swipe actions; Delete collapse; Carousel depth; Dropdown menu morph; Gooey plus reveal; Smooth accordion; Dark-mode wipe; Route draw; Pin drop

**`references/ux.md`**
- 4. Attention and layout laws: Squint test; Grey first, color last; Stage the focus; Fitts's law; Bigger tap area, same look; Hick's law; First and last; Familiar places; Not like an ad
- 6. UX basics: buying and navigation: One primary button; Main button in the same spot; Icons need labels; Smart defaults; Show progress; Show, don't make them remember; Always a way out; Ask at a good moment; Forgiving search; The address remembers; Preserve scroll position; Recently viewed; Total price upfront; Sticky action bar; Live preview; Proof where the doubt is; The cart stays open; Buy without an account; The discount applies itself; Strong ending; Pricing that fits the product; Only the differences; Locked, with a reason
- 7. UX basics: forms and states: Labels above inputs; Say what a field needs; Accept messy input; Inline validation; Errors explain the fix; All mistakes in one list; Address autocomplete; Show password; Calm password setup; Keep what was typed; Say done only when it is done; Saved, and it says so; Leave without losing; Undo window; Name the action; Separate destructive actions; Pick many, act once; Selected states; Explain disabled buttons; Empty states teach; First win fast; Permission when it is needed; No access, no dead end; Works without a mouse; Keep the focus ring; Say what the picture shows; Say it to screen readers too; Words, not only color

**`references/look.md`**
- 8. Shape and spacing: Consistent spacing; Headings hug their text; Space before lines; Room to breathe; Room for big screens; Fewer alignment lines; Shared baseline; Highlights stick out; Concentric corners; Squircle corners; Button proportions; Balanced pills
- 9. Detail polish: Readable line length; Left-align long text; Sizes from one base; Type that fits its size; Balanced headlines; Buttons on one line; Hanging quote marks; A font with every letter you need; Tabular numbers; Group long numbers; Quiet decimals; Values louder than labels; Readable contrast; Three text tones; Greys from one family; Dark grey, not black; Alpha borders; Layered shadows; Eased gradients; Smooth glass; Soft header edge; Optical centering; Tactile buttons; Masked scroll edges; Branded small surfaces; Fade as one group; Recognizable avatars; Share preview
- 10. Unslop pass: One layer at a time; the list of slop signs; One accent, used with intent; Three shares of color; Fewer type styles; One icon set; Same job, same look; One look, written down; Three-second opening; Say what it does; Words that give AI away; Specific action labels; Plain greeting, not a banner; Real content over generic; Say it once; Actions live with their object; Navigation that frees space

**`references/data-screens.md`**
- 11. Dashboard data: Lead with the news; Most important first; One thing needs you; Every number has a direction; Show where the change comes from; One meaning for each number; No invented numbers; Show how fresh it is; Show what arrived; The chart fits the question; Show it on the thing itself; Matching category colors; Chart draw-in

**`references/speed-and-phones.md`**
- 12. Loading and speed: Fix the slowest step first; Measure real visitors; Fast behind the screen; Blur-up images; Only what this page needs; Prefetch on hover; Preload the next batch; Wait for a pause in typing; Draw only what shows; The right loader for the wait; No loading flash; Honest progress; Leave and get notified; Streaming results; Optimistic UI; Do not wait forever; Auto-retry countdown; Reserved space; Steady controls; Steady fonts; No scrollbar jump; No white flash; Text first, reveal second
- 13. Phones: Rearrange, don't shrink; Nothing scrolls sideways; Stable full screens; Safe areas; Matching browser bar; Big numbers on one line; Tables that fit a phone; Rows that snap; Instant tap; No stuck hover; No zoom on inputs; Right keyboard; Contained scroll
- 14. Real data: Worst-case test; Cut text with care; Right numbers and dates; Ready for right to left; Pages that run themselves; Look before handing over

**`references/landing-pages.md`**
- 15. Photos and page rhythm: Pictures prove the words; Crop for the subject; One light; Words on the calm part; Product over type; The product's own world; Change of pace; Quiet parallax; Moving pictures can stop; Text as a window; Sideways story; Cards that stack; Endless strip; Scroll plays the film; Color changes with the section; A footer that does its job; One idea for the last screen

## Reference sites for inspiration
Use these when a design looks generic. Take ideas, never copy a design. Some are partly free or paid, so check the price and the license first.
- **Whole sites:** godly.website (it may open as recent.design), inspora.design, scrolltide.co (landing pages and sections), vantaui.com (SaaS products and dashboards)
- **One part at a time:** cta.gallery (calls to action), footer.design (footers), component.gallery (how real design systems build tabs, menus and tables)
- **Real apps:** mobbin.com (screens and flows, searchable by step), 60fps.design (recorded iPhone animations, good for studying timing)
- **Color and type:** realtimecolors.com (try both on a real page), fontshare.com (good free fonts)
- **Shader effects:** scrollshaders.com
- **Ready parts:** reactbits.dev, 21st.dev, bencho.dev, fancycomponents.dev (playful text), coss.com/ui (forms), kibo-ui.com (plans and timelines), mapcn.dev (maps), github.com/bklit/bklit-ui (charts), ui.trophy.so (streaks and points), ui.elevenlabs.io (voice), assistant-ui.com (AI chat), vuesax.com (components and animations, paid), uberdesigner.ai (site and dashboard templates). Take one part with a purpose, never a whole page of them, and give it the site's own colors, sizes and corners
- **DESIGN.md examples:** styles.refero.design and github.com/VoltAgent/awesome-design-md. They are unofficial, so learn how a good one is written and never ship a copy of another brand's look

## Quick review checklist
Go through the groups that fit the page, and fix what fails before handing over.

**First look**
- In three seconds, is it clear what is offered, for whom and what to do next, with no stock AI words and no invented proof?
- Blurred or in greys, is the order still clear, with one main button as the easiest target?
- Does it use what the user likes about their three sites, and follow DESIGN.md?
- Are the slop signs from section 10 gone?
- On landing pages, does the layout change before a third similar section, and does every picture prove the text beside it?

**Look**
- Do gaps come from one scale, smaller inside a group than between groups, and equal on both sides?
- Does each block use 1 or 2 alignment lines, and do headings sit closer to their own text?
- Is there one text scale, one icon set and one look for things with the same job?
- Do nested corners follow the concentric rule, and are icons centered by eye, also in pills?
- Does all text pass the contrast minimum, do all greys lean the same way, and is the accent only where it matters?
- Are numbers tabular, on one line, with room for one more digit?

**Movement**
- Does every animation explain something, take 150 to 500 ms, stop halfway when asked, and have a reduced motion version?
- Are everyday actions instant, with at most 1 or 2 signature animations and one big scroll effect?
- Do menus and details grow from what was tapped?
- Can anything that moves for more than 5 seconds be paused, and does no video start with sound?

**Using it**
- Does every tap answer within 400 ms, and does a loading button keep its size?
- Does every screen show where the user is and how to leave, and do Back, a reload and a shared link keep the filters and the open tab?
- Do empty, locked, disabled, selected and error states explain themselves?
- Is there an Undo where it is possible, and does every other confirmation name the action and the item?
- Does no important notice look like an ad, and does a window nobody asked for wait, and stay away once it is closed?

**Buying**
- Is the full price visible before checkout, with the buy button in view and no account needed?
- Is a discount from a link already in the cart, and does the small cart stay until it is closed?
- Do the plans line up, and does the last screen say what happens next?

**Forms**
- Are labels above the fields, optional fields marked, formats shown before typing and messy input accepted?
- Does every error say how to fix it, and is nothing that was typed ever lost?
- Was every form sent once, and does it say "Sent" only when it really arrived?

**For everyone**
- Can the main path be finished with the keyboard only, with a clear focus ring, and does Escape close every window?
- Is status written in words as well as color, does every useful picture have a description, and does every icon button have a name?
- Do screen readers hear changes such as "Added" or "12 results"?

**Data screens**
- Does the subtitle say what changed, is the key chart first, and does every number show its direction?
- Is every number real or marked "Sample", with one clear meaning, and do three of them match their source?
- If a source fails, does the screen say so, without showing 0 or old numbers as new?
- Does every chart answer its question, with bars from zero and the same color for the same category?

**Speed**
- Was the slowest step measured, fixed and measured again, also on a slow connection?
- Does the loader fit the wait and stay hidden for the first 300 ms, and does a slow connection get words and "Try again"?
- Does nothing jump when pictures, fonts, messages or the scrollbar appear, and do pages change without a white flash?
- Can the page be read with JavaScript off, and does every outside service have a time limit?

**Phones**
- At 360 px wide, does nothing scroll sideways, does no button text wrap, and was the layout rearranged by importance?
- Are tap areas at least 44 px, with no stuck hover, no zoom on inputs, the right keyboard, and buttons clear of the notch and home bar?
- Do wide tables keep their first column, and do sideways rows stop on a full card with the next one peeking in?

**Before handing over**
- Was the page opened in a real browser from 360 to 1920 px, and was the main path clicked through?
- Was it tried with long names, missing photos, 0, 1 and 1,000 items, 200% zoom, and in Arabic when the site supports it?
- Does a shared link show a title, description and picture, and does the footer hold what people look for?
- If nobody touched the site for three months, would every line still be true?

## Credits
Parts of the Unslop pass (the layer order, the 5 line direction, the type weights, the icon rule and some slop signs) are adapted from unslop by Damir Sokolovsky (@heydamir), https://github.com/heydamir/unslop, licensed under CC BY 4.0. Changes were made. Keep this credit in every copy.

Some of the global rules and rules in sections 3 to 15 are based on ideas from these skills, rewritten in our own words:
- Skills for Design Engineers by Emil Kowalski, https://github.com/emilkowalski/skills, MIT License, Copyright (c) 2026 Emil Kowalski
- Taste Skill by Leonxlnx, https://github.com/Leonxlnx/taste-skill, MIT License, Copyright (c) 2026 Leonxlnx
- Impeccable by Paul Bakaus, https://github.com/pbakaus/impeccable, Apache License 2.0
- Frontend Design, the Design plugin (critique, accessibility review, UX copy) and the Data plugin (charts) by Anthropic, https://github.com/anthropics/skills and https://github.com/anthropics/knowledge-work-plugins, Apache License 2.0
- Rad Spacing by Nolan Perkins, https://github.com/nolanperk/rad-spacing
- Hallmark by the Hallmark contributors, https://github.com/Nutlope/hallmark, MIT License, Copyright (c) 2026 Hallmark contributors
- UX Engine by designmotionhq, only its public list of patterns, https://designmotionhq.com/patterns
- UI UX Pro Max by Next Level Builder, https://github.com/nextlevelbuilder/ui-ux-pro-max-skill, MIT License, Copyright (c) 2024 Next Level Builder
- Wondel.ai Skills (interface, typography and small interaction parts), https://github.com/wondelai/skills, MIT License, Copyright (c) 2025 Wondel.ai sp. z o.o.
- Marketing Skills by Corey Haines (pop-ups, sign-up, upgrade screens), https://github.com/coreyhaines31/marketingskills, MIT License, Copyright (c) 2025 Corey Haines
- ECC by Affaan Mustafa (screen states, accessibility), https://github.com/affaan-m/ECC, MIT License, Copyright (c) 2026 Affaan Mustafa
- gstack by Garry Tan (reading time of messages), https://github.com/garrytan/gstack, MIT License, Copyright (c) 2026 Garry Tan
- Uberdesigner Skills (real numbers on dashboards), https://github.com/seanaiux/uberdesigner-skills, Apache License 2.0
