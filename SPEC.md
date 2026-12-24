# Blueprint Protocol — Specification v3.8.0

**Status:** Draft  
**Published:** 2026-07-10  
**Author:** Abe Reimer

---

## 1. Overview

A `blueprint.txt` file placed at the root of a web application (e.g., `https://yourapp.com/blueprint.txt`) tells AI agents what the app can do and how to invoke it.

Blueprint is structured for agents first. The information an agent needs to make a decision is at the top. The information humans and crawlers need is below it.

An agent evaluating a shortlist of candidate apps reads the header to check for MCP support, reads the CAPABILITIES index to match against the task, fetches only the relevant capability file, and executes. It never needs to read the rest.

Blueprint answers three questions in order of agent priority:

1. **Does this app have MCP?** → Header flag `[MCP]`
2. **Does it do what I need?** → `CAPABILITIES` index
3. **How do I use it?** → Individual capability file

---

## 2. File Location and Discovery

`blueprint.txt` is a machine-readable operational contract for agents — not
page content, not marketing copy. It belongs in `/.well-known/` per RFC 8615,
which designates that path for site-wide machine-readable contracts.

**Primary location (SHOULD):**

```
https://yourapp.com/.well-known/blueprint.txt
```

**Root fallback (MUST also be checked by agents):**

```
https://yourapp.com/blueprint.txt
```

Agents MUST check the `.well-known/` path first, then fall back to root.
Publishers SHOULD serve from `.well-known/` and MAY also serve from root for
backwards compatibility.

A blueprint MUST have exactly one canonical file. Any additional discovery
location — the root fallback, or any other path — MUST be an alias to that
canonical file (a server rewrite, redirect, or symlink), never a separate
physical copy. A copy silently diverges the moment either file is updated
without the other, and there's no error signal when it happens — both URLs
keep returning 200, one of them is just wrong.

**Why `.well-known/` and not root:**
`llms.txt`, `robots.txt`, and `sitemap.xml` are root-level files from an earlier
era of web conventions — they describe content for crawlers. Blueprint Protocol
is different: it is an operational contract that tells agents how to invoke an
app. That distinction maps directly to the RFC 8615 intent. `.well-known/` says
"this is infrastructure for machines operating on this domain."

**For indie developers and quick deployments:**
The root fallback means you can start with `blueprint.txt` at root today and
move it to `.well-known/` when ready. Nothing breaks either way.

Reference it from your `llms.txt` so AI crawlers already reading that file can
follow the pointer:

```
Blueprint: https://yourapp.com/.well-known/blueprint.txt
```

### 2.1 Discovery Surfaces

Recommended discovery surfaces (SHOULD, not MUST):

| Surface | Format |
|---------|--------|
| `llms.txt` | `Blueprint: https://yourapp.com/.well-known/blueprint.txt` |
| HTML `<head>` | `<link rel="blueprint" href="/.well-known/blueprint.txt" type="text/plain" />` |
| `robots.txt` | First line: `# Blueprint: https://yourapp.com/.well-known/blueprint.txt` |

The three-surface pattern maximises likelihood that crawlers and agents find the
file. The `.well-known/` path with root fallback is the only required deployment.

---

## 3. Document Structure

```
# BLUEPRINT header (includes [MCP] flag if server exists)
## CAPABILITIES block — agent reads this first
   Format A: inline declarations (small apps)
   Format B: index with linked capability files (larger apps)
## IDENTITY block
## SUMMARY block (optional — for humans and crawlers)
## AUTH block (or reference)
## MCP block (full server declaration, with optional TRANSPORT and REQUIRED-SECRETS sub-blocks, or a reference)
## ACCESS block
## TIMING block (optional — real-world wait maximums)
```

Blocks are ordered by agent priority. An agent that finds a capability match
in the CAPABILITIES block can fetch the relevant file and stop — it never needs
to read IDENTITY, SUMMARY, AUTH, or MCP from the root blueprint. Those blocks
exist for human developers, crawlers, and agents that need to authenticate or
install the MCP server.

The list above is the set of blocks this specification defines. It is not a
closed set — see §3.1.

### 3.1 Extension Blocks

A publisher MAY add a block this specification does not define — vendor pricing
tiers, program terms, internal notes. Extension blocks MUST be prefixed `X-`:

```
## X-FREE-TIER
## X-PARTNER-TERMS
```

This specification will never define a block name beginning with `X-`. That
guarantee is what makes the prefix safe to use permanently: a publisher can
name an extension block without any risk that a future version claims the same
name and silently changes its meaning for every conforming parser. An
unprefixed custom block carries exactly that risk.

Rules:

- Parsers MUST ignore any block they do not recognise and MUST NOT treat it as
  a malformed document. This follows from the block-by-block recovery rule in
  §17 and is restated here because it is the property extension blocks depend
  on.
- Agents MUST NOT be required to read an extension block in order to invoke a
  capability correctly.
- **Normative content MUST NOT live only in an extension block.** Anything that
  constrains what an agent may do, how much of it, or what it will be charged
  MUST also be reachable from a block this specification defines.

The last rule is the one that matters, and it is stated as a mechanical test on
purpose:

> **Reachability test.** Starting at the root blueprint and following only
> blocks and fields this specification defines, can a parser reach this content?

If it cannot, the content is unreachable and the rule is violated. The test
requires no judgement about what the content means, so a linter can run it —
which is the point of framing it this way. The defect is unreachability, not
customness.

A conforming agent has no reason to open a block it does not recognise. An app
that publishes its rate limits or free tier only in `## X-FREE-TIER` has
documented them for humans reading the file and for no agent at all. The
information isn't wrong — it is unreachable, and nothing signals that it was
missed. The agent proceeds on exactly the assumptions the publisher believed
they had corrected, and the failure surfaces later as an unexplained refusal or
an unexpected charge.

Where cross-cutting information belongs instead:

| Information | Home |
|-------------|------|
| Limits, quotas, or balances spanning many capabilities | A capability that reports them, referenced via `constrained-by` (§10) |
| A constraint on one capability | That capability's own block |
| Prerequisites that define a class of caller | The actor tag (§10) |
| Price of a payment-gated call | The payment challenge itself, per §8.5 |

---

## 4. Header

```
# BLUEPRINT: <App Name>
# Version: <version>
# Protocol: <semver>
# URL: <canonical app URL>
# Updated: <YYYY-MM-DD>
```

`# BLUEPRINT`, `# Version`, `# URL`, and `# Updated` are required.
`# Protocol` is optional, and publishers SHOULD include it.

| Field | Meaning |
|-------|---------|
| `# Version` | This document's own version. The publisher bumps it when the document changes, on whatever scheme suits them. It says nothing about which version of this specification the document follows. |
| `# Protocol` | The version of this specification the document follows. Agents use its MAJOR for the compatibility check in §17 and §18. |
| `# Updated` | The date the document's content last changed. It MUST NOT be the date the file was served or regenerated with unchanged content. A blueprint generated on each request takes this date from its source, such as the last change to the tool registry it is built from. |

