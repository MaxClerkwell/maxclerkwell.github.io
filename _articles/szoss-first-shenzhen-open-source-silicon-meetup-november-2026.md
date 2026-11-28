---
title: "SZOSS: The First Open Source Silicon Meetup in Shenzhen"
date: 2026-11-28
author: "Stephan Bökelmann"
description: "On 11 November 2026 about 60 people met at Chaihuo Maker Space for the first Shenzhen Open Source Silicon Meetup, organised by Outerfab. Four talks, my case for why chips will follow the path PCBs took, and what comes next."
tags: [outerfab, open-source-silicon, chip-on-board, wire-bonding, shenzhen, conferences]
keywords: "SZOSS, Shenzhen Open Source Silicon Meetup, Outerfab, open source silicon, chip-on-board, wire bonding, wafer.space, Tiny Tapeout, ECOS, Chaihuo Maker Space, open PDK, post-fab, open.cob.json"
image: /assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-speakers-group.jpg
last_modified_at: 2026-11-28
mentions_ids: [https://outerfab.com/#org, https://saladss.github.io/#person, https://outerfab.com/#giovanni-schirinzi]
event:
  name: "1st Shenzhen Open Source Silicon Meetup (SZOSS)"
  start_date: 2026-11-11
  end_date: 2026-11-11
  url: https://outerfab.com/events/szoss/
  location: "Chaihuo Maker Space"
  city: "Shenzhen"
  country: "CN"
  role: performer
video:
  id: CRgy7CCTq9k
  name: "Stephan Bökelmann | SZOSS 2026 | Shenzhen Open Source Silicon Meetup"
  description: "My 20-minute talk on chip-on-board and wire bonding at the first Shenzhen Open Source Silicon Meetup, recorded by Outerfab."
  upload_date: 2026-11-28
---

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-speakers-group.jpg" alt="The four SZOSS speakers standing in front of the projected SZOSS logo: Biwei Xie in a black RISC-V T-shirt, Tim Ansell in a brown owl T-shirt, Stuart Childs in a pink T-shirt making a peace sign, and Stephan Bökelmann in a grey T-shirt" width="1600" height="1066" style="max-width:100%;">
  <figcaption>The four speakers, from left: Biwei Xie, Tim Ansell, Stuart Childs and me. Photo: Outerfab.</figcaption>
</figure>

On Wednesday 11 November 2026 we held the **first Shenzhen Open Source Silicon Meetup**, SZOSS for short (深圳开源芯片交流会). About 60 people came to the Chaihuo Maker Space in Nanshan for an afternoon of talks and conversation about open tools, open PDKs, shared tapeouts and the hardware that turns a bare die into something you can hold. A disclosure first: I am a co-founder of [Outerfab](https://outerfab.com), the company that organised it, so this is not a neutral report. It is my account of an evening I am very happy about.

The reason it matters to me is simple. Shenzhen has the best hardware community in the world, and until now it had no regular place for open-source silicon. SZOSS is meant to become exactly that. The plan is to repeat it roughly every three months.

## Why chips are about to get easier to order

Today the market for open-source silicon is tiny. There are very few open PDKs and very few individual customers. I think that will change, and it is worth saying why, because it is the reason Outerfab exists.

Look at what happened to printed circuit boards. Cheap, easy-to-use manufacturers such as JLC, together with the open-source work of KiCad, made PCBs roughly 100 times cheaper than they used to be. That is my own estimate, not a measured figure, but it matches what I have seen over the years: a board that was once a project in itself is now an order form.

I expect the same thing for chips, driven by the same three ingredients: open toolchains, open PDKs and more multi-project wafer runs (MPWs). [wafer.space](https://wafer.space) and [Tiny Tapeout](https://tinytapeout.com) have shown over the past years that this works. What is still missing is the part after the foundry. A wafer arrives, and then someone has to thin it, dice it, bond it onto a board, test it and ship it.

That is the problem we are going after at Outerfab. We do post-fab processing for small silicon batches: known-good die sourcing, wafer dicing, chip-on-board wire bonding, testing, kitting and fulfilment, and launch support on Crowd Supply. We are based in Shenzhen, run by Europeans, and we have the local contacts to get this done. The goal is that ordering your own chip becomes as easy as ordering your own board.

Some numbers, again from my own experience and not from a price list: post-processing for a single chip can cost around 15 USD today. We have set ourselves the target of reducing that by a factor of ten. I will report back on how that goes.

## The evening

The format was relaxed. People arrived, talked, and looked at the demo tables first. Then came the four talks, and afterwards there was beer and pizza and some really good conversations.

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-audience.jpg" alt="The audience at SZOSS seen from behind, seated in the Chaihuo Maker Space while a speaker in a brown T-shirt stands next to a projected slide about Xiaomi, Alibaba and SMIC" width="1600" height="1066" loading="lazy" style="max-width:100%;">
  <figcaption>A full room in the Chaihuo Maker Space. Photo: Outerfab.</figcaption>
</figure>

All four talks were recorded and are on the [Outerfab YouTube channel](https://www.youtube.com/@outerfab):

- **[Tim Ansell](https://x.com/mithro), founder of [wafer.space](https://wafer.space).** At Google, Tim helped bring the SkyWater SKY130 open PDK and the Open MPW shuttle programme to the community, and he started SymbiFlow, now F4PGA. His talk covered the open-silicon stack and how wafer.space is extending access to real fabrication. [Watch the talk](https://www.youtube.com/watch?v=V2qjnuvt1fE).
- **Biwei Xie, Associate Professor at the Institute of Computing Technology, Chinese Academy of Sciences.** Biwei leads [ECOS Open Silicon](https://x.com/openecos), a roadmap that spans open-source EDA, IP, PDKs, tapeout services and talent development. One of his slides set the goal of designing a game console with open-source EDA and IP, correctly, quickly and automatically. [Watch the talk](https://www.youtube.com/watch?v=8wMvwNlH5c0).
- **[Stuart Childs](https://x.com/sc_r), my co-founder at Outerfab,** who is also Production Manager at Tiny Tapeout and chip-on-board packaging lead at wafer.space. Stuart coordinates everything that happens between a submitted design and a working chip on someone's desk. [Watch the talk](https://www.youtube.com/watch?v=cqfpVFFhSKg). You can find more about him on [his own site](https://saladss.github.io/).
- **Me,** with a talk on wire bonding and chip-on-board. More on that below.

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-conversations.jpg" alt="Garfield in a brown polo shirt talking with Stuart Childs in a pink T-shirt and Giovanni Schirinzi in a navy shirt in the entrance area of the Chaihuo Maker Space" width="1600" height="1066" loading="lazy" style="max-width:100%;">
  <figcaption>Garfield (left) in conversation with Stuart (centre) and Giovanni (right). Photo: Outerfab.</figcaption>
</figure>

The conversations afterwards were the best part. I especially enjoyed talking with **Garfield ([@DJWZ](https://x.com/DJWZ)) from Vensa**. According to [press reports](https://yellow.com/news/vitalik-buterin-withdraws-dollar45m-in-eth-to-fund-open-source-infrastructure-projects), Vensa is a philanthropic organisation working on open silicon for security-critical applications, and Vitalik Buterin has named it among the projects he backs. People who want verifiable hardware and people who want to build chips in the open have a lot to say to each other.

## My talk: Wirebonding for the SZOSS

My 20-minute talk covered what chip-on-board is, the ways to connect a die to a board, and why wire bonding, an ultrasonic weld at room temperature, is the method that matters for small batches. It also touched on TAB, where the die is glued down and connected with a flex. The main point of the talk is in the title of one slide: **the challenge is not the bond, it is the board.** Bonding works. What goes wrong is pad geometry, clearance and a board that was never designed for it. The last part presented [open.cob.json](/posts/open-cob-json-september-2026/), which describes a chip once and generates the rest, and the extras showed design for bonding and what a bonder program looks like.

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/stephan-talk-bare-die.jpg" alt="Stephan Bökelmann in a grey T-shirt giving his talk, holding a small object in both hands; the slide behind him reads 'A bare die on a test PCB, wires fanning out to the bond fingers'" width="1600" height="1066" loading="lazy" style="max-width:100%;">
  <figcaption>Presenting the bare-die slide. Photo: Outerfab.</figcaption>
</figure>

{% include youtube-embed.html id="CRgy7CCTq9k" title="Stephan Bökelmann | SZOSS 2026 | Shenzhen Open Source Silicon Meetup" %}

The slides are public, licensed CC BY 4.0 and archived with a DOI:

- Source and PDF: [MaxClerkwell/wirebonding-for-the-szoss](https://github.com/MaxClerkwell/wirebonding-for-the-szoss)
- Citable version: [10.5281/zenodo.24369990](https://doi.org/10.5281/zenodo.24369990)

<object data="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/wirebonding-for-the-szoss-v1.0.0.pdf" type="application/pdf" width="100%" height="480" aria-label="Slides: Wirebonding for the SZOSS">
  <p>Your browser cannot display the PDF here. <a href="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/wirebonding-for-the-szoss-v1.0.0.pdf">Download the slides (PDF, 11 pages)</a>.</p>
</object>

## A busy few weeks

SZOSS was one stop on a longer trip through China. I met people at ALINX, Puzhi, Sipeed, Seeed Studio, JLC and others, and gave public talks at Nankai University, at [KiCon Asia](/posts/kicon-asia-2026-shenzhen-trip-report-november-2026/) and at SZOSS. There is more to come from this trip.

## What comes next

The next SZOSS will probably take place in February or March. Dates and registration will be on the [Outerfab events page](https://events.outerfab.com/), which is a curated, open calendar of meetups, conferences, workshops and shuttle deadlines around open-source silicon. You can subscribe to it as an [RSS feed](https://events.outerfab.com/rss.xml) so you do not miss the announcement. Registration is required because the venue is small.

<aside class="hire-cta">
  <div>
    <strong>Questions about how a chip gets from the foundry to a working board?</strong>
    Dicing, bonding, testing, packing, shipping: write to Stuart at
    <a href="mailto:stuart@outerfab.com">stuart@outerfab.com</a>, or look at what
    <a href="https://outerfab.com">Outerfab</a> offers.
  </div>
  <a href="https://outerfab.com/contact/" class="hire-cta-btn">Talk to Outerfab →</a>
</aside>
