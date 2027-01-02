# Look and details

Sections 8, 9 and 10. They apply on every site, wherever they fit.

## 8. Shape and spacing (apply on every site)

### Space

**Consistent spacing**
Rule: every gap comes from one scale (multiples of 4 or 8 px), and gaps inside a group are smaller than gaps between groups, so related things read as one block.
Example: 8 px between a label and its field, 16 px between fields, 32 px between sections. Every gap between dashboard cards is 16 px, instead of 8 px in one place and 20 px in another.
Three steps are enough for most screens. With many levels, go one step up for each level out: 8 px, 12 px, 16 px, 24 px inside the card, 32 px around the page. If two levels look the same, make the outer one bigger.
Measure the gaps instead of guessing them. A card that sits 6 px from its left neighbor and 26 px from its right one gets 16 px on both sides. To check, lay an 8 px grid over the screenshot.

**Headings hug their text**
Rule: a heading sits closer to the text it introduces than to whatever comes before it: at least twice as much space above as below.
Example: 48 px above "Quick invoices" and 12 px between it and its paragraph, so each block reads as one unit with no line or box around it.
Start with a gap about as tall as the smaller of the two texts, then adjust by eye.

**Space before lines**
Rule: separate things with space first, then with a slightly different background, and use a line only when neither is enough. Never use two kinds of separator for the same job.
Example: a settings page drops the box around each group and leaves 24 px between them. The rows inside keep one very light line (6 to 8% black or white) that starts at the text, not at the icon.
Tables keep horizontal lines only. Strong borders are saved for state: selected, focused or wrong.
Exception: input fields keep a border people can see, at least 3:1 against the background.

**Room to breathe**
Rule: on landing and product pages the empty space is part of the design. Gaps grow in clear steps: small between cards, bigger under a heading, biggest above a new section.
Example: Apple's Mac page on a laptop, measured in December 2026, has 20 px between cards, 48 px under the first section heading and 144 px above most sections. A good start is 96 to 144 px above a section on a laptop and 64 to 112 px on a phone.
When someone asks "can we put something here?", ask what would lose attention if we did. Fill a gap only with something the visitor needs at that point.
Dashboards and tools stay denser and use the smaller steps in Consistent spacing.

**Room for big screens**
Rule: on a wide monitor the side margins grow, not the content. Text, cards and the number of columns stay as they are on a laptop, and only backgrounds run to the edges.
Example: at 1920 px the page is still about 1280 px wide and centered, instead of a headline on the far left and its picture on the far right.
CSS: .wrap { box-sizing: border-box; max-width: 1280px; margin-inline: auto; padding-inline: clamp(16px, 4vw, 48px); }
Tools that need the space, such as dashboards, tables and maps, may use the full width.

### Lines

**Fewer alignment lines**
Rule: everything in a block starts on the same 1 or 2 vertical lines. One stray edge is often what makes a layout look off.
Example: the logo, title, text and button share one left edge, and list text shares a second one, instead of six different starting points.

**Shared baseline**
Rule: when big and small text sit on one line, line them up on the baseline (the line the letters stand on), not on their centers.
Example: in "$24 / month", the small "/ month" stands on the same line as "$24" instead of floating in the middle.
CSS: .price { display: flex; align-items: baseline; gap: 4px; }

**Highlights stick out**
Rule: the background of an active or hovered row extends past the text, so the text itself never moves.
Example: in a sidebar, "Inbox" stays lined up with "Home" and "Files" while its blue background reaches further out on both sides.
CSS: .row { padding-inline: 12px; margin-inline: -12px; }

### Shape

**Concentric corners**
Rule: a rounded element inside a rounded container shares the container's corner center.
Formula: inner radius = outer radius minus padding minus border.
CSS: border-radius: calc(var(--outer-r) - var(--pad) - var(--border));
Example: a card with a 12 px radius and 4 px padding gets an 8 px button radius. Add a 1 px border and it becomes 7 px.
Exception: with large padding the formula reaches 0 and the inner element looks sharp. Never go below half the container's radius (6 px for a 12 px card). As the gap keeps growing, ease the radius back up, so that at about twice the container's radius (around 24 px for a 12 px card) the inner element uses its own normal radius.

**Squircle corners**
Rule: on large rounded shapes (app icons, feature cards, big buttons), let the curve ease into the straight edge instead of starting abruptly. Treat it as an enhancement: browsers without support show normal rounded corners.
Example: a 96 px app icon looks smooth and continuous, like an iPhone icon, instead of a square with four arcs attached.
CSS: .icon { border-radius: 24px; } @supports (corner-shape: squircle) { .icon { corner-shape: squircle; border-radius: 32px; } } then adjust the radius by eye.

