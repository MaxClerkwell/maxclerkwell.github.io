---
title: "Gold Ball and Aluminium Wedge: How a Wire Bond Is Made"
date: 2026-12-11
author: "Stephan Bökelmann"
description: "What happens at the two ends of a bond wire: how the gold ball and its stitch are formed, how an aluminium wedge makes its weld, which metals get along with which, why the PCB finish decides the outcome, and when to bond in reverse or from chip to chip."
image: /assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/reverse-wedge-bonds-eyepiece.jpg
tags: [wire-bonding, chip-on-board, electronics, pcb, engineering, education]
keywords: "wire bonding, gold ball bonding, thermosonic bonding, aluminium wedge bonding, ultrasonic bonding, stitch bond, free air ball, BSOB, stand-off stitch, reverse bonding, chip-to-chip bonding, ENIG, ENEPIG, soft gold, bond pad size, chip-on-board, Outerfab"
mentions_ids: [https://outerfab.com/#org, https://saladss.github.io/#person, https://outerfab.com/#giovanni-schirinzi]
---

A bond wire is 25 micrometres thick, a third of a human hair, and each one is welded at both ends without ever being melted. On a chip with a hundred pads that happens two hundred times, and every one of those welds has to hold for the life of the product. This article is about what happens in those two hundred moments.

First, the news behind it. Together with [Giovanni Schirinzi](https://outerfab.com/about/) and [Stuart Childs](https://saladss.github.io) I have founded [Outerfab](https://outerfab.com) HK Ltd. We take bare dies and turn them into boards you can plug in. I say more about that at the end. Until then, read this as what it is: the explanation I would give a chip designer who is about to get the first dies back from a shuttle run and has never thought about what happens after the fab.

I have written about chip-on-board before and will not repeat it. [What chip-on-board is and why the board is the hard part](/posts/szoss-first-shenzhen-open-source-silicon-meetup-november-2026/) is in the SZOSS report, [how to describe a die so that a footprint can be generated](/posts/open-cob-json-september-2026/) is in the open.cob.json article, and the [nine steps of a bond with slides and video](/posts/kicon-asia-2025/) are in the KiCon Asia 2025 post. Here we go one level down, to the wire itself.

---

## From Sand to a Board in Seventy Seconds

To see where bonding sits, here is the whole route in one take.

<figure>
  <video controls muted playsinline preload="metadata" style="width:100%; border-radius:6px;">
    <source src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/silicon-to-cob.webm" type="video/webm">
  </video>
  <figcaption>From silicon to chip-on-board in twelve steps. Animation: Outerfab.</figcaption>
</figure>

Quickly, step by step:

1. **Melt.** Purified silicon is melted, above 1414 °C.
2. **Pull.** A single crystal is drawn slowly out of the melt and grows into a cylinder.
3. **Wafer.** The cylinder is sawn into discs and polished to a mirror.
4. **Lithography.** The step that stands for the whole fab: layer by layer, patterns are exposed, etched, implanted and deposited until transistors and wiring exist. This is the part you designed.
5. **Backgrinding.** The wafer is thinned from the back, for instance from 725 µm to 200 µm.
6. **Dicing.** A saw cuts the wafer into individual dies.
7. **Die attach.** A die is glued onto its place on the board.
8. **Wire bond.** Each pad of the die is connected to a pad on the board.
9. **Glob-top.** A drop of epoxy covers die and wires.
10. **Test.** Every connection is checked for opens and shorts.
11. **Pack.**
12. **Ship.**

Steps 1 to 4 are the foundry's business. As a designer on a shared run you get involved again at step 5, usually without knowing it, when somebody asks you how thick you would like your dies. Step 8 is ours for the rest of this article.

One thing to notice before we start: **a bond wire has two ends, and they are not the same.** In both methods the first bond and the second bond are made differently, and most of the design rules you will ever be given follow from that asymmetry.

---

## Gold First: The Ball Bond

Gold wire is bonded with a **capillary**, a ceramic tube with a tip fine enough to fit between neighbouring pads. The wire runs through its bore. The process is called thermosonic, because three things work together: heat from below (the board sits on a stage at 100 to 150 °C), force from the capillary, and ultrasound.

<figure>
  <img src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/ball-bond-cycle.svg" data-full="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/ball-bond-cycle.svg" alt="Six panels showing the gold ball bonding cycle in side view: a spark melts the wire end below the capillary into a ball; the capillary presses the ball onto the die pad; the capillary rises and moves towards the board while wire pays out; the capillary face crushes the wire onto the board pad as a stitch; the capillary rises with the clamp open and pays out a tail; the clamp closes and the wire breaks at the stitch." loading="lazy">
  <figcaption>The ball bond cycle. Die in orange, board pad in gold, capillary in grey with the wire clamp above it.</figcaption>
</figure>

### How the ball is made

The cycle starts with a short piece of wire, the tail, hanging out of the capillary. An electrode swings in next to it and a spark jumps across. This is the electronic flame-off, EFO. The spark melts the end of the wire, and surface tension does the rest: liquid gold pulls itself into a sphere, in the same way a drop of water does. It freezes within milliseconds. The result is the **free air ball**, roughly twice the wire diameter across.

Gold is the natural metal for this because it does not oxidise. The ball forms in ordinary air and comes out clean.

The capillary now descends. The ball is caught in the chamfer at its tip, pressed onto the die pad and scrubbed with ultrasound. It flattens into the shape that gives the method its other name, the nailhead, and ends up 2.5 to 3 times as wide as the wire. Under it, gold and the aluminium of the pad have been rubbed together until they form a metallic joint.

A ball is round. That sounds trivial and is the main reason ball bonding is fast: the wire leaves the ball vertically, so the capillary can move off **in any direction** without anybody having to turn the chip or the bond head.

### How the stitch is made

The capillary rises, pays out wire, and travels to the board pad on a programmed path that gives the loop its shape. Then it comes down a second time. There is no ball now, and there cannot be one: the wire is continuous from the first bond up through the capillary to the spool, with no free end to melt.

So the second bond is made with the capillary's face. The rim of the tip crushes the wire against the pad and welds it there in a flat, crescent-shaped smear. That is the **stitch**.

<figure>
  <img src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/stitch-and-bsob.svg" data-full="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/stitch-and-bsob.svg" alt="Left: enlarged cross-section of a capillary tip pressing a gold wire onto a board pad. The wire arriving from the die is flattened under the rim of the tip into the stitch; next to the bore a small tail bond still holds the wire that continues up through the capillary, and the thinnest point where the wire will break is marked. Right: a gold bump sitting on the aluminium pad of a die, with the flattened end of a wire stitched onto its top." loading="lazy">
  <figcaption>Left: a normal stitch on the board. Right: the same stitch landed on a gold bump on a chip pad, known as BSOB.</figcaption>
</figure>

The stitch does three jobs in one motion, and that is why it looks the way it does:

- **It makes the weld.** The flattened crescent is the joint that carries the wire from now on.
- **It prepares the break.** Right next to the crescent, at the edge of the bore, the wire is squeezed almost to nothing. That is where it will part.
- **It leaves a small tail bond.** Just inside the bore the wire still sticks lightly to the pad. This matters for the next step: the capillary rises with its clamp open, and because the wire is still held down, a defined length of it pays out. Then the clamp closes, the capillary keeps rising, and the wire snaps at the thin point.

What hangs out of the capillary now is the tail for the next spark. The cycle is closed.

It is an elegant piece of process design. A single touchdown finishes one wire and sets up the next, and it does so several times per second on a production machine.

### Why the ball goes on the chip and the stitch on the board

The stitch is the rougher of the two bonds. The capillary face comes down around it and needs a flat, hard, generous landing area. A board pad offers that. A chip pad does not: it is a film of aluminium about one micrometre thick on top of brittle dielectric, surrounded by passivation, and it is small.

The loop agrees with that order. Directly above the ball, the wire has been heated by the spark and is stiff, so it has to rise straight up for a short distance before it can bend. That gives the wire height exactly where it needs it, over the edge of the die, and lets it come in flat where the stitch wants it.

So the standard is: **ball on the die, stitch on the board.** This is called forward bonding.

### Why you would put a ball under the stitch: BSOB

Sometimes the stitch has to land on a chip pad after all. The two classic cases come up further down: reverse bonding and chip-to-chip. A bare stitch on thin aluminium is a poor idea, so the machine first builds itself a landing place.

It makes a ball bond on the target pad and, instead of drawing a loop, tears the wire off directly above the ball. What stays behind is a gold **bump**. Then it bonds the actual wire, with the ball somewhere else, and lands the stitch on top of the bump. This is ball stitch on ball, BSOB, also called stand-off stitch bonding.

The bump solves three problems at once. The stitch is now gold on gold, the most forgiving pairing there is. The capillary face lands on the bump and never touches the chip. And the wire arrives a little above the die surface, which keeps it clear of the die edge.

The same trick is used the other way round as a repair or a precaution: on a board finish that bonds poorly, a bump under or on top of the stitch makes the second bond far more robust. If you see a wire with a ball at both ends, that is what happened.

I should say where my own experience ends. I have bonded gold ball only a handful of times, on a machine that was not mine. What I know about it comes from those sessions and from the people who run such machines every day. The next section is home ground.

---

## Then Aluminium: The Wedge Bond

My own bonder is a wedge machine, and aluminium wedge is what we run as standard at Outerfab. It is also what I used for years on pixel detector chips.

A wedge bond needs no spark and **no heat**. It is purely ultrasonic and happens at room temperature. The tool is not a tube but a **wedge**: a narrow chisel of hard metal with a flat foot. The wire is fed through a hole in the back of the tool, at an angle, so that its end lies under the foot.

<figure>
  <img src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/wedge-bond-cycle.svg" data-full="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/wedge-bond-cycle.svg" alt="Five panels showing the aluminium wedge bonding cycle in side view: the wedge tool hovers over the die pad with a short wire end under its foot, the wire being fed at an angle from behind through a clamp; the tool presses the wire onto the die pad with ultrasound; the tool rises and moves towards the board pad while wire pays out into a loop; the tool makes the second bond on the board pad; the clamp closes and the tool moves on, tearing the wire at the second bond and keeping a new tail under its foot." loading="lazy">
  <figcaption>The wedge bond cycle. The wire comes in from behind the tool, through a clamp, and ends under the foot.</figcaption>
</figure>

### How the wedge makes the connection

The foot presses the wire onto the pad with a force of a few tens of grams. Then the tool vibrates along the wire axis at 60 to 140 kHz, with an amplitude of about a micrometre, for a few tens of milliseconds.

Two things happen. The wire, which is soft aluminium with one percent silicon, is squashed to somewhere between 1.3 and 1.8 times its width. And at the interface the surfaces slide against each other. Aluminium always carries an oxide skin, which is hard and brittle and sits on a soft metal, like a shell on a boiled egg. Under the scrubbing it shatters and is pushed aside. Clean metal meets clean metal under pressure, and the atoms on both sides no longer know which piece they belong to. It is a weld in the solid state. Nothing melted.

Then the tool rises and moves towards the second pad. The clamp behind it is open, so the wire pays out through the hole and forms the loop. At the second pad the tool does exactly the same thing again: press, vibrate, weld. **Both bonds of a wedge wire are the same kind of bond.** Finally the clamp closes and the head moves on. The wire tears off right at the second bond, and the torn end stays under the foot as the tail for the next first bond.

You can recognise the two ends under a microscope. The first bond has a short tail pointing away from the loop. The second bond has none, because that is where the wire was torn.

### What this is good for, and what it costs

- **Narrow bonds.** A wedge bond is barely wider than the wire. A ball is nearly three times as wide. On tight pad pitches the wedge fits where the ball does not.
- **No heat.** Nothing on the board has to survive 150 °C, and no adhesive softens during bonding.
- **Aluminium on aluminium.** More on that in the next section. It is the reason this is the standard for chips from open PDKs.
- **Low, long loops** are possible, because there is no stiff zone above a ball.

The price is direction. The wire comes out of the tool along one axis only. The second bond therefore has to lie **on the line of the tool**, and for every wire that points in a new direction, the head or the part has to rotate. That makes wedge bonding slower than ball bonding, and it is the reason for rules such as "let wires leave the die straight, and no more than 45° off". A fan of wires that a ball bonder draws without thinking is, for a wedge bonder, a sequence of rotations with a tool that has to find room next to the wires already placed.

The weak spot of a wedge wire is the **heel** of the first bond, where the squashed foot turns into round wire and is bent upwards into the loop. Too much deformation or too sharp a loop, and the heel cracks. Most pull tests on wedge wires that fail too early fail there.

---

## Which Metals Get Along

A bond is a joint between two metals, and whether it lasts depends on what the two do to each other over the years. There are four pairings you will meet in chip-on-board, two at the chip and two at the board.

| Wire | Surface | Where | What happens | What it needs |
|---|---|---|---|---|
| Aluminium | aluminium pad | on the chip | The same metal on both sides. No intermetallic phases, nothing that changes with time. | Clean pads, enough pad metal, nothing else. Room temperature. |
| Gold | aluminium pad | on the chip | Gold and aluminium form intermetallic compounds. A thin layer of them is the bond. | Heat while bonding. A pad thick enough that the ball does not punch through. Moderate temperatures in later life. |
| Aluminium | nickel under thin gold | on the board | The thin gold is only there to keep the nickel fresh. The weld forms between aluminium and nickel, a slow and stable pairing. | Thin gold, good nickel. |
| Gold | gold | on the board | The same metal on both sides again. | Gold that is pure, soft and thick enough, or a barrier layer underneath. |

Some explanation for each.

**Aluminium wire on an aluminium pad** is the quiet one. The top metal of the open PDKs most of you are using is aluminium, and so are your pads. Aluminium wire on such a pad is a single-metal system. That is why it is our default.

**Gold wire on an aluminium pad** is the pairing that most of the packaged chips of the last sixty years have been built with, so it clearly works. But it is a two-metal system that keeps reacting. With time and temperature the intermetallic layer grows, the two metals diffuse at different speeds, and voids form along the interface. The purple compound that appears in the process gave the failure its name, purple plague. In practice this is a matter of temperature: at room temperature it takes longer than you will care, and it becomes a design topic for parts that sit above roughly 150 °C for long periods. For a prototype on your desk it is not a concern. The heat during bonding, however, is a requirement you cannot avoid, and your board and your die adhesive have to tolerate it.

**Aluminium wire on a gold-plated board** is the one that surprises people. The wire does not really bond to the gold. On the common finishes the gold is so thin that the ultrasonic scrub goes straight through it, and the joint that matters is aluminium on nickel. So for aluminium wire, more gold is not better. Thick gold under an aluminium wire rebuilds the gold-aluminium system from the paragraph above, this time on the board and with gold in excess.

**Gold wire on a gold surface** wants the opposite: enough pure, soft gold for the stitch to sink into. Hard gold, the cobalt-hardened kind used for edge connectors, bonds badly. Gold that is too thin lets nickel reach the surface, and a gold wire does not bond to oxidised nickel.

**Copper wire**, as a side note, has replaced gold in most high-volume packaging because it is cheaper and conducts better. It is not a prototyping process. Copper oxidises, so the ball has to be formed under a protective gas, and the copper ball is much harder than a gold one, which the pad and everything under it have to be built for. If your chip is going into a standard package at a large assembly house, it will probably get copper. On a board in a lab, it will not.

---

## The PCB Finish Decides the Second Bond

Half of every wire lands on the board. The copper of the board is never bonded directly; it carries a surface finish, and you choose that finish in the order form of your board manufacturer, usually long before anybody thinks about bonding. It is the most common reason for a second bond that will not stick.

<figure>
  <img src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/pcb-finishes.svg" data-full="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/pcb-finishes.svg" alt="Three layer stacks on copper, not to scale. ENIG: 3 to 6 micrometres of nickel and 0.05 to 0.1 micrometres of gold, suitable for aluminium wedge, not for gold ball. ENEPIG: 3 to 6 micrometres of nickel, 0.05 to 0.3 micrometres of palladium and 0.03 to 0.1 micrometres of gold, suitable for both. Electrolytic soft gold: 3 to 8 micrometres of nickel and 0.5 to 1.5 micrometres of pure gold, the classic surface for gold ball, possible but not ideal for aluminium wedge." loading="lazy">
  <figcaption>The three finishes that matter for bonding, not to scale. Thicknesses are typical values.</figcaption>
</figure>

| Finish | Aluminium wedge | Gold ball | Remark |
|---|---|---|---|
| HASL, leaded or lead-free | no | no | Tin, and not flat. |
| OSP | no | no | An organic film on bare copper. |
| Immersion tin, immersion silver | no | no | Not a bonding surface you should plan with. |
| Hard gold | no | no | Made for connector fingers. Too hard. |
| **ENIG** | **yes** | no | The standard for aluminium wedge. Available everywhere. |
| **ENEPIG** | **yes** | **yes** | The universal finish. |
| Electrolytic soft gold | possible | **yes** | The classic for gold wire. Needs plating connections on the board. |

**ENIG**, electroless nickel with immersion gold, is a few micrometres of nickel with a gold layer of well under a tenth of a micrometre on top. The gold protects the nickel from oxidising and is gone the moment the wedge scrubs. For aluminium wire this is exactly right. For gold wire it is not: the gold is too thin, and nickel finds its way to the surface. The quality of ENIG is the quality of its nickel. A bath that is badly maintained produces corroded nickel under an intact-looking gold surface, known as black pad, and no bonding parameter will fix that.

**ENEPIG** adds a thin layer of palladium between nickel and gold. The palladium is a barrier: it keeps the nickel down and protects it while the gold is deposited, so black pad is much less of a risk. With that barrier in place, even a thin gold layer is enough for a gold wire. The result is one finish that takes solder, aluminium wedge and gold ball.

**Electrolytic soft gold** is nickel with half a micrometre or more of pure gold, plated with current. It is what gold wire has always been bonded to. It costs more, and because it is electroplated, every pad needs an electrical connection during plating, which your layout has to provide.

So is ENEPIG the best finish? As a single answer, yes. It is the one finish with which you cannot have chosen wrongly, and if you do not yet know which wire your chips will get, take it. But it is not required for everything. If you know you will get aluminium wedge, ENIG is sufficient, cheaper, and offered by every board house, which is why [our own design notes](https://outerfab.com/resources/pcb-design-for-cob/) accept both. ENEPIG earns its price when gold wire is involved or when you want the extra safety margin on the nickel.

Whatever the finish: open the solder mask around the bond pads, keep solder paste off them, and do not let a board lie around for months before bonding.

### And the pad on the chip

The other end is yours to design. For a 25 µm aluminium wire, a pad opening of **45 µm × 45 µm is the absolute minimum** I would attempt. My **recommendation is 70 µm × 70 µm**. The difference between the two is not comfort. It is the placement accuracy of the machine, the deformation of the wire, and the freedom to place a second bond on the same pad when the first one failed. That last point decides whether a die with one bad wire is rework or scrap.

The pitch matters as much as the size. For wedge bonding, plan **200 µm from pad to pad**. The reason is the wire clamp of the bond head, and it is explained under reverse bonding below, together with what can be done when the pitch is tighter.

---

## Special Cases

<figure>
  <img src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/special-cases.svg" data-full="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/special-cases.svg" alt="Three side views. Forward bonding: gold ball on the die, the wire rising straight up and descending to a stitch on the board, with the loop height above the die marked. Reverse bonding: gold ball on the board, the wire rising there and arriving flat on a bump on the die, with a much lower loop over the die. Chip to chip: two dies side by side on one board with an aluminium wedge wire running directly from a pad on one die to a pad on the other." loading="lazy">
  <figcaption>The standard case and the two special ones.</figcaption>
</figure>

### Reverse bonding

Reverse bonding swaps the order: the first bond is made on the board, the second on the chip. For an aluminium wedge this is the answer to a very practical problem, and the problem is not the wedge. It is the clamp.

Look at the tool again. Behind the wedge, on the side the wire comes from, sits the clamp that holds and tears the wire. It is much wider than the foot, and it travels with the head just above the work. In the normal order the head bonds on the chip first and then moves outwards to the board, so while the foot is on the die pad, the clamp hangs over the board side of that pad. That is exactly where the wires of the neighbouring pads already are, rising out of their own first bonds.

If the pads on the chip are far enough apart, the clamp passes between those wires. If they are not, there is no room for it. In the worst case the clamp pushes the wires that are already bonded to the side, and a wire that has been bent sideways sits closer to its neighbour than you planned, or touches it.

This is where the pitch rule for wedge bonding comes from: **if you want your chip wedge bonded, leave 200 µm of pitch between the pads.** It is not the wire that needs this space, and not the foot. A 25 µm wire with its bond fits on a far tighter row. The clamp does not.

Often the pitch is not yours to choose. The pad ring is full, or the chip already exists. Then the order is reversed: bond on the board first and travel to the chip. The tool now arrives at the die pad from the outside, and the clamp, still behind it, points towards the middle of the chip. There is normally nothing there but passivation. No wires are in the way, and the neighbouring loops, which all lie on the outer side of the pad row, are left alone.

<figure>
  <img src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/wedge-clamp-reverse.svg" data-full="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/wedge-clamp-reverse.svg" alt="Two rows, each with a side view and a top view of a wedge tool on a chip pad. Forward bonding, chip first: the wire is fed from the board side, so the clamp behind the wedge hangs over the wires of the neighbouring pads that are already bonded, and in the top view the wide clamp overlaps one of them. Reverse bonding, board first: the wire arrives from the board pad, the feed and the clamp point towards the middle of the chip, and in the top view the clamp lies over the empty die surface, clear of all wires." loading="lazy">
  <figcaption>Where the clamp is while the wedge sits on the chip pad. Forward, it shares the space with the neighbouring wires. In reverse, it is over the chip, where nothing is in its way.</figcaption>
</figure>

<figure>
  <img src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/reverse-wedge-bonds-eyepiece.jpg" alt="View through the eyepiece of a bonding microscope onto the corner of a pixel chip: a row of bond pads at very tight pitch, each carrying an aluminium wedge bond, with the wires leaving side by side towards the board and almost touching each other" loading="lazy" style="max-width:460px; display:block; margin:0 auto;">
  <figcaption>Wedge bonds on a pad row far below 200 µm pitch, seen through the eyepiece. Bonds like these are only possible in reverse: the wires were started on the board and end on the chip.</figcaption>
</figure>

It costs something. The tear now happens on the chip pad instead of the robust board pad, and the wire arrives on the die from below instead of leaving it downwards, so the loop has to be programmed with more care to stay clear of the die edge. But it turns a pad row that cannot be wedge bonded at all into one that can.

With gold the same swap means ball on the board and stitch on the die, and because the stitch must not land on bare aluminium, a bump is placed on the die pad first. That is the main use of BSOB. The motive there is usually the loop rather than the tool: in a forward bond the wire has to rise above the ball, so its highest point is above the chip. In a reverse bond that rise happens down at the board and the wire arrives nearly flat over the die. This helps when a low glob-top, a lid, a lens or a second chip on top leaves no height, and when two staggered rows of pads need two tiers of wires that stay apart.

### Chip to chip

Sometimes the shortest connection between two chips does not touch the board at all. A sensor and its readout chip sit side by side, and the wire goes from a pad on one directly to a pad on the other. That saves two board pads and two bonds per signal, and it shortens the path.

For an aluminium wedge this is an ordinary wire. Both ends are aluminium on aluminium, and both bonds are the same. What you have to plan is the geometry: the two rows of pads have to face each other so that the wires run straight, both pads have to be large enough, and the placement tolerances of two dies now add up in every wire.

For gold ball it is the BSOB case again. One of the two chip pads has to take the stitch, so it gets a bump first.

In both cases, tell whoever bonds your chips early. A chip-to-chip wire is easy when the two dies were placed for it and close to impossible when they were not.

---

## What Outerfab Does

Everything above is the bonding step. At Outerfab we do that step and the ones around it.

<figure>
  <video controls muted playsinline preload="metadata" style="width:100%; border-radius:6px;">
    <source src="/assets/posts/wire-bonding-gold-ball-aluminium-wedge-december-2026/chip-on-board.webm" type="video/webm">
  </video>
  <figcaption>A chip-on-board in side section: die attach, wire bond, glob-top, test. Animation: Outerfab.</figcaption>
</figure>

Outerfab provides post-fab services for small silicon batches. If you have dies from [wafer.space](https://wafer.space), [Tiny Tapeout](https://tinytapeout.com) or a university shuttle, we turn them into boards you can work with: backgrinding and dicing, die attach, wire bonding in aluminium wedge as standard or in gold, glob-top, an electrical test for opens and shorts whose coverage we agree with you beforehand, then packing and shipping to you or straight to your customers. We also source known-good die when you need an existing part as a bare chip. There is no minimum order quantity; one board is a valid order.

We are based in Shenzhen and run by Europeans. The reason the company exists is the gap described at the top of this article: shared runs have made steps 1 to 4 accessible to individual designers, and steps 5 to 12 have not followed. A packaging house wants volumes that a first chip does not have.

If you are designing a chip now, the useful moment to talk to us is before the board is ordered, because pad size, finish and wire directions are all still free at that point. The [design notes for chip-on-board boards](https://outerfab.com/resources/pcb-design-for-cob/) are public, and the [request form](https://cob.outerfab.com/) asks for exactly the things this article was about.
