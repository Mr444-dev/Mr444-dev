<a href="https://portfolio.michaelrusinek.workers.dev/demos/blackbox/session.html">
  <picture>
    <source media="(max-width: 700px)" srcset="docs/assets/stock-mobile.svg">
    <img width="100%" src="docs/assets/stock-trace.svg" alt="Blackbox inventory trace. Reserve three of twelve units. Retrying the same request leaves nine.">
  </picture>
</a>

# Michael (Michał) Rusinek

**Backend Engineer · C# / .NET 10 · PostgreSQL · Kafka**<br>
I build .NET services and test what happens when requests repeat or messages arrive late.<br>
MSc student in IT in Business · Wrocław University of Economics and Business

[**Review my work in 3 minutes ↓**](#what-happens-when-you-retry-an-order) · [Portfolio](https://portfolio.michaelrusinek.workers.dev/) · [Software CV](https://portfolio.michaelrusinek.workers.dev/cv/M_Rusinek_Software_Engineer.pdf) · [LinkedIn](https://www.linkedin.com/in/michaelrusinek/) · [Email](mailto:michael.rusinek.contact@gmail.com)

## What happens when you retry an order?

1. **[Try the live stock desk](https://portfolio.michaelrusinek.workers.dev/demos/blackbox/session.html)** · Start a session, reserve three units and select **Retry last write**. The log still shows one reservation.
2. **[Inspect two PostgreSQL snapshots](https://github.com/Mr444-dev/blackbox/tree/main/docs/measurements/50003990020)** · Why were 61 receipts visible when only 60 events were marked as published?
3. **[Read my merged CAP change](https://github.com/dotnetcore/CAP/pull/1823/files)** · See how cleanup workers skip rows locked by another transaction.

The stock desk runs in a private 15 minute session on Cloudflare Durable Objects. The delivery trace comes from a separate Docker Compose run of [Blackbox](https://github.com/Mr444-dev/blackbox) with .NET, PostgreSQL, Kafka and synthetic orders.

**Measure. Then claim.** In [CI run 50003990020](https://github.com/Mr444-dev/blackbox/actions/runs/50003990020), the second snapshot matched **85 of 85** events to receipts about ten seconds later. A consumer can commit a receipt before the publisher records its acknowledgement. The counts alone cannot prove the order of those commits.

[Engineering status](https://github.com/Mr444-dev/blackbox/blob/main/ENGINEERING_STATUS.md) · [Replay the delivery](https://portfolio.michaelrusinek.workers.dev/demos/blackbox/) · [Architecture](https://portfolio.michaelrusinek.workers.dev/work/blackbox/)

## Merged open source contributions

| Project | My change |
| :--- | :--- |
| [Wolverine #5343](https://github.com/JasperFx/wolverine/pull/5343) | Made the Kafka replay group ID configurable. |
| [CAP #1823](https://github.com/dotnetcore/CAP/pull/1823) | Updated PostgreSQL cleanup to skip rows locked by other collectors. |
| DuckDB.NET [#386](https://github.com/Giorgi/DuckDB.NET/pull/386) · [#387](https://github.com/Giorgi/DuckDB.NET/pull/387) · [Docs #9](https://github.com/Giorgi/DuckDB.NET-Docs/pull/9) | Implemented reads and writes for `TIME_NS` and documented the type mappings. |
| [Aspire Community Toolkit #2371](https://github.com/CommunityToolkit/Aspire/pull/2371) | Fixed Redis DbGate connection URLs and certificate trust handling. |
| [Roslynator #1864](https://github.com/dotnet/roslynator/pull/1864) | Fixed analyzer RCS1013 for member references and parameter types in XML documentation. |
| [Arch #322](https://github.com/genaray/Arch/pull/322) | Fixed a component registration race and added a regression case with 32 concurrent callers. |
| [Stride #3801](https://github.com/stride3d/stride/pull/3801) | Removed an event subscription when an instance leaves its processor. |

[All my merged PRs outside my own repositories](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3AMr444-dev+-user%3AMr444-dev)

## Data and distributed systems

**[ProcureScope](https://github.com/Mr444-dev/ProcureScope)** · Python, PostgreSQL, dbt, Airflow<br>
Which procurement deadlines disappear when a query ignores individual lots? [Watch 30 seconds](https://portfolio.michaelrusinek.workers.dev/media/procurescope.mp4) · [Explore TED notices](https://portfolio.michaelrusinek.workers.dev/demos/procurescope/) or [run the SQL analysis](https://github.com/Mr444-dev/ProcureScope/blob/main/databricks/TED_deadline_review.ipynb).

**[OmniTwin](https://github.com/Mr444-dev/OmniTwin)** · .NET 10, WebSockets, Unity<br>
[Watch 30 seconds](https://portfolio.michaelrusinek.workers.dev/media/omnitwin.mp4) · [Compare queue policies](https://portfolio.michaelrusinek.workers.dev/demos/omnitwin/) for five simulated agents. Submitted as Omni at the [Meta Global AI Developer Hackathon](https://cerebralvalley.ai/e/meta-ai-developer-hackathon/hackathon/gallery/4371). [Hackathon presentation](https://www.youtube.com/watch?v=Hw48FCp-BRM).

## More to explore

<details>
<summary><strong>C++20, graphics and games</strong> · Three pinned projects and a shipped Android game</summary>

| Source | Demo | Implementation |
| :--- | :--- | :--- |
| [Arcglass Engine](https://github.com/Mr444-dev/ArcglassEngine) | [Compose a scene](https://portfolio.michaelrusinek.workers.dev/demos/arcglass-engine/) | [C++20 · Direct3D 12 · Scene files](https://portfolio.michaelrusinek.workers.dev/work/arcglass-engine/) |
| [QuantumBody](https://github.com/Mr444-dev/QuantumBody) | [Explore the replay](https://portfolio.michaelrusinek.workers.dev/demos/quantumbody/) | [C++20 · Rigid bodies · Canvas](https://portfolio.michaelrusinek.workers.dev/work/quantumbody/) |
| [Blackhole](https://github.com/Mr444-dev/unity-blackhole-compute-sim) | [Watch the 3D Kerr capture](https://portfolio.michaelrusinek.workers.dev/demos/blackhole-simulation/#volume) | [Unity compute shaders and numerical limits](https://github.com/Mr444-dev/unity-blackhole-compute-sim/tree/main/volume) |
| [PathDrawer](https://github.com/Mr444-dev/unity-trajectory-pathdrawer) | [Draw a path](https://portfolio.michaelrusinek.workers.dev/demos/pathdrawer/) | [Unity 6 · C# · Geometry](https://portfolio.michaelrusinek.workers.dev/work/pathdrawer/) |

I co-designed and programmed [Humanity’s Last Stand](https://portfolio.michaelrusinek.workers.dev/work/humanitys-last-stand/) with one teammate. Google Play shows a rounded **1K+ downloads** badge for the game.

[Game and systems CV](https://portfolio.michaelrusinek.workers.dev/cv/M_Rusinek_Game_Systems.pdf) · [itch.io](https://mr444-dev.itch.io/) · [YouTube](https://www.youtube.com/@MichaelRusinek)

</details>

<details>
<summary><strong>Hackathons and game jams</strong> · CloakDesk, CORE SHIFT and more</summary>

* [CloakDesk](https://portfolio.michaelrusinek.workers.dev/work/cloakdesk/) · BuildHybridAI 2026. A local review step for incident logs. Editing the approved text requires a fresh decision. [Entry](https://devpost.com/software/cloakdesk) · [Video](https://www.youtube.com/watch?v=ohsPrLC9mJg)
* [CORE SHIFT](https://itch.io/jam/game-off-2026/rate/5495956) · GitHub Game Off 2026. [Source](https://github.com/Mr444-dev/CORE-SHIFT---gameoff-github)

**FORGE OF SEVEN** is another browser-playable jam prototype; I supplied its original concept and creative direction. Its [itch.io page](https://mr444-dev.itch.io/forge-of-seven) discloses AI assistance with the title, code, UI, writing and images, plus ElevenLabs-generated voices and audio.

[Event history](https://portfolio.michaelrusinek.workers.dev/hackathons/) · [Devpost](https://devpost.com/Mr444-dev)

</details>

<details>
<summary><strong>Data notebooks, machine learning and other profiles</strong></summary>

[Blackbox on Kaggle](https://www.kaggle.com/code/michaelrusinek/blackbox-why-kafka-receipts-went-from-34-to-85) covers a separate delivery run. [Delivery Inspector](https://huggingface.co/spaces/Mr444dev/blackbox-delivery-inspector) replays synthetic events.

- **Playground Series S6E12: Predicting Employee Attrition** · public submission ROC-AUC **0.83624**. Five-fold stratified validation compared regularized logistic regression (mean ROC-AUC 0.83103) with shallow boosted trees (0.83513). [Competition](https://www.kaggle.com/competitions/playground-series-s6e12) · [Kaggle profile](https://www.kaggle.com/michaelrusinek). [Read the public comparison](https://www.kaggle.com/writeups/michaelrusinek/do-shallow-trees-beat-a-linear-model-on-synthetic).

[Retention Signals Lab](https://huggingface.co/spaces/Mr444dev/retention-signals-lab) lets you change a synthetic cohort and inspect classification errors.

[Hugging Face](https://huggingface.co/Mr444dev) · [Tableau](https://public.tableau.com/app/profile/michael.rusinek/vizzes) · [Maven](https://mavenshowcase.com/profile/d8119340-d0c1-702c-d13f-ab6959d273e3) · [Streamlit](https://share.streamlit.io/user/mr444-dev) · [X](https://x.com/mrusinek_dev)

</details>

I collaborate on GitHub and mirror selected projects to [GitLab](https://gitlab.com/Mr444-dev) for a second CI pipeline.

**Contact** · [michael.rusinek.contact@gmail.com](mailto:michael.rusinek.contact@gmail.com) · [LinkedIn](https://www.linkedin.com/in/michaelrusinek/)
