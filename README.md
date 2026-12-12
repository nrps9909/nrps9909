### Hi, I'm Ting-An (Jesse) Chen

I build software for small businesses in Taiwan: internal tools, LINE assistants, and the plumbing between ERP systems, spreadsheets and the people who use them every day. I co-founded [AgentJE](https://agentje.com/) with one partner. I write the code; they keep the clients happy.

Before that I spent a year as a part-time QA intern at CommScope RUCKUS, working on AI-assisted test tooling. I study at National Taiwan Normal University (Technology Application and Human Resource Development, second major in Computer Science).

#### Open source

Most of my public work is small fixes to libraries I use every day, mainly [Ant Design](https://github.com/ant-design/ant-design) and the react-component packages under it. I usually end up on keyboard and focus bugs, accessibility, and Traditional Chinese wording that reads like it was written in Taiwan.

In the 12 months through December 12, 2026, I had 95 public pull requests merged across 47 repositories outside my account, including 28 in ant-design/ant-design.

- [Krita AI Diffusion #2674](https://github.com/Acly/krita-ai-diffusion/pull/2674) keeps pending event loop tasks alive until they finish
- [Ant Design #60018](https://github.com/ant-design/ant-design/pull/60018) gives numeric and string values distinct keys in Checkbox.Group

- [menu #899](https://github.com/react-component/menu/pull/899): pressing Escape in a submenu now closes just the submenu
- [ant-design #59126](https://github.com/ant-design/ant-design/pull/59126): a Notification close button no longer submits the form around it
- [tooltip #542](https://github.com/react-component/tooltip/pull/542): keeps the child's own `aria-describedby` instead of overwriting it
- [marked #4086](https://github.com/markedjs/marked/pull/4086): tabs inside list items survive parsing
- zh-TW translations for [Neovim](https://github.com/neovim/neovim/pull/41273), [Logseq](https://github.com/logseq/logseq/pull/13012), [Payload](https://github.com/payloadcms/payload/pull/17744), [LocalSend](https://github.com/localsend/localsend/pull/3272) and [Ant Design's DatePicker](https://github.com/ant-design/ant-design/pull/59129)

I use AI coding agents heavily and say so in my PRs. [Merged contributions outside my account](https://github.com/search?q=is%3Apr+author%3Anrps9909+is%3Amerged+is%3Apublic+-user%3Anrps9909&type=pullrequests)

#### Independent research

[Bounded line search](https://github.com/nrps9909/line-search-frontier) asks how much faster a searcher can find a hidden target on average while keeping a worst-case travel guarantee. With 64 possible sites on each side and a uniform target, the exact schedule averages 128.61 steps, compared with 158.52 for doubling and 130.45 for a tuned geometric rule. The AI-assisted study includes [replayable results](https://github.com/nrps9909/line-search-frontier/blob/main/results.csv) and an independent simulator that checks all 17,576 discovery orders through radius eight.

#### Side projects

- 安居不迷路: a LINE assistant that helps people in Taiwan find rentals and housing subsidies, built with my AgentJE partner. Bronze award, 2026 AI 公益創新競賽 (Atrust Education Foundation)
- [TaiwanIdeaLab](https://idealab.agentje.com/): describe what you want to build, and it looks for products and open-source projects that already do it, so you know whether to reuse, adapt or build
- [twstock-predictor](https://github.com/nrps9909/twstock-predictor): Taiwan stock analysis with factor scoring and forecasting models
- [HerdBrake](https://github.com/nrps9909/herdbrake): built with a teammate at the BUILDMODE × SITCON 2026 hackathon; AI agents propose payments, rules and a human approve them

[agentje.com](https://agentje.com/) · [LinkedIn](https://www.linkedin.com/in/jessechen-ai/)

<sub>The old detailed contribution log is in [OSS_MAINTENANCE.md](./OSS_MAINTENANCE.md).</sub>
