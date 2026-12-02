# Meena's viva script: O2 and Economic interpretation

Total: about 5 minutes (about 720 words).
O2 = slides 5-8 (about 2 min 45 sec). Economic interpretation = 3 slides (about 2 min 15 sec).

---

## O2: slides 5-8

### Slide 5: Who gained when Jet Airways and Go First exited? (~30 sec)

Thank you, Sowmya. My objective, O2, asks a simple question: when an airline leaves the market, who picks up its passengers, and what does that do to concentration?

This chart shows monthly passenger shares by ownership group around two exits: Jet Airways in April 2019 and Go First in May 2023. We use DGCA monthly data on passengers, and on seat-kilometres, which measures capacity. I'll test two hypotheses, H3 and H4, and then look at Tata's consolidation.

### Slide 6: H3, who absorbed the exits? (~45 sec)

H3 says IndiGo absorbs the largest share after both exits, and more after Go First than after Jet.

We compare each group's average share in the twelve months before and after each exit. Absorption is a group's share gain divided by the exiting airline's share before it left.

On passengers, IndiGo led both times: 37.7% of Jet's share and 66% of Go First's. So it did absorb more after Go First.

But on capacity after Jet, SpiceJet led with 30.4%, just ahead of IndiGo's 28.5%. So H3 is partially supported.

### Slide 7: H4, who drove concentration? (~50 sec)

H4 asks: when concentration rose after each exit, how much of that rise came from IndiGo? It predicts more than half.

To check, we split the rise in HHI into each airline's part of it.

The answer is clear: IndiGo accounts for almost all of it. After Go First, HHI rose 690 points, and 632 of those came from IndiGo. After Jet, IndiGo's part is even bigger than the total, because Jet leaving pulls the index down while IndiGo's growth pushes it up. Capacity shows the same pattern.

Put another way: there are many airlines, but most are tiny. If every airline were the same size, how many would give the same concentration? After Jet's exit, that number fell from 4.1 to 3.5, and after Go First's, from 2.5 to 2.2. So each exit left fewer real competitors.

So H4 is supported: IndiGo drove the rise in concentration.

### Slide 8: Tata consolidation (~50 sec)

Finally, a supporting question rather than a hypothesis: how much of the rise in concentration came simply from combining the Tata airlines?

The mechanical change holds market shares fixed and just merges the owners. The observed change is what actually happened. The difference is organic: shares shifting during the year.

For the 2022 acquisition, 334 of the 373-point rise was mechanical, about 89%. For the 2024 mergers it's roughly half and half: 256 mechanical and 237 organic.

So the acquisition was almost purely an ownership effect, while the later rise also reflects airlines gaining share.

---

## Economic interpretation: 3 slides

Transition: Let me now pull these results together and ask what they mean economically.

### Economic interpretation - Who really competes? (~55 sec)

In July 2026, IndiGo carried 67% of domestic passengers and Air India Group 24%, leaving under 9% for everyone else. That's an asymmetric duopoly: two big players, one much larger, with a small competitive fringe.

Ownership matters too. When Tata bought Air India in 2022, four brands with 22% of passengers came under one owner. With no change in passengers, that alone raises HHI by 334 points. That's common control: airlines with the same owner don't compete, so we count them as one.

Before 2022, Tata only part-owned Vistara and AirAsia India. Part-ownership can also weaken competition, so we measured it, but it added only about 23 HHI points. The big jump came only when Tata took full control in 2022.

And on the busiest routes, the two leaders are much closer: the gap shrinks from 37 points nationally to about 8 to 12. So competition looks different route by route. We should count owners, not brands, and check individual routes.

### Economic interpretation - What we can say about market power (~45 sec)

In the Cournot model, higher concentration means higher price-cost margins. If demand elasticity stays at 1.5, the exits imply margins rising by 3% of the price after Jet and 4.6% after Go First. That's an illustration from the model, not measured fares.

Airport slots also act as a barrier to entry: SpiceJet expanded after Jet by taking over 74 of its slots.

And IndiGo's share gains could reflect lower costs, not just weaker rivals; without fare and cost data, we can't tell. So the market structure creates the potential for market power, but proving it needs fares and costs.

### Economic interpretation - Can new airlines survive? (~35 sec)

Of nine airlines that entered since 2015, only Vistara and Akasa held at least 1% of passengers for two straight years, and Vistara has since merged.

Regional entrants were often the only airline on their routes, yet none reached 1% nationally, and four have shut down. Aircraft leases are fixed costs, and small routes may not carry enough passengers to cover them.