**Button proportions**
Rule: the line of text takes about half of the button's height, and the space on the sides is about twice the space above and below. The same goes for tags and toasts.
Example: a 48 px high button has a 24 px line of text, 12 px above and below, and 24 px on each side. With 12 px all around it looks cramped at the ends.
CSS: .btn { padding: .75em 1.5em; font-size: 16px; line-height: 1.5; }

**Balanced pills**
Rule: in a fully rounded button or tag, the icon sits as far from the end as it does from the top and bottom, and the text gets a little extra room, because the curve cuts into the corners.
Example: in a 40 px high "Approve" pill the icon has 8 px on three sides, and the text ends about 20 px from the edge instead of 16.
CSS: .pill { --py: .5em; --px: 1em; --r: calc(var(--py) + .5lh); display: inline-flex; align-items: center; gap: .6em; padding: var(--py) var(--px); border-radius: var(--r); } .pill .icon { width: 1lh; height: 1lh; --edge: calc(var(--py) - var(--px)); } .pill .label { --edge: calc(var(--r) * .215); } .pill > :first-child { margin-inline-start: var(--edge); } .pill > :last-child { margin-inline-end: var(--edge); }
It works with the icon on either side, with text only and with an icon only. Use the real radius in the math, not 999px.
Outside this math, round ends come from a radius in pixels, such as border-radius: 999px. Never write 50% on a wide button: percent follows the width too, so the pill turns into an egg. Use 50% only for circles.

## 9. Detail polish (apply on every site)

Small finishing touches that make a site feel considered. Apply every one that fits the page.

### Type

**Readable line length**
Rule: keep body text to about 50 to 75 characters per line.
Example: an article sits in a centered column, not stretched across a wide screen.

**Left-align long text**
Rule: center only short text, up to about 2 lines. Longer paragraphs, lists and forms start on one straight edge (the right edge in Arabic), so the eye finds the next line easily.
Example: a centered headline keeps its one-line subtitle centered, but the five-line description below it is left-aligned.
CSS: text-align: start;

**Sizes from one base**
Rule: pick text sizes from one scale instead of guessing. Start at 16 px, multiply by about 1.5 to go up and divide by about 1.2 to go down.
Example: 13, 16, 24 and 36 px look clearly different, while 14, 15, 16, 18 and 20 px look like mistakes. Use smaller steps (about 1.2) on dense dashboards, and nothing under 12 px.
CSS: --small: .8125rem; --body: 1rem; --title: 1.5rem; --hero: clamp(1.75rem, 1.2rem + 2.4vw, 2.25rem);

**Type that fits its size**
Rule: letter and line spacing change with text size. Big headlines are tighter, body text is looser.
Example: a 56 px headline with body spacing looks loose and unfinished; tightened, it reads as one shape.
CSS: h1 { letter-spacing: -0.02em; line-height: 1.1; } p { letter-spacing: 0; line-height: 1.5; } Never change letter spacing in Arabic, because it breaks the joined letters.
The bigger, the tighter: about -0.01em at 28 to 40 px, -0.025em at 56 px, and up to -0.04em from 80 px. Every font is different, so look at the result: if letters touch, loosen it. Do not put -0.04em on every heading, because at 30 px it is hard to read.
Small uppercase labels need the opposite: a little more space, about 0.05em, so the capitals do not stick together.

**Balanced headlines**
Rule: headlines and short text blocks wrap into lines of similar length, never leaving one word alone on the last line.
Example: "Small details make the whole product feel considered" breaks into even lines instead of a long line and a stray word.
CSS: h1, h2, h3 { text-wrap: balance; } and text-wrap: pretty for body paragraphs.

**Buttons on one line**
Rule: button text never wraps. Shorten the label or give the button more room.
Example: "Start free" instead of "Start your free trial today" broken over two lines on a phone.
CSS: .btn { white-space: nowrap; } and check the longest translation.

**Hanging quote marks**
Rule: in large quotes, the opening mark sits outside the text edge so every line starts on the same line.
Example: in a big testimonial, the quote mark hangs in the margin and the first word lines up with the lines below it.
CSS: .quote { text-indent: -.45em; } then adjust by eye for the font.

**A font with every letter you need**
Rule: before choosing a font, check four things: its license allows websites, it has every letter of the site's languages, it has a real bold and italic, and its digits can have equal width.
Example: type "İstanbul, 1.240,50 €, عربي, Il1 O0" in it. A missing letter is silently taken from another font and looks like a patch.
For Arabic and Latin on one page, choose two fonts that look equally big and dark side by side. This usually means making the Arabic one a little larger.

