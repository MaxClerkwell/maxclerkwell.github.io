---
title: "ATEX for Decision-Makers: What It Takes to Put Electronics into an Explosive Atmosphere"
date: 2026-12-11
author: "Stephan Bökelmann"
description: "A plain-language introduction to ATEX for people who have to decide about a product for hazardous areas: the two directives, zones, groups and temperature classes, the types of protection, and three circuit-level requirements of intrinsic safety that drive cost and schedule."
image: /assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/ex-i-marking-cover.png
tags: [atex, intrinsic-safety, electronics, engineering, sensors, pcb]
keywords: "ATEX, 2014/34/EU, 1999/92/EC, IECEx, explosion protection, hazardous area, zones, gas groups, temperature class, equipment category, EPL, intrinsic safety, Ex i, IEC 60079-11, Zener barrier, creepage and clearance, ATEX product development"
---

An explosion needs three things at the same place and time: something that burns, oxygen, and a source of ignition. In a chemical plant, a paint shop, a grain silo or a coal mine you usually cannot remove the first two. The solvent is the product, the dust is the product, and the air is simply there. What remains is the third: make sure that nothing you install can ever be the spark.

Every piece of electronics is a candidate. A relay contact arcs. A connector that is pulled under load arcs. A capacitor that is shorted releases its energy in microseconds. A voltage regulator gets hot. None of this is a defect; it is what electronics does. Explosion protection is the discipline of proving that a specific device cannot ignite a specific atmosphere, not only when it works but also when it fails.

If you are responsible for a product and somebody has just told you "the customer wants it with ATEX", this article is for you. It explains what that sentence means, which decisions it forces, and why it changes the electronics more deeply than most people expect. I will keep the vocabulary to what you need in order to follow a conversation with your developers and with a test house.

---

## Where I Am Coming From

I did not learn this subject from the standard first. I learned it in plants.

