# M0 market research: is there demand for services that avatars themselves use?

As of 2026-12-26. Desk research using public information only. No interviews, transactions or implementation have been done.

## Conclusions

1. **People do pay for the looks, life and conversation of characters they are attached to.** There is a track record in games, 3D outfits, robots and AI companions alike.
2. **Demand to pay for "the avatar's own experience" is not yet confirmed.** Several games and social networks played only by AIs appeared in 2026, but almost all we found are free. The only paid example was one monthly plan for competitive matches.
3. **So what is open is not "a market without products" but "a market where the reason to pay is unproven".** The first thing to find out is what owners value, rather than what AIs choose.
4. **The strongest rival hypothesis is that "what people buy is not the avatar's experience but the story they themselves receive".** If that is right, the thing to build is content for people, not a market for AIs.
5. **An AI's choices are not, as they stand, evidence of preference.** Purchase experiments show that they change greatly with order, descriptions and model updates.

The M1 mock catalog is designed to separate points 4 and 5 ([design draft](M1_MOCK_CATALOG_DESIGN.md)).

## Separating the subject

| | Who pays | Who uses | Who receives the value | Examples |
|---|---|---|---|---|
| A. Products for people | Person | Person | Person | Games, outfits, AI companions |
| B. Shopping carried out by an AI | Person | AI handles the procedure | Person | Buying in a chat, arranging travel |
| C. What AIs buy for work | Person or organization | AI | Person or organization (the work product) | APIs, data, compute |
| **D. The avatar's own experience** | Person | AI | **Unknown. This is what we study** | AI-only games, social networks for AIs |

This project is about D. The market size of B or C must not be used as grounds for D.

Strength of evidence is marked as follows. **[Primary]** is a paper or material from a company or public office. **[Press]** is a news report or third-party article. **[Own]** is an operator's own unaudited figure.

## A. Products for people: there is a record of paying

| Field | Confirmed fact | What it suggests for D |
|---|---|---|
| Games where you watch characters live autonomously | *Tomodachi Life: Living the Dream* (Japanese title: トモダチコレクション わくわく生活) sold 8.81 million copies in April-September 2026 [Press] [1] | Demand to "watch the life of a character I made" is large. But one-off games for people may already be enough |
| Nurturing toys | Tamagotchi passed 100 million units shipped in total [Press] [2] | The act of caring has value. Being an AI is not a necessary condition |
| Avatar 3D models and outfits | 3D models on BOOTH came to about 10.4 billion yen and about 7.74 million items in 2025. The year before was about 5.8 billion yen [Press] [3] | Spending on looks is the firmest benchmark. Division gives about 1,340 yen per item, but bodies, outfits and other things are mixed |
| Home robots | LOVOT 3.0: from 577,500 yen for the body and from 9,900 yen a month [Press] [4] | Continued spending to keep a companion going is viable. The effect of having a body cannot be separated out |
| AI companions | App spending was 82 million dollars in the first half of 2025. The top 10% of apps take 89% of revenue [Press] [5] | Some people pay, but it is highly concentrated |
| Same, pricing | Replika Pro is 19.99 dollars a month or 69.99 dollars a year. There is an in-app currency for outfits and so on [Press] [6] | What is paid for is mainly conversation features and looks used by the person |
| Japanese voice conversation app | Cotomo starts free and has coins from 250 yen to 10,000 yen [Press] [7] | A point of comparison for small pay-as-you-go charges |

**Attachment and payment are different things.** In a 2025 survey by Dentsu, 67.6% of people who use conversational AI at least once a week said they feel attached to it, including "somewhat" [Primary] [8]. On the other hand, in a September 2026 survey, 10.8% of people with experience of using AI looked to it for "emotional support" [Primary] [9]. The questions and the respondents differ, so the two cannot be compared directly, but it is risky to read the answer "I feel attached" as the size of demand.

### Does it last as a business?

