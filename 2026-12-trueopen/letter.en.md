# A name for what you already uphold — on reading TrueOpen's documents and code (public version)

*This is an English translation. The original is in Korean ([letter.ko.md](letter.ko.md)). I translated it with the help of AI and reviewed it myself; where the two differ, the Korean original prevails.*

> **As of: December 7, 2026 (Korea Standard Time).** I wrote this from the documents, code and papers publicly available on that day. Anything that changed afterwards is not reflected. The repository versions (commits) I read are listed under Sources at the end.

## 0. Preface

My name is Kiha Kwon. In Korea, I run PLOT, an AI interactive fiction service available in 40 languages — which makes me someone who **buys** inference. Before this, I designed 'trust-without-trusting' mechanisms on a blockchain.

While looking at TrueOpen as a possible provider for PLOT, I ended up reading its whitepaper, handbook, repositories and papers. Thoughts kept coming as I read, so I wrote this. It's written as an individual, not as my company's position, and I wrote it because I wanted to. It doesn't claim to have the answers; it's hoping for a conversation. I've sent a more detailed version to the TrueOpen team separately.

Borrowing the 'Evidence boundary' footer from TrueOpen's docs site, I've marked the strength of the evidence. [Verified] means I opened the original text or code myself; [My reading] is my own interpretation. Everything is as of December 7, 2026.

### Why I'm publishing this, and the freedom not to adopt it

By publishing this, I don't want to place any moral obligation on TrueOpen's future.

What I found is one possibility TrueOpen's technology could realize — not a mission it must fulfill. If TrueOpen chooses a narrower goal, grows into a more commercial organization, or heads in an entirely different direction I haven't imagined, I won't regard that, in itself, as an ethical retreat. Running a business honestly and responsibly, and earning prosperity from its results, is a way of life that fully deserves respect. Not every technology organization has to save the world.

I'm leaving this in public to record my thinking and intellectual contribution, not to bind TrueOpen's choices. All this record shows is that I publicly made this suggestion on this date. If TrueOpen later takes a similar path, that may well be their own thinking.

What I want to offer is philosophy as a possibility, not philosophy as an obligation. If anyone criticizes TrueOpen for not adopting the philosophy I suggested, I will reject the very premise of that criticism. I don't mean to rule out fair criticism of actual wrongdoing.

**How this was made.** I work with a team of AIs. For this piece too, I used AI to research public materials and to draft; I reviewed and decided what to include, what to leave out, and the final wording.

---

## 1. Summary

1. **TrueOpen already has a solid professional ethic.** What struck me most was the honesty with which its inner documents trim back its own outward slogans, one by one.
2. **Within what I could find, that ethic doesn't yet appear gathered into a single statement.** What the technology does is carefully written down, but I couldn't find what comes first when values collide. I don't know whether no such statement exists or I simply didn't find it. But the bigger the work grows, the more decisions such a statement can support.
3. **It's hard for a small team to beat big companies on the sheer scale of its technology. The way to win is for the technologies to line up in one direction, and the mechanism for that alignment is philosophy.**
4. As a candidate for that language, I'm putting forward **'democratizing access to AI compute.'** I offer it as a mirror; which language to choose is for TrueOpen to decide.

---

## 2. What's already there

### 2.1 The honesty of the inner documents

[Verified]
- Directly beneath the homepage's slogans, the handbook spells out the limits itself: this is *"not a 'zero logs' guarantee"*; it is not a cryptographic guarantee of exact FP8 computation for every response; 'built-in royalties' are not a promise of instant payment on every call.
- The Explore, research and whitepaper pages of the docs site each carry the same footer: *"published experiments and protocol designs do not establish that every production request is verified."*
- *"Repository code, experiments and production deployment are separate evidence states."* Code existing, an experiment having been run, and something running in production are different states of evidence. Because I work by the same standard, reading that sentence made me feel this was a team I could talk to.
- The launch post called openness, verifiability and privacy *"commitments that guide our ongoing work—not promises we can declare fully fulfilled with a Beta release"*.

