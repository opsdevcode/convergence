# Convergence v0.9.0-research.2 — Research Snapshot

**GitHub pre-release. Same methodology as v0.9. Not a version bump.**

This tag is a bookmark of the Convergence documents at one point in time.
You can read it without already knowing the project's internal vocabulary.

## What this snapshot is

**Convergence** is an emerging methodology for designing software delivery
as one engineering system instead of a chain of tickets, queues, and
org-chart handoffs. Specialists stay specialists. The claim is that
unnecessary routing should shrink, not that expertise should.

The public body of work is still in **v0.9 community review**. That is the
methodology stage. The conceptual core (definitions, six principles, and
the conceptual model) was frozen earlier, at v0.1, unless a contradiction
is found.

`v0.9.0-research.2` is the **second research snapshot** of that same v0.9
corpus. The first was
[v0.9.0-research.1](https://github.com/opsdevcode/convergence/releases/tag/v0.9.0-research.1).
A research snapshot records extra research drafts and status notes. It
does **not** mean the methodology moved forward.

Read the version number this way:

| Piece | Meaning |
| --- | --- |
| `v0.9` | Roadmap stage: community review of the public documents |
| `v0.9.0` | Same methodology baseline as research.1 |
| `-research.2` | Second research bookmark against that baseline |

This is a GitHub **pre-release**. GitHub will not treat it as the
repository's Latest release.

## What changed since research.1

The methodology text did not change. Three commits landed on `main` after
`v0.9.0-research.1` (`760622e`). Only one of them is research content.

1. **A research note about handoffs** (PR #24, `42c6d1e`)
   File: [`drafts/research/handoff-properties-and-bounded-decisions.md`](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/drafts/research/handoff-properties-and-bounded-decisions.md)

   Everyday version of the question: when work moves from one group to
   another, the handoff may be doing two jobs at once. It moves the work,
   and it may also carry things that actually matter—judgment, authority,
   constraints, context. Before someone removes, encodes, or automates
   that handoff, can those carried properties be named so the useful ones
   survive?

   That question is still a **hypothesis**. It is not a new principle.
   Paper analysis was not enough to add new boxes to the conceptual model,
   a required evidence checklist, or a universal form for human decisions.
   Some of the distinctions may still collapse into ideas the public docs
   already have: which friction is accidental versus intentional, how the
   system observes itself, and who holds authority versus who executes.

2. **A map of research vs methodology** (PR #25, this snapshot's own
   record, `0caa59e`)
   Files: [`drafts/research/README.md`](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/drafts/research/README.md),
   [`drafts/research/research-status.md`](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/drafts/research/research-status.md),
   and these notes.

   These files exist so a new reader can see what is established, what is
   still research, and what was rejected—without having to infer it from
   jargon.

3. **How this repo publishes tags** (PR #26, `650cdea`)
   Repo-process files only (`opsdevcode-release.json` and a workflow). Not
   methodology, and not research findings.

## What did not change

Methodology stage is still **v0.9**. The frozen core is still the v0.1
conceptual core. Unchanged:

- Definitions of Convergence and Converged Engineering
- The six Major Principles
- The conceptual model (intent → capability → how it is consumed and how
  it is fulfilled → outcome → learning)
- Capability definitions
- Architecture guidance
- The initial five-move application method (how to try the work, not what
  Convergence is)
- Canonical terminology
- Practitioner-validation protocol v1 and its harness (still frozen;
  still unexecuted)
- Roadmap stage: still v0.9 community review

If you already treated `v0.9.0-research.1` as the public methodology, you
are looking at the same methodology here.

## What this is not

- **Not validation complete.** Nobody has run the practitioner study.
  Protocol v1 is a frozen kit in the tree; the session record is still
  blank. A GitHub Release is a historical bookmark. It is not evidence
  that Convergence works.
- **Not v0.9.1, v0.10, or v1.0.** Those numbers would mean the
  methodology itself changed. It did not. The `-research.2` suffix is a
  research increment on the same v0.9.0 baseline.
- **Not a product.** This snapshot is documents. It is not software you
  install, not a platform, and not Mint, SpecMint, or any other
  implementation. Convergence stays implementation-neutral. Tools that
  may apply related ideas live elsewhere and are not part of this tag.
- **Not a standard, certification, or replacement** for Product Operating
  Model thinking, Team Topologies, Platform Engineering, DORA, DevOps,
  SRE, Lean, or systems engineering.
- **Not a new identity** for Convergence, and not "Intent as Code."

## Who it is for

- People who need a dated point they can cite or compare, including
  reviewers who have **not** been living in this repository.
- Practitioners who already reason across specialties (architects,
  staff/principal engineers, platform, reliability, security, and
  engineering leadership) and want the public corpus plus the current
  research questions.

It is not aimed at anyone looking for a packaged product, a training
badge, or a mandate to adopt new vocabulary.

## How to read it

Read the public methodology first, then the research layer. Do not reverse
that order, and do not treat research phrases as doctrine.

1. **The methodology (unchanged):** start at the
   [README](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/README.md).
   Foundations, principles, and capabilities are still v0.9.
2. **The map for this snapshot:**
   [research index](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/drafts/research/README.md)
   and
   [research status](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/drafts/research/research-status.md).
3. **The one new research question:**
   [handoff properties and bounded decisions](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/drafts/research/handoff-properties-and-bounded-decisions.md).
   Every term that appears only there is research-only unless the public
   docs already use it.
4. **The unused validation kit:**
   [practitioner validation protocol v1](https://github.com/opsdevcode/convergence/blob/v0.9.0-research.2/drafts/research/practitioner-validation-protocol-v1.md).
   Presence of the protocol is not results.

A version number in this repository names a document state. It does not
imply software compatibility or maturity beyond the documents themselves.
