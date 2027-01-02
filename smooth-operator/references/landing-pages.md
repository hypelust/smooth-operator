# Landing pages, shops and company sites

Section 15.

## 15. Photos and page rhythm (landing pages, shops, company sites)

### Pictures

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

### Rhythm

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

### Big effects

Pick one for the whole page, never two, and only when it shows the product. The page must also work without it.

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

### The end of the page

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
