# Dashboards and data screens

Section 11. For dashboards, reports and every screen that is mostly numbers.

## 11. Dashboard data (apply on dashboards and data screens)

A dashboard should answer "what changed, and why" at a glance.

### What to show

**Lead with the news**
Rule: the line under the greeting states what changed, with the number, and what needs attention. No mood copy. Pairs with Plain greeting, not a banner.
Example: "Streams are up 12.4% on September and 24 artists need a look" instead of "Your music is making waves".

**Most important first**
Rule: the chart or figure that answers the main question sits at the top and is the biggest; secondary stats are tucked beside or below it.
Example: the monthly streams chart moves from the bottom of the page to the top left, and the three stat cards stack in a narrow column on its right.

**One thing needs you**
Rule: on a screen people check to see if all is well, everything normal stays grey, and the accent goes only to what needs action. Say the problem, the deadline and the fix in one place.
Example: "Stage 2 oxygen is at 64%. Full in 9 minutes, lift-off in 38." with one orange button, "Top up oxygen". The low tank is the only other orange thing on the screen.
When nothing is wrong, say so in one quiet line. When several things are wrong, show the most urgent one first and count the rest. Charts that compare categories keep their own colors (see Matching category colors).

**Every number has a direction**
Rule: a key figure shows whether it is going up or down and against which period, ideally with a small trend line.
Example: "418,306 listeners" gets "up 8.9% vs September" and a sparkline, so nobody has to ask whether it is good news.
Color only the change, not the number, the name and the whole row. When everything is red or green, nothing stands out. Keep the plus, the minus or an arrow, for people who cannot tell the two colors apart.

**Show where the change comes from**
Rule: when a total moves, break it down by its main sources in the same chart so the reason is visible.
Example: the streams chart becomes a stacked chart split by Spotify, Apple, YouTube and Other, so it is clear the growth comes from Spotify.

### Numbers people can trust

**One meaning for each number**
Rule: before building, agree in one small table what each number is: where it comes from, how it is counted, for which days, and compared with what.
Example: "Sales" can be with or without tax, refunds and test orders. Two screens then show two totals, and nobody trusts either. A small line under the number helps: "Paid orders, without refunds, Beirut time".
Before handing over, compare three numbers with the screen they come from, for the same days. A difference means that something is counted twice or left out, so solve it before anything else.

**No invented numbers**
Rule: as soon as one real number is on the screen, every other number is real too, or it is gone, or it says "Sample".
Example: a dashboard made from a template shows the real sales, while "12% up", the "4" on the bell and the gently moving line still come from the designer. The owner then decides with numbers nobody measured.
Where they hide: the sample file, random or wobbling values in the code, numbers typed inside sentences, month names, badges, and the highest value of a chart.
When the connection fails, the screen says so (see Show what arrived). Sample figures never fill in for missing data.

**Show how fresh it is**
Rule: live numbers say when they were last updated, and they say so when they stop.
Example: "Updated 2 min ago". When the connection is lost, the numbers stay but turn grey, with "Last update 14:05, trying again".
Build hint: compare the time inside the last message with the time now. An open connection is not proof that new data is coming.

**Show what arrived**
Rule: when one source fails, the rest of the screen still works. The missing part says so in its own place, with "Try again".
Example: three of four shops load. The fourth card says "Could not load Store 4", and the total says "Total without Store 4".
Never show 0 for a number that did not load, because 0 is an answer.

### Charts

**The chart fits the question**
Rule: choose the shape by what people want to know, and let the title say the answer.
- How did it change? A line.
- Which is bigger? Bars, longest first, unless there is a natural order such as months.
- What is it made of? One stacked bar, or a pie with up to 5 parts.
- Do two things go together? Dots.
Example: "Sales up 23% since May" above a line, instead of "Sales by month" above twelve colored bars.
Bars always start at zero, or a small difference looks huge. No 3D, and no second scale on the right side.

**Show it on the thing itself**
Rule: when the data describes a real object, draw the object and put the numbers on it, instead of a separate chart people have to match up in their head.
Example: a rocket with see-through tanks shows how full each one is, with "64%" under the low one, instead of a donut chart with four colors and a legend. The same works for a seat map, a battery, a storage shelf or a floor plan.
Keep the exact number next to each part, and give screen readers the same facts as text. Use a normal chart for changes over time, because an object shows only this moment.

**Matching category colors**
Rule: each category keeps one distinct color in every chart, legend and list on the screen. This is the exception to One accent: data colors are separate from the interface accent. Pick colors that stay distinct for color-blind viewers and always pair them with a label.
Example: Spotify is the same blue in the stacked chart, its legend and the "Streams by platform" list.

**Chart draw-in**
Rule: charts animate in once when the screen opens (bars rise, lines draw left to right) to show the data arriving, then stay still. When a filter changes, the shapes morph from the old values to the new ones instead of redrawing from zero. Keep it within the timing rules and fall back to a fade for reduced motion.
Example: the stacked area draws from left to right in about 400 ms when the dashboard opens; switching from Streams to Saves morphs the bars to their new heights.
