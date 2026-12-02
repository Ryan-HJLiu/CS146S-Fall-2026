# Fall 2026 — CS146S: The Modern Software Developer

来源：https://themodernsoftware.dev/
更新日期：2026-12-02（Asia/Shanghai）

课程官网的 Fall 2026 Course Schedule 快照。每个资源均保留原始链接和 .url 快捷方式。网页快照的部分内容仍需联网。

## Week 1: The Internals of Coding Agents
共 10 周、58 个资源条目；45 个条目保存了本地文件，共 69 个文件；13 个条目仅保留链接或目录快照。


### Topics

- What an LLM actually is, and what the agent loop looks like under the hood
- The core tool set (read, write, edit, bash) and how tasks flow through it
- How production coding agents structure their system prompts and tool definitions

**Tue 9/22: Course intro + build Claude Code in 200 lines**

**Thu 9/24: How state-of-the-art coding agents are designed: deep dive into the system prompts that define the agent**

- reading — [Building a Coding Agent](https://youtube.com/watch?v=s7ZzkdvCMDY) — 仅链接；视频/动态社交页面，未提供直接下载文件
- reading — [Lessons from Building Claude Code](https://x.com/trq212/status/2027463795355095314?s=20) — 仅链接；视频/动态社交页面，未提供直接下载文件
- reading — [Dive into Claude Code](https://arxiv.org/pdf/2604.14228) — 已下载 · [本地 pdf](Week%2001/reading%20Dive%20into%20Claude%20Code.pdf)
- Tue 9/22: — [Slides](https://docs.google.com/presentation/d/1uztIhjHAG6O_9QOD1N_3wdhwhABml1fANXEN2dGwdbg/edit?usp=drive_link)（官网标记 gated） — 已下载 · [本地 pdf](Week%2001/Tue%209_22_%20Slides.pdf)；PDF 已保存；PPTX 导出连接超时，原始链接已保留。
- Tue 9/22: — [Completed code](https://drive.google.com/file/d/1DxKa_autBOu9s8DvItodgUAwH_pBg7aR/view?usp=drive_link) — 已下载 · [本地 py](Week%2001/Tue%209_22_%20Completed%20code.py)
- Thu 9/24: — [Slides](https://docs.google.com/presentation/d/1RZu-p18Qybbgm8WVP2RH04ESc4Bn377B-T9j5-TBFdQ/edit?usp=drive_link)（官网标记 gated） — 已下载 · [本地 pdf](Week%2001/Thu%209_24_%20Slides.pdf) · [本地 pptx](Week%2001/Thu%209_24_%20Slides.pptx)
- Thu 9/24: — [Prompts](https://drive.google.com/drive/folders/1c6_atVW0RrqEBWsNIscG2KNwCiuPxWQG?usp=drive_link) — 已下载 · [本地 html](Week%2001/Thu%209_24_%20Prompts%20folder.html) · [本地 md](Week%2001/Thu%209_24_%20Prompts%20compaction_prompt.md) · [本地 md](Week%2001/Thu%209_24_%20Prompts%20config_files.md) · [本地 md](Week%2001/Thu%209_24_%20Prompts%20plan_mode.md) · [本地 md](Week%2001/Thu%209_24_%20Prompts%20subagent_prompt.md) · [本地 md](Week%2001/Thu%209_24_%20Prompts%20system_prompt.md) · [本地 md](Week%2001/Thu%209_24_%20Prompts%20tool_list.md)；公开文件夹 6 个文件，成功下载 6 个；子文件原始链接见资源清单.json
  - [1RU5Gi9olltNQV-qs2_MEwzmYfRiY2_FC](https://drive.google.com/file/d/1RU5Gi9olltNQV-qs2_MEwzmYfRiY2_FC/view) — 已下载
  - [1o_mswpLvqwOvIg1oafFi01xx2NU4WkM0](https://drive.google.com/file/d/1o_mswpLvqwOvIg1oafFi01xx2NU4WkM0/view) — 已下载
  - [1ben7eiAjEre_6lNl_QrIVyJZF9X3hPKZ](https://drive.google.com/file/d/1ben7eiAjEre_6lNl_QrIVyJZF9X3hPKZ/view) — 已下载
  - [17HypCtg5px_B_RwoqOWJ27OhoQGQKZdK](https://drive.google.com/file/d/17HypCtg5px_B_RwoqOWJ27OhoQGQKZdK/view) — 已下载
  - [1iABC8ZEqDrazIBxOuZkQeDXjWWhyXuw9](https://drive.google.com/file/d/1iABC8ZEqDrazIBxOuZkQeDXjWWhyXuw9/view) — 已下载
  - [1hWpX0oyNa_APSatFZH4-Re3MXpRNv8xb](https://drive.google.com/file/d/1hWpX0oyNa_APSatFZH4-Re3MXpRNv8xb/view) — 已下载
- Thu 9/24: — [Transcript](https://themodernsoftware.dev/materials/9-24-26-transcript.txt) — 已下载 · [本地 txt](Week%2001/Thu%209_24_%20Transcript.txt)

## Week 2: Advanced Context Engineering

### Topics

- Advanced prompting techniques and when each applies
- RePPIT (Research, Propose, Plan, Implement, Test) and spec-driven development
- MCP fundamentals: servers, clients, tools, and transport
- Designing tools for agent ergonomics

**Tue 9/29: Advanced prompting + agentic dev frameworks (RePPIT, spec-driven development)**

**Thu 10/1: Full introduction to MCP and tool-calling (theory, setup, and advanced tool design)**

- reading — [The Context Tax: When to Compact](https://langwatch.ai/blog/context-tax-when-to-compact) — 已下载 · [本地 html](Week%2002/reading%20The%20Context%20Tax_%20When%20to%20Compact.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [OpenSpec](https://openspec.dev/) — 已下载 · [本地 html](Week%2002/reading%20OpenSpec.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [Superpowers](https://github.com/obra/superpowers) — 已下载 · [本地 zip](Week%2002/reading%20Superpowers.zip)；完整仓库 ZIP 归档
- reading — [Enterprise MCP (Cloudflare)](https://blog.cloudflare.com/enterprise-mcp) — 已下载 · [本地 html](Week%2002/reading%20Enterprise%20MCP%20%28Cloudflare%29.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- Tue 9/29: — [Slides](https://docs.google.com/presentation/d/17brqoQQZHF3K82WgYaV6urAV3Q7iIwyGUBYRvSuY8QY/edit?usp=sharing)（官网标记 gated） — 已下载 · [本地 pdf](Week%2002/Tue%209_29_%20Slides.pdf) · [本地 pptx](Week%2002/Tue%209_29_%20Slides.pptx)
- Tue 9/29: — [Transcript](https://themodernsoftware.dev/materials/9-29-26-transcript.txt) — 已下载 · [本地 txt](Week%2002/Tue%209_29_%20Transcript.txt)
- Thu 10/1: — [Slides](https://docs.google.com/presentation/d/1q2cB1a7P4XsR0UJqE0RmtZFeggNOLdPaSnOpbBVewHA/edit?usp=sharing)（官网标记 gated） — 已下载 · [本地 pdf](Week%2002/Thu%2010_1_%20Slides.pdf) · [本地 pptx](Week%2002/Thu%2010_1_%20Slides.pptx)
- Thu 10/1: — [Skills](https://drive.google.com/drive/folders/1aEHCXzZKkokuA4AYjD_2i6OrcM5iQosW?usp=drive_link) — 已下载 · [本地 html](Week%2002/Thu%2010_1_%20Skills%20folder.html) · [本地 md](Week%2002/Thu%2010_1_%20Skills%20explore%20SKILL.md) · [本地 md](Week%2002/Thu%2010_1_%20Skills%20implement%20SKILL.md) · [本地 md](Week%2002/Thu%2010_1_%20Skills%20make-proposals%20SKILL.md) · [本地 md](Week%2002/Thu%2010_1_%20Skills%20plan%20design_doc_template.md) · [本地 md](Week%2002/Thu%2010_1_%20Skills%20plan%20SKILL.md) · [本地 md](Week%2002/Thu%2010_1_%20Skills%20research-codebase%20SKILL.md) · [本地 md](Week%2002/Thu%2010_1_%20Skills%20review%20SKILL.md)；已下载公开文件夹中 6 个子文件夹的全部 7 个文件；子文件链接见下方及资源清单.json。
  - [1wwep50YulmTmnhhxpxcl-HvnPJMc7CkO](https://drive.google.com/drive/folders/1wwep50YulmTmnhhxpxcl-HvnPJMc7CkO) — 已下载
  - [1UPI_mlJeviZf7-n6Ls4B4XyrDhyJ04m1](https://drive.google.com/file/d/1UPI_mlJeviZf7-n6Ls4B4XyrDhyJ04m1/view) — 已下载
  - [1b_nz3dANSwxvn-3NjHgC3wqZvQfQ4bvo](https://drive.google.com/drive/folders/1b_nz3dANSwxvn-3NjHgC3wqZvQfQ4bvo) — 已下载
  - [1Xq8Iv341zoMSukZ2KUBpnU-h9F5aJXDX](https://drive.google.com/file/d/1Xq8Iv341zoMSukZ2KUBpnU-h9F5aJXDX/view) — 已下载
  - [1DnACRdDDpwTkxnm6J4qVvNnJHWfNHm4-](https://drive.google.com/drive/folders/1DnACRdDDpwTkxnm6J4qVvNnJHWfNHm4-) — 已下载
  - [1mq6O-GCC0h_r396KnEBjBgWLGcrRI46A](https://drive.google.com/file/d/1mq6O-GCC0h_r396KnEBjBgWLGcrRI46A/view) — 已下载
  - [1vXWzpGo5uniHQ6KwNBmiq58op5qt2O7K](https://drive.google.com/drive/folders/1vXWzpGo5uniHQ6KwNBmiq58op5qt2O7K) — 已下载
  - [1KBWZRPeLzfbQVmV858l0USprg9E5Z-DJ](https://drive.google.com/file/d/1KBWZRPeLzfbQVmV858l0USprg9E5Z-DJ/view) — 已下载
  - [1TkGTCb0VJtD2kIg51IqVU5o0uSdXUmYw](https://drive.google.com/file/d/1TkGTCb0VJtD2kIg51IqVU5o0uSdXUmYw/view) — 已下载
  - [14P47zALcmQoXToKZhWCGKxTqTglW8UX4](https://drive.google.com/drive/folders/14P47zALcmQoXToKZhWCGKxTqTglW8UX4) — 已下载
  - [16VyQt6ncVzqdHe1S0LvbIusPFFAfg959](https://drive.google.com/file/d/16VyQt6ncVzqdHe1S0LvbIusPFFAfg959/view) — 已下载
  - [1N6dCpyPOyco2F0mVBuX9iOL5pkWW13TX](https://drive.google.com/drive/folders/1N6dCpyPOyco2F0mVBuX9iOL5pkWW13TX) — 已下载
  - [1E-7WCWVm7_c2d3FoJsL_vrLQcHs0X5IA](https://drive.google.com/file/d/1E-7WCWVm7_c2d3FoJsL_vrLQcHs0X5IA/view) — 已下载
- Thu 10/1: — [Transcript](https://themodernsoftware.dev/materials/10-1-26-transcript.txt) — 已下载 · [本地 txt](Week%2002/Thu%2010_1_%20Transcript.txt)

## Week 3: Agent Skills and CLI

### Topics

- What skills are and how SKILL.md + scripts encode a workflow
- Web skills and extending agent capability beyond the repo
- Working effectively from the CLI

**Tue 10/6: All about agent skills (including web skills)**

**Thu 10/8: Guest: Lee Robinson (Model Behavior @ SpaceX)**

- reading — [pstack](https://github.com/cursor/plugins/tree/main/pstack) — 仅链接；仓库归档下载多次连接超时；后续 GitHub API 查询返回 403 rate limit exceeded。已保留原始链接。
- reading — [Matt Pocock's Skills](https://github.com/mattpocock/skills) — 已下载 · [本地 zip](Week%2003/reading%20Matt%20Pocock's%20Skills.zip)；完整仓库 ZIP 归档
- reading — [browse.sh](https://browse.sh/) — 已下载 · [本地 html](Week%2003/reading%20browse.sh.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- Tue 10/6: — [Slides](https://docs.google.com/presentation/d/15bPu5c-i8D8McTh6l7SpUPk2n9M_Y-CdDQLfyzL8RD8/edit?usp=sharing)（官网标记 gated） — 已下载 · [本地 pdf](Week%2003/Tue%2010_6_%20Slides.pdf) · [本地 pptx](Week%2003/Tue%2010_6_%20Slides.pptx)
- Guest — [Guest: Lee Robinson (Model Behavior @ SpaceX)](https://leerob.com) — 已下载 · [本地 html](Week%2003/Guest%20Guest_%20Lee%20Robinson%20%28Model%20Behavior%20@%20SpaceX%29.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- Thu 10/8: — [Slides](https://drive.google.com/file/d/1b8WiBk_lcB3ue-jZMLijSUMLj6SDiF6Z/view?usp=drive_link)（官网标记 gated） — 已下载 · [本地 pdf](Week%2003/Thu%2010_8_%20Slides.pdf)

## Week 4: Customizing Your Agent and Repository

### Topics

- CLAUDE.md and AGENTS.md: what to put where
- Hooks for lint gates, test runs, and guardrails
- Subagent patterns (planner / implementer / reviewer)

**Tue 10/13: Customizing your agentic setup (CLAUDE.md, AGENTS.md, hooks)**

**Thu 10/15: Guest: Boris Cherny (Creator of Claude Code @ Anthropic)**

- reading — [I Still Prefer MCP Over Skills](https://david.coffee/i-still-prefer-mcp-over-skills) — 已下载 · [本地 html](Week%2004/reading%20I%20Still%20Prefer%20MCP%20Over%20Skills.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [AGENTS.md (Factory Docs)](https://docs.factory.com/harness/agents-md) — 已下载 · [本地 html](Week%2004/reading%20AGENTS.md%20%28Factory%20Docs%29.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [Steering Claude Code: Skills, Hooks, Rules, Subagents, and More](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more) — 已下载 · [本地 html](Week%2004/reading%20Steering%20Claude%20Code_%20Skills,%20Hooks,%20Rules,%20Subagents,%20and%20More.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [Writing a Good CLAUDE.md](https://hlyr.dev/blog/writing-a-good-claude-md) — 已下载 · [本地 html](Week%2004/reading%20Writing%20a%20Good%20CLAUDE.md.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- Tue 10/13: — [Slides](https://docs.google.com/presentation/d/152VaUifBKH4T6hxd6fCKKM9kJTSAuBmkF8zSYwuTYAo/edit?usp=sharing)（官网标记 gated） — 已下载 · [本地 pdf](Week%2004/Tue%2010_13_%20Slides.pdf) · [本地 pptx](Week%2004/Tue%2010_13_%20Slides.pptx)
- Guest — [Guest: Boris Cherny (Creator of Claude Code @ Anthropic)](https://borischerny.com) — 已下载 · [本地 html](Week%2004/Guest%20Guest_%20Boris%20Cherny%20%28Creator%20of%20Claude%20Code%20@%20Anthropic%29.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网

## Week 5: Agent-Ready Codebases

### Topics

- What makes a repo agent-ready: structure, docs, tests, and checks
- Scoring and auditing readiness
- Common gaps that block agents in real repos

**Tue 10/20: Agent readiness in your repos (structure, docs, and checks that make repos agent-friendly)**

**Thu 10/22: Guest: Eno Reyes (CTO @ Factory)**

- reading — [Making Codebases Agent Ready](https://www.youtube.com/watch?v=ShuJ_CN6zr4) — 仅链接；视频/动态社交页面，未提供直接下载文件
- reading — [Making Ergonomic Repositories](https://x.com/trybasis/status/2056881705269580023) — 仅链接；视频/动态社交页面，未提供直接下载文件
- Tue 10/20: — [Slides](https://docs.google.com/presentation/d/1yCxocmUrGIN7IrC42WB6NW08PtYYFLe1ombDj3Ay6_8/edit?usp=drive_link)（官网标记 gated） — 已下载 · [本地 pdf](Week%2005/Tue%2010_20_%20Slides.pdf) · [本地 pptx](Week%2005/Tue%2010_20_%20Slides.pptx)
- Guest — [Guest: Eno Reyes (CTO @ Factory)](https://www.linkedin.com/in/enoreyes) — 仅链接；视频/动态社交页面，未提供直接下载文件
- Thu 10/22: — [Slides](https://drive.google.com/file/d/1Nbi1QEdiLXFBFAu1lRKkTkd85QRGpWOx/view?usp=drive_link)（官网标记 gated） — 已下载 · [本地 pdf](Week%2005/Thu%2010_22_%20Slides.pdf)

## Week 6: Agentic Code Review

### Topics

- What AI review catches well, and what it misses
- Review architectures and custom rules
- Fitting AI review into a team's PR workflow

**Tue 10/27: Agentic code review: best practices and architectures**

**Thu 10/29: Guest: Silas Alberti (Chief Research Officer @ Cognition)**

- reading — [Layered Code Review and Risk-Based Human Oversight](https://x.com/addyosmani/status/2114604912520921136) — 仅链接；视频/动态社交页面，未提供直接下载文件
- reading — [Coordinating Specialist Review Agents at Scale](https://blog.cloudflare.com/ai-code-review) — 已下载 · [本地 html](Week%2006/reading%20Coordinating%20Specialist%20Review%20Agents%20at%20Scale.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [Beyond the Diff: Context, Testing, and Model Selection](https://greptile.com/blog/how-to-build-a-code-review-agent) — 已下载 · [本地 html](Week%2006/reading%20Beyond%20the%20Diff_%20Context,%20Testing,%20and%20Model%20Selection.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- Tue 10/27: — [Slides](https://docs.google.com/presentation/d/1u8WYtFj0O9yc4H4JX9D4URYKhDzvrAGKLzn38DXSrak/edit?usp=drive_link)（官网标记 gated） — 已下载 · [本地 pdf](Week%2006/Tue%2010_27_%20Slides.pdf) · [本地 pptx](Week%2006/Tue%2010_27_%20Slides.pptx)
- Guest — [Guest: Silas Alberti (Chief Research Officer @ Cognition)](https://sil.as) — 已下载 · [本地 html](Week%2006/Guest%20Guest_%20Silas%20Alberti%20%28Chief%20Research%20Officer%20@%20Cognition%29.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网

## Week 7: Security

### Topics

- SAST / SCA, dependency and secret-leak vulnerabilities
- Prompt injection and agent-specific attack surfaces
- Agent-assisted triage and remediation

**Tue 11/3: No class - University holiday**

**Thu 11/5: Guest: Isaac Evans (CEO @ Semgrep)**

- Guest — [Guest: Isaac Evans (CEO @ Semgrep)](https://www.linkedin.com/in/isaacevans) — 仅链接；视频/动态社交页面，未提供直接下载文件

## Week 8: Background Agents

### Topics

- Async, cloud-delegated agents
- Managing fleets of parallel agents
- Issue-to-PR pipelines and triggers (Slack, Linear, GitHub)

**Tue 11/10: Background agents: launching tasks asynchronously**

**Thu 11/12: Guest: Rajesh Bhatia (Senior Director @ Cloudflare)**

- reading — [Spotify: From Migration Scripts to Agent Fleets](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) — 已下载 · [本地 html](Week%2008/reading%20Spotify_%20From%20Migration%20Scripts%20to%20Agent%20Fleets.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [Stripe: From Slack Message to Review-Ready PR](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) — 已下载 · [本地 html](Week%2008/reading%20Stripe_%20From%20Slack%20Message%20to%20Review-Ready%20PR.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [Ramp: Giving Agents the Tools to Prove Their Work](https://builders.ramp.com/post/why-we-built-our-background-agent) — 已下载 · [本地 html](Week%2008/reading%20Ramp_%20Giving%20Agents%20the%20Tools%20to%20Prove%20Their%20Work.html)；网页 HTML 快照；图片、脚本及互动功能可能仍需联网
- reading — [LangChain: Inside an Open-Source Software Factory](https://github.com/langchain-ai/open-swe) — 仅链接；仓库归档下载多次连接超时；后续 GitHub API 查询返回 403 rate limit exceeded。已保留原始链接。
- Tue 11/10: — [Slides](https://docs.google.com/presentation/d/1R8Pr3RNAFQiw8mHKbXopOhxi_h9zuEeUKrJkxCZ5Fio/edit?usp=sharing)（官网标记 gated） — 已下载 · [本地 pdf](Week%2008/Tue%2011_10_%20Slides.pdf) · [本地 pptx](Week%2008/Tue%2011_10_%20Slides.pptx)
- Guest — [Guest: Rajesh Bhatia (Senior Director @ Cloudflare)](https://www.linkedin.com/in/rajeshbh) — 仅链接；视频/动态社交页面，未提供直接下载文件
- Thu 11/12: — [Slides](https://off-the-laptop.rajesh.workers.dev/)（官网标记 gated） — 已下载 · [本地 pdf](Week%2008/Thu%2011_12_%20Slides.pdf) · [本地 html](Week%2008/Thu%2011_12_%20Slides.html)；已保存官网课件页面和页面提供的原始 PDF。

## Week 9: The Software Factory

### Topics

- The software factory as an operating model
- Self-running, self-improving software systems
- Running and securing agents post-deployment

**Tue 11/17: The Software Factory and self-improving software systems**

**Thu 11/19: Guest: Michele Catasta (President @ Replit)**

- reading — [From Issue to Pull Request: A Warp Factory Example](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/02-sdlc-issue-to-pr) — 已下载 · [本地 zip](Week%2009/reading%20From%20Issue%20to%20Pull%20Request_%20A%20Warp%20Factory%20Example.zip)；完整仓库 ZIP，包含 examples/02-sdlc-issue-to-pr。
- reading — [The Software Factory](https://software-factory.dev/) — 已下载 · [本地 html](Week%2009/reading%20The%20Software%20Factory.html)；网页 HTML 快照，部分内容可能仍需联网。
- reading — [OpenInspect](https://openinspect.dev/) — 已下载 · [本地 html](Week%2009/reading%20OpenInspect.html)；网页 HTML 快照，部分内容可能仍需联网。
- reading — [WarpBench: Evaluating Coding Agents](https://warp.dev/factories/benchmarks/warpbench) — 已下载 · [本地 html](Week%2009/reading%20WarpBench_%20Evaluating%20Coding%20Agents.html)；网页 HTML 快照，部分内容可能仍需联网。
- Tue 11/17: — [Slides](https://docs.google.com/presentation/d/1hxlLspHQ2WOs2tZmCN3gdDi7dfbbRorxzPr65HyyE6Y/edit?usp=sharing)（官网标记 gated） — 已下载 · [本地 pdf](Week%2009/Tue%2011_17_%20Slides.pdf) · [本地 pptx](Week%2009/Tue%2011_17_%20Slides.pptx)
- Guest — [Guest: Michele Catasta (President @ Replit)](https://www.linkedin.com/in/michelecatasta) — 仅链接；LinkedIn 嘉宾主页，保留原始链接。

## Week 10: The AI-Native Team + The Future

### Topics

- MCP portals and centralized, permissioned tool access
- LLM gateways, model routing, and cost optimization
- Org-wide adoption patterns
- Software taste and the enduring role of human judgment

**Tue 12/1: Building the AI-native team (MCP portals, LLM gateways, org patterns, cost optimization, and model routing)**

**Thu 12/3: Software taste and what's left for humans**

- reading — [SlopCodeBench: Measuring Code Quality Over Time](https://scbench.ai/) — 已下载 · [本地 html](Week%2010/reading%20SlopCodeBench_%20Measuring%20Code%20Quality%20Over%20Time.html)；网页 HTML 快照，部分内容可能仍需联网。
- reading — [Does AI Spending Translate to Faster Shipping?](https://substack.com/home/post/p-221357696) — 已下载 · [本地 html](Week%2010/reading%20Does%20AI%20Spending%20Translate%20to%20Faster%20Shipping_.html)；网页 HTML 快照，部分内容可能仍需联网。
- reading — [Steps of AI Adoption](https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa) — 仅链接；Claude Artifact 在网页加载时请求互动内容，已保留原始链接。
- reading — [Uber Engineering: Managing AI Coding Costs](https://x.com/ubereng/status/2093444169037762840?s=43) — 仅链接；社交平台页面，保留原始链接。
- Tue 12/1: — [Slides](https://docs.google.com/presentation/d/1_IFHgkackR6CIrV-emKKN65FD-1GJxvT0fmifVgSf-8/edit?usp=drive_link)（官网标记 gated） — 已下载 · [本地 pdf](Week%2010/Tue%2012_1_%20Slides.pdf) · [本地 pptx](Week%2010/Tue%2012_1_%20Slides.pptx)
