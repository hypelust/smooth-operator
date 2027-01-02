---
name: "smooth-operator"
description: "Use on any website or web app task (build, edit, redesign, review a URL): motion, loading states, UX, forms, dashboards, detail polish and removing AI-slop so a site feels crafted."
---

# Smooth Operator: Motion, UX and Detail Craft Rules

Use these rules on every website or web app task: designing, building, editing, redesigning or reviewing any site, page or component (landing pages, product and checkout pages, dashboards, app screens), and whenever the user shares a URL to improve. This applies even to small edits. Every task ends with a details pass, so the result looks crafted, not generated. This is the only design skill needed for websites: when another design skill is installed, follow this one wherever they disagree. The site's own design system still applies. These rules decide how things move, respond, guide attention and how the small visual details are finished. Brand first: they never replace a site's own brand colors or fonts. The Unslop pass (section 10) removes generic AI patterns around the brand, and chooses colors and type itself only when no brand is set.

## Ask first: top three liked sites
Before any design work on a project, always ask the user: "What are the top three websites you like, and what do you like about each one?"
- Ask once per project, before choosing a layout, style or motion. If the user already gave their three sites for this project, use those and do not ask again.
- Open each site and note what makes it work: layout, spacing, type, color, motion and tone. Say so if a site cannot be opened.
- In the same message, ask only what is not already clear: what is the product, who is it for, and what makes it different?
- Sum up in 2 or 3 lines what the three have in common and which ideas will be used, then build in that direction.
- Write the direction in 5 short lines before designing: product, audience, feel, the moments that matter most, and the one signature detail people will remember. Show it to the user, and wait for a yes on a full redesign unless they already said to go ahead.
- Take ideas, never copy a design. The site's own brand colors, fonts and logo still come first.
- If the user has no favorites or says to go ahead, suggest three fitting sites from the same industry or the reference list at the end of this skill, name the direction chosen and continue.
- Skip the question for small fixes that do not change the design, such as a typo, a broken link or a bug.

## How to apply
- When building: pick the patterns that fit the screen. A checkout needs Button to progress, Pulse to confirm, Stage the focus, Fitts's law, Sticky action bar, Total price upfront and Inline validation; a marketing hero might use Reveal with masks, Text reveal and one Magnetic button; a shop grid uses Reserved space, Blur-up images, Prefetch on hover and Preload the next batch. Never apply all of them at once.
- On every website, always apply wherever they fit: the UX basics (sections 6 and 7), shape and spacing (section 8), detail polish (section 9), the Unslop pass (section 10), loading and speed (section 12), phones (section 13) and real data (section 14). On dashboards and other data screens, also apply section 11. On landing pages, shops and company sites, also apply section 15. Motion patterns (sections 1 to 5) are picked per screen, with at most 1 or 2 signature animations.
- Finish every build or edit with a details pass: run the Quick review checklist at the end of this skill and fix what it finds before handing the work over.
- When reviewing (a live site, a URL, a screenshot or code): check it against the global rules, the always-on sections and each relevant pattern, and list concrete fixes using the pattern names below, most impactful first.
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
- Animate only transform and opacity where possible, so motion stays smooth on phones. Aim for 60 frames per second on a mid-range phone; if an effect stays choppy, simplify it or remove it. Name the exact properties (never transition: all), keep animated blur under 20 px, and fade between two shadows with opacity instead of animating the shadow itself.
- Springs settle without bouncing. A small bounce is allowed only after a flick or a throw, where the user's own movement explains it.
- The UI must respond in under 400 ms (Doherty threshold). If the real work takes longer, show progress immediately.

## 1. Feedback and confirmation

**Pulse to confirm**
Rule: confirm success on the element the user touched, not with a separate pop-up.
Example: tap "Save", the button pulses once and shows a check mark for 1 second, then returns to "Save".

**Button to progress**
Rule: when an action takes time, the button itself becomes the progress indicator.
Example: tap "Download", the button stretches into a progress bar, fills, then turns back into a button with a check.
The button keeps its size: the label and the spinner share one place and only one of them shows, so nothing beside it moves. Use aria-disabled="true" and ignore more taps instead of disabled, because a disabled button loses the keyboard's place.
CSS: .btn { display: inline-grid; } .btn > * { grid-area: 1 / 1; place-self: center; } .btn .wait { opacity: 0; } .btn[aria-disabled="true"] .label { opacity: 0; } .btn[aria-disabled="true"] .wait { opacity: 1; }

**Hold to confirm**
Rule: dangerous actions need a press and hold, not a single tap.
Example: hold "Delete" for 1.5 seconds, a fill sweeps across the button; let go early and the fill drains back and nothing happens.

## 2. Continuity (the user always knows where things came from)

**Expand the same element**
Rule: open details by growing the element that was clicked, never by opening an unrelated pop-up.
Example: tap a product card, the card itself expands into the full product view; close it and it shrinks back into its spot.
Build hint: shared element transitions (View Transitions API, a FLIP animation, or a shared layoutId in Framer Motion).

**Pull back to thumbnail**
Rule: an open photo closes by dragging it. It follows the finger exactly and shrinks a little as it moves; let go and it flies back into the thumbnail it came from.
Example: pull a product photo down, the page behind starts to show, release and the photo lands back in its spot in the gallery. Keep the "x" and the Escape key for everyone who does not drag.

**Toolbar at the selection**
Rule: controls appear next to what the user just selected, not in a fixed bar far away. Keep them clear of the selected text and inside the screen.
Example: select "Launch next Friday" and a small bar with bold, italic and link opens just above those words.

**Origin-aware menu**
Rule: menus and popovers grow out of the button that opened them.
Example: click the "..." button at the top right, the menu scales open from that corner, not from the center of the screen.
Build hint: set the transform origin to the trigger's position, for example .menu { transform-origin: top left; } for a menu opened from a button at its top left.

**The bar becomes the menu**
Rule: on a company or portfolio site the small menu bar grows into the menu panel, wider first and then taller, so it feels like one object. Inside there are only the links, big enough to be the design.
Example: a dark pill with the logo and "Menu" sits at the bottom. Tap it: in the first 150 ms it gets wider, then it rises, and Home, Work, About and Contact show at 36 px or more. "Menu" turns into "Close" in the same spot. On closing it goes down first, then gets narrow, and faster.
Take out what the links do not need: a "Navigation" label, a line of text under each link, icons, a "New" badge and a second button.
CSS: @property --x { syntax: "<length-percentage>"; inherits: true; initial-value: 0px; } and the same for --y. .menu { --x: 20%; --y: calc(100% - 56px); clip-path: inset(var(--y) var(--x) 0 round 28px); transition: --y 180ms cubic-bezier(.22, 1, .36, 1), --x 160ms cubic-bezier(.22, 1, .36, 1) 100ms; } .menu.open { --x: 0px; --y: 0px; transition: --x 220ms cubic-bezier(.22, 1, .36, 1), --y 300ms cubic-bezier(.22, 1, .36, 1) 80ms; } .menu .bar { height: 56px; margin-inline: var(--x); }
The panel keeps its full size and only its visible window changes, so no text is squeezed. The links are inert while it is closed, and Escape closes it. With reduced motion it opens at once. In an app where the menu opens all day, use a plain one.

**Search expand**
Rule: the search icon becomes the search field.
Example: tap the magnifier, it unrolls sideways into a text field with the cursor ready; nearby items slide aside to make room.

**Tab pill glide**
Rule: the active tab highlight travels between tabs instead of jumping.
Example: switch from "Monthly" to "6 Months", the pill's front edge leads and the back edge catches up, like it is being pulled.
On a phone tab bar the marker can be a pill, an underline, a small dot, or the active tab opening to show its name. Pick one, and hide the other names only when their icons are universal.

**Traveling tooltip**
Rule: in a row of buttons, one tooltip slides from button to button instead of closing and opening again. The first one waits a moment before it appears; the next ones show at once.
Example: hover "Copy", then "Share", and the same bubble glides over while its text changes to "Share with team".

**Step slide**
Rule: inside a panel or multi-step flow, the next step slides in from the right with a light blur that clears as it lands, and going back slides the other way (mirrored on right to left sites).
Example: pick a payment method, the amount screen slides in; tap back and the list returns from the left.

**Fly to the cart**
Rule: people miss a change that happens away from where they are looking, so connect the tap to the place that changed.
Example: tap "Add to cart", a small copy of the photo travels to the cart icon in about 400 ms, and the count goes from 1 to 2 as it lands. The item is really added at the tap, not after the animation. With reduced motion, the cart icon pulses once instead.

**Turn it over**
Rule: when a thing has a real back, flip it to show that side, instead of opening a new window. Use it only for objects people know have two sides.
Example: tap "Show code" on a payment card and the card turns to its back with the security code; a loyalty card turns to show its barcode.
CSS: .card { transform-style: preserve-3d; transition: transform 400ms cubic-bezier(.22, 1, .36, 1); } .card.back-up { transform: rotateY(180deg); } .side { backface-visibility: hidden; } .side.back { transform: rotateY(180deg); }
It turns on a tap, never only on hover, and the side facing away gets the inert attribute, so the keyboard and screen readers skip it.

**Product switch**
Rule: choosing another flavor, color or scent changes the product and the color around it in one move, in the direction of the choice. The name, price and button stay in their places.
Example: go from strawberry to lime, the red can slides out left, the green can follows from the right, and the panel behind turns from red to green in about 350 ms.
Preload the next picture, so the new product never arrives after its color. Check that the text is readable on every color.

**Skeleton handoff**
Rule: loading placeholders turn into the real content in place, with no hard swap.
Example: grey shimmer bars sit where the text will be; as data arrives the shimmer sweeps once and reveals the real text in the same spot.

**Reveal with masks**
Rule: new content appears from behind a shape, not by popping in.
Example: a hero image is revealed by a wipe from left to right, as if a curtain opens.

## 3. Micro-interactions (feel and personality)

**Toggle squash**
Rule: switches feel physical.
Example: the knob stretches into an oval while it slides, then lands round on the other side.

**Slider snap**
Rule: a slider with fixed settings can be released anywhere and glides to the nearest one, with the name of the setting shown. It also works with the arrow keys.
Example: let go between 2 and 3 on a 5 step quality slider, the knob settles on 3 and the label reads "Medium".

**Magnetic button**
Rule: key call-to-action buttons react to the cursor before the click (desktop only, never on touch).
Example: move the mouse near "Buy now", the button leans a few pixels toward the cursor and its label leans a bit further.

**Crossfade icons with blur**
Rule: when an icon changes state, blend it instead of snapping.
Example: "Play" turns into "Pause" with a quick blur fade and a slight scale (the old icon shrinks a little as it blurs out while the new one grows into place), never an instant swap.

**Velocity tilt**
Rule: dragged elements react to how fast they move.
Example: drag a chat bubble or card quickly, it tilts in the direction of travel; slow down and it straightens.

**Flick to dismiss**
Rule: a dragged sheet, toast or card follows the finger exactly, and closes on a long drag or a quick flick. It leaves the same way it came in, and springs back if the user lets go early.
Example: a cart sheet that slid up from the bottom closes with a short fast swipe down, without dragging it halfway.

**Rubber band past the edge**
Rule: scrolling or dragging past the end stretches a little, then bounces back.
Example: pull past the top of a list, it stretches, then springs back instead of hitting a hard wall. The bounce tells the user they reached the end and the app did not freeze.
Build hint: phones already do this for normal page scrolling, so leave that native; build it only for custom drawers, carousels and sliders.

**Liquid fill**
Rule: celebratory actions can feel rewarding, used sparingly.
Example: tap the heart, it fills like a glass of liquid, sloshes once, then settles.

**Cards that lift**
Rule: a card that can be clicked grows by only 1% under the mouse, its shadow gets a little deeper, and the move starts at once. At 5% it jumps at the reader.
Example: on Apple's store page, checked in January 2027, a 400 px wide product card grows 2 px on each side in 0.3 seconds.
CSS: .card { box-shadow: 2px 4px 12px rgb(0 0 0 / .08); transition: transform 300ms cubic-bezier(0, 0, .5, 1), box-shadow 300ms cubic-bezier(0, 0, .5, 1); } @media (hover: hover) and (pointer: fine) { .card:hover { transform: scale(1.01); box-shadow: 2px 4px 16px rgb(0 0 0 / .16); } } With reduced motion only the shadow changes.
One frame in, this curve has done 10% of the move and ease-in-out less than 1%, so it feels instant. Give all cards of a kind the same move, never together with 3D tilt. A box that leads nowhere does not move.

**Cursor with a word**
Rule: over a picture or a row that can be dragged, a small label follows the mouse and says what a click does. Only with a real mouse, and only where the picture does not say it already.
Example: over a photo in a gallery the label reads "View", over a sideways row it reads "Drag".
The normal cursor stays, the label never catches the click (pointer-events: none), and the link still has its own readable name.

**Picture trail**
Rule: in a calm, empty area pictures appear along the path of the mouse and fade away. Only for people who sell with pictures, such as photographers, studios and fashion, and once per site.
Example: on a photographer's first screen a new photo appears every 80 px the mouse travels, at most 6 at once, and each one fades within half a second.
It never covers the headline or a button. On phones the same photos show as a normal row.

