---
title: "full facebook ads course 09 - conversion tracking"
course: "[[full facebook ads course for beginners]]"
chapter: 9
starts: "4:28:20"
source: https://www.youtube.com/watch?v=BiRlATLFEww&t=16100s
creator: Brandon Willington
tags: [meta-ads, course]
---

# 9. Conversion Tracking

> [!info] Chapter 9 of 21 · [[full facebook ads course for beginners|Full Facebook ads course for beginners]] (Brandon Willington, 12 hours)
> Starts at [4:28:20](https://www.youtube.com/watch?v=BiRlATLFEww&t=16100s) in the video. Drawings: 🟩 his board (copy) · 🟦 redrawn from the screen · 🟪 my explanation ([[full facebook ads course for beginners#How to read the drawings|how to read them]]).

[[full facebook ads course 08 - building a funnel|← 8. Building a Funnel]] · [[full facebook ads course for beginners|All chapters]] · [[full facebook ads course 10 - ad principles|10. Ad Principles →]]

> [!summary] In one look
> - **Conversion tracking is how your ad account knows what happens off Facebook.** The pixel ("data set"), his **"messenger owl"**, does three jobs: tells Meta **who was there** (custom audiences), **what they did** (lead, schedule, per ad), and lets Meta **find more people like them** (pattern recognition, "57,000 data points").
> - **Pixel conditioning**: Meta is "probably right from day one"; without tracking it can't see its wins and **wigs out**. So set tracking up **before** ads go live, and **only count qualified leads** (Industry Set's pixel filled with rappers at \$3 a lead and had to be nuked).
> - Targeting is now mostly **automated (Andromeda)**: say who you want, keep guardrails like geography, and **optimise for the deepest event you can (schedules, not link clicks or leads)**.
> - **Ben's walkthrough**: create the pixel in Events Manager → paste it in the funnel's head tracking code → set **form submission = Lead** → paste the **pixel ID into the calendar** for the **Schedule** event.

