# Hypotheses and the conditions under which we call them wrong

v0.1 (draft). Based on the [market research](M0_MARKET_RESEARCH.md). **Every threshold is a proposal, to be agreed and frozen before any data is collected.** If one is changed after seeing results, the verdict under the original value is reported as well.

"No demand" and "no difference" are valid results.

## Value to people

| | Hypothesis | How we check | We call it wrong if |
|---|---|---|---|
| **H1** | Some people with an avatar they care about already spend money beyond usage fees, or effort, on that avatar | 15 interviews. Ask about past behavior, not intentions | 2 or fewer of 15 people qualify |
| **H2** | Owners value the avatar having an experience in itself, even if they receive no report | For the same experience, have them allocate mock points among "no report", "short factual report" and "report as a story" | 2 or fewer of 15 people give 1 point or more to "no report" |
| **H3** | A report of an experience that really took place is worth more than a story made up without the experience | Disclose how each was made, then have them allocate mock points to both | People who give more to the real experience do not outnumber those who give more to the made-up story |
| **H4** | There are wants that existing games, outfits and chat apps do not satisfy | Ask what they use instead and what frustrates them | 2 or fewer of 15 people name a concrete unmet situation |
| **H5** | Being able to carry the record of experiences elsewhere affects the decision to use a service | Have them compare a portable and a non-portable version | 2 or fewer of 15 people change their choice |

Why "2 or fewer of 15": if the true share of qualifying people is 40%, the probability of wrongly stopping is about 3%. If the share is only 5%, the probability of wrongly going ahead is about 4%. If the share is 30%, we miss it with a probability of about 13%. With 15 people, **neither market size nor shares can be estimated.** The rule is used only to decide whether to go on or stop. If the participants are a biased sample, these probabilities do not hold either.

## AI behavior

| | Hypothesis | How we check | We call it wrong if |
|---|---|---|---|
| **H6** | The choice record alone identifies which avatar it is better than chance | 8 kinds of avatar. Chance is 12.5% | Accuracy in the Genome condition cannot be told from chance by a permutation test (one-sided 5%) |
| **H7** | Genome's computation shows individual differences more stably than a fixed personality text, or than passing the same information as text | Compare H6 accuracy with each of conditions B and T | The difference from either one is under 15 points. In that case **we adopt the simple method of passing text** |
| **H8** | Choices follow a mapping to personality registered in advance | Someone who has not seen the choices first makes the table mapping personality to items | The agreement rate does not exceed that obtained when avatars and mapping tables are swapped |
| **H9** | Reuse changes with the content of the experience | Randomly assign good and bad outcomes | The 95% interval of the difference in reuse rate between the two includes 0 |
| **H10** | Individual differences survive changes in order, wording and model | Vary order and descriptions, and repeat with 2 or more models | Any single change makes H6 fail |

**H7 may well be refuted.** In prior work that added a personality computation component, the central behavior was the same as with personality given in the instructions in 62 of 64 pairs ([arXiv 2611.37352](https://arxiv.org/abs/2611.37352), preprint, abstract only checked). We do not make "demand divides by personality" a premise of the business.

Even if H6 holds, it is not evidence that the avatar "feels" preference or enjoyment. It means only that the model read a personality text and produced consistent behavior.

## Business

| | Hypothesis | How we check | We call it wrong if |
|---|---|---|---|
| **H11** | The cost of providing avatar experiences is well below people's willingness to pay, conservatively estimated | For the same content and frequency as interview question 12, compare the monthly cost (computed from M1 measurements) with the discounted monthly amount | The monthly cost exceeds one third of the median discounted monthly amount. This includes a median of 0 yen |
| **H12** | People keep using it after the novelty wears off | From M2 on, a free trial of 4 weeks or more | In week 4, fewer than 20% of the starting users use it without being prompted |

Discount in H11: a meta-analysis finds that stated willingness to pay is on average about 21% higher than actual, and 28-40% higher for specialty goods ([Schmidt & Bijmolt](https://link.springer.com/article/10.1007/s11747-019-00666-6), 77 studies). Because this is an unfamiliar kind of product, we use the strictest figure, 40%, and divide the stated amount by 1.4. Even so, a stated amount is not proof of demand.

## Overall decision

- **If H2 is refuted:** we withdraw the premise of "a market that avatars consume" and reconsider the project as stories or games for people.
- **If H1 and H4 are both refuted:** we conclude there is no demand and stop. We do not go on to M2.
- **If H6 is refuted:** there is no point in letting each AI choose. We go back and compare with having the owner choose.
- **If only H7 is refuted:** we stop depending on Genome's computation and continue by passing text.
- **Considering real money (M3):** does not start until H1, H2, H4, H6 and H11 have survived and an independent check is complete.
