# Motion

Sections 1, 2, 3 and 5. Pick per screen, with at most 1 or 2 signature animations. The timing rules are in SKILL.md under Global rules.

## 1. Feedback and confirmation

**Pulse to confirm**
Rule: confirm success on the element the user touched, not with a separate pop-up.
Example: tap "Save", the button pulses once and shows a check mark for 1 second, then returns to "Save".

**Button to progress**
Rule: when an action takes time, the button itself becomes the progress indicator.
Example: tap "Download", the button fills from one side like a progress bar, then shows a check.
The button keeps its size: the label and the spinner share one place and only one of them shows, so nothing beside it moves. Use aria-disabled="true" and ignore more taps instead of disabled, because a disabled button loses the keyboard's place.
CSS: .btn { display: inline-grid; } .btn > * { grid-area: 1 / 1; place-self: center; } .btn .wait { opacity: 0; } .btn[aria-disabled="true"] .label { opacity: 0; } .btn[aria-disabled="true"] .wait { opacity: 1; }

**Hold to confirm**
Rule: dangerous actions need a press and hold, not a single tap.
Example: hold "Delete" for 1.5 seconds, a fill sweeps across the button; let go early and the fill drains back and nothing happens.

## 2. Continuity (the user always knows where things came from)

### Opening and closing

**Expand the same element**
Rule: open details by growing the element that was clicked, never by opening an unrelated pop-up.
Example: tap a product card, the card itself expands into the full product view; close it and it shrinks back into its spot.
Build hint: shared element transitions (View Transitions API, a FLIP animation, or a shared layoutId in Framer Motion).

**Pull back to thumbnail**
Rule: an open photo closes by dragging it. It follows the finger exactly and shrinks a little as it moves; let go and it flies back into the thumbnail it came from.
Example: pull a product photo down, the page behind starts to show, release and the photo lands back in its spot in the gallery. Keep the "x" and the Escape key for everyone who does not drag.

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

**Turn it over**
Rule: when a thing has a real back, flip it to show that side, instead of opening a new window. Use it only for objects people know have two sides.
Example: tap "Show code" on a payment card and the card turns to its back with the security code; a loyalty card turns to show its barcode.
CSS: .card { transform-style: preserve-3d; transition: transform 400ms cubic-bezier(.22, 1, .36, 1); } .card.back-up { transform: rotateY(180deg); } .side { backface-visibility: hidden; } .side.back { transform: rotateY(180deg); }
It turns on a tap, never only on hover, and the side facing away gets the inert attribute, so the keyboard and screen readers skip it.

**Reveal with masks**
Rule: new content appears from behind a shape, not by popping in.
Example: a hero image is revealed by a wipe from left to right, as if a curtain opens.

### Moving along

**Tab pill glide**
Rule: the active tab highlight travels between tabs instead of jumping.
Example: switch from "Monthly" to "6 Months", the pill's front edge leads and the back edge catches up, like it is being pulled.
On a phone tab bar the marker can be a pill, an underline, a small dot, or the active tab opening to show its name. Pick one, and hide the other names only when their icons are universal.

**Traveling tooltip**
Rule: in a row of buttons, one tooltip slides from button to button instead of closing and opening again. The first one waits a moment before it appears; the next ones show at once.
Example: hover "Copy", then "Share", and the same bubble glides over while its text changes to "Share with team".

**Toolbar at the selection**
Rule: controls appear next to what the user just selected, not in a fixed bar far away. Keep them clear of the selected text and inside the screen.
Example: select "Launch next Friday" and a small bar with bold, italic and link opens just above those words.

**Step slide**
Rule: inside a panel or multi-step flow, the next step slides in from the right with a light blur that clears as it lands, and going back slides the other way (mirrored on right to left sites).
Example: pick a payment method, the amount screen slides in; tap back and the list returns from the left.

**Product switch**
Rule: choosing another flavor, color or scent changes the product and the color around it in one move, in the direction of the choice. The name, price and button stay in their places.
Example: go from strawberry to lime, the red can slides out left, the green can follows from the right, and the panel behind turns from red to green in about 350 ms.
Preload the next picture, so the new product never arrives after its color. Check that the text is readable on every color.

**Fly to the cart**
Rule: people miss a change that happens away from where they are looking, so connect the tap to the place that changed.
Example: tap "Add to cart", a small copy of the photo travels to the cart icon in about 400 ms, and the count goes from 1 to 2 as it lands. The item is really added at the tap, not after the animation. With reduced motion, the cart icon pulses once instead.

## 3. Micro-interactions (feel and personality)

### Controls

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

**Liquid fill**
Rule: celebratory actions can feel rewarding, used sparingly.
Example: tap the heart, it fills like a glass of liquid, sloshes once, then settles.

### Dragging

