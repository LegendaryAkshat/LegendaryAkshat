<p align="center">
  <img src="assets/observatory.png" width="100%" alt="Akshat Yadav · Machine learning and backend systems · Legendary OS" />
</p>

<p align="center">
  <a href="https://legend-akshat.vercel.app/"><strong>Portfolio</strong></a> ✦
  <a href="https://github.com/LegendaryAkshat?tab=repositories"><strong>Repos</strong></a> ✦
  <a href="https://www.linkedin.com/in/legend-akshat/"><strong>LinkedIn</strong></a> ✦
  <a href="mailto:akshat143rc@gmail.com"><strong>Email</strong></a>
</p>

I’m **Akshat Yadav**, a computer science graduate based in India. I build tools in **Python**, **Rust** and **React** that help people resolve support requests, investigate software failures, trace dependencies and understand model predictions. My work in customer support shapes how I approach engineering. I start with what someone saw, reproduce it and give the team evidence they can use.

## <img src="assets/modules.svg" width="25" alt="" /> Project modules

<a href="https://legendaryakshat.github.io/ResolveIQ/">
  <img src="assets/resolveiq.svg" width="100%" alt="ResolveIQ · Investigate furniture warranty claims using photos, invoices and stock. Try 20 fictional claims across seven products." />
</a>