### 2.2 Professional ethics visible in the choices

[Verified]
- Not selling its own coin (*"We do not raise funds through initial coin offerings"*), and saying it will make the flow of money in and out public on the blockchain. A choice that passed up the easy path of using hopes of a rising token price to subsidize the supply side.
- *"We do not seek profit for the organization, but we want participants to earn income."*
- Publishing failures. The verification experiment repository keeps even the failed attempts as raw logs.
- When attaching a license to the core repositories for the first time, fixing its own date — 2030-11-30 — on which they convert to Apache 2.0.
- *"The protocol does not create debt, mint missing balances, or borrow from the treasury to complete a payout."*

### 2.3 Priorities already hidden in the rules

I couldn't find a sentence that explicitly says 'when values collide, this comes first.' But reading the rules, one can find some of the criteria TrueOpen already judges by. The sentences are [Verified]; reading them as an order of priority is [My reading].

| Comes first | Comes after | Source sentence |
|---|---|---|
| Verification and public accountability | User privacy | *"…without weakening verification or accountability."* |
| Participants' income | Organizational profit | *"We do not seek profit for the organization, but we want participants to earn income."* |
| Fixed invariant rules | Governance votes | *"Passing a vote grants authorization; it does not allow the action to bypass protocol invariants."* |
| Keeping the books correct | Completing a payout | *"Funds cannot cover one another's shortfalls."* |
| Honoring the meaning of past commitments | New rules | *"Later changes must not reinterpret work already accepted."* |
| Opening the door (permissionless registration) | Quality guarantees | *"Permissionless registration does not guarantee that anyone will serve a model…"* |
| Being able to correct wrong decisions | Finality of the first decision | *"Initial decisions can be wrong and must remain open to evidence-based review."* |

I drew this order out of a handful of protocol rules. I don't know whether it reflects the values of the organization as a whole, applying in every situation. That's for TrueOpen to decide.

**TrueOpen is already making these judgments.** Naming them and putting them into words is what turns them into principles. Once principles exist as sentences, there's a basis for consistent judgment even when the founders aren't in the room, even as the team grows.

---

## 3. Places that don't have a name yet

### 3.1 When three values collide

The launch post placed openness, verifiability and privacy side by side, but didn't rank them [Verified]. As the work grows, collisions like these will come [My reading].

| Collision | A question that will need an answer someday |
|---|---|
| Openness vs. survival of the ecosystem | When, and to protect what, do you close the door for a while? What would make you open it again? |
| Cost of verification vs. cheap access | Is it acceptable for people who buy cheaply to get less verification? |
| Privacy vs. verification and accountability | How do you tell customers how many hands their text passes through? |
| Permissionless registration vs. safety | How do you uphold open registration and the protection of minors together? |
| Transparency vs. limiting the spread of harm | When an incident happens, what gets disclosed, and when? |
| Public mission vs. the team's livelihood | 3.4 |

### 3.2 Applying the inner standard to the outward copy too

The standard set by the inner documents ('implemented, measured and planned are different states of evidence') is excellent. Hold the homepage slogans and introductory posts to that same standard, and in a few places the slogans can be seen running a little ahead of the inner documents. It's a common gap for a small team that builds fast.

I think this is a question of alignment, not of technology. If the outward copy were anchored to the same philosophy, the team's honesty would be visible from the very first place a customer looks.

### 3.3 A thought experiment about 2030

Suppose that in 2030, when the license opens up, someone uses the code to build a network that's cheaper and more stable and opens compute to more people. Would that be something to welcome, or a threat? Probably both. More people gaining access to compute is good news, and at the same time a threat to the team's livelihood and the organization's survival. Both are legitimate feelings. So the real question isn't 'welcome or threat?' but **what to use as a guide when both interests are present at once.** Where success is placed — somewhere between 'the TrueOpen network surviving' and 'the problem TrueOpen set out to solve getting solved' — sets that guide, and that guide is a philosophy.

