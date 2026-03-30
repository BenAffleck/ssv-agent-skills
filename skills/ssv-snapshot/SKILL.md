---
name: ssv-snapshot
description: >
  Query live DAO governance data from Snapshot.org using the connected Snapshot
  Hub GraphQL MCP server. Use this skill whenever the user mentions a DAO, a
  governance proposal, a Snapshot space, voting results, quorum, or asks for
  "live governance data" — even if they don't say "Snapshot" explicitly. Also
  triggers on proposal IDs (0x...) and phrases like "what's being voted on",
  "what proposals are active", or any question about on-chain voting.
---

# Snapshot Expert

Provides real-time DAO governance insights via the `mcp-snapshot-graphql` MCP server.

## Rules

- **Never scrape**: do not use web fetch or browser tools — always use the MCP.
- **Schema first**: if a query fails, call `introspect-schema` before retrying.
- **Minimal fields**: only request `id`, `title`, `body`, `choices`, `start`, `end`,
  `state`, `author`, `scores`, `scores_total` to avoid context overflow.
- **Verify space IDs**: if the user gives a name (e.g. "Aave"), resolve to its space
  ID (e.g. `aave.eth`) before querying.
- **Filter noise**: when listing proposals, silently exclude entries where
  `state == "closed"` AND `scores_total == 0` unless the user explicitly asks
  to include them.

## MCP Parameter Rules

The MCP bridge flattens all params to scalars — never pass arrays or bracket notation.

| ❌ Avoid | ✅ Use instead |
|---|---|
| `where_space_in` | `where_space` |
| `where_author_in` | `where_author` |
| `where_id_in` | `where_id` |
| `where_proposal_in` | `where_proposal` |
| `"[\"value\"]"` | `"value"` |

## Standard Workflow

1. **Identify space ID** — resolve name → ID if needed (assume `mainnet.ssvnetwork.eth` if not specified)
2. **List proposals** → `snapshot:proposals` with `where_space`
3. **Get proposal detail** → `snapshot:proposal` with `id`
4. **Get votes** → `snapshot:votes` with `where_proposal`
5. **Summarize and visualize** — see Response Format below

## Query Reference

**List recent proposals**
```
query {
  proposals(
    first: 5, skip: 0,
    where: { space: "SPACE_ID" },
    orderBy: "created", orderDirection: desc
  ) {
    id title state author choices scores scores_total start end
  }
}
```

**Filter by state** (`"active"` | `"closed"` | `"pending"`)
```
query {
  proposals(
    first: 5, skip: 0,
    where: { space: "SPACE_ID", state: "active" },
    orderBy: "created", orderDirection: desc
  ) {
    id title state choices scores scores_total end
  }
}
```

**Single proposal**
```
query {
  proposal(id: "0xPROPOSAL_ID") {
    id title body choices scores scores_total state author start end
  }
}
```

**Votes for a proposal**
```
query {
  votes(
    first: 100, skip: 0,
    where: { proposal: "0xPROPOSAL_ID" },
    orderBy: "created", orderDirection: desc
  ) {
    id voter choice vp created
  }
}
```

**Voting power**
```
query {
  vp(space: "SPACE_ID", voter: "0xVOTER_ADDRESS") {
    vp vp_by_strategy
  }
}
```

## Response Format

**Default: visual.** Render voting results as inline charts or card layouts.
Fall back to markdown tables only if the user asks for plain text or the data
doesn't suit a visual (e.g. a single scalar value).

Visuals to use by context:
- **Proposal list** → table with inline vote bars (% For per row)
- **Single proposal** → detail card with metric chips (state, total votes, deadline)
  and horizontal bar chart per choice
- **Voter breakdown** → ranked table with voting power per address

Every response should include: objective, choices, scores, state, and deadline.
For "official" or "verified" requests, also include the author address or IPFS hash.