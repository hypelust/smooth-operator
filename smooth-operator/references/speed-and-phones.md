# Speed, phones and real data

Sections 12, 13 and 14. They apply on every site, wherever they fit.

## 12. Loading and speed (apply on every site)

Waiting is where people bounce. Remove the wait where you can, and make the rest feel shorter.

### Really faster

**Fix the slowest step first**
Rule: measure before changing anything. List how long each step takes, fix the one that takes the most, and leave the fast ones alone.
Example: sign in 50 ms, page 90 ms, big picture 860 ms, save 40 ms. Only the picture is worth the work.
Test like a real day: a slow phone connection, thousands of records and several people at once. With one user and ten rows everything feels fast. Measure again afterwards and tell the user both numbers.

**Measure real visitors**
Rule: the speed that counts is what visitors really get, on their own phones and connections. A lab score, such as Lighthouse, helps to find the cause, but it is not the result.
Example: the score says 98, yet one visit in four waits 5 seconds for the main picture, because those people use old phones.
Good for at least 75% of visits: main content within 2.5 seconds, reaction to a tap within 200 ms, layout shift under 0.1. PageSpeed Insights shows these for free once a site has enough visitors.

**Fast behind the screen**
Rule: a page is only as fast as the answers it gets. When the slow step is on the server, fix it there instead of hiding it behind a nicer loader.
Look for these first: a search or a sort without an index, one question to the database for every row of a list, a list that loads everything, slow work that is done before the reply, and a server far away from its database.
Requests that do not need each other go out together. Example: profile 200 ms, orders 300 ms and messages 250 ms take 750 ms one after the other, and about 300 ms together. In the Network tab, look for a staircase, and for one address called twice.
Never keep a page with a name, a cart or an order in a shared cache, or one person can see another person's data.
The appCOD skill (github.com/hypelust/appcod) has the full rules for servers, databases and security.

**Blur-up images**
Rule: images start as a tiny blurred version of themselves and sharpen when the full file arrives. Never show a blank box.
Example: product photos first show a soft color blur of each shirt, then fade into the sharp photo.
Build hint: a tiny (about 20 px) version as the background with filter: blur(), removed with a short transition when the image's load event fires.
Pictures further down the page load only when the visitor gets near: <img loading="lazy" width="800" height="600">. Never do this to the main picture of the first screen, which gets fetchpriority="high" instead, or the page feels slower.
Send pictures as AVIF or WebP in a few sizes (srcset), so a phone never downloads the computer version.

**Only what this page needs**
Rule: a page loads the code for what is on it. Heavy parts, such as a map, an editor or a chat, load when someone opens them, and packages nobody uses are removed.
Example: the login page does not download the charts of the dashboard.
Things from other companies (chat bubbles, trackers, video players) start after the page can be read and used. List them now and then, and remove the ones nobody looks at.

**Prefetch on hover**
Rule: start loading the next page when the cursor rests on a link or a finger touches it, so the click opens instantly.
Example: hover a product card and its page loads in the background; the click opens it with no wait.
Build hint: add <link rel="prefetch"> on hover, or use the Speculation Rules API with moderate eagerness.

**Preload the next batch**
Rule: on long lists, load the next set of items before the user reaches the end.
Example: more products start loading about 600 px before the bottom, so scrolling never stops at a spinner.
Build hint: an IntersectionObserver with rootMargin: '600px' on an element at the end of the list.

**Wait for a pause in typing**
Rule: a live search asks the server about 300 ms after the last letter, not at every letter, and the newest question cancels the older ones.
Example: typing "shoes" sends one request instead of five, and a late answer for "sho" can never replace the answer for "shoes".
A list that is already on the page filters at once, with no wait.

**Draw only what shows**
Rule: in very long lists the browser draws only the rows near the screen.
Example: in our test, 5,000 rows on a slowed-down phone setting were ready in 245 ms instead of 646 ms with one line of CSS.
CSS: .row { content-visibility: auto; contain-intrinsic-size: auto 56px; } with the real height of a row.
For more than a few thousand rows, load them in pages or use a list part that keeps only the visible rows.

### While people wait

**The right loader for the wait**
Rule: choose the loader by how long the wait really is.
- Under 1 second: show nothing, because a loader that flashes by is only a distraction (No loading flash shows how)
- 1 to 10 seconds: a skeleton when a whole page or list loads, a spinner or Button to progress when one small part loads
- Over 10 seconds: Honest progress, or Leave and get notified
Example: the orders list shows six grey rows, exactly as tall as the real ones, and nothing moves when the orders arrive.
A skeleton is a promise about the layout. If the real content is not known yet, use a spinner.
When it takes too long: a timer adds words at about 5 seconds, such as "Still loading, your connection looks slow", and "Try again" at about 15.
Do not use skeletons to hide a slow page. Studies disagree on whether they feel faster: in one with 136 people the skeleton felt the slowest (Viget, 2017), and a small later one found that a slow wave from left to right felt shorter than a pulse. Make the page faster first.

