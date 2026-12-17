# What belongs in a research report, and what belongs in a product brief?

A reading group wants help choosing its next paper. Someone proposes showing every paper's estimated reading time before members vote. It sounds useful. Do we know that lack of time is why members abandon papers?

I explored that gap with two small CrewAI workflows. Each script creates one agent and one task. One asks for a sourced report, the other for a product requirements document (PRD). They run independently, so a person decides which research claims are strong enough to become requirements.

[Watch the recorded walkthrough](https://www.loom.com/share/0fbab4a7d3e446fa8b4991b0e6c784de)

## Follow one idea through the two workflows

| | [Research specialist](deep_research.py) | [Product manager](pm.py) |
|---|---|---|
| Example input | Why do reading groups skip assigned papers? | Help a reading group vote on its next paper |
| Task | Search for evidence and organize findings with references | Specify users, behavior, edge cases, acceptance criteria and risks |
| Markdown destination | `deepresearch_reports/` | `prd_reports/` |
| Reviewer decision | Does the evidence support the claimed barrier? | Can an engineer test the proposed behavior? |

An example acceptance test is to add two papers, cast one vote, change that vote and check that the total still counts one voter. It tests a concrete property of voting. It tells us nothing about whether displaying reading time increases participation.

## The handoff I would keep explicit

Before adding a reading-time estimate to the PRD, attach the supporting source or label it as an assumption. A short interview could reveal that unfamiliar prerequisites matter more. That would change the proposed feature before anyone builds it.

The example above illustrates how to review the two documents. The report directories are placeholders and generated Markdown is ignored by Git. No saved output here establishes the quality of either workflow.

<details>
<summary>Check the scripts and configure an optional live run</summary>

Use Python 3.10 through 3.12. To parse the two entry points without invoking a model or search tool, run the following from the repository root.

```sh
python3 -m py_compile deep_research.py pm.py
```

Both scripts passed this syntax check. For a separate live experiment, install the [dependencies](requirements.txt) in a virtual environment and configure local credentials using [.env.example](.env.example). Each command prompts for input. Both can incur model charges, and the research workflow also uses a search service.

```sh
python3 deep_research.py
python3 pm.py
```

Both scripts include microseconds in output filenames. Keep the brief, version of the task instructions and resulting file together when comparing runs.

</details>

[Chenyu Zhang](https://www.chenyuzhang.com/) · [More projects](https://www.chenyuzhang.com/#home)
