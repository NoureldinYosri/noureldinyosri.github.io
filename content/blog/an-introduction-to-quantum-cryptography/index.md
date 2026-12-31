---
title: "An Introduction to Quantum Cryptography"
date: 2022-10-03
summary: "Background and notes on my MIT 8.06 term paper introducing quantum cryptography."
---

Earlier this year, I took MIT's online version of 8.06 Quantum Physics III. As part of the coursework, students in the verified track were required to write a paper about an application of quantum physics. I chose to write mine on quantum cryptography since I have been fascinated by quantum computing ever since I took UC Berkeley's [online course](https://www.mooc-list.com/course/quantum-mechanics-and-quantum-computation-edx) in 2013–2014.

Here is [the paper](intro-to-quantum-cryptography.pdf) in case you do not want to read the rest.

{{< figure src="hero.gif" alt="Quantum cryptography diagram" caption="source: " attr="Mart Haitjema" attrlink="https://www.cse.wustl.edu/~jain/cse571-07/ftp/quantum/" >}}

## Background

I have been fascinated by quantum physics since I was a teenager; at that time I couldn't think of becoming anything other than a mathematician or a theoretical physicist. I did not wait until starting college; instead I made my way through college-level math and physics textbooks and video lectures like *Mathematical Methods for Physics and Engineering*, *University Physics with Modern Physics*, the Oxford lectures on quantum mechanics, and some introductory notes on relativity.

And even though life had a different opinion and I ended up being a software engineer, I still read a lot of math and physics books, take online courses, and contribute to Google's open-source quantum computing library [Cirq](https://github.com/quantumlib/Cirq).

## The Paper

Initially I wanted to write an introduction that assumes no prior knowledge beyond high school physics. I also wanted to cover a lot more topics; however, I was constrained by three factors:

1. A 7-page limit.
2. Peer reviews on the first draft suggested that I cut down on the prerequisites since the audience was fellow students who are already familiar with the physics.
3. I realized that if I covered everything I wanted to cover, the paper would turn into a survey of the field, which was not my intended goal—though I might eventually write one.

The paper ended up getting 90% of the score. Reading through it again, I wanted to change and improve a few things, but I realized I would end up rewriting it. I did add one minor change where I discuss the proof that the probability of an error in one of the algorithms dies exponentially quickly: I originally referred the reader to the complicated combinatorial proof in *Quantum Computation and Quantum Information*, though I kept thinking the formula seemed familiar and couldn't place it. A few months later I was revising probability and statistics when I remembered Hoeffding's inequality and noticed that the result I needed follows by direct substitution into it.

[Paper link](intro-to-quantum-cryptography.pdf).