### Numbers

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

**Quiet decimals**
Rule: in large money figures, show the cents in a lighter shade so the main number reads first.
Example: $1,842 in full color with .56 in a lighter grey.
The unit can whisper too: in "48,250 EUR" or "$24 / month" the unit is about 40% of the number's size, on the same baseline and still readable (12 px or more).

**Values louder than labels**
Rule: people come for the value, so the label is smaller and quieter than what it describes. Drop the label when the value explains itself.
Example: a small grey "Order total" above a large "$128.40". "maya@mail.com" needs no "Email:" in front, and "12 left" says more than "Stock: 12".
CSS: dt { font-size: .8125rem; color: var(--text-3); } dd { margin: 0; font-size: 1.25rem; font-weight: 500; } Labels of form fields are different: they stay easy to read.

### Color and light

**Readable contrast**
Rule: normal text has at least 4.5:1 contrast with its background, and large text, icons and field borders at least 3:1, in every state and both themes. Measure it, do not guess.
Example: light grey help text (#aaa on white) becomes #6b6b6b, and text on a blue panel is a pale blue, not grey.
On a light colored panel, use a very dark version of that color instead of black. Example: a pale yellow notice gets deep brown text.

**Three text tones**
Rule: give text three levels: strong for what matters, medium for explanations, quiet for small details. Size comes first, tone second, and even the quiet level passes 4.5:1.
Example: on an article card the title is near black, the summary is dark grey, and "5 min read" is a lighter grey that is still easy to read. Never make a price condition or a warning the quiet one.
CSS: --text: #171717; --text-2: #404040; --text-3: #6b6b6b;
Never pure black (#000) for text on a light page: it looks like a hole, while a very dark grey looks like ink. Apple's Mac page, checked in December 2026, uses #1d1d1f or a slightly see-through black for headlines, #6e6e73 for quiet text and #0066cc for links, and not one pure black headline. A brand that has black as its color keeps it.

**Greys from one family**
Rule: all greys on a site carry the same small hint of one color. A bluish grey next to a brownish one looks dirty, even when nobody can say why.
Example: Apple's text greys, #1d1d1f and #6e6e73, have 2 to 5 points more blue than red and green. Nobody sees blue, only a cooler, cleaner page. A bakery with a warm brown brand lets its greys lean warm.
CSS: keep the hue and change only the lightness: --grey-900: oklch(23% .004 286); --grey-600: oklch(54% .008 286); --grey-100: oklch(97% .003 286); For warm greys use a hue of about 60.
A common AI tell is the mix: a bluish button on a warm beige page. Plain grey is fine too, as long as all of them are plain. Apple's lighter #86868b has only 3.6:1 on white, so keep it away from small text.

**Dark grey, not black**
Rule: dark themes use a very dark grey background with slightly lighter surfaces on top, so cards and shadows stay visible, and off-white text instead of pure white. Brand first: keep pure black when it is a deliberate brand choice, and separate the layers with Alpha borders.
Example: the page is #121212 and cards are #1e1e1e; on #000000 the card shadows would disappear.
CSS: --bg: #121212; --surface: #1e1e1e; --text: #ededed;
Calm the colors too: very bright colors glare on dark, so make the accent a little softer or lighter in dark mode and check its contrast again. Example: pure blue #0000ff becomes a softer blue like #7c9cff.

**Alpha borders**
Rule: borders and dividers use semi-transparent black (or white on dark themes) instead of a fixed grey, so they blend with any background.
Example: a card border stays subtle on white and still looks right when the card sits on a blue section, where a solid grey border would stand out like an outline.
CSS: border-color: rgb(0 0 0 / 0.12);

**Layered shadows**
Rule: build shadows from 2 or 3 soft layers instead of one heavy blur, so elevation looks natural.
Example: a card gets a tight contact shadow plus wider soft ones, instead of a single dark smudge under it.
CSS: box-shadow: 0 1px 1px #0001, 0 4px 8px #0001, 0 16px 32px #0001;
On colored backgrounds, tint the shadow with a darker version of that color, because a grey shadow looks dirty there.

**Eased gradients**
Rule: a fade over a photo eases out through several steps, because a straight two-color fade leaves a visible line where it ends.
Example: the dark fade behind a title on a landscape photo melts into the sky with no edge.
CSS: linear-gradient(to bottom, rgb(0 0 0 / .7), rgb(0 0 0 / .45) 30%, rgb(0 0 0 / .15) 65%, transparent);
Large soft gradients can show stripes. A very faint grain over them (a small repeating noise image at about 4%) hides the stripes and adds texture.

**Smooth glass**
Rule: a frosted panel keeps one fixed blur and only fades and slides. Never animate the blur itself, because the browser has to blur everything behind it again on every frame.
Example: a glass menu slides up 24 px while it fades in, and stays smooth on a mid-range phone.
CSS: .glass { background: rgb(255 255 255 / .7); -webkit-backdrop-filter: blur(16px); backdrop-filter: blur(16px); transition: opacity 250ms, translate 250ms; } .glass.closed { opacity: 0; translate: 0 24px; }
Fade the glass itself, not the box around it, or the blur disappears while it fades. Keep it to 2 or 3 glass surfaces on screen, check that text stays readable over the busiest background, and make it solid when the device asks for less transparency.

**Soft header edge**
Rule: a sticky header sits flat on the page at the top, and gets a light blur or soft fade only once content scrolls under it, instead of a permanent hard line.
Example: at the top of the page the header has no border; after scrolling, products blur softly as they pass beneath it.
CSS: background: rgb(255 255 255 / .8); backdrop-filter: blur(12px); with a solid background under @media (prefers-reduced-transparency: reduce). Keep the text on it easy to read.

### Small parts

**Optical centering**
Rule: center shapes by eye, not by their box. Triangles and arrows look off-center when they are mathematically centered.
Example: the triangle in a round play button is nudged slightly right so it looks centered in the circle.
CSS: .play-icon { transform: translateX(15%); } then adjust by eye for each icon.

**Tactile buttons**
Rule: buttons shrink slightly while pressed, so every tap feels physical.
Example: "Add to cart" scales down a little while held and springs back on release.
CSS: .btn:active { transform: scale(.96); }

**Masked scroll edges**
Rule: horizontal scroll rows fade out at their edges instead of being cut off hard, which also hints that there is more to scroll.
Example: a row of flavor chips ("Salted caramel", "Mocha", "Strawberry") fades softly at both sides.
CSS: mask-image: linear-gradient(90deg, #0000, #000 15% 85%, #0000);

**Branded small surfaces**
Rule: the parts browsers style by default also belong to the brand: selected text, the typing cursor, checkboxes and link underlines.
Example: selecting text on a green brand's site shows a soft green highlight instead of the default blue.
CSS: ::selection { background: var(--accent-soft); } :root { accent-color: var(--accent); caret-color: var(--accent); } a { text-underline-offset: .2em; }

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

### Clean up

**One layer at a time**
Rule: list the slop signs first, then clean the screen in a fixed order: spacing, color, icons, copy, type, layout, details, visuals, motion. Keep the features and the section order unless the user asks to change them. If a screen has little slop, polish it instead of redesigning it. Count the slop signs before and after, and tell the user both numbers.
Example: a purple dashboard gets even gaps first, then a neutral palette, then one icon set, so each fix is easy to check before the next.

**Slop signs to remove**
Color and light:
- Purple or rainbow gradients, gradient text, neon accents, glowing icons and soft glows behind cards, with no brand reason
- The new default looks, when neither the brand nor the trade asks for them: a cream page with a serif headline and a clay orange accent, or a near-black page with one acid green or orange accent
- The same corner radius and the same soft grey shadow on every box, whatever its importance
- A colored stripe down one side of a rounded box

Type:
- The default font nobody chose (Inter, Roboto, the system font, and by now Space Grotesk) when no brand font is set. Pick one with a character that fits the subject, and not the one from the last project
- Many sizes and weights that compete, and extra heavy headings (800 to 900)
- One random word of the headline in italic or in another color, and a monospace font on text that is not code, numbers or keys
- A tiny uppercase label above every heading, and 01 / 02 / 03 on sections that have no order

Layout and movement:
- A big decorative welcome banner at the top of the page
- Rows of identical cards with an icon, a heading and one line of text as the whole page, and cards inside cards
- Gaps that change from block to block, and the same figure shown twice on one screen
- Every section fading and sliding up on scroll, and boxes that lift under the mouse although they lead nowhere
- A newsletter box at the end of a page that is not about a newsletter. End with what the visitor came to do: book, buy, call or visit

Words:
- "AI-powered" badges, sparkle icons, and emoji in headings or buttons
- A badge or small label above the headline that repeats it or says nothing
- Empty hype headlines ("Supercharge your workflow")
- An arrow after every link and button, and facts strung together with middle dots

Pictures and proof:
- Abstract 3D blobs, orbs, robots and glowing brains as the main picture
- Generic icons where a real logo exists (merchants, payment methods, partners)
- An app window, browser bar or phone screen drawn in code to stand in for a real product
- A pulsing green dot where nothing is live
- Invented testimonials, customers, logos or figures, and claims with no source ("Trusted by 10,000+ teams"). Ask for real ones or leave the section out

### Color and style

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

**Fewer type styles**
Rule: keep a screen to about 3 text sizes and 2 weights; hierarchy comes from size and space, not from color and effects.
Example: page title, section title and body text, with key numbers as the only large figures.
Default: weights 400 and 500, with 600 only when really needed. Body text stays regular, because when everything is bold nothing stands out. Headings, labels and buttons use sentence case: "Save changes", not "Save Changes". A brand with its own bold type keeps it. Never use thin weights (100 to 300) on small text, because the strokes disappear.

**One icon set**
Rule: every interface icon comes from one line icon set, with the same size and stroke, in the color of the text beside it. Never use emoji as icons.
Example: all sidebar icons are 16 px with a 1.5 px stroke, instead of a house emoji next to a filled chart icon.

**Same job, same look**
Rule: things that do the same job share the same height, corners and style everywhere, and things that work differently look different. Reuse the button that exists before making a new one.
Example: a toolbar where "12 months", "Compare" and "Export" have three heights and three corner styles gets one shared style, with only the main action filled.

**One look, written down**
Rule: when the first version is approved, save its decisions in a DESIGN.md file in the project's main folder. Read it before every later change, and update it when a decision changes.
Example: a page built two months later has the same green button, the same 16 px gaps and the same tone, because they were written down.
What goes in: the direction in 5 lines, colors and what each one is for, fonts and sizes, spacing, corners, shadows, motion times, button and message wording, and a short list of what to never do. Keep it to about one page.
A project that already has one: follow it wherever it differs from the defaults here.

### Words

**Three-second opening**
Rule: within three seconds of landing, a visitor knows what is offered, who it is for and what to do next. One subject leads the first screen, with one short paragraph at most.
Example: a headline, one line, one button and one product picture, with the details further down.
Check it on a small laptop (1280 x 800) and on a phone: the headline, the line under it and the button are all visible without scrolling.

**Say what it does**
Rule: a headline says what the product does and for whom, in plain words. No exclamation marks or hype words.
Example: "Invoices for freelancers, paid in two days" instead of "Comprehensive workflow management solution for modern teams". Use a figure like this only when it is true.
Swap test: if the headline would fit a competitor's site, it is too general. Add the fact only this product can claim.
A clever slogan may stay, but second. The first line says what it is, for whom and why it is better: "Folding bike that fits under a desk", and below it "Small is the new fast."

**Words that give AI away**
Rule: replace stock words with the fact they hide. Watch for elevate, unlock, empower, seamless, effortless, supercharge, cutting-edge, game-changing, robust and world-class, and for lines like "In today's fast-paced world" or "It's not just X, it's Y".
Example: "Seamless setup" becomes "Set up in two steps, no code".

**Specific action labels**
Rule: on dashboards the primary action sits top right, and its label says exactly what will happen, naming the specific item where it can.
Example: "Create report" shows "View July report" on hover, so the user knows which month it opens.
Everywhere: never "Submit" or "OK". A payment button says "Pay $24", a signup says "Create account".
One word all the way: an action keeps its name from start to finish. "Publish" becomes "Publishing...", then "Published", never "Submit" and then "Success".

**Plain greeting, not a banner**
Rule: greet with a simple headline and one short line of context, not a decorative card.
Example: "Welcome back, Emma" as a heading with a one-line subtitle below it, instead of a purple banner with emoji.

### Content and layout

**Real content over generic**
Rule: use real logos, real data detail and clear status pills instead of generic icons and smooth decorative curves.
Example: transactions show the Adobe and Stripe logos with "Completed" and "In progress" pills, and the chart shows daily bars with a date tooltip.

**Say it once**
Rule: every figure appears in one place, the place where it is most useful.
Example: the total balance lives on the overview chart, and the separate balance card is removed.

**Actions live with their object**
Rule: put buttons inside the panel they act on, not in a separate toolbar.
Example: Deposit and Withdraw sit inside the credit card panel, and each spending category gets its own small card with an icon and a trend.

**Navigation that frees space**
Rule: when a product has only a handful of main sections (about 5 or fewer), consider a top navigation bar instead of a sidebar so content gets the full width. With more sections, use a sidebar with short group headings instead of cramming them into the top bar.
Example: Dashboard, Loans, Deposits, Documents and Investments move into a top bar, and the cards get wider.
Counter-example: 8 sections plus search crowd a top bar, so they move into a sidebar grouped under Analytics, Engagement and Operations.
