# The R2 philosophy (draft)

> Status: early draft, under discussion. Sections marked **Open** are not agreed yet.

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
requirement on the estate's infrastructure, not built privately by the project.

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

## 3. Derivation and traceability

_To be written: how each artifact links back to the truths, and how a change to a
truth finds everything affected._

## 4. Units

A unit is a **module**: a cohesive piece of software behind a stable interface
(its contract).

- A unit owns a cohesive set of requirements. Ideally each requirement is owned by
  one unit, which keeps tracing simple.
- Dependencies between units are explicit, forming a graph.
- Contracts are designed first and change rarely; internals change freely.

- Requirements that genuinely span several units (for example an end-to-end
  performance target) are owned and tested at the integration level, not forced
  into one unit.

**Open:** sizing heuristics for units.

## 5. Verification

- Rules produce estate-wide checks, written once and reused in every project.
- Requirements produce unit tests against each unit's contract, plus tests for
  behaviour that spans units.
- When something changes, re-test the changed unit, plus any unit whose dependency
  contracts changed. Units whose contracts are untouched are not re-tested.

## 6. The iteration loop

_To be written: truth changes, trace, rework, re-test, release._

## 7. Roles

_To be written: what people own, what Claude derives, and where people review._

## 8. Glossary

- **Estate:** the whole set of systems and projects that share one set of Rules.
- **Unit:** a module behind a stable contract.
- **Contract:** a unit's interface and the guarantees it makes.
- **Exception:** a recorded, time-boxed permission for a project to depart from a rule.
