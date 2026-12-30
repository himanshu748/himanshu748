# Himanshu Kumar

I build open-source tools for **testing and debugging AI agents**. They help developers review what an agent remembers, test its responses, and trace failures.

[Portfolio](https://himanshu748.com) · [Case studies](https://himanshu748.com/builds/) · [DevRel portfolio](https://himanshu748.online/) · [Resume](./resume/Himanshu_Kumar_DevRel_Resume.pdf) · [Email](mailto:jhahimanshu653@gmail.com)

**[Sponsor my work on GitHub](https://github.com/sponsors/himanshu748)** to help cover test runs and hosting for public demos.

## Start with [Memory-PR](https://github.com/himanshu748/memory-pr)

Git can merge two changes cleanly and still drop a link between facts in an agent’s memory. Memory-PR checks the graph before you merge and shows which rule failed.

[Try the browser walkthrough](https://memory-pr.vercel.app/#walkthrough) without an API key, or install [`mempr` from PyPI](https://pypi.org/project/mempr/) with `pip install mempr` and run `mempr demo`.

[Review your first change](https://github.com/himanshu748/memory-pr/blob/main/docs/first-review.md) · [Contribute to Memory-PR](https://github.com/himanshu748/memory-pr/blob/main/CONTRIBUTING.md)

## More tools I’m building

These projects are early in development. I welcome bug reports with steps to reproduce them.

- **[ContextFirewall](https://github.com/himanshu748/ContextFirewall)** flags stale facts, contradictions, and missing evidence when an agent recalls a memory. [Case study](https://himanshu748.com/builds/contextfirewall/) · [Contribute](https://github.com/himanshu748/ContextFirewall/blob/main/CONTRIBUTING.md)
- **[AgentBench](https://github.com/himanshu748/agentbench)** tests prompt behavior. [Try the local mock mode](https://github.com/himanshu748/agentbench#quickstart) with canned responses before connecting a model.
- **[DevSwarm](https://github.com/himanshu748/devswarm)** uses OpenTelemetry to trace how agents plan, build, and review an app. [Run contributor checks](https://github.com/himanshu748/devswarm/blob/main/CONTRIBUTING.md) without model credits.
- **[Graft](https://github.com/himanshu748/graft-webmcp)** turns semantic HTML into proposed WebMCP tools. Review the source elements before exporting an adapter. [Workbench](https://graft-webmcp.vercel.app) · [Case study](https://himanshu748.com/builds/graft/)
- **[OmniDev](https://github.com/himanshu748/omnidev)** searches local files and screenshots on macOS and cites the sources in its answers. [Architecture](https://github.com/himanshu748/omnidev/blob/main/docs/ARCHITECTURE.md) · [Case study](https://himanshu748.com/builds/omnidev/)

## Upstream contributions

- **[Kestra](https://kestra.io/community/league/himanshu748)** has merged more than 60 of my PRs across code, tests, and documentation. One [improves error messages for invalid flows](https://github.com/kestra-io/kestra/pull/21450).
- **[AssemblyAI](https://github.com/search?q=org%3AAssemblyAI+author%3Ahimanshu748+is%3Apr+is%3Amerged+merged%3A%3C%3D2026-12-29&type=pullrequests)** merged 20 of my PRs as of December 2026. I fixed [keyboard benchmark scoring in Blurt](https://github.com/AssemblyAI/blurt/pull/945) and [audio offset validation in the MCP server](https://github.com/AssemblyAI/assemblyai-mcp/pull/261).
- **[Tinker Cloud](https://github.com/GMISWE/tinker-cloud/pulls?q=is%3Apr+is%3Amerged+author%3Ahimanshu748+merged%3A2026-12-01..2026-12-31)** merged nine of my PRs in December 2026, including a [fix for checkpoint size reporting](https://github.com/GMISWE/tinker-cloud/pull/440). I also published [`gmi-haystack`](https://github.com/himanshu748/gmi-haystack) to use GMI Cloud models in Haystack pipelines.

## Engineering notes

- [How my agent repeated a failure it had already recorded](https://dev.to/himanshu_748/embodiweave-my-agent-read-its-own-failure-and-repeated-it-so-i-made-the-graph-enforce-it-4cd9)
- [Why a support agent trusted a fake phone number](https://dev.to/himanshu_748/tooltrap-tool-results-are-data-wasnt-enough-25oh)
- [Debugging a smolagents retry regression](https://dev.to/himanshu_748/the-smolagents-bug-that-made-my-agent-retry-the-same-valid-code-three-times-2aka)
- [What OpenTelemetry revealed about a swarm of agents](https://dev.to/himanshu_748/we-instrumented-an-ai-agent-swarm-with-signoz-and-its-own-telemetry-told-us-we-were-wrong-about-3fip) · [Source](https://github.com/himanshu748/otel-swarm)
- [How VOX turns a voice request into a plan for human review](https://himanshu748.com/builds/vox/) · [Demo code with simulated sends](https://github.com/himanshu748/vox-zero-touch-os)

[More writing on DEV](https://dev.to/himanshu_748) · [All original repositories](https://github.com/himanshu748?tab=repositories&type=source)

## Recognition

- [Flatpack](https://github.com/himanshu748/flatpack) turns instructional videos into illustrated manuals. It placed **second in the Agent Builder track** at the [Livepeer Agent Hackathon 2026](https://atumera.com/hackathon).
- Team **himanshu748** received an [AMD DevMaster 2026 Excellent Award](https://www.amd.com/en/developer/resources/technical-articles/2026/lessons-from-the-amd-devmaster-hackathon.html).

## Work together

I’m open to engineering, integration, and technical writing contracts. [Email me](mailto:jhahimanshu653@gmail.com) · [LinkedIn](https://www.linkedin.com/in/himanshu748/) · [X](https://x.com/jhahimanshu653)

Thanks to [Cap](https://github.com/CapSoftware), my first GitHub sponsor.
