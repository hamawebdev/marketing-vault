---
title: facebook pixel and conversions api explained
source: https://www.youtube.com/watch?v=gE_PkpuYPEM
creator: Dr. Matt Shiver
published: 2026-10-13
length: "17:22"
tags: [meta-ads, pixel, conversions-api, pixel-conditioning, gohighlevel, ad-sequencing, creative-fatigue, attribution-settings]
---

# Facebook Pixel & Conversions API explained

> [!info] Source
> [Dr. Matt Shiver, *Facebook Pixel & Conversions API Explained (Full Guide)*](https://www.youtube.com/watch?v=gE_PkpuYPEM) · published 2026-10-13 · 17:22
> He talks to camera in a studio (bookshelves, a Shure microphone), then works on an iPad: a dotted canvas holding pasted screenshots and images, which he scrolls, zooms and marks with a pen (green first, then blue and orange). His camera sits in a circle at the top right of the canvas view. Every timestamp below opens the video at that moment.
> YouTube chapters: 0:00 Intro · 0:30 General Account Setup · 8:01 Understanding Ad Sequencing · 9:42 How the Pixel Works When you First Launch Ads · 12:26 Understanding Attribution Settings · 16:47 Free Paid Ads Course.
> Related notes: [[full facebook ads course 09 - conversion tracking]] (pixel conditioning in Brandon Willington's course) · [[the only facebook ads funnel you will ever need]] · [[why your meta ads arent working anymore]] · [[the basics]]

> [!abstract] How to read the drawings
> - **🟩 Teacher's board (copy)**: his iPad canvas redrawn in Excalidraw, with his wording, the same elements and links, his pen colours and the same layout. His canvas is mostly **pasted screenshots** (Events Manager, Ads Manager, GoHighLevel, his funnel pages, a Meta diagram, an ad); each one is redrawn as a simplified screen with the text that can be read in the video. His pen marks are drawn rough, his handwriting in a handwritten font.
> - **🟪 My visual**: my own explanation, tagged *"MY EXPLANATION — not the teacher's board"* in a purple banner. That framing is mine, not his.
> - Every drawing has an editable `.excalidraw` file with the same name in the `diagrams` folder next to this note (linked under each picture). Open it with the Excalidraw plugin or at excalidraw.com. Each `.svg` also carries its scene inside, so excalidraw.com can import it directly.
> - ⚠️ marks a spot where the audio or the screen is unclear (list at the end).

## The whole video on one page

🟪 **My visual**: his four parts and the formula he gives.
![[pixel and capi - my visual 0 overview.svg]]
Editable: [[pixel and capi - my visual 0 overview.excalidraw]]

His own closing summary ([16:06](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=966s)): **the pixel is the code on the page, the cookie**; when the page loads it sends data back to Facebook. **Cookies aren't as good anymore**, that's why **Conversions API** was created, and why **GoHighLevel lets you send data back through a workflow action**. **Optimize only for qualified leads**: only send back great data, using forms in your funnels. And **understanding how the pixel works as a whole** matters for every decision on **when to cut ads and when to scale ads**.

## The teacher's board, complete

🟩 **Teacher's board (copy)**: the whole canvas in its final state (16:40). It is very large, so each section below shows its part at a readable size.
![[pixel and capi - board.svg]]
Editable: [[pixel and capi - board.excalidraw]]

> [!note] About this copy
> - He shows the whole canvas zoomed out once, at [16:14](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=974s). The layout is taken from that frame; each screenshot's content from the moments he zooms in on it. The few blue recap marks he adds after 16:14 (around the Conversions API diagram, the workflow and the two funnel pages) are placed from the frames at 16:28–16:41.
> - The canvas reads in rows. **Top**: the "Facebook Pixel" logo; a cookie banner → the GoHighLevel "Head tracking code" field; the Conversions API diagram. **Second**: Events Manager → the ad set's "Conversion" settings; GoHighLevel's opportunities pipeline; the workflow "Pipeline Stage Changed → FB Conversion API". **Third**: Ads Manager (the Results column); his application page and his lead-magnet page with "Qualified Page" / "DQ Page". **Fourth**: Meta's ad-retrieval diagram; one of his static ads; three buckets "Hot → Warm → Cold". **Bottom**: "1 Campaign → 1 Ad Set → Ad 1…Ad 12"; Attribution settings; Ads Manager's Columns menu; the "Compare attribution settings" window; the "Results by attribution setting" table.
> - **What is simplified**: the screenshots are redrawn, not traced. Their text is copied where it can be read; photos, logos, icons and the chart line are drawn as simple stand-ins (the ad's photo is a labelled grey box, the course mock-up a labelled dark box, neural-network icons as small node graphs). GoHighLevel's lead cards show blank boxes in the video too (names hidden by him). The canvas's dot grid and the iPad toolbar are not copied.
> - Pen colours as in the video: green for parts 1–2, green/orange/blue for the buckets, blue for the later marks and the recap.
> - The red arrow in the Columns menu screenshot is part of his screenshot ("as you can see by my arrow over here"), not a pen mark.

> [!example]- How the board was built (order seen in the screenshots)
> | Time | What he does on the canvas |
> |---|---|
> | [0:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=30s)–[0:45](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=45s) | "Facebook Pixel" logo; zooms to the cookie banner → "Tracking & scripts / Head tracking code"; green ellipse round the head tracking code field |
> | [1:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=60s)–[1:20](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=80s) | Conversions API diagram: green ellipse round "Client Server", a green stroke from it to "facebook" ending in a V arrow, green underline under "Client Website" |
> | [1:33](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=93s)–[2:25](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=145s) | Events Manager: two green arrows (Complete registration, Submit application) and three dashes (Schedule, Lead, Qualified Call); green stars by Complete registration and Schedule |
> | [2:40](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=160s)–[3:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=210s) | Integration column: a green bracket round the two "Multiple" rows with 9.2/10 and 9.3/10; green underlines under the two "Conversions API" |
> | [3:34](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=214s)–[4:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=240s) | Ad set "Conversion" settings: ellipse round "Website", a wavy arrow down, ellipse round the conversion event "Schedule", an arrow pointing at it from below right |
> | [4:05](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=245s)–[4:28](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=268s) | Ads Manager: green ellipses round the ad set names and round Results / Cost per result |
> | [5:24](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=324s)–[6:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=360s) | His lead-magnet page: green star by "Coach or agency doing \$10k+/mo", green ✗ by the other two answers (an on-screen banner "FREE PAID ADS COURSE · LINK IN THE DESCRIPTION" shows at 5:38) |
> | [6:14](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=374s)–[7:05](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=425s) | GoHighLevel pipeline: a green curl by "Sort" and a bracket by the "New Call" column; the yellow workflow panel: a big green loop round it and an ellipse round "FB Conversion API" |
> | [7:10](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=430s)–[7:47](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=467s) | His application page: green outline round the form; writes "Qualified Page" (underlined) and "DQ Page", with two green strokes from the lead-magnet page |
> | [8:22](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=502s)–[9:08](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=548s) | Meta's diagram: two small green marks above it; the ad grid: green ellipses round "1 Ad Set", Ad 2, Ad 7 and Ad 9; writes "80% - 250" (8:56), then "\$" before 250 and "\$50" (9:08) |
> | [9:58](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=598s)–[11:04](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=664s) | Green frame round the static ad; "Hot" + green scribble in bucket 1 (10:34); orange arrow, "Warm", orange fill; blue arrow, "Cold", blue fill; a blue frame round the three |
> | [11:20](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=680s)–[11:40](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=700s) | Ad grid in blue: ellipses round Ad 2, Ad 4 (several loops), Ad 7, Ad 9; underline under "80%"; a blue X across the first column (Ad 1–4); "↑\$400" |
> | [11:57](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=717s)–[12:22](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=742s) | Blue ellipse round "Hierarchical Model" + "Ad Candidates" in Meta's diagram |
> | [12:33](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=753s)–[14:50](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=890s) | Attribution settings: a blue hook arrow, "– Clicked" by Click-through (13:34), "– Likes, comments, share" by Engage-through, an ellipse round View-through (14:01), a ↓ arrow down the left side |
> | [14:54](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=894s)–[15:13](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=913s) | Ads Manager: blue ellipse round "Columns", blue arrow to "Compare attribution settings"; compare window: an ellipse round the five options and a dash by each |
> | [15:15](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=915s)–[15:50](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=950s) | Results by attribution setting: circles round "1-day view", 427, 7 and 390; writes "10%" |
> | [16:09](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=969s)–[16:41](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=1001s) | Recap: zooms out over the whole canvas (16:14); blue ellipses round the Conversions API diagram, the workflow's "FB Conversion API", the application page and the lead-magnet page |

## 0. Intro: the pixel is the brain of your ad account ([0:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=0s))

(Camera only; no drawing in this part. The overview visual above covers it.)

- He will share **exactly how the Facebook pixel and Conversions API work**. **If you don't understand how this works, you won't get consistent results** with Facebook advertising. ([0:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=0s))
- **"The pixel itself is the brain for your ad account."** If you're **optimizing for events**, you have to understand it and **how to feed it back the right data, to essentially force Facebook to put your ads in front of the right people**. ([0:10](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=10s))
- He'll do it on his iPad. ([0:23](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=23s))

## 1. General account setup: send back only qualified data ([0:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=30s))

### 1.1 What the pixel is, and why Conversions API exists ([0:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=30s))

🟩 **Teacher's board (copy)**, part 1: the pixel logo, the cookie banner → GoHighLevel's head tracking code, and the Conversions API diagram.
![[pixel and capi - board part 1 pixel and conversions api.svg]]
Editable: [[pixel and capi - board part 1 pixel and conversions api.excalidraw]]

🟪 **My visual**: the two paths side by side.
![[pixel and capi - my visual 1 pixel vs conversions api.svg]]
Editable: [[pixel and capi - my visual 1 pixel vs conversions api.excalidraw]]

- **The pixel** is "very simply a little tiny bit of code that you put on your website": in the **header tracking** of your site, if you use **GoHighLevel, ClickFunnels, anything like that**. Every time someone **loads the page**, Facebook sees "this person opened this page", so **we know they took that action**. ([0:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=30s))
- **The problem**: "post like **2019, 2020**", **browsers got more restrictive with user data**, so results with the pixel got **worse**. **Facebook introduced Conversions API to combat that.** ([0:52](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=52s))
- **Conversions API** = **your actual website or CRM sends the data back**, so **you own the data**. E.g. they leave their information on your **ClickFunnels / GoHighLevel page**, and you send it back to Facebook. ([1:04](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=64s))
- Facebook then **looks at the pixel activity and the Conversions API to match the user**: more insight and more opportunity to find that person, **so Facebook can find more people like that person** to serve your ads to. ([1:15](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=75s))
- On the board: the diagram's labels are **Customer → Client Website → Web Browser**, **Client Website → Client Server**, **Client Server -- Conversions API → facebook**, **Web Browser -- Facebook Pixel → facebook**. He circles **Client Server** and draws its line to **facebook**, and underlines **Client Website**.

### 1.2 Events Manager: which events come from where ([1:28](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=88s))

🟩 **Teacher's board (copy)**, part 2: his Events Manager screenshot → the ad set's Conversion settings.
![[pixel and capi - board part 2 events manager and ad set settings.svg]]
Editable: [[pixel and capi - board part 2 events manager and ad set settings.excalidraw]]

🟪 **My visual**: his events, how each is sent, and his reason.
![[pixel and capi - my visual 2 events and channels.svg]]
Editable: [[pixel and capi - my visual 2 events and channels.excalidraw]]

- **Events Manager** (in Facebook) is where you **see the events sent back from both the pixel and Conversions API**. His screenshot is "Matt Shiver's Pixel" (May 29 – Jun 25, 2026). ([1:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=90s))
- His funnel's events: **PageView** (anyone loading a page that has the pixel); **Complete registration** = his **lead event** (someone opts in and is a lead); **Submit application** = someone **applies to work with his team**, and **only qualified applicants** ("I'll share in a second how to prevent the wrong people from hitting these events, which helps Facebook find the right people"); **Schedule**; **Lead**, **Qualified Call** and "a couple other events down here". ([1:45](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=105s))
- The **main optimization events he uses**: **Schedule** ("that's what I want more of") and **Complete registration**, a **qualified lead event for his opt-ins**. (Green stars on the board.) ([2:13](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=133s))
- The **Integration** column shows whether an event came from the **pixel** or **Conversions API**; **"Multiple"** = both. ([2:23](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=143s))
- **Pixel only** for **PageView**: "if the page loads, great", but he won't send back qualified data through CAPI for a page view. ([2:38](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=158s))
- **Multiple (pixel + CAPI)** for the **lead events**, because they **happen in the same session**: someone goes to your site, fills out a form and **immediately hits a thank-you page** on the next page. So **lead / complete registration and qualified application** fire the pixel. (Board: the bracket round the two "Multiple" rows, 9.2/10 and 9.3/10.) ([2:51](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=171s))
- **Conversions API only** for **Schedule** and **Purchase**: someone can **book a call and not be qualified**, or **lie on the application**, so he **only sends back qualified leads**, so Facebook optimizes for more people like that. (Board: the two underlined "Conversions API".) ([3:10](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=190s))
- The screenshot also shows, as read from it: Complete registration used by **29 ad sets**, 380 events (last received 1 hour ago); Submit application 86 (2 hours ago); Schedule used by **6 ad sets**, 59 (2 hours ago); Lead **29 ad sets**, 49 (2 days ago); Qualified Call 35 (6 days ago); Contact 24. Scores 9.2/10 and 9.3/10 sit in a column whose header is cut off ⚠️. He doesn't comment on these numbers.

### 1.3 The ad set setting that matters most ([3:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=210s))

(The Conversion settings are in board part 2 above.)

🟪 **My visual**: why the Results column is your targeting now.
![[pixel and capi - my visual 3 the results column.svg]]
Editable: [[pixel and capi - my visual 3 the results column.excalidraw]]

- Where it plays out: the **ad set settings**. You pick the **conversion location** (**Website**), the **dataset** (your pixel: "Matt Shiver's Pixel") and **the event you optimize for** (his: **Schedule**; performance goal "Maximize number of leads"). ([3:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=210s))
- **"The most important part of the entire video": whatever you optimize for is what Facebook will find you more of.** ([3:43](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=223s))
- With a **book-a-call funnel** (they apply to work with you, and so on): **optimize for Schedule**, **not for Lead or Submit application**: you want **qualified booked calls**. ([3:50](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=230s))

### 1.4 "Whatever hits the Results column is the new targeting" ([4:05](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=245s))

🟩 **Teacher's board (copy)**, part 4: Ads Manager with the ad set names and the Results column circled.
![[pixel and capi - board part 4 the results column.svg]]
Editable: [[pixel and capi - board part 4 the results column.excalidraw]]

- **Whatever hits the Results column in your ad account is the new targeting.** ([4:05](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=245s))
- **Everyone does broad targeting now**, and that's what gets the best results: you use **Meta's data points, over 65,000 per user**. Leverage that, **but withhold sending data on unqualified leads**. ([4:10](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=250s))
- If an **unqualified lead hits Results**, Facebook says **"we did a good job"**, because the goal up top is **maximizing the number of leads**. It **analyses that type of lead and "essentially does a lookalike audience off of that, kind of"**, then goes to find **more people just like that**. **Bad people in Results → your results get worse.** ([4:22](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=262s))
- That's why **DM campaigns are sometimes the hardest to optimize**: **no pixel, no Conversions API**; all you optimize for is people who **send a message** ("a whole 'nother conversation"; his channel has videos on DM ads). **You can't optimize the ads**: once they get into **"the bad pocket of people", you have to kill those ads**. ([4:44](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=284s))
- The Ads Manager screenshot is a DM campaign (ad sets named "oMessage-…", results in "Messaging conversations"; total **427**, cost per result **\$16.3…**). A tooltip in it reads "Expand the Ad Name column to let **Hyros** data fit on it."

### 1.5 Filters on your pages: pixel conditioning ([5:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=300s))

🟩 **Teacher's board (copy)**, part 5: his application page and his lead-magnet page, with "Qualified Page" / "DQ Page".
![[pixel and capi - board part 5 qualified and dq pages.svg]]
Editable: [[pixel and capi - board part 5 qualified and dq pages.excalidraw]]

🟪 **My visual**: the three filters he uses (lead magnet, application, CRM).
![[pixel and capi - my visual 4 pixel conditioning.svg]]
Editable: [[pixel and capi - my visual 4 pixel conditioning.excalidraw]]

- Sending people to a **website to become a lead or book a call** gives **much more control** than DM ads: you can **put in filters**, e.g. **a survey on your application or VSL page**, so **only qualified people get sent back to Facebook**. **"This is key."** Do it for **both application funnels and lead magnets**. ([5:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=300s))
- **His lead magnet** (his Facebook ads course): link in the description; you learn how to run ads, full setup, templates, "all that fun stuff". ([5:24](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=324s))
- It has a **pixel conditioning question**: **"Which best describes you?"**. The **pixel is sent back only for coaches and agencies doing at least six figures**. Anyone **under \$10K a month**, or **another type of business**, still **gets the same resource**, but **the pixel doesn't fire** for them, so **Facebook isn't training and learning on them**. ([5:38](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=338s))
  - On the page (as read): "Coach or agency doing \$10k+/mo" (green star), "Coach or agency under \$10k/mo" and "Other type of business" (green ✗).
- **Formula**: **broad targeting + sending back good data + really good messaging in your ads = how you scale ads in 2026.** ([6:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=360s))

### 1.6 Conversions API through a GoHighLevel workflow ([6:12](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=372s))

🟩 **Teacher's board (copy)**, part 3: GoHighLevel's opportunities pipeline and the workflow "Pipeline Stage Changed → FB Conversion API".
![[pixel and capi - board part 3 gohighlevel workflow.svg]]
Editable: [[pixel and capi - board part 3 gohighlevel workflow.excalidraw]]

- Doing even more with CAPI: if you use **GoHighLevel** ("which you guys should, this is the best software out there for this stuff"), you can **create workflows that send the Conversions API data when people meet your qualifications**. ([6:14](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=374s))
- When someone **books a call with his team**, they're **automatically added to a "New Call" column**. **His team used to review it; now AI does**: it **looks them up on the internet** and **looks at their application answers**, and based on **how it grades the application** it **moves them to "Send Pixel"** if they're a good fit, or **marks them as lost** if they're a bad fit. ([6:28](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=388s))
- His **GoHighLevel workflow**: **when the stage is changed to "Send Pixel" → the Conversions API fires and sends the data back to Facebook**. That is how CAPI **only optimizes for qualified leads**. ([6:51](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=411s))
- The screenshot: pipeline **"Schedule Pixel"**, **375 opportunities**; columns "New Call" (0 opportunities) and "Send Pixel" (375); a GoHighLevel banner "Summer of AI: Free AI is sitting unused across 133 of your sub-account(s)".

### 1.7 The pixel: separate thank-you pages ([7:06](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=426s))

(Board part 5 and my visual 4 above.)

- The pixel is just a snippet of code in your **head tracking code**, so in your **surveys and applications** people must go to **separate thank-you pages if they're a disqualified lead**. ([7:06](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=426s))
- On his application, a **disqualified** applicant gets a message: **"Thank you, our team will reach out to you."** They **aren't even redirected to a calendar**. ([7:18](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=438s))
- It's a **duplicate page**: **qualified → a "qualified" page**; **disqualified → a "DQ" page**. **The pixel event on the qualified page matches the Conversions API event** set up above. ([7:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=450s))
- **"This is the secret. This is the sauce."** If you want better leads, **only send the best-quality leads to the Results column**; Facebook will find more like them. **"That is pixel conditioning at its finest."** ([7:45](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=465s))
- His application page reads (as seen): "Online Coaches, Course Creators, & Agencies Doing \$10k-100k/mo:" · "Give Us 14 Days To Launch Facebook & Instagram Ads That Get Qualified Leads So You Can Sign 10-20+ Clients Per Month" · question "Are you an online coach, consultant, or agency owner with paying clients? \*" (Yes / No, NEXT).
- **Part 1 in one line** (his words): **make sure you only send back qualified data**; a **disqualified** person goes to a **separate page without the Schedule, Submit application or Lead event** on that thank-you page. ([8:01](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=481s))

## 2. Ad sequencing ([8:01](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=481s))

🟩 **Teacher's board (copy)**, part 6: Meta's diagram, then "1 Campaign → 1 Ad Set → Ad 1…Ad 12" with his spend notes (the blue marks belong to section 3).
![[pixel and capi - board part 6 meta algorithm and ad sequencing.svg]]
Editable: [[pixel and capi - board part 6 meta algorithm and ad sequencing.excalidraw]]

🟪 **My visual**: one ad set, many paths.
![[pixel and capi - my visual 5 ad sequencing.svg]]
Editable: [[pixel and capi - my visual 5 ad sequencing.excalidraw]]

- Second part: **Meta needs a lot of fresh creative** to **find the right creative for the right person**. (A title card "Understanding Ad Sequencing" opens the chapter.) ([8:16](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=496s))
- **An overview of their algorithm** (the Meta diagram: User Requests → Ads Corpus → Hierarchical Ad Index → Hierarchical Model → Ad Candidates; "Model/system co-design"; Meta MTIA; NVIDIA Grace Hopper platform, Grace CPU, Hopper GPU). **Users** on one side; Meta **serves them a number of ads** and **identifies patterns in which people see ads** to get the event. ([8:22](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=502s))
- Optimizing for **Schedule**, someone may need to see **ad 1, then ad 7, then ad 9 before they book**. ([8:35](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=515s))
- So you might see **ad 2 getting ~80% of the spend, a bit over KPI**: if your **target cost per call is \$200**, that one shows **\$250 per call**, while **the others show ~\$50 per call**. (Board: "80% · \$250" over Ad 2's column, "\$50" over Ad 5/Ad 9.) ([8:46](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=526s))
- Why: **that ad brings them in the door, it's the first thing they see**, and **the rest work together** to get the event you optimize for **at the ad set level**. **Ads work in sequences, and every user requires a different sequence.** ([8:59](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=539s))
- **Facebook has 65,000+ data points on its users**: "to think that you're smarter than this is silly". ([9:15](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=555s))
- **Launch with at least 5 ads per ad set**, because **sequencing happens at the ad set level**. Use it to your advantage. **Don't do 1 ad per ad set when optimizing for Schedule or Purchase**: "just not the right play". ([9:22](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=562s))
- ⚠️ He never explains the two small green marks he makes above Meta's diagram (8:30–8:38); they look like a "P" and a star.

## 3. How the pixel works when you first launch ads ([9:38](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=578s))

🟩 **Teacher's board (copy)**, part 7: his static ad and the three buckets. (The blue marks on the ad grid from this section are in part 6 above.)
![[pixel and capi - board part 7 static ad and buckets.svg]]
Editable: [[pixel and capi - board part 7 static ad and buckets.excalidraw]]

🟪 **My visual**: the fatigue curve and the mistake he warns about.
![[pixel and capi - my visual 6 hot warm cold.svg]]
Editable: [[pixel and capi - my visual 6 hot warm cold.excalidraw]]

- "A whole other level." Recap of the order: part 1 was **general account setup, only sending back qualified data**; part 2 **ad sequencing to get the pixel event to fire**; now, **what happens when you launch ads**. (Title card: "How the pixel works when you first launch ads".) ([9:38](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=578s))
- You'll **always get the best results at the start**; over time **ads fatigue and get worse results**. ([9:53](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=593s))
- With a **static ad** like his (on the board: "Dr. Matt Shiver · Ad: We're looking for 5 online coaches doing \$10k+ per month who want to scale in 2026 without relying only on organic content", image text "If you're an online coach doing \$10k-50k/mo… I want to make your ads.", headline "Want to Scale With Ads in 2026?", Learn more): at launch Facebook says **"this is the pixel event you selected, this is the creative you've given us"**, and **finds the hottest people first**. ([10:02](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=602s))
- **Hot bucket** = your hot leads: really good results right away, because it finds **the most prime people for this ad**. ([10:11](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=611s))
- Then **cost per result starts going up**: you've gone from a very hot bucket to a **warm bucket**, people a bit colder to you. It keeps serving them **until enough spend says "we haven't found anybody else over here"**. ([10:26](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=626s))
- Then a **colder audience**, the **cold** bucket: same again, it's slow. ([10:45](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=645s))
- In time the ad **doesn't work anymore**, really because **it has gone through all the people it could serve and get your result from at a good cost per lead**. ([10:50](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=650s))
- With **many ads in an ad set**: the ad that **soaked up 80% of the spend** stops working, and **Facebook finds a new ad to soak up the spend** and runs the same process; there's **one ad taking most of the spend and a couple of others still performing well**. ([11:03](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=663s))
- **Your job: don't kill these ads.** The trap: "ads **9 and 7 just crush**, I'll **kill all the top-of-funnel ads** and **scale the bottom-of-funnel ads**". Then those ads, which were "picking people off", suddenly go to **\$400 cost per call** and "I don't get it". **The ads were working as an ecosystem**, through the sequencing shown above. (Board: the blue X over the first column, "↑\$400".) ([11:20](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=680s))
- **Every person needs a different sequence**: some need **an offer, then case studies, then an educational video**; others **the educational video first, then social proof, then the direct offer**. **Meta's algorithm accounts for that**; play into it. (Board: the blue ellipse round "Hierarchical Model" and "Ad Candidates".) ([11:53](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=713s))
- **Don't think you're smarter or try to outbid it**: **"billions of dollars have gone into this algorithm. You're not smarter than it."** ([12:12](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=732s))

## 4. Attribution settings ([12:20](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=740s))

### 4.1 The three settings and what he turns off ([12:20](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=740s))

🟩 **Teacher's board (copy)**, part 8: the ad set's Attribution settings with his notes.
![[pixel and capi - board part 8 attribution settings.svg]]
Editable: [[pixel and capi - board part 8 attribution settings.excalidraw]]

🟪 **My visual**: each setting, what it counts, and his choice.
![[pixel and capi - my visual 7 attribution settings.svg]]
Editable: [[pixel and capi - my visual 7 attribution settings.excalidraw]]

- The last pixel topic, "really important too": **attribution settings**, **probably one of the most overlooked settings** for understanding how the pixel works. ([12:20](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=740s))
- **Where**: in your **ad set settings, at the bottom** (he says "at the bottom of the top" ⚠️), a section **"Attribution settings"**, a **"see more"** window. Click it: **three options: click-through, engage-through ("engage view") and view-through**. ([12:33](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=753s))
- **Extremely important, especially with a big organic presence**: Facebook **often over-credits its performance**, often **because of your attribution settings**. For **accurate data** and for Facebook to **optimize for the right people**, set them up right. ([12:47](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=767s))
- **Click-through** (on screen: **7 days**): anybody who **clicked on an ad in the last 7 days and then took the action** you optimize for → Facebook takes credit. E.g. optimizing for a booked call: they **click an ad, maybe DM you, then book** → still credited. **He's fine with that**: "they did have to click on the ad". (Board: "– Clicked".) ([13:07](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=787s))
- **Engage-through** (on screen: **1 day**): **likes, comments and shares**; they engaged, then **took the action within one day** → credited. **Fine too**: it contributed to the event. (Board: "– Likes, comments, share".) ([13:26](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=806s))
- **He keeps both of these on most of the time.** ([13:45](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=825s))
- **View-through** (on screen: **1 day**) is **where over-crediting happens a lot, especially with a big brand**: the ad just **popped up in their feed and they viewed it**. ([13:48](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=828s))
- Example: a big social presence where **you get a new follower, DM them, and they book a call**. If you run a **book-a-call funnel on top of a follower ad**, the **follower ad may really have generated the booking**, but **Facebook takes credit**. Leave it on and **you optimize for the wrong actions with the wrong intent**. ([14:00](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=840s))
- He wants his ads optimized for people who **click, or like / comment / share, then act**, not people the ad merely appeared to. **For most people, he turns view-through off.** ([14:17](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=857s))
- **Exception**: **no booked calls**: **zero, maybe one booked call per day** → **keep it on**, since it **still helps train the pixel** for that type of person. ([14:31](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=871s))
- Otherwise, if he's **scaling, spending more than \$500 a day, it's off**. ([14:40](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=880s))

### 4.2 How to check what Facebook is taking credit for ([14:46](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=886s))

🟩 **Teacher's board (copy)**, part 9: Ads Manager's Columns menu and the "Compare attribution settings" window.
![[pixel and capi - board part 9 columns menu and compare dialog.svg]]
Editable: [[pixel and capi - board part 9 columns menu and compare dialog.excalidraw]]

🟩 **Teacher's board (copy)**, part 10: the "Results by attribution setting" table with his circles and "10%".
![[pixel and capi - board part 10 results by attribution setting.svg]]
Editable: [[pixel and capi - board part 10 results by attribution setting.excalidraw]]

🟪 **My visual**: the steps, and his DM-ads numbers as bars.
![[pixel and capi - my visual 8 compare attribution.svg]]
Editable: [[pixel and capi - my visual 8 compare attribution.excalidraw]]

- "If you've never turned that thing on or off, let me see if Facebook is taking credit for ads it shouldn't." ([14:46](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=886s))
- In Ads Manager (he says "ad set settings") there's a **Columns** section up top: click **Columns → "Compare attribution settings"** ("as you can see by my arrow over here": the red arrow in his screenshot). ([14:54](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=894s))
- The **"Compare attribution settings"** window lists **1-day click, 7-day click, 28-day click, 1-day view, 1-day engagement**. **Tick all of them**, "that's fine". (The window also has "Apple SKAdNetwork – App ads only" and an advanced "Incremental attribution" option, which he doesn't mention.) ([15:05](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=905s))
- Then **all these columns populate**. "This is the same exact one they showed you before" (the same DM campaign as in 1.4; the total of **427** matches). ([15:12](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=912s))
- **DM ads** are historically **harder to track, harder to optimize for, and have the most one-day-view conversions**: someone **sees your ad but came in from another source**, and Facebook takes credit. ([15:20](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=920s))
- His numbers (the "1-day view" campaign row, he says): **427 messages overall**; **"almost 10%" counted by view-through** (the table shows **37**, about 9%); **7 from liking, commenting and sharing**; **"about 390" from actually clicking** (table: 1-day click **365**, 7-day click **390**, 28-day click **424**) ⚠️. ([15:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=930s))
- **If Facebook is over-crediting a lot of your ads, this is why**: go back to **attribution settings at the ad set level** and **turn view-through off**. Then you only optimize the pixel for people who **actually click the ad, or like, comment and share, and then take the action**. ([15:47](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=947s))
- **"Most people don't do this, but it's a massive unlock."** ([16:04](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=964s))

### 4.3 His summary of the whole video ([16:06](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=966s))

(He zooms out over the whole canvas while saying this and adds the blue recap circles; see the full board copy and the overview visual at the top.)

- **The pixel is the code on the page, the cookie**: when the page loads, it sends data back to Facebook. **Cookies aren't as good anymore**, that's why **Conversions API** was created, and why **GoHighLevel lets you send data back through this workflow action**. ([16:09](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=969s))
- **Optimize only for qualified leads**: only send back that great data **by using forms like this in your funnels**. ([16:30](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=990s))
- **Understanding how the pixel works as a whole** is extremely important when **deciding when to cut ads and when to scale ads**. ([16:38](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=998s))

## 5. Outro: his free paid-ads course ([16:47](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=1007s))

🟪 **My visual**: the two plugs in the video.
![[pixel and capi - my visual 9 course.svg]]
Editable: [[pixel and capi - my visual 9 course.excalidraw]]

- For people **newer to ads** who want to **run ads the right way**: a **complete mini course**, start to finish, on **how to launch and scale ads in 2026 and beyond**; link in the description. ([16:47](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=1007s))
- It covers **campaign structure** and **the KPIs you need to know**; it's **for lead-generation businesses** and **comes with a bunch of templates**. ([17:03](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=1023s))
- (Camera only; no drawing. Earlier, at [5:24](https://www.youtube.com/watch?v=gE_PkpuYPEM&t=324s), he plugs the same course's opt-in page as his pixel-conditioning example.)

---

> [!warning] Unclear spots (marked ⚠️ above)
> - **Events Manager's score column**: its header is cut off at "Ev…" in every frame (9.2/10, 9.3/10 sit under it); probably Event Match Quality, not confirmed on screen.
> - **"about 390 and 90 came in"** (15:47): garbled in the captions. The table shows 365 for 1-day click and 390 for 7-day click; he likely means the 7-day click figure.
> - **"almost 10%"** (15:36): the table's 37 of 427 is 8.7%.
> - **"at the bottom of the top"** (12:35): as captioned; he means near the bottom of the ad set settings.
> - **The two small green marks** above Meta's diagram (8:30–8:38): never explained; a "P"-like stroke and a star.
> - **28-day click, first two rows**: always behind his camera circle; shown as "[hidden]" in the copy.
> - **The compare window's description** is partly covered by his pen ("Selecti[…] this tool are fo[…]orting only and do not change ad optimization"); copied as far as it can be read.
> - **Truncated values** in Ads Manager (cost per result "\$21.5…", "\$28.9…", "\$16.3…", impressions "53,78…") are cut off in the screenshot itself.
> - **"Hyros"**: the dark overlay columns in his Ads Manager screenshots come from that tool ("let Hyros data fit"); he doesn't mention it.
> - **Chapter title cards** at 12:30 and the closing seconds (17:15–17:22) were not screenshotted; their text is inferred from the chapter names.

> [!example]- Every point in the video, in order, and where it is in this note
> | Time | Point | Where |
> |---|---|---|
> | 0:00 | Video shows exactly how the pixel and CAPI work; without it, no consistent results | 0 |
> | 0:10 | Pixel = the brain of the ad account; feed it the right data to force Facebook to show ads to the right people | 0, overview |
> | 0:23 | He'll use his iPad | 0 |
> | 0:30 | Pixel = tiny code in the header tracking (GoHighLevel, ClickFunnels); every page load is seen | 1.1, board part 1 |
> | 0:52 | Since 2019–2020 browsers restrict user data → worse pixel results → Facebook introduced CAPI | 1.1, visual 1 |
> | 1:04 | CAPI: your website or CRM sends the data; you own it | 1.1 |
> | 1:15 | Facebook matches pixel + CAPI to the user → finds more people like them | 1.1, visual 1 |
> | 1:30 | Events Manager shows events from pixel and CAPI | 1.2, board part 2 |
> | 1:45 | His events: PageView, Complete registration (lead), Submit application (qualified applicants), Schedule, Lead, Qualified Call, others | 1.2, visual 2 |
> | 2:04 | He'll show how to keep the wrong people from hitting events | 1.2 (→ 1.5, 1.7) |
> | 2:13 | Main optimization events: Schedule and Complete registration | 1.2, visual 2 |
> | 2:23 | Integration column: pixel, CAPI or Multiple | 1.2 |
> | 2:38 | PageView pixel only, and why | 1.2, visual 2 |
> | 2:51 | Lead events on Multiple because they happen in the same session (form → thank-you page) | 1.2, visual 2 |
> | 3:10 | Schedule and Purchase on CAPI only: unqualified bookings, lying applicants | 1.2, visual 2 |
> | 3:30 | Ad set: conversion location Website, dataset, event | 1.3, board part 2 |
> | 3:43 | Most important point: what you optimize for is what Facebook finds more of | 1.3, visual 3 |
> | 3:50 | Book-a-call funnel → optimize for Schedule, not Lead / Submit application | 1.3, visual 3 |
> | 4:05 | The Results column is the new targeting | 1.4, board part 4, visual 3 |
> | 4:10 | Broad targeting wins; 65,000+ data points per user; withhold unqualified data | 1.4 |
> | 4:22 | Unqualified lead in Results → "we did a good job" (max leads) → lookalike-ish → worse results | 1.4, visual 3 |
> | 4:44 | DM campaigns hardest: no pixel / CAPI; can't optimize; kill ads in a bad pocket; his DM videos | 1.4, visual 3 |
> | 5:00 | Website funnels give control: filters, surveys on application / VSL page; for both funnels and lead magnets | 1.5, visual 4 |
> | 5:24 | Lead magnet plug: Facebook ads course, setup, templates | 1.5, 5 |
> | 5:38 | Pixel conditioning question: pixel only for coaches / agencies at six figures; others get the resource, no pixel | 1.5, board part 5, visual 4 |
> | 6:00 | Broad targeting + good data + good messaging = how you scale in 2026 | 1.5, overview |
> | 6:14 | GoHighLevel ("the best software"): workflows send CAPI when people qualify | 1.6, board part 3 |
> | 6:28 | Booked call → New Call column → AI (used to be his team) looks them up and grades the application → Send Pixel or Lost | 1.6, visual 4 |
> | 6:51 | Stage changed to Send Pixel → CAPI fires | 1.6, board part 3 |
> | 7:06 | Pixel: disqualified leads need separate thank-you pages | 1.7, board part 5 |
> | 7:18 | DQ message "Thank you, our team will reach out to you", no calendar | 1.7, visual 4 |
> | 7:30 | Duplicate pages: qualified page vs DQ page; pixel event matches the CAPI event | 1.7, board part 5 |
> | 7:45 | "The secret, the sauce": only the best leads to Results; pixel conditioning at its finest | 1.7, visual 4 |
> | 8:01 | Recap of part 1: only qualified data; DQ page without Schedule / Submit application / Lead event | 1.7 |
> | 8:16 | Meta needs lots of fresh creative to match creative to person | 2 |
> | 8:22 | Meta's algorithm overview; serves users ads and finds patterns | 2, board part 6 |
> | 8:35 | Example sequence: ad 1 → ad 7 → ad 9 → book | 2, visual 5 |
> | 8:46 | Ad 2 takes 80% of spend at \$250 vs \$200 KPI; others ~\$50 | 2, board part 6, visual 5 |
> | 8:59 | First ad brings them in the door; the rest work together at ad set level; every user a different sequence | 2, visual 5 |
> | 9:15 | 65,000+ data points: thinking you're smarter is silly | 2 |
> | 9:22 | At least 5 ads per ad set; never 1 ad per ad set for Schedule / Purchase | 2, visual 5, overview |
> | 9:38 | Recap of parts 1–2; now launch behaviour | 3 |
> | 9:53 | Best results at launch, then fatigue | 3, visual 6 |
> | 10:02 | Static ad: Meta takes your event + creative and finds the hottest people first | 3, board part 7 |
> | 10:11 | Hot bucket: best results | 3, board part 7, visual 6 |
> | 10:26 | Cost per result rises: warm bucket until spend finds nobody else | 3, visual 6 |
> | 10:45 | Then cold | 3, visual 6 |
> | 10:50 | Ad stops working: it has reached everyone it could at a good cost per lead | 3, visual 6 |
> | 11:03 | Many ads: the 80% ad fades and another takes most of the spend | 3, visual 6 |
> | 11:20 | Don't kill top-of-funnel ads to scale ads 9 and 7 → \$400 cost per call; ecosystem | 3, board part 6, visual 6 |
> | 11:53 | Every person needs a different sequence (offer → case studies → education; education → social proof → offer) | 3, visual 6 |
> | 12:12 | Don't outthink or outbid it; billions of dollars in the algorithm | 3, visual 6 |
> | 12:20 | Attribution settings: one of the most overlooked | 4.1 |
> | 12:33 | Where: ad set settings, near the bottom, "see more"; click-through, engage-through, view-through | 4.1, board part 8 |
> | 12:47 | Facebook over-credits, especially with big organic presence; set it right | 4.1, visual 7 |
> | 13:07 | Click-through 7 days: clicked then acted (even via DM); fine | 4.1, visual 7 |
> | 13:26 | Engage-through 1 day: like / comment / share then acted; fine | 4.1, visual 7 |
> | 13:45 | Keeps both on | 4.1, visual 7 |
> | 13:48 | View-through: over-crediting, big brands; ad just appeared in feed | 4.1, visual 7 |
> | 14:00 | Follower ad → DM → booked call example; wrong actions, wrong intent | 4.1, visual 7 |
> | 14:17 | Turns view-through off for most people | 4.1, visual 7 |
> | 14:31 | Exception: 0–1 booked calls a day → keep on (trains pixel) | 4.1, visual 7 |
> | 14:40 | Scaling over \$500 a day → off | 4.1, visual 7 |
> | 14:46 | How to check if Facebook takes undue credit | 4.2 |
> | 14:54 | Columns → Compare attribution settings (his arrow) | 4.2, board part 9, visual 8 |
> | 15:05 | Options 1-day click, 7-day click, 28-day click, 1-day view, 1-day engagement; tick all | 4.2, board part 9, visual 8 |
> | 15:12 | Columns populate; same DM campaign as before | 4.2, board part 10 |
> | 15:20 | DM ads: hardest to track / optimize, most 1-day-view conversions | 4.2, visual 8 |
> | 15:30 | 427 messages, ~10% view-through, 7 engagement, ~390 clicks | 4.2, board part 10, visual 8 |
> | 15:47 | Over-crediting → turn view-through off at ad set level | 4.2, visual 8 |
> | 16:04 | Most people don't do it; massive unlock | 4.2 |
> | 16:09 | Summary: pixel = code / cookie; cookies weaker → CAPI; GoHighLevel workflow | 4.3, overview |
> | 16:30 | Summary: only qualified leads via forms | 4.3, overview |
> | 16:38 | Summary: understand the pixel to decide when to cut / scale | 4.3, overview |
> | 16:47 | Mini course for newer advertisers: launch and scale in 2026 | 5, visual 9 |
> | 17:03 | Covers campaign structure, KPIs, lead-gen businesses, templates | 5, visual 9 |
