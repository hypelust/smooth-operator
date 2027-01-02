# UX basics

Sections 4, 6 and 7. They apply on every site, wherever they fit.

## 4. Attention and layout laws (apply on every site)

**Squint test**
Rule: blur your eyes or the screenshot; the most important thing, the second one and the main groups must still be clear, in that order.
Example: on a blurred pricing page the recommended plan and its button still stand out; if every card looks equal, the hierarchy needs work.

**Grey first, color last**
Rule: build the screen in greys until the order is clear, then add the one accent. Color should underline an order that already works, not create it.
Example: in greys the price and the "Book" button already lead the card, because of their size, weight and the space around them. The brand green then goes on the button only.
Check: put html { filter: grayscale(1); } on a finished page for a moment. If you no longer know where to look first, fix the sizes and spaces, not the colors.

**Stage the focus**
Rule: when one thing matters, dim or blur everything else.
Example: when checkout opens, the page behind darkens and softly blurs so the only bright thing is the payment form.
How dark: a black layer of 50% takes the text behind a window from about 17:1 contrast to just under 5:1, and 70% takes it to about 2:1. Use 50% when people still want to see where they are, and up to 70% when they only have to decide.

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
This law is no reason to delete products. In a famous test 3% of the people bought from a table with 24 jams and 30% from one with 6, but a review of 50 experiments (2010) found an average effect of about zero. Many options hurt most when people have no favorite yet and the options are hard to compare. So keep the range, show a few good ones first and make the rest easy to filter.

**First and last**
Rule: people remember the first and the last item of a list best, so the strongest ones go there and the weakest go in the middle.
Example: a tab bar starts with "Home" and ends with "Account"; a list of benefits opens with the best one and closes with the second best.

**Familiar places**
Rule: people learned how websites work on other websites, so put things where they expect them. Be original in the look, not in how it works.
Example: the logo top left goes home, the cart sits top right, links look like links, and the "x" closes. On right to left sites the sides swap.

**Not like an ad**
Rule: people skip what looks like an ad, even when it is important. A notice that matters looks like the rest of the page and sits beside the thing it is about.
Example: "The flat number is missing" is a row inside the order, with the button "Add it", instead of a striped orange strip across the top of the page.
What makes something look like an ad: the very top of the page or the right column, movement, a slogan on a loud box, and real ads beside it. The site's own best offer gets lost there too, so put it in the content.
When something blocks the next step, such as a failed payment, say it at that step. Do not hope that somebody reads a banner.

## 6. UX basics: buying and navigation

### On every screen

**One primary button**
Rule: each screen has one main action; everything else looks secondary.
Example: "Continue" is the only filled button on the step; "Back" is plain text.

**Main button in the same spot**
Rule: in multi-step flows the main button never moves.
Example: "Continue" sits bottom right on every step, so the user never hunts for it.

**Icons need labels**
Rule: icons get a text label unless they are universal (close, search, cart).
Example: a bottom nav shows "Home", "Orders" and "Account" under the icons.

**Smart defaults**
Rule: pre-select the most common choice.
Example: the most popular plan and the user's country are already selected.

**Show progress**
Rule: multi-step flows show where the user is and how much is left.
Example: "Step 2 of 3" with a progress bar at the top of checkout.
Join the steps with one line, because four loose circles look like four separate things. Between steps the finished one draws its check, the line fills in about 400 ms, and the next dot lights up.
Near the end, say how little is left, for example "Last step, about 1 minute". Never fake progress.

**Show, don't make them remember**
Rule: keep options, shortcuts and earlier choices on the screen, so nobody has to know or remember them.
Example: a menu shows "Duplicate" with its shortcut beside it, a chat offers the common reactions in one tap, and the last checkout step still shows the chosen size and color.

**Always a way out**
Rule: every screen shows where the user is, where they can go and how to leave. Close and back stay in the same place everywhere.
Example: the current menu item is marked, the page title matches the link that opened it, and every modal closes with its "x", the Escape key and a tap outside. If something typed would be lost, ask first.

**Ask at a good moment**
Rule: a window nobody asked for waits until the visitor has read or done something, offers one clear thing, and closes with one tap. Once closed, it stays away.
Example: a news site shows a small card in the corner after half of the article: "One email on Friday with next week's releases." It does not cover the page on arrival.
One at a time, never during checkout, and never for people who already signed up. Remember the closing for about a month. On phones use a small banner: Google also advises against windows that cover the whole page when someone arrives.