**No loading flash**
Rule: nobody knows at the start how long a wait will be, so let the clock decide. The skeleton waits 300 ms before it appears. Once it is there, it stays for at least 300 ms and then fades into the real content in the same place, with no hard swap.
Example: a tab whose data takes 150 ms goes straight from the old content to the new. Without this rule it blinks grey for 150 ms, and a fast app feels broken.
During the first 300 ms the old content stays and the tapped tab lights up at once, so the tap is answered.
CSS: .box { display: grid; } .box > * { grid-area: 1 / 1; transition: opacity 200ms; } .box .grey { opacity: 0; } .box.loading .grey { opacity: 1; } .box.loading .content { opacity: 0; }
JS: const pause = ms => new Promise(r => setTimeout(r, ms)); async function show(box, data, draw) { const quick = await Promise.race([data.then(() => true), pause(300)]); try { if (!quick) { box.classList.add('loading'); await Promise.all([data, pause(300)]); } draw(await data); } finally { box.classList.remove('loading'); } }
In our test, data after 60 and 150 ms showed no grey at all, and data after 900 ms showed it for 600. The price: data that arrives after 310 ms is shown after 600. When most of your waits are between 300 ms and 1 second, wait 500 ms before the skeleton.
The same goes for spinners. Hide the grey boxes from screen readers (aria-hidden), and in React the small package spin-delay does the same job.

**Honest progress**
Rule: long tasks show a real percentage and named steps, never a spinner that loops with no end.
Example: an upload shows "27 of 48 MB, 56%", then moves through Uploading, Processing and Done.

**Leave and get notified**
Rule: jobs that take more than a few seconds (exports, reports, large uploads) run in the background; the user keeps working and gets a notification when the result is ready.
Example: tap "Export sales report", the button shows "Exporting...", the user moves on to Products, and a toast with "Download" appears when the file is ready.

**Streaming results**
Rule: show results as they arrive instead of waiting for the full set.
Example: search "cotton tee", the first match appears at once and the rest fill in below it while "4 found" counts up.
For AI answers, let the text fade in word by word as it arrives, without slowing it down for effect.

**Optimistic UI**
Rule: for quick actions that almost always succeed, show the result immediately and let the server catch up; if it fails, undo it and say so. For long or high-stakes actions (payments, uploads, downloads), use Button to progress instead.
Example: tap "Add to cart" and the count goes from 2 to 3 at once; if the request fails, it rolls back to 2 with "Couldn't add it, try again".

**Do not wait forever**
Rule: every outside service (maps, delivery prices, AI, payments) gets a time limit and a plan for when it is silent. The rest of the page never waits for it.
Example: the delivery company does not answer within 3 seconds, so the page says "The delivery price shows in the next step" and the shopper goes on.
Payments are different: when no answer comes, check what happened before trying again, so nobody pays twice.
"Refused" and "no answer" need different words. Refused: "Your card was declined, nothing was charged." No answer: "We are checking your payment. Please do not pay again."

**Auto-retry countdown**
Rule: when a request fails because the connection dropped, retry automatically with a visible countdown that waits longer each time, offer "Retry now", and confirm when it works.
Example: "Connection lost, retrying in 3 s", then 6 s, then 12 s; when it reconnects, a "Back online" toast slides in and the content loads.

### Nothing jumps or flashes

**Reserved space**
Rule: every image, embed and late-loading block has its size held before it loads, so nothing on the page jumps.
Example: the product photo box keeps its square shape while loading, so the title and "Add to cart" never shift under the user's thumb.
CSS: .photo { width: 100%; aspect-ratio: 1 / 1; }
Words first: the name, price and button show at once and never wait for the photos behind a full page spinner.

**Steady controls**
Rule: nothing the user is about to tap moves because something else changed. Reserve the space for messages, banners and longer labels.
Example: "Save" turns into "Saving..." without changing width, and an error under a field does not push "Pay" away from the finger.
Fix the cause, not the look: a fade over a jump is still a jump. A menu item that turns bold when pointed at moves its neighbors too.
Check: load the page on a slow connection with the cache off, at phone and computer width, and keep watching for three seconds after it looks ready.

**Steady fonts**
Rule: when the brand font arrives, the text must not jump. Load the main font early and give the fallback font matching proportions.
Example: the headline shows at once in a fallback font and switches to the brand font with no line moving.
Build hint: preload the main font file, font-display: swap, and size-adjust on the fallback @font-face. Load only the weights in use.

**No scrollbar jump**
Rule: the page does not move sideways when the scrollbar appears or disappears, so keep its place free from the start.
Example: open a window over the page and the title behind it stays exactly where it was. Without this it jumped about 7 px in our test, and the whole page with it.
CSS: html { scrollbar-gutter: stable; } and the same on boxes that scroll inside, such as a long list in a panel.
It matters on most Windows computers and on a Mac with a mouse. Phones and trackpads draw the scrollbar over the page, so nothing jumps there and the line does nothing. That also means it is easy to miss on a MacBook: test it with "Show scroll bars: Always".

**No white flash**
Rule: moving between pages crossfades instead of flashing a blank white screen.
Example: click "Shop now" and the current page fades straight into the collection page.
CSS: @view-transition { navigation: auto; } on both pages.