**Flick to dismiss**
Rule: a dragged sheet, toast or card follows the finger exactly, and closes on a long drag or a quick flick. It leaves the same way it came in, and springs back if the user lets go early.
Example: a cart sheet that slid up from the bottom closes with a short fast swipe down, without dragging it halfway.

**Velocity tilt**
Rule: dragged elements react to how fast they move.
Example: drag a chat bubble or card quickly, it tilts in the direction of travel; slow down and it straightens.

**Rubber band past the edge**
Rule: scrolling or dragging past the end stretches a little, then bounces back.
Example: pull past the top of a list, it stretches, then springs back instead of hitting a hard wall. The bounce tells the user they reached the end and the app did not freeze.
Build hint: phones already do this for normal page scrolling, so leave that native; build it only for custom drawers, carousels and sliders.

### Under the mouse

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

## 5. Detail transitions (name them, or AI tools skip them)

These small transitions separate a crafted interface from a generated one. AI builders rarely add them unless they are named, so name the ones you want in the prompt or brief. Pick a few per screen; the 1 or 2 signature animation limit still applies.

### Words and numbers

**Text reveal**
Rule: headlines arrive line by line or word by word, not all at once.
Example: the hero headline rises in line by line with a soft blur on page load.
Build hint: use a CSS animation and not a script that unhides the text, so the headline can always be read.

**Text decode**
Rule: a headline can scramble through random characters and resolve into the final words. It is a signature effect, so use it once per page at most, and keep the final text available to screen readers.
Example: the hero headline flickers through letters for about half a second and settles on the real headline.

**Text state swaps**
Rule: when a label changes, the old word leaves and the new one arrives in the same spot.
Example: "Copy" turns into "Copied" with a quick slide and fade, then back after 2 seconds.

**Number odometer**
Rule: changing numbers roll each digit into place like an odometer, never a plain swap. Only the digits that change move. Pair it with Tabular numbers so the width never jumps.
Example: the cart count goes from 2 to 3, the new digit rolls up into place while the old one rolls out; a total going from $1,180 to $1,240 rolls only the last three digits.
While someone drags a slider or types, the right number shows at once, without rolling.

**Shimmer text**
Rule: a light sweep across text shows that something is working.
Example: "Generating..." has a light shimmer passing across it until the result is ready.

**Organic shimmer**
Rule: the shimmer on grey loading boxes is one soft, slow wave that moves in the reading direction, about 1.5 to 2 seconds per pass. No fast flicker and no blocks that pulse on and off.
Example: a wide band of light drifts across the placeholders from left to right (right to left in Arabic). With reduced motion the blocks stay still.

**Input clear with dissolve**
Rule: clearing a field dissolves the text instead of deleting it instantly.
Example: tap the "x" in a search field, the typed text blurs and fades out, then the placeholder fades back in.

### Under the mouse

**3D tilt**
Rule: hero cards and feature images tilt slightly toward the cursor on hover (desktop only).
Example: hover a pricing card, it tilts a few degrees toward the mouse and settles flat when the mouse leaves.

**Card stack hover**
Rule: stacked cards fan out on hover to hint at what is underneath.
Example: hover a stack of 3 testimonial cards, they spread slightly so the back cards peek out.

**Avatar group hover**
Rule: overlapping avatars spread apart on hover so each one can be seen.
Example: hover a row of team avatars, they fan out and the hovered one lifts and shows a name.
Resting state: overlap by about 30%, with a 2 px ring in the page color around each one, and after 4 faces show the rest as "+3".

**The others step back**
Rule: in a short list of big links or pictures, pointing at one makes the others a little paler, so the chosen one stands out without moving.
Example: point at "Work" in the menu and Home, About and Contact fade to about 55% in 150 ms.
CSS: @media (hover: hover) { .links:has(a:hover) a:not(:hover) { opacity: .55; } }
Check that the pale ones can still be read. Not for long lists or tables, where the whole screen would flicker.

**Learn more hover**
Rule: secondary links hint where they lead on hover.
Example: hover "Learn more", the chevron opens into an arrow and nudges a few pixels right.

### Done, liked or wrong

**Checkbox and checkmark draw**
Rule: check marks draw themselves instead of appearing. For a success state, the circle closes first, then the tick draws inside it.
Example: tick "Notify me", the check is drawn in one stroke in about 200 ms; after a payment, a circle closes around the center and the tick draws itself.

**Stamp**
Rule: a final status lands on the document like a stamp, once, at the moment it becomes true.
Example: the payment goes through and "Paid" lands on the invoice, from 115% to 100% size in 180 ms, slightly turned. The next visit shows it already there, with no animation.
The word stays real text, so it can be searched, read aloud and translated. Do not shake the page with it.

