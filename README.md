> 👋 Hi, I'm Cash. I'm not a programmer. Over the past months I've built a team of about 12 AI agents, a small cloud server, a web dashboard and an Android app, all with Grok.

## Who I am

I'm Hong Kong-born and based in the UK. My background is in consumer brands, CRM and digital customer channels: planning how a brand talks to its customers, and how those conversations flow.

That thinking carried straight over to AI agents. An agent team is really a set of roles, hand-offs and rules. I design those. Grok builds them.

## What I built with Grok

**An agent team of about 12, each with one clear job:**

- 🧭 **Chief of staff**: coordinates the other bots and routes work to the right one
- 🏠 **Home automation**: runs and checks smart-home routines
- 💷 **Personal finance**: keeps track of spending and bills
- 💼 **Job search**: finds and shortlists openings
- 🏷️ **Deals and price watching**: watches prices and flags drops
- 🚗 **Car**: keeps on top of car-related admin
- 📰 **News and research digests**: summarises what matters
- 🎵 **Music fan digest**: follows the artists I like
- 📚 **Article library curator**: organises saved articles in Notion
- 🎨 **Image prompt helper**: writes prompts for image generation

**Around the team:**

- ☁️ **An always-on cloud server** runs scheduled checks, monitors and Telegram alerts, so the bots only wake up when something needs judgement.
- 📊 **Command Centre**, a web dashboard, shows the status of every bot in one place.
- 📱 **An Android companion app** lets me check in from my phone.

All the code was written by Grok Build cloud agents. Before anything is deployed, a separate agent reviews it.

## How it works

```mermaid
flowchart TD
  Me["Cash: designs workflows and decides"] --> CoS["Chief-of-staff bot"]
  CoS --> S1["Home automation"]
  CoS --> S2["Personal finance"]
  CoS --> S3["Job search, deals, car"]
  CoS --> S4["Digests and library"]
  Srv["Scheduled scripts on cloud server"] --> TG["Telegram alerts"]
  TG --> Me
  Dash["Command Centre dashboard"] -. "reads status" .-> CoS
  Dash -. "reads status" .-> Srv
```

The idea is simple. Cheap, scheduled scripts do the routine watching. Agents step in only for work that needs thinking. I stay at the top and make the calls.

## My role

I don't write code. My job is to:

- **Design the workflows**: who does what, and in what order
- **Set the rules**: privacy, cost limits and which actions need my approval
- **Review and decide**: check results, adjust, approve

Grok writes and runs the code. This setup shows what a non-developer can build when the design is clear and the AI does the engineering.

## Why Ultra

My agent team regularly hits its weekly usage limit, and work has to wait until the limit resets. Ultra would let the whole team run at full pace.

I'd also like to share what I've learned about building agent systems without being a developer: how to split roles, when to use plain scheduled scripts instead of agents, and how to keep costs and privacy under control. I think there are many people like me who want to build with AI but don't code, and I'd be glad to show them what's possible.

---

📄 Also on Notion: [Building a Personal AI Team with Grok, Without Writing Code](https://cashlcw.notion.site/Building-a-Personal-AI-Team-with-Grok-Without-Writing-Code-430bbe7defa881668e2bc9b502d0ad84)