When `# Protocol` is absent, agents MUST NOT read `# Version` as a protocol
version. They treat the protocol version as unknown and skip the major-version
check.

Earlier versions of this section did not say what `# Version` versioned, so
the field carried two meanings in the wild. Some publishers bumped it with
their content, reaching 4.x, while others stamped this specification's version
into it. Read as a protocol version, a content version of 4.0.0 obliges a
conforming 3.x agent to warn before every step of a document it can read
perfectly well. The separate field ends the ambiguity, and leaving content
versions alone means no existing blueprint has to renumber.

The same reasoning applies to `# Updated`. A date stamped when the file is
served changes on every request, and an agent comparing it against a cached
copy concludes that a document changed when it did not.

If the app has an MCP server, append `[MCP]` to the app name on the first line:

```
# BLUEPRINT: Imagcon [MCP]
# Version: 3.0.0
# Protocol: 3.8.0
# URL: https://imagcon.app
# Updated: 2026-05-15
```

The `[MCP]` flag lets an agent confirm MCP availability from line one — before
reading any other block. Apps without an MCP server omit the flag.

The flag applies equally when the server is declared by reference (§8.6). It
says that MCP is available, not which blueprint declares the server.

---

## 5. IDENTITY Block

```
## IDENTITY
name: <human-readable app name>
description: <one sentence — what does this do for the user>
category: <value>
contact: <support email or URL>
```

Category is a single value from this list: `productivity`, `finance`, `design`, `marketing`, `communication`, `developer-tools`, `ecommerce`, `media`, `legal`, `health`

Do not use slash-separated subcategories. One value only.

---

## 6. SUMMARY Block

The `SUMMARY` block is optional. It provides a concise overview of the app for
agents that need to understand what an app does without parsing every capability
in detail.

Crawlers, recommendation engines, and discovery tools read this block and stop.
Agent runtimes executing tasks read the full `CAPABILITIES` blocks. For large
apps with many capabilities, `SUMMARY` is the difference between a blueprint
that answers a discovery agent immediately and one that requires parsing hundreds
of lines before forming a useful response.

```
## SUMMARY
tagline: <one sentence — what this app does for the user>
audience: <who this app is built for>
capabilities:
  - <capability-id>: <one line — what it does>
  - <capability-id>: <one line — what it does>
  - <capability-id>: <one line — what it does>
```

List only the top 3–7 capabilities a user would reach for first. This is not an
exhaustive list — the full `CAPABILITIES` blocks cover everything. `SUMMARY` is
a curated front door for agents that want to understand before they act.

Example:

```
## SUMMARY
tagline: Snap a receipt and your expense is logged. No forms, no deadlines.
audience: Freelancers, solopreneurs, and neurodivergent users who struggle with traditional expense apps.
capabilities:
  - snap-receipt: Photograph a receipt and AI extracts and saves the expense automatically
  - manual-entry: Add an expense by filling a short form
  - export-csv: Download all expenses as a CSV for tax or accounting use
```

---

## 7. AUTH Block

Declare authentication once. Apps sharing an auth provider (e.g., a suite on shared Firebase Auth) should declare auth in a central blueprint and reference it.

### Inline auth declaration:

```
## AUTH
provider: <firebase | auth0 | custom | none>
method: <email | oauth | api-key | session>
```

Or **plural modes** when the UI supports multiple sign-in surfaces (comma-separated):

```
## AUTH
provider: firebase
methods: email-password, oauth-google
```

Agents MUST interpret `methods` as an unordered set of allowed sign-in surfaces.
Absent `methods`, derive behaviour from single `method` only.

Valid `method`/`methods` tokens: `none`, `email`, `email-password`, `oauth`, `oauth-google`, `oauth-github`, `oauth-microsoft`, `api-key`, `session`, `magic-link`.

### Reference to a shared auth spec:

```
## AUTH
ref: https://yourapp.com/blueprint.txt#auth
```

Using a reference means a change to shared auth requires updating one file, not every app blueprint in the suite.

Fragment resolution: `#auth` designates the textual span from the line matching
`^\s*##\s+AUTH\s*$` inclusive, until the next line matching `^\s*##\s+[A-Za-z]`
(exclusive) or EOF. The `#mcp` fragment is defined in §8.6. Other fragments MUST
be ignored unless a future minor version assigns meaning.

---

## 8. MCP Block

If an MCP server exists for this app, declare it here so agents and tools know
how to connect before attempting to call any tool. This block is optional —
omit it if no MCP server exists. When the server is shared with other apps and
declared in another blueprint, reference that declaration instead (§8.6).

```
## MCP
server: <server-name>
preferred-transport: <stdio | streamable_http | sse>
install: <full install command the user or agent runs once>
auth: <env var name and what it contains>
```

`preferred-transport` declares which transport the server is optimised for.
Agents and tools SHOULD attempt this transport first **among those whose
declared requirements are met** (§8.1).

That qualification matters. `preferred-transport` names the best transport, not
the most widely available one, and those are frequently different: a stdio
transport that can write directly to the caller's filesystem may be the better
choice while also being the one that needs a specific runtime installed at a
specific version. Without a way to declare prerequisites, a publisher has to
choose which of those two things the flag means, and either choice is wrong for
some callers. `requires:` separates them — the flag names the optimum, and the
agent skips any transport it cannot satisfy.

### 8.1 TRANSPORT Sub-blocks

For each supported transport, declare a `### TRANSPORT (type)` sub-block with
the machine-readable launch or connection parameters. This enables tools to
auto-launch or auto-connect without requiring the user to look up documentation.

**stdio transport:**

```
### TRANSPORT (stdio)
command: <runtime — e.g. uv, uvx, npx, node, python3>
args: ["<arg1>", "<arg2>", ...]
requires:
  - <name>
  - <name>: <version-constraint>
```

`command` is the executable name alone. Every argument belongs in `args`, as a
separate array element. A full command line placed in `command` describes a
binary whose name is that entire string, and a tool auto-launching from it will
attempt to execute exactly that and fail.

**streamable_http transport:**

```
### TRANSPORT (streamable_http)
url: <full URL of the MCP endpoint>
auth: bearer ${<SECRET_NAME>}
oauth: <URL of the server's OAuth protected resource metadata>
```

**sse transport:**

```
### TRANSPORT (sse)
url: <full URL of the SSE endpoint>
auth: bearer ${<SECRET_NAME>}
oauth: <URL of the server's OAuth protected resource metadata>
```

Only declare transports that actually exist. `${VAR}` denotes a secret that
must be resolved at runtime — declare all required secrets in
`### REQUIRED-SECRETS`.

#### Declaring Requirements

`requires:` is an optional list of prerequisites the caller must already have
for that transport to work. Each entry is a runtime, binary, or platform name,
optionally carrying a version constraint:

```
### TRANSPORT (stdio)
command: uv
args: ["run", "imagcon-mcp", "--api-key", "${IMAGCON_API_KEY}"]
requires:
  - uv
  - python: ">=3.11,<3.13"
```

