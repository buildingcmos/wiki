---
description: >-
  Commercial fab vs. university cleanroom vs. Hacker Fab. What 5 µm and 1 µm
  mean next to modern nodes. Reading the CMU, Toronto and IIT Bombay docs.
---

# Chapter 0.3: The whole process

## Semiconductor Processes

You probably guessed it, but by simply doing a process to the whole resist-covered wafer, we only affect the uncovered regions!\
Now, time for me to finally throw a bunch of terms at you that are relevant to this process. You don't need to know all of these super well for now:

1. Substrate: Another name for the base material of the wafer.
2. Die: A small cutout of a wafer, typically square shaped. They can be blank dies, or finished chips
3. Spin Coating: As explained in the last chapter, spin-coating is the process of spinning a die or wafer at high speeds to cover its surface with a uniform film of a chosen chemical. By varying the RPM of the coater and the coating time, you can vary the thickness of the film.
4. Etching: The process of removing material in unexposed regions, primarily achieved with acids or bombarding the surface with ions
5. Doping: The process of adding impurities to silicon. Why we would want to add impurities to such a pure material will be covered later, but it's what allows us to create P-type and N-type regions. Primarily down through ion implanting(high energy impurity ions knock out silicon atoms) or diffusion doping(the wafer disolves a doping solution in the exposed regions of the wafer, and the exposed regions are doped)
6. Oxidation: The process of creating an oxide layer on wafers. Silicon, when heated and/or exposed to steam, slowly turns into Silicon Dioxide(SiO<sub>2</sub>). What's unique about silicon dioxide is that it's very easy to make and it's a very good insulator. It is often called glass, which is sort of true. When we think of glass, we imagine window-pane glass, but this glass contains a lot of impurities, while the oxide created in this case is almost entirely just silicon dioxide.
7. Metalization: The process of adding metal layers on the substrate. This is usually rather complicated as silicon readily oxidises in open air, leading to an omnipresent, even incredibly thin, oxide layer on top of the substrate. It's kind of hard to bond metal to even a single Silicon Dioxide molecule, but doable!
8. Thin Film Deposition: The process of adding a thin film of material on the substrate. "Thin" can mean anything, but it's usually within the tens of nanometers. Done through either chemical or physical deposition. This process is usually rather hard, and will be a challenge at CMOS!

Again, you don't need to know what doping is for now. In this chapter, I'm hoping to show the process for making a **very simple diode**. Diodes work by having two semiconductors in contact have different dopant-types. \
\
They are probably one of the most simple semiconductor devices, so let's start here!\
&#x20;\
I will be using a software called [Fabublox](https://www.fabublox.com/) to create this visualizations. If you are apart of the process/fabrication team, you will be introduced to this software later on.\
\
I first select a substrate material. Here, I will be using a typical silicon wafer.&#x20;

