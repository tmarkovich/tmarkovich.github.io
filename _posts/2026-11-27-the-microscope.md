---
layout: post
title: "Pond Water"
subtitle: "On LLMs, mathematics, and what's left for us"
category: essays
comments: true
---

For anyone mathematically inclined, the last three months have felt, for the first time, like we're in the "foothills of the singularity" as Demis Hassabis has often said. Indeed, they've been so shocking that Scott Aaronson has published a blog post titled [HOLY SHIT](https://scottaaronson.blog/?p=10379). We've seen the Exponential Time Hypothesis refuted, $\omega=9/4$ for matrix multiplication, the Riemann hypothesis is now the Riemann Theorem, and Navier-Stokes has been proven to blow up. All of these results have been formalized with Lean and we have no reason to not believe that they're true. It feels like every week another problem that has served as a guiding light for a generation of mathematicians falls. And a little closer to home, Fable even finds more elegant proofs for some of the theorems in my recent papers. It appears that the only reason Fable hasn't scooped my work yet is that it's more obscure than a Millennium problem.

So what are we to do? The natural reaction is despondency -- if the deepest open problems fall to an agent swarm in a long weekend, what's left for us? I think that the question is framed incorrectly, because it assumes that the work of mathematics revolves narrowly around the enterprise of constructing proofs. This perspective is most readily attributed to Hilbert in his debate with Brouwer during the foundational crisis; and Lean can be viewed as the logical end of Hilbert's program. In resolving this dispute in Hilbert's favor, we've constructed machines that can prove and invent; which then leads us back to Poincare's question loosely stated as "what does any of this mean?"

To understand that, we can explore biology just after the microscope.

Before it, life was complicated enough that we constructed entire religious theories. Then, Leeuwenhoek pointed a lens at some pond water in the late 17th century, and found it teeming with life. Doctrines such as spontaneous generation, or miracles, that may have seemed settled started to give way. It must have felt as jarring then as this all feels now. Because the microscope was new, you could point it at just about anything and see something no one had ever seen before. Whereas before, discovery was scarce, it was no longer. I'd argue that this is where we are today with LLMs -- they're the instrument and every open problem is a drop of pond water to point our new microscope at.

The influx of discovery didn't end biology, however. Leeuwenhoek saw animalcules in the 1670s, but cell theory didn't arrive until the 1830s with germ theory arriving even later after that. The century and a half between was spent turning the observations into hypotheses and laws. However, the microscope only returned raw images for us to interpret and hypothesize about -- LLMs are returning certified conclusions. In some sense it can feel as if we've constructed oracles. But I'd argue instead that these proof certificates aren't so different from the microscope images after all. This is because the central task -- the understanding -- hasn't been automated.

In 1908 Poincare argued that an isolated fact is nearly worthless. It only matters when placed in context against other similar facts to reveal laws. He wrote:

> "The true discoverer will not be the workman who has patiently built up some of these combinations, but the man who has brought out their relation."

He further went on to give a unit of value: "the importance of a fact is measured by ... the amount of thought it enables us to economize." By Poincare's measure of thought saved, a 17-million-line proof is a bare fact whose soul hasn't yet been found. Hamming said something adjacent when he wrote that "the purpose of computing is insight, not numbers". He would then go on to argue that the scarce skill is not technique but choosing important problems, and having the taste to know which results matter. As execution got cheaper, Hamming observed that problem taste mattered even more.

So this all resolves where many others have arrived before -- LLMs have allowed us to move faster, but the human work still revolves around understanding the _why_. There's a sense in which this is a distinctly human task. We'll further need to work more on generalizing farther and faster now that implementation is so cheap. Any new proof technique should just be dropped into claude and tried on every problem imaginable at this point. And finally, when discovery is abundant, we must still provide the guidance as to what is worth discovering. In a sense this is Poincare's question coming around after Hilbert's win.

There's a sense in which this resolution can feel like the consolation prize, but it's really not. It's the cell-theory work, which is what transformed biology from mysticism into an actual science. This is the opposite of an ending and I'm incredibly excited by the future.