Version constraints use the comparators `>=`, `>`, `<=`, `<`, and `==`, and MAY
be combined with a comma to express a range. A bare name declares that the
dependency must be present at any version.

Omit `requires:` where a transport needs nothing the caller does not already
have. A hosted HTTP transport typically needs only the ability to make an
authenticated request, and declaring nothing is the accurate statement rather
than an omission.

- Agents SHOULD check declared requirements before attempting a transport.
- An unmet requirement is NOT a failure of the capability or the server. Agents
  MUST fall back to the next available transport rather than reporting the
  server unreachable.
- Declare only what the caller must supply. Dependencies the install step
  resolves on its own are not prerequisites.

Prerequisites are why a preferred transport is not always the right first
attempt. Before `requires:`, they were expressible only as prose in a `note:`
that no tool could act on, which forced `preferred-transport` to carry a meaning
it was never defined to have.

#### Declaring OAuth

`oauth:` is optional on `streamable_http` and `sse` transports. It declares that
the server accepts OAuth sign-in as defined by the MCP authorization
specification. Its value is the server's protected resource metadata URL
(RFC 9728), the same URL the server returns in the `resource_metadata`
parameter of its `401` `WWW-Authenticate` header.

```
### TRANSPORT (streamable_http)
url: https://yourapp.com/mcp/
auth: bearer ${YOURAPP_API_KEY}
oauth: https://yourapp.com/.well-known/oauth-protected-resource
```

A transport MAY declare `auth:`, `oauth:`, or both. When both are declared they
are alternatives, and either one is enough to connect.

- An agent that does not already hold the `auth:` secret, and can put a sign-in
  page in front of the person, SHOULD connect with OAuth.
- On a transport that also declares `oauth:`, the `auth:` secret is not a
  prerequisite. A tool that can complete OAuth MUST NOT require the user to
  supply the secret first.
- A transport that declares only `oauth:` needs no secret.

Without this field, a key was the only way to connect that a blueprint could
express. A server where a person connects by signing in, with no key to
create, copy, or paste, was described to every agent as a server that requires
a key, and an agent reading the blueprint would send the person to a settings
page to make one. The sign-in path was discoverable only by connecting and
receiving a `401`, which an agent that has already decided it needs a key does
not do.

#### Version References in install and args

`install:` and transport `args` SHOULD reference a package index or registry
rather than a single build artifact.

Most packaging ecosystems encode the version in the artifact filename — a Python
wheel is `{name}-{version}-{python}-{abi}-{platform}.whl` per PEP 427 — and the
installer parses that filename to determine what it is installing. A stable
alias built by renaming or redirecting to one artifact therefore cannot work.
`mypackage-latest.whl` fails version parsing before anything is downloaded, and
a redirect fails the same way, because the client is still left resolving a name
it cannot parse.

Point at whatever resolves versions in that ecosystem — a package index, a
registry — and let it choose the artifact:

```
install: uvx --index-url https://example.com/simple/ mypackage
```

Verify with the client that will actually run the command. An index or redirect
that answers `curl` with a 200 proves the bytes are reachable; it does not prove
an installer can resolve a version from them. Those are different failures and
only one of them is being tested.

Where a version must be pinned, treat every occurrence as a factual claim the
release process is responsible for updating. `install:`, transport `args`, and
any version stated elsewhere in the document drift independently, and a
blueprint advertising a build that no longer matches its own description fails
silently — the link resolves, the install succeeds, and the behaviour is not
what the document describes.

### 8.2 REQUIRED-SECRETS Sub-block

Declare every secret the server needs to operate. Tools use this to prompt
users for credentials before attempting to launch or connect.

A secret that is an alternative to OAuth on its transport (§8.1) is still
declared here. It is required only by callers that connect with it.

```
### REQUIRED-SECRETS
- <SECRET_NAME>:
    description: <what this secret is>
    obtain-at: <URL where the user can get it>
    format: <prefix or pattern — e.g. ic_live_*>
```

### 8.3 CLIENT-CONFIGS Sub-block (optional)

When an MCP server needs different setup instructions per client (Claude Code,
Cursor, VS Code, Windsurf, Zed, and others), don't inline every client's
config into the `## MCP` block — that's the fastest way to bloat a
multi-client server's blueprint. Index them the same way `## CAPABILITIES`
indexes tools: one line per client, pointing to a dedicated file.

```
### CLIENT-CONFIGS
<client-name>: <URL to a file with that client's full setup>
```

Each linked file contains the setup instructions for exactly one client —
nothing else. An agent automating setup, or a human following instructions
for their own IDE, fetches only the file that applies to them.

Linked client files SHOULD open with a `## CLIENT: <name>` header and end
with a `secret-storage:` line describing where that client keeps the
credential (a config file, an OS keychain, a CLI argument). This gives every
file the same shape regardless of which client it documents.

A client file MUST document every transport the server supports **that this
client supports** — not only the server's `preferred-transport`. A client file
that omits a working transport sends its reader to another client's file to
find the config that actually applies to them, which defeats the point of
splitting by client. Where a client supports more than one, lead with the one
that has the fewest prerequisites: a hosted HTTP endpoint needs a URL and a
key, while stdio needs a runtime installed at a compatible version.

Where a client reads config from more than one location, name the specific one
to use and say why. Project-level config files are typically committed to
version control; a file that tells a user to paste a live credential into one
is telling them to commit a secret.

Example (Imagcon, 10 client files, one line each in the index):

```
### CLIENT-CONFIGS
claude-code-cli: https://imagcon.app/blueprints/mcp-clients/claude-code-cli.txt
cursor: https://imagcon.app/blueprints/mcp-clients/cursor.txt
vscode-copilot: https://imagcon.app/blueprints/mcp-clients/vscode-copilot.txt
```

This is the same index-of-links idiom `## CAPABILITIES` establishes, applied
to a second case: content that varies per-reader and shouldn't be loaded by
every reader.

### 8.4 Full example

The examples in this section (and the CLIENT-CONFIGS example in §8.3) are
illustrative snapshots — they will drift from the live file over time, the
same way any frozen copy does.

Live reference: https://imagcon.app/blueprint.txt

```
## MCP
server: imagcon-mcp
preferred-transport: stdio
install: claude mcp add imagcon -- uvx imagcon-mcp --api-key <<api-key>>
auth: IMAGCON_API_KEY — user's Imagcon API key from account settings

### TRANSPORT (stdio)
command: uv
args: ["run", "imagcon-mcp", "--api-key", "${IMAGCON_API_KEY}"]
requires:
  - uv
  - python: ">=3.11,<3.13"

### TRANSPORT (streamable_http)
url: https://mcp.imagcon.app
auth: bearer ${IMAGCON_API_KEY}

### REQUIRED-SECRETS
- IMAGCON_API_KEY:
    description: Your Imagcon API key for MCP and API access
    obtain-at: https://imagcon.app/api-keys
    format: ic_live_*
```