> **Does a cracked leg mean replacing the whole chair?** In this sample order, the front leg costs ₹650 and the chair costs ₹6,490. Run the claim, then mark the original part unavailable to see why a manager needs to review the substitute.<br/>
> [**Case study**](https://legend-akshat.vercel.app/projects/resolveiq) &nbsp;·&nbsp; [**Repository**](https://github.com/LegendaryAkshat/ResolveIQ) &nbsp;·&nbsp; [**Live investigation →**](https://legendaryakshat.github.io/ResolveIQ/)

<details>
<summary>Photo evaluation and walkthrough</summary>

- The model correctly classified [166 of 220 held-out wood photos](https://github.com/LegendaryAkshat/ResolveIQ/blob/main/docs/surface-evaluation.md), including 104 of 138 damaged surfaces. Unclear photos go to a reviewer.
- [Watch the walkthrough](https://legendaryakshat.github.io/ResolveIQ/resolveiq.mp4) or [read the sample repair report](https://legendaryakshat.github.io/ResolveIQ/repair.pdf).

</details>

<a href="https://legendaryakshat.github.io/TestSphere/">
  <img src="assets/testsphere.svg" width="100%" alt="TestSphere · Checkout diagnostics with Selenium, Pytest and Appium. All 35 platform tests passed. Three shipping checks recovered on retry and three checkout checks failed in the fault simulation." />
</a>

> **What does a passing retry hide?** In my simulated store, delivery estimates recovered from HTTP 503. Checkout returned 502 twice in Chrome, Edge and the REST API. Open a check to compare request IDs, screenshots and replays, or follow the [customer workshop](https://github.com/LegendaryAkshat/TestSphere/blob/main/docs/customer-workshop.md) to reproduce the incident.<br/>
> [**Case study**](https://legend-akshat.vercel.app/projects/testsphere) &nbsp;·&nbsp; [**Repository**](https://github.com/LegendaryAkshat/TestSphere) &nbsp;·&nbsp; [**Interactive report →**](https://legendaryakshat.github.io/TestSphere/)

[![TestSphere tests and Selenium Grid](https://github.com/LegendaryAkshat/TestSphere/actions/workflows/ci.yml/badge.svg)](https://github.com/LegendaryAkshat/TestSphere/actions/workflows/ci.yml)
[![Appium, Jenkins and Ollama](https://github.com/LegendaryAkshat/TestSphere/actions/workflows/integrations.yml/badge.svg)](https://github.com/LegendaryAkshat/TestSphere/actions/workflows/integrations.yml)

<details>
<summary><strong>See the dashboard and verification results</strong></summary>

[![TestSphere dashboard comparing twelve Chrome, Edge and REST checks](https://raw.githubusercontent.com/LegendaryAkshat/TestSphere/main/docs/dashboard.png)](https://legendaryakshat.github.io/TestSphere/)

- **35 platform tests** passed. The [healthy control](https://github.com/LegendaryAkshat/TestSphere/blob/main/example/healthy.md) passed all 12 checks on the first attempt.
- **4 mobile checks** passed on an [Android 14 emulator](https://github.com/LegendaryAkshat/TestSphere/blob/main/example/android.md). I also built a [BrowserStack Automate workflow](https://github.com/LegendaryAkshat/TestSphere/blob/main/.github/workflows/browserstack.yml). Real-device verification is pending.
- **Jenkins and GitHub Actions** publish test evidence. A local Ollama model suggests the next diagnostic check while the runner retains the original verdict.

</details>

<br/>

<a href="https://legendaryakshat.github.io/VoiceFlowAI/">
  <img src="assets/voiceflow.svg" width="100%" alt="VoiceFlow AI · Voice and chat support with specialist review. Median demo startup fell from 7.73 to 1.03 seconds. Both engines matched on 26 conversation turns and all 10 browser tests passed." />
</a>

> **Can a specialist pick up where a voice agent left off?** In the demo, choose **Warranty claim → #1038**, describe the earbud problem and confirm. Open **Operator desk** to review the transcript and approve the claim. Switch back to **Support studio** to see the decision in the same conversation.<br/>
> [**Case study**](https://legend-akshat.vercel.app/projects/voiceflow-ai) &nbsp;·&nbsp; [**Repository**](https://github.com/LegendaryAkshat/VoiceFlowAI) &nbsp;·&nbsp; [**Interactive demo →**](https://legendaryakshat.github.io/VoiceFlowAI/)

[![Verify VoiceFlow](https://github.com/LegendaryAkshat/VoiceFlowAI/actions/workflows/ci.yml/badge.svg)](https://github.com/LegendaryAkshat/VoiceFlowAI/actions/workflows/ci.yml)
[![Publish recruiter demo](https://github.com/LegendaryAkshat/VoiceFlowAI/actions/workflows/pages.yml/badge.svg)](https://github.com/LegendaryAkshat/VoiceFlowAI/actions/workflows/pages.yml)

<details>
<summary><strong>See the operator desk and verification results</strong></summary>

[![A specialist reviews a simulated earbud warranty claim with the original transcript](https://raw.githubusercontent.com/LegendaryAkshat/VoiceFlowAI/main/docs/operator.png)](https://legendaryakshat.github.io/VoiceFlowAI/)

- **87% less waiting.** I [timed the first working order lookup](https://github.com/LegendaryAkshat/VoiceFlowAI/blob/main/web/scripts/measure.mjs) in three fresh Chrome sessions per version. Starting a TypeScript worker with SQLite WebAssembly alongside the page cut median time to the tracking button from 7.73 to 1.03 seconds.
- **26 matching turns.** I compared replies, choices, sources and case outcomes against the [Python version](https://legendaryakshat.github.io/VoiceFlowAI/?engine=python) across [seven scenarios](https://github.com/LegendaryAkshat/VoiceFlowAI/blob/main/voiceflow/scenarios.json).
- **10 browser tests** passed in [GitHub Actions](https://github.com/LegendaryAkshat/VoiceFlowAI/actions/runs/49892178043), including two tabs competing for one appointment. The demo uses fictional orders and browser speech. The [server version](https://github.com/LegendaryAkshat/VoiceFlowAI#server-architecture) supports LiveKit calls.

</details>

<br/>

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

Follow each row from input to output. Dotted arrows show where I’d start debugging.

<img src="assets/architecture.svg" width="100%" alt="ResolveIQ checks stock for a replacement leg. TestSphere compares retries and traces checkout failures. VoiceFlow AI checks warranty coverage and sends a confirmed claim to a specialist. RELIQ traces two programs that depend on TAXCALC. InsureIQ covers 181 of 201 test charges. The AAPL demo ends with $998.50 after six simulated fills." />

<details>
<summary><strong>Mermaid diagram and source code</strong></summary>

```mermaid
flowchart LR
    subgraph Input["1 · Ingestion"]
        A0["Store requests"]
        AV["Voice or chat"]
        A1["COBOL + JCL"]
        A2["Medical charges"]
        A3["Quotes + news"]
    end

    subgraph Engine["2 · Analysis & modeling"]
        B0["Compare attempts"]
        BV["Check coverage and confirm"]
        B1["Build call graph"]
        B2["Fit + calibrate"]
        B3["Simulate trades"]
    end

    subgraph Verify["3 · Verification & output"]
        C0["Trace HTTP failures"]
        CV["Specialist decision"]
        C1["Trace callers"]
        C2["Check coverage"]
        C3["Reconcile fills"]
    end

    A0 --> B0 --> C0
    AV --> BV --> CV
    A1 --> B1 --> C1
    A2 --> B2 --> C2
    A3 --> B3 --> C3
    C0 -.-> B0
    CV -.-> BV
    C1 -.-> B1
    C2 -.-> B2
    C3 -.-> B3

    style Input fill:#101630,stroke:#444e7e,color:#ecebff
    style Engine fill:#101630,stroke:#444e7e,color:#ecebff
    style Verify fill:#101630,stroke:#444e7e,color:#ecebff
    linkStyle default stroke:#8693bf,stroke-width:1.5px
    classDef testsphere fill:#102950,stroke:#76caff,color:#d3eeff
    class A0,B0,C0 testsphere
    classDef voiceflow fill:#40233e,stroke:#ff96c1,color:#ffdfec
    class AV,BV,CV voiceflow
    classDef reliq fill:#10343e,stroke:#52e6d4,color:#c1fff7
    classDef insure fill:#2d2552,stroke:#b59aff,color:#eee5ff
    classDef trading fill:#412936,stroke:#ffae82,color:#ffe2cc
    class A1,B1,C1 reliq
    class A2,B2,C2 insure
    class A3,B3,C3 trading
```

- **ResolveIQ** [checks the evidence](https://github.com/LegendaryAkshat/ResolveIQ/blob/main/docs/engineering.md) against the catalog, warranty and stock before drafting a reply. Conflicting order numbers trigger specialist review.
- **TestSphere** saves [each attempt](https://github.com/LegendaryAkshat/TestSphere/blob/main/testsphere/suite.py) so the service owner can compare failed requests with successful retries.
- **VoiceFlow AI** uses [LangGraph](https://github.com/LegendaryAkshat/VoiceFlowAI/blob/main/voiceflow/agent.py) to route requests and [MCP tools](https://github.com/LegendaryAkshat/VoiceFlowAI/blob/main/voiceflow/actions.py) to check orders and submit confirmed claims for review.
- **RELIQ** uses a [reverse index](https://github.com/LegendaryAkshat/Reliq-IDE/blob/main/demo/sample.mjs) to walk from a changed program back to its callers.
- **InsureIQ** uses separate records to set the interval width and [measure coverage across groups](https://github.com/LegendaryAkshat/InsureIQ/blob/main/docs/evaluation.json).
- **AAPL** uses [expanding training windows](https://github.com/LegendaryAkshat/Agentic-AI-Trading-Bot/blob/main/compare_aapl.py) to select a model, then tests both candidates on the same unseen quotes.

</details>

## <img src="assets/tools.svg" width="25" alt="" /> Toolchain

| Area | Tools I use |
| :--- | :--- |
| <img src="assets/toolchain/terminal.svg" width="28" align="middle" alt="" /> **Languages** | <kbd>Python</kbd> <kbd>Rust</kbd> <kbd>TypeScript</kbd> <kbd>JavaScript</kbd> <kbd>SQL</kbd> <kbd>Java</kbd> <kbd>Bash</kbd> |
| <img src="assets/toolchain/chip.svg" width="28" align="middle" alt="" /> **Machine learning** | <kbd>XGBoost</kbd> <kbd>SHAP</kbd> <kbd>scikit-learn</kbd> <kbd>NumPy</kbd> <kbd>pandas</kbd> |
| <img src="assets/toolchain/window.svg" width="28" align="middle" alt="" /> **Apps and APIs** | <kbd>FastAPI</kbd> <kbd>Flask</kbd> <kbd>React</kbd> <kbd>Next.js</kbd> <kbd>Streamlit</kbd> <kbd>OpenAPI</kbd> |
| <img src="assets/toolchain/chip.svg" width="28" align="middle" alt="" /> **Agents and voice** | <kbd>LangGraph</kbd> <kbd>LangChain</kbd> <kbd>MCP</kbd> <kbd>LiveKit</kbd> |
| <img src="assets/toolchain/storage.svg" width="28" align="middle" alt="" /> **Storage** | <kbd>PostgreSQL</kbd> <kbd>pgvector</kbd> <kbd>SQLite</kbd> <kbd>MySQL</kbd> |
| <img src="assets/toolchain/window.svg" width="28" align="middle" alt="" /> **Test automation** | <kbd>Selenium</kbd> <kbd>Pytest</kbd> <kbd>Appium</kbd> <kbd>Allure</kbd> <kbd>Postman</kbd> |
| <img src="assets/toolchain/rocket.svg" width="28" align="middle" alt="" /> **Delivery** | <kbd>Docker</kbd> <kbd>Linux</kbd> <kbd>AWS</kbd> <kbd>GitHub Actions</kbd> <kbd>Jenkins</kbd> <kbd>Git</kbd> |

> **Currently exploring** how AI agents navigate dependency graphs, how to spot model drift and how to use Ollama to suggest the next troubleshooting step.

<details>
<summary><strong>GitHub activity and languages</strong></summary>

<p align="center">
  <img width="49%" alt="GitHub statistics" src="https://github-readme-stats.shion.dev/api?username=LegendaryAkshat&amp;show_icons=true&amp;hide_border=true&amp;bg_color=0b102b&amp;title_color=5bf0d9&amp;text_color=e2e5ff&amp;icon_color=b69afa" />
  <img width="49%" alt="Contribution streak" src="https://streak-stats.demolab.com/?user=LegendaryAkshat&amp;hide_border=true&amp;background=0b102b&amp;stroke=343959&amp;ring=5bf0d9&amp;fire=ffae82&amp;currStreakLabel=5bf0d9&amp;sideLabels=e2e5ff&amp;currStreakNum=fff6e9&amp;sideNums=fff6e9&amp;dates=b6bfdf" />
  <img width="58%" alt="Most used languages in public repositories" src="https://github-readme-stats.shion.dev/api/top-langs/?username=LegendaryAkshat&amp;hide_border=true&amp;bg_color=0b102b&amp;title_color=5bf0d9&amp;text_color=e2e5ff&amp;layout=compact&amp;langs_count=8" />
</p>

</details>

## <img src="assets/channel.svg" width="25" alt="" /> Open channel

<p align="center">
  <strong>Working on a tricky codebase, a flaky test or a model that’s hard to explain?</strong><br/>
  I’d love to hear what you’re building.
</p>

<p align="center">
  <a href="mailto:akshat143rc@gmail.com"><img src="assets/contact/email.svg" width="288" alt="akshat143rc@gmail.com" /></a>
  <a href="https://www.linkedin.com/in/legend-akshat/"><img src="assets/contact/linkedin.svg" width="141" alt="LinkedIn" /></a>
  <a href="https://legend-akshat.vercel.app/"><img src="assets/contact/portfolio.svg" width="141" alt="Portfolio" /></a>
</p>

<img src="assets/footer.svg" width="100%" alt="" />
