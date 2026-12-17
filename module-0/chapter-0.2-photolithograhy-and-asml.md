# Chapter 0.2: Photolithograhy and ASML

Briefly, we need to discuss the difference between semiconductor _materials_ and semiconductor _devices_.



{% columns %}
{% column width="58.333333333333336%" %}
<figure><img src="/files/M16R6KHgM0zkuKOwoaAy" alt=""><figcaption></figcaption></figure>


{% endcolumn %}

{% column width="41.666666666666664%" %}
<p align="center"><img src="/files/hYrFHW6xh4GnrTyTuSAO" alt=""></p>


{% endcolumn %}
{% endcolumns %}

<p align="center"><sub><em><mark style="color:$secondary;">Fig 1: Semiconductor devices (up) and semiconductor materials (down)</mark></em></sub></p>

The usual definition is that a semiconductor material is a material with a conductivity that is between that of conductors(like metal) and insulators(like rubber). This is... kind of thin. Although it is true, what makes semiconductor materials truly useful is the fact that because they're somewhere between the two, we're easily able to modify the material to lean more towards a conductor or insulator!&#x20;

Semiconductor devices, on the other hand, are electronic devices that rely on the properties of semiconductor materials. This distinction will be important moving forward so we know what were talking about!\
**Important Note:** Sometimes when we talk about semiconductor devices, we refer to the packaged boxes as seen in Fig 3.1, but sometimes we refer to the actual chips inside of them.

We are now ready to begin talking about how semiconductors are built!

<figure><img src="/files/8Nscn6csa9P7KEITPT4d" alt=""><figcaption><p>Fig 2: Isometric(left) and cross-sectional(right) view of a MOSFET device. You do NOT need to understand what is being labeled! By running a voltage through the gate terminal, power flows through the source region, through the channel region and out the drain region. How this works is a later chapter thing!</p></figcaption></figure>

At its most fundamental level, a semiconductor device can be thought of as a large and intricate lego tower. Fig 3.2 shows the cross-sectional view of a MOSFET device, a common type of transistor. These cross-sectional views of devices are very common, so get comfortable with them!

The different colors represent different materials:

* Blue: p-type Silicon
* Grey: n-type Silicon
* Black: Unspecified metal, potentially copper
* White with black dashes: Silicon Dioxide (SiO<sub>2</sub>)

### Photolithography Systems and ASML

To build such a device, we need to start with a **silicon wafer**. Silicon wafers are thin, circular cross sections of extremely pure(usually at _least_ 9 nines of purity, or 99.9999999%!) crystalin silicon ore. How these wafers are made are irrelevant for our work at CMOS, as we will be purchasing pre-fabricated wafers. Then, using just a small selection of machine types and many different unique chemicals, we are able to build anything from diodes and lasers, to GPU nodes and memory.

While many machines are necessary to make even the most basic of devices, the most important machine _by far_ is the **Photolithography Machine.**&#x20;

<figure><img src="/files/NwakLZr4pJN57qFFf2Ek" alt=""><figcaption><p>Fig 3: A photo of ASML's newest generation of lithography machines</p></figcaption></figure>

The word photolithography can be split into _photo_, _litho_ and _graph_. In Latin, these words respectively mean "light", "stone" and "write". So photolithography, or just lithography for short, is the process of engraving some stone-like material with light.

_Minor note: Lithography is also a process used in regular paper printing, so watch out for that confusion! Use the term photolithography when there's ambiguity_

The history of lithography machines has been defined by eras, and we are currently (as of the time of writing) well into the **EUV era**. EUV stands for **Extreme Ultra-Violet**, as the light utilized by this generation of lithography systems has a wavelength of exactly 13.5nm, exiting the realm of visible light and entering the realm of ultraviolet light (why this design choice was made and its implications and complications will be explained later!).

