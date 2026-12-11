# Project: Discover San Juan Bautista

**Description:** A multi-page local guide to San Juan Bautista, California, covering its mission history, things to do, places to eat, and nearby day trips. It's for first-time visitors planning a day or weekend in town.

**Example Sites:**
- [Sonoma County – 3-Day Itinerary for First-Time Visitors](https://www.sonomacounty.com/things-to-do/three-day-itinerary-first-time-visitor/)
- [Go Calaveras](https://gocalaveras.com/category/partners-corner)
- [Wikivoyage – San Juan Bautista](https://en.wikivoyage.org/wiki/San_Juan_Bautista)

**Inspiration (Patterns Across Sites):**
- Most visitor sites share the same core sections: Things to Do, Eat & Drink, Lodging, Events, and Plan Your Trip / Getting There
- Itineraries are organized day by day, with stops for morning, lunch, afternoon, and evening
- "Top reasons to visit" lists and category lists (lodging types, restaurant types) are the most common list formats

**Key Facts:**
1. Mission San Juan Bautista was founded in 1797 as the 15th California mission, is known as the "Mission of Music," and appeared in Hitchcock's *Vertigo*.
2. San Juan Bautista State Historic Park is a historic district around the plaza that includes the Plaza Hotel, Zanetta House, Plaza Stables, and Castro-Breen Adobe.
3. The town is just off US-101 via Highway 156, which makes it an easy stop. The site will include a "Perfect Day in San Juan Bautista" itinerary.




## Page 1: Home
### Discover San Juan Bautista: History, Charm, and Adventure

Welcome to San Juan Bautista, California, a historic small town where California’s past meets the charm of a welcoming community. From the iconic Mission San Juan Bautista to the historic buildings surrounding the town plaza, this destination offers a glimpse into California’s rich cultural heritage. Whether you’re strolling through antique shops, enjoying a meal at a local restaurant, or exploring the stories behind the town’s historic landmarks, there’s plenty to discover at your own pace.

Located just off Highway 101 via Highway 156, San Juan Bautista makes an ideal destination for a day trip or a relaxing weekend getaway. Its central location also makes it a great starting point for exploring nearby parks, scenic mountain views, and California’s beautiful coastline. Whether this is your first visit or a return trip, use this guide to discover local attractions, find places to eat and stay, and plan your perfect visit.

**Explore San Juan Bautista:**
- **History & Heritage:** Visit the 1797 Mission San Juan Bautista and explore the historic plaza and its surrounding buildings.
- **Things to Do:** Browse Third Street’s shops and antique stores, discover the San Andreas Fault, and explore the town’s connection to Alfred Hitchcock’s *Vertigo*.
- **Eat & Drink:** Find local restaurants, cafés, and spots to relax and enjoy a meal.
- **Day Trips:** Venture out to Fremont Peak, Pinnacles National Park, Hollister, Gilroy, or the nearby coast.
- **Plan Your Visit:** Find travel information, lodging options, RV parks, seasonal events, and ideas for a memorable day in town.


## Page 2: About
### About Discover San Juan Bautista: Your Guide to a Historic California Town

Discover San Juan Bautista was created to help visitors experience more than just a quick stop along the highway. This historic California town offers a unique blend of heritage, local culture, small-town charm, and access to the natural beauty of the Central Coast. From the Mission and historic plaza to local businesses and nearby outdoor destinations, there are countless ways to make a visit memorable.

Our goal is to bring the best of San Juan Bautista and its surrounding region together in one convenient guide. Whether you’re planning a few hours of sightseeing, a weekend getaway, or a longer road trip, we want to make it easier to discover interesting places, support local businesses, and find experiences worth sharing. Think of this site as your starting point for exploring the town and everything just beyond it.

**What You'll Find in This Guide:**
- **Local History:** Learn about Mission San Juan Bautista, the historic plaza, and the people and events that shaped the town.
- **Local Favorites:** Discover places to eat, independent shops, antique stores, and cultural attractions.
- **Outdoor Adventures:** Find nearby destinations for hiking, sightseeing, and enjoying California's landscapes.
- **Day Trip Inspiration:** Explore nearby communities, parks, and coastal destinations that make a visit to the region even more rewarding.
- **Visitor Resources:** Get ideas for itineraries, lodging, RV parks, directions, and seasonal events to help plan your trip.
- **A Local Perspective:** Discover the stories, places, and experiences that give San Juan Bautista its distinctive character.

## AI Session Link
[Link to AI Chat](https://chatgpt.com/c/6ad64403-75ec-83e8-8a14-91aee2e43516)

## Week 4: Design & Layout
**Colors:**
- **Primary:** #A0522D
- **Accent:** #D9A441
- **Text/Background:** #f4f4f4 / #3B2A20

I didn't choose this combination. It was generated through an AI prompt from an earlier assignment. I'm intentionally not choosing to change them because I'm curious how AI's design (or lack thereof) sense will pan out.

**Font Stack:**
- **Body Font Family:** Trebuchet MS, Arial, Helvetica, sans-serif;

I don't recall the earlier assignment asking for different heading fonts from body copy fonts, so I'm just using using the same throughout the entire project. Trebuchet is a perfectly fine sans-serif that looks pretty nice.

## Week 5: Accessibility & Layout
**Why REMs instead of Pixels:**
Pixels are a fixed size. If a user bumps up their browser's default font size anything set in px just ignores them. REMs are based on the root font size, so text scales up with it.

**Box Model on the .cta-box:**
Padding adds space *inside* the box, between the border and the content making it easier to read. Margin is the space *outside* the box, and I used it to push the .cta-box away from the paragraphs above and below.

## Week 7 Engineering Notes
**Specificity Audit:**
- **Selector:** `article.card h2`
- **Specificity Score:** (0, 1, 2)

The score breaks down as 0 IDs, 1 class (`.card`), and 2 element types (`article` and `h2`). Hovering over the selector in the Styles pane of Chrome DevTools shows the same score.

**Why that score is necessary:**
My global heading rule `h1, h2` only scores (0, 0, 1), and it sets the `line-height` for every `h2` on the site. The card headings sit on top of a textured background, so they need their own color, line-height, and text-shadow. Because (0, 1, 2) is higher than (0, 0, 1), the card rule wins no matter where it sits in the stylesheet, and it only affects an `h2` that lives inside an `article.card`. Every other `h2` keeps the global style.

## Week 8 Engineering Notes
- **The "Why" Behind the Breakpoint:** 700px was found to be best entirely because of the squish test. Just above it each column is about 320px, roughly a small phone's width, so the text beside the photo stays readable. Below that it stacks.
- **Alignment Logic:** a `<ul>` comes with default top and bottom margins and about 40px of left padding. That invisible space was part of the box Flexbox was aligning, so zero out shrinks the nav to just its links and lets `align-items: center` and `gap` do the work.
- **Nesting Benefits:** the mobile default and the desktop change sit together inside of the selector, so there's no repeated selector at the bottom of the file and no second place to update.

## Week 9 Sub Pages
- The Visit page lists the Mission as the first thing to do in town but gives it only two sentences. The subpage is the deep dive.

** Subpages created in last assignment**
**I updated the second hero image in the last commit**
