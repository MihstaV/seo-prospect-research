# Link prospect research

A portfolio sample for reviewing potential publisher placements. It uses fictional sites and numbers; no client, publisher, or Ahrefs account data is included.

## From shortlist to outreach

1. Start with the audience and the page you want to pitch. Check whether the site covers the topic and whether its readers would have a reason to use that resource.
2. Record the signals you can verify: domain, candidate page, topic, audience market, authority and estimated organic traffic. Treat authority and traffic as context, not as a pass/fail rule.
3. Read several recent articles. Review editorial quality and whether previous outbound links look natural. Separate the site's audience from the location shown on its contact page.
4. Log a decision and why: **pitch**, **review**, or **skip**. For a live placement, record the published URL, link destination and follow-up date and verify the result.

## Example decisions

| Prospect (fictional) | DR | Est. organic traffic | Decision | Why |
| --- | ---: | ---: | --- | --- |
| parentfield.example | 34 | 8,400/mo | Pitch | Relevant U.S. audience and recent guides that cite original research. |
| weekendeditor.example | 52 | 18,200/mo | Review | Good editorial fit, but primary audience market is unclear. |
| anytopic.example | 68 | 32,000/mo | Skip | High metrics, but unrelated topics and a pattern of indiscriminate outbound links. |

## Tracking template

[`prospect-template.csv`](prospect-template.csv) is the sheet behind these decisions, filled with the same fictional
examples. Open it in Google Sheets or Excel and keep one row per candidate page:

| Group | Columns | Why it matters |
| --- | --- | --- |
| Site | `domain`, `candidate_page`, `topic`, `audience_market` | Pitch a page, not a domain, and know whose readers you reach. |
| Metrics | `dr`, `est_organic_traffic`, `traffic_trend_6m` | Context for the decision; a falling trend outweighs a high DR. |
| Fit (1–5) | `topical_relevance_1_5`, `audience_fit_1_5`, `editorial_quality_1_5` | The scores that actually decide pitch, review or skip. |
| Risk | `outbound_link_pattern`, `sponsored_label_policy`, `price_usd` | Spot link farms and paid-only sites before outreach. |
| Outreach | `decision`, `reason`, `contact`, `first_pitch_date`, `follow_up_date` | Every skip has a reason; every pitch has a follow-up. |
| Result | `live_url`, `link_target`, `link_attributes`, `indexed_checked_date` | A placement counts only when it is live, points where agreed and is indexed. |

The browser prototype I built for my own workflow captured research metrics in a consistent spreadsheet format. The sample above demonstrates the editorial decisions that go around it. This repository does not contain the original extension, connect to Ahrefs, or redistribute its data.

## Published Digital PR example

[Children's Outdoor Activity Barely Changed During the Hottest Weeks of Summer 2026](https://findmykids.org/blog/en/childrens-outdoor-activity) is an example of turning data into a story with a concrete angle for publishers. I worked on the story and its outreach angle; the article is credited to the Findmykids Research Team. The published article is the only source linked here. No underlying records or outreach results are shared.
