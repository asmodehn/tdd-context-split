---
name: tdd-context-split
description:
  Test-first workflow where the test author and the implementer share only the spec, never a
  context. Use before any behaviour change (feature, bugfix, behaviour-altering refactor), before
  declaring any change done (its review step stands alone), when a review finding re-enters, and to
  write a project's principles and rules down with its owner. Not for spikes, debugging, or tests
  for existing code.
license: GPL-3.0-or-later
---

# Context-split TDD

The test author and the implementer must not share a reality. They share one artifact: the spec.

**Core principle:** an implementer cannot change perspective on code they are about to write. Their
tests encode the intended implementation instead of the contract - they assert that the new
behaviour appeared, and never that the old guarantee survived. That gap passes a full green suite
and CI.

This is not the usual red-green-refactor skill. Red-green-refactor is about ORDER. This is about
ISOLATION: order alone does not help when the same context holds both the plan and the test.

## The invariant

> The context that authors the tests has not seen the implementation plan.

State the boundary precisely, and do not overclaim it:

| Hidden from the test author | Visible to the test author       |
| --------------------------- | -------------------------------- |
| the implementation plan     | the spec                         |
| your reasoning about it     | the code as it stands today      |
| the handoff / plan document | the existing test module in FULL |

For a modification the current implementation is in the repository and always will be. What the
split buys is that the test cannot encode the INTENDED one. Do not claim the test author is "blind
to the implementation"; claim only what is true.

## When to use

- Any behaviour change: feature, bugfix, or a refactor that alters observable behaviour.
- Empirical experiments too. For a question about how an external system behaves, the same split
  applies: a separate context authors the experiment set (what to vary, what to observe, what result
  falsifies what). Improvising your own probes and then calling the result verified is the identical
  failure mode - you sample where you already expect agreement.
- Before declaring any change done, tested or not - code, configuration, documentation. Step 9
  applies on its own, whether or not the rest of the sequence ran. With no spec and no tests to
  hand over, the reviewer gets the diff, the contracts it touches (the docstrings, comments and
  documents that state what it must do), what you measured and your suspicions.
- A defect a review found. See "Entering from a review" below.
- Working in a project whose principles and rules are not written down, or when the owner corrects
  you, or a finding fits no written rule: build the prose hierarchy above the spec, with the owner,
  per `references/prose-hierarchy.md`.

## When NOT to use

- Exploratory spikes. Throw the spike away, then start here.
- Debugging an existing failure (no new contract to write).
- Pure refactors with no observable behaviour change.
- Writing tests for code that already exists - that is coverage work, and the split buys nothing
  because the implementation is already public.

These exclude the sequence, not the review: step 9 still runs before any of them is called done.
None of them is "the owner waived the tests". That case is below, and it keeps the whole sequence.

## When the owner waives automated tests

A behaviour change can be exempted from automated tests by whoever owns the code - a tool checked
by daily use, a script with no harness. That waives the TESTS, not the skill: the change still has
a contract, and the by-hand checks are its test set. Reading the waiver as "out of scope" drops the
review along with the tests, and leaves the change checked only by the context that wrote it.

Every step is kept; what changes is the artifact each one works on:

| Step             | With tests waived                                                                       |
| ---------------- | --------------------------------------------------------------------------------------- |
| 0, 1, 2          | as written: the spec names every context the checks must cover                          |
| 3 author         | the fresh context authors the by-hand checks, as for an experiment                      |
| 4 gate           | as written, on those checks                                                             |
| 5 transcribe     | run the checks as dictated; one that cannot run as dictated is reported, not bent       |
| 6 pin, then flip | two runs by hand: the old expectation holds, then the new one fails                     |
| 7 design         | as written                                                                              |
| 8 mutation proof | by hand: break the code each check is about and see it fail; no coverage step           |
| 9 review         | as written: with no test in the tree, the only check by a context that did not write it |

Say in the result that the checks were run by hand and are not in the tree, so the next change to
the code knows nothing guards it.

## Normal use and defensive tests

Behaviour that is documented is the expected user behaviour; behaviour that is not is exceptional.
There is also undocumented but standard, common-sense, accepted behaviour: a program should not
crash, a web server should not answer 500, errors should not be silent. Defensive behaviour is what
is neither a documented user flow nor a commonly accepted rule. That line can be blurry.

