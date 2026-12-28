# Signature Audit Rubric

A signature is the contract a caller can see. Review the function's body only enough to check whether that contract tells the truth.

## 1. Contract and readability

Ask:

- Does the name describe the action or result in the project's vocabulary?
- Is there one job, or does one function hide several modes behind flags?
- Are the parameters necessary, in an unsurprising order, and free of boolean traps?
- Do the return type and error channel say what can happen — including "not found", "invalid", "partial", and "temporarily unavailable"?
- Are units, identifiers, ranges, and ownership (borrowed, owned, mutated, persisted) clear from the types?
- Are timing, randomness, I/O, and global state visible, or injected explicitly?

Signals:

- `f(x, true, false)` — the call site does not reveal intent.
- `process(data, retry, notify, dryRun)` — unrelated modes bundled in one function.
- `getUser(): User | null` while database failures throw and validation errors return `null`.
- `send(amount: number, currency: string)` — values that only make sense together are not modeled together.
- A name that says `get` but changes state or performs network I/O.
- Parameters whose meaning depends on a comment or on another parameter.

Avoid:

- Splitting a function merely to meet a line-count target.
- Replacing every parameter with an options object. Use one when it makes the call site clearer or gives a stable place for new options.
- Adding a wrapper for a single obvious call site.

## 2. Feature scalability

Feature scalability means the next reasonable feature changes one boundary, not every caller.

Ask:

- What are the next one or two likely additions: a new field, mode, filter, result variant, or dependency?
- If the input grows, can it grow by adding a field to an input type, or must every call site gain another positional argument?
- If a new implementation is added, does it require changing callers, or only the module that owns the choice?
- Does the function expose storage records, HTTP DTOs, or framework objects as its public contract?
- Are query and command behavior separated where it matters?
- Can an old caller keep working while a new shape is introduced?

Signals:

- Positional parameter lists that keep growing.
- Returning a tuple whose second and third values only make sense in context.
- A public method returning a database row or ORM object.
- A function that accepts a broad client or container object when it needs one narrow operation.
- "Add a boolean for the new mode" as the repeated pattern of change.

Useful shapes:

- Input command/request type with named fields for operations likely to grow.
- Enum or sealed/union type for mutually exclusive modes.
- Small capability interface or function parameter for one dependency.
- Separate `parse`/`validate` step at the boundary, returning a precise domain type.
- New API beside the old one, followed by caller migration and deletion of the old path.

## 3. Resilience

Apply this lens according to the criticality tier. A payment or authorization function deserves more scrutiny than a UI label formatter.

### Criticality tiers

- **Tier A — high consequence:** money movement, authentication/authorization, sensitive data, durability, safety, regulated behavior. Check every applicable item below.
- **Tier B — normal production path:** user-facing writes, reads at scale, background jobs, public module boundaries. Check contract, failure, and bounds items.
- **Tier C — glue, UI, internal helpers:** use judgment. Do not add ceremony that makes the code harder to understand.

### Checks

- **Parse at the boundary.** Turn loose input into a precise type once; keep revalidating only where trust boundaries change. Make invalid states unrepresentable where the language supports it.
- **State the contract.** Name preconditions, postconditions, and invariants. Prefer types and return values over comments.
- **Handle failure explicitly.** No swallowed errors, bare catches, ignored return values, or "impossible" branches without an invariant. Errors should give the owner enough context to act.
- **Bound the work.** Loops, retries, queues, batch sizes, and recursion should have a known bound on critical paths. Use timeouts and cancellation for I/O.
- **Make effects visible.** Pass clocks, clients, and stores in, or isolate them at the edge. Hidden global or mutable state makes testing and reasoning harder.
- **Contain partial failure.** Return what happened if an operation can partially succeed; make retried operations idempotent where practical.
- **Grant least authority.** Pass a narrow capability or scoped value instead of a whole service object or ambient credential.
- **Keep the analyzable core simple.** For Tier A code, favor simple control flow, short functions, checked parameters/returns, and assertion checks at boundaries. NASA's Power of 10 is an inspiration here — not a universal style rule.

Do not cargo-cult C-specific rules. A 60-line limit, "no heap allocation after init", "no recursion", and "two assertions per function" are safety-critical embedded constraints. Apply the underlying ideas — small reasoning units, bounded resources, explicit failure — in proportion to risk.

### Example: strengthen the input type instead of rechecking

```text
Before:  findUser(users: User[], id: UserId): User | null
After:   findUser(users: NonEmpty<User>, id: UserId): User
```

Only make this change when callers can actually guarantee non-emptiness and the failure moves to the boundary. Otherwise, keep the nullable/result return and make the failure explicit.

### Example: model money correctly

```text
Before:  charge(customerId: string, amount: number, currency: string)
After:   charge(customerId: CustomerId, amount: Money): Result<Receipt, ChargeError>
```

`Money` pairs amount and currency; `Result` makes failure part of the contract; `CustomerId` separates a domain identifier from arbitrary text.

## 4. User-scale performance

Look for performance problems that are visible in the signature:

- returning a fully materialized collection where a stream/iterator would do;
- per-item calls where a batch operation exists;
- passing large values by value when borrowing is available;
- making a network/database call inside a loop (N+1);
- eager fan-out where work could be bounded or deferred;
- API shapes that force repeated serialization or copies at boundaries.

Only mark a finding as `High` on performance when it is both plausible on a hot path and backed by evidence or a clear workload calculation. Otherwise list it as a question to measure.

### Performance evidence language

- `MEASURED`: baseline exists. Quote the command and result.
- `PROJECTED`: baseline exists and you state the assumed affected share and local speedup as a range. Include the formula and assumptions.
- `UNMEASURED`: no usable baseline. Name the missing benchmark. Do not include a percentage.
- `VERIFIED`: the fix was applied and the identical benchmark was rerun; the effect exceeds the pre-agreed threshold and noise band.

See `benchmark-guide.md` for the details.

## Compact review checklist

For each changed signature:

1. Can the call site be understood without opening the function?
2. What is the next feature that will change this signature, and how many callers will it touch?
3. What happens on invalid input, missing data, timeout, partial failure, and repeat call?
4. Is this on a critical or hot path, and what does the benchmark say?
5. Is there a smaller shape that keeps existing callers working?
