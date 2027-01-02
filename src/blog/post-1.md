---
title: "My First Blog Post"
pubDate: 2027-01-01
description: "The inaugural post of my new dev blog!"
author: "Mark Greenwood"
image: "../assets/Mark_at_desk.jpg"
imageAlt: "Mark sitting at a desk with a laptop"
tags: ["astro", "blogging", "learning in public"]
---

Welcome! I'm finally getting this dev blog off the ground. I created this site (which I'll talk about in this post), and then I'll be writing here about topics that interest me, and hopefully my friends and colleagues as well.

## Making this site

I've spent the last several years working on web applications with React frontends and backends using TypeScript, Python, or Scala. For a while now I've been using Remix a.k.a. React Router 7 as a framework for Server Side Rendering (SSR). This was appropriate for the applications we were creating - they were data-intensive dashboards, and tracking state in the URL made sense much of the time. We had created a React app before as a SPA and manually keeping things in sync. Those challenges made "default-to-SSR" seem like a good option.

But with most of my work being on data-heavy dynamic sites, I didn't have much experience with Static Site Generation, so when I set out to create this site I did a bit of research and discovered Astro. It wasn't completely intuitive at first glance, but after going through the tutorial I quickly realized how intuitive some of the concepts after working with React on a modern framework.

So I built this site with Astro and deployed it on GitHub Pages, with DNS managed through AWS Route 53. All my commercial experience has been with folks using the AWS platform, and it was the easiest place to manage DNS for all my projects that might be deployed on different hosts (AWS, GitHub Pages, and Fly.io).

## What's next

I plan to write here about topics that interest me. As I've mentioned on my site, some of these are:

- Software design and architecture
- Product development process, design thinking, and user experience
- Math, statistics, and data analysis
- Modernizing the electrical grid

Look for more posts to come in the next few weeks!
