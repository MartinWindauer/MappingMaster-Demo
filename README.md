# MappingMaster

**A portfolio case study in cold-room temperature mapping, data quality and traceable reporting.**

MappingMaster aligns readings from multiple temperature loggers and preserves their original timestamps. It evaluates temperature distribution, recovery after door closure and holdover during a power outage, then prepares a Word draft for human review.

[Watch the 65-second demo (MP4)](media/mappingmaster-demo.mp4) · [Interactive walkthrough (HTML)](walkthrough.html) · [See the architecture](#architecture)

Open `walkthrough.html` in a browser with the accompanying `media` folder to step through the three screenshots.

## What the demo shows

| Synthetic study | Result | Supporting evidence |
|---|---|---|
| Reference | All three checks pass | Readings return to 2–8 °C after **190 s**. Stability is confirmed after **550 s**. |
| Missing reading | Recovery is **not assessable** | Logger B is missing from group **134**. Distribution and holdover still pass. |

![Recovery is marked as not assessable and the missing Logger B reading is flagged](media/data-gap.png)

[Reference dashboard](media/reference.png) · [Measurement group 134](media/measurement-group.png) · [Word report excerpt](media/report-excerpt.png)

## Architecture

![Data flow from logger import through alignment and evaluation to an unsigned Word draft](media/architecture.png)

I built the local workflow from logger import to report export, including timestamp alignment, deterministic evaluation and a versioned procedure record tied to each run. Human review covers ambiguous assignments and final approval.

## Data science evidence

In a separate experiment, a logistic regression baseline classified recovery failures on **80 synthetic studies from 40 held-out simulator families**. It detected **41 of 42** failures and generated **3** false alarms among **38** passing studies. The experiment measures performance within that simulator and would need independent real-world validation. The qualification workflow uses deterministic rules.

All studies shown use synthetic data. RIXA Pharma GmbH is a fictional company. A live walkthrough is available on request.
