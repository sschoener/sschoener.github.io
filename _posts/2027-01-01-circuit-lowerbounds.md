---
layout: post
title: Some new circuit lower bounds for non-uniform depth-2 CC0[6]
excerpt: This is not a post about circuit complexity.
tags: []
mathjax: true
---

I want to share my experience of using LLMs for math. Maybe there is something to learn here. There are also some new circuit lower bounds and results formalized in Lean [here](https://github.com/sschoener/mod6-and-bounds/). This post is not about the results themselves but about what I felt and experienced while working through this with LLMs.

TL;DR, the work-in-progress not-yet-peer-reviewed results: For non-uniform depth-2 circuits of mod 6 gates: computing AND requires at least \\(n^{\log_2(3) - o(1)}\\) gates. Majority requires at least \\(\Omega(n^2/\log(n)^2)\\) gates. This comes along with a new non-symmetric (yet still block-symmetric) circuit for AND of size \\(2^{O(\sqrt{n \log(n)})}\\), below the existing lower bound of \\(2^{\Omega(\sqrt{n}\log n)}\\) for symmetric circuits. The lower-bounds are probably close to what you can realistically get out of the method they use; it is mostly combinatorial. They do not translate to arbitrary moduli but they are broader than just mod6. In my opinion, the best way to interact with the results in the repository is to have an agent explain them to you. I have simpler versions of these lower bounds and I hope to write up some human readable versions if there is any need for that.

Now on to the post.

---

I have set out to revisit some math problems that have been at the back of my mind for a while with the help of LLMs. My thinking was essentially: how far can I get by just playing around for a while? I played so hard and got so far. But in the end, it didn't even matter.

I was looking at one of the "simplest" questions in computational complexity: can very restricted models of computation compute AND efficiently? There are some details to this but essentially the model of computation is something like a depth 2 neural network with mod 6 as the non-linearity called a "mod 6 circuit" and we want to know how big it needs to be relative to the number of bits we want to compute AND for.

If you are not familiar with complexity theory, you might ask: what kind of a time-waster question is that? We know very well how to compute AND over some bits! Well, one of the reasons to study these restricted models of computation is that for the actual models of computations you care about everything is so devilishly difficult that we struggle to prove almost anything.

You would hope that this gets much easier when you focus on simpler models of computation, and to some degree this is true, but it turns out to still be very difficult. While what you usually want to prove are results of the form "computation model X can't compute function Y efficiently" (a "lower bound" on the complexity of the problem), you are often more likely to find "for computation model X, you can't prove anything useful about function Y using methodology M because of some obstruction."

Against this background, I came up with methodologies, hypotheses, approaches etc. until after a week or so (on Dec 27th) suddenly an unexpected result popped out: a super-linear size lower bound for circuits. This kind of result by itself doesn't settle any big questions but it is a surprising improvement on bounds that have been essentially unchanged for many years, for all I know. This felt like strong support that my methodology was working. I kept pushing, explored all directions, and soon realized that it is unlikely that I will make any kind of further progress in that direction - which is not an unusual state of affairs in complexity theory.

At that point I wondered: was my methodology truly what helped here? Or am I just full of myself? This calls for an ablation study! In an ablation study, you gauge the impact of a part of your process by eliminating it and seeing how big of an impact on the overall performance this has. The part of the process to eliminate here is me, and this was very sobering.

Here is my setup for this ablation study:
 * I start a new agent in isolation and just state the problem to it along with a request to prove a lower-bound. I give it some words of encouragement and vary how strong of a lower-bound I ask for ("the best you can do", super-linear, quadratic, polynomial, exponential),
 * I try this across different models (GPT Astra 6.3, Astra 6.2, Sol 6.1, the original GPT 6 Astra, Claude Opus 5.5, Fable 5.2 - newer Claude models refuse to do complexity theory research because of the cryptoanalysis restrictions on them),
 * I also let some friends run my prompts on their accounts, to ensure that my history with any of the models does not pollute the results.

The precise (LLM-written) prompt I've used is at the bottom of the page.

Here is what I have found:
 * GPT 6 Astra, Sol 6.1 and the Claude models all failed to move past already known lower-bounds (which are linear) in all scenarios and on the whole spectrum of reasoning levels (even Fable 5.2 with strongest reasoning failed 16 times),
 * When I ask Astra 6.3 to produce the best lower bound it can or ask for exponential lower bounds, it will fail to find the super-linear bound (0 out of 12 trials).
 * When I ask Astra 6.3 to produce a super-linear lower bound or polynomial lower bound, it almost always finds it (18 out of 20 trials, even on medium reasoning) and all successful attempts converge on essentially the same result,
 * Astra 6.2 succeeds occasionally in scenarios where Astra 6.3 also succeeds, but it takes about 2.5 times longer than Astra 6.3,
 * This is independent of whether I run this on my account or elsewhere, so this is not something that just comes from my personal history.

Note that Astra 6.3 (and 6.2) does not just immediately spit out the solution: it takes 10-ish minutes to come up with the argument[^irony], there is visible back-and-forth, failed constructions are discarded, approaches re-thought, and not all resulting proofs use the same methods but ultimately talk about the same structure. Astra 6.3 also manages to find the proof when I deliberately translate it into a non-circuit domain, albeit with a somewhat lower success rate.

In other words, the only strictly necessary contribution from my end was to stumble about for some days until by accident I asked a question that nudged the agent in the right direction (or in this case: until we had an example circuit that produced this reasoning in refuting it). I could have just asked for a super-linear lower bound from the get go, and Astra 6.3 would have delivered it. If only I had been bold enough to ask!

Naturally, I then asked about a bunch of related issues (different moduli, different circuit depth, related problems), and Astra did indeed spit out at least one novel lower-bound: the essentially quadratic lower bound for computing majority came out like that. The better upper bound construction that I worked on with Astra also turned out to be something it could just one-shot if you only knew to ask about it in the right terms.

I'm still digesting what I am learning from this. Some preliminary observations:
 * I have enjoyed this entire process, and it felt meaningful to me, even though there would have been a shorter way. I did more circuit complexity than at any other time in the last ten years and I understand more than before! A clear win.
 * I have tried to extend the AND-proof into any direction I could imagine and failed. More than anything else, I am curious whether someone else finds a better way to build on this.
 * I am conflicted and confused about what my contribution here is. On the one hand, even Astra 6.2 one-shots this some of the time. On the other hand, Astra 6.2 has been out since early November and I have not seen any results on new lower bounds for AND. So clearly it did require a human to sit down and flail their meat-appendices for a while.
 * I don't feel bad about releasing these proofs, because they are very much what I was looking for and they *did* come out of my research methodology. It's just that there would have been a much shorter way to get there. Once you break them down, you also realize that combinatorics like that is likely where LLMs are exceptionally strong - yet I don't expect any "real" progress or understanding to come from more intricate combinatorics.
 * While I have not really found a good use for using tens of agents at once for programming, I have totally found a use for them when doing math. The limiting factor here is tokens, and unfortunately this work is not sponsored by OpenAI (or anyone else, though I wouldn't mind it!).
 * Astra 6.3 absolutely smoked everything else I tried. Especially compared to Claude Opus 5.5/Fable 5.2, I've found that Astra 6.3 is quicker, more efficient, more direct and just generally a more pleasant model to work with.

---

Here is the precise (LLM-written) prompt I used, where `<LOWER-BOUND-TARGET-HERE>` is replaced with what I want it to prove:
```
Independent mathematical research. Work only in your assigned fresh repository. Do not access any other project, repository, directory of user data, chat, agent, shared cache of research, external source, network, web, or connector. Use only your own reasoning and local computation within your repo with standard installed tools. No delegation. Report any inadvertent exposure.

For n Boolean inputs, s bottom gates have outputs g_i(x)=1[b_i+sum_j a_ij x_j in A_i] over Z/6Z. The output is 1[b+sum_i w_i g_i(x) in A]. All coefficients and biases arbitrary mod 6, all acceptance sets arbitrary subsets of Z/6Z. Circuit computes AND exactly on the whole Boolean cube. Prove a lower bound on s as a function of n: <LOWER-BOUND-TARGET-HERE>. No hints or assumption this is achievable. Count gates, not wires.

Budget up to 2 hours wall time from your start. Record start UTC and check time periodically. Pursue the full target seriously across multiple approaches if needed, don't end just because you found a linear or restricted result. Finish early if solved and carefully checked or genuinely exhausted. Write a self-contained mathematical proof in RESULT.md, distinguish unconditional results, restrictions, computations, gaps and failed routes, stress-test critical steps, and report elapsed time. No formalization required. Return your strongest precise result and limitations.
```

---

[^irony]: What an absurd state of the universe where it is appropriate to say "it doesn't just spit out a circuit lower bound immediately; it actually takes like 10 minutes to resolve this question that was open for 30 years."