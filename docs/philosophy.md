# The R2 philosophy

> Status: living draft. R2 is built as we go, so this document evolves with use.

R2 is a way of developing software with Claude. It aims for a cohesive end
product that can be tested easily and repeatably, and for rapid iteration.

## 1. Principles

1. **Few authored truths, everything else derived.** People author a small set of
   sources of truth. Code, tests, docs and design are derived from them, and Claude
   does most of the deriving.
2. **Everything traces.** Every artifact traces back to the truths that justify it.
   Anything that cannot be traced either should not exist or reveals a missing truth.
3. **Truths are verifiable.** Each rule and requirement is written so that it can be
   checked. Tests are the executable form of the truths, not an afterthought.
4. **Change the truth first.** Iteration starts by changing a truth, then tracing which
   units it touches, then reworking and re-testing only those.
5. **Minimum rework, minimum re-testing.** Work is built in units with stable
   contracts, so a change has a small, computable blast radius.
6. **Resist disintegration.** Systems rarely fail all at once; they decay through
   private workarounds, one-off exceptions and local infrastructure. R2 routes every
   such pressure back to the estate (a rule review, an infrastructure request)
   rather than letting projects drift apart quietly.
7. **Code is an intermediate form.** Nobody runs the code they write: C# becomes
   bytecode, bytecode becomes machine code. Source code is one more translation
   step between the truths and the running system. The behaviour of the system is
   asserted by testing against the truths, not by reading internals. What is not
   asserted is not guaranteed.

## 2. Sources of truth

The name stays R2: Rules and Requirements are the two Rs. Infrastructure is a
third, supporting truth owned by the estate.

| Truth | Scope | Says | Owned by |
|---|---|---|---|
| **Rules** | Estate-wide, outside any one project | How anything in the estate must behave (security, logging, accessibility, conventions) | The estate |
| **Requirements** | One project | What this project does, for whom, and how well | The project |
| **Infrastructure** | Estate-wide | What the software runs on and the contracts it provides | The estate |

Rules and Infrastructure both belong to the estate; Requirements belong to the
project. A project consumes infrastructure through its contracts. When a project
needs something the estate does not yet provide, that need is stated as a
request to the estate, not built privately by the project. This is deliberate:
it prevents the slow disintegration of the system.

Other design decisions (for example a choice of library or pattern) are **derived**:
recorded, and traced back to the truths that justify them, but not truths themselves.

### Precedence and exceptions

A rule change ripples across the estate; an exception does not. But exceptions
accumulate, and an estate full of them has no rules. So:

- Rules win over requirements by default.
- An exception is allowed but deliberately costly: recorded, owned, justified,
  and time-boxed, with a review date.
- Every exception is a signal that either the project or the rule is wrong.
  Repeated exceptions to the same rule trigger a review of that rule.
- Rules can state their own scope and conditions, so legitimate variation lives
  inside the rule rather than in a pile of exceptions.

### Writing truths

Because nobody reads the code, a truth is the only place a promise can live.
A good truth is:

1. **Atomic.** One assertion, so it traces to one owner and fails one test.
2. **Observable.** Stated at a boundary (the system or a unit's contract), never in
   terms of internals.
3. **Measurable.** No vague words such as "fast" or "user friendly".
4. **Proven by examples.** Concrete cases that become tests directly.
5. **Explicit about what must not happen.** Negative truths are written down,
   or they are not guaranteed.
6. **Justified.** It carries its rationale, so exceptions, conflicts and rule
   reviews can be judged later.

Each truth records: ID, version, status (draft, accepted, retired), owner,
statement, rationale, scope, examples, accepted limits, verification method
(behavioural test, bench test, automated analysis, or rarely manual) and links
(depends on, supersedes).

- **Rules** are universal constraints with a stated scope.
- **Requirements** say what the project does, for whom, and how well.
- **Infrastructure** truths are contracts: what is guaranteed, and its limits.

**Defaults and tightening.** A rule may set a default that requirements can
**tighten but never loosen**. Loosening a rule is an exception.

**Where truths live.** Truths are text, versioned in git. Requirements live in the
project repository; Rules and Infrastructure live in an estate repository.

**The form of a truth.** A truth is a plain statement, proven by an example table,
plus invariants where they apply. (Given/When/Then is deliberately not used.)

> **REQ-ORD-014 v2: Order total includes GST**
> The checkout total is the sum of line prices plus GST at the current rate.
>
> | Cart (ex GST) | GST rate | Total |
> |---|---|---|
> | $100.00 | 10% | $110.00 |
> | $0.00 | 10% | $0.00 |
> | $33.33 | 10% | $36.66 |
>
> **Always:** the total equals the sum of line prices plus GST.
> **Never:** the total is negative.
> **Never:** GST is applied more than once to a line.

- **Statement:** one plain sentence. No ceremony.
- **Example table:** inputs, then the expected result. One row is one case, and
  maps directly to one row of a parameterised test.
- **Always / Never:** invariants. Each line is a logical condition about a single
  instance; the heading supplies the "for every instance". *Always* lists conditions
  that must be true of every instance; *Never* lists conditions that must be false
  of every instance. Read each line in long form to check it: "It should
  *always* / *never* be the case that <condition>." The condition itself never contains "always" or "never",
  and is written positively, to avoid double negatives. Invariants map to
  property-based tests.
- Where behaviour depends on a sequence, the table gains a starting-state column,
  or the truth becomes a short numbered sequence.
- An example's input can be a file, such as a recorded log. Ideally the table
  itself is machine-readable data that the tests read, so the truth's table
  and the test's cases can't drift apart.
- **Accepted limits:** imperfections the owner has agreed to live with, written
  down so they are judged once and not reported as defects again.

**Accuracy and agreement.** Two kinds of truth are worth keeping apart:

- An **accuracy** truth compares the system with the real world, so it has a
  tolerance ("within 5% of the true distance").
- An **agreement** truth compares implementations with each other, so it is
  exact ("the logger and the app give the same distance to the metre").

A test asserts one kind or the other, so that a failure points at one truth.

**Terms.** Truths in one area often share words ("segment", "anchor"). Each set
of truths defines its terms once, in one place, and the truths use them.

## 3. Derivation and traceability

- Every rule, requirement and infrastructure contract has a stable identifier
  and a version.
- Each unit declares which requirements it owns, which rules apply to it, and which
  infrastructure contracts and other units it depends on.
- Each test declares which truth it verifies, down to the example row or
  Always/Never line. A truth with no test is unverified; a test with no truth is
  suspect.
- Exceptions and library workarounds are part of the graph too, linked to the rule
  or library version they depart from, so they are found whenever that rule or
  library changes.
- The links form a graph: truths to units to tests, plus units to units. From any
  changed truth, the graph gives the exact set of units to rework and tests to
  re-run.
- Only accepted truths are built against. Drafts are visible but drive nothing.

## 4. Units

A unit is a **module**: a cohesive piece of software behind a stable interface
(its contract). It lives either inside an application or in a shared library.
Units are sized and shaped for **reuse and minimal testing**.

- A unit owns a cohesive set of requirements. Ideally each requirement is owned by
  one unit, which keeps tracing simple.
- **Shared truths.** Sometimes the same behaviour must exist in several units,
  often in different languages (firmware, phone app, a reference
  implementation). The truth is written once, with one example table, and every
  implementing unit is tested against that same table. An agreement truth then
  requires the implementations to match each other.
- Dependencies between units are explicit, forming a graph.
- Contracts are designed first and change rarely; internals change freely.
- Requirements that genuinely span several units (for example an end-to-end
  performance target) are owned and tested at the integration level, not forced
  into one unit.

**Sizing.** A unit is the smallest piece that owns
a coherent set of requirements behind one contract and is worth reusing or testing
on its own. Signs a unit is too large: a typical change re-tests requirements that
did not change, or its requirements have different owners or rates of change.
Signs it is too small: its contract changes whenever a neighbour's does, or it
cannot be meaningfully tested without its neighbours.

### Libraries

Library units are reused across projects, so a change to one ripples to every
consumer. Library changes are therefore considered carefully and happen
deliberately, which introduces planned lulls in development rather than constant
churn.

When a project hits a problem in a library, the first move is to **fix it in the
project**, not in the library. That local fix is a **library workaround**, handled
like a rule exception:

- It is recorded and traced to the library and version it works around, so it
  can always be found.
- When the library is next updated, every workaround against it is found through
  the trace, the fix is folded into the library where it belongs, and the local
  workarounds are removed.
- Repeated workarounds against the same library are a signal to schedule a
  library change.

This keeps development moving without letting local fixes quietly become
permanent, in line with the principle of resisting disintegration.

## 5. Verification

- Verification targets observable behaviour against the truths. Internals are not
  reviewed by people.
- Rules produce estate-wide checks, written once and reused in every project.
  Some rules (for example security) are checked by automated analysis of the code
  rather than by behaviour alone; that is still a machine check, not human review.
- Because internals are not read, the tests carry the guarantee. Tests are derived
  from the truths independently of the implementation, and their strength is
  itself checked (for example by mutation testing), so that code and tests cannot
  quietly agree on the same mistake.
- Requirements produce unit tests against each unit's contract, plus tests for
  behaviour that spans units.
- When something changes, re-test the changed unit, plus any unit whose dependency
  contracts changed. Units whose contracts are untouched are not re-tested.

### Devices and the bench

Some software runs on devices that work on their own, away from any computer:
firmware, a phone app. Much of their behaviour only shows on the real device.
R2 handles this through both estate truths:

- **A rule** requires every device to offer a test interface over USB: identify
  the build, inspect its state, read what it stored, capture its screen and
  restart it, using the same build that is released.
- **Infrastructure** provides the **test bench**: the PC, cables and tools
  that drive those interfaces, with a contract saying what a test can and can't
  do.

A truth checked this way is verified by a **bench test**: automated and
repeatable, but needing the device plugged in. Manual checks are the last
resort. When a truth can only be checked by hand, that is a request to the
estate to extend the bench (for example, to inject button presses), not a
reason to accept a manual check for ever.

## 6. The iteration loop

1. **Change a truth.** A requirement is drafted (often by Claude from conversation)
   and accepted by its owner, or a rule or infrastructure contract changes in the
   estate.
2. **Trace.** Walk the graph to find the affected units, and whether any unit
   contract has to change.
3. **Rework.** Change unit internals where possible. A contract change widens the
   blast radius to dependants, so it is a deliberate, visible decision.
4. **Re-test.** Run the tests for the changed truths and the affected units only,
   plus integration tests for any cross-unit requirements touched.
5. **Release.** Everything traced is green, and the truths and code agree.
6. **Tidy.** Any exceptions or workarounds the change touched are reviewed:
   expired, folded in, or renewed deliberately.

An estate change (rule or infrastructure) runs the same loop across every project
that depends on it.

## 7. Roles

People decide; Claude derives. Human attention goes to the truths and to whether
the tests genuinely assert them, not to reading code.

**Estate owner** (architecture or platform)
- Authors and versions the Rules and the Infrastructure contracts.
- Owns shared libraries and schedules library changes.
- Approves exceptions, runs rule reviews, and handles infrastructure requests.

**Project owner**
- Authors the Requirements and sets priorities.
- Approves changes to unit contracts within the project.
- Requests exceptions and infrastructure from the estate.

**Claude**
- Derives everything else: unit design and contracts (as proposals), code, tests,
  trace links and docs.
- Runs the iteration loop: traces a change, reports its blast radius, reworks and
  re-tests.
- Polices integrity: flags code without a truth, truths without tests, conflicts
  between requirements and rules, and stale exceptions or workarounds.
- Drafts requirements from conversation, and exception and workaround records,
  for people to review and accept.
- Never changes a truth on its own. It may propose; only a person accepts.

**Where people review**, most scrutiny first:
1. Changes to truths.
2. Contract and library changes.
3. Exceptions and workarounds.
4. That each test genuinely asserts its truth.

Unit internals are not reviewed by people (see principle 7).

The estate owner and project owner are separate roles even when one person holds
both. Switching hats is deliberate, so that approving your own exception or
infrastructure request is a conscious estate decision, not a project shortcut.

Claude may draft requirements (and proposed rules) from conversation. A draft is
not a truth until the owning person has reviewed and accepted it.

## 8. Glossary

- **Estate:** the whole set of systems and projects that share one set of Rules.
- **Unit:** a module behind a stable contract.
- **Contract:** a unit's interface and the guarantees it makes.
- **Exception:** a recorded, time-boxed permission for a project to depart from a rule.
- **Library workaround:** a recorded, traceable fix made in a project for a problem in a library, removed when the library is updated.
- **Shared truth:** one truth implemented by several units, all tested against the same examples.
- **Accuracy truth / agreement truth:** a truth judged against the real world with a tolerance, or between implementations exactly.
- **Accepted limit:** an imperfection the truth's owner has agreed to, recorded with the truth.
- **Test bench:** estate infrastructure that drives devices over USB for bench tests.