## 4. Attention and layout laws

**Stage the focus**
Rule: when one thing matters, dim or blur everything else.
Example: when checkout opens, the page behind darkens and softly blurs so the only bright thing is the payment form.

**Fitts's law**
Rule: the most used and most important buttons are the biggest and the easiest to reach.
Example: on mobile the "Buy now" button is full width and sits in the thumb zone at the bottom, not as a small link at the top.
Landing pages: make the main button bigger than feels normal, for example 56 px high with 18 to 20 px text, because it is the one thing the page exists for.

**Bigger tap area, same look**
Rule: small controls get an invisible tap area larger than the visible icon, at least 44 by 44 px on touch, without overlapping the next control.
Example: the "x" that closes a banner looks 16 px wide but responds anywhere inside a 44 px square.
CSS: .icon-btn { position: relative; } .icon-btn::after { content: ""; position: absolute; inset: 50% auto auto 50%; width: 44px; height: 44px; transform: translate(-50%, -50%); }

**Hick's law**
Rule: fewer choices lead to faster decisions.
Example: show one clear plan with one button instead of four plans with six buttons; put extras behind "More options".
Settings: show the few that most people change, and say how many are hidden. Example: an export panel shows resolution and frame rate, then "Advanced, 11 more".

**Familiar places**
Rule: people learned how websites work on other websites, so put things where they expect them. Be original in the look, not in how it works.
Example: the logo top left goes home, the cart sits top right, links look like links, and the "x" closes. On right to left sites the sides swap.

**First and last**
Rule: people remember the first and the last item of a list best, so the strongest ones go there and the weakest go in the middle.
Example: a tab bar starts with "Home" and ends with "Account"; a list of benefits opens with the best one and closes with the second best.

**Doherty threshold**
Rule: every tap gets visible feedback in under 400 ms.
Example: tap "Pay", the button changes state instantly even if the payment takes 3 seconds to finish.

**Squint test**
Rule: blur your eyes or the screenshot; the most important thing, the second one and the main groups must still be clear, in that order.
Example: on a blurred pricing page the recommended plan and its button still stand out; if every card looks equal, the hierarchy needs work.

**Grey first, color last**
Rule: build the screen in greys until the order is clear, then add the one accent. Color should underline an order that already works, not create it.
Example: in greys the price and the "Book" button already lead the card, because of their size, weight and the space around them. The brand green then goes on the button only.
Check: put html { filter: grayscale(1); } on a finished page for a moment. If you no longer know where to look first, fix the sizes and spaces, not the colors.

## 5. Detail transitions (name them, or AI tools skip them)

These small transitions separate a crafted interface from a generated one. AI builders rarely add them unless they are named, so name the ones you want in the prompt or brief. Pick a few per screen; the 1 or 2 signature animation limit still applies.

**3D tilt**
Rule: hero cards and feature images tilt slightly toward the cursor on hover (desktop only).
Example: hover a pricing card, it tilts a few degrees toward the mouse and settles flat when the mouse leaves.

**Number odometer**
Rule: changing numbers roll each digit into place like an odometer, never a plain swap. Only the digits that change move. Pair it with Tabular numbers so the width never jumps.
Example: the cart count goes from 2 to 3, the new digit rolls up into place while the old one rolls out; a total going from $1,180 to $1,240 rolls only the last three digits.

**Text state swaps**
Rule: when a label changes, the old word leaves and the new one arrives in the same spot.
Example: "Copy" turns into "Copied" with a quick slide and fade, then back after 2 seconds.

**Confetti burst**
Rule: save confetti for real milestones, and launch it from the button that triggered it.
Example: tap "Publish", confetti bursts out of the button and lands back on it.

**Gooey plus reveal**
Rule: a plus button can open into a small set of actions that stretch out of it like liquid.
Example: tap "+", three action bubbles (file, image, folder) stretch out and snap into place, and the plus turns into an "x" to close.

**Avatar group hover**
Rule: overlapping avatars spread apart on hover so each one can be seen.
Example: hover a row of team avatars, they fan out and the hovered one lifts and shows a name.
Resting state: overlap by about 30%, with a 2 px ring in the page color around each one, and after 4 faces show the rest as "+3".

**Card stack hover**
Rule: stacked cards fan out on hover to hint at what is underneath.
Example: hover a stack of 3 testimonial cards, they spread slightly so the back cards peek out.

**Error state shake**
Rule: a wrong entry gets a short side to side shake plus a clear message.
Example: wrong password, the field shakes twice in about 300 ms and turns red, with the message under it.

**Input clear with dissolve**
Rule: clearing a field dissolves the text instead of deleting it instantly.
Example: tap the "x" in a search field, the typed text blurs and fades out, then the placeholder fades back in.

**Text reveal**
Rule: headlines arrive line by line or word by word, not all at once.
Example: the hero headline rises in line by line with a soft blur on page load.

**Stagger**
Rule: when a group appears for the first time, items follow each other by 30 to 80 ms, most important first, with the whole group done in about 300 ms. Never stagger menus or lists people open many times a day.
Example: three feature cards arrive one after another on the first visit, while the account menu shows all its rows at once.

**Shimmer text**
Rule: a light sweep across text shows that something is working.
Example: "Generating..." has a light shimmer passing across it until the result is ready.

**Organic shimmer**
Rule: loading shimmer is one soft, slow wave that moves in the reading direction, about 1.5 to 2 seconds per pass. No fast flicker and no blocks that pulse on and off.
Example: a wide band of light drifts across the placeholders from left to right (right to left in Arabic). With reduced motion the blocks stay still.

**Dropdown menu morph**
Rule: the trigger and its menu behave like one object.
Example: click "Sort", the button grows into the dropdown list, and shrinks back into the button when closed.

**Toast open, close and stack**
Rule: notifications enter from the edge they sit on and leave the same way. When several arrive, they compress into a neat pile and expand when hovered or tapped.
Example: "Saved" slides up from the bottom with a slight scale, stays 4 seconds, then slides back down; three alerts in a row stack into one pile showing the newest, and fan out on hover.
Let people finish reading: at least 4 seconds, or 2 seconds plus 0.4 seconds per word when that is longer, so 20 words stay 10 seconds. The time stops while the mouse or the keyboard is on it. A message that needs an answer never leaves by itself.

**Particle like**
Rule: a like can release a few small particles around the icon. Use this or Liquid fill, not both.
Example: tap the heart, it pops and small particles scatter around it, then fade.

**Learn more hover**
Rule: secondary links hint where they lead on hover.
Example: hover "Learn more", the chevron opens into an arrow and nudges a few pixels right.

**The others step back**
Rule: in a short list of big links or pictures, pointing at one makes the others a little paler, so the chosen one stands out without moving.
Example: point at "Work" in the menu and Home, About and Contact fade to about 55% in 150 ms.
CSS: @media (hover: hover) { .links:has(a:hover) a:not(:hover) { opacity: .55; } }
Check that the pale ones can still be read. Not for long lists or tables, where the whole screen would flicker.

**Checkbox and checkmark draw**
Rule: check marks draw themselves instead of appearing. For a success state, the circle closes first, then the tick draws inside it.
Example: tick "Notify me", the check is drawn in one stroke in about 200 ms; after a payment, a circle closes around the centre and the tick draws itself.

**Route draw**
Rule: a line that follows a real path draws itself along that path once: a delivery route, a walk on a map, a signature.
Example: open an order and the line runs from the warehouse to the van's place now, then the van appears at its end.
CSS: with pathLength="1" on the SVG path, .route { stroke-dasharray: 1; stroke-dashoffset: 1; transition: stroke-dashoffset 500ms ease-in-out; } .route.show { stroke-dashoffset: 0; }

**Stamp**
Rule: a final status lands on the document like a stamp, once, at the moment it becomes true.
Example: the payment goes through and "Paid" lands on the invoice, from 115% to 100% size in 180 ms, slightly turned. The next visit shows it already there, with no animation.
The word stays real text, so it can be searched, read aloud and translated. Do not shake the page with it.

**Dark-mode wipe**
Rule: switching theme spreads the new theme out from the toggle like ink, instead of flashing the whole page at once.
Example: tap the moon icon at the top right, the dark theme grows as a circle from that icon until it covers the page.
Build hint: View Transitions API with a clip-path circle that starts at the toggle's position.
Switch cleanly: turn off every other transition while the theme changes, or cards, text and borders change color at different speeds and the page looks broken. Add a class to the page that sets transition: none !important on everything, switch the theme, then remove the class two frames later.

**Text decode**
Rule: a headline can scramble through random characters and resolve into the final words. It is a signature effect, so use it once per page at most, and keep the final text available to screen readers.
Example: the hero headline flickers through letters for about half a second and settles on the real headline.

**Drag lift**
Rule: a dragged item lifts off the page and the list makes room for it.
Example: grab a task card, it scales up slightly, its shadow grows, and the cards around it slide apart to show where it will land.

**Swipe actions**
Rule: on touch lists, swiping a row reveals its actions, which stretch in behind it.
Example: swipe an order row left, the row slides and "Archive" and "Delete" stretch in from the right edge.

**Carousel depth**
Rule: in a carousel the centre item is the focus; side items shrink and blur slightly.
Example: in a product carousel the middle card is full size and sharp, while the cards on each side are smaller and softly blurred.

**Smooth accordion**
Rule: an answer opens and closes by growing to its real height, instead of snapping open. The arrow turns with it.
Example: tap "How do refunds work?", the answer unrolls in 250 ms and the questions below slide down with it.
CSS: :root { interpolate-size: allow-keywords; } details::details-content { height: 0; overflow: clip; transition: height 250ms cubic-bezier(.22, 1, .36, 1), content-visibility 250ms allow-discrete; } details[open]::details-content { height: auto; }
Use the browser's own details and summary elements, so it works with a keyboard. A browser that does not support the animation simply opens the answer at once. This is one of the few places where animating height is right.

**Delete collapse**
Rule: a removed item folds away and the list closes the gap smoothly, with no sudden jump.
Example: remove an item from the cart, the row fades and collapses in height, and the rows below slide up into place.
Last item: when the list becomes empty, the row folds away first (about 200 ms), then the empty state rises into the same space (about 220 ms).
With a visible bin: the row can shrink into the bin instead, which shows where to find it again.

**Selection stack**
Rule: when several items are dragged together, they gather into one stack under the cursor with a count.
Example: select 3 files and drag them to "Archive"; they travel as one small pile with a "3" badge, and the folder lights up when they can be dropped.

**Pin drop**
Rule: a map pin lands on its exact spot and sends out one ripple, so the eye finds the place at once. Use it for the one pin that matters, not for fifty results.
Example: choose a pickup point, the pin drops in about 200 ms, one ripple spreads, and the label "Pickup here" fades in beside it.

## 6. UX basics: buying and navigation

**Sticky action bar**
Rule: on long product and checkout pages, the main buy button stays on screen.
Example: scroll down a product page on mobile, a bar with the price and "Add to cart" stays pinned at the bottom.

**One primary button**
Rule: each screen has one main action; everything else looks secondary.
Example: "Continue" is the only filled button on the step; "Back" is plain text.

**Main button in the same spot**
Rule: in multi-step flows the main button never moves.
Example: "Continue" sits bottom right on every step, so the user never hunts for it.

**Total price upfront**
Rule: show the full price, including fees and delivery, before checkout.
Example: the product page shows "$49 total, delivery included", so there is no surprise on the last step.

**Buy without an account**
Rule: people can pay without signing up, and the guest button is as easy to see as "Sign in". Offer the account after the order, when only a password is missing.
Example: "Continue as guest" is the first choice at checkout. The thank you page says "Save your details for next time? Just choose a password."
In Baymard's research, 19% of shoppers left a checkout because they had to create an account. Where an account is really needed, such as software with a license, ask for the email once and create the account from it after payment.

**The discount applies itself**
Rule: a code that came with a link, an email or an ad is already in the cart, with the amount saved. Everyone else sees a small "Have a code?" link, not an empty box, because an empty box sends people away to search for a code.
Example: someone taps a winter offer, and the cart says "WINTER10 applied, you save $12".
When a code does not work, say why: "This code is for first orders" or "Ended on 31 December".

**Proof where the doubt is**
Rule: put the proof next to the decision it helps with, not in a separate block far below. On a phone, one piece of proof is visible on the first screen.
Example: "Arrived in 2 days, well packed. Maya, Beirut" sits beside the delivery time, and "30 days to send it back" sits under the pay button.
Only real reviews, numbers and promises, with the name or the source.

**The cart stays open**
Rule: after "Add to cart" a small cart opens at the side and stays until the shopper closes it. It shows the picture, name, size, amount and price, with two buttons: "Checkout" and "Keep shopping".
Example: someone adds a red speaker, reads "Added: Speaker, red, $249", taps "Keep shopping" and is still on the same page.
Never let it vanish by itself: in a test by the Nielsen Norman Group a shopper wanted to check the size and the window was already gone. Where people usually buy one or two things, a confirmation page with the same buttons works too. In a product list, where people add many things fast, use Fly to the cart.

