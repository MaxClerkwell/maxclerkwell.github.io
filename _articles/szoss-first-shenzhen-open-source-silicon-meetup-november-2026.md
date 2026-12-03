---
title: "SZOSS 2026: The First Open Source Silicon Meetup in Shenzhen"
date: 2026-11-28
author: "Stephan Bökelmann"
description: "Report from the first Shenzhen Open Source Silicon Meetup (SZOSS) on 11 November 2026: four talks, about 60 attendees, my wire bonding slides and the date of the next meetup."
tags: [outerfab, open-source-silicon, chip-on-board, wire-bonding, shenzhen, conferences]
keywords: "SZOSS, SZOSS 2026, Shenzhen Open Source Silicon Meetup, open source silicon Shenzhen, Outerfab, post-fab, small volume production, chip-on-board, wire bonding, wafer.space, Tiny Tapeout, ECOS, One Student One Chip, Tim Ansell, Biwei Xie, Stuart Childs, Chaihuo Maker Space, open PDK, open.cob.json"
image: /assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-speakers-group.jpg
last_modified_at: 2026-12-03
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

It was great to see so many people who are keen on open source in one room, and I met a lot of wonderful new people. Shenzhen is always worth a trip. Now there is one more reason to come.

The reason it matters to me is simple. Shenzhen has the best hardware community in the world, and until now it had no regular place for open-source silicon. SZOSS is meant to become exactly that. The plan is to repeat it roughly every three months.

## Why chips are about to get easier to order

Today the market for open-source silicon is tiny. There are very few open PDKs and very few individual customers. I think that will change, and it is worth saying why, because it is the reason Outerfab exists.

Look at what happened to printed circuit boards. Cheap, easy-to-use manufacturers such as JLC, together with the open-source work of KiCad, made PCBs roughly 100 times cheaper than they used to be. That is my own estimate, not a measured figure, but it matches what I have seen over the years: a board that was once a project in itself is now an order form.

