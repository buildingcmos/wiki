---
description: 'Tour: a transistor is a switch, and billions of switches make a computer.'
---

# Chapter 0.0: What a chip is, and why it works

A chip, integrated circuit (IC), or microchip is a compacted form of electronic circuits, formed from tiny transistors, capacitors, resistors, inductors, and more! These chips are constructed on thin semiconductor materials, usually silicon.&#x20;

In this module, we will give a very brief tour to the different layers of microchips. We will start at the lowest level with transistors, then progressively zoom out to logic gates, and then finally circuits as a whole.&#x20;

### Transistors

Transistors are switches. By supplying or not supplying voltage to the gate terminal of a transistor, you can block or let current flow from the source(sometimes called emitter) to the drain(sometimes called collector) terminals.

<img src="/files/UAsEUG3LnMO4BajLt6o2" alt="Figure 1: Electronic diagram of a transistor. Here, we can see the gate, drain, and source terminals." height="223" width="254">



<img src="/files/z1H1B66jz5V0Wz9MQ3D5" alt="Figure 2: Did you know? There are many, many different sizes and families of transistors! Some families have advantages and disadvantages over/under each other, but honestly there are many out there that are very similar and can be used interchangeably. This makes choosing the right type rather complicated sometimes…" height="344" width="624">

### Logic Gates and Circuits

One transistor is a switch. That sounds boring, but a switch is all you need to do math, remember things, and run programs. Here is how switches stack up into a computer.

#### Binary

Chips don't deal with in-between values. A wire is either at a low voltage (we call that 0) or a high voltage (we call that 1). Because we only have to tell two levels apart, small amounts of noise don't break anything. That is the whole reason digital electronics is so reliable.

#### Logic gates: switches that make decisions

This is the first step after transistors! A logic gate is a small group of transistors that takes one or more input wires(0s and 1s) and produces an output wire based on a simple rule.

The simplest logic gate is the NOT gate, colloquially referred to as the Inverter. This gate flips its input: 0 becomes 1, and 1 becomes 0.

Here is how you build one with a transistor and a resistor:

{% embed url="https://buildingcmos.github.io/falstad-gitbook-embed/" %}

* The output is connected to the power supply through a resistor, so by default it sits at 1.
* The transistor sits between the output and ground, and its gate is the input.
* Input = 1: the transistor turns on and connects the output to ground, so the output drops to 0.
* Input = 0: the transistor stays off, the resistor pulls the output up, and the output is 1. Boom!

Here’s all the basic logic gates:

OR: Two inputs, one output. Returns 1 if either input is 1, otherwise returns 0\
AND: Two inputs, one output. Returns 1 if both inputs are 1, otherwise returns 0\
XOR: Two inputs, one output. Returns 1 if exactly one input is 1; returns 0 if neither or both are.\
\
There exist inverted versions of each of these that return the opposite of what they would normally return: NOR, NAND and XNOR.

![Fig 4: Commonly used logic gates. Note that the buffer gate simply returns its input, and is used to boost the signal strength… not very important or relevant.](/files/a7Nu285xBBOpmWgbo5jd)

Did you know? NAND and NOR are examples of universal gates. This means that any other logic gate can be built using multiple of one of them. This makes them mass produceable and cheap, leading to funny situations where AND gates are made of only NAND gates... even though NAND gates are actually less complicated than AND gates, you wouldn’t expect this!

### From gates to circuits

Now we zoom out. If you wire gates together, they start doing useful things.<br>

* Adders. Combine an XOR and an AND and you can add two single-bit numbers(a half adder). Chain adders together and you can add numbers of any length. This is the first step toward a calculator!
* Memory. Connect two inverters in a loop so each one feeds the other, and the circuit holds a 0 or a 1 indefinitely. That loop is a single bit of memory (a latch), and it is the core of the SRAM in a processor's cache.
* A clock. A steady on/off signal that ticks millions or billions of times per second so everything stays in step.
* Registers, multiplexers and decoders. The workhorse building blocks for storing numbers, picking between signals and selecting memory addresses.
* A processor. Put adders, memory, a clock and control logic together and you have a CPU. Modern ones have billions of transistors, but at the lowest level every one of them is a switch in a gate like the ones above.