I spent three years at [Evonik](https://www.evonik.com/), in the KTK plant in Marl. KTK stands for *Kompoundierung technischer Kunststoffe*, the compounding of engineering plastics. Compounding means taking polymer, fillers and additives, many of them as fine powder, and melting and mixing them into the granulate that an injection moulder later buys. Fine organic powder in the air is an explosive atmosphere, so in that plant "Ex" was not a special topic. It was the daily condition of the work. My part was mainly the sensors and actuators in the hazardous areas and everything behind them: the PLCs, the isolating amplifiers between the control cabinet and the field, and the calculations that prove a given sensor may be connected to a given amplifier through a given length of cable.

Later I worked for two years at the [Forschungszentrum Nachbergbau](https://fzn.thga.de/), the research centre for post-mining at THGA in Bochum. The Ruhr area sits on centuries of coal mining, and a closed mine does not stop producing mine gas. Methane collects in old workings and under the covers of abandoned shafts. Mixed with air it is what miners call firedamp. There the topics were lighting, sensors and protective devices such as the flame arresters made by [PROTEGO](https://www.protego.com/), and in particular I developed and installed intrinsically safe sensors on shaft covers, in exactly the place where gas from below meets air from above.

And twice I have been on the other side of the table, as a developer. I worked on two products in the type of protection "intrinsic safety", one for a Chinese manufacturer of mining equipment and one for an Italian hardware manufacturer, and accompanied both from the first schematic through to certification. I cannot name the companies or the products. What I can describe is what such a project feels like from the inside: every component in the safety-relevant path gets a line in a table with its rating and its load in the worst fault, the layout is measured with a ruler in a way no other layout review ever does, and the examiner at the test house asks about parts you had long stopped thinking about.

So I have seen this subject as a user in a dust plant, as an installer on a shaft, and as a developer in a certification. The three views differ, and most misunderstandings about ATEX come from mixing them up.

---

## Two Directives, Two Addressees

"ATEX" comes from the French *atmosphères explosibles* and is the everyday name for two European directives. They are aimed at two different parties, and keeping them apart resolves half of the confusion.

| | Directive 2014/34/EU | Directive 1999/92/EC |
|---|---|---|
| Addressed to | whoever places a device on the EU market: the **manufacturer** | whoever runs the plant: the **operator**, as an employer |
| Subject | equipment and protective systems intended for explosive atmospheres | health and safety of workers in explosive atmospheres |
| Core duties | design to the essential health and safety requirements, conformity assessment, technical documentation, EU declaration of conformity, CE and Ex marking | assess the explosion risk, classify areas into zones, write the explosion protection document, select suitable equipment, train people |
| Typical question | "Is this device safe for the atmosphere it is marked for?" | "Which atmosphere do I have, where, and how often?" |

The operator decides what the hazard is. The manufacturer builds a device for a declared hazard and proves it. Neither can do the other's job. As a manufacturer you never certify a device "for the customer's plant"; you certify it for a class of atmospheres, and the operator checks whether the plant falls into that class.

Three more terms belong here:

- **Harmonised standards.** The directive states goals, not circuits. The technical detail is in the standards of the EN IEC 60079 series (electrical equipment) and EN ISO 80079 (non-electrical). Build to them and you are presumed to meet the directive.
- **Notified body.** For most electrical equipment a manufacturer may not simply declare conformity. An independent test house, notified by a member state, examines the design and issues an EU-type examination certificate. It also audits the production.
- **IECEx.** ATEX is European law. IECEx is an international certification scheme based on the same IEC standards. Technically the two are close to identical, which is why most projects aim at both in one go: one design, one set of tests, two certificates. Outside Europe, IECEx is often the door opener; North America, China and others have their own national schemes on top.

---

## How Often Is the Atmosphere There? Zones

The operator divides the plant into zones according to how likely an explosive atmosphere is. Gas and dust are counted separately.

<figure>
  <img src="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/zones.svg" data-full="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/zones.svg" alt="Schematic of a storage tank with flammable liquid: the vapour space inside the tank is Zone 0, a sphere around the vent is Zone 1, and a wider envelope around the whole tank is Zone 2. A legend maps Zones 0, 1, 2 for gas to Zones 20, 21, 22 for dust and gives the frequency with which an explosive atmosphere is present." loading="lazy">
  <figcaption>Zones around a storage tank. The closer to the source and the more enclosed, the more often the atmosphere is explosive.</figcaption>
</figure>

A rule of thumb that circulates in industry, though it is not part of the directive, puts Zone 0 at more than 1000 hours per year, Zone 1 between 10 and 1000, and Zone 2 below 10.

The zone is the single most expensive word in a requirement specification. A sensor for Zone 2 and a sensor for Zone 0 can do exactly the same measurement and differ by a factor of several in development cost. Ask the customer for the zone before you ask for anything else, and be suspicious of "Zone 0, just to be safe".

## What Is the Atmosphere Made Of? Groups and Temperature Classes

Not every fuel is equally easy to ignite. The standards sort them into groups.

| Group | Where | Typical substance | Remark |
|---|---|---|---|
| I | mines | methane (firedamp), coal dust | its own world, with mechanical requirements to match |
| IIA | surface, gas | propane | least demanding gas group |
| IIB | surface, gas | ethylene | |
| IIC | surface, gas | hydrogen, acetylene | most demanding: ignition energy around 20 microjoules |
| IIIA | surface, dust | combustible flyings, fibres | |
| IIIB | surface, dust | non-conductive dust | most polymer and food dusts |
| IIIC | surface, dust | conductive dust | metal dust, carbon |

To give that a scale: the spark you feel when you touch a door handle after walking over a carpet carries a few millijoules. That is a hundred times more than hydrogen needs. A device approved for IIC may also be used in IIB and IIA, not the other way round.

A spark is one way to ignite. A hot surface is the other. Each gas has a temperature at which it ignites without any spark, and the **temperature class** states how hot any surface of the device may become, including in a fault:

| Class | T1 | T2 | T3 | T4 | T5 | T6 |
|---|---|---|---|---|---|---|
| Maximum surface temperature | 450 °C | 300 °C | 200 °C | 135 °C | 100 °C | 85 °C |

T4 covers the large majority of industrial gases and is the usual target. For dust, the device is marked with the temperature itself, for instance T 135 °C, because the operator has to compare it with the ignition temperature of both the dust cloud and the dust layer that settles on the housing.

For a developer, the temperature class is a limit on power. A small resistor that may carry one watt in an ordinary product gets very hot. In an Ex product, how hot it gets in the worst fault decides whether the device is T4 at all.

## How Safe Must the Device Be? Categories and Protection Levels

Zones describe the plant. The device answers with a **category** (the ATEX term) and an **equipment protection level**, EPL (the IEC term). They say the same thing in two dialects, and a marking usually carries both.

| Zone | Category | EPL | The device stays safe |
|---|---|---|---|
| 0 / 20 | 1G / 1D | Ga / Da | even with two independent faults |
| 1 / 21 | 2G / 2D | Gb / Db | with one fault |
| 2 / 22 | 3G / 3D | Gc / Dc | in normal operation |
| mines | M1 / M2 | Ma / Mb | M1 keeps running in firedamp, M2 is switched off |

The category also determines the paperwork. Electrical equipment of category 1 and 2 needs the notified body and an audited production. Category 3 can be declared by the manufacturer alone, which is one reason why Zone 2 devices are so much cheaper to bring to market.

## How Is It Made Safe? Types of Protection

There are only three ideas. Keep the explosion in, keep the atmosphere out, or make ignition impossible. Each type of protection is one implementation of one of them.

| Marking | Name | Principle | Typical use |
|---|---|---|---|
| Ex d | flameproof enclosure | an explosion inside is allowed; the enclosure survives it and cools the flame in its gaps | motors, switchgear, heavy cast housings |
| Ex e | increased safety | no sparks and no hot spots in normal operation, by generous design | terminal boxes, motors, luminaires |
| Ex i | intrinsic safety | the energy in the circuit is too low to ignite, even in a fault | sensors, measurement and control, handhelds |
| Ex m | encapsulation | ignition sources are cast in compound | small modules, valves, power supplies |
| Ex p | pressurisation | clean air or inert gas at overpressure keeps the atmosphere out | cabinets, analysers |
| Ex o / Ex q | liquid immersion / powder filling | parts are submerged in oil or sand | transformers, capacitors |
| Ex n / Ex ec | non-sparking | reduced requirements for Zone 2 only | Zone 2 electronics |
| Ex t | protection by enclosure | dust-tight housing with limited surface temperature | everything in dust zones |
| Ex op | optical radiation | limits the power of light, which can also ignite | fibre optics, lasers |
| Ex h | non-electrical | gearboxes, pumps, brakes: friction and impact as ignition sources | mechanical equipment |

Types are combined all the time. A typical field device has an intrinsically safe sensor circuit, an encapsulated power stage and a housing that is dust-tight.

## Reading a Marking

With the vocabulary above, the line on a type plate stops being a code.

<figure>
  <img src="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/marking.svg" data-full="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/marking.svg" alt="The marking II 2G Ex ib IIC T4 Gb split into seven labelled parts: II is the equipment group for surface industry, 2G the category for gas in Zone 1 and 2, Ex means explosion protected, ib is intrinsic safety that stays safe with one fault, IIC the gas group including hydrogen, T4 the temperature class with surfaces below 135 degrees Celsius, and Gb the equipment protection level." loading="lazy">
  <figcaption>One marking, seven statements. The first two parts come from the ATEX directive, the rest from the IEC standards.</figcaption>
</figure>

This device may be installed in Zone 1 or Zone 2 of a surface plant, in any gas up to and including hydrogen, as long as that gas does not ignite below 135 °C. It may not go into Zone 0, into a mine, or, without a further marking, into a dust zone.

---

## Why Intrinsic Safety Is the Electronics Engineer's Type of Protection

All the other types put something around the electronics: a cast housing, a compound, a flow of air. Intrinsic safety changes the electronics itself. Voltage, current, power and stored energy are limited so far that neither a spark nor a hot surface can ignite the atmosphere. The circuit is safe by its own nature, which is what "intrinsic" means.

That has practical consequences that make it attractive:

- It is the only type of protection for electronics that is accepted in Zone 0.
- The housing can be light plastic instead of a kilogram of cast aluminium.
- A technician may work on the live circuit in the hazardous area, with a multimeter, without a hot-work permit.
- The cabling is ordinary instrument cable.

And one consequence that makes it hard: there is little power. Depending on the gas group, an intrinsically safe circuit has roughly a watt to work with, often less. Everything that is normal in modern electronics, the bulk capacitor, the switching regulator, the radio module, the backlight, the battery, has to be re-argued.

Intrinsic safety comes in three levels, and they map directly onto the categories:

| Level | Safe with | Safety factor | Suitable for |
|---|---|---|---|
| ia | two countable faults | 1.5 | Zone 0, 1, 2 |
| ib | one countable fault | 1.5 | Zone 1, 2 |
| ic | normal operation | 1.0 | Zone 2 |

A "fault" here is not a vague worry. It is a formal game. The examiner may assume that any component fails short or open, that any two tracks closer than a defined distance are connected, and for level ia may do so twice, in the worst combination. The design has to stay below the ignition limits afterwards. Only parts and distances that meet specific construction rules count as **infallible** and are exempt from failing.

The standard for all of this is IEC 60079-11. The three examples below show what it does to a circuit.

---

## Three Requirements That Reach Into the Circuit

### 1. The Boundary: Limiting What Can Ever Come Out

Power for a device in the hazardous area comes from the safe area, and something has to sit on the boundary that guarantees limits no matter what happens on the supply side, including mains voltage on the 24 V rail. The classic form is the Zener barrier.

<figure>
  <img src="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/barrier.svg" data-full="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/barrier.svg" alt="Circuit principle of a Zener barrier: in the safe area a 24 volt supply feeds through a fuse, past two redundant Zener diodes to ground, and through a 300 ohm resistor across the boundary into the hazardous area, where a sensor is connected. The output is limited to 28 volts, 93 milliamps and 0.65 watts." loading="lazy">
  <figcaption>The principle of a Zener barrier. Three ordinary parts, each with a defined job, each dimensioned for the worst case.</figcaption>
</figure>

The Zener diodes clamp the voltage: whatever arrives from the left, no more than 28 V appears on the right. The resistor limits the current: 28 V across 300 Ω is 93 mA, even into a dead short. The fuse protects the diodes, so that they survive long enough to do their job when the supply side goes wrong. Together they define the three numbers that are printed on every such device: Uo, Io and Po.

Now the part that surprises people. In normal operation, with a sensor drawing a few milliamps, that resistor dissipates next to nothing. But it must survive a short circuit on the output forever, which is 28 V squared over 300 Ω, 2.6 W. And an infallible component may only be loaded to two thirds of its rating. So the resistor that does nothing all day is a 4 W part, of a construction type that fails open and never short. The diodes are doubled or tripled, because one of them is allowed to fail. Each diode is sized for the full fault current the fuse lets through.

The same pattern appears inside the product you are developing, at every point where energy enters an intrinsically safe part: behind the battery, behind the charger contacts, at the interface to a non-certified module.

On the plant side this leads to the calculation I did many times at Evonik. Every intrinsically safe device carries input limits (Ui, Ii, Pi) and its internal capacitance and inductance (Ci, Li). Every source carries output values (Uo, Io, Po) and the capacitance and inductance it may be loaded with (Co, Lo). The loop is permitted if

```
Uo ≤ Ui      Io ≤ Ii      Po ≤ Pi
Co ≥ Ci + C(cable)        Lo ≥ Li + L(cable)
```

Yes, the cable counts. A few hundred metres of instrument cable store enough energy to matter.

**What it means for the decision-maker:** the parameters on your type plate decide which barriers and isolators your customers can combine your device with. Choose them with a view to what is already installed in the market, not only to what the circuit happens to need.

### 2. Stored Energy: The Capacitor That Has to Go

Limiting the supply is not enough if the circuit stores energy and can release it all at once. A charged capacitor that is shorted by a slipped screwdriver delivers its energy into the spark regardless of any resistor upstream. An inductor whose current is interrupted does the same with a voltage spike. The standard therefore limits the total capacitance and inductance in the circuit as a function of voltage, current and gas group.

<figure>
  <img src="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/capacitance.svg" data-full="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/capacitance.svg" alt="Logarithmic plot of the permitted capacitance against circuit voltage for gas group IIC. The limit falls steeply from 100 microfarads at 5 volts over 3 microfarads at 10 volts to about 125 nanofarads at 24 volts and 66 nanofarads at 30 volts. A marked point shows an ordinary 10 microfarad capacitor on a 24 volt rail, far above the limit." loading="lazy">
  <figcaption>Permitted capacitance for hydrogen (group IIC) against voltage. The axis on the left is logarithmic: every grid line is a factor of ten.</figcaption>
</figure>

At 24 V in group IIC the whole circuit may contain about 125 nF. A single ordinary decoupling capacitor on a microcontroller is 100 nF. A typical input stage has 10 µF or more. That 10 µF capacitor at 24 V stores close to 3 millijoules, against the 20 microjoules that ignite hydrogen.

The curve also shows the way out, and it is why Ex i designs look the way they do:

- **Go down in voltage.** At 5 V the limit is 100 µF. So the voltage is reduced as early as possible, and the electronics lives on low rails.
- **Split the circuit.** Capacitors are placed behind infallible resistors, so that each one can only discharge slowly, and the circuit is divided into sections that are assessed separately.
- **Encapsulate.** A capacitor that is cast in compound cannot be shorted by a screwdriver. That part of the circuit then follows different rules.
- **Choose the gas group honestly.** In IIB the limits are several times higher than in IIC. If the customer's plant has no hydrogen, a IIC approval is an expensive ornament.

Inductance is treated in the same way. The classic barrier from the first example permits about 4 mH in IIC, and the inductor of a switching regulator, the coil of a relay or a small motor all have to be argued against that limit.

**What it means for the decision-maker:** an existing product can almost never be "made ATEX" by adding protection around it. The power architecture has to be designed for the limits from the first block diagram. Gas group and voltage level are architectural decisions and belong in the requirements phase.

### 3. Distance: Why the Board Gets Bigger

The first two requirements are worthless if a fault can bypass them, if the track before the limiting resistor can touch the track behind it, or if a non-intrinsically safe circuit on the same board can feed into the safe one. The standard prevents that with distance. If two conductors are separated by at least the tabulated value, the connection between them is considered impossible. If they are closer, the examiner assumes it exists.

<figure>
  <img src="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/separation.svg" data-full="/assets/posts/atex-explosion-protection-intrinsic-safety-december-2026/separation.svg" alt="Cross-section of a circuit board carrying an intrinsically safe sensor circuit on the left and other circuits such as supply, radio and mains on the right. Two arrows show the clearance as the shortest path through air between component bodies and the creepage as the path along the board surface. A table lists typical minimum distances: 2 millimetres at 30 volts, 3 millimetres at 60 volts, and 6 millimetres clearance with 10 millimetres creepage at 375 volts, compared with about 0.2 millimetres on an ordinary low-voltage board." loading="lazy">
  <figcaption>Clearance and creepage. The values are typical table entries from IEC 60079-11; coating or casting reduces them, and the edition of the standard in force decides.</figcaption>
</figure>

On an ordinary low-voltage board, tracks run 0.2 mm apart. In an intrinsically safe design the relevant distances are measured in millimetres, ten times that and more, and once mains voltage is anywhere on the board the creepage distance reaches a centimetre. This applies between the safe circuit and everything else, across every limiting component, and through the board from layer to layer.

The consequences are concrete. Fine-pitch packages become a problem, because the distance between two pins is the distance. Anything that bridges the gap between safe and non-safe, an optocoupler, a transformer, a digital isolator, must itself meet construction requirements or be certified as a component. Conformal coating and casting buy distance back, at the price of process steps that then become part of the certified design.

**What it means for the decision-maker:** the board will be larger than the same function without Ex, and the housing with it. And the layout is part of the certificate. A layout change after certification, even a "harmless" one because a part went out of production, is a change to a certified product and has to go back through the notified body. Second sources and long-term availability are therefore decided before the certificate, not after.

---

## What Follows for Your Project

Pulling the threads together, these are the decisions that have to be made early and by the people who own the product, not left to the layout phase:

1. **Zone, group, temperature class.** Get them from the customer or the market in writing. Every step up costs: Zone 0 instead of 1, IIC instead of IIB, T6 instead of T4.
2. **ATEX only, or ATEX and IECEx, or further markets.** Doing them together is cheap. Adding one later is not.
3. **Involve the test house early.** A concept review before the layout exists costs days. A failed examination after the tooling is ordered costs months.
4. **Plan the production side.** For categories 1 and 2 the factory needs an audited quality system for Ex products. If you manufacture with a contract manufacturer, that includes them.
5. **Freeze means freeze.** Budget for the fact that later changes are certification events.

A realistic first intrinsically safe product takes noticeably longer than the same product without Ex, and most of the additional time is not the test itself. It is the iterations before it. That is the part you can shorten.

## Working With an Examiner on Your Side

This is why I do not do Ex projects alone. I work together with [Steffen Scholle](https://eximentor.de/uber-mich/), who runs ExiMentor. Steffen spent six years as an expert at DEKRA Testing and Certification in Bochum, examining exactly this kind of equipment for ATEX and IECEx, specialised in intrinsic safety, as an auditor and as a member of the standards committees behind IEC 60079. He has sat on the side of the table that says no. I come from the side that builds the product: schematic, layout, firmware, bring-up, and the supply chain behind it.

Together we develop products for hazardous areas so that the question "will the test house accept this?" is answered while it is still a line in a schematic. That covers a concept review of an existing idea, the development of an intrinsically safe circuit from the specification, and the full route to the certificate.

**If you are planning a product for a hazardous area, or if you have one that is stuck in certification, write to me:** [office@nabla-b.engineering](mailto:office@nabla-b.engineering?subject=Ex%20product%20inquiry%20via%20maxclerkwell.tech). A first conversation about zone, group and architecture costs you an hour and usually saves the first board revision. More on how I work is on the [hire page](/hire/).

---

*A note on scope: this article is an introduction, not advice on a specific product and not a substitute for the standards. The numerical values are simplified examples, the standards are revised regularly, and the edition in force and the judgement of your notified body are what counts. Do not release a design on the basis of a blog post. But if you want to know what applies to your case, I am glad to help.*