- **A normal-use test exercises a user flow the project's user-facing documentation describes**:
  what its users read - a tool's help and manual, a service's user and API documentation. A
  project that writes its own definition of normal use decides by that one. **A defensive test is
  any other**, kept in case something goes wrong.
- **The input decides, never the outcome.** The commonly accepted rules hold on every input. The
  split decides where a test runs and how it is documented, never whether the behaviour is owed:
  a test of a commonly accepted rule on an input no document describes is a defensive test.
- **The blurry line moves only by documentation.** An input ordinary use produces but no document
  names - a reader closing the pipe early, an interrupted run, a missing dependency - stays
  defensive until a line of the documentation names it. Writing that line is the owner's decision,
  once for every test of that input, never a call made per test.
- **Local runs - step 0's baseline, the suite, the kill maps - leave the defensive tests out**,
  except those the change adds or edits. The full run - every test, in the project's continuous
  integration or, with none, in one run that includes them - reads them after the last edit, before
  the change is declared done; a red among them is pre-existing when the same run on the base shows
  it.
- **Two roles serve them, which a project may give to one construct**: a marker the test runner
  selects on, so a local run can leave defensive tests out; and the generic rules, each a
  Given/When/Then stated once in the docstring of the unit the defensive tests share - a class, a
  base, a module. Each row of a defensive test is an instance of one of those rules, or the test
  states its own clauses (`references/spec-format.md`). A test holding both kinds splits by kind,
  and a unit stating generic rules holds no normal-use test.

## Code and tests taken from upstream

Upstream is a project this one follows and takes code from: the project it forks, extends or
vendors code from. A project with no upstream skips this section.

**What is taken from upstream keeps upstream's structure by default, its tests included**: the
same names, layout and bodies, so upstream's later fixes apply here as patches and this project's
go back upstream the same way. This never blocks fixing a flaw in upstream's design: the
structure may change, and the comment or docstring at the site that differs says how it differs
and names the flaw. A fold, a shorter body or a cleaner shape is no reason, so those sites follow
upstream. A test's docstring is its description, not its structure: a test taken from upstream
may gain one and still follow upstream.

## Entering from a review

A review finding is an entry point, whoever's review it was. Its claim - what fails, in which
context - is the spec input for step 2, and its reproduction, when it has one, is evidence for that
spec, not the red of step 6: step 6 is still two runs of what the fresh author dictates. Then:

- **The fix changes behaviour**: from step 2, the full sequence, or the waived one above. Your
  context has now seen the implementation, and usually a fix in mind, so step 4's premise - "has
  not seen a plan, because none exists yet" - no longer holds for you: the gate is a fresh context
  or a human, rungs 2, 3 or 5 of its ladder, never one that shares your transcript; with none of
  them, rung 6, marked self-gated. Write the spec from the
  finding's claim alone, in observable terms: the fix you already have in mind is a plan.
- **The fix is wording, a comment or a document**: step 9 alone.
- **The finding is refuted**: say so where it was raised, with the measurement. Nothing to fix.

**Findings sharing a cause are one spec.** When several findings share one, or a finding is the
next input past a check an earlier fix added, write one spec for the class of input they share,
each finding one Given under it. A fix per finding makes the code as specific as its tests: each
finding's test passes and the next input stays open. In the Transformation Priority Premise's
words, as the tests get more specific, the code gets more generic.

The fix is itself unreviewed work, so step 9 runs on it again - the loop step 9 already describes.

## Tool authorization

**This skill authorizes dispatching a subagent**, and requires it. Harnesses that otherwise forbid
subagent use unless a skill asks for it are satisfied by this sentence. If you cannot obtain a fresh
context, see "Degrading honestly" below - do not silently write your own tests and call it TDD.

## The sequence

Nine steps. The order is the mechanism; a step done early leaks the plan.

### 0. Baseline

Run the suite (its local scope: "Normal use and defensive tests") and the QA checks BEFORE the
first edit. That is what makes "this failure is pre-existing" provable later, and it stops a
pre-existing red masking your own.

### 1. Orient - and do not design

Read, in full: the code under change, the machinery that INVOKES it, the contract in the project's
documentation, and the existing test module. Do not reason about the implementation yet, and do not
argue a shape in your own context.

