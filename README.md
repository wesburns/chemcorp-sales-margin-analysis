# ChemCorp Sales and Margin Analysis (Tableau)

**Tools:** Tableau Public
**Story:** [View the Tableau story](https://public.tableau.com/app/profile/wes.burns/viz/ChemCorpDashboard1/Story1)

<img width="1090" height="473" alt="ChemCorp Dashboard " src="https://github.com/user-attachments/assets/5ee2b8c3-cb7b-473e-ae75-0854373aaa79" />


## Business question
ChemCorp lost five long-time customers, about 10% of sales. How does it protect market share: where should it grow, where should it cut, and where is the risk?

**Audience:** Chief Sales Officer and the board (executive-style story: answer first, evidence after)

## Data
- 45,516 sales transactions for calendar 2015
- 6 customer industries, 11 chemicals, 544 customers
- Market size by industry (number of businesses) for penetration analysis

## Key findings
- **Machinery and Biotechnology have the best margins** (66.1% and 64.8%). ChemCorp reaches only 0.6% of the 15,575 Machinery businesses in its market.
- **Paper and Packaging is 51% of revenue at the lowest margin** (55.9%, against a 59.1% company average). Each margin point there is worth about $214,000 a year.
- **The biggest product depends on that one industry.** Chemical K brings in $9.69M (23% of revenue), and 99.8% of it goes to Paper and Packaging.
- **Chemical A is the clearest phase-down candidate.** It averages a 1.6% margin per sale, 41% of its sales lose money, and it is only 2% of revenue.
- **Loss-making sales matter more than loss-making customers.** Only 4 of 544 customers lose money ($9K), but 1,254 individual sales lose $201K. Removing those sales would lift margin from 59.1% to 60.5%.

## Approach
Broke the question into four parts (where revenue comes from, where it is profitable, where to grow and where money is lost), then built one Tableau dashboard per branch and led the story with the answer.

<img width="1500" height="1125" alt="ChemCorp-Issue-Tree" src="https://github.com/user-attachments/assets/2a035db9-0e60-48be-bde4-ff875b1443e2" />


## Recommendations
1. **Grow** Machinery and Biotechnology
2. **Fix** Paper and Packaging costs and pricing
3. **Phase down** Chemical A through repricing, not an overnight exit
4. **Pilot** Medical Equipment before investing (thin customer base of 69)

## Limits
One year of data, so swings are described as what happened in 2015, not as seasonality. 7 transactions have no state in the source file.

---
Part of the Springboard Data Analytics Career Track.