I expect the same thing for chips, driven by the same three ingredients: open toolchains, open PDKs and more multi-project wafer runs (MPWs). [wafer.space](https://wafer.space) and [Tiny Tapeout](https://tinytapeout.com) have shown over the past years that this works. What is still missing is the part after the foundry: turning the wafer that arrives into something you can actually use.

That is the problem we are going after at Outerfab. We bundle everything post-fab in one place to make the market more accessible, and we are the driving force behind cheaper post-processing for small-volume production. We are based in Shenzhen, run by Europeans, and we have the local contacts to get this done. The goal is that ordering your own chip becomes as easy as ordering your own board.

Some numbers, again from my own experience and not from a price list: post-processing for a single chip can cost around 15 USD today. We have set ourselves the target of reducing that by a factor of ten. I will report back on how that goes.

## The evening

The format was relaxed. People arrived, talked, and looked at the demo tables first. Then came the four talks, and afterwards there was beer and pizza and some really good conversations.

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-audience.jpg" alt="The audience at SZOSS seen from behind, seated in the Chaihuo Maker Space while a speaker in a brown T-shirt stands next to a projected slide about Xiaomi, Alibaba and SMIC" width="1600" height="1066" loading="lazy" style="max-width:100%;">
  <figcaption>A full room in the Chaihuo Maker Space. Photo: Outerfab.</figcaption>
</figure>

Between the talks there was plenty to look at. The demo tables held small boards with displays, cables and stickers, and there was a wafer in a transparent case with its dies shimmering in the light.

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-demo-table.jpg" alt="A wooden demo table with several small boards, two small monitors showing a clock and a test pattern, cables, stickers and a wafer.space sign at the table edge" width="1600" height="1066" loading="lazy" style="max-width:100%;">
  <figcaption>One of the demo tables. Photo: Outerfab.</figcaption>
</figure>

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-wafer.jpg" alt="A silicon wafer in a transparent plastic case on a wooden table; the grid of dies shimmers in green, red, blue and gold" width="1600" height="1067" loading="lazy" style="max-width:100%;">
  <figcaption>A wafer in its case, with the grid of dies catching the light. Photo: Outerfab.</figcaption>
</figure>

All four talks were recorded and are on the [Outerfab YouTube channel](https://www.youtube.com/@outerfab):

- **[Tim Ansell](https://x.com/mithro), founder of [wafer.space](https://wafer.space).** At Google, Tim helped bring the SkyWater SKY130 open PDK and the Open MPW shuttle programme to the community, and he started SymbiFlow, now F4PGA. His talk was a long journey from his first chip at Google and efabless to where open silicon stands today. [Watch the talk](https://www.youtube.com/watch?v=V2qjnuvt1fE).
- **[Biwei Xie](https://people.ucas.ac.cn/~biwei), Associate Professor at the Institute of Computing Technology, Chinese Academy of Sciences.** Biwei leads [ECOS Open Silicon](https://x.com/openecos), a roadmap that spans open-source EDA, IP, PDKs, tapeout services and talent development. He presented the One Student One Chip programme. It is super cool, and I was impressed by how he champions it in China. [Watch the talk](https://www.youtube.com/watch?v=8wMvwNlH5c0).
- **[Stuart Childs](https://x.com/sc_r), my co-founder at Outerfab,** who is also Production Manager at Tiny Tapeout and chip-on-board packaging lead at wafer.space. His talk was an exciting overview of the open silicon ecosystem. [Watch the talk](https://www.youtube.com/watch?v=cqfpVFFhSKg). You can find more about him on [his own site](https://saladss.github.io/).
- **Me,** with a talk on wire bonding and chip-on-board. More on that below.

<figure>
  <img src="/assets/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/szoss-conversations.jpg" alt="Garfield in a brown polo shirt talking with Stuart Childs in a pink T-shirt and Giovanni Schirinzi in a navy shirt in the entrance area of the Chaihuo Maker Space" width="1600" height="1066" loading="lazy" style="max-width:100%;">
  <figcaption>Garfield (left) in conversation with Stuart (centre) and Giovanni (right). Photo: Outerfab.</figcaption>
</figure>

The conversations afterwards were the best part. I especially enjoyed talking with **Garfield ([@DJWZ](https://x.com/DJWZ)) from Vensa**. According to [press reports](https://yellow.com/news/vitalik-buterin-withdraws-dollar45m-in-eth-to-fund-open-source-infrastructure-projects), Vensa is a philanthropic organisation working on open silicon for security-critical applications, and Vitalik Buterin has named it among the projects he backs. People who want verifiable hardware and people who want to build chips in the open have a lot to say to each other.

## My talk: Wirebonding for the SZOSS

My 20-minute talk was called "From bare die to working chip on a board". In short:

- **What chip-on-board is.** The shuttle dies come back after a few months, and now they have to talk to the outside world. In chip-on-board the bare die is glued directly onto the PCB and its pads are connected to bond fingers on the board. There is no package, which means cheaper, smaller and shorter connections, plus direct access to special pads and probe points. The catch: there is no standard footprint, so you design one for every chip.
- **Ways to connect die and board.** Wire bonding, TAB (tape automated bonding), flip-chip and FOPLP. Wire bonding is the one a lab or a hackerspace can actually do: a used manual bonder starts around 25k USD, a new CNC bonder costs more than 150k USD.
- **Wire bonding in one slide.** The tool presses an aluminium, gold or copper wire onto the pad and vibrates it at 60 to 140 kHz. Oxides break, clean metal meets clean metal and the atoms interdiffuse: an ultrasonic weld at room temperature. Bond force, ultrasonic power, time and cleanliness each have a failure mode on both sides, from non-stick to cratering. The details are in my earlier [wire bonding introduction](/posts/kicon-asia-2025/).
- **TAB.** Copper leads on a flexible tape connect all leads of a die in one step, without loops. That means low inductance and a low profile. The catch is tolerance: wires are placed one by one and follow the die where it really sits, while a flex has a fixed pattern, so if the die shifts, every contact misses at once. Which placement tolerance a flex can take is still an open question that has to be evaluated experimentally.
- **The challenge is not the bond, it is the board.** The data is scattered across GDS, schematic, process documents and slides, and the copies drift apart. Wire length depends on the land pattern you are trying to design. Every new chip needs its own footprint, drawn pad by pad. And a die placed 50 to 100 µm off moves every wire landing point, which stays invisible in a typical bonding plan.
- **[open.cob.json](/posts/open-cob-json-september-2026/): describe the chip once, generate the rest.** One open JSON file per die sits between the chip designer and the PCB designer. It holds the die (size, notch, pads from the GDS), the PCB (pad shapes, pads, cutouts, fiducials), the wires, the assembly and the tolerances. Tools turn a GDS or OASIS file into that description, edit and visualise it, and generate KiCad footprints for KiCad 9 and 10. It works today with gf180mcu and the wafer.space reticles. If you have a chip, run it through and tell me what broke.
- **Extras: design for bonding.** For example pad openings of at least 70 µm for a 25 µm aluminium wedge, pads on the die edge, a surface finish that matches the wire (aluminium wedge on ENIG) and a placement tolerance budget of 50 to 100 µm. Then what a bonder program looks like: every wire needs its own parameters for placement, bond and loop, all of which are already in a cob.json file, so the next step is to generate the bonder program straight from it.
- **From the lab.** Two years of hands-on bonding of HV-MAPS detector chips are the background for all of this.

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
    Outerfab is the driving force behind cheaper post-processing for small-volume
    production. Write to Stuart at
    <a href="mailto:stuart@outerfab.com">stuart@outerfab.com</a>.
  </div>
  <a href="https://outerfab.com/contact/" class="hire-cta-btn">Talk to Outerfab →</a>
</aside>