**Live preview**
Rule: show the result while the user picks options.
Example: choose a color or size, the product image updates right away.
Same for amounts: slide from 5 to 18 seats and the total changes to $882 at once, with "$49 per seat" beside it. The price jumps straight to the right number and never shows a wrong one on the way.

**Pricing that fits the product**
Rule: give the plans one idea from the product's own world, so the section is remembered and does not look like every other set of three white boxes. The idea sits around the facts, never in their way.
Example: a festival sells its passes as tickets with a tear-off edge, a music label shows records sliding out of their covers, a hiking club shows steps that get higher with each plan.
Keep the selling part plain: plan name, price, what you get and the button line up in every plan, the recommended plan is the only one that stands out, and everything is readable without hovering, because phones have no hover.
Skip the idea when it says nothing about the product. A gradient or a glass cube fits anything, so it proves nothing.

**Forgiving search**
Rule: search handles typos, plurals and close matches, and never ends in a dead end.
Example: "headphnes" still shows headphones; a search with no results suggests the closest matches.

**Icons need labels**
Rule: icons get a text label unless they are universal (close, search, cart).
Example: a bottom nav shows "Home", "Orders" and "Account" under the icons.

**Smart defaults**
Rule: pre-select the most common choice.
Example: the most popular plan and the user's country are already selected.

**Recently viewed**
Rule: let users get back to what they looked at.
Example: a "Recently viewed" row on the home page and on product pages.
Unfinished work too: a half filled form or cart is still there when they return, with "Continue your order".

**The address remembers**
Rule: filters, the open tab, the search and the page number are part of the page's address, so Back, a reload and a shared link show the same thing.
Example: someone filters shoes by size 42 and under $100, and sends the link. The friend sees the same list, not the whole shop.
Build hint: ?size=42&max=100 in the address, with history.pushState for a new step and replaceState for small changes, such as typing. Never put personal details or secret codes in it.

**Preserve scroll position**
Rule: going back returns the user to where they were.
Example: open a product from a long list, press back, and the list is at the same spot, not the top.

**Show progress**
Rule: multi-step flows show where the user is and how much is left.
Example: "Step 2 of 3" with a progress bar at the top of checkout.
Between steps: the finished step draws its check, the line fills toward the next step in about 400 ms, and the next dot lights up, so progress feels like one path.
Near the end, say how little is left, for example "Last step, about 1 minute". Never fake progress.

**Show, don't make them remember**
Rule: keep options, shortcuts and earlier choices on the screen, so nobody has to know or remember them.
Example: a menu shows "Duplicate" with its shortcut beside it, a chat offers the common reactions in one tap, and the last checkout step still shows the chosen size and color.

**Only the differences**
Rule: a comparison helps people choose, so make the rows that differ stand out and let people hide the rows that are the same.
Example: two plans with the same shipping and support show those rows in quiet text, while price and limits are strong; a "Differences only" switch hides the rest.

**Ask at a good moment**
Rule: a window nobody asked for waits until the visitor has read or done something, offers one clear thing, and closes with one tap. Once closed, it stays away.
Example: a news site shows a small card in the corner after half of the article: "One email on Friday with next week's releases." It does not cover the page on arrival.
One at a time, never during checkout, and never for people who already signed up. Remember the closing for about a month. On phones use a small banner: Google also advises against windows that cover the whole page when someone arrives.

**Locked, with a reason**
Rule: a feature from a higher plan stays visible and says what it does, which plan has it and what it costs, with a way to get it and a way back.
Example: "Export to PDF is part of Pro, $12 a month", with "Get Pro" and "Not now", and a small picture of the finished PDF.
Show it when someone reaches for the feature or has had a first success, not in the first minute. Nothing they already made gets locked.

**Strong ending**
Rule: people remember the best moment and the last one, so the final screen gets as much care as the first.
Example: after paying, the page shows what was bought, what happens next and when, and one useful next step, instead of a bare "Thank you".

**Always a way out**
Rule: every screen shows where the user is, where they can go and how to leave. Close and back stay in the same place everywhere.
Example: the current menu item is marked, the page title matches the link that opened it, and every modal closes with its "x", the Escape key and a tap outside. If something typed would be lost, ask first.

## 7. UX basics: forms and states

**Labels above inputs**
Rule: labels sit above the field and stay visible while typing. A placeholder is not a label.
Example: "Email" sits above the box, not inside it where it disappears once the user types.
Compact forms: if the label must start inside the field, it floats up and stays visible as a small label when the user taps in. It never vanishes.

**Inline validation**
Rule: check each field when the user leaves it, not after submit.
Example: a typo in the email shows a message right under the field as soon as the user moves on.
Praise early, correct late: show a requirement as met while the user types, wait until they leave the field to show an error, and clear the error the moment it is fixed.

**Say what a field needs**
Rule: mark the optional fields and show the expected format before people type, not in an error afterwards.
Example: "Company (optional)", and under "Start date" a small "Day / month / year, like 25/12/2026".
Build hint: connect the hint to the field with aria-describedby, so screen readers read it too.

**Accept messy input**
Rule: take what people type in any sensible form and tidy it yourself. The work moves to the system, not to the user.
Example: "15 jan 2026" becomes "15 January 2026", and spaces or dashes in a card number or license key are ignored. When it could mean two things, such as 03/04, show how it was read so the user can fix it.

**Keep what was typed**
Rule: a failed submit never empties the form, and a second tap never sends it twice.
Example: the card is declined, the name and address stay filled in, only the card field asks for attention, and tapping "Pay" twice charges once.

**All mistakes in one list**
Rule: when a long form fails, a short list at the top says how many things need fixing. Each line gives the fix and jumps to its field, and the same message stays next to the field.
Example: "2 things to fix. Email: add the part after the @. Date: choose a day after today." A tap on the second line puts the cursor in the date.
Build hint: the list has tabindex="-1" and gets the focus after the failed send, so keyboards and screen readers land on it. In a form with one or two fields, move the focus to the first wrong field instead.

**Leave without losing**
Rule: closing a window or a page never silently throws away changes that are not saved. Keep a draft, or ask once with clear buttons: "Keep editing" and "Discard changes".
Example: someone taps outside a half-written listing. The window stays open and asks, instead of closing with ten minutes of work.
Ask only when something was really changed.

**Say done only when it is done**
Rule: a form says "Sent", "Booked" or "You're on the list" only after the server confirms it. A form that is not connected yet shows no success message, and the handover says what is still missing.
Example: someone sends "Book a table". The button shows "Sending...", then "Table booked for Friday, 19:00" once the reply arrives. If nothing arrives, it says "Not sent yet, try again" and keeps what was typed.
Only small actions that are easy to undo may show the result first (see Optimistic UI). Before handing over, send every form once and check that it arrived.

**Errors explain the fix**
Rule: an error says what to do, not just what went wrong.
Example: "Password needs at least 8 characters" instead of "Invalid password".
Never show a raw code as the message. Say what happened, then the next step, and make that step the button. Example: "Error 402: payment_failed" becomes "Your card was declined. Check the details or try another card." with the button "Try another card". If support needs the code, keep it small at the end.

**Address autocomplete**
Rule: suggest full addresses as the user types.
Example: type "12 Main", pick the suggestion, and street, city and postal code fill in.

**Selected states**
Rule: the selected option is obvious at a glance.
Example: the chosen size has a filled background and a check, not just a thin border.

**Keep the focus ring**
Rule: never remove the outline that shows keyboard users where they are; restyle it to fit the brand instead.
Example: tab through a form and each field and button gets a clear 2 px ring with a small gap.
CSS: :focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }

**Works without a mouse**
Rule: everything a mouse can do also works with the keyboard, in the order people read.
Example: Tab reaches the menu, Enter opens it, the arrow keys move in it, and Escape closes it and returns to the button that opened it. When a window opens, the focus moves inside and stays there until it closes.
Build hint: use the browser's own button, a, select and dialog (opened with showModal()), because they do most of this by themselves. A div with a click does none of it. Add a "Skip to content" link as the first stop on the page.
Dragging always has a second way: buttons or a menu that do the same, such as "Move up" and "Move down".

**Say what the picture shows**
Rule: a picture that tells people something gets a short description, a decorative one gets an empty one, and a button with only an icon gets a name.
Example: alt="White running shoe with a green heel, side view", not "IMG_2231" or "image of shoe". The background pattern gets alt="", and the magnifier button gets aria-label="Search".
Describe what matters on this page: on a shop the color and the angle, in an article what the picture proves.

**Say it to screen readers too**
Rule: when something changes without a new page, people who cannot see the screen hear it as well.
Example: the filter changes and the screen reader says "12 results". The cart opens and it says "Added: Speaker, red".
Build hint: one empty line, <p role="status" class="sr-only"></p>, is in the page from the start, and only its text changes. Use role="alert" only for errors, because it interrupts.
CSS: .sr-only { position: absolute; width: 1px; height: 1px; margin: -1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; }

**Words, not only color**
Rule: status and urgency are written in words, with color as support, because not everyone can tell red from green.
Example: an unpaid invoice says "Overdue by 3 days" in red, not just a red "Due Aug 9".
The green and the red may be tuned to the site's own palette, as long as they still read as green and red.

**Permission when it is needed**
Rule: ask for location, camera or notifications only after a tap on something that needs it, with one line that says why. After a "no", most browsers do not ask again, so the first time counts.
Example: a tap on "Tell me when it is back" shows "We send one message when size 42 is back", and only then the browser asks.
The page also works without it: whoever says no to location can type the city.

**No access, no dead end**
Rule: a page that someone may not open says why, and what to do next.
Example: "This report is for managers. You are signed in as sales@shop.com", with "Ask for access" and "Use another account". After signing in, people land on the page they wanted, not on the home page.
If even the existence of the page is a secret, say only "Page not found".

**Separate destructive actions**
Rule: keep Delete and similar actions away from everyday buttons and style them differently.
Example: "Delete account" sits at the bottom in red, far from "Save changes". Pair it with Hold to confirm.

**Name the action**
Rule: a confirmation names what will happen and to what, and each button says its own choice. Never "Are you sure?" with "OK" and "Cancel".
Example: "Delete 3 invoices?", then "They will be removed from the Q4 report and can't be restored.", with the buttons "Keep invoices" and "Delete 3 invoices".
Ask only when it cannot be undone (otherwise use Undo window), and let the keyboard start on the safe choice.

**Undo window**
Rule: when an action can be held back for a few seconds, run it after a short delay and offer "Undo" instead of asking "Are you sure?" first. Keep Hold to confirm for actions that cannot be reversed, and never delay payments this way.
Example: tap "Send", a toast shows "Sending..." with an "Undo" button and a 5 second bar; the message only goes out when the bar runs out.

**Saved, and it says so**
Rule: when a page saves by itself, a quiet line near the title always tells the truth: "Saving...", "Saved 14:32" or "Not saved, trying again".
Example: the internet drops while someone writes. The line changes to "Offline, kept on this device" and returns to "Saved" when the connection is back.
Say "kept on this device" only when it really is, and do not add a Save button that does something different.

**Pick many, act once**
Rule: in long lists people can select several rows and act on all of them together. A bar shows how many are selected and only the actions that work for all of them.
Example: tick the first invoice, hold Shift and tick the tenth. The bar says "10 selected" with "Send reminder", "Export" and "Clear".
"Select all" says what it means: the 50 on this page, or all 1,284. If some fail, name them, say why and keep them selected.

**Show password**
Rule: password fields have a show or hide toggle, so users can catch typos without retyping.
Example: tap the eye icon and the dots turn into readable text; tap again to hide it.

**Calm password setup**
Rule: creating a password feels like help, not a test. One short line says what is needed, there is no wall of red crosses, and no second "Confirm password" field when a show button is there.
Example: "Use 15 or more characters. A few random words work well." sits under the field; the outline fills as the password gets stronger, with the word "Strong" beside it, and "This password is too common" appears only when it is true.
Ask for length and block common or leaked passwords instead of demanding capitals, numbers and symbols (NIST SP 800-63B-4). Follow the client's own security policy if it is stricter.
Build hint: autocomplete="new-password" so the phone or browser offers a strong password, never block pasting, and use a monospace font so nothing jumps between dots and letters.

**Empty states teach**
Rule: an empty screen explains what goes there and how to start.
Example: an empty orders page says "No orders yet" with a "Browse products" button.
Say which kind of empty it is, and never just "No data". Nothing yet: how to start. Nothing matches: name the filter and offer "Clear filters". Could not load: say so and offer "Try again", because people who see an empty list think their things are gone.

**First win fast**
Rule: get new users to one real result before explaining features. Ask only for what that step needs, offer an example to start from, and let people skip.
Example: a new invoice app opens on a sample invoice ready to edit, instead of a 6 step tour.

**Explain disabled buttons**
Rule: a disabled button tells the user why it is disabled.
Example: a greyed out "Continue" shows "Choose a size first" below it.

**Readable line length**
Rule: keep body text to about 50 to 75 characters per line.
Example: an article sits in a centered column, not stretched across a wide screen.