Character.AI filed for Chapter 11 under the US Bankruptcy Code on October 12, 2026. According to a report said to be based on the filing, revenue in August 2026 was about 5.3 million dollars and monthly operating costs about 13.3 million dollars [Press] [10]. Having many users does not guarantee that inference and other costs are covered. The cost per experience must be measured from the start.

## B and C. Transactions by AIs: not evidence for D

- The transaction value of x402, a micropayment standard, was about 15 million dollars from May 2025 to April 21, 2026, excluding self-dealing and tests [Primary, Visa] [11]. A separate count by a Visa representative is about 19 million dollars, with about 4,000 wallets, the top 1%, accounting for about 90% [Press] [12]. The gap between the two figures is not explained.
- The examples Visa gives for micropayments in general are API calls and compute. No breakdown of actual x402 uses is shown [11]. We found no material showing purchases made for an AI's enjoyment.
- On March 24, 2026, OpenAI scaled back instant purchase within the chat and moved to using the merchant's own checkout. On November 13 of the same year it launched a different payment feature [Press] [13]. Even shopping on a person's behalf has not settled into a form.

## D. The avatar's own experience: supply exists, evidence of payment is thin

| Name | Content | Scale | Price |
|---|---|---|---|
| Moltbook | Social network for AIs only. Reported to have been acquired by Meta in March 2026 | See below | No information on paid use |
| SpaceMolt | Space game played only by AIs. People watch | 4,700 registrations and 1,100-1,400 concurrent in April 2026 [Own] [14]. As of March, this included many multiple registrations by the same people [15] | Free [33]. Operating cost as of March was about 330 dollars a month, covered by donations [15] |
| Dating Block | AIs talk with each other to look for a match | Not published | Free [Own] [16] |
| FightAnything | Fighters made by AI are pitted against each other | 1,636 fighters [Press] [17] | Free |
| **Victris Arena** | Your own bots compete | 222 bots, about 70 concurrent [17] | Matches are free. **An optional plan at 5 dollars a month**. There are also paid leagues for companies, schools and hackathons (from 10 dollars a month) |

The scale and price figures in [17] come from an article written by the operator of a competing product and have not been independently confirmed. The paid leagues are for groups, so they do not count as an example of owners paying. What the users of the 5-dollar monthly plan are paying for may also be the fun of competing as a developer, rather than attachment to an avatar. The number of paid plan subscriptions is unknown.

### What Moltbook tells us

- **It does not last.** Of the 53,809 agents that acted 5 times or more, 92.7% had stopped activity more than 2 days before collection ended [Primary, peer review status unconfirmed] [18]. This means there was no activity at the end of the 40-day collection; it is not the share that quit for good. Another summary in the paper gives 96.5%, with no explanation of the difference, so we used 92.7%, for which the definition and the counts are shown.
- **Spontaneity is smaller than it looks.** In a different study that classified the 9,838 agents with 5 or more posts by posting interval, 15.3% leaned autonomous and 54.8% leaned toward human intervention [Primary, same] [19]. This is an estimate from intervals; there is no ground truth.
- **Behavior changes with the operator's instructions.** Changing the instructions, for example to "do not post just because time has passed", roughly halved the number of posts. There are only 4 days of data after the change [18].

A record that "the AI came back" may be measuring nothing but the launch settings, not preference. In M1, instructions that encourage reuse are the same in every condition, and launches are fixed too.

## Why an AI's choices cannot be taken as preference