## 9.1 What conversion tracking does
*From [4:28:20](https://www.youtube.com/watch?v=BiRlATLFEww&t=16100s)*

🟪 **My visual**: the messenger owl and its three jobs.
![[fb ads course - 09 my visual 1 the messenger owl three jobs.svg]]
Editable: [[fb ads course - 09 my visual 1 the messenger owl three jobs.excalidraw]]

🟩 **Teacher's board (copy)**: the conversion-tracking board, final state at [4:40:55](https://www.youtube.com/watch?v=BiRlATLFEww&t=16855s) (built from [4:28:42](https://www.youtube.com/watch?v=BiRlATLFEww&t=16122s)).
![[fb ads course - 09 board 1 conversion tracking.svg]]
Editable: [[fb ads course - 09 board 1 conversion tracking.excalidraw]]

> [!note] About this copy
> - Frames used: [4:30:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16240s), [4:33:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16420s), [4:34:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16480s), [4:38:55](https://www.youtube.com/watch?v=BiRlATLFEww&t=16735s), [4:39:25](https://www.youtube.com/watch?v=BiRlATLFEww&t=16765s) (checkpoints) and [4:40:55](https://www.youtube.com/watch?v=BiRlATLFEww&t=16855s) (last board frame; the final state copied). Sev's head covers the bottom-right of the board in the later frames, but nothing is drawn there in the earlier, unblocked frames.
> - Everything is in black marker. The pie chart, the arcs and the band are drawn more lightly than the text, so they are grey in the copy.
> - He draws an owl as the "messenger owl": a small head (⚠️ the mark on it looks like a "B", probably the owl's face), a round body with a circle in it, and a base line.
> - The arcs from the owl back to the "Ad Account" box had arrowheads at [4:30:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16240s). By [4:33:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16420s) their ends are scribbled over (the names he says, Sev, Sophie, Kira?), shown as a squiggle.
> - "2." in "2. What?" looks partly wiped. "SCHEDULED" is cramped ("SCHEDULE…"). ⚠️ The last letters are unclear.
> - The "band" (9.2) is a horizontal line between two end bars, with three scribbled clusters: small, large in the middle, small.
> - The words he says (lead / schedule URLs, 57,000 data points, blogs / videos / leads / schedulers on the pie) are not written on the board.

> [!example]- How the board was built (order seen in the screenshots)
> | Time | What he adds |
> |---|---|
> | [4:28:42](https://www.youtube.com/watch?v=BiRlATLFEww&t=16122s)–[4:30:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16240s) | "CONVERSION TRACKING"; "Ad Account" box → arrow → landing page with a form box and "LEAD"; second page "SCHEDULED"; the owl on top of the page; arcs from the owl back to the Ad Account; "1. Who?", "2. What?" |
> | [4:31:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16271s)–[4:33:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16420s) | "3. Learn" (with a line under it); arc ends scribbled over at the Ad Account; the band with three scribbled clusters below |
> | [4:34:43](https://www.youtube.com/watch?v=BiRlATLFEww&t=16483s)–[4:38:55](https://www.youtube.com/watch?v=BiRlATLFEww&t=16735s) | Box top right: "A) Service ✓ / B) Ecom X" with "Ecom" circled |
> | [4:39:45](https://www.youtube.com/watch?v=BiRlATLFEww&t=16785s)–[4:40:55](https://www.youtube.com/watch?v=BiRlATLFEww&t=16855s) | Pie chart top left: radial lines, one segment hatched, arrows pointing into the segments; "LEAD" and "SCHEDULED" circled |
- (board) What he writes for the owl's jobs is **"1. Who?"**, **"2. What?"**, **"3. Learn"**. The arcs from the owl back to the "Ad Account" box are the owl "communicating back". The form page is labelled **"LEAD"** and the second page **"SCHEDULED"**. ([4:30:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16240s))


- Before setting it up, **understand why it's important**. **Conversion tracking is how your ad account knows what's happening off the platform.** ([4:28:21](https://www.youtube.com/watch?v=BiRlATLFEww&t=16101s))
- Sev: "Ad account as in Meta?" Yes; **Google has its own version**, and there are **heaps of different ways to set it up**. They'll **upload the conversion-tracking instructions from Skool** (⚠️ captioned "school") with the video. ([4:28:21](https://www.youtube.com/watch?v=BiRlATLFEww&t=16101s))
- **Macro view**: your **ad account** runs **campaigns** → people **click an ad** → go to a **landing page** with a **form**. **Without conversion tracking, all your ad account knows is "I sent people here. [Bleep] knows what they did."** ([4:28:42](https://www.youtube.com/watch?v=BiRlATLFEww&t=16122s))
- So you **install a "messenger owl"** ("What noise does an owl make?"). It does three things: ([4:29:03](https://www.youtube.com/watch?v=BiRlATLFEww&t=16143s))

**1. Who has been there**
- This is your **pixel**. At the time of recording **Meta hasn't fully gone all in on calling it a "data set" or a "pixel"**: "half of your ad accounts are going to call it a pixel, half a data set, and **the third half** of you both, depending on what [bleep] window you're on". ([4:29:24](https://www.youtube.com/watch?v=BiRlATLFEww&t=16164s))
- Someone sees an ad and the owl reports back: **"Hey Brandon's ad account, I saw Sev was here on this landing page"**, or Sophie, or Kira. That lets the ad account **create custom audiences**: anyone who was there in the last **up to 180 days**. ([4:29:45](https://www.youtube.com/watch?v=BiRlATLFEww&t=16185s))

**2. What they did**
- "This is where we need to set up conversion tracking." Knowing Sophie was there is useful, but **who completed the form and became a lead? Who went to the second page and scheduled a call?** ([4:30:06](https://www.youtube.com/watch?v=BiRlATLFEww&t=16206s))
- You **set up rules**: **"if they got to the page with this URL, they became a lead; if they got to the page with this URL, they scheduled a call."** (Aside: "our penguin... well, it's an owl. We swap between penguin and owl in the workshop and it looks like an avocado with a head.") ([4:30:29](https://www.youtube.com/watch?v=BiRlATLFEww&t=16229s))
- Now the owl reports: **"Hey Brandon, saw Sophie was here. She scheduled a call. She clicked this ad, came from this ad set. Sev booked a call as well, this ad, this ad set."** So you can see **"this ad got this many bookings for this cost per schedule"**. ([4:30:51](https://www.youtube.com/watch?v=BiRlATLFEww&t=16251s))
- Sev: "Do they also track the type of person?" "I'll get to that in a second." ([4:31:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16271s))

**3. Pattern recognition**
- From knowing who was there and what they did, it does **pattern recognition**: "**just digital racism**", and it learns. ([4:31:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16271s))
- **Facebook allegedly has 57,000 data points on every single user** ("I reckon it's more"). It draws connections between **who they are, what they did, their browsing, what else they do on the internet**. ([4:31:33](https://www.youtube.com/watch?v=BiRlATLFEww&t=16293s))
- "Sophie scheduled, Sev scheduled, Curious (⚠️ name unclear) scheduled, Joseph scheduled: **what do all these people have in common?**" Then it **finds people who look like people who already scheduled calls**, so it does its job **better and better**. ([4:31:33](https://www.youtube.com/watch?v=BiRlATLFEww&t=16293s))
- Why Meta cares: **if it doesn't perform, you stop spending money and their whole system is shot**, so **it's in their best interest to get you quality leads**. ([4:31:53](https://www.youtube.com/watch?v=BiRlATLFEww&t=16313s))

## 9.2 Pixel conditioning
*From [4:32:15](https://www.youtube.com/watch?v=BiRlATLFEww&t=16335s)*

🟪 **My visual**: the band of people you target, with and without conversion tracking.
![[fb ads course - 09 my visual 2 pixel conditioning.svg]]
Editable: [[fb ads course - 09 my visual 2 pixel conditioning.excalidraw]]

- (board) The band is drawn below the Ad Account: a line between two end bars, with scribbled clusters for the segments (small, big in the middle, small). ([4:33:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16420s))
- The promo that follows has no frame in the screenshots. ⚠️ What it shows is not checked.

- Sev: "Is that where **Andromeda** comes in?" "**Nearly.**" Next: **pixel conditioning**. Let's say **this band is everyone you're targeting**. ([4:32:15](https://www.youtube.com/watch?v=BiRlATLFEww&t=16335s))
- "All these paid media-buying dorks that say **you need 30 days for it to learn**: they're all **cowards**." With **57,000, arguably more, data points** on every user, **it's probably going to be right from the get-go, as long as you follow basic principles**: your ad is good (⚠️ word bleeped), **your landing page communicates things clearly**. ([4:32:15](https://www.youtube.com/watch?v=BiRlATLFEww&t=16335s))
- It **looks at the ad, reads the transcript, looks at the landing page** and goes "these people, **this segment of the band, will convert first**", and it's probably right. ([4:32:57](https://www.youtube.com/watch?v=BiRlATLFEww&t=16377s))
- **Without conversion tracking**: it goes for those people, **it works, but it doesn't know**. Sev: "Go to the next tier?" Yes: "Well, that didn't work, I thought it would have." **It did, it just didn't know.** "What about these people? That didn't work either..." and then **it wigs out**, when all it had to do was **dig around the first segment a bit more**. ([4:32:57](https://www.youtube.com/watch?v=BiRlATLFEww&t=16377s))
- That's why they tell members of the program (his **With U** program; captioned "widy program"): **"Make sure conversion tracking is set up before you turn your ads on, because it's probably going to work immediately. But if it works immediately and it doesn't know, it will just start spazzing out."** ([4:33:18](https://www.youtube.com/watch?v=BiRlATLFEww&t=16398s))

> [!note] Inserted promo (4:33:40-4:34:21)
> An ad for his program cuts in: you know about the **two-day workshops** and the **six months of support**; worried you're **not tech-savvy**? He **can't recall a single enrolled member who considered themselves tech-savvy**, and the most common feedback **days and weeks after the workshop** is how easy they made it. At the time of recording there are **three or four tech support calls a day** with their **ad specialists** (conversion tracking, domain names...), so you **don't need an agency**; links in the description. ([4:33:40](https://www.youtube.com/watch?v=BiRlATLFEww&t=16420s))

- Sev: "Is that the difference with what other people or agencies do: **they don't set that up and it just [bleep] itself for two months**?" "Yeah, **because then you've got pixel conditioning as well**." ([4:34:21](https://www.youtube.com/watch?v=BiRlATLFEww&t=16461s))

## 9.3 Only count qualified leads
*From [4:34:43](https://www.youtube.com/watch?v=BiRlATLFEww&t=16483s)*

🟪 **My visual**: which form completions should fire a Lead, and what happened when the wrong people did.
![[fb ads course - 09 my visual 3 only count qualified leads.svg]]
Editable: [[fb ads course - 09 my visual 3 only count qualified leads.excalidraw]]

- (board) He writes **"A) Service ✓ / B) Ecom X"** in a box at the top right, with "Ecom" circled. ([4:38:55](https://www.youtube.com/watch?v=BiRlATLFEww&t=16735s))

- Their application survey has **service-based** and **e-commerce** businesses; **they can only work with service-based**. If an **e-com person completes the form, don't tell the penguin / avocado it got a lead**: it would **go find more e-com people**. ([4:34:43](https://www.youtube.com/watch?v=BiRlATLFEww&t=16483s))
- It will still get leads and **think it's doing its job correctly**, because you told it "if someone completes a form, even if they say e-com, you did your job good". "**Oh baby, I'm a smart boy.**" It still gets service-based people too, but **you're paying for e-com people as well**. Sev: "You don't want that." ([4:35:05](https://www.youtube.com/watch?v=BiRlATLFEww&t=16505s))
- So be very clear when **setting up your workflows in HighLevel**: **a lead or a schedule only counts if they give the right answers, not just complete the form**. ([4:35:25](https://www.youtube.com/watch?v=BiRlATLFEww&t=16525s))

> [!example] The rapper pixel (Industry Set)
> - "I don't know what happened with Facebook that week... it was insane." They were running ads for a **webinar for Industry Set**. Sev: "So this is March 2026?" "No, this was like **Q3 of last year, I think... maybe Q2**. It was at the **old office**." ([4:35:25](https://www.youtube.com/watch?v=BiRlATLFEww&t=16525s))
> - Industry Set always has the problem that "music producers" means **electronic, bass music producers** to them; "we have that in all the copy now", but back then the copy said **"music producers"**, so **rappers kept coming through**. ([4:35:48](https://www.youtube.com/watch?v=BiRlATLFEww&t=16548s))
> - "There must be so many [bleep] rappers on planet Earth": **cost per lead went from about \$50 down to about \$3**, but **"literally every single person was a rapper"**; they looked them up. **They had to nuke the pixel and start a new one.** ([4:36:09](https://www.youtube.com/watch?v=BiRlATLFEww&t=16569s))

- "So that's pixel conditioning." **Completing a form in and of itself is not a lead. Completing a form with the correct qualifying answers is**, otherwise it will **go find more of the wrong people thinking it's doing the right thing**. Sev: "**and that's a waste of money**." ([4:36:29](https://www.youtube.com/watch?v=BiRlATLFEww&t=16589s))

## 9.4 How Meta builds its profiles and automated targeting
*From [4:36:50](https://www.youtube.com/watch?v=BiRlATLFEww&t=16610s)*

🟪 **My visual**: the standing-desk example, and what you still tell Meta.
![[fb ads course - 09 my visual 4 how meta builds profiles.svg]]
Editable: [[fb ads course - 09 my visual 4 how meta builds profiles.excalidraw]]



- People ask **how Facebook predicts behaviour**. Remember making your Facebook account in high school and **selecting your interests** ("Blink-182, My Chemical Romance")? **You never updated them again.** ([4:36:50](https://www.youtube.com/watch?v=BiRlATLFEww&t=16610s))
- But because the pixel / data set ("whatever your interface calls it") is **on so many websites**, it is **not just used by advertisers: Facebook uses it to build a more accurate profile**. ([4:37:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16631s))
- Example: **go to Officeworks and look up standing desks**. You'll get **retargeting ads from Officeworks**, but **also other advertisers' standing-desk ads**: Officeworks uses its data set to retarget you, and **Facebook uses it too**: "Sev was on a landing page, the image looks like a standing desk, the headline says standing desk. **Who's trying to sell standing desks?**" ([4:37:28](https://www.youtube.com/watch?v=BiRlATLFEww&t=16648s))
- **This is where Andromeda and automated targeting come in**: Meta's targeting is **moving more and more towards automated**. Facebook has enough data on every person that **it doesn't need you to tell it "I'm trying to target business owners"**: "I've done this a billion times... I've been around since **2010** or whatever", with more data than anyone else. ([4:37:54](https://www.youtube.com/watch?v=BiRlATLFEww&t=16674s))
- Sev: "Good, then I don't have to move the dials, **age 20 to 35, into this**", like when Brandon first set up his ads **about two years ago** ("this demographic, this demographic"); Andromeda goes "**No, easier.**" ([4:38:15](https://www.youtube.com/watch?v=BiRlATLFEww&t=16695s))
- **You still want some guardrails. Geography is a really important one**: "if you can only target a postcode, you should tell Facebook", otherwise "oh, this person in [another] city is interested in the same thing". **But generally, you just say who you want and it will go find that person.** ([4:38:38](https://www.youtube.com/watch?v=BiRlATLFEww&t=16718s))
- Sev: much easier written out like this; **the Business Suite "looks like the dashboard of an airplane"**, and every time he watches a video explaining it, **his looks different**. Brandon: "Even I don't like their interface." **Facebook split tests different versions of the interface** to see which is easier, but **hasn't found one that's a no-brainer**: "a **trillion dollar company** that doesn't get it worked out". ([4:39:01](https://www.youtube.com/watch?v=BiRlATLFEww&t=16741s))

## 9.5 Optimise for schedules
*From [4:39:45](https://www.youtube.com/watch?v=BiRlATLFEww&t=16785s)*

🟪 **My visual**: the audience pie and what each campaign goal buys you.
![[fb ads course - 09 my visual 5 optimise for schedules.svg]]
Editable: [[fb ads course - 09 my visual 5 optimise for schedules.excalidraw]]

- (board) The pie chart is drawn at the top left of the same board: radial lines, one segment hatched, curved arrows pointing into the segments. **None of the segments are labelled**. He also circles **"LEAD"** and **"SCHEDULED"** on the pages. ([4:40:55](https://www.youtube.com/watch?v=BiRlATLFEww&t=16855s))

- One more thing (more when they build campaigns): Meta learns **who will be a lead** and **who will be a schedule** from everything it knows about **people who behave "leady" and "scheduly"**. ([4:39:45](https://www.youtube.com/watch?v=BiRlATLFEww&t=16785s))
- **Ask for link clicks → you get link clicks, not leads. Ask for leads → you get leads, some will schedule. More effective: ask for schedules.** ([4:39:45](https://www.youtube.com/watch?v=BiRlATLFEww&t=16785s))
- Because if the **target audience is a pie chart** (say, business owners), there's **a segment that wants to read blogs**, **a segment that wants to view videos**, **a segment that wants to give up contact details and become a lead**, and **a segment that wants to schedule appointments** and behaves that way. ([4:40:05](https://www.youtube.com/watch?v=BiRlATLFEww&t=16805s))
- Tell Facebook **"I'm targeting small business owners, but I want the scheduly people"** and **it will find the scheduly people**. That gives you **a better chance of more and more qualified leads**: **"a compounding effect"**. ([4:40:26](https://www.youtube.com/watch?v=BiRlATLFEww&t=16826s))
- Sev: **"And that's what Andromeda is."** "Yep." He'll go deeper on Andromeda **when they get to ad diversity and creative**. ([4:40:48](https://www.youtube.com/watch?v=BiRlATLFEww&t=16848s))

## 9.6 Setting it up with Ben
*From [4:40:48](https://www.youtube.com/watch?v=BiRlATLFEww&t=16848s)*

🟪 **My visual**: installing the pixel (new or existing) into a HighLevel funnel.
![[fb ads course - 09 my visual 6 installing the pixel.svg]]
Editable: [[fb ads course - 09 my visual 6 installing the pixel.excalidraw]]

🟪 **My visual**: firing the Lead and Schedule events from HighLevel.
![[fb ads course - 09 my visual 7 lead and schedule events.svg]]
Editable: [[fb ads course - 09 my visual 7 lead and schedule events.excalidraw]]

- (on screen) From [4:41:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16871s) Brandon is filmed alone in the leather armchair in the dark studio to say he doesn't know how to set it up. Then **Ben's** screen recording starts. Ben is the man with headphones in the webcam circle. A green-framed card reads **"What You'll Need"**: "A Meta Business Account", "An Ad Account", "Access to your landing page or website (back end)". ([4:41:36](https://www.youtube.com/watch?v=BiRlATLFEww&t=16896s))
🟦 **Redrawn from the screen**: Ben's first screens: the checklist, the Ads Manager menu, Events Manager, [4:41:36](https://www.youtube.com/watch?v=BiRlATLFEww&t=16896s)–[4:42:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16931s).
![[fb ads course - 09 screen 1 what you need and events manager.svg]]
Editable: [[fb ads course - 09 screen 1 what you need and events manager.excalidraw]]
🟦 **Redrawn from the screen**: creating the dataset, the existing-pixel page and the install-code page, [4:42:32](https://www.youtube.com/watch?v=BiRlATLFEww&t=16952s)–[4:43:47](https://www.youtube.com/watch?v=BiRlATLFEww&t=17027s).
![[fb ads course - 09 screen 2 create dataset and copy code.svg]]
Editable: [[fb ads course - 09 screen 2 create dataset and copy code.excalidraw]]
🟦 **Redrawn from the screen**: HighLevel: the funnel's head tracking code and the survey's Facebook pixel events, [4:43:57](https://www.youtube.com/watch?v=BiRlATLFEww&t=17037s)–[4:45:05](https://www.youtube.com/watch?v=BiRlATLFEww&t=17105s).
![[fb ads course - 09 screen 3 head code and lead event.svg]]
Editable: [[fb ads course - 09 screen 3 head code and lead event.excalidraw]]

🟦 **Redrawn from the screen**: the Schedule event: funnel steps, the dataset ID, the calendar's Meta pixel ID field, [4:45:37](https://www.youtube.com/watch?v=BiRlATLFEww&t=17137s)–[4:46:47](https://www.youtube.com/watch?v=BiRlATLFEww&t=17207s).
![[fb ads course - 09 screen 4 calendar pixel id.svg]]
Editable: [[fb ads course - 09 screen 4 calendar pixel id.excalidraw]]

- (on screen) Details Ben does not say: his account shows datasets "Siegfried's Shoe Polishing" and "Test tester" ([4:42:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16931s)). The existing-pixel example is **"LK Pixel"**, whose page has a "Set up Meta pixel → See instructions" button leading to the same install page ([4:43:23](https://www.youtube.com/watch?v=BiRlATLFEww&t=17003s)). The install page's steps are **"① Copy base code ② Paste base code to website (between the `<head>` and `</head>` tags) ③ Save website code changes"** ([4:43:47](https://www.youtube.com/watch?v=BiRlATLFEww&t=17027s)). His funnel is **"2-Step Funnel | Applications (Survey to Calendar)"**, path "/withu-6825", with steps **VSL + Survey → Booking → Thank You** ([4:44:08](https://www.youtube.com/watch?v=BiRlATLFEww&t=17048s), [4:45:37](https://www.youtube.com/watch?v=BiRlATLFEww&t=17137s)). The survey he opens is **"1-Step Funnel | Enquiry"**, where **On Page View = Page View** and **On Form Submission = Lead**. The survey's own "Facebook Pixel ID" field says "Ignore this field if you plan to use this form/survey inside a funnel" ([4:45:05](https://www.youtube.com/watch?v=BiRlATLFEww&t=17105s)). The calendar is **"Discovery Sessions"** (Step 2 (Booking Form on Calendar)), and the field is **"Meta pixel ID (optional)"**, filled with the Test Business ID 201474083280 1006 ([4:46:17](https://www.youtube.com/watch?v=BiRlATLFEww&t=17177s), [4:46:47](https://www.youtube.com/watch?v=BiRlATLFEww&t=17207s)).

- "Now that we understand conversion tracking, we need to set it up. Not going to lie, **I don't [bleep] know how to do it.** This was **the first thing I hired for** in the company." It's handed to **Ben**. ([4:40:48](https://www.youtube.com/watch?v=BiRlATLFEww&t=16848s))
- Ben: "Welcome to Meta Conversion Tracking": a **direct Meta setup**. **You need: a Meta business account, an ad account under it, and access to your landing page or website backend.** He uses **GoHighLevel** ("what we recommend"); if you use your own website, make sure you can log in and make changes. ([4:41:09](https://www.youtube.com/watch?v=BiRlATLFEww&t=16869s))

**Install the base pixel**
1. Go to **business.facebook.com** (captioned "business.fas.com"; the URL bar shows business.facebook.com) → **Meta Business Suite** (you may have to log in) → **Ads Manager** in the menu → scroll down → **Events Manager**. ([4:41:30](https://www.youtube.com/watch?v=BiRlATLFEww&t=16890s))
2. **No pixel yet**: a mostly blank page with a button like **"Connect data"** → **Web** → **Create new data set** → **name it after your business** (on screen he types **"Test Business"**; heard as "tech business"). ([4:41:50](https://www.youtube.com/watch?v=BiRlATLFEww&t=16910s))
3. The **categories** only apply if you're most likely a **financial services** business or some **slightly sensitive** kind of business: check, otherwise skip → **Create**. ([4:42:11](https://www.youtube.com/watch?v=BiRlATLFEww&t=16931s))
4. On the **recommended setup** page: **ignore it** → **"See other ways to set up"** → **Set up manually** → Next → **Meta Pixel only** → Next. ([4:42:54](https://www.youtube.com/watch?v=BiRlATLFEww&t=16974s))
5. **Already have a pixel** (e.g. from your old website, now moving to GoHighLevel): Events Manager → **Data sets** → your pixel → scroll down → **Add events** → **Set up new integration** → **Meta Pixel** → **Set up manually** → **Add code to your website** → **Get started**. You land on the same page as the new-pixel route. ([4:42:54](https://www.youtube.com/watch?v=BiRlATLFEww&t=16974s))
6. Either way: **Copy code** → GoHighLevel: **Sites** → the funnel you're setting up (his "two-step funnel") → **Settings** → **Head tracking code** → paste the Meta Pixel code → scroll down → **Save**. ([4:43:38](https://www.youtube.com/watch?v=BiRlATLFEww&t=17018s))

**Send the Lead event**
7. Make HighLevel **send the events you want to Meta**: when someone **fills your form**, it should register as **a new lead** and be sent to Meta. ([4:44:20](https://www.youtube.com/watch?v=BiRlATLFEww&t=17060s))
8. Landing page → **Edit** → click your **form or survey** ("doesn't matter which") → **Edit survey** → **Settings** → scroll to **Facebook pixel events** → **On form submission = Lead** → **Save** → exit → **Publish**. ([4:44:42](https://www.youtube.com/watch?v=BiRlATLFEww&t=17082s))
9. **One-step funnel: that's you done**: base pixel + lead event. "It's that easy." ([4:45:03](https://www.youtube.com/watch?v=BiRlATLFEww&t=17103s))

**Two-step funnel: the Schedule event**
10. Set up the **schedule event for when someone actually books**: "a very handy thing to be able to see in your campaigns and for Meta to learn off of as well". ([4:45:03](https://www.youtube.com/watch?v=BiRlATLFEww&t=17103s))
11. **Settings** (bottom of the menu) → **Calendars** → **Edit calendar** (pencil icon) → **Advanced settings** → **Forms and confirmation** → scroll to **Pixel ID**. ([4:45:25](https://www.youtube.com/watch?v=BiRlATLFEww&t=17125s))
12. To get the ID: **Events Manager → Data sets** → the **pixel ID is just under the name** → highlight, copy → paste in HighLevel → **Save changes**. ([4:45:46](https://www.youtube.com/watch?v=BiRlATLFEww&t=17146s))
- Now you have the **lead event and the schedule event**. **By default your campaign should be set up for leads**, so you'll see them in the **Results** column. If you want, set up **custom columns** to see **leads and schedules side by side**, how many and **what they cost**. ([4:46:08](https://www.youtube.com/watch?v=BiRlATLFEww&t=17168s))

> [!warning] My note, not his: Lead on every submission vs "only count qualified leads"
> In 9.3 Brandon says a lead should only count when the qualifying answers are right (set up in HighLevel workflows). Ben's walkthrough fires **Lead on every form submission**, the simple default. The filtered version he describes is not shown in this chapter.

---

> [!example]- Every point in this chapter, in video order (90 rows)
> The coverage ledger: one row per point the teacher makes (or that the screen shows, IDs ending in "s"), with the section where it sits.
>
> | ID | time | point | note section |
> |---|---|---|---|
> | P09-001 | 4:28:21 | Before setting it up, understand why it matters | 9.1 |
> | P09-002 | 4:28:25 | Conversion tracking = how your ad account knows what's happening off the platform | 9.1 |
> | P09-003 | 4:28:30 | Sev: ad account as in Meta? Yes; Google has its own; many ways to set it up | 9.1 |
> | P09-004 | 4:28:40 | Instructions will be uploaded from Skool (⚠️ captioned "school") with the video | 9.1 |
> | P09-005 | 4:28:48 | Macro view (board): ad account → campaigns → people click an ad → landing page with a form | 9.1 |
> | P09-006 | 4:29:00 | Without tracking the ad account only knows "I sent people here - [bleep] knows what they did" | 9.1 |
> | P09-007 | 4:29:10 | So install a "messenger owl" ("What noise does an owl make?") | 9.1 |
> | P09-008 | 4:29:20 | Job 1: tells you who has been there | 9.1 |
> | P09-009 | 4:29:24 | This is the pixel; Meta is mid-rename to "data set": half your accounts say pixel, half say data set, "the third half" both depending on the window | 9.1 |
> | P09-010 | 4:29:45 | Owl reports back: "Hey Brandon's ad account, I saw Sev / Sophie / Kira was here on this landing page" | 9.1 |
> | P09-011 | 4:30:00 | Lets the ad account create custom audiences: anyone there in the last up to 180 days | 9.1 |
> | P09-012 | 4:30:15 | Job 2: what did they do - this is where conversion tracking proper is set up | 9.1 |
> | P09-013 | 4:30:20 | Knowing Sophie visited is useful, but who completed the form and became a lead? who went to page 2 and scheduled? | 9.1 |
> | P09-014 | 4:30:30 | Set rules: reached the page with this URL → became a lead; reached this URL → scheduled a call (joke: "penguin... owl... looks like an avocado with a head") | 9.1 |
> | P09-001s | 4:30:40 | Board: "CONVERSION TRACKING", Ad Account → page (LEAD) / SCHEDULED, owl, arcs back, "1. Who? 2. What?" | 9.1 |
> | P09-015 | 4:30:55 | Owl then reports: "Sophie scheduled a call, she clicked this ad in this ad set; Sev booked too, this ad, this ad set" | 9.1 |
> | P09-016 | 4:31:08 | So you can see: this ad got this many bookings at this cost per schedule | 9.1 |
> | P09-017 | 4:31:12 | Sev: does it also track the type of person? "I'll get to that" | 9.1 |
> | P09-018 | 4:31:20 | Job 3: pattern recognition from who was there + what they did - "just digital racism" | 9.1 |
> | P09-019 | 4:31:33 | Facebook allegedly has 57,000 data points on every user ("I reckon it's more") | 9.1 |
> | P09-020 | 4:31:40 | Draws connections: who they are, what they did, browsing, what else they do on the internet | 9.1 |
> | P09-021 | 4:31:50 | "Sophie, Sev, Curious (⚠️ name), Joseph scheduled - what do they have in common?" → finds lookalike people, better and better | 9.1 |
> | P09-022 | 4:32:05 | If Meta doesn't perform you stop spending and their system is shot, so it's in their interest to get you quality leads | 9.1 |
> | P09-023 | 4:32:15 | Sev: is that where Andromeda comes in? "Nearly" | 9.2 |
> | P09-024 | 4:32:20 | Pixel conditioning (board): this band = everyone you target | 9.2 |
> | P09-025 | 4:32:30 | Media-buying "dorks" who say it needs 30 days to learn are "cowards": with 57,000+ data points it's probably right from the get-go if you follow basic ad principles (good ad, clear landing page) | 9.2 |
> | P09-026 | 4:32:57 | It reads the ad and transcript, looks at the landing page and picks the segment of the band that will convert first; probably right | 9.2 |
> | P09-027 | 4:33:10 | Without tracking: it works but it doesn't know; Sev guesses it goes to the next tier | 9.2 |
> | P09-028 | 4:33:20 | It thinks "that didn't work", tries the next segment, then the next, and "wigs out" - when it should have dug around the first segment | 9.2 |
> | P09-029 | 4:33:35 | They tell program members: set up tracking before turning ads on - it'll probably work immediately, and if it doesn't know it'll start "spazzing out" | 9.2 |
> | P09-002s | 4:33:40 | Board: "3. Learn"; band with three scribbled clusters | 9.1, 9.2 |
> | P09-030 | 4:33:45 | Inserted ad: two-day workshops and six months of support; "I'm not tech-savvy" - can't recall a member who considered themselves tech-savvy | 9.2 |
> | P09-031 | 4:34:01 | Most common later feedback: how easy they made it; 3-4 tech support calls a day with ad specialists (tracking, domains); link in the description | 9.2 |
> | P09-032 | 4:34:21 | Sev: is that the difference - agencies don't set it up and it fails for two months? "Yeah, then you've got pixel conditioning as well" | 9.2 |
> | P09-033 | 4:34:43 | Example: application has service-based and e-com; they only work with service-based | 9.3 |
> | P09-034 | 4:34:55 | If an e-com person completes the form, don't tell the pixel it got a lead - it would go find more e-com people ("oh baby, I'm a smart boy") | 9.3 |
> | P09-035 | 4:35:20 | It still gets some service-based people but you pay for e-com people too | 9.3 |
> | P09-036 | 4:35:25 | Set up in HighLevel workflows: a lead or schedule only counts with the right answers, not just a completed form | 9.3 |
> | P09-037 | 4:35:40 | Industry Set story: webinar ads; Sev asks "March 2026?" - no, Q3 (maybe Q2) last year, at the old office | 9.3 |
> | P09-038 | 4:36:00 | They mean electronic / bass music producers, but copy said "music producers" → rappers kept coming | 9.3 |
> | P09-039 | 4:36:15 | Cost per lead fell from ~\$50 to ~\$3 but "literally every single person was a rapper" | 9.3 |
> | P09-040 | 4:36:25 | They had to nuke the pixel and start a new one | 9.3 |
> | P09-041 | 4:36:40 | Rule: completing a form is not a lead; completing it with the correct qualifying answers is - otherwise it finds more wrong people "and that's a waste of money" (Sev) | 9.3 |
> | P09-042 | 4:36:55 | How does Facebook predict behaviour? Interests you picked in high school (Blink-182, My Chemical Romance) and never updated | 9.4 |
> | P09-043 | 4:37:11 | The pixel is on so many websites that Facebook uses it to build a more accurate profile, not just advertisers | 9.4 |
> | P09-044 | 4:37:28 | Example: look up standing desks on Officeworks → retargeting from Officeworks plus other advertisers' standing-desk ads, because Facebook reads the page (image, headline) and finds advertisers selling it | 9.4 |
> | P09-045 | 4:38:00 | This is where Andromeda and automated targeting come in: Meta targeting moves more and more to automated | 9.4 |
> | P09-046 | 4:38:10 | Facebook has so much data (he's been around since ~2010) it doesn't need you to say "target business owners" | 9.4 |
> | P09-047 | 4:38:25 | Sev: good, no more age 20-35 and interest dials like when Brandon set up his ads ~2 years ago; Andromeda says "No, easier" | 9.4 |
> | P09-048 | 4:38:50 | Still use guardrails: geography is important - if you can only serve a postcode, tell Facebook | 9.4 |
> | P09-003s | 4:38:55 | Board: "A) Service ✓ / B) Ecom X" | 9.3 |
> | P09-049 | 4:39:00 | Generally: say who you want and it'll find that person | 9.4 |
> | P09-050 | 4:39:10 | Sev: easier written out like this; Business Suite looks like an aeroplane dashboard; every video he watches, his looks different | 9.4 |
> | P09-051 | 4:39:30 | Brandon dislikes the interface too; Facebook split tests interface versions but hasn't found a no-brainer one - "a trillion dollar company" | 9.4 |
> | P09-052 | 4:39:45 | One more point (more in campaign building): it learns who will be a lead / a schedule from people who behave "leady" and "scheduly" | 9.5 |
> | P09-053 | 4:39:55 | Ask for link clicks → link clicks not leads; ask for leads → leads, some schedule; more effective: ask for schedules | 9.5 |
> | P09-054 | 4:40:10 | Pie chart (board): target audience of business owners has segments - read blogs, view videos, give contact details (leads), schedule appointments | 9.5 |
> | P09-055 | 4:40:40 | Tell Facebook "small business owners, but the scheduly people" → it finds them; better chance of more qualified leads - a compounding effect | 9.5 |
> | P09-056 | 4:40:50 | Sev: "And that's what Andromeda is" - "Yep"; more on Andromeda in ad diversity and creative | 9.5 |
> | P09-004s | 4:40:55 | Board: unlabelled pie chart with hatched segment and arrows; LEAD and SCHEDULED circled | 9.5 |
> | P09-057 | 4:41:00 | Brandon: "I don't [bleep] know how to do it" - the first thing he hired for; hands over to Ben | 9.6 |
> | P09-005s | 4:41:11 | Brandon filmed alone in the armchair; then Ben (headphones, webcam circle) | 9.6 |
> | P09-058 | 4:41:15 | Ben: direct Meta setup; you need a Meta business account, an ad account under it, and access to your landing page / website backend | 9.6 |
> | P09-059 | 4:41:25 | He uses GoHighLevel (what they recommend); otherwise make sure you can log in and edit your website | 9.6 |
> | P09-060 | 4:41:35 | Get to Events Manager: business.facebook.com (⚠️ captioned "business.fas.com") → Meta Business Suite → Ads Manager menu → scroll → Events Manager | 9.6 |
> | P09-006s | 4:41:36 | Card "What You'll Need": Meta Business Account, Ad Account, landing page / website back end access | 9.6 |
> | P09-061 | 4:41:55 | No pixel yet: mostly blank page with a "Connect data" button → Web | 9.6 |
> | P09-007s | 4:41:57 | Business Suite Ads Manager menu (Account overview … Events Manager) | 9.6 |
> | P09-062 | 4:42:11 | "Create new data set" → name the pixel after your business (he types "tech business", ⚠️ maybe "test business") | 9.6 |
> | P09-063 | 4:42:25 | Categories only apply if you're financial services or a sensitive type of business; otherwise skip → Create | 9.6 |
> | P09-008s | 4:42:32 | "Create a new dataset" dialog, name "Test Business", categories optional | 9.6 |
> | P09-064 | 4:42:54 | Recommended setup page: ignore → "See other ways to set up" → "Set up manually" → Next → "Meta Pixel only" → Next | 9.6 |
> | P09-065 | 4:43:05 | Existing pixel (moving to GoHighLevel): Events Manager → Data sets → your pixel → scroll → Add events → Set up new integration → Meta Pixel → Set up manually → Add code to your website → Get started | 9.6 |
> | P09-009s | 4:43:23 | Existing pixel "LK Pixel": "Set up Meta pixel → See instructions" | 9.6 |
> | P09-066 | 4:43:40 | Either route: Copy code | 9.6 |
> | P09-067 | 4:43:45 | GoHighLevel: Sites → your funnel (his "two-step funnel") → Settings → Head tracking code → paste → scroll down → Save | 9.6 |
> | P09-010s | 4:43:47 | "Install Meta pixel on your website": 1 Copy base code, 2 Paste between `<head>``</head>`, 3 Save website code changes | 9.6 |
> | P09-011s | 4:44:08 | Funnel "2-Step Funnel \| Applications (Survey to Calendar)", path /withu-6825, Head tracking code pasted | 9.6 |
> | P09-068 | 4:44:15 | Next: make HighLevel send the events - a form fill registers as a new lead and is sent to Meta | 9.6 |
> | P09-069 | 4:44:35 | Landing page → Edit → click your form or survey → Edit survey → Settings → scroll to "Facebook pixel events" → On form submission = Lead → Save → exit → Publish | 9.6 |
> | P09-070 | 4:45:05 | One-step funnel: done - base pixel + lead event, "it's that easy" | 9.6 |
> | P09-012s | 4:45:05 | Survey "1-Step Funnel \| Enquiry" settings: On Page View = Page View, On Form Submission = Lead; survey settings toggles | 9.6 |
> | P09-071 | 4:45:20 | Two-step funnel: also a schedule event when someone books - handy to see in campaigns and for Meta to learn from | 9.6 |
> | P09-072 | 4:45:35 | Settings (bottom) → Calendars → Edit calendar (pencil) → Advanced settings → Forms and confirmation → scroll to Pixel ID | 9.6 |
> | P09-013s | 4:45:37 | Ben's funnel steps: VSL + Survey → Booking → Thank You | 9.6 |
> | P09-073 | 4:45:55 | Pixel ID: Events Manager → Data sets → ID under the pixel name → highlight, copy → paste in HighLevel → Save changes | 9.6 |
> | P09-014s | 4:46:17 | Dataset "Test Business" ID 201474083280 1006 copied | 9.6 |
> | P09-074 | 4:46:25 | Now schedule + lead events; campaigns default to leads in the Results column | 9.6 |
> | P09-075 | 4:46:35 | Optional: custom columns to see leads and schedules side by side with their costs | 9.6 |
> | P09-015s | 4:46:47 | Calendar "Discovery Sessions" → Form & confirmation → "Meta pixel ID (optional)" filled | 9.6 |

[[full facebook ads course 08 - building a funnel|← 8. Building a Funnel]] · [[full facebook ads course for beginners|All chapters]] · [[full facebook ads course 10 - ad principles|10. Ad Principles →]]