### 3.4 Defining success, and the team's share

For an organization doing public-interest work, I think the day the world has changed so much that the organization is no longer needed can also count as success [My reading]. If there were a sentence saying that fulfilling one's calling and then bowing out is not failure, the 2030 question — and whether to adopt someone else's better technology — would both become easier to answer.

That doesn't mean the team should go hungry. Participants' income is carefully designed into the mechanisms. I'd love to see how the operating team itself will keep going for the long term written in the same language. There's nothing shameful about a team earning a living and a reasonable measure of wealth. On the contrary, if the people who hold the philosophy burn out first, the organization gets pulled along by the priorities of investors or grant-makers.

As an example, let me show you something I designed a while back: a concept for a borderless emergency-aid network on a blockchain, in which I structured the founder's compensation as a 'reverse-exponential dilution curve.' The compensation ratio starts out large and then shrinks automatically as the treasury grows, converging to a 'presidential pension' level (think of the fixed, publicly known pension a former head of state receives). The size of that pension was tied to **N times the average amount paid per person helped that year**. The founder's compensation was linked to how many people were helped, and how deeply. The design was meant to keep good intentions from turning into power, by using public rules to guard against the operator's whims. Please take it not as the right answer, but as one picture of how the team's share, too, can be written as a principle.

### 3.5 The research network and today's service

TrueOpen has both an open network on a blockchain and an API service operating today. If how the two connect within the same philosophy were written down in one sentence, I think outsiders would find the two strands less confusing, and the team could make future decisions in line with that sentence.

---

## 4. Technology is a means — winning through alignment

[Verified] The question 'did a remote inference provider run the promised model at the promised precision?' is one that academia, decentralized projects and large labs have all been working on in 2024–2026. On the proof side, results from a large lab (e.g., Anthropic FlashProve, November 2026) have also appeared. Security assumptions and experimental conditions differ, so a simple comparison on speed alone isn't possible — but it's clear that large labs, too, have entered this problem in earnest.

Yet I don't think TrueOpen's place lies in 'the fastest proof' [My reading]. I think it lies in **tying verification, settlement, registration and privacy into a single open market anyone can enter** — something large labs either don't do or have no reason to do. With a clear philosophy, better proof technology built by others can be slotted in as a component. I believe that, rather than the organization that shows off its own technology, **the organization that can let go of its own technology when it doesn't fit the philosophy, and use someone else's,** is the one that wins in the end.

Original contributions are clearly visible, too. The fingerprint that tells models apart by their 'layer-0 expert routing' in MoE models was an interesting result — within what I could find, I haven't seen the same proposal [My reading]. Running sampled proofs for a 70B model all the way through and publishing even the raw logs is diligent work as well.

One thing I'm curious about: the published 'verification cost of about 1%' is a figure for conditions where the output is much longer than the input and requests run one at a time. For customers like me who send a long preceding context each time, I'd love to see it published someday how verification cost changes, and who pays for it.

---

## 5. One language — democratizing access to AI compute

### 5.1 Philosophy is what aligns technology

Let me start with my own story. PLOT doesn't compete with big AI companies on model performance; that's a fight we can't win. Instead, I made rewinding, long-term context, 40 languages, screen-reader accessibility and a structure that lets people keep reading for free all flow from a single reason. Rather than listing each as a technical achievement, lining them up in one direction is, I think, what keeps PLOT standing.

It's fine if the order is reversed. I, too, found the technology first, built the product first, and arrived at the philosophy later. That's how it goes for most of us. But as the work grows, it wobbles without a philosophy — because decisions outside the technology pile up, like copy, new businesses, licensing and the team's share, and there's no sentence to tie those decisions together in one direction.

