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

I've spent the last several years working on web applications with React frontends and backends using TypeScript, Python, or Scala. For a while now I've been using React Router 7 in framework-mode with Server Side Rendering (SSR). This was a good choice for the applications we were creating: they were data-intensive dashboards, and our customers cared about collaborating with teammates by sharing deep links. We originally created an app as a React SPA, and dealt with manually keeping the URL in sync with client-side state. Those challenges made RR7 seem like a good option so we could treat the URL as the source of truth for most state and fetch data accordingly, only using client-side state for things that don't belong in the URL.

But with most of my work being on data-heavy dynamic sites, I didn't have much experience with Static Site Generation (SSG), so when I set out to create this site I did a bit of research and discovered Astro. It wasn't completely intuitive at first glance, but after going through the tutorial I quickly realized how intuitive some of the concepts after working with React on a modern framework.

So I built this site with Astro and deployed it on GitHub Pages, with DNS managed through AWS Route 53. All my commercial experience has been with folks using the AWS platform, and it was the easiest place to manage DNS for all my projects that might be deployed on different hosts (AWS, GitHub Pages, and Fly.io).

## What's next

I plan to write here about topics that interest me. As I've mentioned on my site, some of these are:

- Software design and architecture
- Product development process, design thinking, and user experience
- Math, statistics, and data analysis
- Modernizing the electrical grid

Look for more posts to come in the next few weeks!
