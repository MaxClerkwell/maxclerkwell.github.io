---
title: "KiCon Asia 2026 in Shenzhen: A Talk Swapped at the Last Minute and a Factory Full of Robots"
date: 2026-11-27
author: "Stephan Bökelmann"
description: "KiCon Asia 2026 in Shenzhen: why I swapped my talk for chip-on-board at the last minute, what I learned from the newest NextPCB factory (robots on the floor, a factory still under construction that already runs), and who I talked to afterwards."
tags: [kicad, conferences, chip-on-board, open-source, pcb, shenzhen]
keywords: "KiCon Asia 2026, Shenzhen, KiCad conference, chip-on-board, open.cob.json, NextPCB, Huaqiu, factory tour, wafer.space, Huaqiangbei, trip report"
image: /assets/posts/kicon-asia-2026-shenzhen-trip-report-november-2026/suited-up-at-the-lectern.jpg
last_modified_at: 2026-11-27
hire_cta: "chip-on-board or ASIC bring-up"
mentions_ids: [https://outerfab.com/#org, https://saladss.github.io/#person, https://outerfab.com/#giovanni-schirinzi, https://kathamatician.com/#person]
event:
  name: "KiCon Asia 2026"
  start_date: 2026-11-05
  end_date: 2026-11-07
  url: https://kicon.kicad.org/asia2026/
  location: "Huaqiang Plaza Hotel"
  city: "Shenzhen"
  country: "CN"
  role: performer
---

<figure>
  <img src="/assets/posts/kicon-asia-2026-shenzhen-trip-report-november-2026/suited-up-at-the-lectern.jpg" data-full="/assets/images/kicon-asia-2026-shenzhen-trip-report-november-2026/suited-up-at-the-lectern.jpg" alt="Stephan Bökelmann in a grey suit and red bow tie behind the KiCon 2026 Asia lectern on a red-carpeted stage; the screen next to him shows a coffee break slide" width="720" height="960" style="max-width:540px; margin:0 auto;">
  <figcaption>Suited up at the KiCon 2026 Asia lectern. The photo was taken before the session, with the coffee break slide still on screen, not during my talk.</figcaption>
</figure>

I was in Shenzhen again for **KiCon Asia 2026**, this time from 5 to 7 November. The conference ran at the Huaqiang Plaza Hotel, directly in Huaqiangbei, and for a KiCad conference I cannot think of a better location. The electronics markets are outside the door, the breakfast was properly good, and the lunches were even better. The mood over the whole conference was great.

<figure>
  <img src="/assets/posts/kicon-asia-2026-shenzhen-trip-report-november-2026/huaqiangbei-night-view.jpg" data-full="/assets/images/kicon-asia-2026-shenzhen-trip-report-november-2026/huaqiangbei-night-view.jpg" alt="Night view from a hotel room over Huaqiangbei in Shenzhen: the tall octagonal tower of SEG Plaza under low clouds, surrounded by lit office and residential towers" width="720" height="960" loading="lazy" style="max-width:540px; margin:0 auto;">
  <figcaption>The view from my hotel room at night: Huaqiangbei with the SEG Plaza tower.</figcaption>
</figure>

This is the third KiCon report from me in a row, so a short look back first. In 2019 I wrote [a brief trip report](/posts/kicon-2019-a-brief-trip-report/) from a much smaller event. In 2024 [KiCon Europe came to Bochum](/posts/kicon-europe-2024/), and in 2026 I wrote [the organiser's report](/posts/kicon-europe-2026-trip-report-without-the-trip/) from the same city. Last year I stood on the stage in Shenzhen and talked about [wire bonding on detector chips](/posts/kicon-asia-2025/). This year's talk is the next step on that road.

## The talk I did not plan to give

The programme still lists me with a talk on generating structured LaTeX documentation from KiCad. That was the plan. A few days before the conference I changed my mind. Given what is happening around chip-on-board at the moment, with shared runs putting bare dies into the hands of people who have never bonded one, the CoB material simply felt more important than documentation tooling. So I swapped.

There is a second reason. I am currently founding [Outerfab](https://outerfab.com) together with [Giovanni Schirinzi](https://outerfab.com/about/) and [Stuart Childs](https://saladss.github.io), a company for post-fab services on small silicon batches, with chip-on-board wire bonding among them. The open.cob.json topic is very close to what we are building, so it made sense to talk about it in Shenzhen. Outerfab gets its own post on 7 December, so I will leave it at that for now.

The new talk was **"From Bare Die to Bonded Board: Chip-on-Board Meets KiCad"**, with the subtitle "Describe the chip once, generate the rest". The slides are public and archived with a DOI:

- Source and PDF: [MaxClerkwell/cob-to-kicad-talk](https://github.com/MaxClerkwell/cob-to-kicad-talk)
- Citable version: [10.5281/zenodo.24370141](https://doi.org/10.5281/zenodo.24370141)

The core of it is a generator I built for [open.cob.json](/posts/open-cob-json-september-2026/): it takes the description of a die, written once, and produces the matching KiCad footprint. That sounds small, but it is the step that used to eat an afternoon per chip. The talk walks from the die in the layout, through the JSON file, to the footprint in KiCad, and ends with a demo that goes from the reticle to the footprint. For anyone who wants the reasoning behind the file format itself, the [September article](/posts/open-cob-json-september-2026/) is the place.

There is also a story about the clothes. At KiCon Asia 2025 I had forgotten to pack anything decent, and so I stood on that stage in a soccer jersey, shorts and slippers. This time I made up for it and came suited up, bow tie included. That got a few laughs before I had said a single word about bonding, which is not a bad way to start a talk.

## Conversations afterwards

Two conversations after the talk matter most to me.

**Ivy from NextPCB** came to talk to me. She wants to bring chip-on-board into NextPCB's offering. I will not say more than that, because it is her idea and not yet a product, but it is the first time a PCB house has shown interest in the topic from the manufacturer's side.

**Tim "mithro" Ansell of [wafer.space](https://wafer.space)** and I talked for a long time. wafer.space is where the story of open.cob.json started, because their customers will receive bare dies and have to bond them somehow. Having him in the same city, with a real padframe and real questions, was worth more than another month of email.

## 5 November: the newest NextPCB factory

Before the conference, on 5 November, the organisers took us to the newest NextPCB factory. A word on the names, because my photos show another one: **Huaqiu** (华秋, huaqiu.com) is the parent company of NextPCB, and the Huaqiu brand is what you see on the walls, the lanyards and the ESD jackets. Huaqiu is also a co-organiser of KiCon Asia.

<figure>
  <img src="/assets/posts/kicon-asia-2026-shenzhen-trip-report-november-2026/huaqiu-logo-wall.jpg" data-full="/assets/images/kicon-asia-2026-shenzhen-trip-report-november-2026/huaqiu-logo-wall.jpg" alt="Stephan Bökelmann in a cap and dark green T-shirt giving a thumbs up in front of a wall logo with the red Huaqiu emblem, the characters 华秋 and the address www.huaqiu.com" width="720" height="960" loading="lazy" style="max-width:540px; margin:0 auto;">
  <figcaption>The start of the factory visit, in front of the Huaqiu logo wall (华秋, www.huaqiu.com).</figcaption>
</figure>

I have been in PCB production plants more than once, but two things here were new to me.

**The floor belongs to robots.** Small autonomous vehicles drive through the whole plant, carrying pallet-like metal racks on which the PCBs are stored between process steps. The robots even have their own dedicated elevators, so they change floors without a human in the loop. Material flow, the thing that usually means trolleys and people pushing them, is simply automated here. None of my photos shows the robots, so for this one you have to take my word for it.

**The factory is not finished, and it already runs.** Parts of the building are still under construction, but because of NextPCB's very large order volume it has been put into operation anyway. A production engineer told us that the installers move on to the next factory the moment they are done in this one, and that next factory is already being built. I have rarely seen the phrase "demand outpaces the building" made so literal.

<figure>
  <img src="/assets/posts/kicon-asia-2026-shenzhen-trip-report-november-2026/esd-caps-selfie.jpg" data-full="/assets/images/kicon-asia-2026-shenzhen-trip-report-november-2026/esd-caps-selfie.jpg" alt="Selfie of Stephan Bökelmann and Meihui Huang, both wearing yellow ESD caps; Meihui also wears a yellow ESD jacket with the Huaqiu logo, Stephan has a red Huaqiu lanyard around his neck" width="960" height="720" loading="lazy">
  <figcaption>With <a href="https://kathamatician.com/">Meihui Huang</a> in ESD caps, before we went into the clean area of the SMT production. The ESD gear, including Meihui's jacket with the Huaqiu logo, was lent to us by NextPCB for the visit.</figcaption>
</figure>

On the assembly side the plant has five SMT lines. There is no chip-on-board and no wire bonding there. That matches what Ivy told me afterwards: for CoB they would be starting from zero, which is exactly why a conversation about it is interesting.

<figure>
  <img src="/assets/posts/kicon-asia-2026-shenzhen-trip-report-november-2026/smt-reflow-oven.jpg" data-full="/assets/images/kicon-asia-2026-shenzhen-trip-report-november-2026/smt-reflow-oven.jpg" alt="SMT production hall at NextPCB: a long reflow oven in the foreground, stacked PCB magazine racks standing in floor areas marked with blue tape, more lines and signal lights stretching into the bright hall behind" width="720" height="960" loading="lazy" style="max-width:540px; margin:0 auto;">
  <figcaption>SMT at NextPCB: a reflow oven in the foreground, with stacked PCB magazine racks waiting in marked floor areas.</figcaption>
</figure>

## No longer organising

This year I was only a speaker. I have also handed over the organisation of KiCon in Germany. It was simply too much work next to everything else, and the video production this year did not go the way it should have, which I own. I would rather give the job to people who can do it properly than keep doing it badly. The conference is in good hands, and I will be in the audience.

## Where this goes

The generator, the editor and the importer are in the [open.cob.json](https://github.com/MaxClerkwell/open.cob.json) repository, under CC BY 4.0. If you have a chip of your own, a GDS or OASIS file, run it through and tell me what broke. There was also a second Shenzhen talk this week, at SZOSS, which covers my earlier CoB work. I wrote that up in [the SZOSS report](/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/).
