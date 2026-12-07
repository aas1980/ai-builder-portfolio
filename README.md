# Adam Spence: AI builder case studies

What I've built since October 2026 by directing AI agents, mainly Claude Code. Every project here was
specified, decided and reviewed by me; the code and most of the drafting were done by the agents. Each
case study says what I did, what the agents did, and how the work was checked.

Live work: [sunflowerwebco.com](https://sunflowerwebco.com) · Code: [github.com/aas1980](https://github.com/aas1980)

---

## 1. Running a 25-agent AI team

**What it is:** a working AI team on Claude Code that runs my businesses and job search day to day.
It is built on **myPKA**, an existing agent framework that comes with 15 agents: an orchestrator plus
specialists for research, knowledge filing, automation, security review, QA, design and frontend.

**What I did:**
- **Hired 10 more specialists** through the framework's written hiring process: an Etsy analyst, a
  listing writer, an eBook producer, a YouTube Shorts producer, a children's fiction writer, an
  educational content writer, an Amazon Merch strategist, a Printify operator, a sales-channel
  copywriter and a job-search agent. Each hire is a role proposal, a written contract with limits,
  generated subagent definitions, and a review before it goes live.
- **Operated it daily:** 380+ logged working sessions since October 12, 2026, each ending in a written
  session log. I often run up to four orchestrator sessions in parallel on separate work.
- **Kept a security gate in front of everything outside:** no third-party script, plugin or tool runs
  until the security agent has read it and pinned a verdict to the exact version. In practice this
  blocked an unverified image-editor download, held an outside uploader that would have shared other
  people's contact details, and set conditions before my first public GitHub repos went out.

**How it's checked:** the framework's rule is "code for anything a machine could tell you got wrong".
Naming, filing, dates and quality checks run as scripts; judgment stays with the agents and me.

## 2. Sunflower Web Co.: a web design business, built and launched in a week

**What it is:** my studio for local service companies in Overland Park and Johnson County, KS.
[sunflowerwebco.com](https://sunflowerwebco.com) plus 10 sample client sites, including a 5-page site
and an 8-page site with a booking demo.

**What I did:** wrote the brief and the business facts, chose the design direction, approved each
release, and set up the business side: domain, DNS, Google Workspace email (SPF, DKIM and DMARC), a
contact form with alerts, and a verified Google Business Profile.

**What the agents did:** wrote the HTML, CSS and JavaScript, the build scripts and the check scripts.

**How it's checked:** a headless-Chrome script tests every page at four screen sizes: contrast of every
rendered text element, keyboard focus, links, page weight, and a list of "honesty words" so no fake
reviews or client counts ever ship. Nothing deploys until it passes.

Code: [sunflowerwebco-site](https://github.com/aas1980/sunflowerwebco-site) ·
[maple-main-sample-site](https://github.com/aas1980/maple-main-sample-site)

## 3. A digital product pipeline: printables, books, video and apparel

**What it is:** Brighter You Studio, my digital product line. Printable guides and workbooks on Etsy,
Kindle and paperback books on Amazon KDP, YouTube Shorts, and print-on-demand apparel.

**What I did:** picked the products and markets, approved every listing, cover and video before it went
public, and ran the numbers: ad tests at a fixed daily budget, traffic reviews, and a written "why
nothing sells" diagnosis when early sales were slow.

**What the agents did:** researched demand, wrote listing copy and manuscripts, built the files,
rendered covers and proofs, and produced the videos.

**How it's checked:** before release, every file passes automated checks: KDP cover geometry, Kindle
preview, print-area fit for apparel, and accessibility (alt text written from the actual image for 39
listing covers, read back after publishing).

## 4. Connecting the agents to real tools

The team works in the outside world through connected accounts: Etsy (shop stats and listing edits),
email, Pinterest, Facebook, YouTube, X, Netlify and GitHub. The rules I set:
- **Secrets live in one local file.** API keys are never pasted into chat, notes or logs.
- **Anything that sends, posts, publishes or spends waits for my yes.**
- **Every outward action is logged** with a receipt that can be checked afterwards.

---

## How I work

- I write the brief and make the calls. The agents do the building, and I review before anything ships.
- If a machine can check it, it's a script.
- No claim goes out that I can't back up: no invented reviews, figures or results, including in this file.

Before this I spent 20+ years running operations, including growing a retail business from about
$800K to $3M+ in revenue. That's where the habit of clear specs and checks before release comes from.