**Left-align long text**
Rule: center only short text, up to about 2 lines. Longer paragraphs, lists and forms start on one straight edge (the right edge in Arabic), so the eye finds the next line easily.
Example: a centered headline keeps its one-line subtitle centered, but the five-line description below it is left-aligned.
CSS: text-align: start;

**Readable contrast**
Rule: normal text has at least 4.5:1 contrast with its background, and large text, icons and field borders at least 3:1, in every state and both themes. Measure it, do not guess.
Example: light grey help text (#aaa on white) becomes #6b6b6b, and text on a blue panel is a pale blue, not grey.
On a light colored panel, use a very dark version of that color instead of black. Example: a pale yellow notice gets deep brown text.

**Three text tones**
Rule: give text three levels: strong for what matters, medium for explanations, quiet for small details. Size comes first, tone second, and even the quiet level passes 4.5:1.
Example: on an article card the title is near black, the summary is dark grey, and "5 min read" is a lighter grey that is still easy to read. Never make a price condition or a warning the quiet one.
CSS: --text: #171717; --text-2: #404040; --text-3: #6b6b6b;
Never pure black (#000) for text on a light page: it looks like a hole, while a very dark grey looks like ink. Apple's Mac page, checked in December 2026, uses #1d1d1f or a slightly see-through black for headlines, #6e6e73 for quiet text and #0066cc for links, and not one pure black headline. A brand that has black as its color keeps it.

## 8. Shape and spacing

**Concentric corners**
Rule: a rounded element inside a rounded container shares the container's corner center.
Formula: inner radius = outer radius minus padding minus border.
CSS: border-radius: calc(var(--outer-r) - var(--pad) - var(--border));
Example: a card with a 12 px radius and 4 px padding gets an 8 px button radius. Add a 1 px border and it becomes 7 px.
Exception: with large padding the formula reaches 0 and the inner element looks sharp. Never go below half the container's radius (6 px for a 12 px card). As the gap keeps growing, ease the radius back up, so that at about twice the container's radius (around 24 px for a 12 px card) the inner element uses its own normal radius.

**Consistent spacing**
Rule: use one spacing scale (multiples of 4 or 8 px) and the same gap between all cards and sections on a screen.
Example: every gap between dashboard cards is 16 px, instead of 8 px in one place and 20 px in another.
Grouping: gaps inside a group are smaller than gaps between groups, so related things read as one block. Example: 8 px between a label and its field, 24 px before the next field.
Three gaps are enough for most screens: 8 px inside a group, 16 px by default, 32 px between sections. Bigger text needs more room around it. To check, lay an 8 px grid over the screenshot.
Screens with many levels: go one step up the scale for each level out. Example: 8 px between a label and its field, 12 px between fields, 16 px between groups, 24 px inside the card, 32 px around the page. If two levels look the same, make the outer one bigger.

**Space before lines**
Rule: separate things with space first, then with a slightly different background, and use a line only when neither is enough. Never use two kinds of separator for the same job.
Example: a settings page drops the box around each group and leaves 24 px between them. The rows inside keep one very light line (6 to 8% black or white) that starts at the text, not at the icon.
Tables keep horizontal lines only. Strong borders are saved for state: selected, focused or wrong.
Exception: input fields keep a border people can see, at least 3:1 against the background.

**Headings hug their text**
Rule: a heading sits closer to the text it introduces than to whatever comes before it: at least twice as much space above as below.
Example: 48 px above "Quick invoices" and 12 px between it and its paragraph, so each block reads as one unit with no line or box around it.
Start with a gap about as tall as the smaller of the two texts, then adjust by eye.

**Shared baseline**
Rule: when big and small text sit on one line, line them up on the baseline (the line the letters stand on), not on their centers.
Example: in "$24 / month", the small "/ month" stands on the same line as "$24" instead of floating in the middle.
CSS: .price { display: flex; align-items: baseline; gap: 4px; }

**Button proportions**
Rule: the line of text takes about half of the button's height, and the space on the sides is about twice the space above and below. The same goes for tags and toasts.
Example: a 48 px high button has a 24 px line of text, 12 px above and below, and 24 px on each side. With 12 px all around it looks cramped at the ends.
CSS: .btn { padding: .75em 1.5em; font-size: 16px; line-height: 1.5; }

**Equal gutters**
Rule: measure the gaps around each block instead of eyeballing them; a block gets the same space on both sides when its neighbors are the same kind of element.
Example: a stat card sits 6 px from its left neighbor and 26 px from its right one; set both to 16 px.

**Balanced pills**
Rule: in a fully rounded button or tag, the icon sits as far from the end as it does from the top and bottom, and the text gets a little extra room, because the curve cuts into the corners.
Example: in a 40 px high "Approve" pill the icon has 8 px on three sides, and the text ends about 20 px from the edge instead of 16.
CSS: .pill { --py: .5em; --px: 1em; --r: calc(var(--py) + .5lh); display: inline-flex; align-items: center; gap: .6em; padding: var(--py) var(--px); border-radius: var(--r); } .pill .icon { width: 1lh; height: 1lh; --edge: calc(var(--py) - var(--px)); } .pill .label { --edge: calc(var(--r) * .215); } .pill > :first-child { margin-inline-start: var(--edge); } .pill > :last-child { margin-inline-end: var(--edge); }
It works with the icon on either side, with text only and with an icon only. Use the real radius in the math, not 999px.
Outside this math, round ends come from a radius in pixels, such as border-radius: 999px. Never write 50% on a wide button: percent follows the width too, so the pill turns into an egg. Use 50% only for circles.

**Squircle corners**
Rule: on large rounded shapes (app icons, feature cards, big buttons), let the curve ease into the straight edge instead of starting abruptly. Treat it as an enhancement: browsers without support show normal rounded corners.
Example: a 96 px app icon looks smooth and continuous, like an iPhone icon, instead of a square with four arcs attached.
CSS: .icon { border-radius: 24px; } @supports (corner-shape: squircle) { .icon { corner-shape: squircle; border-radius: 32px; } } then adjust the radius by eye.

**Fewer alignment lines**
Rule: everything in a block starts on the same 1 or 2 vertical lines. One stray edge is often what makes a layout look off.
Example: the logo, title, text and button share one left edge, and list text shares a second one, instead of six different starting points.

**Highlights stick out**
Rule: the background of an active or hovered row extends past the text, so the text itself never moves.
Example: in a sidebar, "Inbox" stays lined up with "Home" and "Files" while its blue background reaches further out on both sides.
CSS: .row { padding-inline: 12px; margin-inline: -12px; }

**Room for big screens**
Rule: on a wide monitor the side margins grow, not the content. Text, cards and the number of columns stay as they are on a laptop, and only backgrounds run to the edges.
Example: at 1920 px the page is still about 1280 px wide and centered, instead of a headline on the far left and its picture on the far right.
CSS: .wrap { box-sizing: border-box; max-width: 1280px; margin-inline: auto; padding-inline: clamp(16px, 4vw, 48px); }
Tools that need the space, such as dashboards, tables and maps, may use the full width.

**Room to breathe**
Rule: on landing and product pages the empty space is part of the design. Gaps grow in clear steps: small between cards, bigger under a heading, biggest above a new section.
Example: Apple's Mac page on a laptop, measured in December 2026, has 20 px between cards, 48 px under the first section heading and 144 px above most sections. A good start is 96 to 144 px above a section on a laptop and 64 to 112 px on a phone.
When someone asks "can we put something here?", ask what would lose attention if we did. Fill a gap only with something the visitor needs at that point.
Dashboards and tools stay denser and use the smaller steps in Consistent spacing.

**Nothing scrolls sideways**
Rule: on a phone the page never moves left or right. Find the element that is too wide and fix it instead of hiding the overflow.
Example: a long link in an article wraps onto a second line at 360 px wide, and a wide table scrolls inside its own box.
CSS: overflow-wrap: anywhere; on text, max-width: 100%; on images.

## 9. Detail polish (apply on every site)

Small finishing touches that make a site feel considered. Apply every one that fits the page.

**Tabular numbers**
Rule: numbers that sit in columns or change live (prices, totals, tables, counters, timers) use equal-width digits, so they line up and do not jiggle.
Example: a list of prices like $1,183.08 and $6,454.45 lines up digit for digit, and a cart total does not shift width as it updates.
CSS: font-variant-numeric: tabular-nums;
In tables, align amounts and their column title to the right, so the digits line up and the biggest number is easy to spot.
Give every amount in a column the same number of decimals, 24.50 and not 24.5, or the digits do not line up.
Leave room for one more digit, so 999 can become 1,000 and nothing beside it moves: .count { display: inline-block; min-width: 5ch; text-align: end; }
For codes, license keys and IDs, add slashed zeros so 0 and O are never mixed up: font-variant-numeric: tabular-nums slashed-zero; (the font must support it).

**Group long numbers**
Rule: split long numbers and codes into short groups, because one long string is hard to read, compare or read aloud.
Example: a license key reads "4F7K 92QX L0M3", and copying it still gives the key without spaces.
CSS: put each group in its own span with no space between them, then .code span + span { margin-inline-start: .4em; }

**Optical centering**
Rule: center shapes by eye, not by their box. Triangles and arrows look off-center when they are mathematically centered.
Example: the triangle in a round play button is nudged slightly right so it looks centered in the circle.
CSS: .play-icon { transform: translateX(15%); } then adjust by eye for each icon.

**Alpha borders**
Rule: borders and dividers use semi-transparent black (or white on dark themes) instead of a fixed grey, so they blend with any background.
Example: a card border stays subtle on white and still looks right when the card sits on a blue section, where a solid grey border would stand out like an outline.
CSS: border-color: rgb(0 0 0 / 0.12);

**Layered shadows**
Rule: build shadows from 2 or 3 soft layers instead of one heavy blur, so elevation looks natural.
Example: a card gets a tight contact shadow plus wider soft ones, instead of a single dark smudge under it.
CSS: box-shadow: 0 1px 1px #0001, 0 4px 8px #0001, 0 16px 32px #0001;
On colored backgrounds, tint the shadow with a darker version of that color, because a grey shadow looks dirty there.

**Balanced headlines**
Rule: headlines and short text blocks wrap into lines of similar length, never leaving one word alone on the last line.
Example: "Small details make the whole product feel considered" breaks into even lines instead of a long line and a stray word.
CSS: h1, h2, h3 { text-wrap: balance; } and text-wrap: pretty for body paragraphs.

**Hanging quote marks**
Rule: in large quotes, the opening mark sits outside the text edge so every line starts on the same line.
Example: in a big testimonial, the quote mark hangs in the margin and the first word lines up with the lines below it.
CSS: .quote { text-indent: -.45em; } then adjust by eye for the font.

**Buttons on one line**
Rule: button text never wraps. Shorten the label or give the button more room.
Example: "Start free" instead of "Start your free trial today" broken over two lines on a phone.
CSS: .btn { white-space: nowrap; } and check the longest translation.

**Masked scroll edges**
Rule: horizontal scroll rows fade out at their edges instead of being cut off hard, which also hints that there is more to scroll.
Example: a row of flavor chips ("Salted caramel", "Mocha", "Strawberry") fades softly at both sides.
CSS: mask-image: linear-gradient(90deg, #0000, #000 15% 85%, #0000);

**Tactile buttons**
Rule: buttons shrink slightly while pressed, so every tap feels physical.
Example: "Add to cart" scales down a little while held and springs back on release.
CSS: .btn:active { transform: scale(.96); }

**Values louder than labels**
Rule: people come for the value, so the label is smaller and quieter than what it describes. Drop the label when the value explains itself.
Example: a small grey "Order total" above a large "$128.40". "maya@mail.com" needs no "Email:" in front, and "12 left" says more than "Stock: 12".
CSS: dt { font-size: .8125rem; color: var(--text-3); } dd { margin: 0; font-size: 1.25rem; font-weight: 500; } Labels of form fields are different: they stay easy to read.

**Quiet decimals**
Rule: in large money figures, show the cents in a lighter shade so the main number reads first.
Example: $1,842 in full color with .56 in a lighter grey.
The unit can whisper too: in "48,250 EUR" or "$24 / month" the unit is about 40% of the number's size, on the same baseline and still readable (12 px or more).

**Branded small surfaces**
Rule: the parts browsers style by default also belong to the brand: selected text, the typing cursor, checkboxes and link underlines.
Example: selecting text on a green brand's site shows a soft green highlight instead of the default blue.
CSS: ::selection { background: var(--accent-soft); } :root { accent-color: var(--accent); caret-color: var(--accent); } a { text-underline-offset: .2em; }

**Greys from one family**
Rule: all greys on a site carry the same small hint of one color. A bluish grey next to a brownish one looks dirty, even when nobody can say why.
Example: Apple's text greys, #1d1d1f and #6e6e73, have 2 to 5 points more blue than red and green. Nobody sees blue, only a cooler, cleaner page. A bakery with a warm brown brand lets its greys lean warm.
CSS: keep the hue and change only the lightness: --grey-900: oklch(23% .004 286); --grey-600: oklch(54% .008 286); --grey-100: oklch(97% .003 286); For warm greys use a hue of about 60.
Plain grey is fine too, as long as all of them are plain. Apple's lighter #86868b has only 3.6:1 on white, so keep it away from small text.

**Dark grey, not black**
Rule: dark themes use a very dark grey background with slightly lighter surfaces on top, so cards and shadows stay visible, and off-white text instead of pure white. Brand first: keep pure black when it is a deliberate brand choice, and separate the layers with Alpha borders.
Example: the page is #121212 and cards are #1e1e1e; on #000000 the card shadows would disappear.
CSS: --bg: #121212; --surface: #1e1e1e; --text: #ededed;
Calm the colors too: very bright colors glare on dark, so make the accent a little softer or lighter in dark mode and check its contrast again. Example: pure blue #0000ff becomes a softer blue like #7c9cff.

**A font with every letter you need**
Rule: before choosing a font, check four things: its license allows websites, it has every letter of the site's languages, it has a real bold and italic, and its digits can have equal width.
Example: type "İstanbul, 1.240,50 €, عربي, Il1 O0" in it. A missing letter is silently taken from another font and looks like a patch.
For Arabic and Latin on one page, choose two fonts that look equally big and dark side by side. This usually means making the Arabic one a little larger.

**Type that fits its size**
Rule: letter and line spacing change with text size. Big headlines are tighter, body text is looser.
Example: a 56 px headline with body spacing looks loose and unfinished; tightened, it reads as one shape.
CSS: h1 { letter-spacing: -0.02em; line-height: 1.1; } p { letter-spacing: 0; line-height: 1.5; } Never change letter spacing in Arabic, because it breaks the joined letters.
The bigger, the tighter: about -0.01em at 28 to 40 px, -0.025em at 56 px, and up to -0.04em from 80 px. Every font is different, so look at the result: if letters touch, loosen it. Do not put -0.04em on every heading, because at 30 px it is hard to read.
Small uppercase labels need the opposite: a little more space, about 0.05em, so the capitals do not stick together.

**Sizes from one base**
Rule: pick text sizes from one scale instead of guessing. Start at 16 px, multiply by about 1.5 to go up and divide by about 1.2 to go down.
Example: 13, 16, 24 and 36 px look clearly different, while 14, 15, 16, 18 and 20 px look like mistakes. Use smaller steps (about 1.2) on dense dashboards, and nothing under 12 px.
CSS: --small: .8125rem; --body: 1rem; --title: 1.5rem; --hero: clamp(1.75rem, 1.2rem + 2.4vw, 2.25rem);

**Smooth glass**
Rule: a frosted panel keeps one fixed blur and only fades and slides. Never animate the blur itself, because the browser has to blur everything behind it again on every frame.
Example: a glass menu slides up 24 px while it fades in, and stays smooth on a mid-range phone.
CSS: .glass { background: rgb(255 255 255 / .7); -webkit-backdrop-filter: blur(16px); backdrop-filter: blur(16px); transition: opacity 250ms, translate 250ms; } .glass.closed { opacity: 0; translate: 0 24px; }
Fade the glass itself, not the box around it, or the blur disappears while it fades. Keep it to 2 or 3 glass surfaces on screen, check that text stays readable over the busiest background, and make it solid when the device asks for less transparency.

**Soft header edge**
Rule: a sticky header sits flat on the page at the top, and gets a light blur or soft fade only once content scrolls under it, instead of a permanent hard line.
Example: at the top of the page the header has no border; after scrolling, products blur softly as they pass beneath it.
CSS: background: rgb(255 255 255 / .8); backdrop-filter: blur(12px); with a solid background under @media (prefers-reduced-transparency: reduce). Keep the text on it easy to read.

**Eased gradients**
Rule: a fade over a photo eases out through several steps, because a straight two-color fade leaves a visible line where it ends.
Example: the dark fade behind a title on a landscape photo melts into the sky with no edge.
CSS: linear-gradient(to bottom, rgb(0 0 0 / .7), rgb(0 0 0 / .45) 30%, rgb(0 0 0 / .15) 65%, transparent);
Large soft gradients can show stripes. A very faint grain over them (a small repeating noise image at about 4%) hides the stripes and adds texture.

**Fade as one group**
Rule: when overlapping items fade, fade their container, not each item, or the overlaps show through.
Example: a disabled row of avatars goes pale as one shape, with no faces visible behind other faces.
CSS: .stack { opacity: .5; } instead of .stack > * { opacity: .5; }

**Recognizable avatars**
Rule: people without a photo get their initials on a color, never a grey silhouette. The color is picked from a fixed set of about 8 using the user's ID, so a person keeps it everywhere, even after a name change. People are circles; teams and companies are rounded squares.
Example: Noa Brandt is always "NB" on teal, and Elm Studio is "ES" in a blue rounded square.
Sizes: 24, 32, 40 or 64 px, initials at about 40% of the width (one letter at 24 px), and a status dot at a quarter of the width, bottom right, with a 2 px ring in the page color. White initials must be readable on every color.

**Share preview**
Rule: every public page has its own title, description and preview image, so a shared link looks finished in WhatsApp, Slack or X.
Example: a product link shows the product photo, its name and one line of text instead of a blank grey box.
Before publishing, search for leftovers from the starter kit: a tab that says "Create Next App" or "Vite + React", and the default icon.
Build hint: og:title, og:description and og:image (1200 x 630 px), plus twitter:card set to summary_large_image.

## 10. Unslop pass (apply on every site)

AI-generated interfaces share the same tells. Remove them on every build and review. Brand first: when the site has its own colors and fonts, keep them and remove only the slop around them; choose colors and type yourself only when no brand is set.

**One layer at a time**
Rule: list the slop signs first, then clean the screen in a fixed order: spacing, color, icons, copy, type, layout, details, visuals, motion. Keep the features and the section order unless the user asks to change them. If a screen has little slop, polish it instead of redesigning it. Count the slop signs before and after, and tell the user both numbers.
Example: a purple dashboard gets even gaps first, then a neutral palette, then one icon set, so each fix is easy to check before the next.

**Slop signs to remove**
- Purple or rainbow gradients everywhere, glowing icons, soft glows behind cards or panels, and neon accents with no brand reason
- "AI-powered" badges, sparkle icons and emoji in headings or buttons
- A big decorative welcome banner card at the top of the page
- Generic icons where a real logo exists (merchants, payment methods, partners)
- The same figure shown twice on one screen
- Many font sizes and weights competing with each other
- The default font nobody chose (Inter, Roboto, the system font, and by now Space Grotesk) when no brand font is set. Pick one with a character that fits the subject, and not the one from the last project
- Spacing that changes from block to block
- Gradient text, and extra heavy headings (800 to 900) with no brand reason
- Abstract 3D blobs, orbs, robots and glowing brains used as the main visual
- Empty hype headlines ("Supercharge your workflow") and claims with no source ("Trusted by 10,000+ teams")
- A tiny uppercase label above every heading, and 01 / 02 / 03 numbers on sections that have no order
- Rows of identical cards with an icon, a heading and one line of text as the whole page structure, and cards inside cards
- A colored stripe down one side of a rounded box
- A badge or small label above the headline that repeats it or says nothing
- One random word of the headline in italic or in another color
- A monospace font on text that is not code, numbers or keys
- A pulsing green dot where nothing is live
- The new default looks, when neither the brand nor the trade asks for them: a cream page with a serif headline and a clay orange accent, or a near-black page with one acid green or orange accent
- The same corner radius and the same soft grey shadow on every box, whatever its importance
- Every section fading and sliding up on scroll, and every card lifting on hover
- An arrow after every link and button, and facts strung together with middle dots
- Invented testimonials, customer names, logos or figures. Ask for real ones or leave the section out
- An app window, browser bar or phone screen drawn in code to stand in for a real product
- A newsletter box at the end of a page that is not about a newsletter. End with what the visitor came to do: book, buy, call or visit

**One accent, used with intent**
Rule: use a neutral base and one accent color (the brand color when there is one), and spend it only on the 1 or 2 elements that matter most.
Example: a finance dashboard stays white and grey, and only the Overview and Credit Cards panels get the strong blue.
On a landing page the simplest version is that color means "you can click this": headings, icons, boxes and lines stay black, white or grey, and only buttons and links get the accent. Count the things in the accent color on one screen. With 16 of them nobody knows where to look, with 1 or 2 everybody does.
Exception: chart data is not interface decoration. Each data series gets its own distinct color, used the same way everywhere it appears (see Matching category colors in section 11), while buttons and highlights keep the one accent.
Shades of the accent: hover, pressed and pale background versions keep the same hue and change only in lightness and strength, so blue never drifts into purple. Build hint: oklch(L C H) with a fixed H.
No brand colors yet: take two calm colors and one bright one that fit the trade, and keep the bright one for the buttons. Examples: navy, white and safety orange for a builder; sage, cream and terracotta for a gardener; charcoal, white and aqua for a plumber. White text is often hard to read on a bright color, so measure it and use dark text when needed.

**Three shares of color**
Rule: about 60% of the screen is one calm background, about 30% is the color of the structure (headings, menu, footer, panels), and at most 10% is the accent. The accent goes where the click should happen.
Example: a coffee shop page is warm white, its headings and footer are dark brown, and only "Order now" is orange. Fill the background with that orange and the button disappears, even with the same three colors.
Ten percent is the ceiling, not the goal: one button and one small detail are often enough. More calm background is fine, more accent is not. Check it with the Squint test, not with a ruler. A brand that is known for a full color page keeps it, and gives the button the color that stands out on it.

**Matching greys**
Rule: all neutrals share one hue, either all warm, all cool or all pure. Mixed greys are a common AI tell.
Example: on a warm beige page the secondary button is a warm grey, not a bluish one.
Pure grey can look flat: add a small touch of the brand's hue, such as a slightly blue grey for a blue brand.

**Plain greeting, not a banner**
Rule: greet with a simple headline and one short line of context, not a decorative card.
Example: "Welcome back, Emma" as a heading with a one-line subtitle below it, instead of a purple banner with emoji.

**Say it once**
Rule: every figure appears in one place, the place where it is most useful.
Example: the total balance lives on the overview chart, and the separate balance card is removed.

**Specific action labels**
Rule: on dashboards the primary action sits top right, and its label says exactly what will happen, naming the specific item where it can.
Example: "Create report" shows "View July report" on hover, so the user knows which month it opens.
Everywhere: never "Submit" or "OK". A payment button says "Pay $24", a signup says "Create account".
One word all the way: an action keeps its name from start to finish. "Publish" becomes "Publishing...", then "Published", never "Submit" and then "Success".

**Actions live with their object**
Rule: put buttons inside the panel they act on, not in a separate toolbar.
Example: Deposit and Withdraw sit inside the credit card panel, and each spending category gets its own small card with an icon and a trend.

**Fewer type styles**
Rule: keep a screen to about 3 text sizes and 2 weights; hierarchy comes from size and space, not from color and effects.
Example: page title, section title and body text, with key numbers as the only large figures.
Default: weights 400 and 500, with 600 only when really needed. Body text stays regular, because when everything is bold nothing stands out. Headings, labels and buttons use sentence case: "Save changes", not "Save Changes". A brand with its own bold type keeps it. Never use thin weights (100 to 300) on small text, because the strokes disappear.

**Same job, same look**
Rule: things that do the same job share the same height, corners and style everywhere, and things that work differently look different. Reuse the button that exists before making a new one.
Example: a toolbar where "12 months", "Compare" and "Export" have three heights and three corner styles gets one shared style, with only the main action filled.

**One look, written down**
Rule: when the first version is approved, save its decisions in a DESIGN.md file in the project's main folder. Read it before every later change, and update it when a decision changes.
Example: a page built two months later has the same green button, the same 16 px gaps and the same tone, because they were written down.
What goes in: the direction in 5 lines, colors and what each one is for, fonts and sizes, spacing, corners, shadows, motion times, button and message wording, and a short list of what to never do. Keep it to about one page.
A project that already has one: follow it wherever it differs from the defaults here.

**One icon set**
Rule: every interface icon comes from one line icon set, with the same size and stroke, in the color of the text beside it. Never use emoji as icons.
Example: all sidebar icons are 16 px with a 1.5 px stroke, instead of a house emoji next to a filled chart icon.

**Say what it does**
Rule: a headline says what the product does and for whom, in plain words. No exclamation marks or hype words.
Example: "Invoices for freelancers, paid in two days" instead of "Comprehensive workflow management solution for modern teams". Use a figure like this only when it is true.
Swap test: if the headline would fit a competitor's site, it is too general. Add the fact only this product can claim.
A clever slogan may stay, but second. The first line says what it is, for whom and why it is better: "Folding bike that fits under a desk", and below it "Small is the new fast."

**Words that give AI away**
Rule: replace stock words with the fact they hide. Watch for elevate, unlock, empower, seamless, effortless, supercharge, cutting-edge, game-changing, robust and world-class, and for lines like "In today's fast-paced world" or "It's not just X, it's Y".
Example: "Seamless setup" becomes "Set up in two steps, no code".

**Three-second opening**
Rule: within three seconds of landing, a visitor knows what is offered, who it is for and what to do next. One subject leads the first screen, with one short paragraph at most.
Example: a headline, one line, one button and one product picture, with the details further down.
Check it on a small laptop (1280 x 800) and on a phone: the headline, the line under it and the button are all visible without scrolling.

**Real content over generic**
Rule: use real logos, real data detail and clear status pills instead of generic icons and smooth decorative curves.
Example: transactions show the Adobe and Stripe logos with "Completed" and "In progress" pills, and the chart shows daily bars with a date tooltip.

**Navigation that frees space**
Rule: when a product has only a handful of main sections (about 5 or fewer), consider a top navigation bar instead of a sidebar so content gets the full width. With more sections, use a sidebar with short group headings instead of cramming them into the top bar.
Example: Dashboard, Loans, Deposits, Documents and Investments move into a top bar, and the cards get wider.
Counter-example: 8 sections plus search crowd a top bar, so they move into a sidebar grouped under Analytics, Engagement and Operations.

## 11. Dashboard data (apply on dashboards and data screens)

A dashboard should answer "what changed, and why" at a glance.

**Lead with the news**
Rule: the line under the greeting states what changed, with the number, and what needs attention. No mood copy. Pairs with Plain greeting, not a banner.
Example: "Streams are up 12.4% on September and 24 artists need a look" instead of "Your music is making waves".

**Most important first**
Rule: the chart or figure that answers the main question sits at the top and is the biggest; secondary stats are tucked beside or below it.
Example: the monthly streams chart moves from the bottom of the page to the top left, and the three stat cards stack in a narrow column on its right.

**Every number has a direction**
Rule: a key figure shows whether it is going up or down and against which period, ideally with a small trend line.
Example: "418,306 listeners" gets "up 8.9% vs September" and a sparkline, so nobody has to ask whether it is good news.
Color only the change, not the number, the name and the whole row. When everything is red or green, nothing stands out. Keep the plus, the minus or an arrow, for people who cannot tell the two colors apart.

**Show where the change comes from**
Rule: when a total moves, break it down by its main sources in the same chart so the reason is visible.
Example: the streams chart becomes a stacked chart split by Spotify, Apple, YouTube and Other, so it is clear the growth comes from Spotify.

**Show it on the thing itself**
Rule: when the data describes a real object, draw the object and put the numbers on it, instead of a separate chart people have to match up in their head.
Example: a rocket with see-through tanks shows how full each one is, with "64%" under the low one, instead of a donut chart with four colors and a legend. The same works for a seat map, a battery, a storage shelf or a floor plan.
Keep the exact number next to each part, and give screen readers the same facts as text. Use a normal chart for changes over time, because an object shows only this moment.

**One thing needs you**
Rule: on a screen people check to see if all is well, everything normal stays grey, and the accent goes only to what needs action. Say the problem, the deadline and the fix in one place.
Example: "Stage 2 oxygen is at 64%. Full in 9 minutes, lift-off in 38." with one orange button, "Top up oxygen". The low tank is the only other orange thing on the screen.
When nothing is wrong, say so in one quiet line. When several things are wrong, show the most urgent one first and count the rest. Charts that compare categories keep their own colors (see Matching category colors).

**The chart fits the question**
Rule: choose the shape by what people want to know, and let the title say the answer.
- How did it change? A line.
- Which is bigger? Bars, longest first, unless there is a natural order such as months.
- What is it made of? One stacked bar, or a pie with up to 5 parts.
- Do two things go together? Dots.
Example: "Sales up 23% since May" above a line, instead of "Sales by month" above twelve colored bars.
Bars always start at zero, or a small difference looks huge. No 3D, and no second scale on the right side.

**Show how fresh it is**
Rule: live numbers say when they were last updated, and they say so when they stop.
Example: "Updated 2 min ago". When the connection is lost, the numbers stay but turn grey, with "Last update 14:05, trying again".
Build hint: compare the time inside the last message with the time now. An open connection is not proof that new data is coming.

**Show what arrived**
Rule: when one source fails, the rest of the screen still works. The missing part says so in its own place, with "Try again".
Example: three of four shops load. The fourth card says "Could not load Store 4", and the total says "Total without Store 4".
Never show 0 for a number that did not load, because 0 is an answer.

**Matching category colors**
Rule: each category keeps one distinct color in every chart, legend and list on the screen. This is the exception to One accent: data colors are separate from the interface accent. Pick colors that stay distinct for color-blind viewers and always pair them with a label.
Example: Spotify is the same blue in the stacked chart, its legend and the "Streams by platform" list.

**Chart draw-in**
Rule: charts animate in once when the screen opens (bars rise, lines draw left to right) to show the data arriving, then stay still. When a filter changes, the shapes morph from the old values to the new ones instead of redrawing from zero. Keep it within the timing rules and fall back to a fade for reduced motion.
Example: the stacked area draws from left to right in about 400 ms when the dashboard opens; switching from Streams to Saves morphs the bars to their new heights.

## 12. Loading and speed (apply on every site)

Waiting is where people bounce. Remove the wait where you can and make the rest feel shorter. Use these alongside Skeleton handoff, Button to progress and the Doherty threshold.

**Prefetch on hover**
Rule: start loading the next page when the cursor rests on a link or a finger touches it, so the click opens instantly.
Example: hover a product card and its page loads in the background; the click opens it with no wait.
Build hint: add <link rel="prefetch"> on hover, or use the Speculation Rules API with moderate eagerness.

**Optimistic UI**
Rule: for quick actions that almost always succeed, show the result immediately and let the server catch up; if it fails, undo it and say so. For long or high-stakes actions (payments, uploads, downloads), use Button to progress instead.
Example: tap "Add to cart" and the count goes from 2 to 3 at once; if the request fails, it rolls back to 2 with "Couldn't add it, try again".

**Blur-up images**
Rule: images start as a tiny blurred version of themselves and sharpen when the full file arrives. Never show a blank box.
Example: product photos first show a soft color blur of each shirt, then fade into the sharp photo.
Build hint: a tiny (about 20 px) version as the background with filter: blur(), removed with a short transition when the image's load event fires.
Pictures further down the page load only when the visitor gets near: <img loading="lazy" width="800" height="600">. Never do this to the main picture of the first screen, which gets fetchpriority="high" instead, or the page feels slower.
Send pictures as AVIF or WebP in a few sizes (srcset), so a phone never downloads the computer version.

**Reserved space**
Rule: every image, embed and late-loading block has its size held before it loads, so nothing on the page jumps.
Example: the product photo box keeps its square shape while loading, so the title and "Add to cart" never shift under the user's thumb.
CSS: .photo { width: 100%; aspect-ratio: 1 / 1; }
Words first: the name, price and button show at once and never wait for the photos behind a full page spinner.

**Stable full screens**
Rule: full height sections on phones use svh units, so nothing jumps when the browser's address bar hides.
Example: the hero and its "Start free" button stay in place on the first scroll.
CSS: .hero { min-height: 100vh; min-height: 100svh; }
For app screens with a bar fixed at the bottom, use 100dvh instead, so the bar follows the visible area.

**Fix the slowest step first**
Rule: measure before changing anything. List how long each step takes, fix the one that takes the most, and leave the fast ones alone.
Example: sign in 50 ms, page 90 ms, big picture 860 ms, save 40 ms. Only the picture is worth the work.
Test like a real day: a slow phone connection, thousands of records and several people at once. With one user and ten rows everything feels fast. Measure again afterwards and tell the user both numbers.

**Find it fast**
Rule: what people search, filter and sort by has an index in the database, a request asks only for the fields it shows, and long lists arrive in pages.
Example: the orders screen loads the newest 50 of 200,000 orders with six fields each, instead of every order with everything in it.
Check: ask the database how it runs the slow request (EXPLAIN). If it reads the whole table to find a few rows, an index is missing. Do not add one to every column, because each index makes saving a little slower.
The app keeps a few database connections open and shares them (a pool). Opening a new one for every visit is slow, and a busy day uses them all up.

**Answer first, work after**
Rule: what the user does not need to see right now happens after the reply, in a queue: emails, picture sizes, reports, messages to other systems.
Example: "Create account" answers at once, and the welcome email goes out a moment later.
A job that fails is tried again and shows up somewhere a person looks. Never put the answer people are waiting for in the queue, such as whether the payment went through.

**Close to the visitor**
Rule: pictures, styles, scripts and public pages come from a network with servers near the visitor (a CDN), and the app and its database sit in the same region.
Example: from the Middle East to a server on the east coast of the United States, every question and answer takes at least a tenth of a second. A page that asks ten times in a row spends a full second only on travel.
Move things closer only after the slow step is known, because distance is often not the reason.

**Send less, build once**
Rule: text files travel compressed, pictures come in the size they are shown, and a page that is the same for everybody is built once and kept ready.
Example: the public price page is built when a price changes, not again for every visitor.
Things that rarely change, such as settings, menus and categories, are also kept ready. Write down when each one is thrown away, or people will see an old price.
Check: in the browser's Network tab, HTML, CSS, scripts and JSON show content-encoding br, zstd or gzip. Files with a version in their name can be kept for a year.
Never keep a page with a name, a cart, an order or an account in a shared cache, or one person can see another person's data.

**Save it in one go**
Rule: things that belong together are saved together and loaded together, not one by one.
Example: an order with 40 items is one save, not 40, and a list of 50 orders loads all customer names in one request instead of 50 more.
All or nothing: if one part fails, nothing is half saved. In reviews, look for a database call inside a loop.

**Ask together**
Rule: requests that do not need each other go out at the same time, and the same thing is asked only once.
Example: profile 200 ms, orders 300 ms and messages 250 ms take 750 ms one after the other, and about 300 ms together.
In reviews, open the Network tab and look for a staircase, and for one address called twice by two parts of the page.

**Do not wait forever**
Rule: every outside service (maps, delivery prices, AI, payments) gets a time limit and a plan for when it is silent. The rest of the page never waits for it.
Example: the delivery company does not answer within 3 seconds, so the page says "The delivery price shows in the next step" and the shopper goes on.
Payments are different: when no answer comes, check what happened before trying again, so nobody pays twice.
"Refused" and "no answer" need different words. Refused: "Your card was declined, nothing was charged." No answer: "We are checking your payment. Please do not pay again." Every try of one order carries the same ID, so the server can see that it is the same order.

**Only what this page needs**
Rule: a page loads the code for what is on it. Heavy parts, such as a map, an editor or a chat, load when someone opens them, and packages nobody uses are removed.
Example: the login page does not download the charts of the dashboard.
Things from other companies (chat bubbles, trackers, video players) start after the page can be read and used. List them now and then, and remove the ones nobody looks at.

**Wait for a pause in typing**
Rule: a live search asks the server about 300 ms after the last letter, not at every letter, and the newest question cancels the older ones.
Example: typing "shoes" sends one request instead of five, and a late answer for "sho" can never replace the answer for "shoes".
A list that is already on the page filters at once, with no wait.

**Draw only what shows**
Rule: in very long lists the browser draws only the rows near the screen.
Example: in our test, 5,000 rows on a slowed-down phone setting were ready in 245 ms instead of 646 ms with one line of CSS.
CSS: .row { content-visibility: auto; contain-intrinsic-size: auto 56px; } with the real height of a row.
For more than a few thousand rows, load them in pages or use a list part that keeps only the visible rows.

**Measure real visitors**
Rule: the speed that counts is what visitors really get, on their own phones and connections. A lab score, such as Lighthouse, helps to find the cause, but it is not the result.
Example: the score says 98, yet one visit in four waits 5 seconds for the main picture, because those people use old phones.
Good for at least 75% of visits: main content within 2.5 seconds, reaction to a tap within 200 ms, layout shift under 0.1. PageSpeed Insights shows these for free once a site has enough visitors.

**Text first, reveal second**
Rule: the page can be read before any animation runs, and also when the script fails. Never ship text that starts hidden and waits for a script to show it.
Example: the script is blocked on an office network and the visitor still sees every section. When it runs, only the parts further down fade in.
CSS: .js .reveal { transition: opacity 400ms, transform 400ms; } .js .reveal:not(.in) { opacity: 0; transform: translateY(12px); }
Build hint: the script that adds .in is the same one that adds .js to the page, so if it never runs, nothing is hidden. Mark only blocks below the first screen. Check: turn JavaScript off, reload, and read the page from top to bottom.

**Steady fonts**
Rule: when the brand font arrives, the text must not jump. Load the main font early and give the fallback font matching proportions.
Example: the headline shows at once in a fallback font and switches to the brand font with no line moving.
Build hint: preload the main font file, font-display: swap, and size-adjust on the fallback @font-face. Load only the weights in use.

**No scrollbar jump**
Rule: the page does not move sideways when the scrollbar appears or disappears, so keep its place free from the start.
Example: open a window over the page and the title behind it stays exactly where it was. Without this it jumped about 7 px in our test, and the whole page with it.
CSS: html { scrollbar-gutter: stable; } and the same on boxes that scroll inside, such as a long list in a panel.
It matters on most Windows computers and on a Mac with a mouse. Phones and trackpads draw the scrollbar over the page, so nothing jumps there and the line does nothing. That also means it is easy to miss on a MacBook: test it with "Show scroll bars: Always".

**Steady controls**
Rule: nothing the user is about to tap moves because something else changed. Reserve the space for messages, banners and longer labels.
Example: "Save" turns into "Saving..." without changing width, and an error under a field does not push "Pay" away from the finger.
Fix the cause, not the look: a fade over a jump is still a jump. A menu item that turns bold when pointed at moves its neighbors too.
Check: load the page on a slow connection with the cache off, at phone and computer width, and keep watching for three seconds after it looks ready.

**No white flash**
Rule: moving between pages crossfades instead of flashing a blank white screen.
Example: click "Shop now" and the current page fades straight into the collection page.
CSS: @view-transition { navigation: auto; } on both pages.

**Streaming results**
Rule: show results as they arrive instead of waiting for the full set.
Example: search "cotton tee", the first match appears at once and the rest fill in below it while "4 found" counts up.
For AI answers, let the text fade in word by word as it arrives, without slowing it down for effect.

**The right loader for the wait**
Rule: choose the loader by how long the wait really is.
- Under 1 second: show nothing, because a loader that flashes by is only a distraction
- 1 to 10 seconds: a skeleton when a whole page or list loads, a spinner or Button to progress when one small part loads
- Over 10 seconds: Honest progress, or Leave and get notified
Example: the orders list shows six grey rows, exactly as tall as the real ones, and nothing moves when the orders arrive.
A skeleton is a promise about the layout. If the real content is not known yet, use a spinner.
When it takes too long: a timer adds words at about 5 seconds, such as "Still loading, your connection looks slow", and "Try again" at about 15.
Do not use skeletons to hide a slow page. Studies disagree on whether they feel faster: in one with 136 people the skeleton felt the slowest (Viget, 2017), and a small later one found that a slow wave from left to right felt shorter than a pulse. Make the page faster first.

**Honest progress**
Rule: long tasks show a real percentage and named steps, never a spinner that loops with no end.
Example: an upload shows "27 of 48 MB, 56%", then moves through Uploading, Processing and Done.

**Preload the next batch**
Rule: on long lists, load the next set of items before the user reaches the end.
Example: more products start loading about 600 px before the bottom, so scrolling never stops at a spinner.
Build hint: an IntersectionObserver with rootMargin: '600px' on an element at the end of the list.

**Auto-retry countdown**
Rule: when a request fails because the connection dropped, retry automatically with a visible countdown that waits longer each time, offer "Retry now", and confirm when it works.
Example: "Connection lost, retrying in 3 s", then 6 s, then 12 s; when it reconnects, a "Back online" toast slides in and the content loads.

**Leave and get notified**
Rule: jobs that take more than a few seconds (exports, reports, large uploads) run in the background; the user keeps working and gets a notification when the result is ready.
Example: tap "Export sales report", the button shows "Exporting...", the user moves on to Products, and a toast with "Download" appears when the file is ready.

## 13. Phones (apply on every site)

Small fixes that make a site feel like an app on a phone. Most do not show up in a desktop browser, so test on a real phone, or say that it was not tested on one.

**No stuck hover**
Rule: hover effects run only on devices with a real pointer, because on touch they stay on after a tap.
Example: a card that lifts on hover does not stay lifted after a tap.
CSS: @media (hover: hover) and (pointer: fine) { .card:hover { transform: translateY(-2px); } }

**Instant tap**
Rule: a control reacts the moment the finger lands, with its own pressed state instead of the browser's grey flash, and holding it does not select its text.
Example: "Add to cart" shrinks slightly on touch, with no grey box around it.
CSS: button, a { touch-action: manipulation; -webkit-tap-highlight-color: transparent; } button { user-select: none; } and always keep an :active style. Leave normal text selectable.

**No zoom on inputs**
Rule: form text is at least 16 px on phones, because iPhones zoom into smaller fields. Never fix this by turning off zoom.
Example: tapping "Email" keeps the page still.
CSS: input, select, textarea { font-size: 16px; }

**Right keyboard**
Rule: each field opens the keyboard that fits it and lets the phone fill in what it knows.
Example: a one-time code opens the number pad and offers the code from the message; the email field shows the @ key.
Build hint: type="email", type="tel", inputmode="numeric" or "decimal", autocomplete="one-time-code", and enterkeyhint for the return key.

**Safe areas**
Rule: backgrounds reach the screen edges, while buttons and text stay clear of the notch and the home bar.
Example: a sticky buy bar fills the bottom edge, and its button sits above the home bar.
Build hint: viewport-fit=cover in the viewport tag, then padding-bottom: calc(16px + env(safe-area-inset-bottom, 0px));
A bar fixed at the bottom never covers the end of the page: give the content the height of the bar as extra space below, and set scroll-padding-bottom to the same height, so the field in use is never behind it.

**Contained scroll**
Rule: scrolling inside a sheet, menu or chat never moves the page behind it.
Example: reach the end of the filter list and the product grid behind stays still.
CSS: .sheet-content { overflow-y: auto; overscroll-behavior: contain; }

**Rearrange, don't shrink**
Rule: a smaller screen gets a new arrangement, not a smaller copy. Three columns become two, then one, in order of importance, and wide pictures turn or get a new crop.
Example: a rocket lies flat across the desktop and stands upright on the phone with its numbers beside it, while the button that needs a tap stays on the first screen.
CSS: .wrap { container-type: inline-size; } .board { display: grid; gap: 16px; } @container (min-width: 560px) { .board { grid-template-columns: 1fr 1fr; } } @container (min-width: 900px) { .board { grid-template-columns: repeat(3, 1fr); } .first { grid-area: 1 / 2; } }
Write the most important block first in the HTML and move it only on wide screens, so the phone, the keyboard and screen readers all start with it.

**Tables that fit a phone**
Rule: a wide table keeps its first column in place while the other columns scroll, so people always know which row they are reading. With only a few rows, turn each row into a small card instead.
Example: in a plan table, "Monthly" and "Yearly" stay on the left while price, limits and support slide past.
CSS: .table-wrap { overflow-x: auto; } .table-wrap :is(th, td):first-child { position: sticky; inset-inline-start: 0; background: var(--surface); }
Set a solid background on that column, or the text sliding under it shows through.

**Rows that snap**
Rule: a sideways row of cards stops exactly on a card, never halfway, and part of the next card stays visible.
Example: swipe the product row, and it settles with one full card and the edge of the next.
CSS: .row { display: flex; gap: 12px; overflow-x: auto; padding-inline: 16px; scroll-padding-inline: 16px; scroll-snap-type: x mandatory; } .row > * { flex: 0 0 85%; scroll-snap-align: start; }
Stop at the start edge by default, as Apple does on its Mac page. Stop in the center only when one card at a time is the star, with space at both ends so the first and last card get there too: .row.star { padding-inline: 7.5%; scroll-padding-inline: 0; } .row.star > * { flex-basis: 100%; scroll-snap-align: center; }
Every card must fit on the screen. If one can be wider, use x proximity instead of x mandatory, or part of it cannot be reached.

**Big numbers on one line**
Rule: a price or a total never breaks over two lines and is never cut. Its size follows the width of its card.
Example: "$1,284,930.00" shows at about 17 px in a half-width card on a phone and at 32 px on a computer.
CSS: .card { container-type: inline-size; } .amount { font-size: clamp(16px, 13cqi, 32px); white-space: nowrap; }
Set the middle number with the longest real amount. On phones narrower than about 360 px, put one card on each row.

**Matching browser bar**
Rule: the browser bar takes the color of the top of the page, in light and dark mode.
Example: a dark header meets a dark bar instead of a white strip.
Build hint: one theme-color meta tag per color scheme, and the same color as the page background, because some browsers read that instead.

## 14. Real data (apply on every site)

A design that only works with perfect sample data is not finished.

**Worst-case test**
Rule: before handing over, try the screen with realistic awkward data: a very long name, a one-letter name, a long email, a missing photo, 0 items, exactly 1 item, 1,000 items, a huge price, and 200% text zoom.
Example: a customer with a long double surname and a long company email must not push the "..." menu off the row.
CSS: min-width: 0 on the text column, flex-shrink: 0 on avatars, icons and buttons.
Use awkward data that could be real, never "aaaa" or lorem ipsum, and look up the longest value the form or the database accepts. If there is no limit, that is a finding too. While building, a small switch (Normal, Worst, Empty, One, 1,000) shows every case quickly. It never goes live.

**Cut text with care**
Rule: wrap what people need in full, shorten what is extra, and never cut prices, dates or amounts. When items differ at the end, cut the middle. Shortened text can always be read in full somewhere.
Example: "Invoice-2026-final-v3.pdf" becomes "Invoice-20...-v3.pdf", so versions stay distinct.

**Right numbers and dates**
Rule: counts use the right plural, and numbers, currencies and dates follow the visitor's language. Recent times are relative, older ones are real dates.
Example: "1 item", "2 items", "1,284 members", "3 hours ago", then "12 March" instead of "287 days ago".
Build hint: Intl.PluralRules, Intl.NumberFormat and Intl.DateTimeFormat. Arabic has six plural forms, so never just add a letter.

**Ready for right to left**
Rule: on sites with Arabic or Hebrew the whole layout mirrors: reading order, alignment, back and next arrows, and slide directions. Logos, phone numbers, code and media controls stay as they are.
Example: in Arabic the sidebar moves to the right and "Next" points left, while the play button still points right.
CSS: margin-inline-start, padding-inline and text-align: start instead of left and right, with dir="rtl" on the page. Use an Arabic font with looser line height, no letter spacing, and room for labels that grow by a third.

**Pages that run themselves**
Rule: every block fills itself from content the team already publishes. Do not design a block that needs a person to update it, such as "Coming soon", "Out today", countdowns, hand-picked lists or a special photo for each item, unless the user asks for it and someone will own it.
Example: a news homepage shows the newest post, the latest posts and the newest guides, all pulled in automatically, instead of a "Next drop" block that is wrong the day after.
Check: imagine nobody touches the site for three months. If any line would then be false, remove it or make it automatic.

**Look before handing over**
Rule: never hand over a page that was only written. Open it in a real browser, look at it, and use it.
Example: take screenshots at 360, 390, 430, 600, 768, 1024, 1280, 1440 and 1920 px, click through the main path once, submit the form with a mistake in it, and check that the browser console shows no errors. If a check could not be done, say which one.
Then try to break it: paste a very long text, press Escape or Back halfway, do the same thing twice, reload in the middle. Tell the user what was tried and what it showed.

## 15. Photos and page rhythm (landing pages, shops, company sites)

**Pictures prove the words**
Rule: each picture shows what the text beside it claims, not just the same topic. Use the brand's own photos and real screenshots first, and never show another company's product as yours.
Example: "Rooms from $95" shows the whole room with its bed and window, not a close-up of a pillow; "Track every order" shows the real tracking screen.
If the product already runs, open it and take the picture yourself, with sample data and no real customer's details. Show the one part that proves the point, large enough to read.

**Crop for the subject**
Rule: choose what stays in view at each screen size, never the automatic center crop, and let the main photo be large instead of a small box beside the text.
Example: on a phone the banner still shows the sneaker, not the empty floor next to it.
CSS: object-fit: cover; object-position: 70% 40%; set separately for phone and desktop.

**One light**
Rule: all photos on a page look like one shoot: similar brightness, warmth and style. Do not mix photos and drawings of the same thing.
Example: a warm evening photo next to a cold studio shot is corrected to match, or replaced. Correct the light only, and keep the product's real color.

**Words on the calm part**
Rule: text on a photo sits where the picture has the least detail. If it needs help, darken only the area behind the text, not the whole photo.
Example: the headline sits on the sky with a soft fade under it, and the product stays bright. Check the contrast on the phone crop too.
Plan for it: choose or shoot photos with empty space on one side (sky, a plain wall, a soft gradient), so the text has a place to go.

**Product over type**
Rule: let the product overlap a big headline a little, so the page gains depth and the product becomes the hero. Once per page, and every word stays readable.
Example: a keyboard sits across the bottom edge of "Type better", covering only the feet of the letters. Check it on the phone size too, where the overlap often hides a word.
Build hint: the headline stays real text behind a cut-out image (transparent PNG or WebP), never text baked into the picture.

**The product's own world**
Rule: an empty screen, such as a login page or a plain hero, can show a scene from what the product is about, instead of a random gradient.
Example: a flight app logs in above the clouds, with shadows that pick up the color of the sky, while the form stays plain and easy to read.
Use one scene only, keep it light to load, and make sure the screen still works without it.

**Change of pace**
Rule: never use the same layout three sections in a row, and let each section answer one new question. Alternate wide, normal and narrow sections.
Example: hero, full width product screen, short customer quote, three features, prices, questions, final button, instead of six rows of text beside a picture.
Inside a section too: give the main feature about twice the space of the others, with the product shown in it, instead of three equal boxes.

**Quiet parallax**
Rule: a background may move a little slower than what is in front of it, to give one scene depth. Once per site, usually in the hero, never behind text people read.
Example: behind a sneaker the city moves about 40 px while the page scrolls 400 px, so the shoe seems to stand in front of it.
CSS: @media (prefers-reduced-motion: no-preference) and (min-width: 768px) { @supports (animation-timeline: scroll(root)) { .hero .back { animation: drift linear both; animation-timeline: scroll(root); animation-range: 0 100vh; } } } @keyframes drift { to { transform: translateY(80px); } }
It is off on phones and with reduced motion, because it makes some people dizzy. Make the background taller than its box, so no edge shows. Write scroll(root), because plain scroll() follows the hero itself when the hero hides its overflow, and then nothing moves.

**Moving pictures can stop**
Rule: video starts without sound, and anything that moves by itself for more than 5 seconds has a pause button.
Example: the hero video plays muted with a small "Pause" in its corner, and the row of customer logos stops when someone points at it, tabs into it or taps pause.
With reduced motion, show the best still frame with a play button instead.

The next six are big effects. Pick one for the whole page, never two, and only when it shows the product. The page must also work without it.

**Text as a window**
Rule: a photo or a film shows through the letters of one short, heavy word.
Example: a surf school writes "SURF" across the screen and the waves move inside the letters.
CSS: .word { color: #0b3d5c; } @supports (background-clip: text) or (-webkit-background-clip: text) { .word { background: url(waves.jpg) center / cover; -webkit-background-clip: text; background-clip: text; color: transparent; } }
One word of about 4 to 8 letters, never a sentence. Choose a picture that is darker than the page everywhere, or parts of the letters disappear. The word stays real text.

**Sideways story**
Rule: while the visitor scrolls down, a row of pictures moves sideways, and then the page goes on. For one collection of 4 to 8 items.
Example: a furniture shop shows six chairs this way. On a phone the same row is simply swiped.
CSS: start with a normal swipe row (Rows that snap), then @media (min-width: 768px) and (pointer: fine) and (prefers-reduced-motion: no-preference) { @supports (animation-timeline: view()) { .side { height: 300vh; view-timeline: --side block; } .side .pin { position: sticky; top: 0; height: 100svh; overflow: clip; } .side .row { width: max-content; overflow: visible; animation: side linear both; animation-timeline: --side; animation-range: contain 0% contain 100%; } } } @keyframes side { to { transform: translateX(calc(-100% + 100vw)); } }
Keyboard: without help, Tab reaches items that are off the screen. A small script scrolls the page to the item in focus: row.addEventListener("focusin", e => scrollTo(0, side.offsetTop + Math.min(1, e.target.offsetLeft / (row.scrollWidth - innerWidth)) * (side.offsetHeight - innerHeight))).

**Cards that stack**
Rule: big cards stop near the top one after the other, and the next one slides over the last, so a short story builds up. Good for 3 to 5 steps or services.
Example: a florist shows "Bouquets", "Weddings" and "Plants", and the edge of each earlier card stays visible.
CSS: @media (min-height: 700px) { .stack > * { position: sticky; top: calc(80px + var(--i) * 16px); } } with --i: 0, 1 and 2 on the cards.
Each card has a solid background and fits in the window, or its end can never be read. In low windows they are a normal list.

**Endless strip**
Rule: one line of short words or logos moves slowly and never ends. It sets a mood and never carries something people must read.
Example: "Oak, Walnut, Ash, Birch" passes under the hero of a furniture maker, about 20 seconds a round.
CSS: .strip { display: flex; overflow: hidden; } .strip > ul { flex: none; display: flex; gap: 48px; min-width: 100%; justify-content: space-around; margin: 0; padding: 0; padding-inline-end: 48px; list-style: none; animation: strip 20s linear infinite; } @keyframes strip { to { transform: translateX(-100%); } } .strip:is(:hover, :focus-within) > ul { animation-play-state: paused; }
The list is there twice, the second time with aria-hidden="true". It has a pause button (Moving pictures can stop), stands still with reduced motion, and moves the other way on right to left pages.

**Scroll plays the film**
Rule: scrolling turns or opens the product step by step, forward and back. Only when the movement explains the product.
Example: a shoe turns around once while the page scrolls, and stops where the sole can be seen.
Build hint: about 60 to 120 small pictures drawn one after the other, or a short video in which every frame is a keyframe, because a normal video jerks when it is moved by hand. Load it after the rest of the page. Phones and reduced motion get one good still picture, and the facts are written next to it.

**Color changes with the section**
Rule: the page background moves to a new calm color when a new part begins, so each part has its own mood.
Example: a yoga studio goes from white to a pale sand in about 400 ms when "The studio" reaches the middle of the screen.
Use two or three brand colors, all light or all dark, so the text stays readable at every moment in between. Measure the contrast on each one.

**A footer that does its job**
Rule: people go to the footer to find something: contact, opening hours, delivery and returns, prices, legal pages, language, social links. Those come first, in 2 to 4 short groups with plain names.
Example: a shop has "Help", "Shop" and "Company", a real email address, and the main button once more above them.
Every link leads somewhere, the year updates itself, and on a phone it is not a wall of 40 links.

**One idea for the last screen**
Rule: after the useful links, the footer may have one idea that belongs to this brand. Pick one:
- The scene goes on: a drawing or photo that ends the page like the last frame of a film
- The big name: the logo across the full width, uncovered as the page slides up
- The real product: a small working piece of it to try
- Light at the mouse: the dark footer is lit where the mouse points, and everything is readable without it
Example: a travel site ends on its own landscape at dusk, with the links on the quiet sky.
CSS for the slide: main { position: relative; z-index: 1; background: var(--page); } footer { position: sticky; bottom: 0; z-index: 0; }
It works only when the footer is lower than the window, so check it on a small laptop and on a phone.

## Reference sites for inspiration
Use these when a design looks generic. Take ideas, never copy a design.
- scrollshaders.com: shader effects that bring a page to life
- scrolltide.co: a library of website sections and landing page layouts
- cta.gallery: call to action designs
- footer.design: website footers
- vantaui.com: real interfaces from SaaS products, dashboards and landing pages
- component.gallery: how real design systems build each part, such as tabs, menus and tables
- godly.website: a gallery of strong websites (it may open as recent.design)
- realtimecolors.com: try colors and fonts on a real page before building
- fontshare.com: free, good quality fonts, useful when no brand font is set
- reactbits.dev: free animated React components; pick one with a purpose, never a whole page of effects
- mobbin.com: real screens and flows from well-known apps, searchable by step, such as checkout or sign up (partly free)
- 60fps.design: recorded iPhone app animations, good for studying timing (partly free)
- inspora.design: hand-picked websites, logos and icons
- bencho.dev: React components that can be tried and adjusted before use (check its prices)
- 21st.dev: a very large library of React components and screenshots of real sites (free to start). Take one part with a purpose and give it the site's own colors, sizes and corners
- Free React parts for one job each: mapcn.dev (maps), github.com/bklit/bklit-ui (charts), ui.trophy.so (streaks and points), ui.elevenlabs.io (voice), assistant-ui.com (AI chat), kibo-ui.com (plans and timelines), fancycomponents.dev (playful text) and coss.com/ui (forms, check its license). Take one part, then give it the site's own look
- styles.refero.design and github.com/VoltAgent/awesome-design-md: DESIGN.md files written from well-known sites. They are unofficial, so learn how a good one is written and never ship a copy of another brand's look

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

## Quick review checklist
- Did we ask for the user's top three liked sites, and does the result reflect what they like about them?
- Does every animation explain something?
- Do frequently used actions (palettes, shortcuts, everyday menus) respond instantly without animation?
- Are durations within 150 to 500 ms, with ease-out on enter and exit, and can every animation be interrupted halfway?
- Is there a reduced motion fallback?
- Does every tap respond in under 400 ms?
- Do menus and detail views grow from what was clicked?
- Is the main action the biggest, easiest target, with as few competing choices as possible?
- Are there no more than 1 or 2 signature animations on the screen?
- Is there one primary button, and does it stay in the same spot through the flow?
- Is the total price visible before checkout, and does the buy button stay in view?
- After "Add to cart", does the small cart stay until it is closed, with "Checkout" and "Keep shopping"?
- Does a loading button keep its size and the keyboard's place?
- Is the first line clear about what it is, with any slogan below it?
- Is there at most one big scroll effect, and does the page work without it, with the keyboard and on a phone?
- Does the footer hold what people look for there, and is the end of the page never hidden behind a fixed bar?
- Do Back, a reload and a shared link keep the filters and the open tab?
- After a failed form, is there one list of what to fix, and is unsaved work never lost?
- Do cards lift by about 1% instead of jumping, and do all greys lean to the same side?
- Do forms have labels above inputs, inline validation and errors that explain the fix?
- Do empty, selected, disabled and error states explain themselves?
- Do nested rounded corners follow the concentric rule?
- On a 360 px wide phone, does nothing scroll sideways, does no button text wrap, and does the hero stay still when the address bar hides?
- Can the main path be finished with the keyboard only, with a clear focus ring, and does Escape close every window and return to where it was opened?
- Is every status written in words as well as color, does every useful picture have a description, and does every icon button have a name?
- Can anything that moves for more than 5 seconds be paused, and does no video start with sound?
- Does each block use only 1 or 2 alignment lines, and do all greys share one hue?
- Does a shared link show a title, description and preview image?
- Does every picture prove the text beside it, in one consistent light, with the subject still in view on a phone?
- Does the layout change before a third similar section, and does every screen show where the user is and how to leave?
- Were the detail transitions named explicitly in the prompt or brief?
- Are prices and live numbers tabular, and are icons optically centered?
- Are borders semi-transparent and shadows layered?
- In dark mode, is the background dark grey with lighter surfaces, unless the brand uses black?
- Do small icons have a tap area of at least 44 px on touch?
- Do delayable actions offer Undo, and do the remaining confirmations name the action and the item, with no "Are you sure?", "OK" or raw error code?
- Does an empty screen say if there is nothing yet, nothing that matches, or a loading problem?
- Does the loader fit the wait, does the skeleton match the real layout, and does a slow connection get words and "Try again"?
- Did the Unslop pass remove the slop signs (decorative gradients, AI badges, emoji, banner cards, duplicate figures, hype headlines, blobs and robots)?
- Are the design decisions saved in DESIGN.md, and does this change follow it?
- Do all icons come from one set with the same size and stroke, and are gaps inside groups smaller than gaps between them?
- Is spacing one consistent value, with one accent color used only where it matters and the brand's own colors and fonts kept?
- Are headlines balanced, scroll rows masked at the edges and buttons tactile when pressed?
- Does motion use the strong ease-out curve within the timing rules?
- Are gutters measured and equal, with no glow behind cards unless the brand calls for it?
- On dashboards: does the subtitle state what changed, is the key chart first, does every number show its direction and source, and do category colors match across charts?
- Do links prefetch, do images blur up into reserved space, and do pages crossfade without a white flash?
- Do quick actions update optimistically, do long tasks show honest progress or run in the background, and do dropped connections retry on their own?
- On phones: no stuck hover, no zoom on inputs, the right keyboard, buttons clear of the notch and home bar, and no scrolling behind open sheets?
- Was the screen tried with long names, missing photos, 0, 1 and 1,000 items, and 200% zoom, and does it mirror correctly in Arabic when the site supports it?
- If nobody touched the site for three months, would every line still be true?
- Was the page opened in a real browser from 360 to 1920 px wide, does the content stay centered on the widest one, and was the main path clicked through?
- With JavaScript off, can the whole page still be read?
- Was the slowest step measured and fixed, do text files travel compressed, and is nothing personal kept in a shared cache?
- Do long lists load in pages, does every search and sort have its index, and does slow work run after the reply?
- Do requests go out together, does every outside service have a time limit, and does live search wait for a pause in typing?
- With the scrollbar always visible, does nothing jump when a window opens or the page grows?
- Do counters have room for one more digit, and is only the change colored, not the whole row?
- On landing pages, is the space above a section clearly bigger than the space under its heading?
- Was every form sent once, and does it say "Sent" only when it really arrived?
- Do the colors split into a calm background, a structure color and a small accent that sits on the main button?
- Is long text left-aligned, do headings sit closer to their own text than to the block above, and do mixed text sizes share one baseline?
- Do button labels say what happens, in sentence case, with more space on the sides than above and below?
- In pills, is the icon centered in its round end, and does the text have equal visible space?
- Are things separated by space before lines, and do inputs still have a visible border?
- Do text sizes come from one scale, and do things with the same job share one look?
- Are optional fields marked, formats shown before typing, and messy input accepted?
- On a phone, do wide tables keep their first column and do sideways rows stop on a full card?
- Does the last screen say what happens next?
- On status screens, is the accent only on what needs action, with the problem and the fix together?
- On tablet and phone, was the layout rearranged by importance instead of shrunk?
- Do pricing plans line up, and is everything in them readable without hovering?
- Does all text pass the contrast minimum, and does nothing move under the finger when labels, errors or fonts change?
- In three seconds, is it clear what is offered and what to do next, with no stock AI words and no invented proof?
- Can people buy without an account, and is a discount from a link already in the cart?
- Does a window nobody asked for wait for a good moment, and stay away once it is closed?
- Do screen readers hear changes such as "Added" or "12 results"?
- If one source fails or the connection drops, does the screen say so, without showing 0 or old numbers as new?
- Does every chart answer its question, with bars from zero and a title that says the result?
- Is the order of the screen still clear in greys?