At the time of writing (December 2026), the only entity that has been been able to commercialize EUV systems is **ASML**, a Dutch technology company. Your engineering laptop's computer parts are highly likely to have, at some point, passed through some of ASML's machines, as every high-end computer part nowadays is produced using their machines, and foundries such as TSMC are incredibly relient on them. ASML is also relient on **ZEISS**, a German optics company, and the only company in the world able to create the most polished mirrors and lenses in the world that are used in ASML's machines.

#### The Process

Lithography works on an incredibly simple concept. We only need six components:

1. A silicon wafer
2. Photoresist
3. A developing solution
4. A mask
5. A spin coater
6. And a 100M$+ photolithography machine to expose the resist.

Got all of that? Great!

**Photoresist**, colloquially called **resist**, is not a tool or machine, but a type of chemical that is uniquely sensitive to light. When exposed to light of certain wavelengths, their chemical composition will alter, and we can use this to our advantage to selectively remove the exposed part or the non-exposed part of the photoresist. We can also use the mask to block light from exposing certain regions of the wafer.

<figure><img src="/files/dN7Swl4LKbrnoaY7aFob" alt=""><figcaption><p>Fig 4: A diagram showing the process. This isn't a great image as it doesn't show the spin-coating process. For a definition of negative and positive photoresist, keep reading!</p></figcaption></figure>

Tada! Photolithography. For such a complicated machine, the process isn't even that complicated\
There are therefore multiple steps:

1. You place photoresist on the wafer. It's typically in liquid form, so there's nothing special about this.
2. You spin the wafer using the **spin coater**. This coats the wafer in a **very thin but uniform** layer of resist
3. Expose the wafer using the mask and photolithography machine. The exposed parts of the photoresist change chemically
4. Cover the wafer in a developing solution, and the weakened photoresist is removed.&#x20;

#### Positive vs Negative Photoresist

You might've noticed that there are two types of photoresist in Fig 3.4, positive and negative. To remember what each of them do properly, remember this mnemonic device:

Positive = Parts disappear

This means that the exposed parts of photoresist disappear when developed. In my experience, negative photoresist is rarely used but is still kept readily available in fabs, as it is cheaper to buy an inverse photoresist than create a negative of the mask.

#### The Photomasks

I'm going to keep this part short as masks are incredibly boring, and we will actually be sidestepping masks at CMOS!&#x20;

<figure><img src="/files/OYxzK94QCbXkpntSagBd" alt=""><figcaption><p>Fig 5: A photomask of some unknown chip. If you ever figure out what chip it is, email me at qkasriel@olin.edu!</p></figcaption></figure>

Photomasks/masks/reticles are usually opaque plates with transparent regions to let light through and expose certain regions of a wafer's resist. \
\
Reticles are their whole ordeal to build, as you need to create very thin but opaque lines in certain regions. However, once built, they will usually survive past when the generation of chips they were used to manufacture are irrelevant, so they don't have to be manufactured in large quantities.\
\
The lithography system that we will be building at CMOS uses a **DLP projector module**, which is basically a very, very accurate projector. Because of that, we will simply be directly projecting the image that we are trying to create, and therefore we won't need a mask for our work.&#x20;

### ... But Why?

Why do lithography? After this whole ordeal, all we're left with is a silicon wafer with some regions covered by photoresist: if this sentence did not make it obvious, here's two additional hints as to why this is actually so powerful:

1. Photoresist is rather chemical resistant. It is able to resist most acids, exposure to ion bombardement, and many reactive gases for at least a moderate amount of time
2. Light can be scaled infinitely up and down using lenses and mirrors and some distance.

So we have a wafer, where some parts are covered and some are exposed to the open air. The cover is resistant to most things for at least a little time, and we're able to change the size and shape of these covers at will.\
\
One last hint: To build billions of nanoscopic transistors at scale, we can't build them transistor by transistor. We need to build them efficiently, at scale, while mantaining a very high resolution. Ponder about this for a few moments before revealing the answer in the next chapter.
