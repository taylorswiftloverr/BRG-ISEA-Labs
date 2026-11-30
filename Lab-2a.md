Lab 2A Total Cost of Ownership
I compared an on-premises system, AWS and Azure over three years to understand the full cost of running a small website. The worksheet shows Azure as the lowest-cost option within this scenario, although the result depends on the assumptions used.
Comparison assumptions and results
The comparison uses nominal USD, Singapore pricing assumptions and a 36-month period. The workload is a small, lightly used Ubuntu website with one cloud VM, two virtual CPUs, 4 GB RAM, 64 GB storage and 730 running hours per month. Cloud usage is modelled as on-demand. These are the recorded worksheet assumptions, not a current quotation or a measurement of my Azure bill.
I included setup, compute rental, storage and backups, electricity, network costs and administration. Administration was valued at USD 25 per hour, with two hours per month for on-premises and one hour for each cloud option. Ubuntu and Apache added no separate paid licence charge in the model. The physical PC and cloud VMs have different specifications, so this comparison does not establish equal performance.
<img width="672" height="249" alt="image" src="https://github.com/user-attachments/assets/996bf535-28ee-41f9-8f34-e50285490c9f" />
On-premises had the lowest monthly running cost but the highest upfront cost. Over three years, Azure was USD 661.66 below the on-premises total and AWS was USD 473.74 below it. This showed me why comparing only the monthly VM price would miss part of the decision.

Worksheet evidence and calculations
<img width="671" height="195" alt="image" src="https://github.com/user-attachments/assets/41a84fba-bb96-4d93-b832-ba5d41ca9476" />
Figure 1. Original worksheet showing assumptions, monthly costs, annual totals, three-year TCO and break-even estimates. It contains no ROI row. The figures are transcribed in the tables for readability.
The three-year calculation adds the upfront cost to 36 months of running costs. Checking the totals with this formula helped me separate one-off costs from recurring costs.
Three-year TCO = upfront cost + (monthly cost x 36)
On premises: 928.90 + (67.42 x 36) = 3,356.02
AWS:          75.00 + (77.98 x 36) = 2,882.28
Azure:        75.00 + (72.76 x 36) = 2,694.36

Break-even estimates when the lower on-premises monthly cost would offset its larger initial investment. It is calculated from the difference in upfront costs divided by the difference in monthly costs.
AWS:   (928.90 - 75) / (77.98 - 67.42) = 80.86 months
Azure: (928.90 - 75) / (72.76 - 67.42) = 159.91 months

Both estimates are outside the 36-month comparison. Extending a forecast that far assumes that monthly costs remain unchanged and no hardware replacement is required. I would not treat either value as a reliable long-term prediction without reviewing those assumptions.


ROI extension and reflection
The original screenshot has no ROI row. The following is a proposed cost-avoidance calculation derived from its totals; it has not been demonstrated in an updated worksheet screenshot. It treats the on-premises cost as the avoided baseline and cloud TCO as the investment. This measures modelled cost avoidance, not business profit or revenue.
Cost-avoidance ROI =
(on-premises TCO - cloud TCO) / cloud TCO x 100%

<img width="675" height="108" alt="image" src="https://github.com/user-attachments/assets/2242bf89-ada3-4e34-a0a6-40be24959dca" />
The final two rows use different denominators. Dividing savings by cloud TCO gives the ROI defined here; dividing by on-premises TCO gives the percentage saving against the baseline. I would label both clearly and capture an updated worksheet if I add these calculations.
I learned that TCO depends heavily on the workload and operating assumptions. A USD 10 change in a monthly estimate changes the three-year total by USD 360. I would therefore test different administration hours, storage needs and running times before making a recommendation.
My actual Azure VM used Malaysia West and a 30 GiB Premium_LRS disk, while this model assumes Singapore and 64 GB cloud storage. I would update the comparison to match the deployed resources before using it as a budget. Azure is my preferred option within this model, but I would also consider region availability, support and recovery needs. The exercise helped me understand that a cost recommendation needs its assumptions and limitations explained alongside the final total.
