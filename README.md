# Two CrewAI workflows • Research and product planning

Give the same idea to two workflows and compare their deliverables. One searches for evidence. The other turns a product brief into requirements that engineers can review.

## How it works

[The research script](deep_research.py) takes a topic and targets `deepresearch_reports/`. [The planning script](pm.py) takes a product idea and targets `prd_reports/`. Both include microseconds in output filenames to reduce collisions between runs. Generated Markdown is ignored by Git by default. Watch the [recorded walkthrough](https://www.loom.com/share/0fbab4a7d3e446fa8b4991b0e6c784de).

For a live run, use Python 3.10 to 3.12 and install [requirements](requirements.txt) in a virtual environment. Configure local secrets using [.env.example](.env.example). Running either script can incur model or search fees.

## Offline check

```sh
python3 -m py_compile deep_research.py pm.py
```

## Results and limits

Both scripts parse locally. The report directories are placeholders. Check a future research report for traceable sources and its corresponding PRD for testable acceptance criteria.