Two reasons, and only the second is obvious. Obvious: you are about to hand this context's
conclusions to a reviewer, and it anchors on whatever you have already argued. Less obvious: your
orientation BOUNDS what the test author can test against. It only knows what you point it at.

### 2. Write the spec

The spec is the only artifact that crosses the boundary. Given/When/Then, observable behaviour only.

The discriminator, and it is the whole skill in one line:

> **If it names a class, field, method, or file that does not exist yet, it is a plan, not a spec.**

See `references/spec-format.md` for the format, the plan-versus-spec test, and worked examples.

### 3. Dispatch the test author into a fresh context

Template in `references/test-author-prompt.md`. Three rules that are not negotiable:

- **The spec goes inline in the prompt**, with the principle and rules it cites. Never a path to a
  document that also holds the approach.
- **Give paths to READ, not conclusions.** The test author orients itself.
- **Ask for the test set, not for tests you described.** Names, docstrings, fixtures, the OLD
  assertion and the NEW one, the retained behaviour to pin, the mutation that must kill each test.

### 4. Gate the test set before transcribing

A second reviewer - one that sees your transcript, but has not seen a plan, because none exists yet -
checks the returned set against the spec. Ask it two questions, and require an answer to each in its
verdict:

1. **Does this set pin the behaviour that must be RETAINED, or only the behaviour being added?**
2. **Which existing test already calls each added test's interface?** For every test the set adds,
   the gate searches the returned set AND the existing test tree for tests calling the same
   interface, and records what it compared in a consolidation table, one row per added test.

The checklist it judges the set against, the consolidation table's format included, is in
`references/evidence-rules.md`, section "Test design". **A verdict without that table, or with a
row left empty, is incomplete: send it back to the gate, not to the author.** A gate that answered
"no copies" without naming what it compared did not search.

**If the gate finds the set deficient, the fix does not come from you.** Redispatch to the same test
author - its context is still clean, and it can be continued rather than started over - stating the
gap in spec terms: observable, no layer named. Transcribe what comes back. Patching the set yourself
is the same leak as editing it in step 5, one step earlier.

**A returned test that calls an interface another test already calls, for an outcome of the same
type, is a copy**, whatever its input - another test in the returned set or one already in the
suite. The interface is what the test calls, and how: the function called directly, the endpoint
through the test client, the page through the browser - a browser test and a test-client test of
one page are two interfaces. An outcome's type is the one its caller is told: the class of the
value returned or of the exception raised that the interface documents or annotates, or failing
that the spec's Then states, each class stated (a subclass too) and each member of a union its own
type; a subclass returned or raised under one stated class and not stated itself is a value of
that type. Where neither states a type, never take the class the code happens to raise: the author
returns the test with its type listed as not pinned, the gate's verdict is
`send back: type unstated`, and the spec's writer states the type in its Then, by a class that
already exists (`references/spec-format.md`, "The discriminator"), before the set is redispatched.
Where the
outcome travels untyped - a status code, an exit code, printed output - its type is the one it
would have as a typed return, the value returned or the exception raised: a refusal of invalid
input and a refusal for a missing permission, answered by two codes, are two types; refusals
answered by one code, naming different causes, are one; a verdict, allow or deny,
printed or as two exit codes, is one, as a returned boolean would be. The gate
judges only the tests the set adds; the existing
suite's own copies are folded by a review, not by this gate. The gate sends
it back and the author extends the existing test instead: the new input becomes one more row, and
its expected value (the value returned, the message, the output rendered) is carried in that row -
so the set grows by what is new and nothing else. A search for identical tests is blind to this,
and so is a search for identical values: two values of one type are two rows of one test, and
outcomes of two types are two tests, never two rows of one. **Fold this one at the second
test:** extending the existing test adds an input rather than inventing anything shared, so it is
a duplicate, not a similar case, and the Rule of Three does not defer it. Only a test of the same
kind, normal-use or defensive, is a copy. A test taken from upstream
("Code and tests taken from upstream"), added, is no copy; existing, it is never the test
extended, and the input goes to a test of the project's own.