A tool reading this block can:
- Pick a transport (stdio or streamable_http), skipping any whose `requires:`
  it cannot satisfy
- Know exactly how to launch or connect
- Identify which secrets are needed and where to get them
- Prompt the user for only the secrets that are missing

Individual capability blocks reference the tool name only, adding `server-ref:`
when the tool lives on a server declared in another blueprint (§8.6):

```
### MCP
tool: <tool-name>
```

### 8.5 Schema Precedence

Where a capability references a live machine-readable interface — an MCP tool,
an OpenAPI operation — precedence is divided:

- The **referenced interface** is normative for its own schema: parameter
  names, types, required flags, and response shape.
- The **blueprint** is normative for protocol metadata defined by this
  specification: `actor`, `scope`, `auth-required`, `permissions`, `effects`,
  `asks-first`, `refused-for`, `retrieval`, `next-step`, and the ACCESS hierarchy. A
  referenced interface does not declare these and cannot override them.

If the blueprint and the referenced interface disagree about the interface
itself, the interface takes precedence. Agents MUST resolve such a disagreement
in favour of the interface regardless of read order. Precedence was previously
undefined, which meant an agent encountering conflicting information could
follow whichever definition it processed last — a choice determined by the
runtime rather than by either document.

The corollary for publishers is the more important half:

- Declare the tool name and the parameters an agent needs in order to *decide*.
- Do NOT restate the full schema. A duplicated schema is a schema that drifts,
  and nothing fails loudly when it does — both documents keep serving 200.
- Prefer a pointer over a copy for anything the live interface already
  publishes in machine-readable form.

This rule is what makes it safe for a capability file to stay short. A
capability block that names a tool and stops is not underspecified — it is
correctly deferring.

### 8.6 Shared Servers

Several apps can be served by one MCP server. A suite whose apps share one
sign-in and one agent key is the common case. The server is declared once, in
one blueprint, and the others point at it.

#### Referencing a shared declaration

```
## MCP
ref: https://api.yoursuite.com/.well-known/blueprint.txt#mcp
```

Fragment resolution: `#mcp` designates the textual span from the line matching
`^\s*##\s+MCP\s*$` inclusive, until the next line matching `^\s*##\s+[A-Za-z]`
(exclusive) or EOF, the same rule as `#auth` (§7). The span includes the
block's `### TRANSPORT`, `### REQUIRED-SECRETS`, and `### CLIENT-CONFIGS`
sub-blocks.

- An `## MCP` block that carries `ref:` MUST contain nothing else. The
  referenced block is the whole declaration, and agents MUST NOT merge lines
  from the referencing block into it.
- The referenced block MUST be an inline declaration. Agents MUST NOT follow a
  reference found inside a referenced block.
- If the reference cannot be fetched or resolved, agents MUST treat MCP as
  unavailable for this blueprint and continue to the next ACCESS tier (§9).

Put the declaration in the blueprint published with the server, so the one
copy is maintained by whoever maintains the server.

Before this reference existed, a suite on one server repeated the same `## MCP`
block in every app's blueprint. Copies diverge with no error: every blueprint
keeps serving a well-formed block, and an agent that enters the suite through
the stale one is sent to a server the tools no longer live on. The no-merge
rule closes the same gap from the other side. A reference that allows local
additions is a partial copy, and it drifts the same way.

#### Which server a capability uses

A capability never carries an `## MCP` block of its own (§10). The server for
the tool in its `### MCP` block is resolved in this order:

1. If the `### MCP` block carries `server-ref:`, use the server that reference
   resolves to.
2. Otherwise, use the `## MCP` block of the blueprint the capability was read
   from. For a Format B capability file, that is the blueprint whose index
   linked the file.

```
### MCP
server-ref: https://api.yoursuite.com/.well-known/blueprint.txt#mcp
tool: create_invoice
```

`server-ref:` resolves exactly as an `## MCP` `ref:` does, with the same
fragment and the same rules. If it cannot be resolved, MCP is unavailable for
that capability only, and the agent continues to the capability's next tier
(§9). It is a pointer to the declaration, not a copy of it, so it does not
conflict with the rule that capability files do not repeat the MCP block.

A capability file linked from more than one blueprint SHOULD carry
`server-ref:`. Without it the file has no server of its own: its tool resolves
to whichever server the linking blueprint declares, and two blueprints that
declare different servers send the same call to two different places. No
single publisher can detect that, because each blueprint is consistent on its
own. The publisher of the file knows which server the tool is on, and a file
that says so is correct whichever index the agent arrived from.

`server-ref:` also lets one blueprint index tools on more than one server, for
example while tools move from an app's own server to a shared one. The
blueprint's `## MCP` block declares one server, and capability files whose
tools are on another carry `server-ref:` to it.

---

## 9. ACCESS Block

The `ACCESS` block declares the preferred hierarchy for agent interaction. Agents MUST attempt methods in order and stop at the first one available.

```
## ACCESS
preferred: mcp
fallback: api
last-resort: ui
```

| Value | Meaning |
|-------|---------|
| `mcp` | MCP tool definition available — use it |
| `api` | REST or GraphQL endpoint available |
| `ui` | Browser UI automation — only if no programmatic interface exists |

Only list methods that actually exist. An app with no backend API omits `fallback: api`. An app with no MCP server omits `preferred: mcp`. Do not declare a method that isn't implemented.

If a capability only supports one method, only that method appears in its definition. An agent encountering a missing method skips to the next available fallback.

### Tier evaluation rules

Agents MUST evaluate the ACCESS hierarchy in order and stop at the first available method:

1. If `preferred: mcp` is declared and an MCP server is reachable, use MCP. Do not attempt API or UI.
2. If `fallback: api` is declared and no MCP is available or reachable, use the API endpoint.
3. If `last-resort: ui` is declared and no programmatic interface is available, use UI automation.
4. If a declared method is missing from a specific capability block, skip to the next tier for that capability only.

**UI-only apps** (no API, no MCP):
```
## ACCESS
last-resort: ui
```

**API-only apps** (no MCP, no UI automation):
```
## ACCESS
preferred: api
```

Do not declare `preferred: mcp` or `fallback: api` as a placeholder. If the method does not exist, omit it.

---

## 10. CAPABILITIES Block

Two formats are valid. Choose based on app size. Both produce the same outcome
for agents — the difference is whether capabilities live inline or in separate
fetchable files.

---

### Format A — Inline (small apps)

All capabilities declared directly in `blueprint.txt`. Suitable for apps with
fewer than ~10 capabilities. This is the 10-minute version.

Each capability is declared independently. The capability describes **what** the
app can do; the invocation blocks describe **how** to do it.