Meanwhile, rivals' spare capacity fell from 9.8% to 8.2% of IndiGo's traffic, a thinner capacity buffer if IndiGo is disrupted.

With that, I'll hand over to Goutham for policy and recommendations.

---

## Delivery notes

- If running long, drop the slot example on the market-power slide. That saves about 10 seconds.
- Mechanical means at fixed shares; organic is what's left over. Neither is a causal effect, so expect questions on this.
- The closing handover assumes Goutham presents the next slide. Change the name if needed.

---

## Reference notes for questions: where the O2 numbers come from

### Data source (all O2 slides)
- **Data:** DGCA monthly scheduled domestic airline traffic, January 2015 to July 2026, via the Kubicek (2026) GitHub export (`carrier_monthly.csv`).
- **Cleaning:** Kubicek already converts DGCA's monthly workbooks into one row per airline, service type and month (3,482 rows). We keep only scheduled domestic rows with positive passengers. That drops 1,773 international or non-scheduled rows and 132 zero-passenger rows, leaving 1,577 airline-months over 138 months. April 2020 (lockdown) has no data and is left out, not set to zero. Nothing is interpolated or overwritten.
- **Used:** passengers (for passenger shares) and available seat-kilometres, i.e. seats x distance (for capacity shares).
- **Grouping:** brands are summed into ownership groups each month (e.g. Air India + Air India Express; Vistara and AirAsia India join Air India Group from January 2022).
- **Code:** `O2/run_analysis.py` in the Assignment3_Code repo. Results are in `exit_share_decomposition.csv` and `tata_consolidation.csv`.

### Exit windows (H3 and H4)
| Exit | Before | After | Left out |
|---|---|---|---|
| Jet Airways | Apr 2018 - Mar 2019 | May 2019 - Feb 2020 | Apr 2019 (exit month); post stops before COVID |
| Go First | May 2022 - Apr 2023 | Jun 2023 - May 2024 | May 2023 (exit month) |

"Mean share" = the average of the monthly shares in each window, every month weighted equally.

