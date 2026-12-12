---
layout: slides_mila_towhee
title: "GFlowNets to generate materials and molecules with desirable properties and constraints"
---

name: rl4xs-neurips26
class: title, middle, hide-slide-number

##  GFlowNets to generate materials and molecules with desirable properties and constraints

Alex Hernández-García (he/il/él)

.turquoise[[Reinforcement learning for experimental sciences - Workshop, NeurIPS](https://icml.cc/virtual/2026/affinity-event/54097) · Paris · December 12th 2026]

.center[
<a href="https://mila.quebec/"><img src="../assets/images/slides/logos/mila-beige.png" alt="Mila" style="height: 4em"></a>
&nbsp&nbsp&nbsp&nbsp
<a href="https://www.umontreal.ca/"><img src="../assets/images/slides/logos/udem-white.png" alt="UdeM" style="height: 4em"></a>
]

.center[
<a href="https://www.obvia.ca/"><img src="../assets/images/slides/logos/obvia_gray.png" alt="Obvia - Observatoire international sur les impacts sociétaux de l'IA et du numérique" style="height: 2.5em"></a>
&nbsp&nbsp&nbsp&nbsp
<a href="https://institut-courtois.umontreal.ca/"><img src="../assets/images/slides/logos/institut-courtois.png" alt="Institut Courtois" style="height: 2.5em"></a>
&nbsp&nbsp&nbsp&nbsp
<a href="https://ivado.ca/"><img src="../assets/images/slides/logos/ivado.png" alt="IVADO" style="height: 2.5em"></a>
]

.smaller[.footer[
Slides: [alexhernandezgarcia.com/slides/{{ name }}](https://alexhernandezgarcia.com/slides/{{ name }})
]]

.qrcode[![{{ name }}](../assets/images/slides/qrcodes/{{ name }}.png)]

---

count: false
name: title
class: title, middle

### Motivation: facilitating scientific discoveries

.center[![:scale 30%](../assets/images/slides/climatechange/demo.jpg)]

---

## Why scientific discoveries?

.context[Climate change is a major challenge for humanity.]

<br><br>

.center[
<figure>
	<img src="../assets/images/slides/climatechange/ipcc_warming.png" alt="Observed (1900–2020) and projected (2021–2100) changes in global surface temperature (relative to 1850–1900)" style="width: 100%">
  <figcaption>.smaller[Observed (1900–2020) and projected (2021–2100) changes in global surface temperature relative to 1850–1900 (adapted from: <a href="https://www.ipcc.ch/report/sixth-assessment-report-cycle/">IPCC Sixth Assessment Report</a>)]</figcaption>
</figure>
]

.conclusion["The evidence is clear: the time for action is now." .smaller[IPCC Report, 2022]]

---

## Why scientific discoveries?

.context[Climate change is a major challenge for humanity.]

.center[
<figure>
	<img src="../assets/images/slides/climatechange/who_climate_health.png" alt="Climate change presents a fundamental threat to human health." style="width: 100%">
  <figcaption>.smaller[Climate-sensitive health risks (adapted from: <a href="https://www.who.int/news-room/fact-sheets/detail/climate-change-and-health">World Health Organization</a>)]</figcaption>
</figure>
]

.smaller[
* Environmental factors take the lives of around 13 million people _per year_.
* Climate change affects people’s mental and physical health, access to clean air, safe water, food and health care.
]

.full-width[
.conclusion["Climate change is the single biggest health threat facing humanity." .smaller[[WHO and WMO](https://climahealth.info/), 2024]]
]

---

## Why scientific discoveries?
### The potential of materials discovery

.context["The time for action is now"]

> "Limiting global warming will require major transitions in the energy sector. This will involve a substantial reduction in fossil fuel use, widespread electrification, .highlight1[improved energy efficiency, and use of alternative fuels (such as hydrogen)]." .cite[IPCC Sixth Assessment Report, 2022]

> "Reducing industry emissions will entail coordinated action throughout value chains to promote all mitigation options, including demand management, .highlight1[energy and materials efficiency, circular material flows]." .cite[IPCC Sixth Assessment Report, 2022]

--

<br>

.conclusion[Mitigation of the climate crisis requires innovation in the materials sector.]

???

Antimicrobial resistance

- https://www.who.int/news-room/fact-sheets/detail/antimicrobial-resistance
- https://www.who.int/news-room/feature-stories/detail/donors-making-a-difference--climate-change-and-its-impact-on-health
- https://www.who.int/news/item/31-10-2022-who-and-wmo-launch-a-new-knowledge-platform-for-climate-and-health
- https://www.who.int/news/item/08-02-2024-who-medically-important-antimicrobial-list-2024
- https://cdn.who.int/media/docs/default-source/gcp/who-mia-list-2024-lv.pdf?sfvrsn=3320dd3d_2
- https://www.who.int/publications/i/item/9789240047655

---

## Why scientific discoveries?
### The potential of drug discovery

.context[Drug discovery and vaccine development play a crucial role in modern healthcare systems.]

.right-column-33[
.center[![:scale 100%](../assets/images/slides/drugs/who_amr.png)]
]

---

count: false

## Why scientific discoveries?
### The potential of drug discovery

.context[Drug discovery and vaccine development play a crucial role in modern healthcare systems.]

.right-column-33[
.center[![:scale 100%](../assets/images/slides/drugs/who_amr.png)]
]

.left-column-66[
.highlight1[Bacterial antimicrobial resistance] contributed to 4.95 million deaths in 2019. .cite[World Health Organisation (WHO), 2023]

WHO's latest annual review identified 27 antibiotics in clinical development that address WHO bacterial priority pathogens, of which .highlight1[only 6 were classified as innovative].

"The recently approved antibacterial agents are .highlight1[insufficient to tackle the challenge] of increasing emergence and spread of antimicrobial resistance". .cite[World Health Organisation (WHO), 2021]
]

---

count: false

## Why scientific discoveries?
### The potential of drug discovery

.context[Drug discovery and vaccine development play a crucial role in modern healthcare systems.]

.right-column-33[
.center[
<figure>
	<img src="../assets/images/slides/drugs/who_notimetowait.png" alt="No time to wait" style="width: 55%">
  <figcaption><small>"No time to wait". Source: <a href="https://www.who.int/docs/default-source/documents/no-time-to-wait-securing-the-future-from-drug-resistant-infections-en.pdf">WHO</a>.</small></figcaption>
</figure>
]
]

.left-column-66[
.highlight1[Bacterial antimicrobial resistance] contributed to 4.95 million deaths in 2019. .cite[World Health Organisation (WHO), 2023]

WHO's latest annual review identified 27 antibiotics in clinical development that address WHO bacterial priority pathogens, of which .highlight1[only 6 were classified as innovative].

"The recently approved antibacterial agents are .highlight1[insufficient to tackle the challenge] of increasing emergence and spread of antimicrobial resistance". .cite[World Health Organisation (WHO), 2021]
]

.full-width[
.conclusion["No time to wait". Alongside other necessary actions, drug discovery plays a key role in tackling the antimicrobial resistance global threat.]
]

---

## Machine Learning for Science

.center[![:scale 60%](../assets/images/slides/climatechange/climate_health_ai.png)]

.conclusion[Machine learning research has the potential to facilitate scientific discoveries to tackle climate and health challenges.]

---

count: false

## Machine Learning for Science and Science for Machine Learning

.center[![:scale 60%](../assets/images/slides/climatechange/climate_health_ai_cycle.png)]

.conclusion[Machine learning research has the potential to facilitate scientific discoveries to tackle climate and health challenges. Scientific challenges stimulate in turn machine learning research.]

---

## Outline

--

- [Introduction: Generative and active learning for scientific discoveries](#mlforscience)

--
- [Brief intro to GFlowNets](#gflownets)

--
- [Generating synthesizable molecules](#synth)

---

count: false

## Outline

- [.h2[Introduction: Generative and active learning for scientific discoveries]](#mlforscience)
- [Brief intro to GFlowNets](#gflownets)
- [Generating synthesizable molecules](#synth)
- [Conclusions](#conclusions)

---

count: false
name: mlforscience
class: title, middle

### **Generative**$^\star$ and **active** learning for scientific discoveries

.center[![:scale 30%](../assets/images/slides/scientific-discovery/laboratory.png)]

.footnote[$^\star$ _Generative_ includes RL!]

---

## Traditional discovery cycle

.context35[Current ecological and health challenges demand accelerating scientific discoveries.]

--

.right-column-66[<br>.center[![:scale 80%](../assets/images/slides/scientific-discovery/gray/loop_1.png)]]

.left-column-33[
<br>
The traditional scientific discovery cycle is:
* .highlight1[time-consuming],
* .highlight1[financially and computationally expensive], and
* typically .highlight1[limited to a fraction of the candidate space].
]

.footnote[Oracle: any method used to validate a query, such as experimental measurements, simulations, etc.]

---

count: false

## _Active_ machine learning

.context35[The traditional scientific discovery loop is too slow for certain applications.]

.right-column-66[<br>.center[![:scale 80%](../assets/images/slides/scientific-discovery/gray/loop_2.png)]]

.left-column-33[
<br>
A .highlight1[machine learning model] can be:
* trained with data from _real-world_ experiments and
]

.footnote[This ML model is _predictive_ or _discriminative_: classification or regression.]

---

count: false

## _Active_ machine learning

.context35[The traditional scientific discovery loop is too slow for certain applications.]

.right-column-66[<br>.center[![:scale 80%](../assets/images/slides/scientific-discovery/gray/loop_3.png)]]

.left-column-33[
<br>
A .highlight1[machine learning model] can be:
* trained with data from _real-world_ experiments and
* used to quickly and cheaply evaluate queries
]

.footnote[This ML model is _predictive_ or _discriminative_: classification or regression.]

---

count: false

## _Active_ machine learning

.context35[The traditional scientific discovery loop is too slow for certain applications.]

.right-column-66[<br>.center[![:scale 80%](../assets/images/slides/scientific-discovery/gray/loop_3.png)]]

.left-column-33[
<br>
A .highlight1[machine learning model] can be:
* trained with data from _real-world_ experiments and
* used to quickly and cheaply evaluate queries

.conclusion-float[There are infinitely many conceivable materials and combinatorially many molecules. Are predictive models enough?]
]

.footnote[This ML model is _predictive_ or _discriminative_: classification or regression.]

---

count: false

## Active and _generative_ machine learning

.right-column-66[<br>.center[![:scale 80%](../assets/images/slides/scientific-discovery/gray/loop_4.png)]]

.left-column-33[
.highlight1[Generative machine learning] can:
* .highlight1[learn patterns] from the available data,
* .highlight1[generalise] to unexplored regions of the search space and
* .highlight1[build better queries]
]

.footnote[Generative models / RL learn to propose or generate new candidates.]

--

.left-column-33[
.conclusion-float[Active learning with generative machine learning can in theory more efficiently explore the candidate space.]
]

---

count: false

## Active and _generative_ machine learning

.right-column-66[<br>.center[![:scale 80%](../assets/images/slides/scientific-discovery/gray/loop_4.png)]]

.left-column-33[
.highlight1[Generative machine learning] can:
* .highlight1[learn patterns] from the available data,
* .highlight1[generalise] to unexplored regions of the search space and
* .highlight1[build better queries]
]

.footnote[Generative models learn to propose or generate new candidates.]

.left-column-33[
.conclusion-float[However, should we rely solely on our best but very expensive _oracle_?]
]

---

## _Multi-fidelity_ active learning with generative modelling

.right-column-66[<br>.center[![:scale 90%](../assets/images/slides/scientific-discovery/loop_4_mf.png)]]

.left-column-33[
<br>
.highlight1[Multi-fidelity active learning] can:
* leverage the availability of .highlight1[multiple oracles] with different .highlight1[costs and fidelity]
* efficiently use the right level of accuracy needed for each query

.conclusion-float[Multi-fidelity active learning can leverage the diversity of methods available in science.]
]

.references[Hernandez-Garcia, Saxena et al. [Multi-fidelity active learning with GFlowNets](https://arxiv.org/abs/2306.11715). TMLR, 2024]

---

count: false
name: title
class: title, middle

### The challenges of scientific discoveries

.center[![:scale 15%](../assets/images/slides/materials/lithium_oxide_crystal.png)]
.center[![:scale 30%](../assets/images/slides/dna/dna_helix.png)]

---

## An intuitive trivial problem

.highlight1[Problem]: find one arrangement of Tetris pieces on the board that minimise the empty space.

.left-column-33[
.center[![:scale 30%](../assets/images/slides/tetris/board_empty.png)]
]

.right-column-66[
.center[![:scale 40%](../assets/images/slides/tetris/action_space_minimal.png)]
]

--

.full-width[.center[
<figure>
  <img src="../assets/images/slides/tetris/mode1.png" alt="Score 12" style="width: 3%">
<figcaption>Score: 12</figcaption>
</figure>
]]

---

count: false

## An intuitive ~~trivial~~ easy problem

.highlight1[Problem]: find .highlight2[all] the arrangements of Tetris pieces on the board that minimise the empty space.

.left-column-33[
.center[![:scale 30%](../assets/images/slides/tetris/board_empty.png)]
]

.right-column-66[
.center[![:scale 40%](../assets/images/slides/tetris/action_space_minimal.png)]
]

--

.full-width[.center[
<div style="display: flex">
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/mode1.png" alt="Score 12" style="width: 20%">
    <figcaption>12</figcaption>
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/mode2.png" alt="Score 12" style="width: 20%">
    <figcaption>12</figcaption>
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/mode3.png" alt="Score 12" style="width: 20%">
    <figcaption>12</figcaption>
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/mode4.png" alt="Score 12" style="width: 20%">
    <figcaption>12</figcaption>
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/mode5.png" alt="Score 12" style="width: 20%">
    <figcaption>12</figcaption>
  </figure>
  </div>
</div>
]]

---

count: false

## An intuitive ~~easy~~ hard problem

.highlight1[Problem]: find .highlight2[all] the arrangements of Tetris pieces on the board that minimise the empty space.

.left-column-33[
.center[![:scale 40%](../assets/images/slides/tetris/10x20/board_empty.png)]
]

.right-column-66[
.center[![:scale 80%](../assets/images/slides/tetris/10x20/action_space_all_pieces.png)]
]

--

.full-width[.center[
<div style="display: flex">
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/mode1.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/mode2.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/mode3.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/mode4.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/mode5.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
</div>
]]

---

count: false

## An incredibly ~~intuitive easy~~ hard problem

.highlight1[Problem]: find .highlight2[all] the arrangements of Tetris pieces on the board that .highlight2[optimise an unknown function].

.left-column-33[
.center[![:scale 40%](../assets/images/slides/tetris/10x20/board_empty.png)]
]

.right-column-66[
.center[![:scale 80%](../assets/images/slides/tetris/10x20/action_space_all_pieces.png)]
]

--

.full-width[.center[
<div style="display: flex">
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/random_434.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/random_800.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/random_815.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/random_849.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
  <div style="flex: 20%;">
  <figure>
      <img src="../assets/images/slides/tetris/10x20/random_905.png" alt="Random board" style="width: 40%">
  </figure>
  </div>
</div>
]]

---

count: false

## An incredibly ~~intuitive easy~~ hard problem

.highlight1[Problem]: find .highlight2[all] the arrangements of Tetris pieces on the board that .highlight2[optimise an unknown function].

.left-column-33[
.center[![:scale 40%](../assets/images/slides/tetris/10x20/board_empty.png)]
]

.right-column-66[
.center[![:scale 80%](../assets/images/slides/tetris/10x20/action_space_all_pieces.png)]
]

.full-width[.conclusion[Materials and drug discovery involve finding candidates with rare properties from combinatorially or infinitely many options.]]

---

## The challenges of scientific discoveries
### Summary

--

.columns-3-left[.center[
.highlight1[Challenge]: highly structured, discrete and continuous objects

![:scale 50%](../assets/images/slides/drugs/melatonin.png) ![:scale 45%](../assets/images/slides/materials/lithium_oxide_crystal.png)

&rarr; Need for .highlight2[generators or samplers designed] for structured data.
]]

--

.columns-3-center[.center[
.highlight1[Challenge]: very large and high-dimensional search spaces.

![:scale 70%](../assets/images/slides/scientific-discovery/haystack.jpg)

&rarr; Need for .highlight2[efficient search and generalisation] of underlying structure.
]]

--

.columns-3-right[.center[
.highlight1[Challenge]: underspecification of objective functions or metrics.

![:scale 60%](../assets/images/slides/scientific-discovery/spider-plot.png)

&rarr; Need for .highlight2[diverse candidates].
]]

--

.conclusion[We want to discover diverse high-scoring candidates in very large, structured spaces.]

---

## ML for scientific discoveries
### Available methods

.context35[We want to discover diverse high-scoring candidates in very large, structured spaces.]

--

.center[What methods can address these challenges?]

--

- _Standard_ .highlight1[Bayesian optimisation] is a great choice for black box function optimisation, but needs to be adapted for structured data and for diversity.

--

- _Standard_ .highlight1[reinforcement learning] excels at optimisation in complex spaces, but tends to lack diversity.
--

- .highlight1[Traditional sampling methods (MCMC)] provide diversity (sampling), but struggle at mode mixing in high dimensions.
--

- .highlight1[Diffusion] excels at learning from data at scale and sampling in continuous spaces, but is limited at leveraging compositional structure.

--

.conclusion[Generative flow networks (GFlowNets) combine multiple advantages for scientific discoveries: **sampling as sequential decision making**.]

---

count: false

## Outline

- [Introduction: Generative and active learning for scientific discoveries](#mlforscience)
- [.h2[Brief intro to GFlowNets]](#gflownets)
- [Generating synthesizable molecules](#synth)
- [Conclusions](#conclusions)

---

count: false
name: gflownets
class: title, middle

### A brief intro to GFlowNets

.center[![:scale 50%](../assets/images/slides/gfn-seq-design/flownet.gif)]

---

## GFlowNets for science
### 3 key ingredients

.context[Materials and drug discovery involve .highlight1[sampling from unknown distributions] in .highlight1[discrete or mixed, high-dimensional, combinatorially large spaces.]]

--

<br><br>

1. .highlight1[Diversity] as an explicit objective.

--
    - Given a score or reward function $R(x)$, learn to _sample proportionally to the reward_.
--
2. .highlight1[Compositionality] in the sample generation.

--
    - A meaningful decomposition of samples $x$ into multiple sub-states $s_0\rightarrow s_1 \rightarrow \dots \rightarrow x$ can yield generalisable patterns.
--
3. .highlight1[Deep learning] to learn from the generated samples.

--
    - A machine learning model can learn the transition function $F(s\rightarrow s')$ and generalise the patterns.

---

## 1. Diversity as an objective

.context[Many existing approaches treat scientific discovery as an _optimisation_ problem.]

<br>
Given a reward or objective function $R(x) \geq 0$, GFlowNet can be seen a generative model trained to sample objects $x \in \cal X$ according to .highlight1[a sampling policy $p(x)$ proportional to the reward $R(x)$]:

--

.left-column[
$$p(x) = \frac{R(x)}{Z} \propto R(x)$$
]

.right-column[
$$Z = \sum_{x' \in \cal X} R(x')$$
]

--

.full-width[
.center[
![:scale 2.5%](../assets/images/slides/tetris/unique_0.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_1.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_2.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_3.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_4.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_5.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_6.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_7.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_8.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_9.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_10.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_11.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_12.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_13.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_14.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_15.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_16.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_17.png)

![:scale 2.5%](../assets/images/slides/tetris/unique_18.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_19.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_20.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_21.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_22.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_23.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_24.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_25.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_26.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_27.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_28.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_29.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_30.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_31.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_32.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_33.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_34.png)
![:scale 2.5%](../assets/images/slides/tetris/unique_35.png)
]]

---

count: false

## 1. Diversity as an objective

.context[Many existing approaches treat scientific discovery as an _optimisation_ problem.]

<br>
Given a reward or objective function $R(x) \geq 0$, GFlowNet can be seen a generative model trained to sample objects $x \in \cal X$ according to .highlight1[a sampling policy $p(x)$ proportional to the reward $R(x)$]:

.left-column[
$$p(x) = \frac{R(x)}{Z} \propto R(x)$$
]

.right-column[
$$Z = \sum_{x' \in \cal X} R(x')$$
]

.full-width[
&rarr; Sampling proportionally to the reward function enables finding .highlight1[multiple modes], hence .highlight1[diversity].

.center[![:scale 22%](../assets/images/slides/gflownet/reward_landscape.png)]
]

---

count: false

## 1. Diversity as an objective

.context[Many existing approaches treat scientific discovery as an _optimisation_ problem.]

<br>
Given a reward or objective function $R(x) \geq 0$, GFlowNet can be seen a generative model trained to sample objects $x \in \cal X$ according to .highlight1[a sampling policy $p(x)$ proportional to the reward $R(x)$]:

.left-column[
$$p(x) = \frac{R(x)}{Z} \propto R(x)$$
]

.right-column[
$$Z = \sum_{x' \in \cal X} R(x')$$
]

.full-width[
.conclusion[In GFlowNets, the density $p(x)$ is primarily modelled via a reward function, not via data and $p_{data}(x)$.]
]

---

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

The principle of compositionality is fundamental in semantics, linguistics, mathematical logic and is thought to be a cornerstone of human reasoning. RL is an ideal framework to leverage compositionality!

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

--

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_0.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_1.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_2.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_3.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_4.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_5.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_6.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_7.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_8.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_9.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_10.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_11.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_12.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_13.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_14.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_15.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_16.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_17.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_18.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_19.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_20.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_21.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_22.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_23.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_24.png)]]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_24.png)]]

.right-column[
<br><br>
.conclusion-float[The decomposition of the sampling process into meaningful steps yields patterns that may be correlated with the reward function and facilitates learning complex distributions.]
]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

.context35[Sampling _directly_ from a complex, high-dimensional distribution is difficult.]

For the Tetris problem, a meaningful decomposition of the samples is .highlight1[adding one piece to the board at a time].

.left-column[.center[![:scale 85%](../assets/images/slides/tetris/tree/tree_24.png)]]

.right-column[
Objects $x \in \cal X$ are constructed through a sequence of actions from an .highlight1[action space $\cal A$].
]

.right-column[
At each step of the .highlight1[trajectory $\tau=(s_0\rightarrow s_1 \rightarrow \dots \rightarrow s_f)$], we get a partially constructed object $s$ in .highlight1[state space $\cal S$].
]

--

.right-column[
.conclusion-float[This framework is directly borrowed from RL.]
]

---

count: false

## 2. Compositionality
### Sampling as sequential decision making

In general, objects are sampled by means of a _deterministic_ Markov decision process defined by a directed acyclic graph.

.center[
<figure>
	<img src="../assets/images/slides/scientific-discovery/dag_molecules.png" alt="Schematic of a directed acyclic graph for molecular generation" style="width: 100%">
  <figcaption><small>Source: <a href="https://arxiv.org/abs/2501.05498">Generative Flow Networks: Theory and Applications to Structure Learning</a>, Tristan Deleu, PhD thesis, 2025.</small></figcaption>
</figure>
]

---

## 3. Deep learning policy

.context35[GFlowNets learn a sampling policy $p\_{\theta}(x)$ proportional to the reward $R(x)$.]

--

.left-column[
.center[![:scale 90%](../assets/images/slides/tetris/flows.png)]
.smaller[Note that states can have multiple parents.]
]

---

count: false

## 3. Deep learning policy

.context35[GFlowNets learn a sampling policy $p\_{\theta}(x)$ proportional to the reward $R(x)$.]

.left-column[
.center[![:scale 90%](../assets/images/slides/tetris/flows_math.png)]
.smaller[Note that states can have multiple parents.]

]

.right-column[
<br>
Deep neural networks are trained to learn the transitions (flows) policy: $F\_{\theta}(s\_t\rightarrow s\_{t+1})$.
]

--

.right-column[
Consistent flow theorem (informal): if the sum of the flows into state $s$ is equal to the sum of the flows out, then $p(x) \propto R(x)$.
]

.references[
Bengio et al. [Flow network based generative models for non-iterative diverse candidate generation](https://arxiv.org/abs/2106.04399), NeurIPS, 2021.
]

--

.right-column[
.conclusion-float[GFlowNets can be trained with deep learning methods to learn a sampling policy $p\_{\theta}$ proportional to a reward $R(x)$.]
]

---

## Principle of conservation as a training objective

.right-column-33[.center[![:scale 80%](../assets/images/slides/gflownet/flowmatching.png)]]

.left-column-66[
**Consistent flow**:  Flow $F$ satisfies the _flow consistency equation_ if
$$\sum\_{s \in \text{Parents}(s')} F\_\theta(s \rightarrow s') = \sum\_{s'' \in \text{Children}(s')} F\_\theta(s' \rightarrow s'')$$
]

.references[
- Bengio et al. [Flow network based generative models for non-iterative diverse candidate generation](https://arxiv.org/abs/2106.04399), NeurIPS, 2021.
- Deleu. [Generative flow networks: Theory and applications to structure learning](https://arxiv.org/abs/2501.05498), PhD thesis, 2025.
]

--

.full-width[
**Theorem**: For a consistent flow $F$ with terminal flow set as the reward $F(x\rightarrow s_f)=R(x)$, the forward policy samples $x$ proportionally to $R(x)$: $p(x) \propto R(x)$
]

---

count: false

## Principle of conservation as a training objective

.right-column-33[.center[![:scale 80%](../assets/images/slides/gflownet/flowmatching.png)]]

.left-column-66[
**Consistent flow**: Flow $F$ satisfies the _flow consistency equation_ if
$$\sum\_{s \in \text{Parents}(s')} F\_\theta(s \rightarrow s') = \sum\_{s'' \in \text{Children}(s')} F\_\theta(s' \rightarrow s'')$$
]

.full-width[
**Theorem**: For a consistent flow $F$ with terminal flow set as the reward $F(x\rightarrow s_f)=R(x)$, the forward policy samples $x$ proportionally to $R(x)$: $p(x) \propto R(x)$
]

.full-width[
**Flow matching loss**: The flow consistency equation can be turned into a loss function suitable for a machine learning algorithm:
$$\mathcal{L}_{FM}(s'; \theta) = \log \left( \frac{\sum\_{s \in \text{Pa}(s')} F\_\theta(s \rightarrow s')}{\sum\_{s'' \in \text{Ch}(s')} F\_\theta(s' \rightarrow s'') + R(s')} \right)^2$$
]

---

## Alternative consistency equations and loss functions
### Detailed balance

We can also define a backward transition probability distribution $P_B(s | s')$ on the MDP.

--

.right-column-33[.center[![:scale 100%](../assets/images/slides/gflownet/detailedbalance.png)]]

.left-column-66[
**Consistent flow**: The _transition_ between $s$ and $s'$ satisfies the _detailed balance equation_ if
$$F(s) P_{F_{\theta}}(s' | s) = F(s') P_{B_{\theta}}(s | s')$$
]

.references[
- Bengio et al. [GFlowNet Foundations](https://jmlr.org/papers/v24/22-0364.html), JMLR, 2023.
- Deleu. [Generative flow networks: Theory and applications to structure learning](https://arxiv.org/abs/2501.05498), PhD thesis, 2025.
]

--

.full-width[
**Detailed balance loss**:
$$\mathcal{L}_{DB}(s \rightarrow s'; \theta) = \log \left( \frac{F(s) P_{F_{\theta}}(s' | s)}{F(s') P_{B_{\theta}}(s | s')} \right)^2$$
]

---

## Alternative consistency equations and loss functions
### Trajectory balance

We can define the flow consistency at the level of full trajectories $\tau$.

.right-column[.center[![:scale 100%](../assets/images/slides/gflownet/trajectorybalance.png)]]

.left-column[
**Consistent flow**: The _trajectory_ $\tau$ satisfies the _trajectory balance equation_ if
$$Z P_{F_{\theta}}(\tau) = R(x_{\tau}) P_{B_{\theta}}(\tau)$$
$$Z \prod_{t=0}^{T} P_{F_{\theta}}(s_{t+1} | s_t) = F_{\perp}(s_T) \prod_{t=1}^{T} P_{B_{\theta}}(s_{t-1} | s_t)$$
]

.references[
- Whitammer et al. [Trajectory balance: Improved credit assignment in GFlowNets](https://arxiv.org/abs/2201.13259), NeurIPS, 2022.
- Deleu. [Generative flow networks: Theory and applications to structure learning](https://arxiv.org/abs/2501.05498), PhD thesis, 2025.
]

---

count: false

## Alternative consistency equations and loss functions
### Trajectory balance

We can define the flow consistency at the level of full trajectories $\tau$.

.right-column[.center[![:scale 100%](../assets/images/slides/gflownet/trajectorybalance.png)]]

.left-column[
**Consistent flow**: The _trajectory_ $\tau$ satisfies the _trajectory balance equation_ if
$$Z P_{F_{\theta}}(\tau) = R(x_{\tau}) P_{B_{\theta}}(\tau)$$
$$Z \prod_{t=0}^{T} P_{F_{\theta}}(s_{t+1} | s_t) = F_{\perp}(s_T) \prod_{t=1}^{T} P_{B_{\theta}}(s_{t-1} | s_t)$$
]

.full-width[
**Trajectory balance loss**:
$$\mathcal{L}_{TB}(\tau; \theta) = \log \left( \frac{Z_{\theta} P_{F_{\theta}}(\tau)}{R(x_{\tau}) P_{B_{\theta}}(\tau)} \right)^2$$
]

---

##  GFlowNets extensions and resources

--

### Multi-objective GFlowNets

Extension of GFlowNets to handle multi-objective optimisation and not only cover the Pareto front but also sample diverse objects at each point in the Pareto front.

.center[![:scale 30%](../assets/images/slides/gflownet/mogfn_pareto_front.png)]

.references[
Jain et al. [Multi-Objective GFlowNets](https://arxiv.org/abs/2210.12765), ICML, 2023.
]

---

##  GFlowNets extensions and resources
### Continuous GFlowNets

Generalisation of the theory and implementation of GFlowNets to encompass both discrete and continuous or hybrid state spaces.

.center[![:scale 40%](../assets/images/slides/gflownet/cube2d/allvalid.gif)]

.references[
Lahlou et al. [A Theory of Continuous Generative Flow Networks](https://arxiv.org/abs/2301.12594), ICML, 2023.
]

---

##  GFlowNets extensions and resources
### Review paper

A review of the potential of GFlowNets for AI-driven scientific discoveries.

.center[![:scale 60%](../assets/images/slides/drugs/gfn_molecules.png)]

.references[
Jain et al. [GFlowNets for AI-Driven Scientific Discovery](https://pubs.rsc.org/en/content/articlelanding/2023/dd/d3dd00002h). Digital Discovery, Royal Society of Chemistry, 2023.
]

---

class: hide-slide-number

## GFlowNet Python package

Open sourced GFlowNet package, together with Mila collaborators: Nikita Saxena, Alexandra Volokhova, Michał Koziarski, Divya Sharma, Pierre Luc Carrier, Victor Schmidt, Joseph Viviano, Jama Hussein, Pedro Ferraz, Dounia Shaaban Kabakibo, Dionessa Biton, Tim Arni, Mohan Guo, Hyeonah Kim, Jacopo Ghirri...

.highlight2[Open source GFlowNet implementation]: [github.com/alexhernandezgarcia/gflownet](https://github.com/alexhernandezgarcia/gflownet)

.qrcode[![{{ name }}](../assets/images/slides/qrcodes/gflownet-repo.png)]

.center[![:scale 60%](https://opengraph.githubassets.com/1/alexhernandezgarcia/gflownet)]

---

class: hide-slide-number
count: false

## GFlowNet Python package

Open sourced GFlowNet package, together with Mila collaborators: Nikita Saxena, Alexandra Volokhova, Michał Koziarski, Divya Sharma, Pierre Luc Carrier, Victor Schmidt, Joseph Viviano, Jama Hussein, Pedro Ferraz, Dounia Shaaban Kabakibo, Dionessa Biton, Tim Arni, Mohan Guo, Hyeonah Kim, Jacopo Ghirri...

.highlight2[Open source GFlowNet implementation]: [github.com/alexhernandezgarcia/gflownet](https://github.com/alexhernandezgarcia/gflownet)

.qrcode[![{{ name }}](../assets/images/slides/qrcodes/gflownet-repo.png)]

* A key design principle is the simplicity to create new environments, new applications.
* Current environments: Tetris, hyper-grid, hyper-cube, hyper-torus, scrabble, crystals, molecules, DNA, decision trees...
* Discrete and continuous environments, multiple loss functions, etc.
* Visualisation of results on WandDB

---

count: false
class: hide-slide-number

## GFlowNet Python package

Open sourced GFlowNet package, together with Mila collaborators: Nikita Saxena, Alexandra Volokhova, Michał Koziarski, Divya Sharma, Pierre Luc Carrier, Victor Schmidt, Joseph Viviano, Jama Hussein, Pedro Ferraz, Dounia Shaaban Kabakibo, Dionessa Biton, Tim Arni, Mohan Guo, Hyeonah Kim, Jacopo Ghirri...

.highlight2[Open source GFlowNet implementation]: [github.com/alexhernandezgarcia/gflownet](https://github.com/alexhernandezgarcia/gflownet)

Research articles supported by this GFlowNet package:

.smaller[
* Lahlou et al. [A Theory of Continuous Generative Flow Networks](https://arxiv.org/abs/2301.12594), ICML, 2023.
* Hernandez-Garcia, Saxena et al. [Multi-fidelity active learning with GFlowNets](https://arxiv.org/abs/2306.11715). RealML, NeurIPS 2023.
* Mila AI4Science et al. [Crystal-GFN: sampling crystals with desirable properties and constraints](https://arxiv.org/abs/2310.04925). AI4Mat, NeurIPS 2023 (spotlight).
* Volokhova, Koziarski et al. [Towards equilibrium molecular conformation generation with GFlowNets](https://arxiv.org/abs/2310.14782). Digital Discovery, NeurIPS 2023.
* Mahfoud et al. [Learning Decision Trees as Amortized Structure Inference](https://arxiv.org/abs/2503.06985). arXiv, 2025.
* Podina and Humer et al. [Catalyst GFlowNet for electrocatalyst design: A hydrogen evolution reaction case study](https://arxiv.org/abs/2510.02142). AI4Mat, NeurIPS 2025.
* Several other ongoing projects...
]

.qrcode[![{{ name }}](../assets/images/slides/qrcodes/gflownet-repo.png)]

---

count: false
class: title, middle

## So, what's the difference between GFlowNets and RL?
### (if there is any)

---

## Entropy-regularised RL

The optimal policy of .h1[classic RL] aims to maximise the expected sum of (discounted) rewards:

$$\pi_{RL}^{\star} = \arg \max_{\pi} \mathbb{E}_{\tau} \left[ \sum_{t=0}^T \gamma^t r(s_{t+1}, s_t) \right]$$

--

.h1[Entropy-regularised RL] introduces the entropy of the policy as a regularisation term to increase the diversity of the trajectories:

$$\pi_{ER-RL}^{\star} = \arg \max_{\pi} \mathbb{E}_{\tau} \left[ \sum_{t=0}^T \gamma^t r(s_{t+1}, s_t) + \alpha \mathcal{H}(\pi(\cdot | s_t)) \right]$$

Entropy-regularised RL is also known as maximum-entropy RL (.h2[MaxEnt RL]) and .h2[soft RL].

.references[
- Brian Ziebart, Andrew Maas, J. Andrew Bagnell, Anind Dey. [Maximum entropy inverse reinforcement learning](https://cdn.aaai.org/AAAI/2008/AAAI08-227.pdf). AAAI Conference on Artificial Intelligence, 2008.
- Brian Ziebart, J. Andrew Bagnell, Anind Dey. [Modeling interaction via the principle of maximum causal entropy](https://icml.cc/Conferences/2010/papers/28.pdf). ICML, 2010.
]

---

## Equivalence between entropy-regularised RL and GFlowNets

Tiapkin et al. (2024) established a connection between entropy-regularised RL and GFlowNets beyond the particular case of tree MDP.

--

The optimal policy $\pi_{ER-RL}^{\star}(s_{t+1}|s_t)$ of entropy-regularised RL is equal to the GFlowNet forward policy $P_F(s_{t+1}|s_t)$ if:
- The reward discount factor is 1, $\gamma^t = 1, \forall t$
- The entropy regularisation coefficient is 1, $\alpha = 1$
- The GFlowNet backward policy $P_B$ is fixed
- The reward function $r(s_{t+1}, s_t)$ is:
	- $r(s_{t+1}, s_t) = \log R(x)$ for the terminal states $s \in \mathcal{X}$
	- $r(s_{t+1}, s_t) = \log P_B(s_t|s_{t+1})$ for the intermediate states $s \notin \mathcal{X}$

.references[
- Daniil Tiapkin, Nikita Morozov, Alexey Naumov, Dmitry Vetrov. [Generative flow networks as entropy-regularized RL](https://arxiv.org/abs/2310.12934). AISTATS, 2024.
- Tristan Deleu, Padideh Nouri, Esmeralda Whitammer, Doina Precup, Yoshua Bengio. [Discrete probabilistic inference as control in multi-path environments](https://arxiv.org/abs/2402.10309). UAI, 2024.
]

---

count: false

## Equivalence between entropy-regularised RL and GFlowNets

Tiapkin et al. (2024) established a connection between entropy-regularised RL and GFlowNets beyond the particular case of tree MDP.

The optimal policy $\pi_{ER-RL}^{\star}(s_{t+1}|s_t)$ of entropy-regularised RL is equal to the GFlowNet forward policy $P_F(s_{t+1}|s_t)$ if:
- The reward discount factor is 1, $\gamma^t = 1, \forall t$
- The entropy regularisation coefficient is 1, $\alpha = 1$
- The GFlowNet backward policy $P_B$ is fixed
- The reward function $r(s_{t+1}, s_t)$ is:
	- $r(s_{t+1}, s_t) = \log R(x)$ for the terminal states $s \in \mathcal{X}$
	- $r(s_{t+1}, s_t) = \log P_B(s_t|s_{t+1})$ for the intermediate states $s \notin \mathcal{X}$

.conclusion[Given a fixed backward policy, the optimal policy of MaxEnt RL with $\alpha = 1$ is identical to the GFlowNet's forward policy if the rewards are adjusted.]

---

count: false

## Equivalence between entropy-regularised RL and GFlowNets

Tiapkin et al. (2024) established a connection between entropy-regularised RL and GFlowNets beyond the particular case of tree MDP.

The optimal policy $\pi_{ER-RL}^{\star}(s_{t+1}|s_t)$ of entropy-regularised RL is equal to the GFlowNet forward policy $P_F(s_{t+1}|s_t)$ if:
- The reward discount factor is 1, $\gamma^t = 1, \forall t$
- The entropy regularisation coefficient is 1, $\alpha = 1$
- The GFlowNet backward policy $P_B$ is fixed
- The reward function $r(s_{t+1}, s_t)$ is:
	- $r(s_{t+1}, s_t) = \log R(x)$ for the terminal states $s \in \mathcal{X}$
	- $r(s_{t+1}, s_t) = \log P_B(s_t|s_{t+1})$ for the intermediate states $s \notin \mathcal{X}$

.conclusion[A clear connection between GFlowNets with learned backward policy and/or continuous or hybrid MDP has not been yet established, to my knowledge.]

---

count: false

## Outline

- [Introduction: Generative and active learning for scientific discoveries](#mlforscience)
- [Brief intro to GFlowNets](#gflownets)
- [.h2[Generating synthesizable molecules]](#synth)
- [Conclusions](#conclusions)

---

count: false
name: synth
class: title, middle

## Generating synthesizable molecules

.center[![:scale 30%](../assets/images/slides/reaction-gflownets/laboratory.jpg)]

_Bridging the simulation‑to‑reality gap_

---

## Generating synthesizable molecules

Until recently, a major challenge in bridging the gap between machine learning molecular generators and running experiments in the lab was the .h1[difficulty to synthesise the generated molecules].

.full-width[.center[
<figure>
  <img src="../assets/images/slides/reaction-gflownets/unsynthesizable_molecules.png" alt="This is my awesome new molecule! It looks too complicated to synthesize..." style="width: 100%">
<figcaption><small>Source: <a href="https://github.com/SeonghwanSeo/RxnFlow">RxnFlow: Synthesis-aware drug design with GFlowNets</a></small></figcaption>
</figure>
]]

---

## Synthesis-aware molecular design with GFlowNets

Given the compositionality of RL, the MDP can be flexibly adapted to incorporate valuable constraints.

.center[![:scale 85%](../assets/images/slides/reaction-gflownets/rgfn_schematic.png)]

.references[
- Cretu et al. [SynFlowNet: Design of diverse and novel molecules with synthesis constraints](https://arxiv.org/abs/2405.01155), ICLR, 2025.
- Koziarski et al. [RGFN: Synthesizable molecular generation using GFlowNets](https://arxiv.org/abs/2406.08506), NeurIPS, 2024.
- Seo et al. [Generative flows on synthetic pathway for drug design](https://arxiv.org/abs/2410.04542), ICLR, 2025.
]

---

## Synthesis-aware molecular design with GFlowNets

Results comparing SynFlowNet (synthesis-aware generation) with FragGFN (fragment-based generation) on the sEH binding proxy reward.

<div style="display:flex; flex-wrap:wrap; justify-content:space-around; align-items:center; gap:0.5em">
<img src="../assets/images/slides/reaction-gflownets/synflownet_seh.png" width="32%">
<img src="../assets/images/slides/reaction-gflownets/synflownet_diversity.png" width="32%">
<img src="../assets/images/slides/reaction-gflownets/synflownet_azynthfinder.png" width="32%">
</div>

.references[
Cretu et al. [SynFlowNet: Design of diverse and novel molecules with synthesis constraints](https://arxiv.org/abs/2405.01155), ICLR, 2025.
]

--

.conclusion-float[Synthesis-aware generation dramatically increases the synthesizability scores of the generated molecules, while achieving high scores and diversity.]

---

## Synthesizable molecular generation via soft constraints
### S3-GFN

But even by constructing molecules as SMILES sequences, soft-constrained GFlowNets with a contrastive loss can generate synthesizable, high-scoring molecules, while leveraging pre-trained Transformer models.

.center[![:scale 100%](../../../assets/images/slides/s3gfn/s3gfn_core.png)]

.references[
Kim et al. [Synthesizable molecular generation via soft-constrained GFlowNets with rich chemical priors](https://arxiv.org/abs/2602.04119), ICML, 2026.
]

<img class="top-right" src="../assets/images/slides/s3gfn/hyeonah_kim.png">

---

## Synthesizable molecular generation via soft constraints
### S3-GFN

<div style="margin-top:1.5em"></div>
<div style="display:flex; flex-wrap:wrap; justify-content:space-around; align-items:center; gap:0.5em">
<img src="../assets/images/slides/s3gfn/s3gfn_seh.png" width="32%">
<img src="../assets/images/slides/s3gfn/s3gfn_posratio.png" width="32%">
<img src="../assets/images/slides/s3gfn/s3gfn_azynthfinder.png" width="32%">
</div>

.references[
Kim et al. [Synthesizable molecular generation via soft-constrained GFlowNets with rich chemical priors](https://arxiv.org/abs/2602.04119), ICML, 2026.
]

--

.conclusion-float[S3-GFN further improves the synthesizability and the scores of GFlowNets with synthesis-aware MDP, likely because of the contribution of the prior model and the flexible generation.]

---

## Active learning for AmpC docking with S3-GFN
### Preliminary results


.left-column-66[.center[![:scale 80%](../assets/images/slides/scientific-discovery/gray/loop_4.png)]]

--

.right-column-33[
* **Initial data set**: 10M docked molecules, reduced to 25k to favour binders
* **Surrogate model**: Exact Gaussian process
* **Acquisition**: Max-value entropy search
* **Sampler**: S3-GFN
* **Selection**: Sample 5k and dock them all
* **Oracle**: physics-based docking method
]

---

## Active learning for AmpC docking with S3-GFN
### Preliminary results

.left-column-66[<br>![:scale 100%](../../../assets/images/slides/antibiotics/fig2_cumulative_unique_hits.png)]

.right-column-33[
- Throughout 10 active learning rounds, the algorithm is able to find more than 3,500 unique, high-scoring (y > 0.5) molecules, out of 50,000 acquisitions.
- For reference, the original 10M data set has around 300 high-scoring (y > 0.5) molecules.
- This means 7 % hit rate vs. 0.003 % (+2000x)
]

---

count: false

## Outline

- [Introduction: Generative and active learning for scientific discoveries](#mlforscience)
- [Brief intro to GFlowNets](#gflownets)
- [Generating synthesizable molecules](#synth)
- [.h2[Conclusions]](#conclusions)

---

count: false
name: conclusions
class: title, middle

## Summary and conclusions

.center[![:scale 30%](../assets/images/slides/misc/conclusion.png)]

---

## Summary and conclusions

.references[
- Hernandez-Garcia, Saxena et al. [Multi-fidelity active learning with GFlowNets](https://arxiv.org/abs/2306.11715). TMLR, 2024
- Jain et al. [GFlowNets for AI-Driven Scientific Discovery](https://pubs.rsc.org/en/content/articlelanding/2023/dd/d3dd00002h). Digital Discovery, Royal Society of Chemistry, 2023.
- Kim et al. [Synthesizable molecular generation via soft-constrained GFlowNets with rich chemical priors](https://arxiv.org/abs/2602.04119), ICML, 2026.
]

--

- Materials and drug discovery demand finding diverse candidates with rare properties in combinatorially large search spaces.

--
- Active learning with GFlowNets offers an effective and efficient approach for the exploration of large, high-dimensional, structured spaces.

--
- GFlowNets provides all the benefits of RL for sampling problems to achieve diversity: sampling as sequential decision making.

--
- Molecular generation with GFlowNets can effectively incorporate synthesizability constraints to help bridge the gap between the computer and the lab.

---

## Acknowledgements

.columns-3-left[
.h1[Hyeonah Kim]<br>
Mohan Guo<br>
Yves Brun<br>
Olivier Mailhot<br>
]

.columns-3-center[
Céline Roget<br>
Ethan Kreuzer<br>
Erick Arroyo Pérez<br>
Audrey Durand<br>
]

.columns-3-right[
Dionessa Biton<br>
Pedro Ferraz<br>
David Kysela<br>
Nikita Saxena<br>
]

.full-width[
Funding:
- IVADO
- PandemicStop-AI
- Gates Foundation
]

.full-width[.conclusion[Science is a lot more fun when shared with bright and interesting people!]]

---

name: rl4xs-neurips26
class: title, middle, hide-slide-number

![:scale 30%](../assets/images/slides/climatechange/climate_health_ai.png)

Alex Hernández-García (he/il/él)

.center[
<a href="https://mila.quebec/"><img src="../assets/images/slides/logos/mila-beige.png" alt="Mila" style="height: 3em"></a>
&nbsp&nbsp&nbsp&nbsp
<a href="https://www.umontreal.ca/"><img src="../assets/images/slides/logos/udem-white.png" alt="UdeM" style="height: 3em"></a>
&nbsp&nbsp&nbsp&nbsp
<a href="https://institut-courtois.umontreal.ca/"><img src="../assets/images/slides/logos/institut-courtois.png" alt="Institut Courtois" style="height: 3em"></a>
&nbsp&nbsp&nbsp&nbsp
<a href="https://ivado.ca/"><img src="../assets/images/slides/logos/ivado.png" alt="IVADO" style="height: 3em"></a>
]

.footer[[alexhernandezgarcia.com](https://alexhernandezgarcia.com/) | [alex.hernandez-garcia@mila.quebec](mailto:alex.hernandez-garcia@mila.quebec)] | [alexhergar.bsky.social](https://bsky.app/profile/alexhergar.bsky.social) [![:scale 1em](../assets/images/slides/misc/bluesky.png)](https://bsky.app/profile/alexhergar.bsky.social)<br>

.smaller[.footer[
Slides: [alexhernandezgarcia.com/slides/{{ name }}](https://alexhernandezgarcia.com/slides/{{ name }})

GFlowNet library: [github.com/alexhernandezgarcia/gflownet](https://github.com/alexhernandezgarcia/gflownet)

Active learning library: [github.com/milaforscience/activelearning](https://github.com/milaforscience/activelearning)
]]

<!--

Abstract

Scientific progress is key to tackling some of the most pressing challenges for humanity, such as the climate crisis, the threat of pandemics and antibiotic resistance. Machine learning has the potential to help automate and facilitate parts of the scientific discovery cycle, but a large gap remains between the promising results in benchmarks and the practical application of machine learning in the lab. In this talk, I will offer an overview of our recent work on generative modelling based on reinforcement learning through GFlowNets for scientific discovery applications. I will first introduce the GFlowNet framework and highlight its utility for scientific discovery problems, specifically for discovering novel and diverse candidates with desirable properties and constraints. Then, I will illustrate these advantages through our recent work in materials and drug discovery applications, with a focus on how the generation of molecules via sequential decision making allows us to incorporate essential domain knowledge from crystallography, physics and chemistry. For example, we can introduce synthesisability and validity constraints that greatly reduce the vast chemical search space. Finally, I will present our algorithm for multi-fidelity active learning with GFlowNets, designed to better integrate machine learning in the scientific discovery loop.
-->