```
## CAPABILITY: <capability-id>
description: <what this does for the user>
input:
  - name: <param-name>
    type: <string | number | file | boolean>
    required: <true | false>
    description: <what this param is>
output:
  - type: <file | json | redirect | confirmation>
    retrieval: <inline | url-public | url-signed | url-authenticated>
    description: <what the agent gets back>
next-step: <what the caller must do with the output to finish the task>
auth-required: <true | false>
scope: <read-only | form-submit | file-download | edit | account-modify | financial-transaction | destructive>
permissions:
  - <resource>: <read | write | delete>
effects:
  - <share | record-money | move-money | delete | settings | none>
asks-first: <always | never | method tokens>
refused-for: <method tokens>
constrained-by:
  - <capability-id>

### MCP
server-ref: <blueprint URL>#mcp
tool: <mcp-tool-name>

### API
method: <GET | POST | PUT | DELETE>
endpoint: <path>
body:
  <param>: <<variable>>
response:
  <field>: <type>

### UI
steps:
  1. NAVIGATE <path>
  2. INPUT [data-agent-id="<id>"] <<variable>>
  3. CLICK [data-agent-id="<id>"]
  4. WAIT [data-agent-id="<id>"] (max: <N>s)
  5. VERIFY <condition>
```

Only include the invocation blocks that actually exist. A capability with only
an API has no MCP or UI block.

#### Parameter Naming

`name:` under `input:` is the **literal wire name** of the parameter, exactly as
the target interface accepts it — the MCP tool's schema key, the JSON body
field, the query string key. Copy it verbatim. Never normalize it, never
convert it to kebab-case.

Kebab-case governs exactly two things: `<capability-id>` values and
`<<variable>>` names. It does not govern parameter names. Applying it to them
produces a blueprint that reads correctly and fails on every call:

```
input:
  - name: image-key       # WRONG — the tool's schema key is image_key
  - name: image_key       # correct
```

This failure is invisible at authoring time. The document looks well-formed, no
parser can catch it, and the agent that trusted the blueprint gets an
unknown-parameter error from the interface instead. Where a capability targets a
live schema (§8.5), implementers SHOULD validate `input.name` values against
that schema in CI — it is a mechanical check, and it is the only thing that
catches this class of drift.

**Where a capability has no programmatic interface.** If UI steps are the only
invocation path, there is no wire format and nothing to copy from. The author
names the inputs, and kebab-case is conventional — such names function as
variables (§12) rather than as parameters.

**Where a capability has both.** If a capability declares a programmatic
invocation block *and* UI steps, the wire name governs, and UI steps reference
the input by that same name verbatim. An input named `blueprint_url` is
`<<blueprint_url>>` in a step, never `<<blueprint-url>>`. One input carries one
name across every invocation path it supports.

This does not change `data-agent-id` values, which are selector identifiers
rather than parameters and remain kebab-case regardless. The two appear side by
side and are not the same kind of name:

```
INPUT [data-agent-id="blueprint-url-input"] <<blueprint_url>>
```

The normalization rule in §12 applies only to interpolating a variable *into* a
selector, and is unaffected by any of the above.

#### Output Retrieval

`retrieval` declares how the caller actually gets the output, which is not the
same question as what the output is. It is optional; omit it when the output is
returned directly.

| Value | Meaning |
|-------|---------|
| `inline` | The content is in the response body — no further request |
| `url-public` | A URL requiring no credential |
| `url-signed` | A pre-authorised URL carrying its own expiry — fetch with a plain GET, no header |
| `url-authenticated` | A URL requiring the caller to attach a credential on a second request |

`url-authenticated` is a declaration that the capability cannot be completed in
one hop. That is worth stating plainly because it is a common place for agent
flows to stall: many runtimes are sandboxed against putting a live credential
into an outbound request they construct themselves, so an agent can hold a valid
key, complete the call, receive a URL, and still be unable to retrieve the
result. Declaring it lets an agent detect that before it starts rather than
two-thirds of the way through.

Publishers SHOULD prefer `url-signed` over `url-authenticated` for generated
artifacts. A short-lived signed URL is retrievable by any client that can make a
GET, and it does not put a long-lived credential into a second request.

Where `retrieval` is `url-signed`, the output SHOULD also carry the field naming
its expiry so an agent can tell a stale URL from a broken one.

#### next-step

`next-step` declares what the caller must do with the output for the task to
actually be finished. It is optional, and should be omitted where receiving the
output *is* the completion.

It exists because `output` answers "what do I get back" and stops there, which
leaves a gap for any capability whose result is an input to work the agent still
has to do. A capability can return exactly the right archive and still leave the
task failed — files extracted to the wrong root, names changed on the way in, a
required snippet never inserted. Nothing in the capability declaration would
have caught it, because from the app's side the call succeeded.

```
next-step: Extract the archive into the project's static asset root. Do not
  rename files — the manifest references them by path. Insert the returned
  html_head value into the document <head>.
```

Two rules make it useful rather than decorative:

- **State it as an instruction to the caller, not a description of the output.**
  "Returns a ZIP of icons" is an `output` description. "Extract into the static
  asset root without renaming" is a next-step.
- **Where the app can supply a piece of what the caller would otherwise have to
  derive, supply it and say so.** If the app knows the exact markup, the exact
  config values, or the exact paths, emitting them turns an inference the agent
  might get wrong into a value it can paste. An agent reconstructing something
  the app already knows is a failure of the contract, not of the agent.

#### Cross-Cutting Constraints

`constrained-by` is an optional list of `<capability-id>` values naming other
capabilities that govern whether, or how often, this one can be invoked — a
credit balance, a plan tier, a rate limit, a quota.

```
## CAPABILITY: generate-icon-set
constrained-by:
  - check-credits
```

Each referenced id MUST exist in the same document's capability set — the index
in Format B, or the inline capabilities in Format A. Agents SHOULD resolve a
`constrained-by` reference before invoking a capability whose `scope` is
`financial-transaction`, and MAY resolve it for any capability.

**Declare the constraint once, reference it from the capabilities it governs.**
The referenced capability is where the limits actually live; every capability
subject to them carries a pointer, not a copy.

This is the same reasoning as §8.5 applied one level up. A free-tier limit
restated in a dozen capability files is a limit that will be correct in some of
them after the next pricing change, and nothing will fail loudly when it isn't.
A capability that reports the limit has the further advantage of being generated
rather than transcribed, so it answers with the caller's *actual* remaining
balance instead of a number that was true when the file was written.

Without this pattern, cross-cutting limits have nowhere correct to go. They end
up duplicated across capability files, or in a custom top-level block where no
agent will read them (§3.1) — which is the wrong turn this field exists to
prevent.

---

### Format B — Index (larger apps)

The root `blueprint.txt` declares a capability index. Each entry points to a
standalone capability file and declares the intended actor.

```
## CAPABILITIES
<capability-id>: <url> | <actor> | <description>
<capability-id>: <url> | <actor> | <description>
```

The third field is an optional one-line description. Publishers SHOULD include
it. Parsers MUST treat a two-field line as valid and the description as absent.

Example:

```
## CAPABILITIES
generate-icon-set: https://imagcon.app/blueprints/generate-icon-set.txt | mcp | Generate a full PWA icon set from a text description
generate-splash-screens: https://imagcon.app/blueprints/generate-splash-screens.txt | mcp | Generate iOS and Android splash screens from a text description
edit-image: https://imagcon.app/blueprints/edit-image.txt | human-only | Crop, draw on, and refine an image in the browser editor
check-credits: https://imagcon.app/blueprints/check-credits.txt | mcp | Read the account's remaining generation credits
purchase-credits: https://imagcon.app/blueprints/purchase-credits.txt | human-only | Buy additional credits via checkout
browse-inspiration: https://imagcon.app/blueprints/browse-inspiration.txt | ui | Browse the public gallery of generated images
```

#### Why the description field matters

Without it, the index gives an agent a capability id and an actor tag — enough
to rule out the wrong *actor*, but not enough to pick the right *capability*.
Faced with several plausible ids, the only way to find out which one matches the
task is to fetch them and read them, so fetching most of the index becomes the
rational strategy. The index stops being a routing table and becomes a directory
listing.

The cost shows up as an apparent verbosity problem — an agent reports that the
blueprint was too long, when what actually happened is that it was made to load
eight files to use one. One line per entry is what lets step 3 of the agent
behaviour below fetch exactly one file.

Keep descriptions short and task-phrased — what an agent would be trying to do,
in the words it would use. This is the text a discovery agent matches against.

#### Actor Values

| Actor | Meaning |
|-------|---------|
| `mcp` | Agent invokes via MCP tool — fetch the capability file for tool name and parameters |
| `api` | Agent invokes directly via HTTP — fetch the capability file for method, endpoint, and parameters |
| `ui` | Agent can automate via UI steps — fetch the capability file for step-by-step flow |
| `human-only` | Agent MUST NOT attempt this capability — intended for human users only |
| `x402` | Agent invokes via HTTP but must satisfy an x402 payment challenge — requires a funded wallet and on-chain signing capability, prerequisites a plain `api` caller does not have |

**Adding new actor values:** A new actor value is justified only when it names
a distinct class of caller with different prerequisites — not a transport or
implementation variant of an existing class. A payment-gated endpoint that
requires a funded wallet and signing capability (`x402`) is a different caller
class than a plain HTTP client (`api`). A tool that only runs via local stdio
versus one also available over hosted HTTP is still the same caller class
(`mcp`) — that distinction belongs in a prose note under the `## MCP` block,
not in the actor tag.

#### Rules for Format B

- Root blueprint MUST NOT contain inline `## CAPABILITY:` blocks when using
  Format B
- Each `url` MUST point to a publicly accessible plain text capability file
- Each capability file MUST contain exactly one `## CAPABILITY:` block using
  Format A syntax
- Capability files do NOT repeat IDENTITY, AUTH, or MCP blocks — those are
  declared once in the root blueprint and apply to all capabilities. A
  capability's `### MCP` block MAY name a server declared elsewhere with
  `server-ref:` (§8.6); a pointer is not a repeated block
- Agents MUST NOT fetch or attempt `human-only` capability files during task
  execution
- `human-only` capability files MAY exist for human developer reference but
  agents should treat the actor declaration as a hard stop
- `<capability-id>` MUST match `^[a-z0-9]+(-[a-z0-9]+)*$` (lowercase kebab-case)
- IDs MUST be unique across the index
- The description field, when present, MUST be a single line. Parsers MUST split
  each entry on the first two `|` characters only and treat the entire remainder
  of the line as the description

#### Agent behaviour with Format B

1. Read root blueprint — identify SUMMARY, AUTH, MCP, and CAPABILITIES index,
   following `ref:` where AUTH or MCP is a reference
2. Scan index for capabilities matching the task — filter out `human-only` entries
3. Fetch only the capability file(s) relevant to the task
4. Execute using the fetched capability's invocation blocks. An MCP tool is
   called on the server its `server-ref:` names, or on the root's server if it
   names none (§8.6)

An agent handling a PWA icon generation task fetches `generate-icon-set.txt`
only. It never loads `edit-image.txt` or `purchase-credits.txt`.

---

`<capability-id>` MUST match `^[a-z0-9]+(-[a-z0-9]+)*$` (lowercase kebab-case).
IDs MUST be unique within the document.

---

## 11. UI Step Actions

UI steps are a last resort. When UI steps are required, use `data-agent-id` attributes — not `id`, `class`, or CSS selectors.

`data-agent-id` is a dedicated agent contract attribute. It:
- Does not conflict with styling or JavaScript hooks
- Signals to developers that removing it breaks the blueprint
- Remains stable across visual refactors

```html
<button data-agent-id="generate-button">Generate</button>
```

Referencing it in a step:
```
CLICK [data-agent-id="generate-button"]
```

### Disambiguating Repeated Elements

Many UIs render the same interactive role multiple times — a resize button on
every card in a gallery, a delete button on every row in a table.
`data-agent-id` alone can't distinguish between them if the same role name
repeats across the list.

The RECOMMENDED pattern is a second attribute, `data-agent-key`, carrying the
instance identifier. `data-agent-id` stays a stable, static role name;
`data-agent-key` carries the dynamic value. Steps combine both in a compound
selector:

```html
<button data-agent-id="resize-button" data-agent-key="img_abc123">Resize</button>
```

```
CLICK [data-agent-id="resize-button"][data-agent-key="<<image-key>>"]
```

This keeps `data-agent-id` free of dynamic content entirely, which avoids the
selector normalization problem described in §12 — an attribute *value* has no
CSS-safety constraint, so nothing needs to be transliterated or stripped to
make it safe.

Agents obtain the key value either from a prior tool/API response (e.g. an
`image_key` returned by an earlier capability call) or by reading the
`data-agent-key` attribute directly off the relevant element in the DOM — for
example, reading it from a `data-agent-id="gallery-image-card"` element before
clicking that card's action button. If no key is available and the task
doesn't specify one, agents SHOULD default to the first matching element and
note the assumption.

Any step action MAY use a compound selector combining `data-agent-id` and
`data-agent-key` wherever a single `[data-agent-id="x"]` selector is shown
below.

### Available Step Actions

| Action | Syntax | Notes |
|--------|--------|-------|
| Navigate | `NAVIGATE <path>` | Waits for DOM ready |
| Input | `INPUT [data-agent-id="x"] <<var>>` | Fills a form field |
| Click | `CLICK [data-agent-id="x"]` | Clicks an element |
| Scroll | `SCROLL [data-agent-id="x"]` | Scrolls element into view before interacting |
| Wait | `WAIT [data-agent-id="x"] (max: Ns)` | Waits for element in DOM |
| Wait fixed | `WAIT <N>s` | Fixed delay — use sparingly |
| Select | `SELECT [data-agent-id="x"] "<option>"` | Dropdown selection |
| Upload | `UPLOAD [data-agent-id="x"] <<file-var>>` | File input |
| Assert auth | `ASSERT-AUTH` | Agent must be authenticated before this step |
| Verify | `VERIFY <condition>` | Flow fails if condition is false |
| Complete | `COMPLETE <description>` | Hand control to an external flow the agent cannot step through (e.g. Stripe checkout, Google OAuth popup, native OS dialog). The description tells the agent what the user must do. Flow resumes at the next step once the external interaction is finished. |