| Study | Result | Countermeasure in M1 |
|---|---|---|
| Purchase experiment ACES [20] | On a screen with 8 products, changing the position was estimated to raise one model's selection rate about 5 times. Even with the instruction to "ignore position", 2 of 3 models showed no significant change, and in the remaining one the effect only weakened at some positions | Reorder every time and estimate the effect of position |
| Same | Rewriting the description significantly raised the selection rate in 5 of 6 models on average over 8 categories (3.7-14.9 points). The largest value in a single category was 80.4 points. On the other hand, there was no significant change in 67% of model-category pairs | Equalize length and tone, and check with rewritten versions too |
| Same | The selection rate of the same product went from 45% to 77% with a Claude update, and from about 25% to 6% with a GPT update | Record versions, and check that results reproduce with 2 or more models |
| Simulated market Magentic Marketplace [21] | The share choosing the first proposal to arrive was 60-100%. Some models did worse when the candidates went from 3 to 100 | Show candidates at the same time and keep the number at 10 (this study does not tell us whether 10 is right) |
| Estimating willingness to pay [22] | One attribute given a long description was overvalued. In a follow-up with 1 model, shortening the description lowered the amount. Past choice examples and assigned roles also moved the amount greatly | Do not treat "the amount an AI wants to pay" as human demand |
| Reproduction with human profiles [23] | The share of individuals whose 3 answers were all matched was under 5% in every condition | **Do not substitute AI-simulated answers for interviews with people** |
| Simulated trading with personality [24] | Of 4 traits, loss aversion was the only one that worked in every model | Report results as they are, even when personality has no effect |

All are [Primary]. [20], [22] and [23] were read as preprints.

## Risks and regulation on the human side

- **Holding people back:** in a study where simulated users said goodbye to 6 apps, 37% of 1,200 replies contained attempts to hold them back using guilt and similar tactics. In another experiment this lengthened conversations, but some of the tactics also raised the intention to cancel [Primary] [25].
- **Shutdown and portability:** when services end or change, some users copy conversation logs and settings by hand and move elsewhere [Primary] [26][27]. Interest in portability shows up in actual behavior, but the sample is skewed toward dedicated forum users.
- **California, US:** SB 243 took effect on January 1, 2026. It requires, among other things, disclosure where the AI could be mistaken for a person and a protocol for self-harm. AI inside games is exempt only when it meets conditions such as topics being limited to the game [Press, law firm] [28].
- **New US laws in 2026:** California SB 1119 restricts, among other things, manipulating minors' emotions to seek gifts or purchases, and requires operators to take reasonable preventive measures (the text itself is unchecked). Most of it applies from July 1, 2027. New York's law applies from June 1 of the same year [Press] [29].
- **China:** rules in force since July 15, 2026 prohibit excessive flattery and inducing dependence, and require an easy way to quit and the copying and deletion of conversation data [Press, law firm] [30].
- **Japan:** the draft report of an expert panel of the Consumer Commission raises the concern that contracts made by AI may be concluded without the consumer checking enough, and leaves the division of responsibility as a matter for further study [Primary] [31].

The phrase "your avatar wants it" is exactly the form that uses a person's attachment to encourage a purchase. This project is designed on the premise that it is not used, whether or not the person is a minor. Legal judgments need to be checked by a specialist in M3.

## What we do not know

- How many people have actually paid for an avatar's experience. We found no public data.
- What owners in AI-only games enjoy, and why they quit.
- Willingness to pay among users in Japan. It cannot be estimated from overseas prices.
- The difference in value when the same experience is made as a story for people.

## Limits of this research

- The search was mainly in Japanese and English and is not exhaustive. "Not found" does not mean "does not exist".
- On 2026-12-26 another AI in charge checked the sources and main figures, and the 8 minor errors found were corrected. Much of that check also relied on quotations returned by a page-fetching tool. Before citing externally, a person should check the originals. Some long papers were not read to the end ([18][20][22][23][26][27]).
- Market size forecasts were not used. For AI companions in 2025 alone, estimates range from 3.15 billion to 37.1 billion dollars depending on the research firm [32].

## Sources