**A gate that keeps finding new inputs is reporting on the design, not on the set.** When the
redispatch for one gap comes back and the next pass names an input the spec never listed - another
path into the same operation, the same operations in another order, a stale view of the same
object - stop amending. Two such passes in a row mean the behaviour asked for is decided where it
cannot see its whole input: go back to the design question before step 7, with the inputs found so
far as its evidence - first asking whether one written rule decides them all, per
`references/prose-hierarchy.md`. A spec amended once per new input grows the fix one case at a
time, and the test set grows with it while no line of the change has been written.

### 5. Transcribe verbatim

You do not edit tests authored for your own change. A test that does not run as dictated is
REPORTED, not quietly fixed. Rewriting it here is how the plan gets back in through the side door.

### 6. Pin, then flip - and confirm red for the PREDICTED reason

**This step is TWO runs, always.** That is why the test author was asked for the OLD assertion as
well as the NEW one. If no test pins the current value, pinning it IS run 1 - and for genuinely new
behaviour the current value is its absence, which is still assertable.

1. **Run the OLD assertion first. It must be GREEN.** That proves the fixture reaches the code path
   at all. A red here is not progress: the orientation or the fixture is wrong, and nothing after it
   can be trusted. Redispatch.
2. **Flip to the NEW assertion. It must be RED**, for the reason the spec predicted.

Skipping run 1 is what produces the commonest false red - a test that fails because it never reached
the code, indistinguishable in the output from one that fails because the behaviour is missing.

Red-as-expected then proves two things at once: the test reaches the new behaviour, and your model of
the CURRENT behaviour was right.

- If run 2 is red for another reason, your model of the current behaviour is wrong. Re-derive the
  spec and redispatch - do not repair the test, and do not proceed.
- If run 2 is green, the behaviour already exists - run 1 has already ruled out the fixture. Say so
  and stop: the change may be smaller than assumed, or unnecessary.
- **A kill or a red with no count of tests run is a crash, not evidence.** Quote the runner's tally
  verbatim - `Ran 7 tests`, `7 passed`, `ok 7`, `7 examples, 0 failures`, whatever yours prints - plus the
  named failure lines. `references/evidence-rules.md` has the rest, including the multi-leg harness
  whose second leg never ran.

### 7. NOW design the implementation

Only here. Everything before this point had to stay clean. Code taken from upstream keeps
upstream's structure ("Code and tests taken from upstream"); what follows shapes the project's own.

**Favour a deep module** - a function, class or package whose interface is small next to what it
does. Tests pin visible behaviour, not the implementation, so the test set is sized by the
behaviours the interface exposes, however the code behind it is arranged - fewer than the same code
split shallow, where each internal step gets a test of its own. And the test set has just pinned
that interface, and step 5 forbids you to edit those tests. Behind a small surface a later
implementation change needs no edit to them; behind a shallow one each change forces an edit to
them, and that is the leak this skill exists to close. Expose nothing the spec does not need. A
behaviour is an outcome of a distinct type - the class its caller is told, as step 4 defines it -
and typed outcomes, an exception type per refusal, make their count
readable from the interface: that count is the number of the interface's tests, one per type, the
values of each type being that test's rows (step 4).

Fewer tests is not less proof: step 8 still mutates the implementation and must kill each mutant
THROUGH the interface. A survivor is triaged in this order. First, look for an interface input that
tells it apart: if one exists the set is incomplete, so redispatch for that test (step 4's
mechanism; you do not write it). Only when no input can tell it apart is it equivalent, recorded per
`references/evidence-rules.md`. And if what it changes matters but nothing at the interface can see
it, the spec is short: back to step 2. An internal part complex enough to want its own tests is a
deep module of its own: give it an interface and a spec, and test it there.

### 8. Green, then mutation-prove

The local suite green is the floor, not the proof.

**Then consolidate, before the proof.** Gated, red for the predicted reason and now green, the tests
are the net that makes restructuring safe, so this is the moment to use it. Working with agents
makes it matter more, not less: a change made one finding at a time tends to add a path beside the
existing one rather than through it, and each change's copies become the next review's findings.
Three passes, in this order, the first two each ending green:

**The Rule of Three governs every pass, production code and tests alike. Fold a pair only when
all four of these are the same:** what they do; the types they use, where the language states them
(an annotation, a signature, a model field); the shape of the data they read or write; and why
they exist. If any one differs, the two are only similar: leave them, and when a third similar
case appears, extract what all three share. **In the tests, explicitness wins:** a shared helper
or fixture must leave each test showing its own input, action and assertion at a glance - if the
extraction makes a test harder to read than the copies, keep the copies. Passes 1 and 2 never
fold what is taken from upstream ("Code and tests taken from upstream").

