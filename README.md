# Call Center Performance Dashboard: CSAT & Productivity Analysis

A two-page Power BI report analyzing customer satisfaction (CSAT) and agent productivity for a contact center serving two lines of business: **TV** and **Mobile**. It covers May to July and lets managers drill down by line of business, team leader, supervisor, and individual agent.

## Objectives

- Track customer satisfaction and see where it is strong or weak.
- Monitor handling efficiency (average handle time, talk time, occupancy).
- Spot underperforming agents and team leaders.
- Understand how both metrics are trending month over month.

## Report Pages

### 1. CSAT Analysis

| KPI | Value |
|---|---|
| Average CSAT | 4.01 |
| 5-star responses | 64.41% |
| 1-star responses | 18.13% |
| Total CSAT responses | ~7K |

Visuals:
- Average CSAT by Line of Business (TV vs Mobile)
- Average CSAT by Team Leader
- Average CSAT by Agent Login ID
- Average CSAT by Month (trend line)

### 2. Productivity Analysis

| KPI | Value |
|---|---|
| Average handle time | 435.62 |
| Total answered calls | ~873K |
| Average talk time | ~5.65K |
| Average occupancy % | 35.32 |

Visuals:
- Average handle time by Agent Login ID
- Average handle time by Line of Business
- Average handle time by Team Leader
- Average handle time by Month (trend line)

### Slicers (both pages)
`Premesis`, `CSAT.1`, `Supervisor`

## Key Findings

- **CSAT is flat across lines of business.** TV (4.02) and Mobile (4.01) are essentially equal, so the line of business is not what drives satisfaction.
- **CSAT is declining.** The monthly trend falls from about 4.04 in May to about 3.96 in July, with the sharpest drop between June and July.
- **Handle time is rising.** Average handle time climbs steadily from about 395 in May to about 468 in July. This runs opposite to CSAT and is worth investigating as a possible cause.
- **One clear agent outlier.** A single agent sits near 1.0 average CSAT while the rest cluster around 3.8 to 4.4. This needs a review of the underlying responses, since it may be a very small sample.
- **Polarized ratings.** 64% of responses are 5-star, but 18% are 1-star, so the average hides a sizeable group of very unhappy customers.
- **Handle time varies widely by team leader**, with the highest roughly double the lowest. That points to inconsistent process or staffing across teams.
- **Occupancy is low (35.32%)**, suggesting spare agent capacity.

## Tools & Skills

- Power BI (report design, interactive slicers, KPI cards, bar/line/pie charts)
- DAX measures for averages, percentages, and counts
- Data modeling and cleaning in Power Query

## Repository Contents

```
├── README.md
├── <report-file>.pbix      # Power BI report
├── data/                   # Source dataset(s)
└── screenshots/            # Dashboard images
```

## How to Use

1. Open the `.pbix` file in Power BI Desktop.
2. Switch between the **CSAT analysis** and **Productivity analysis** pages.
3. Use the slicers to filter by premises, CSAT value, or supervisor.
4. Click any bar or point to cross-filter the other visuals.
