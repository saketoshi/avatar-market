# ADR 0001: Base for the mock catalog

- Status: **proposed** (not approved, not validated)
- Date: 2026-12-26

## Context

M1 needs a mechanism that lists items and records choices. Before building a new standard or a large platform, we checked what already exists.

## Options

| Option | What fits | What does not fit |
|---|---|---|
| [Magentic Marketplace](https://github.com/microsoft/multi-agent-marketplace) ([paper](https://arxiv.org/html/2510.25779v1)) | Published for research on simulated markets | Designed for buyers and sellers negotiating on behalf of people. Its subjects are restaurants and contractors, with no experiences, reuse or personality comparison |
| [Experimental method of ACES](https://arxiv.org/html/2508.02630v3) | Randomizes position, price and description, so their effects can be estimated separately | Its subject is human shopping. Each choice stands alone; continued use is not covered |
| The avatar-world environment | Same policy of deciding experience outcomes by rule | Does not exist yet |
| A small experiment of our own | Easy to keep comparison conditions equal | Needs maintenance. Tends to become idiosyncratic |

## Proposal

**Follow ACES for the experimental method, leave running the experiences to avatar-world, and build only a small display of the catalog and a choice record ourselves.** Reconsider Magentic Marketplace in M2, where providers compete with each other.

Nothing is used for external connections until M2. If M2 needs them, use existing standards such as MCP through avatar-protocol, and create no standard of our own.

## Consequences and unverified points

- If avatar-world is late, M1 cannot start either.
- The license terms and maintenance status of the Magentic Marketplace code are unverified. Check them before adoption.
- We have not run the options and compared them.