1. **The production code.** Fold into one every duplicate the change added or found in the code it
   touches: two helpers doing the same work, two branches with the same body, a check a sibling
   already makes, under the four-part test above. No test is edited in this pass: they pin the
   interface, and a consolidation that needs them changed has changed it.
2. **The tests.** Fold the duplicates in the tests the change touches - step 4's copies, siblings
   differing only by data, a helper duplicated across classes - into the existing test of the same
   kind and outcome type, under the same four-part test and the explicitness limit above. The test
   author does it, redispatched as in step 4, and the gate checks that no assertion was lost: you
   do not edit the tests, here either.
3. **The mutations.** Re-anchor the rows written against the code before passes 1 and 2, drop the
   rows whose code is gone, and drop a broader row only once the suite run under each row alone has
   shown that every test failing under the narrower fails under the broader too - never on a
   reading of the two - so the map mutates the code that ships.

Measure it with `git diff --stat <base>`, smaller after the passes than before them; the folded
copies go in the change's own commit, since history has no use for redundant code. Dead code a
removal leaves outside the lines the change touches waits for the next consolidation pass. The
kill map below runs once, against the consolidated source and tests, never the first green ones.

**Red-first proves a test MOVES. It does not prove it CONSTRAINS.** Write the obvious wrong
implementation and confirm the test fails. One kill map, one run, against the final source, and
compile the mutated source before running it - an invalid mutant kills every test for the wrong
reason. A green suite gives no signal about what nobody wrote a test for, and a kill map none about
a check nobody wrote: a mutant changes code that exists. Measure coverage of the
changed lines first, then mutate one source file at a time, each mutant running only the tests that
exercise that file.

**In a Python suite, a kill map lives while its code moves, then is dropped.** Python suites are
the only ones this rule was drawn from; for others, nothing here says yet whether keeping a map
pays. In one, the map surfaces what the change's tests miss and what their structure hides, and
rerunning it while the code it targets and those tests still change keeps a later edit from quietly
undoing what it proved. Once both settle, its rows are dropped and never run again: every rerun
costs the suite's time per row. When they have settled is the process's to say (the project's
review, its release). Only a piece that is crucial and hard to check by reading its tests
(concurrency, timing, a wire protocol) earns a map kept for good; the project names which.
Everywhere else the test classes and their structure are the evidence of what is covered and what
is missing.

Also check: does any EXISTING assertion become unable to fail because of your change? If so the fix
is wrong - find one that leaves it live.

`references/evidence-rules.md` is the checklist for this step and for step 4: what a red proves,
what a green does not, how a kill map goes wrong, why you must not guess the oracle, and the three
cases that need a test when nothing is failing yet.

### 9. Review the diff before declaring done

Hand over the diff, what you measured, and the tests. Give your own suspicions to confirm or refute
rather than an open-ended "look for problems", say plainly that a green suite is not evidence of
absence, and ask the reviewer to say plainly if it finds nothing so it does not manufacture findings.

**A review pass is void the moment you edit in response to it.** Applying corrections is itself
unreviewed work - and it is the part you are least able to see, because you just wrote it. So the
review is the LAST step before declaring done: apply, re-submit, repeat until nothing further comes
back. Applying and declaring done cannot share a turn.

## Leak vectors

The split is only as good as what crosses it. The first two were MEASURED on one harness (see
`references/prior-art.md`) - **re-probe them on yours before relying on the boundary**, because
what a fresh context inherits is a property of the harness, not of the method. The rest follow by
construction and have not been probed anywhere.

- **Persistent memory crosses.** Whatever store your harness injects on its own - a memory index, a
  notes file, a retrieved profile - a fresh context could quote from it with no tool call. So do
  not write the approach into memory mid-slice, and never instruct the test author to consult it.
- **Always-on instruction files are visible too** (`AGENTS.md`, or whatever your harness loads on
  its own). That is correct and wanted - they are rules, not plans. Keep it that way: an instruction
  file is not the place to record the approach for the change in flight.