### VERIFY Conditions

```
VERIFY url == "/path"
VERIFY url contains "/path"
VERIFY selector_exists [data-agent-id="x"]
VERIFY selector_not_exists [data-agent-id="x"]
VERIFY file_type == ".zip"
VERIFY text_contains [data-agent-id="x"] "string"
VERIFY value starts_with "prefix"
VERIFY attribute_changed [data-agent-id="x"] "src"
VERIFY http_status == 200
```

`url contains` is preferred over `url ==` for SPAs where query strings or hash fragments may be appended to the path.

`value starts_with` checks that the text content or value of the most recently interacted element begins with the given string — useful for verifying generated keys or tokens.

`attribute_changed` checks that a named attribute on an element has a different value than it did when the step began — useful for confirming an image or resource has been replaced.

---

## 12. Variables

Variables are written `<<variable-name>>` and resolved at runtime from user context, prior conversation, or by prompting the user.

Standard variable names:

| Variable | Meaning |
|----------|---------|
| `<<user-email>>` | User's email address |
| `<<user-password>>` | User's password (never logged or stored by agent) |
| `<<app-name>>` | Name of the app or project |
| `<<app-description>>` | Short description of the app |
| `<<file-path>>` | A local file the user provides |
| `<<api-key>>` | An API key from the user |

### Variable Normalization in Selectors (legacy pattern)

For repeated elements, prefer `data-agent-key` (§11) over interpolating a
variable directly into `data-agent-id` — it avoids the entire normalization
problem this section exists to solve. This pattern remains valid for existing
implementations and for cases where the id itself is inherently unique and
meaningful on its own, but new blueprints SHOULD use the compound-selector
pattern instead. It may be deprecated in a future major version.

Variables may be interpolated inside `data-agent-id` values to target dynamic elements:

```
CLICK [data-agent-id="habit-<<habit-name>>-complete"]
```

When a variable is used inside a selector, implementers MUST normalize the resolved value before constructing the attribute string. The normalization rule is:

1. Convert to lowercase
2. Replace spaces with hyphens
3. Strip all characters except alphanumeric and hyphens

Examples:

| Raw value | Normalized |
|-----------|-----------|
| `Drink Water` | `drink-water` |
| `Drink water (8oz)` | `drink-water-8oz` |
| `Morning Run 5km` | `morning-run-5km` |
| `読書` | `(strip — empty result, see below)` |

App developers rendering dynamic `data-agent-id` values in HTML MUST apply the same normalization to ensure selectors match at runtime. Both sides of the contract must normalize identically or the selector will silently fail.

If normalisation produces an empty segment, agents MUST NOT attempt to construct
or match the selector. App authors MUST instead emit a stable opaque id
(e.g. UUID or numeric row id) in the HTML attribute and reference that literal
value in the blueprint step. Silent failure from an empty dynamic selector is
not acceptable.

---

## 13. TIMING Block

The `## TIMING` block is optional. It declares real-world observed wait maximums
for operations that have variable execution times — AI generation, file processing,
external API calls. Agents use these values to set appropriate `WAIT` maximums
rather than guessing or using fixed values.

```
## TIMING
# Format: <operation-label>: <observed-range> — use max: <N>s
ai-image-generation: 15–45s — use max: 60s
ai-image-refinement: 20–90s — use max: 120s
file-processing: 5–15s — use max: 30s
file-upload: 2–5s — use max: 15s
```

Values MUST reflect real-world observations, not aspirational targets. Include
the observed range as a comment so implementers understand the variability.
Agents MUST use the declared maximum in `WAIT` steps for the corresponding
operation type.

Place `## TIMING` after `## ACCESS` and before `## CAPABILITIES`.

---

## 14. Scope Values

Scope declares the highest-risk operation a capability performs. Agents MUST NOT exceed declared scope. Agents MUST prompt the user for confirmation before executing `financial-transaction` or `destructive` scope.

| Scope | Permits |
|-------|---------|
| `read-only` | Navigation and observation only |
| `form-submit` | Fill and submit forms |
| `file-download` | Trigger a file download |
| `edit` | Modify existing content — crop, draw, annotate, refine. Does not submit a form or download a file. |
| `account-modify` | Change account settings or profile |
| `financial-transaction` | Payment, billing, subscription, or any in-app purchase |
| `destructive` | Delete or permanently modify data |

Use `financial-transaction` for any capability that initiates a payment or purchase — including in-app credit purchases. Do not invent scope values outside this list.

### 14.1 Effects

`effects` is an optional list naming what a capability does that reaches
beyond its own form. Scope is one value for the highest risk; `effects` names
each kind of consequence, so that two capabilities with the same consequence
can be recognised as the same thing whatever they are called.

```
effects:
  - share
  - record-money
```

| Effect | Meaning |
|--------|---------|
| `share` | Sends content to anyone outside the account, or makes it reachable by them: email, message, a webhook to another party, a public or unlisted link |
| `record-money` | Creates, changes, or removes a record of money, such as a payment received, an expense, or a journal entry. No funds move. |
| `move-money` | Moves funds or commits the account to a charge |
| `delete` | Removes data, including moving it to a bin it can be restored from for a time |
| `settings` | Changes how the account or app behaves: settings, preferences, roles, connected access |
| `none` | Has none of the effects above |

- `effects` does not replace `scope`. A capability with `move-money` MUST
  declare `scope: financial-transaction`. A capability with `delete` MUST
  declare `scope: destructive`, or `financial-transaction` if it also moves
  money.
- These requirements run one way. `scope: destructive` does not require a
  `delete` effect: a capability that permanently changes data but keeps the
  record, such as voiding an invoice, declares the effects it does have, for
  example `record-money`, with `scope: destructive`.
- Absent `effects` means the publisher has not said. Agents MUST NOT read an
  absent field as `none`.
- `none` MUST NOT be combined with another value.
- Do not invent effect values outside this list.

Scope could not express that two capabilities have the same consequence. In
one live implementation, sharing an invoice by email waited for the owner's
approval, while sharing the same invoice by link went out at once and marked
it sent. Both capabilities declared `scope: form-submit`, which is accurate
and hides the problem: nothing in the blueprint showed that both reach a
customer. With `effects`, both declare `share`, and §14.2 requires them to
carry the same gate.

`share` covers links as well as messages on purpose. Making something
reachable by link and sending it are different mechanisms with the same
consequence, and a gate drawn between them is the gap above.

### 14.2 Approval Gates

`asks-first` declares that an agent may invoke a capability, but the call
waits for a person's approval before it takes effect.

```
asks-first: oauth
```

| Value | Meaning |
|-------|---------|
| `always` | Every agent call waits for approval |
| `never` | No agent call waits for approval |
| one or more §7 `method` tokens, comma-separated | Calls made over a connection authenticated by a listed method wait; calls over other methods do not. `oauth` matches every OAuth sign-in, including `oauth-google`, `oauth-github`, and `oauth-microsoft`. The §7 token `none` is not allowed here; write `never` for no gate. |

