# Personal Health Agents

A personal architecture for training and recovery: Garmin and Apple Health feed a single training plan, a coding agent that is the only writer to Garmin, read-only assistant agents, and Even G2 HUD glasses. This repository describes the design. It does not contain health data, credentials, or private implementation code.

## Why

I want agents to help plan and review training without becoming a second source of conflicting workouts, and without publishing personal health data. The design keeps one plan as the source of truth, gives write access to Garmin to a single agent, and keeps raw data on my machines and in private stores.

## What it does

Wearables and a bike computer record training and recovery. A coding agent reads those sources, writes structured workouts to Garmin, and updates a single training-plan file after every write. Other agents, including Grok Bot teammates, may read the plan and the health sources; they do not write workouts. A service on my Mac publishes a short vitals summary to Even G2 glasses over a private tailnet. A second local service, backed by an on-device Ollama model, answers short questions from the glasses.

## Architecture

```mermaid
flowchart TB
  subgraph devices [Devices]
    Fenix[Garmin Fenix 8]
    Edge[Garmin Edge 840]
    AWU4[Apple Watch Ultra 4]
    Phone[iPhone]
    Glasses[Even G2 HUD glasses]
  end

  subgraph sources [Health sources]
    Garmin[Garmin Connect]
    Health[Apple Health]
  end

  subgraph mac [Local Mac]
    Plan[Training plan file]
    Writer[Coding agent - sole Garmin writer]
    Readers[Read-only agents including Grok Bot teammates]
    Vitals[Garmin vitals service]
    QA[Local Ollama Q and A service]
  end

  subgraph access [Authenticated access]
    MCP[Self-hosted Apple Health MCP]
    GrokHealth[Grok Bot iOS Apple Health connector]
  end

  Fenix --> Garmin
  Edge --> Garmin
  AWU4 --> Health
  Phone --> Health
  Garmin --> Writer
  Writer -->|writes workouts| Garmin
  Writer -->|updates after every write| Plan
  Readers -.->|read only| Plan
  Health --> MCP
  MCP -.->|read| Writer
  MCP -.->|read| Readers
  Health --> GrokHealth
  GrokHealth -.->|read only| Readers
  Garmin --> Vitals
  Vitals -->|private tailnet, no public funnel| Glasses
  QA -->|token auth, private tailnet| Glasses
```

## Components

**Plan file and single-writer rule.** One file holds the training week and is the shared source of truth. After any Garmin write, that file is updated so every agent sees the same plan.

**Coding agent, sole Garmin writer.** A coding agent is the only component allowed to create or change Garmin workouts. Other agents do not receive write access.

**Read-only agents.** Grok Bot teammates and other assistants may read the plan and the health sources to review sessions. They do not write to Garmin or change the planned workouts.

**Garmin devices.** A Fenix 8 records structured strength sessions. An Edge 840 is the bike computer.

**Apple Watch Ultra 4 and Apple Health.** The watch writes workouts to Apple Health on the paired iPhone.

**Self-hosted Health MCP.** A hardened fork of an open-source Apple Health MCP ingests data from the phone into a Next.js service with Postgres. Queries use OAuth; ingest is authenticated.

**Grok Bot iOS Apple Health connector.** On 5 December 2026 I enabled the read-only Apple Health connector in Grok Bot iOS 1.30, so Grok Bot can read Health data on the phone without going through the Mac.

**Garmin vitals service.** A local Mac service pulls Garmin data and serves a vitals summary to the Even G2 glasses over a private Tailscale tailnet. Public funnel is off.

**Local Ollama Q&A service.** A local Python service, backed by an on-device Ollama model and protected by token authentication, answers short questions from the glasses on the same private tailnet.

## Design principles

- **Data stays local and private.** Health metrics are not published here or in other public places. The glasses Q&A model runs on the Mac and is not moved to a public cloud.
- **Single writer.** Only the coding agent writes to Garmin and updates the plan, so agents cannot overwrite one another's workouts.
- **Least privilege.** Read-only agents cannot write workouts. The glasses Q&A service requires a token. The Health MCP requires OAuth for queries and authenticated ingest.
- **No public funnel.** The glasses services are reachable only on a private tailnet, not on the public internet.

## What's next with Grok

I already use Grok Bot in this system and have turned on its Apple Health connector. Next I want to use that connector for daily reviews and as a fallback when the Mac is unavailable, without changing the single-writer path to Garmin. I also want to use Grok Build to work on the connectors and the glasses services, and to share feedback with the Grok team from a real multi-device Garmin and Apple Health setup.

This README is architecture only. Implementation stays in private repositories and is not mirrored here.