- **Handoff and plan documents.** Never pass a path to one. Their whole purpose is to carry the
  approach.
- **The spec itself.** The commonest leak is a spec written after the plan, in the plan's vocabulary.
  Step 2 comes before step 7 for this reason.
- **A transcript-sharing reviewer is not a split.** If your "independent" perspective receives your
  conversation history, it sees exactly what you saw. It is a second PASS, not a second CONTEXT. Use
  it as the gate in step 4 - unless you entered from a review, when your transcript holds a plan -
  never as the author in step 3.

## Degrading honestly

If a role's required context is not available, say so and name which guarantee you are dropping.
Each role has its own ladder, because what each context must or must not have seen differs.

**Never the test author's context for the gate or the review.** At step 4 it would gate its own
set. At step 9 it would see the implementation, and step 7 sends a survivor back to that same
author, which must still have seen no plan.

**The test author (step 3).** Best first:

1. A second session, given only the spec pasted in.
2. A human writing the test set from the spec (this is the XP original - see below).
3. Author them yourself, sequenced strictly: spec before plan, and mark the test set explicitly as
   self-authored so the reviewer in step 9 knows to attack it harder.

Option 3 is the status quo everywhere else. It is a fallback, not the process.

**The gate (step 4).** No plan exists yet, so your transcript holds only your orientation. The loss
that costs is the higher class, not the shared transcript. Entering from a review, a plan does
exist: skip rungs 1 and 4. Best first:

1. A higher-class reviewer that sees your transcript.
2. A higher-class reviewer in a fresh context, handed the spec, the returned set and the paths you
   oriented on.
3. A human, handed the same.
4. A reviewer at your own class that sees your transcript. It is a second pass at your level, and
   it mostly re-derives your blind spots: mark the set as gated at your own class.
5. A fresh context at your own class, handed what rung 2 is handed. It ranks below rung 4 here and
   above it at step 9: with no plan yet, the transcript it lacks is only orientation, and it still
   shares your blind spots.
6. Judge the set yourself against `references/evidence-rules.md`, section "Test design", item by
   item, and mark it self-gated.

**The review (step 9).** Your transcript now holds the plan, so at your own class a fresh context is
the better reviewer: it judges the diff without your reasons for it. Best first:

1. A higher-class reviewer that sees your transcript.
2. A fresh context at your own class or higher, handed the diff, the spec, the tests, what you
   measured and your suspicions - never the plan.
3. A human, handed the same.
4. A reviewer at your own class that sees your transcript, marked as such.
5. Review it yourself against `references/evidence-rules.md`, and mark the result self-reviewed.

Every rung of the step-9 ladder keeps step 9's loop: an edit made in response voids the pass, and
the corrected diff goes back to the same rung.

## Portability

The requirement is a ROLE, not a product: _a context that has not seen the plan_.

| Harness                  | Implementation                                                                    |
| ------------------------ | --------------------------------------------------------------------------------- |
| Agent CLI with subagents | its own subagent or task mechanism - probe that a new dispatch starts fresh first |
| No mechanism             | a second session, or a second human, for each role - see "Degrading honestly"     |

Use a general-purpose agent with file-reading tools, not a minimal one: the test author has to
orient on the code and the existing test module itself. Note the tradeoff you are making - the
usual alternative is a STRONGER model with a contaminated context; this is the SAME model with a
clean one. The isolation is what is being bought.

**That tradeoff applies to the AUTHOR only.** The step-4 gate and the step-9 reviewer are the
mirror case: they are MEANT to see your transcript, so there is no isolation left to protect and
nothing is spent by making them stronger. Both should be a HIGHER-class model than the
implementer. A gate running at the implementer's own level mostly re-derives the implementer's
blind spots, which is the one thing it exists not to do. Two exceptions, both where your transcript
already holds a plan, so a fresh context does better than one that shares it: the step-9 reviewer
with no higher class available, and the step-4 gate when you entered from a review - see "Degrading
honestly".

## Lineage, and why this is not the skill you find online

Ping-pong pairing in Extreme Programming is the human original: one person writes the failing test,
the other makes it pass, then they swap. The split was never about order. It was about the test
being written by someone who does not yet know how it will be made to pass.

`references/prior-art.md` carries that lineage, what the boundary was actually measured to be on
one harness, and the probe to re-establish it on yours.