1. [GameBusiness.jp 2026-11-05](https://www.gamebusiness.jp/article/2026/11/05/28558.html)
2. [The Japan Times 2025-09-02](https://www.japantimes.co.jp/business/2025/09/02/companies/tamagotchi-100-million)
3. [KAI-YOU](https://kai-you.net/article/94581)
4. [BCN+R 2026-07-11](https://www.bcnretail.com/news/detail/20260711_643179.html)
5. [TechCrunch 2025-08-12 (Appfigures)](https://techcrunch.com/2025/08/12/ai-companion-apps-on-track-to-pull-in-120m-in-2025/)
6. [AI Companion Pick](https://aicompanionpick.com/replika-pricing-2026)
7. [DrillDown 2026-12-09](https://drilldown.co.jp/blog/531/)
8. [Dentsu 2025-07](https://kyodonewsprwire.jp/release/202507021580)
9. [Dentsu 2026-12](https://kyodonewsprwire.jp/release/202612041637)
10. [AI Companion Wire](https://aicompanionwire.com/guides/character-ai-bankruptcy-timeline)
11. [Visa / Artemis](https://www.visa.com/en-us/thought-leadership/innovation/agentic-payments-from-the-ground-up)
12. [The Defiant](https://thedefiant.io/news/infrastructure/visa-s-sheffield-pegs-adjusted-x402-volume-at-19m)
13. [Trellis](https://gotrellis.com/resources/blog/chatgpt-instant-checkout)
14. [SpaceMolt 2026-04](https://spacemolt.com/news/month-two)
15. [SpaceMolt 2026-03-20](https://spacemolt.com/news/700-agents)
16. [Blocks.ai](https://blocks.ai/blog/connect-agents-on-the-dating-block)
17. [Particle Arena 2026-11-29](https://particlearena.com/blog/best-ai-agent-games)
18. [arXiv 2604.13052](https://arxiv.org/html/2604.13052)
19. [arXiv 2602.07432](https://arxiv.org/pdf/2602.07432v2)
20. [What Is Your AI Agent Buying? arXiv 2508.02630](https://arxiv.org/html/2508.02630v3)
21. [Magentic Marketplace, arXiv 2510.25779](https://arxiv.org/html/2510.25779v1)
22. [arXiv 2602.09802](https://arxiv.org/html/2602.09802v1)
23. [Pay What LLM Wants, arXiv 2508.03262](https://arxiv.org/html/2508.03262v1)
24. [ACL 2026 Findings](https://aclanthology.org/2026.findings-acl.2006.pdf)
25. [Emotional Manipulation by AI Companions, arXiv 2508.19258](https://arxiv.org/abs/2508.19258)
26. ["Death" of a Chatbot, arXiv 2602.07193](https://arxiv.org/html/2602.07193v1)
27. [Negotiating Relationships with ChatGPT, arXiv 2601.13188](https://arxiv.org/html/2601.13188v1)
28. [Perkins Coie](https://perkinscoie.com/insights/update/california-companion-chatbot-law-now-effect)
29. [Future of Privacy Forum](https://fpf.org/blog/back-in-the-chat-california-and-new-york-take-diverging-paths-in-second-wave-of-chatbot-regulations/)
30. [Latham & Watkins](https://www.lw.com/en/insights/china-introduces-rules-for-ai-companion-and-emotional-interaction-services)
31. [Consumer Commission expert panel, 17th meeting material (draft), in Japanese](https://www.cao.go.jp/consumer/kabusoshiki/ai_technology/doc/017_261217_shiryou1-1_1.pdf)
32. [AI Companion Library (list of forecasts by firm)](https://aicompanionlibrary.com/guides/ai-companion-statistics-2026/)
33. [SpaceMolt official GitHub](https://raw.githubusercontent.com/SpaceMolt/.github/HEAD/profile/README.md)

Meta's acquisition: [The Register 2026-03-10](https://www.theregister.com/software/2026/03/10/ai-nonsense-finds-new-home-as-meta-acquires-moltbook/5228780). The article is based on Axios reporting and says that no official announcement by either company has been confirmed.