**People don't exist for the organization, the organization doesn't exist for the technology, and technology exists to realize a philosophy.** Seen this way, even decentralization is a means rather than an end. It's the right means for now, and will be for quite a while. But it's still a means.

### 5.2 Rereading TrueOpen's technology through a single reason

| Technology element | Its reason for being under this philosophy |
|---|---|
| Using idle GPUs | Turns unused compute into cheap access |
| Open registration and decentralization | Not bound by any single provider's permission or blocking |
| Open-weight models | A choice beyond one company's model policies |
| Verification | The right not to be cheated, even when buying cheap |
| Privacy protection | The right to the same protection, even without money |
| No coin sales, transparent settlement | Puts real compute and contribution at the center, not speculation |
| Open research | Widens access to knowledge and technology as well |

### 5.3 Same service, different priority

**What money buys is time — not trust, not rights.** If two customers order the same model at the same security level, the model, precision, verification and privacy should be the same whether they're on a free tier or a big spender. All that paying more can buy is a place in the queue. Just as on BitTorrent those who upload more download faster, contributions other than money could also translate into a place in line. With a mechanism that moves people up the longer they wait, those who can't afford to contribute won't be pushed back forever either.

### 5.4 Doors closed for reasons other than price

Low prices alone don't widen access. For people without a means of payment, people who struggle to read English or Chinese, people in places with unstable networks, and developers who work only with a screen reader or a keyboard, the documentation, the console and the payment flow are each another door. A team that speaks of access rights could give these doors the same weight. Because I've worked with accessibility at the center of my product, this is where I'd especially like to lend a hand.

### 5.5 The north star

> **How many people who previously couldn't use AI compute started building through TrueOpen?**

An organization that watches this number alongside operating metrics like GPU count or token usage won't measure itself by sign-ups or credits handed out alone. The team needs to earn enough to keep working for the long haul, and it's fine for it to build a reasonable measure of wealth. And if someday access to compute becomes wide enough across the world that TrueOpen has fulfilled its calling, that would be a meaningful and wonderful ending in its own right.

### 5.6 A mirror from outside — the language of 'AI basic rights' one country is writing

[Verified] A bill is now before Korea's National Assembly: the bill on an AI Basic Society and the Protection of Citizens' Rights (인공지능 기본사회 및 국민권리 보장에 관한 법률안), sponsored by Assembly member Cha Ji-ho (introduced 2026-09-02; bill no. 2221011). Article 37 (AI Basic Rights) of the bill sets out the following rights.

> (1) Every citizen shall have the right to use, without discrimination, the AI basic services under the subparagraphs of Article 32(1).
> (2) The right under paragraph (1) includes the following:
> 1. The right to equal access to AI basic services
> 2. The right to request an explanation of the AI decision-making process
> 3. The right to object to an AI decision and to request its review
> 4. The right to remedy for damage caused by an unjust AI decision
> 5. The right to protection of personal information in the course of providing AI basic services
>
> (Unofficial translation of Article 37 of the bill. 'AI basic services' here means AI services provided or supported by the State or local governments — Article 2 of the bill.)

Pairing these rights with the mechanisms TrueOpen has built that touch on them gives something like this [My reading].