### H3 slide: absorption
Absorption = 100 x (group's share after - share before) / exiting airline's share before.

| Number on slide | Working |
|---|---|
| IndiGo 37.7% (Jet, passengers) | IndiGo 42.78% to 47.99%, gain 5.21. Jet's share 13.82%. 5.21 / 13.82 = 37.7% |
| SpiceJet 30.4% (Jet, capacity) | SpiceJet 10.996% to 15.172%, gain 4.176. Jet's capacity share 13.722%. 4.176 / 13.722 = 30.4% |
| IndiGo 28.5% (Jet, capacity) | IndiGo 43.116% to 47.020%, gain 3.904. 3.904 / 13.722 = 28.5% |
| IndiGo 66.0% (Go First, passengers) | IndiGo 56.56% to 61.89%, gain 5.33. Go First's share 8.08%. 5.33 / 8.08 = 66.0% |
| IndiGo 66.0% (Go First, capacity) | IndiGo 55.667% to 60.809%, gain 5.143. Go First's capacity share 7.795%. 5.143 / 7.795 = 66.0% |

### H4 slide: HHI contributions
Each group's contribution = (share after)^2 - (share before)^2. Adding every group's contribution, including the exiting airline, gives the total HHI change.

| Number on slide | Working |
|---|---|
| 473 (Jet, passengers) | 47.99^2 - 42.78^2 = 2,303.0 - 1,830.1 = about 473 |
| 444 total (Jet, passengers) | Sum of all groups. Includes Jet leaving: 0 - 13.82^2 = -191 |
| 632 (Go First, passengers) | 61.892^2 - 56.561^2 = 3,830.6 - 3,199.1 = 631.5, shown as 632 |
| 690 total (Go First, passengers) | Sum of all groups. Includes Go First leaving: 0 - 8.08^2 = -65 |
| 352 / 354 (Jet, capacity) | IndiGo 47.02^2 - 43.12^2 = 352; all groups sum to 354 |
| 599 / 653 (Go First, capacity) | IndiGo 60.81^2 - 55.67^2 = 599; all groups sum to 653 |

These use the HHI of the average shares in each window, not the average of monthly HHIs.

### H4 slide: effective equal-sized firms
**Definition:** the number of equal-sized firms that would give the same HHI as the actual market. It turns HHI into an easy count: "the market behaves as if it had N equal competitors."

> Effective firms = 10,000 / HHI

*Example:* 4 airlines with 25% each give HHI = 4 x 25^2 = 2,500, so 10,000 / 2,500 = 4 effective firms. A real market with about 8 airlines, but one at 62% and one at 27%, has an HHI of about 4,600, so it behaves like only about 2.2 equal airlines.

**Why use it:** counting airlines overstates competition, because a 0.5% airline barely competes with a 62% one. Effective firms gives the big airlines more weight.

**In our case:** effective firms = 10,000 / average monthly ownership HHI in each window.

| Exit | Before | After |
|---|---|---|
| Jet Airways | 10,000 / 2,440 = 4.1 | 10,000 / 2,870 = 3.5 |
| Go First | 10,000 / 3,940 = 2.5 | 10,000 / 4,620 = 2.2 |

### Tata consolidation slide
**Acquisition, January 2022 (ownership HHI)**
- **Mechanical +334:** December 2021 shares. Air India + Air India Express 8.46%, Vistara 7.72%, AirAsia India 6.28%. Combined: 22.46^2 - (8.46^2 + 7.72^2 + 6.28^2) = 504.5 - 170.6 = about **334**.
- **Observed +373:** average monthly ownership HHI in Jan-Dec 2022 minus Jan-Dec 2021.
- **Organic +39:** 373 - 334. **89%** = 333.7 / 373.2 (unrounded values from the output file).

**Mergers, October-November 2024 (brand HHI)**
- **Mechanical +256:** September 2024 brand shares. Air India 11.14% + Vistara 10.04%: 2 x 11.14 x 10.04 = 223.7. Air India Express 3.97% + AIX Connect 4.11%: 2 x 3.97 x 4.11 = 32.6. Total = **256**.
- **Observed +493:** average monthly brand HHI in Dec 2024-Nov 2025 minus Oct 2023-Sep 2024.
- **Organic +237:** 493 - 256. **52%** = 256 / 493.
- **Why brand HHI here:** these four brands were already one owner from 2022, so the 2024 mergers only change the brand count, not ownership.

**Shortcut if asked:** combining two shares a and b raises HHI by (a + b)^2 - a^2 - b^2 = 2ab.

---

## Reference notes for questions: new airlines

### Fixed costs (aircraft leases)
**Definition:** a fixed cost stays the same however much a firm produces. A variable cost rises with each unit produced.

**In our case:** most airlines lease (rent) their planes and pay a fixed monthly amount, whether the plane is full, half-empty or on the ground.

| Fixed costs (same however many passengers) | Variable costs (rise with each flight or passenger) |
|---|---|
| Aircraft lease | Fuel |
| Staff salaries | Airport and landing fees |
| Offices, IT systems | Meals, per-passenger charges |

*Example:* a regional airline pays Rs 1 crore a month to lease a plane.

- 20,000 passengers a month: **Rs 500 of lease per passenger**.
- 5,000 passengers a month: **Rs 2,000 of lease per passenger**.

The lease doesn't shrink when passengers are few, so each ticket must cover more of it. That's why being the only airline on a small route isn't enough: the route may not carry enough passengers to cover the fixed costs.

**Link to the slide:** regional entrants were often the only airline on their routes, yet none reached 1% of national passengers, and four shut down.

**One line if asked:**
"Aircraft leases must be paid every month regardless of how many people fly. Small routes may not carry enough passengers to spread that cost thinly, so even an airline that dominates its routes can struggle to survive."

### Opportunity cost
**Definition:** the value of the best alternative you give up when you make a choice.

**In our case:** money put into an airline could have been invested elsewhere. So an airline must earn at least what investors could get from their next-best option, not just avoid a loss.

*Example:* investors put Rs 100 crore into a regional airline.

- The airline makes an **accounting profit** of Rs 3 crore a year (3%).
- The same money in a safe alternative could earn about Rs 7 crore (7%).
- So the airline is actually **Rs 4 crore worse off** than the alternative. Economists call this a negative **economic profit**.

Accounting profit counts only money spent; economic profit also subtracts what the money could have earned elsewhere.

**Link to the slide:** Vistara grew revenue 25% in FY2024 yet still lost money, and Flybig made profits in FY2023-24 yet stopped flying in 2025. Investors can fund losses for a while, but in the long run returns must beat the opportunity cost of their capital.

**One line if asked:**
"Even a profitable airline can fail if its profit is lower than what investors could earn elsewhere. That's the opportunity cost of their money, so accounting profit alone doesn't guarantee survival."

---

## Reference notes for questions: market power

### Cournot model
**Definition:** an oligopoly model in which firms compete by choosing **quantities** (how much to produce) at the same time. Each firm assumes its rivals' output stays fixed: it picks its best output for whatever the rivals are producing, without expecting them to react. The market price is then set by total output. The fewer the firms, the lower total output and the higher the price above cost.

*Example:* IndiGo plans its Delhi-Mumbai flights treating Air India's plan (say 80 flights a week) as fixed, and asks "given 80, what's my most profitable number?" Air India does the same. (Contrast: in **Stackelberg**, one firm moves first knowing the other will react.)

**In our case:** imagine only two airlines fly Delhi-Mumbai. Each one decides **how many seats to fly**.

- If they fly lots of seats, they must cut fares to fill them.
- With only two airlines, each knows that flying fewer seats keeps fares high, so neither floods the route.
- **Fewer competitors, fewer seats, higher fares.** That's the Cournot idea: airlines compete on how much they supply, and the fare follows.

### Stackelberg model
**Definition:** an oligopoly model in which firms choose quantities **one after the other**. A **leader** commits to its output first; a **follower** sees that choice and then picks its best output in response. Because the leader knows the follower will react, it can commit to a large output and push the follower to supply less.

*Example:* IndiGo announces a big expansion first and locks it in. Air India sees this and decides that adding many more flights would only cut fares, so it expands less.

**In our case:** IndiGo's June 2023 order for 500 aircraft can be read as a Stackelberg-style commitment to future capacity. We have **not tested** whether rivals actually changed their plans in response, so this is an interpretation, not a finding.

### Price-cost margin
**Definition (Lerner index):** the gap between price and marginal cost, as a share of the price.

> Margin = (Price - Marginal cost) / Price

Marginal cost is the cost of producing one more unit. A margin of 0 means perfect competition; a higher margin means more market power.

**In our case:** how much extra the airline earns on a seat, compared with what that seat costs it.

- A ticket costs Rs 5,000. Flying one more passenger costs the airline Rs 4,000 (fuel, food, airport fees).
- The extra Rs 1,000 is 20% of the fare. **That 20% is the margin.**
- Strong competition pushes the margin towards zero; weak competition lets it grow.

### Demand elasticity
**Definition (price elasticity of demand):** the percentage change in quantity demanded for a 1% change in price.

> Elasticity = % change in quantity demanded / % change in price

Above 1 is "elastic" (buyers react strongly); below 1 is "inelastic" (buyers barely react). We use its size and ignore the minus sign.

**In our case:** how easily passengers walk away when fares go up.

- **Elastic (high number):** fares rise and many people stop flying or take the train, so airlines can't raise fares much.
- **Inelastic (low number):** people fly anyway (business trips, weddings), so airlines can charge more.
- We assume **1.5**: if fares rise 10%, about 15% fewer tickets are sold.
- **Why 1.5?** It's an illustrative assumption, not estimated from our data (we have no fares). It's in the typical range: published studies of air travel usually find elasticities from below 1 to around 2. Route-level demand is more elastic than total national demand, because passengers can switch routes, dates or transport. 1.5 sits in the middle of that range. This is general context only; the term paper doesn't cite it.

### Market power
The ability to raise prices above cost (or cut seats) without losing so many customers that it stops paying off.

### "Potential" for market power
- **What we show:** the market structure that makes market power possible: two groups carry over 90% of passengers, and HHI rose after each exit.
- **What we don't show:** that airlines actually raised fares. That needs real fare and cost data, which we don't have.
- Share gains could also come from lower costs (e.g. IndiGo's efficiency), not weaker competition.

### How we calculate the margin change without fares or costs
In the Cournot model, the average margin depends only on concentration and elasticity:

> Average margin = (HHI / 10,000) / elasticity

So we need only two inputs:

1. **HHI change:** measured from our passenger data (+444 after Jet, +690 after Go First).
2. **Elasticity:** assumed at 1.5 and held fixed. It is not estimated from data.

> Margin change = HHI change / (100 x 1.5), in % of the price

- Jet: 444 / 150 = **about 3.0%** of the price
- Go First: 690 / 150 = **about 4.6%** of the price

Because fares and costs never enter the formula, this is what the **model predicts**, not a measured fare increase. If elasticity were different, the number would change.

**One line if asked:**
"We don't observe fares or costs. In the Cournot model, the margin depends only on concentration and demand elasticity, so we plug in our measured HHI change and an assumed elasticity of 1.5. It's an illustration of what the model implies, not evidence that fares actually rose."

