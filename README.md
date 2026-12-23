# ArachnAI

ArachnAI is a watchlist-based aggregator that surfaces hackathons in and around Cebu that university students can actually join, shown on a month calendar and a filterable list. 

## Goal
ArachnAI aggregates hackathons in and near Cebu and surfaces the ones university students can realistically join.
• Primary user: university students in Cebu, across all disciplines, not only CS/IT.
• Job it does: answers “which hackathons can I join soon, and how do I sign up?” without the student hunting across Facebook, Luma and campus boards.
• Core output: a month calendar plus a filterable list, each event showing date and time, venue, format, genre, accessibility and source links.
## Scope and design principles
• Not limited to CS/IT. Covers all hackathon genres (AI, Web3, civic, agri and more).
• Student access is the core filter, treated as its own dimension, not a genre.
• Virtual and remote events are included and treated as first-class, because they are the lowest-cost way for a student to join.
• Geography: Cebu metro (Cebu City, Mandaue, Lapu-Lapu/Mactan) plus remote events open to Filipinos. Wider Visayas is optional.
• Two surfaces over one dataset: a month calendar and a filterable list.
• Honesty over completeness: a missing fact is flagged, never hidden or guessed.
## Sourcing strategy: watchlist, not crawler
A fixed watchlist of about 5 event platforms plus about 10 recurring organizers covers the real Cebu scene and stays maintainable.
A general web crawler is rejected on purpose: it is high-maintenance, drags in SEO and AI-generated filler, and still misses Facebook-only events.
• Prefer feeds (ICS, RSS, JSON) over HTML parsing wherever a source offers them.
• Use local tech news only to discover new organizers, then add them to the watchlist. This feedback loop keeps coverage current without a crawler.
## Data sources
Three tiers. Scrape Tier 1 first; it has the cleanest structured data.
Tier	Source	What it gives	Ingestion
1	Luma	Strongest signal for current Cebu tech events	Check JSON/API first, else parse HTML
1	GDG Community	Google Developer Group and on-campus student hackathons	HTML
1	MLH	Student hackathons; exposes .ics calendar feeds	ICS feed (easiest ingestion)
1	dev.events	Pre-filtered Cebu developer-event listings	HTML
1	Devpost, hackathon.com	Virtual and global events with city/country filters	HTML/API
2	DEVCON Philippines	Largest PH dev community; recurring hackathons	Organizer page
2	IBPAP “Can You HackIT”	Recurring student hackathon piloted in Cebu	Organizer / news
2	CCCI / The Sandbox Foundation	Cebu Solutionsfest, civic open-innovation	Organizer / news
2	Universities: CIT-U, UC, USC, CTU, Silliman	Campus-hosted and student-org hackathons	HTML (inconsistent)
2	Web3: Web3 Cebu, Ethereum PH, ICP Hub PH (BitPinas curates)	Blockchain hackathons open to Filipinos	Organizer / curated list
2	Meetups: PizzaPy, TechTalks.ph	Early-warning announcements before formal pages	Meetup
3	SunStar Cebu, Cebu Daily News, philstartech.com	Discovery of new organizers (reports after the fact)	Read to find organizers, not for upcoming events
## Two-axis classification
Genre and Accessibility are independent axes. Every hackathon has both. Key rule: “student-accessible” is not a genre, because a student can join an AI, Web3 or civic hackathon alike; it cuts across all genres.
### Axis 1 
Genre (controlled vocabulary, multi-select). Tag by keyword against a fixed list, no free text:
• AI / Data
• Web3 / Blockchain
• Fintech / Payments
• Civic / Social impact / Govtech
• Agri / Sustainability / Energy
• Health
• Domain-specific (e.g. PropTech, tourism)
• Open / General innovation
• Open source
### Axis 2 
Accessibility (the core filter). Four sub-fields, each a filter because an event can pass one and fail another:
• Student eligibility: yes / no / unknown (default view includes yes and unknown)
• Skill level: beginner / intermediate / advanced / unknown
• Cost: free / paid / unknown
• Format: in-person / hybrid / remote
## Data schema
One record per hackathon. Genre is cheap keyword tagging; accessibility fields are inferred and often unknown.
Field	Type	Notes
title	text	Event name
start / end	datetime	For calendar placement and sorting
time_display	text	Human-readable time, or “TBA”
venue	text	Place name, or “Virtual” / “TBA”
city	text	Cebu City, Mandaue, Lapu-Lapu, or “Remote”
format	enum	in-person / hybrid / remote
genre_tags	list	From controlled vocabulary, multi
student_eligible	enum	yes / no / unknown
skill_level	enum	beginner / intermediate / advanced / unknown
cost	enum	free / paid / unknown
organizer	text	Hosting body
sources	list	One or more {name, url}; merged on dedup
dedup_key	text	Fuzzy key: title + date + organizer
last_seen	datetime	For staleness checks
## Tech stack and pipeline
### Stack. Python; httpx + selectolax for static pages; Playwright only where a page needs JS; SQLite for storage; a daily cron job or GitHub Actions for scheduling. Keep it boring; avoid Scrapy/Airflow/Postgres until scale demands them.
### Pipeline.
1.  Discovery — pull event lists from Tier 1 feeds/pages and Tier 2 organizer pages.
2.  Enrichment — follow each event page for venue, format and cost; degrade to “unknown” on failure rather than dropping the event.
3.  Normalize — geofilter to Cebu metro plus remote-open-to-PH; map genres to the controlled vocabulary; infer accessibility.
4.  Dedup — fuzzy-match title + date + organizer across sources; merge source links into one record.
5.  Store — write to SQLite.
6.  Serve — the calendar and list UI read from the DB, or from a static JSON export.
Handling unknowns and data quality
• Show-but-flag: events with unknown fee, format or eligibility are shown with a clear “unknown” marker, never dropped. Hiding them would recreate a false impression of completeness.
• Dedup: the same event across Luma, a campus page and news is one record; match on fuzzy title + date + organizer.
• Accessibility inference: university- or student-org-hosted events default to student-eligible; keyword signals include “students”, “undergraduate”, “campus” and “beginner”.
• Maintenance: the watchlist and organizer list go stale and need periodic manual refresh. Treat it as a recurring task, not one-time setup.
Legal, ToS and the Facebook problem
• Do not scrape Facebook. It is the richest source for PH local events but violates ToS, is heavily bot-detected and risks account bans. Rely on Luma, GDG and MLH, where PH organizers increasingly cross-post.
• Respect robots.txt and rate limits; prefer official feeds and APIs over scraping.
• Treat aggregator and SEO pages skeptically. AI-generated “Cebu hackathon” filler with invented statistics exists; whitelist trusted sources instead of trusting search results.
## UI requirements
Theme. Comic-book / pop-art: halftone dot textures, bold black ink outlines, chromatic-split (glitch) text, tilted comic-panel cards, glitch hover states. Palette: #0D0D0D ink black, #E62429 crimson, #00E5FF cyan, #FF007F magenta. No Spider-Verse characters, logos or other IP — style only.
Views. Two surfaces over one dataset:
• Month calendar: days with events are marked; clicking a day shows that day’s events.
• List: the same events, with both filter axes integrated.
Event card (information up front). Each card states, without a click: date and time, venue, Format, genre tags, accessibility badges (student / skill / cost), and source links that open the original page. “Format” replaces the vague word “type” and takes the values In-Person / Hybrid / Remote.
Sources. A visible panel lists the monitored platforms with links, and every event links out to where its information came from.
## Roadmap and open questions
### Roadmap.
1.  MVP: Tier 1 feeds (MLH ICS, Luma, dev.events) plus a manual Tier 2 list, into a DB, shown on the calendar and list.
2.  Add enrichment, dedup and accessibility inference.
3.  Add Tier 2 organizer scrapers and the news-driven discovery loop.
4.  Optional: notifications, deadline sorting, saved filters.
### Open questions.
• Primary sort: by registration/submission deadline or by event date? Deadline is more useful for students who must not miss sign-up windows; event date is simpler for a calendar.
• Geographic edge: Cebu metro only, or wider Visayas?
• Who owns the recurring watchlist refresh?