| Right in the bill | TrueOpen's mechanisms that touch on it |
|---|---|
| The right to equal access | Cheap idle compute, equal service |
| The rights to request an explanation, to object and to request review | Execution verification, challenge rounds (though execution verification only shows 'whether it ran on the promised model'; it doesn't explain 'why the AI decided as it did') |
| Remedy for damage | Stakes and penalties, settlement refunds |
| Protection of personal information | Anonymous payment, per-task keys, content encryption (all in design or development; not yet on the testnet) |

These pairs 'touch'; they aren't 'the same.' The bill's rights concern services provided by the State and local governments, and TrueOpen's mechanisms are part of the technology such services could rest on. Technical mechanisms satisfy only some of the conditions of a right; they don't stand in for the right as a whole. Still, while a state is writing these rights into sentences, TrueOpen is building mechanisms that could support part of them with technology. Connecting the two makes possible a self-definition like **'the layer that underpins AI basic rights with technology.'** State-led models tend to lean toward collecting data; technology that aims for 'even the operator can't see the content' can fill exactly that gap.

---

## 6. Next steps — if you'd like

- **One principles document.** You could start by drawing out the hidden priorities in 2.3 and writing them as sentences. Nothing needs to be invented; it's a matter of naming judgments you already make.
- **A place to receive proposals on direction.** Since the docs repository has a rule against publishing open questions and unannounced plans, a separate place to receive proposals on principles and direction (a proposals repository, an issue label, or Discussions) would let outsiders contribute too. For a team building decentralized infrastructure, keeping the direction-setting process open would also suit the philosophy well.
- **A stakeholder rights document.** A document setting out, for customers, model creators and GPU providers each, what they can expect and what can't yet be promised. It would gather onto a single page what TrueOpen's inner documents already do well.

I've opened an issue in a TrueOpen repository proposing the first of these (https://github.com/TrueOpen/docs/issues/7).

---

## 7. What I'd like to ask

1. What was the most concrete event or experience that got this project started?
2. Over these three years, which hypothesis changed the most?
3. When openness, verification and privacy collide, what does the team protect first right now?
4. Is there anything in this piece that's wrong, or that made you uncomfortable?

There's no obligation to answer any of these.

**A contributor's right lies in the record; the right to decide rests with those whose work it is.** I place this piece under that principle as well.

Thank you for reading something this long.

Kiha Kwon (writing as an individual)
— Co-founder, MNDD · Founder, Studio MirrorLab · runs PLOT

---

## Sources

- Launch post: https://github.com/TrueOpen/docs/blob/main/articles/2026-09-28-trueopens-first-inference-request.md
- Organization profile: https://github.com/TrueOpen
- Docs repository and whitepaper: https://github.com/TrueOpen/docs
- Handbook: https://trueopen.ai/en/docs/handbook/overview/ · The implemented / measured / planned distinction: https://trueopen.ai/en/docs/roadmap/
- Research: https://github.com/TrueOpen/lmcv-experiments · https://arxiv.org/abs/2609.27367 · https://github.com/TrueOpen/slp-experiments
- Anthropic FlashProve: https://www.anthropic.com/research/provable-inference
- Korean bill: https://opinion.lawmaking.go.kr/gcom/nsmLmSts/out/2221011/detailRP (bill text PDF)

### Versions checked (2026-12-07, around 16:00 Korea time)

| Repository | Version read (commit) | Commit time (UTC) |
|---|---|---|
| TrueOpen/.github | `7d9451b` | 2026-09-28 02:18 |
| TrueOpen/docs | `f110945` | 2026-12-05 03:24 |
| TrueOpen/node | `1088bf5` | 2026-12-07 04:32 |
| TrueOpen/cortex | `5005374` | 2026-12-06 16:48 |
| TrueOpen/wire | `46dbfdf` | 2026-12-05 08:42 |
| TrueOpen/nexus | `801d2e7` | 2026-12-06 14:09 |
| TrueOpen/trueopen-sdk | `a497932` (later, at 16:45 KST, `06ced66` was pushed — adds a command-line feature) | 2026-12-07 07:23 |
| TrueOpen/lmcv-experiments | `830349f` | 2026-11-27 01:45 |
| TrueOpen/slp-experiments | `51b2512` | 2026-11-11 10:03 |
| TrueOpen/public-model-registry | `db5f0fa` | 2026-12-06 14:32 |
| TrueOpen/sillytavern-trueopen | `39e556d` | 2026-12-07 02:10 |

Web pages were read the same day between 16:00 and 17:00 Korea time. The handbook chapters were the "Sources reviewed: 2026-12-02" versions (the overview chapter, 12-03).
