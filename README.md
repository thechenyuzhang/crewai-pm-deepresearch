# Two CrewAI workflows · Research and product planning

Give the same idea to two workflows and compare their deliverables. One searches for evidence. The other turns a product brief into requirements that engineers can review.

## One brief, two different decisions

Suppose the brief is “Help a reading group choose its next paper.” A useful research question is which factors actually prevent members from reading a selection. A useful product requirement is that a member can see the estimated reading time before voting.

| Workflow | Example deliverable | Review question |
|---|---|---|
| Research | A table of barriers, sources and unresolved claims | Can a reader trace every factual claim to evidence? |
| Product planning | A voting flow with acceptance criteria | Could an engineer tell when the behavior is correct? |

One illustrative acceptance check would add two papers, let one person change their vote and verify that the total still counts one voter. The example is a proposed test written for this guide.

## Implementation

[The research script](deep_research.py) takes a topic and targets `deepresearch_reports/`. [The planning script](pm.py) takes a product idea and targets `prd_reports/`. Both include microseconds in output filenames to reduce collisions between runs. Generated Markdown is ignored by Git by default. Watch the [recorded walkthrough](https://www.loom.com/share/0fbab4a7d3e446fa8b4991b0e6c784de).

For a live run, use Python 3.10 to 3.12 and install [requirements](requirements.txt) in a virtual environment. Configure local secrets using [.env.example](.env.example). Running either script can incur model or search fees.

## Local check

```sh
python3 -m py_compile deep_research.py pm.py
```

## Verification and limits

Both scripts parse locally. The report directories are placeholders. Check a future research report for traceable sources and its corresponding PRD for testable acceptance criteria.

## Reuse the output responsibly

Keep the research sources with the brief when drafting requirements. A plausible proposal can still depend on an unsupported assumption. Mark that assumption explicitly and record which interview or measurement would change the plan.

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