The method list exists because the same capability is often gated by how the
agent connected. A connection a person approved by signing in may ask first
before recording a payment, while an API key the account owner made themselves
does not. Without the list, that difference could only be written as prose.

`asks-first` is distinct from the `human-only` actor (§10). A `human-only`
capability is one an agent MUST NOT attempt at all. An `asks-first`
capability is one an agent may start, and a person finishes by approving it.

`asks-first` declares the gate that a new connection meets with default
permissions under the account's default settings. Many gates also depend on
who the caller is or on settings the account can change: a business may let
shares go out without approval, or a member with full access may run what a
new connection waits for. The publisher declares the default; the server's
answer at call time decides. An agent MUST be prepared for any call to wait
for approval, whatever `asks-first` declares, including `never`.

The server enforces the gate; this field declares it so an agent can know
before calling. Agents:

- MUST NOT treat a call that is waiting for approval as completed, and MUST
  tell the person it is waiting.
- MUST NOT approve the request themselves.
- MUST NOT invoke a different capability with the same effects to get a
  result the gate held back.

`asks-first` does not change the scope rule above. An agent still confirms
with the user before a `financial-transaction` or `destructive` capability,
whether or not the server also asks.

**Gates follow effects.** Within one blueprint, including the capability files
its index links, a gate MUST NOT be looser for a capability than for another
whose effects it includes:

> If every effect of capability B is also an effect of capability A, then A's
> gate MUST cover every connection that B's covers.

`always` covers every connection, a method list covers the methods it names,
and `never` covers none. A connection a capability refuses (§14.3) also counts
as covered, because refusing a call is stricter than asking before it: a
capability covers the methods in its `asks-first` and its `refused-for`
together. Two capabilities with the same effects therefore cover the same
connections, and a new capability that reaches an existing effect covers at
least what that effect's other capabilities cover. The rule checks that no
connection reaches an effect without a person when another capability holds
that effect back over the same connection; it does not require a connection
refused by one capability to be refused, rather than asked, by another. The
rule applies only between capabilities that
both declare `asks-first` and both declare `effects` other than `none`. It is
stated so a linter can check it across an index without judging what any
capability does.

`none` is excluded because it is a declaration that no listed effect applies,
not an effect. Without the exclusion, every `none` capability would have to
share one gate, and a capability gated for a reason outside the list, such as
starting an expensive job, would force the same gate onto every read.

A capability that does not declare `asks-first` is outside the rule, because
an absent field means the publisher has not said. Linters SHOULD report each
capability that declares `effects` other than `none` but no `asks-first`, so
that leaving the field out is visible rather than a way past the rule.

### 14.3 Refused Connections

`refused-for` declares the connections over which the server refuses a
capability outright: the call neither runs nor waits for approval.

```
asks-first: never
refused-for: oauth
```

This capability is refused over any OAuth sign-in and runs without approval
over every other connection. The value is one or more §7 `method` tokens, comma-separated, matched as in
`asks-first`: `oauth` matches every OAuth sign-in. The §7 token `none` is not
allowed. Absent `refused-for` means the publisher has not said which
connections, if any, are refused.

A connection MUST NOT be matched by both `asks-first` and `refused-for` on the
same capability (expand `oauth` to every OAuth method before comparing, so
`asks-first: oauth` with `refused-for: oauth-google` is not allowed), and `refused-for` MUST NOT be combined with `asks-first: always`.
A capability refused over every method an agent could use is better declared
with the `human-only` actor (§10).

Like `asks-first`, `refused-for` declares the default for a new connection
under default settings; the server's answer at call time decides. Agents
SHOULD NOT call a capability over a connection it declares refused. A refusal
from the server is final: agents MUST NOT retry it over the same connection,
and MUST NOT invoke a different capability with the same effects to get the
result the refusal withheld. When the person wants the action done, the agent
tells them it needs a different connection or must be done by a person.

`asks-first` alone could not express this. `never` would claim the call runs
freely, and leaving `asks-first` out says nothing at all. A connection that a
person approved by signing in is commonly refused settings changes, voids,
and changes to who can do what, while an API key the owner made is allowed
them.

---

## 15. Permission Values

The optional `permissions` field declares what data resources a capability accesses and at what level. `scope` declares how risky the operation is — `permissions` declares what data it touches. Both together give an agent everything it needs to make an informed decision before connecting.

```
permissions:
  - <resource>: <read | write | delete>
```

| Resource | Meaning |
|----------|---------|
| `profile` | User profile data — name, email, avatar |
| `files` | User files or documents |
| `billing` | Payment methods, invoices, subscription data |
| `account` | Account settings and preferences |
| `contacts` | User contacts or address book |
| `calendar` | Calendar events |
| `data` | App-specific user data (general) |

Access levels: `read`, `write`, `delete`

Example:

```
## CAPABILITY: export-expenses
auth-required: true
scope: file-download
permissions:
  - data: read
  - files: write
```

Agents MUST surface declared permissions to the user before executing any capability with `write`, `delete`, or `billing` permissions.

`permissions` is optional. Omit it when the capability accesses no user data beyond what auth already covers.

Do not invent resource tokens outside this list.

---

## 16. Relationship to Other Standards

| Standard | Purpose | Blueprint's role |
|----------|---------|-----------------|
| `llms.txt` | Describes content for AI crawlers | Blueprint describes actions — `llms.txt` points to it |
| `robots.txt` | Crawler access control | Blueprint declares agent scope permissions |
| `sitemap.xml` | Page discovery | Blueprint declares capability discovery |
| MCP Tool Definitions | Structured tool calls for LLM agents | Blueprint names the tool and defers to its live schema (§8.5) |
| OpenAPI | REST API documentation | Blueprint covers UI and non-REST interactions; links to OpenAPI for APIs |

---

## 17. Parsing and Error Handling

- Parsers SHOULD recover block-by-block; a malformed capability MUST NOT
  invalidate unrelated capabilities in the same document.
- Unknown `VERIFY` predicates SHOULD fail closed: abort the flow and surface
  the unrecognised condition to the user rather than silently continuing.
- On major version incompatibility (agent's supported major < the MAJOR of the
  document's `# Protocol` field), agents MUST warn the user before executing any
  steps. A document without `# Protocol` has no declared protocol version, and
  this check does not apply (§4).

---

## 18. Versioning

Blueprint follows [Semantic Versioning](https://semver.org/).

- **MAJOR** — breaking changes to required fields or action verb set
- **MINOR** — new optional fields or new verbs added
- **PATCH** — clarifications and corrections

These rules version this specification. A document declares which version it
follows in its `# Protocol` header field (§4), not in `# Version`.

Agents encountering a `# Protocol` major version higher than their supported version MUST warn the user before executing any flow.

---

*Blueprint Protocol is an open standard. Use it, fork it, contribute examples via pull request.*
