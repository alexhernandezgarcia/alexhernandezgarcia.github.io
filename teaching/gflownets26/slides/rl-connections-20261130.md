---
layout: slides_parrot
title: IFT 6760B A26 - Connections between GFlowNets and RL
---

name: rl-connections-20261130
class: title, middle

## GFlowNets: Sampling as sequential decision making
### IFT 6760B A26

#### .gray224[November 30th]
### .gray224[Connections between GFlowNets and RL]

.smaller[.footer[
Slides: [alexhernandezgarcia.com/teaching/gflownets26/slides/{{ name }}](https://alexhernandezgarcia.com/teaching/gflownets26/slides/{{ name }})
]]

.center[
<a href="http://www.umontreal.ca/"><img src="../../../assets/images/slides/logos/udem-white.png" alt="UdeM" style="height: 6em"></a>
]

Alex Hernández-García (he/il/él)

.footer[[alexhernandezgarcia.com](https://alexhernandezgarcia.com/) | [alejandro.hernandez.garcia@umontreal.ca](mailto:alejandro.hernandez.garcia@umontreal.ca)] | [alexhergar.bsky.social](https://bsky.app/profile/alexhergar.bsky.social) [![:scale 1em](../../../assets/images/slides/misc/bluesky.png)](https://bsky.app/profile/alexhergar.bsky.social)<br>

---

## Objectives of this session

- Establish the main connections between GFlowNets and reinforcement learning
- Discuss the positioning of GFlowNets in the broader machine learning literature

--

The goal is that at the end of the session:
- You will be able to explain which GFlowNet variants are equivalent to which RL variants
- You will be able to describe the elements that are distinct in GFlowNets with respect to RL
- You will be able to better situate the GFlowNets literature within its broader context

---

## RL in a nutshell

"Reinforcement learning is learning what to do—how to map situations to actions—so as to maximize a numerical reward signal." .cite[(Sutton and Barto, 2018)]

.center[![:scale 60%](../../../assets/images/teaching/gflownets/rl/deep-rl_schematic.jpg)]

.references[
Richard Sutton and Andrew Barto. [Reinforcement learning. An introduction](http://incompleteideas.net/book/the-book-2nd.html). MIT Press (2nd edition), 2018.
]

---

## RL in a nutshell

.right-column[.center[![:scale 85%](../../../assets/images/slides/tetris/tree/tree_24.png)]]

.left-column[
<div style="margin-top:-0.25em"></div>
The environment is typically represented by a Markov decision process (MDP) defined by:
- A state space $\mathcal{S}$
- An action space $\mathcal{A}$
- A transition function $T : \mathcal{S} \times \mathcal{A} \rightarrow \mathcal{S}$
- A reward function for each transition $r(s_{t+1}, s_t)$
]

--

.left-column[
<div style="margin-top:-0.25em"></div>
The agent follows a policy $\pi(s_{t+1}|s_t)$ with the objective of maximising the expected return (discounted sum of rewards) over trajectories $\tau$:

$$\pi_{RL}^{\star} = \arg \max_{\pi} \mathbb{E}_{\tau} \left[ \sum_{t=0}^T \gamma^t r(s_{t+1}, s_t) \right]$$
]

---

## Direct connections between GFlowNets and RL

The original GFlowNet paper .cite[(Bengio et al., 2021)] introduced the method by building explicitly upon reinforcement learning, with the objective of sampling from a reward, instead of maximising it:

> _The maximization of expected return R in reinforcement learning (RL) is generally achieved by putting all the probability mass of the policy $\pi$ on the highest-return sequence of actions. In this paper, we study the scenario where our objective is not to generate the single highest-reward sequence of actions but rather to sample a distribution of trajectories whose probability is proportional to a given positive return or reward function._ .cite[(Opening sentences of Bengio et al., 2021)]

.references[
Emmanuel Bengio, Moksh Jain, Maksym Korablyov, Doina Precup, Yoshua Bengio. [Flow network based generative models for non-iterative diverse candidate generation](https://arxiv.org/abs/2106.04399). NeurIPS, 2021.
]

--

The objective is to sample proportionally to the reward $R(x)$:

$$p_{\theta}(x) = \frac{R(x)}{Z} = \frac{R(x)}{\sum_{x' \in \cal X} R(x')}$$

---

## Direct connections between GFlowNets and RL

The GFlowNet framework builds directly upon RL, framing .h1[amortised sampling as sequential decision making], and relying on the tools for learning in Markov decision processes.

--

The sampling and probabilistic inference view of RL establishes a connection with the .h1[control-as-inference literature] .cite[(Ziebart et al., 2008; Haarnoja et al., 2017; Levine, 2018; Buesing et al., 2019)]: the reformulation of decision making as probabilistic inference in graphical models, where the reward induces a distribution over random variables, and the optimal policy seeks to match a probability distribution defined by the reward. 

However, the discussion of the connections between the GFlowNets framework and this literature was initially rather vague.

.references[
- Brian Ziebart, Andrew Maas, J. Andrew Bagnell, Anind Dey. [Maximum entropy inverse reinforcement learning](https://cdn.aaai.org/AAAI/2008/AAAI08-227.pdf). AAAI Conference on Artificial Intelligence, 2008.
- Tuomas Haarnoja, Haoran Tang, Pieter Abbeel, and Sergey Levine. [Reinforcement learning with deep energy-based policies](https://arxiv.org/abs/1702.08165). ICML, 2017.
- Sergey Levine. [Reinforcement learning and control as probabilistic inference: Tutorial and review](https://arxiv.org/pdf/1805.00909). arXiv preprint, 2018.
- Lars Buesing, Nicolas Heess, Theophane Weber. [Approximate inference in discrete distributions with Monte Carlo tree search and value functions](https://arxiv.org/abs/1910.06862). arXiv preprint, 2019.
]

---

## First equivalence of GFlowNets and RL

--

.left-column[

**If the Markov decision process is a tree**, following a state transition policy based on the state value function or the sum of "future rewards", does induce a probability over terminal states proportional to the reward.

.center[![:scale 60%](../../../assets/images/teaching/gflownets/mdps/tree_simple_white.png)]
]

--

.right-column[

However, if the Markov decision process is not a tree and states may be reached by multiple distinct trajectories, then the induced probability is biased by $n(x)$, the number of trajectories reaching $x$: $p(x) = \frac{R(x)n(x)}{\sum_{x' \in \cal X} R(x')n(x')}$

.center[![:scale 60%](../../../assets/images/teaching/gflownets/mdps/dag_simple_white.png)]
]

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

.references[Daniil Tiapkin, Nikita Morozov, Alexey Naumov, Dmitry Vetrov. [Generative flow networks as entropy-regularized RL](https://arxiv.org/abs/2310.12934). AISTATS, 2024.]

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

## Generalisation of the equivalence between MaxEnt RL and GFlowNets

Deleu et al. (2024) generalised the connection between MaxEnt RL and GFlowNets to MDPs with intermediate rewards and extended the equivalences between objective functions.

.center[![:scale 80%](../../../assets/images/teaching/gflownets/rl/maxentrl_vs_gfns.png)]

.references[Tristan Deleu, Padideh Nouri, Esmeralda Whitammer, Doina Precup, Yoshua Bengio. [Discrete probabilistic inference as control in multi-path environments](https://arxiv.org/abs/2402.10309). UAI, 2024.]

---

## Discussion

.center[![:scale 100%](../../../assets/images/teaching/gflownets/rl/meme_astronauts.png)]

---

## Conclusions

- There are strong connections between GFlowNets and reinforcement learning.
- The particular case of GFlowNets with a fixed backward policy over a discrete MDP is equivalent to MaxEnt RL with a reward adjusted by the backward policy.
- Certain uses of GFlowNets are exactly equivalent to MaxEnt RL, such as autoregressive tasks (language models)
- A clear connection between GFlowNets with learned backward policy and/or continuous or hybrid MDP has not been yet established, to our knowledge.
- RL techniques can be effectively applied to GFlowNets: replay buffers, exploration strategies, etc.

---

name: rl-connections-20261130
class: title, middle

## GFlowNets: Sampling as sequential decision making
### IFT 6760B A26

#### .gray224[November 30th]
### .gray224[Connections between GFlowNets and RL]

.smaller[.footer[
Slides: [alexhernandezgarcia.com/teaching/gflownets26/slides/{{ name }}](https://alexhernandezgarcia.com/teaching/gflownets26/slides/{{ name }})
]]

.center[
<a href="http://www.umontreal.ca/"><img src="../../../assets/images/slides/logos/udem-white.png" alt="UdeM" style="height: 6em"></a>
]

Alex Hernández-García (he/il/él)

.footer[[alexhernandezgarcia.com](https://alexhernandezgarcia.com/) | [alejandro.hernandez.garcia@umontreal.ca](mailto:alejandro.hernandez.garcia@umontreal.ca)] | [alexhergar.bsky.social](https://bsky.app/profile/alexhergar.bsky.social) [![:scale 1em](../../../assets/images/slides/misc/bluesky.png)](https://bsky.app/profile/alexhergar.bsky.social)<br>
