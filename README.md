> **LICENSE: This software is open-source for code-audit and demonstrations only. It is not free software - it is only free to run it "as is". It is intellectual property of `dk14`. Allowed to execute in browser "as is". Not allowed to modify and re-sell. All novel algorithms are intellectual property of the project as well. None of this research was sponsored by any public organization, it is fully private research. It is one-way open to the public, so public is only allowed to use the service as it provided by the project. And sources are open for public audit of the software.**
>
> **Non-authorized use, modification and replication will be actually prosecuted. Free use of this software for audit of valuable private keys and pre-images (even in weakened form) is NOT authorized: there will be paid [service](https://enigma.doomsdayexplorer.online/service) for that. And, software that allows full 'on my machine' efficient break of 'secure asymmetric cryptography algorithms' and 'rng predictors' won't be published or used in 'doomsday project'.**

> Demo app of [front-end for Enigma](https://enigma.doomsdayexplorer.online/service):
>
> <img src="./service.png" width="200px"></img>

> Note: demos here are real, it is not AI, real humans writing it, AI cannot - it only convinces you it can code and hack if you naive sci-fi follower - then throws code (that was written 100s times before) at you and tells you it does what you want - when it does not do what you need. Feel free to audit this repo, if you yourself actually need the tooling. And, dear reader, please pay attention, eg complexity is estimated from benchmarks by looking how fast steps/ticks grow when input or some parameter grows, you have to spend time to understand the meaning of the benchmarks (what grows how, how it is different from eg brute-forcing etc). I might not have time to type every detail, since I am less interested in explaining than you understanding.
>
> I am least interested explaining to those who learn from AI. AI is a type of information retrieval system, but same as SQL - it only gives you data. You gotta have your own common sense, coming from real-world experience, to extract information from data. Imaginary friend cannot code (a solution for real problem), 'Carlos'.
> 
> AI only made "coding revolution" in media and "bro-space", not IRL. IRL we gonna step by step wipe out outdated security that legacy inefficient systems rely on (AI including - it consumes too many resources for what it does; its overhead is just criminal). We giving everyone chance to prepare and upgrade, especially end-users.

This repo contains Enigma webapp demonstrating exhaustive enumeration of all possible terminating programs ([`index.html`](https://enigma.doomsdayexplorer.online/) 'full code as html-notebook' file) and [SAT-solver to boost the search](#firestarter-sat-solver-for-enigma). 

Termination is ensured in the language by design - no timeouts.

> The research is presented as HTML for demo purposes (it also acts as a notebook). HTML will be split into typescript files, and a documented library will be published, akin to how it was done with [mg-peers](https://mg-peers.doomsdayexplorer.online/docs/front). 

Abstract machine has `sum`, `diff` and `times` (dynamically aka dependently bounded recursion) operations making it computationally complete 

> proven in chats - since trivial proof you can deduce yourself: abstract 'inc/dec/jmpnz'-machine without input has tower-bound on memory budget that depends only on length of a program: every program that exists has finite length, theoretical tower-bound on memory arises from the fact that program of length N can only accomodate up to N loops, N loops can only go as far as computing tower - so if memory cell reaches this "tower of N" (N in power of N in power of ... in power of N, ...N times...) number or whole memory configuration repeated, one can be sure program is not terminating - necessary and sufficient checks. This, consequently, necessitates bound on runtime budget to reach max-memory state. Enigma can express 'inc/dec/jmpnz'-machine interpreter using that bound as a limit for steps. Thus Enigma can express any terminating program or algorithm.

Static termination check: DAG means terminating program.

Static memoization ensures no equivalent algorithms are enumerated.

Simplicity control (to be improved): from simplest to most complex programs, thus from simplest to most complex outputs.

> Simplicity control will employ advanced form of memoization, discovering functionally equivalent sub-graphs (forall x. f(x) = g(x)). Programs containing more recursion will be considered more simple in order to establish total order, unique in its expressive optimality. Hyper-parameter search will recursively re-use Enigma itself as generator for computationally natural orders (of parameters).
>> This way it would model high-level reasoning of humans, start with programs that are physically and logically/operationally easier for human programmer or mathematician to write out of most fundamental operations.
>> 
>> Length of the program does not imply its simplicity directly. Length of canonical (most expressive program) as measured in amount of Enigma-variables it employs is first, but not the only metric to order programs fundamentally. Total order has to account for a minimal and complete set of metrics in order to derive true measure of program's complexity. *If such order turns out to be not unique - we will also have to show that there is a canonical "compact" equivalence between orders, to prove that performance of Enigma is not affected by a choice of ordering.*
>>
>>> Not truly mathematically proven yet, but preliminarily - we found total order with chat-bot (I found but chat-bot did "verification"). Amount of loops and length of wire should only leave up to ~6000 equivalences (does not grow with amount of loops, size of program etc), which chat-bot called motifs (borrowing from bio). Clustering programs by "amount of loops and length of wire to connect them" gives clusters guaranteed to be less than 6000 (so order of search within cluster is arbitrary; note - same holds for turing and lambda-calculus). The clusters themselves are ordered totally, no way around that order - no other more optimal order can be introduced than this family of orders. Making it secure - no shortcuts.
>>> ** Imolementing and running total order for Enigma requires SAT-solver (see below) is in legal grey area: Enigma is already guaranteed to find any TRNG as "precise replica model", and reproduce its output; total order would guarantee to find it fast and break even "one-time pad" security.
--------
General applications:
- Enigma is algorithm that can generate truly novel algorithms, unlike conventional AI. It can create something completely unpredictable.
- Can be used to find procedural generators for novel virtual worlds, approximations of real-world, eg in gaming.
- Can be used in security as True-TRNG and/or against imitated through appearance TRNGs.

> Obvious example of imitated TRNG; taking SHA-256 hash of a counter: looks "random" but easily reproducible. Another example: using hardware (noise is predictable composition of sines and cosines, but appears 'random' after whitening)

Limitations:
- True semantics of programs are not comprehensible to machines, since machines are limited mechanically. Novel does not mean useful. One has to query Enigma manually and comprehend its IO, to make use of the programs it finds.
- Same as with anything computing predictably: computer is a toy. It meant to play game with user. Reality is in IO, not in predictable algorithms. Confusing one with another is a deadly mistake.

> Q: Is Enigma General Artificial Intelligence?
>
> A: A type of it, the one that can invent. It is strongest possible type - since autonomous intelligence is impossible for computers, due to mechanical limitations. Silicon and metal is not life on this planet. There are environments where it can be life (eg metals become self-healing in high-gravity and/or high temperature, eg in outer space), but practically - nothing like that is possible on Earth or anywhere humans can reach. And intelligence in such environments would arise naturally, not artificially.

--------
Security applications:
- this, in theory, is attack on one-time pad. **Shannon's fundamental assumption of uniformity is rejected**:
   - output, that is easiest to compute with "no-input" program that is easiest to find, has higher probability of appearance
 
> Shannon's entropy only applicable in cases where the whole set of events under consideration is already fully computed, stored and readily accessible, as well as selection procedure, which is not the case in security. Shannon's entropy is loosely applicable to pseudo-random generation (lottery, coin-toss), which is not applicable in security: e.g. outcome of a coin-toss is predictable from initial state and distance traveled: `(init + distance) mod 2`, slight periodic change of initial state and distance gives illusion of randomness.

- true *secure* random is defined as "unknown and hardest to compute from known numbers, up to security threshold".
   - "No input" programs in Enigma already account for known numbers, since such numbers are simply previously outputted (from previous programs) and published ones. Every subsequent program is assumed (without simplicity control, yet) more complex.
  - for a given security threshold (e.g. minimum 100Kwh energy spent on computation) amount of resources needed to actually satisfy it is more than threshold itself and unpredictable: spending nominal amount does not guarantee the number will be unique. E.g. no planned economy can satisfy true randomness.
> Clarifications. We demonstrated that "no planned economy" can produce secure random. That implies that no standardization can, in principle, give you a predictable (in amount of resources) way to generate secure random for given security threshold. This is disproof by counter-example - it universally disproves "planned secure random", e.g. any NIST claim, any institutional claim, any business that is certified by institutions/regulators automatically disqualified, since they assume small finite time needed to obtain a true random number, which is not true. All statistical tests randomness tests are disqualified, since distribution cannot be known in advance. It is impractical to reject every made-up counter-argument when general disproof by counter-example is already in place: we show that numbers can repeat, regardless of order of programs and we show that fundamental problem is non-monotonic.
>> we don't show total order of programs, absence of shortcuts, and to what extent existing systems are vulnerable. This is matter of future work. What is demonstrated is enough to realize that existing systems and approaches fail to meet the guarantees they claim formally - it rejects existing institutional standards formally (precise math is trivially deducible from code), total order is not needed to show it - any order is sufficient.
>>
>> [extra-notes on overall state of Explorer Project](extra-notes.md)
 
Enigma will be a reference deterministic TRNG for https://doomsdayexplorer.online defense network.

-------
Test cases: 

Enigma has DSL for test cases. In [`index.html`](https://enigma.doomsdayexplorer.online/index.html)

<img title="a title" alt="Alt text" src="./dsl.png">

Extras: 

-  [`trng.html`](https://enigma.doomsdayexplorer.online/trng.html) contains typical TRNG replica, abstracting from physical parameters. 
Enigma is expected to find this replica fast, given proper simplicity control.
- enigma-lite is in development: [`enigma-lite.html`](https://enigma.doomsdayexplorer.online/enigma-lite-promo.html)
- see SAT-solver below

P.S. No AI was used to write the apps.

-------

Layman explanation of "one-time pad insecurity":

Number 3 appears in nature more often than 198394838854. Shannon, however, assumed same likelihood.

Size of a number is not necessarily important. 300000000, 3232323232 have similar high likelihood of appearance with 3, while 285759 is much less likely. 

What important is how hard is it to find a way to create a number and how hard is it to create it using that found procedure. 

-------

Interpretation of results (Enigma benchmarks):

Currently, without simplicity control (naive version, heuristic attempt with chosen hyper-parameters), tested against `crypto.getRandomValues` on MacBook Pro M1. 

For two bytes of "randomness", the algorithm often finds "random" value faster than brute-force. 

22 vars: 

- 19770 found after trying 4500 programs
- 60681 found after trying 7300 programs
- 15891 found after trying 54300 programs (overshoot)
- 59611 not found after trying 100000 programs
- 7751 found after trying 76900 programs (overshoot)
- 26423 found after trying 44100 programs (overshoot)
- 26231 found after trying 78400 programs (overshoot)
- 19010 found after trying 1100 programs

If we naively take uniform assumption (standard conventional security assumption) - then 39% of generated keys can be found 10 times faster than brute-force. If the goal is to find the first vulnerable key among 10 keys (e.g. used for certificate or wallet) - then such key can be found 10 times faster than brute-force, 4 keys out of 10 can be found 10 times faster than brute-force.

> note on overshoots and "not found" - if the goal is to find at least one vulnerable key (e.g. "scanner tool"), overshoots become non-issue effectively - only  best case scenario is relevant.

In reality the function is non-monotonic, so no probability distribution applies, every new observation creates new distribution. It is only argued that under standard security assumptions, the algorithm outputs alarming statistics for secure enclaves.

If we consider physical limitations on human thinking and computation together with mathematical unpredictability of the time needed to meet given threshold, then situation becomes actually alarming, since "simplicity control" would find algorithms that naturally come first "to the mind or computer", even if they kept secret.

> Common misinterpretations warning: one with a good eye, can clearly see that distribution above is not binomial, is not Gaussian, not Bernoulli etc - it is simply non-monotonic. So we don't exploit any statistical properties. We don't play statistical gamble, we don't speculate we DON'T argue "look it's 50% right, so that if that 50% wins - it's a lot", we instead demonstrate that distribution obtained above does not and cannot fit any monotonic statistical distribution, akin to how discrete log problem does not fit any (we only consider inductive proofs valid). We show how dangerous it could be, currently on small numbers. 
>> While this is mathematically strong disproof by counterexample to assumption of uniformity, it strongly demonstrates that "one time pad security" claims are wrong. It does not, however, demonstrate full insecurity of digital security systems in place, or rather, to what extend they are insecure - this requires further improvement of Enigma.
>> 
>> It is WIP and we encourage to take current results as inspiration for future work. White-hat aspect of Doomsday Explorer Protocol additionally gives ethical assurances for experienced security researchers, since the protocol is compatible with Enigma - Enigma is NOT a doomsday device, ignorance is. Even in current PoC state, Enigma can output quite big numbers - so it is ready to integrate to the protocol if/when the project receives proper competent public attention and lifts off.
>>
----
# Firestarter: SAT-solver for Enigma 

(PoC)

>>
> `sat.html` and `dlp.html` contain initial drafts for fast SAT and DLP solvers - e.g. for PoW-mining and direct inversion of public keys. **Legal note: it is only allowed to use sha-solvers for mining or pre-image attack on known random hash (not on secret pre-image), same for DLP: either known public "secret" or "bounty wallets" (declared by users) in upcoming Explorer Network.** Be careful improving/fixing this SAT solver: it is not trivial DDLP, not heuristic Z3 - it is novel and more powerful approach "lazy DNF solver on DAG with rank-order and memoization", it currently solves sha8 toy 8 rounds 4 bits within reasonable time (bt correctness needs to fix trivial parity bug), estimated as poly-k (tentative proofs, utilizing the fact that SAT is only NP-hard for curcuits that are either Np-hard to generate or evaluate), divide and conquer for rounds. It does not make any assumptions about variables (it simply cut-offs contradictions early for divide-and-conquer, no "clause learning" needed), so does not care scheduling throwbacks and confusion, unlike DDLP/SMT. It will be core solver for Enigma's total order, it is fast-fail like SMTs, so can be used for static analysis. **It is legal to fix and improve this solver, if you catious researcher - you can simply mine a block for "bitcoin:bc1qekvmkczge3hxrvwdf2lj3yyvgjnparn3fdf9lg" address of the "doomsday explorer" project's fund as a safe public demo.** Doomsday website is wrapped in memes and non-sense specifically to amortise social impact of such demonstrations. **Spamming bitcoin network with multitutude of blocks is illegal though**, and for demo to be safe, "reasonable doubt" has to be introduced - block should be submitted within artificially delayed time rather than near-instantly. Note: Private disclosures do not apply to public wide-use algorithm (eg NIST is public org, not private firm - secretly sharing full solver with them, would make no sense to them).


---

SAT-solver demo: https://enigma.doomsdayexplorer.online/sat

> It scales linearly on amount of input bits (variables to solve for) and amount of rounds (how deep is DAG). Together, worst complexity is approx cubic to amount of nodes in DAG. Achieved by lazy-DNF solving (instead of heuristics; **literally algorithm is just lazy delayed memoized ordered reduction of DAG to DNF**) and order of scan that avoids jumping to next round when contradiction might throw-back to previous. No "clause learning", repetitive pattern in DAG are ignored for now - algorithm for automatic fixpoint-inference is drafted (to avoid explicit bitvector hints), in an way that would actually make it useful.
> Due to poly-k complexity, it is faster than Microsoft Z3, in terms of pure-asymptotic. Can be made faster literally.
>> Solver can be used as fast-search for ATP canonical cases (the type that proves general theorem by finding set of inputs that lead to 100% coverage of program representing such theorem). This is use case for Enigma "simplicity control" aka "total order" - we need to prove equivalences to enumerate fast, and from simplest (by cannonical loop-count) programs to most complex.
>>> So solver allows building full efficient Automated Theorem Provers, not just SMT.
>> 
>> Or for general IRL-problem applications, to find "how" (fitting plan of action) when you know "what" (goal and constrains)
>> 
>> Performance notes: Poly-k time is still quite slow for cryptography: ~10000 nodes in DAG of toy SHA cubic is 1trillion for worst-case, real sha-256 linear average 64 * 256 * (30,000 to a 1,000,000 - scaling bits for sha8) would be ~ 70,000,000 iters for sha256 is ~2years to find one pre-image with js-version (and worst case is 10^15 iters). Version published here is not that suitable for bitcoin-mining without improvements either, maybe pool-mining though. More advanced versions cannot be published for security reasons. This demoes poly - good enough.
>> 
> **Benchmark**: 2-bit input (2 vars), rounds++: 40k -> 80k -> 120k -> 160k. Increasing bits and rounds together - discovers more DAG, so it goes towards cubic curve rather than linear.
>> While solvers on the market (eg Z3) go exponential worst-case on cryptographic algorithms (and even for business applications), as good as brute-force: fast-fail is just brute-force finding password faster than full exp-case. "Clause learning" is just bringing "EXP EXP" of DDLP to EXP of naive brute-force.

-----
Benchmark:

<img title="a title" alt="Alt text" src="./benchmark.png">

Linear scale to bits and rounds. Cubic scale to amount of input bit-variables.
> need to confirm cubic with better low-level performance, eg webassembly AssemblyScript, to see more variables - OR see below for indirect confirmation for 4-bit sha).
> **I know how to do, pero this needs funds: donate or invest into doomsday explorer, for [AssemblyScript SAT-solver open-source](https://github.com/dk14/solver-wasm/)**. Don't worry about NSA interfering - they know :).

------
> More benchmark tests (on 4-bit sha, for input-bits++) show "solver = optimal enumeration over canonical (aka non-redundant, natural) input cases, up to 100% branch coverage (a proof for circuit)". Sometimes solver solves faster for higher-input-bit case because of the nature of the required output.

Experimental Proof-of-Poly: 

<img title="a title" alt="Alt text" src="./proof-of-poly.png">

Bonus: with non-linear dynamic order, more input bits can be faster:
<img title="a title" alt="Alt text" src="./nonlinear.png" height="300">

Poly scale to amount of expressions in DAG. Amount of direct relations between expressions, to be precise (that is why cubic to expressions)
> DAG to not be confused with tree - trees blow exponentially for sha256, DAG does not. Solver has stable ids, issued on construction, solver does not introduce new ids.
> Redundant increase of bits (for given DAG) has no effect on solver's performance.
>
> 
> Q: Is EXP worst-case realizable for solver? Worse than EXP? 1) EXP can be realized in theory, but requires attacker (against solver) computing a truly non-linear circuit , which is EXP time in itself. 2) Worse than EXP is not realizable - memoization prevents that.

Poly in size of DAG, poly-like in `inputBits`. Poly in rounds, poly in output bits.

----
Q: Okay, "lazy-DNF solver beats monoculture solvers. Whole public relies on SHA256. I (researcher) mined a block for doomsday project "bitcoin:bc1qekvmkczge3hxrvwdf2lj3yyvgjnparn3fdf9lg", how do we (https://digidoom.org) interact with informal public about such discovery?

A: Safe public demonstration needs “expensive crazy hype” around it, so no one would believe it at first. it gives time for orgs and users to migrate.

Eg LISA BLACKPINK could start rapping about solvers satisfiability and btc-mining.

> “Almost broke S.H.Ay, 

> enough of solving for today; 

> monoculture agriculture counter-culture; Imma vulture.

> lazy mine, it all mine, verify satisfy”

<sup>For those who still reading. "Firestarter" code-name is from electronic music too, just the other kind.</sup>