**Text first, reveal second**
Rule: the page can be read before any animation runs, and also when the script fails. Never ship text that starts hidden and waits for a script to show it.
Example: the script is blocked on an office network and the visitor still sees every section. When it runs, only the parts further down fade in.
CSS: .js .reveal { transition: opacity 400ms, transform 400ms; } .js .reveal:not(.in) { opacity: 0; transform: translateY(12px); }
Build hint: the script that adds .in is the same one that adds .js to the page, so if it never runs, nothing is hidden. Mark only blocks below the first screen. Check: turn JavaScript off, reload, and read the page from top to bottom.

## 13. Phones (apply on every site)

Small fixes that make a site feel like an app on a phone. Most do not show up in a desktop browser, so test on a real phone, or say that it was not tested on one.

### Fits the screen

**Rearrange, don't shrink**
Rule: a smaller screen gets a new arrangement, not a smaller copy. Three columns become two, then one, in order of importance, and wide pictures turn or get a new crop.
Example: a rocket lies flat across the desktop and stands upright on the phone with its numbers beside it, while the button that needs a tap stays on the first screen.
CSS: .wrap { container-type: inline-size; } .board { display: grid; gap: 16px; } @container (min-width: 560px) { .board { grid-template-columns: 1fr 1fr; } } @container (min-width: 900px) { .board { grid-template-columns: repeat(3, 1fr); } .first { grid-area: 1 / 2; } }
Write the most important block first in the HTML and move it only on wide screens, so the phone, the keyboard and screen readers all start with it.

**Nothing scrolls sideways**
Rule: on a phone the page never moves left or right. Find the element that is too wide and fix it instead of hiding the overflow.
Example: a long link in an article wraps onto a second line at 360 px wide, and a wide table scrolls inside its own box.
CSS: overflow-wrap: anywhere; on text, max-width: 100%; on images.

**Stable full screens**
Rule: full height sections on phones use svh units, so nothing jumps when the browser's address bar hides.
Example: the hero and its "Start free" button stay in place on the first scroll.
CSS: .hero { min-height: 100vh; min-height: 100svh; }
For app screens with a bar fixed at the bottom, use 100dvh instead, so the bar follows the visible area.

**Safe areas**
Rule: backgrounds reach the screen edges, while buttons and text stay clear of the notch and the home bar.
Example: a sticky buy bar fills the bottom edge, and its button sits above the home bar.
Build hint: viewport-fit=cover in the viewport tag, then padding-bottom: calc(16px + env(safe-area-inset-bottom, 0px));
A bar fixed at the bottom never covers the end of the page: give the content the height of the bar as extra space below, and set scroll-padding-bottom to the same height, so the field in use is never behind it.

**Matching browser bar**
Rule: the browser bar takes the color of the top of the page, in light and dark mode.
Example: a dark header meets a dark bar instead of a white strip.
Build hint: one theme-color meta tag per color scheme, and the same color as the page background, because some browsers read that instead.

**Big numbers on one line**
Rule: a price or a total never breaks over two lines and is never cut. Its size follows the width of its card.
Example: "$1,284,930.00" shows at about 17 px in a half-width card on a phone and at 32 px on a computer.
CSS: .card { container-type: inline-size; } .amount { font-size: clamp(16px, 13cqi, 32px); white-space: nowrap; }
Set the middle number with the longest real amount. On phones narrower than about 360 px, put one card on each row.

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
On wide screens too: when four cards fit exactly, the row looks complete and nobody moves it. Let about a third of the next card show, and add arrow buttons for people with a mouse. CSS: @media (min-width: 768px) { .row > * { flex-basis: calc((100% - 3 * 12px) / 3.3); } }

### Feels right under the finger

**Instant tap**
Rule: a control reacts the moment the finger lands, with its own pressed state instead of the browser's grey flash, and holding it does not select its text.
Example: "Add to cart" shrinks slightly on touch, with no grey box around it.
CSS: button, a { touch-action: manipulation; -webkit-tap-highlight-color: transparent; } button { user-select: none; } and always keep an :active style. Leave normal text selectable.

**No stuck hover**
Rule: hover effects run only on devices with a real pointer, because on touch they stay on after a tap.
Example: a card that lifts on hover does not stay lifted after a tap.
Build hint: put every hover rule inside @media (hover: hover) and (pointer: fine) { }, as in Cards that lift.

**No zoom on inputs**
Rule: form text is at least 16 px on phones, because iPhones zoom into smaller fields. Never fix this by turning off zoom.
Example: tapping "Email" keeps the page still.
CSS: input, select, textarea { font-size: 16px; }

**Right keyboard**
Rule: each field opens the keyboard that fits it and lets the phone fill in what it knows.
Example: a one-time code opens the number pad and offers the code from the message; the email field shows the @ key.
Build hint: type="email", type="tel", inputmode="numeric" or "decimal", autocomplete="one-time-code", and enterkeyhint for the return key.

**Contained scroll**
Rule: scrolling inside a sheet, menu or chat never moves the page behind it.
Example: reach the end of the filter list and the product grid behind stays still.
CSS: .sheet-content { overflow-y: auto; overscroll-behavior: contain; }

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