<figure><img src="/files/WKCh8DwJ0AhEEHM6HlwG" alt=""><figcaption><p>Fig 1: The first step of this process! Silicon is by far the most common substrate material for its versatility and elemental abundance(it's cheap!)</p></figcaption></figure>

From left to right, these images show a preview of the wafer, the stack of layers with additional details, and a blank stack of the layers. Right now, we only see a white layer, representing the silicon. Note that these layers will not be to scale!\
This wafer has a **p-type dopant**. This means we need to create a region with a n-type dopant to create a diode. To achieve this, we first add photoresist:<br>

<figure><img src="/files/9ubAY1zI1iJd1aJ5DGKr" alt=""><figcaption><p>Fig 2: Spin-coat photoresist</p></figcaption></figure>

We use a spin-coater to create a thin film of a positive photoresist. Next, we expose this photoresist using photolithography:\
&#x20;

<figure><img src="/files/13O9V5EdRFIEKdZKrXHK" alt=""><figcaption><p>Fig 3: Photolithography: shine light through the mask to expose the resist.</p></figcaption></figure>

There are many types of photolithography machines out there. At CMOS, we will be building the **Stepper v2.1+**, a stepper-type lithography machine, short for step-and-repeat. It moves the wafer step by step, and exposes the wafer every time it pauses. Since this is positive photoresist, the exposed region on the left changes chemically. We can then use a developing solution to utilize this chemical difference, and disolve the developed photoresist.\
Photoresist manufacturers will usually provide guidance on what corresponding solvents to use to develop a resist its datasheets.&#x20;

<figure><img src="/files/RmAOhFzIcNqslIhLdz6w" alt=""><figcaption><p>Fig 4: Develop the resist</p></figcaption></figure>

\
Next, we want to dope the exposed region. This process and the choices that will be made will be explained much later down the line, so you don't need to understand this. There are many ways to dope wafers, but here will be doing **diffusion doping**. We will be coating the wafer in a thin film of a doping solution containing the element we want to implant into our wafer, and then we will bake the wafer at a very high temperature. The dopant solution will literally get disolved by the wafer, and the dopant atoms will be uniformly distributed in the crystal structure.

<figure><img src="/files/exg7Wy6ml6KtoV1YbBts" alt=""><figcaption><p>Fig 5: Spin-coat dopant and diffuse at high temperature</p></figcaption></figure>

We can see that the baking step (#5) develops a green layer within the substrate. This means that P-type dopant atoms successfuly got diffused within the wafer. \
The next step is to _deglaze_ the dopant, to remove any remaining dopant solution.

<figure><img src="/files/173ltUEOoFPxQqv9SmPd" alt=""><figcaption><p>Fig 6: Deglazing, aka removing dopant solution</p></figcaption></figure>

If you look at the top, you would see that this process is completed using a solution bath of **diluted HF**. HF stands for **Hydro-fluoric Acid**, and it's one of the biggest risks at CMOS. Quick interjection before you start googling stuff, just take this as a fact if you don't want to see gruesome photos of necrosis online. There will be a whole section dedicated to just this acid and safety, but it's widely considered to be one of the most dangerous commonly used acids in the world. It's a necessity as it's one of the only acids that can reliably etch Silicon Dioxide and other materials used in the fabrication process.

<figure><img src="/files/VUiIVaj4eBeosEkzK7Ou" alt=""><figcaption><p>Fig 7: We lift-off the resist</p></figcaption></figure>

And now we lift-off! Well not literally. "**Lift-off**" means to remove photoresist, and to take any layers above the photoresist with it.\
Boom! We now have a p-type doped region in a n-type doped wafer. If you connect the positive terminal to the n-type substrate and the negative terminal in the p-type well, the diode will block the flow of currrent!\
&#x20;\
Once the doped regions are created, you're supposed to create metal connections.&#x20;

<figure><img src="/files/IzCvFThYvwryOlNspuOa" alt=""><figcaption><p>Fig 8: A simplified process flow of the metalization steps.</p></figcaption></figure>

Here's a simplified example of the metalization process. Take note of the same 4 lithography steps of resist application, exposure, developing and lift-off! **Sputtering** is a commonly used method of depositing a thin layer of metal on top of the substrate. It functions by gently shooting a metal plasma at the target material. After removing the resist, we can thicken this initial layer of metal through **electroplating** in a solution bath containing metal ions that we want to be deposited on the seed metal layer.\
\
And we're done! As you can see, semiconductor devices are built through sequential and repetitive steps of lithography and other processes. This set of processes to build a device is typically called a **process flow**. To simplify the process, I didn't include many baking required steps or cleaning steps between these as they weren't worth mentioning for the overview, therefore the real process flow would be a bit longer. Fabublox has many public examples of process flows that you can look through. [This device for example](https://www.fabublox.com/designer/60d912ff-776a-4c6f-af3b-7f2bd141847d)has 67 steps, from initial substrate to final electrical testing (scroll down to see the different sections).\
Nowadays, the most advanced chips have upwards of **1000 steps,** requiring **months** for each wafer to be built. Therefore, just putting machines a few meters closer to each other can shed just a few seconds from every trip, saving thousands of hours when scaled to a whole facility.\
\
[Optional: A Fab-tour video. This could help complete your overview on this subject and give you a well-rounded foundation!](https://www.youtube.com/watch?v=2ehSCWoaOqQ)
