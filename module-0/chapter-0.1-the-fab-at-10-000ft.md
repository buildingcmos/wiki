---
description: >-
  A wafer's journey: clean, oxidize, pattern, etch, dope, metalize, test. Tour
  of how every tool in our budget maps to a step.
---

# Chapter 0.1: The Fab at 10 000ft

### Tiny, Tiny Bits!

Transistors have gotten small… like the smallest structures humans are capable of making! Since the invention of the MOSFET in 60s’ at Bell Labs, there has been a race to the bottom, to making transistors smaller. You have probably heard of Moore’s Law, an observation proposed by American engineer Gordon Moore. According to this observational trend, the count of transistors on chips should double every two years.

<img src="/files/uJU8v1OIQHD99wDxHI2w" alt="Fig 1: Transistors count on microprocessors over time. The trend has been pretty accurate! Note the logarithmic scale, and note that this isn’t a “law” in the physical sense, more so an observed trend." height="400" width="569">

To fit so many transistors on chips, their size has had to shrink to an insane degree. Most of the world’s most cutting edge chips are fabricated(fabbed) by the Taiwanese company TSMC. We will discuss more about them briefly, but their latest commercial generation of transistors are roughly 10-20nm in size. In general, 1nm is typically about 3-4 silicon atoms.&#x20;

![Fig 2: Photograph of a transistor captured with specialized microscopes. Look at the scale on the top right! This is actually very large by today’s standards.
](/files/giLVvExKOelh8ohzJR3I)

### Fabs and Cleanrooms

![Fig 3: A photograph of one of TSMC’s Fabs cleanrooms. The yellow light is used to protect photo-sensitive chemicals from higher energy wavelengths of light(blue and beyond).](/files/Qzvtd0pGBQwYzfDXCMQ2)

Fabs, or semiconductor fabrication plant/foundries, are enormous facilities with one goal, to produce computer chips. These started as disconnected and small facilities across countries in regular factories, but as transistors got smaller, particles like dust led to more and more defects.

To solve this problem, fabs were built with cleanrooms: rooms where the concentration of tiny particles is significantly smaller than the outdoors.

![Fig 4: A diagram of cleanroom filtering systems. In the cleanest facilities, the air might go through multiple stages of filtration before being pumped back in: Pre-filtration, Medium Efficiency filtration, and Terminal High Efficiency Filtration](/files/MGR9hm9hJZIfoakJ4p2F)

![Fig 5: Did you know? The cleanliness of cleanrooms is measured using an ISO standard, measured in particles per cubic meter. According to this table, for example, there should in theory be no particles larger than 1 micron in an ISO2 level facility.](/files/OJNnGfhOpBfAlNS86257)

Did you know? Cleanrooms are not only used in fabs. They’re also used in the medical industry! Surgery rooms are usually at least ISO7, while surgery at ISO5 shows up in ultraclean zones over the table for things like joint-replacement surgery. NASA sometimes also needs cleanrooms! Why send a mars rover to search for life if it’s already contaminated with life before it’s even taken off the launch pad?

Humans shed skin cells, sweat, have oily skin, lose hair and otherwise create many macro and microscopic particles that can contaminate cleanrooms. To minimize the contamination, every individual that enters a cleanroom must wear semiconductor/bunny suits.

<div><img src="/files/RIvROzCJY074FG3M0vbn" alt="" height="408" width="272"> <img src="/files/IIHo1jjHGAR3WgOdavXo" alt="" height="410" width="250"></div>

<p align="center"><sup><em><mark style="color:$info;">Fig 6: Photograph(left) and diagram(right) of bunny suits. Every fab does it a bit differently, but gowning in fabs is usually an elaborate and careful process.</mark></em></sup></p>

#### Scaling and FOUPs

Over time, as transistors got smaller and smaller, moving parts between facilities became increasingly impractical. This meant that fabs had to get bigger, and include the whole process. Because of this, today, Fabs are some of the biggest buildings in the world. Elon’s recently(at the time of writing) announced Terafab will be(again, as of writing) the biggest building in the world!

This makes these facilities massive investments. Not only are the machines included in this process insanely expensive(Up to hundreds of millions of dollars!), but cleanrooms require billions of dollars in raw materials, and the initial capital of building fabs can be upwards of $10 000 per square foot. Scale that up to the biggest buildings in the world, and you get something insanely expensive. TSMC’s planned 1.4nm process fabs for example, will be mass-production ready by late 2028, and would’ve cost a forecasted 48.5 billion dollars to build.

There are therefore very few cutting edge fabs in the world, so the few that exist are super-duper optimized. One example of this optimization is with FOUPs! Chips are typically built on thin slices of silicon called wafers. To move these wafers around facilities, they are stored in boxes called FOUPs(front-opening unified pod). <br>

<img src="/files/Ne02yR3Y4l5RnobVVMD3" alt="Fig 7: An arm taking a wafer out of a FOUP." height="313" width="446">

Did you know? FOUPs do more than just store wafers; they also have even cleaner air within them! They can be as clean as ISO1, which is insanely clean. Wafers are usually only taken out of FOUPs and into the Fab’s air for research. During commercial production, they’re only taken out when inside of the machines. There’s a gate on the side of FOUPs, and they are connected to machines through a whole mating process very similar to the docking of spaceships. Fabs are still kept in cleanrooms though, as the cleanroom helps as an initial step to keeping the interior of FOUPs and the wafers clean.

[A short video showing a FOUP getting picked up and driven away! Aren't Fabs so cool?](https://www.youtube.com/watch?v=va8WMa51ga0)

[Another short video showing an already connected FOUP unloading its wafers with an arm within the machine.](https://www.youtube.com/watch?v=XeCOUzE_E7I)

Fabs are laid out like small cities. There are roads, some wider than others. In fact, the most commonly travelled ones are sometimes wide enough for small vehicles, allowing technicians and researchers to easily move all across the fabs. Typically, there is one or multiple very big rows called the aisle, which split off into many bays on the side. Then, there are rooms on the sides of the bays where the production equipment is actually stored.

These machines are kept in different rooms instead of being placed in the bays for numerous reasons, namely being that we can keep any miniscule amount of contaminants released by one machine within one room; So one machine that has a chemical that can very easily contaminate the process of another machine is typically kept away from that aforementioned other machine!

However you do want machines that are often used to be as close as possible to every other machine to reduce the time wasted on transportation. So a middle ground must be found! Another example of optimization.

![Fig 8: Typical layout for a fab. In my experience, this isn’t always the case, sometimes there’s another aisle instead of a bay. Also keep in mind that the scale of this image makes it look like each of the production rooms are tiny squares, but in reality these can still very well be massive rooms! Fabs are huge!](/files/GHA2BZpCyLqG4vxOUrW3)

#### Secrecy

It is hard to find a lot of information about Fabs, how they’re built and what’s inside of them because they’re typically considered to be national or corporate secrets. For example, I had to sign an NDA with the French government at the start of my internship, and was therefore unable to take photos, and I’m unable to discuss certain details of what I saw. This detail(TODO too soon to tell) might occasionally be a pain in the freaking butt. We will not be reinventing the wheel at CMOS, but sometimes we may have gaps of knowledge because there just isn’t public research on this topic. We will therefore have to bridge that gap ourselves and with the rest of the hacker fab community!