**Confetti burst**
Rule: save confetti for real milestones, and launch it from the button that triggered it.
Example: tap "Publish", confetti bursts out of the button and lands back on it.

**Particle like**
Rule: a like can release a few small particles around the icon. Use this or Liquid fill, not both.
Example: tap the heart, it pops and small particles scatter around it, then fade.

**Error state shake**
Rule: a wrong entry gets a short side to side shake plus a clear message.
Example: wrong password, the field shakes twice in about 300 ms and turns red, with the message under it.

**Toast open, close and stack**
Rule: notifications enter from the edge they sit on and leave the same way. When several arrive, they compress into a neat pile and expand when hovered or tapped.
Example: "Saved" slides up from the bottom with a slight scale, stays 4 seconds, then slides back down; three alerts in a row stack into one pile showing the newest, and fan out on hover.
Let people finish reading: at least 4 seconds, or 2 seconds plus 0.4 seconds per word when that is longer, so 20 words stay 10 seconds. The time stops while the mouse or the keyboard is on it. A message that needs an answer never leaves by itself.

### Lists and dragging

**Stagger**
Rule: when a group appears for the first time, items follow each other by 30 to 80 ms, most important first, with the whole group done in about 300 ms. Never stagger menus or lists people open many times a day.
Example: three feature cards arrive one after another on the first visit, while the account menu shows all its rows at once.

**Drag lift**
Rule: a dragged item lifts off the page and the list makes room for it.
Example: grab a task card, it scales up slightly, its shadow grows, and the cards around it slide apart to show where it will land.

**Selection stack**
Rule: when several items are dragged together, they gather into one stack under the cursor with a count.
Example: select 3 files and drag them to "Archive"; they travel as one small pile with a "3" badge, and the folder lights up when they can be dropped.

**Swipe actions**
Rule: on touch lists, swiping a row reveals its actions, which stretch in behind it.
Example: swipe an order row left, the row slides and "Archive" and "Delete" stretch in from the right edge.

**Delete collapse**
Rule: a removed item folds away and the list closes the gap smoothly, with no sudden jump.
Example: remove an item from the cart, the row fades and collapses in height, and the rows below slide up into place.
Last item: when the list becomes empty, the row folds away first (about 200 ms), then the empty state rises into the same space (about 220 ms).
With a visible bin: the row can shrink into the bin instead, which shows where to find it again.

**Carousel depth**
Rule: in a carousel the center item is the focus; side items shrink and blur slightly.
Example: in a product carousel the middle card is full size and sharp, while the cards on each side are smaller and softly blurred.

### Opening and placing

**Dropdown menu morph**
Rule: the trigger and its menu behave like one object.
Example: click "Sort", the button grows into the dropdown list, and shrinks back into the button when closed.

**Gooey plus reveal**
Rule: a plus button can open into a small set of actions that stretch out of it like liquid.
Example: tap "+", three action bubbles (file, image, folder) stretch out and snap into place, and the plus turns into an "x" to close.

**Smooth accordion**
Rule: an answer opens and closes by growing to its real height, instead of snapping open. The arrow turns with it.
Example: tap "How do refunds work?", the answer unrolls in 250 ms and the questions below slide down with it.
CSS: :root { interpolate-size: allow-keywords; } details::details-content { height: 0; overflow: clip; transition: height 250ms cubic-bezier(.22, 1, .36, 1), content-visibility 250ms allow-discrete; } details[open]::details-content { height: auto; }
Use the browser's own details and summary elements, so it works with a keyboard. A browser that does not support the animation simply opens the answer at once. This is one of the few places where animating height is right.

**Dark-mode wipe**
Rule: switching theme spreads the new theme out from the toggle like ink, instead of flashing the whole page at once.
Example: tap the moon icon at the top right, the dark theme grows as a circle from that icon until it covers the page.
Build hint: View Transitions API with a clip-path circle that starts at the toggle's position.
Switch cleanly: turn off every other transition while the theme changes, or cards, text and borders change color at different speeds and the page looks broken. Add a class to the page that sets transition: none !important on everything, switch the theme, then remove the class two frames later.

**Route draw**
Rule: a line that follows a real path draws itself along that path once: a delivery route, a walk on a map, a signature.
Example: open an order and the line runs from the warehouse to the van's place now, then the van appears at its end.
CSS: with pathLength="1" on the SVG path, .route { stroke-dasharray: 1; stroke-dashoffset: 1; transition: stroke-dashoffset 500ms ease-in-out; } .route.show { stroke-dashoffset: 0; }

**Pin drop**
Rule: a map pin lands on its exact spot and sends out one ripple, so the eye finds the place at once. Use it for the one pin that matters, not for fifty results.
Example: choose a pickup point, the pin drops in about 200 ms, one ripple spreads, and the label "Pickup here" fades in beside it.
