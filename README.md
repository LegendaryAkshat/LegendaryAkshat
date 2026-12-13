<p align="center">
  <img src="assets/observatory.png" width="100%" alt="Akshat Yadav · Machine learning and backend systems · Legendary OS" />
</p>

<p align="center">
  <a href="https://legend-akshat.vercel.app/"><strong>Portfolio</strong></a> ✦
  <a href="https://github.com/LegendaryAkshat?tab=repositories"><strong>Repos</strong></a> ✦
  <a href="https://www.linkedin.com/in/legend-akshat/"><strong>LinkedIn</strong></a> ✦
  <a href="mailto:akshat143rc@gmail.com"><strong>Email</strong></a>
</p>

I’m **Akshat**, a computer science graduate based in India. I build tools in **Python** and **Rust** that let you trace a result back to the code, data, or model behind it.

## <img src="assets/modules.svg" width="25" alt="" /> Project modules

<a href="https://github.com/LegendaryAkshat/Reliq-IDE">
  <img src="assets/reliq.svg" width="100%" alt="RELIQ IDE · COBOL and JCL dependency explorer. The payroll sample has 5 programs, 2 callers affected by TAXCALC and 2 unresolved calls." />
</a>

> **What depends on `TAXCALC`?** Select it in the payroll demo. `NETPAY` calls it directly, and `PAYRUN` calls `NETPAY`. RELIQ takes you to each call site and flags the missing `TAXTABLE` source.<br/>
> [**Repository**](https://github.com/LegendaryAkshat/Reliq-IDE) &nbsp;·&nbsp; [**Interactive demo →**](https://legendaryakshat.github.io/Reliq-IDE/)

<br/>

<a href="https://github.com/LegendaryAkshat/InsureIQ">
  <img src="assets/insure.svg" width="100%" alt="InsureIQ · Explainable medical cost estimates. On 201 held-out records, interval coverage was 90.05% and mean absolute error was $2,629.69." />
</a>

> **How much does age change an estimate?** Compare two profiles that differ only in age. In [held-out testing](https://github.com/LegendaryAkshat/InsureIQ/blob/main/docs/results.md), the model’s prediction intervals contained **181 of 201** actual medical charges.<br/>
> [**Repository**](https://github.com/LegendaryAkshat/InsureIQ) &nbsp;·&nbsp; [**Interactive demo →**](https://legendaryakshat.github.io/InsureIQ-Demo/compare/)

<br/>

<a href="https://github.com/LegendaryAkshat/Agentic-AI-Trading-Bot">
  <img src="assets/trading.svg" width="100%" alt="AAPL Paper Trading Bot · On 62 held-out observations, signal accuracy rose from 30.6% to 41.9%. The candidate returned +0.407% in simulation after costs." />
</a>

> **What do six fills cost?** Raise the cost per fill from 0 to 10 basis points in the synthetic replay. Ending equity drops from `$1,000` to `$998.50`. The separate [model comparison](https://github.com/LegendaryAkshat/Agentic-AI-Trading-Bot#compare-an-aapl-challenger) also uses simulated trades.<br/>
> [**Repository**](https://github.com/LegendaryAkshat/Agentic-AI-Trading-Bot) &nbsp;·&nbsp; [**Interactive demo →**](https://legendaryakshat.github.io/Agentic-AI-Trading-Bot/#cost)

## <img src="assets/lab.svg" width="25" alt="" /> Architecture lab

Follow each row from input to output. The dotted arrows show where I’d look first if a check failed.

```mermaid
flowchart LR
    subgraph Input["1 · Ingestion"]
        A1["COBOL + JCL"]
        A2["Medical charges"]
        A3["Quotes + news"]
    end

    subgraph Engine["2 · Analysis & modeling"]
        B1["Build call graph"]
        B2["Fit + calibrate"]
        B3["Simulate trades"]
    end

    subgraph Verify["3 · Verification & output"]
        C1["Trace callers"]
        C2["Check coverage"]
        C3["Reconcile fills"]
    end

    A1 --> B1 --> C1
    A2 --> B2 --> C2
    A3 --> B3 --> C3
    C1 -.-> B1
    C2 -.-> B2
    C3 -.-> B3

    style Input fill:#101630,stroke:#444e7e,color:#ecebff
    style Engine fill:#101630,stroke:#444e7e,color:#ecebff
    style Verify fill:#101630,stroke:#444e7e,color:#ecebff
    linkStyle default stroke:#8693bf,stroke-width:1.5px
    classDef reliq fill:#10343e,stroke:#52e6d4,color:#c1fff7
    classDef insure fill:#2d2552,stroke:#b59aff,color:#eee5ff
    classDef trading fill:#412936,stroke:#ffae82,color:#ffe2cc
    class A1,B1,C1 reliq
    class A2,B2,C2 insure
    class A3,B3,C3 trading
```

<details>
<summary><strong>Follow the checks into the code</strong></summary>

- **RELIQ** builds a reverse index so it can walk from a changed program back to its callers. [Explore the payroll sample and traversal](https://github.com/LegendaryAkshat/Reliq-IDE/blob/main/demo/sample.mjs).
- **InsureIQ** uses separate records to set the interval width and to measure coverage. [Inspect the evaluation by subgroup](https://github.com/LegendaryAkshat/InsureIQ/blob/main/docs/evaluation.json).
- **AAPL** trains on expanding windows, then compares both models on the same unseen quotes. [Read the comparison script](https://github.com/LegendaryAkshat/Agentic-AI-Trading-Bot/blob/main/compare_aapl.py).

</details>

## <img src="assets/tools.svg" width="25" alt="" /> Toolchain

| Area | Tools I use |
| :--- | :--- |
| Languages | Python · Rust · TypeScript · JavaScript · SQL · Java · Bash |
| Machine learning | XGBoost · SHAP · scikit-learn · NumPy · pandas |
| Apps and APIs | FastAPI · Flask · React · Next.js · Streamlit · OpenAPI |
| Storage | PostgreSQL · SQLite · MySQL |
| Delivery | Docker · Linux · AWS · GitHub Actions · Git · Postman |

**Currently exploring** how to give AI agents useful context from dependency graphs and how to catch model drift after deployment.

<details>
<summary><strong>GitHub activity and languages</strong></summary>

<p align="center">
  <img width="49%" alt="GitHub statistics" src="https://github-readme-stats.shion.dev/api?username=LegendaryAkshat&amp;show_icons=true&amp;hide_border=true&amp;bg_color=0b102b&amp;title_color=5bf0d9&amp;text_color=e2e5ff&amp;icon_color=b69afa" />
  <img width="49%" alt="Contribution streak" src="https://streak-stats.demolab.com/?user=LegendaryAkshat&amp;hide_border=true&amp;background=0b102b&amp;stroke=343959&amp;ring=5bf0d9&amp;fire=ffae82&amp;currStreakLabel=5bf0d9&amp;sideLabels=e2e5ff&amp;currStreakNum=fff6e9&amp;sideNums=fff6e9&amp;dates=b6bfdf" />
  <img width="58%" alt="Most used languages in public repositories" src="https://github-readme-stats.shion.dev/api/top-langs/?username=LegendaryAkshat&amp;hide_border=true&amp;bg_color=0b102b&amp;title_color=5bf0d9&amp;text_color=e2e5ff&amp;layout=compact&amp;langs_count=8" />
</p>

</details>

## <img src="assets/channel.svg" width="25" alt="" /> Open channel

Working on a codebase that’s hard to navigate or a model that’s hard to explain? I’d love to hear what you’re building.

[**akshat143rc@gmail.com**](mailto:akshat143rc@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/legend-akshat/) &nbsp;·&nbsp; [Portfolio](https://legend-akshat.vercel.app/)

<img src="assets/footer.svg" width="100%" alt="" />