### Finding and coming back

**Forgiving search**
Rule: search handles typos, plurals and close matches, and never ends in a dead end.
Example: "headphnes" still shows headphones; a search with no results suggests the closest matches.

**The address remembers**
Rule: filters, the open tab, the search and the page number are part of the page's address, so Back, a reload and a shared link show the same thing.
Example: someone filters shoes by size 42 and under $100, and sends the link. The friend sees the same list, not the whole shop.
Build hint: ?size=42&max=100 in the address, with history.pushState for a new step and replaceState for small changes, such as typing. Never put personal details or secret codes in it.

**Preserve scroll position**
Rule: going back returns the user to where they were.
Example: open a product from a long list, press back, and the list is at the same spot, not the top.

**Recently viewed**
Rule: let users get back to what they looked at.
Example: a "Recently viewed" row on the home page and on product pages.
Unfinished work too: a half filled form or cart is still there when they return, with "Continue your order".

### Buying

**Total price upfront**
Rule: show the full price, including fees and delivery, before checkout.
Example: the product page shows "$49 total, delivery included", so there is no surprise on the last step.

**Sticky action bar**
Rule: on long product and checkout pages, the main buy button stays on screen.
Example: scroll down a product page on mobile, a bar with the price and "Add to cart" stays pinned at the bottom.

**Live preview**
Rule: show the result while the user picks options.
Example: choose a color or size, the product image updates right away.
Same for amounts: slide from 5 to 18 seats and the total changes to $882 at once, with "$49 per seat" beside it. It never shows a wrong price on the way.

**Proof where the doubt is**
Rule: put the proof next to the decision it helps with, not in a separate block far below. On a phone, one piece of proof is visible on the first screen.
Example: "Arrived in 2 days, well packed. Maya, Beirut" sits beside the delivery time, and "30 days to send it back" sits under the pay button.
Only real reviews, numbers and promises, with the name or the source.

**The cart stays open**
Rule: after "Add to cart" a small cart opens at the side and stays until the shopper closes it. It shows the picture, name, size, amount and price, with two buttons: "Checkout" and "Keep shopping".
Example: someone adds a red speaker, reads "Added: Speaker, red, $249", taps "Keep shopping" and is still on the same page.
Never let it vanish by itself: in a test by the Nielsen Norman Group a shopper wanted to check the size and the window was already gone. Where people usually buy one or two things, a confirmation page with the same buttons works too. In a product list, where people add many things fast, use Fly to the cart.

**Buy without an account**
Rule: people can pay without signing up, and the guest button is as easy to see as "Sign in". Offer the account after the order, when only a password is missing.
Example: "Continue as guest" is the first choice at checkout. The thank you page says "Save your details for next time? Just choose a password."
In Baymard's research, 19% of shoppers left a checkout because they had to create an account. Where an account is really needed, such as software with a license, ask for the email once and create the account from it after payment.

**The discount applies itself**
Rule: a code that came with a link, an email or an ad is already in the cart, with the amount saved. Everyone else sees a small "Have a code?" link, not an empty box, because an empty box sends people away to search for a code.
Example: someone taps a winter offer, and the cart says "WINTER10 applied, you save $12".
When a code does not work, say why: "This code is for first orders" or "Ended on 31 December".

**Strong ending**
Rule: people remember the best moment and the last one, so the final screen gets as much care as the first.
Example: after paying, the page shows what was bought, what happens next and when, and one useful next step, instead of a bare "Thank you".

### Plans

**Pricing that fits the product**
Rule: give the plans one idea from the product's own world, so the section is remembered and does not look like every other set of three white boxes. The idea sits around the facts, never in their way.
Example: a festival sells its passes as tickets with a tear-off edge, a music label shows records sliding out of their covers, a hiking club shows steps that get higher with each plan.
Keep the selling part plain: plan name, price, what you get and the button line up in every plan, the recommended plan is the only one that stands out, and everything is readable without hovering, because phones have no hover.
Skip the idea when it says nothing about the product. A gradient or a glass cube fits anything, so it proves nothing.

**Only the differences**
Rule: a comparison helps people choose, so make the rows that differ stand out and let people hide the rows that are the same.
Example: two plans with the same shipping and support show those rows in quiet text, while price and limits are strong; a "Differences only" switch hides the rest.

**Locked, with a reason**
Rule: a feature from a higher plan stays visible and says what it does, which plan has it and what it costs, with a way to get it and a way back.
Example: "Export to PDF is part of Pro, $12 a month", with "Get Pro" and "Not now", and a small picture of the finished PDF.
Show it when someone reaches for the feature or has had a first success, not in the first minute. Nothing they already made gets locked.

## 7. UX basics: forms and states

### Fields

**Labels above inputs**
Rule: labels sit above the field and stay visible while typing. A placeholder is not a label.
Example: "Email" sits above the box, not inside it where it disappears once the user types.
Compact forms: if the label must start inside the field, it floats up and stays visible as a small label when the user taps in. It never vanishes.

**Say what a field needs**
Rule: mark the optional fields and show the expected format before people type, not in an error afterwards.
Example: "Company (optional)", and under "Start date" a small "Day / month / year, like 25/12/2026".
Build hint: connect the hint to the field with aria-describedby, so screen readers read it too.

**Accept messy input**
Rule: take what people type in any sensible form and tidy it yourself. The work moves to the system, not to the user.
Example: "15 jan 2026" becomes "15 January 2026", and spaces or dashes in a card number or license key are ignored. When it could mean two things, such as 03/04, show how it was read so the user can fix it.

**Inline validation**
Rule: check each field when the user leaves it, not after submit.
Example: a typo in the email shows a message right under the field as soon as the user moves on.
Praise early, correct late: show a requirement as met while the user types, wait until they leave the field to show an error, and clear the error the moment it is fixed.

**Errors explain the fix**
Rule: an error says what to do, not just what went wrong.
Example: "Password needs at least 8 characters" instead of "Invalid password".
Never show a raw code as the message. Say what happened, then the next step, and make that step the button. Example: "Error 402: payment_failed" becomes "Your card was declined. Check the details or try another card." with the button "Try another card". If support needs the code, keep it small at the end.

**All mistakes in one list**
Rule: when a long form fails, a short list at the top says how many things need fixing. Each line gives the fix and jumps to its field, and the same message stays next to the field.
Example: "2 things to fix. Email: add the part after the @. Date: choose a day after today." A tap on the second line puts the cursor in the date.
Build hint: the list has tabindex="-1" and gets the focus after the failed send, so keyboards and screen readers land on it. In a form with one or two fields, move the focus to the first wrong field instead.

**Address autocomplete**
Rule: suggest full addresses as the user types.
Example: type "12 Main", pick the suggestion, and street, city and postal code fill in.
Where a postcode covers only a few houses, as in the UK, ask for it first and let people tap their address. That is about 7 keys instead of 30.

**Show password**
Rule: password fields have a show or hide toggle, so users can catch typos without retyping.
Example: tap the eye icon and the dots turn into readable text; tap again to hide it.

**Calm password setup**
Rule: creating a password feels like help, not a test. One short line says what is needed, there is no wall of red crosses, and no second "Confirm password" field when a show button is there.
Example: "Use 15 or more characters. A few random words work well." sits under the field; the outline fills as the password gets stronger, with the word "Strong" beside it, and "This password is too common" appears only when it is true.
Ask for length and block common or leaked passwords instead of demanding capitals, numbers and symbols (NIST SP 800-63B-4). Follow the client's own security policy if it is stricter.
Build hint: autocomplete="new-password" so the phone or browser offers a strong password, never block pasting, and use a monospace font so nothing jumps between dots and letters.

### Sending and saving

**Keep what was typed**
Rule: a failed submit never empties the form, and a second tap never sends it twice.
Example: the card is declined, the name and address stay filled in, only the card field asks for attention, and tapping "Pay" twice charges once.

**Say done only when it is done**
Rule: a form says "Sent", "Booked" or "You're on the list" only after the server confirms it. A form that is not connected yet shows no success message, and the handover says what is still missing.
Example: someone sends "Book a table". The button shows "Sending...", then "Table booked for Friday, 19:00" once the reply arrives. If nothing arrives, it says "Not sent yet, try again" and keeps what was typed.
Only small actions that are easy to undo may show the result first (see Optimistic UI). Before handing over, send every form once and check that it arrived.

**Saved, and it says so**
Rule: when a page saves by itself, a quiet line near the title always tells the truth: "Saving...", "Saved 14:32" or "Not saved, trying again".
Example: the internet drops while someone writes. The line changes to "Offline, kept on this device" and returns to "Saved" when the connection is back.
Say "kept on this device" only when it really is, and do not add a Save button that does something different.

**Leave without losing**
Rule: closing a window or a page never silently throws away changes that are not saved. Keep a draft, or ask once with clear buttons: "Keep editing" and "Discard changes".
Example: someone taps outside a half-written listing. The window stays open and asks, instead of closing with ten minutes of work.
Ask only when something was really changed.

### Risky and bulk actions

**Undo window**
Rule: when an action can be held back for a few seconds, run it after a short delay and offer "Undo" instead of asking "Are you sure?" first. Keep Hold to confirm for actions that cannot be reversed, and never delay payments this way.
Example: tap "Send", a toast shows "Sending..." with an "Undo" button and a 5 second bar; the message only goes out when the bar runs out.

**Name the action**
Rule: a confirmation names what will happen and to what, and each button says its own choice. Never "Are you sure?" with "OK" and "Cancel".
Example: "Delete 3 invoices?", then "They will be removed from the Q4 report and can't be restored.", with the buttons "Keep invoices" and "Delete 3 invoices".
Ask only when it cannot be undone (otherwise use Undo window), and let the keyboard start on the safe choice.

**Separate destructive actions**
Rule: keep Delete and similar actions away from everyday buttons and style them differently.
Example: "Delete account" sits at the bottom in red, far from "Save changes". Pair it with Hold to confirm.

**Pick many, act once**
Rule: in long lists people can select several rows and act on all of them together. A bar shows how many are selected and only the actions that work for all of them.
Example: tick the first invoice, hold Shift and tick the tenth. The bar says "10 selected" with "Send reminder", "Export" and "Clear".
"Select all" says what it means: the 50 on this page, or all 1,284. If some fail, name them, say why and keep them selected.

### States

**Selected states**
Rule: the selected option is obvious at a glance.
Example: the chosen size has a filled background and a check, not just a thin border.

**Explain disabled buttons**
Rule: a disabled button tells the user why it is disabled.
Example: a greyed out "Continue" shows "Choose a size first" below it.

**Empty states teach**
Rule: an empty screen explains what goes there and how to start.
Example: an empty orders page says "No orders yet" with a "Browse products" button.
Say which kind of empty it is, and never just "No data". Nothing yet: how to start. Nothing matches: name the filter and offer "Clear filters". Could not load: say so and offer "Try again", because people who see an empty list think their things are gone.

**First win fast**
Rule: get new users to one real result before explaining features. Ask only for what that step needs, offer an example to start from, and let people skip.
Example: a new invoice app opens on a sample invoice ready to edit, instead of a 6 step tour.

**Permission when it is needed**
Rule: ask for location, camera or notifications only after a tap on something that needs it, with one line that says why. After a "no", most browsers do not ask again, so the first time counts.
Example: a tap on "Tell me when it is back" shows "We send one message when size 42 is back", and only then the browser asks.
The page also works without it: whoever says no to location can type the city.

**No access, no dead end**
Rule: a page that someone may not open says why, and what to do next.
Example: "This report is for managers. You are signed in as sales@shop.com", with "Ask for access" and "Use another account". After signing in, people land on the page they wanted, not on the home page.
If even the existence of the page is a secret, say only "Page not found".

### Keyboard and screen readers

**Works without a mouse**
Rule: everything a mouse can do also works with the keyboard, in the order people read.
Example: Tab reaches the menu, Enter opens it, the arrow keys move in it, and Escape closes it and returns to the button that opened it. When a window opens, the focus moves inside and stays there until it closes.
Build hint: use the browser's own button, a, select and dialog (opened with showModal()), because they do most of this by themselves. A div with a click does none of it. Add a "Skip to content" link as the first stop on the page.
Dragging always has a second way: buttons or a menu that do the same, such as "Move up" and "Move down".

**Keep the focus ring**
Rule: never remove the outline that shows keyboard users where they are; restyle it to fit the brand instead.
Example: tab through a form and each field and button gets a clear 2 px ring with a small gap.
CSS: :focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }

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
