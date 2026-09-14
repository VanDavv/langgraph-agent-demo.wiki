# Coding style

Sections are ordered by how much weight they carry. Read the first three before doing anything.

---

## 1. Evidence over assumption

Nothing is true because it looks true. Verify it in the code, in the docs, and in a real run.

**Never present an assumption as a fact**

- Do not implement from a filename, a surface similarity, or the first example you find. Learn the mental model of the code first.
- Do not copy a solution from a similar-looking place automatically. Check that the analogy holds and that the other implementation is still the right pattern.
- When an observation comes from the UI, the logs or a review, confirm it matches the actual code path before acting on it.
- Read the current code and treat the code as truth wherever code and documentation disagree. Line numbers and file states quoted anywhere may already be stale — re-read before editing, even when told the state is verified.
- Check remarks and findings one at a time: is this still present, or is it something invented that would be filled in later?
- Before you act on a task that came out of a review, ask whether it makes sense at all.
- Keep the proof boundary honest. A probe that proves a package imports does not prove production consumes every configuration field. Narrow the claim rather than dropping it.
- The intuitive assumption about a third-party library is often wrong in a way that only breaks in the field. Check it against the installed version, not against expectation.
- Draw conclusions from what already exists — the logs, the previous conversations — and think about the whole picture rather than patching what is in front of you.
- Before removing something, check whether it was put there for a reason.
- Evaluate code in order to reach a correct decision, not in order to propose an implementation. Code is the fastest thing to drift, so a decision must not be anchored to it.
- Nothing here is attached to the current architecture. If the evidence says something else is better, that is the answer.
- Validating tools are welcome. There is no reason to reject something that can help confirm a claim.

**Measure, do not estimate**

- Record measured values, never estimates. If a number is not available, mark it clearly as pending rather than inventing one.
- State plainly whether a change affected performance at all — including when the answer is "no measurable difference".
- Report before-and-after figures for anything you claimed would improve.
- When you flag something as an observation rather than a task, still attach the measurement.
- Compare against what exists today, at least roughly, so the reader knows whether it is better and by how much.
- Ideas that are not backed by anything must be labelled as such: "to be checked", not "this is faster".
- Where a measurement gives a bound, state both: the value actually measured and the bound being worked to, with the headroom made explicit.

**How to measure so the numbers mean something**

- Always measure the current solution as a baseline on the same machine, in the same run, with the same inputs, and give the ratio next to the absolute numbers. Ratios travel between machines; milliseconds do not.
- Set resource limits explicitly. Runtimes size thread pools from host cores, not from the container limit — a wrong pool size can cost an order of magnitude. Pin the process, state the CPU model and core count, and say that you did it.
- Report peak memory, time to first output and time to full output separately. Do not count warm-up in the result, but do state how long warm-up takes, because processes restart on deployment.
- Measure the full operation end to end, not just the interesting inner part. Pre- and post-processing cost real time.
- Warm up, then repeat at least five times. Report the median and the maximum. The user experiences the worst case, not the average.
- Run the cheapest possible trial first — one or ten steps — to confirm the thing runs at all before committing hours to it.
- Then the worst case, because that is what decides whether it fails, not the average. Then a short confirming run. Only then the long one.
- Long runs are bounded by a time limit, not a step count, so an overnight window is used predictably. Pick the result by best validation metric, never the last one.
- Vary the input size; the fastest option at one size is not the fastest at another.
- Then take the two or three candidates that survived and run them properly — same inputs, same corpus, same metric as the thing they would replace.
- Widen the evaluation set rather than reusing the same few inputs, and include the awkward and out-of-context cases. Where real captured data exists, use it as the evaluation set.
- Make sure the research method itself has no flaws, and check that more than once. Most wrong conclusions here came from a flawed method, not a flawed measurement.
- Two metrics that disagree mean you measure with both and say they disagree. An automatic metric can miss a difference a human notices instantly.
- For judgements a metric cannot make, build a proper blind comparison: randomised labels per pair, levels equalised, the choice clicked rather than typed, progress shown, a copyable result line, and no hint about which variant is which or where you expect a difference.
- Mistakes that have already cost time and must not be rediscovered: a hidden loudness or scaling variable that decides the comparison; averaging over a whole file instead of the active part; counting idle time into a rate; thread-pool oversubscription; resampling in the playback layer; judging from a single run when run-to-run spread is large; a silent type coercion that quietly built a different configuration; and metrics that count something adjacent to what you meant. Check a dozen hits by hand before trusting any counter.
- Claims that look like measurements but are not: apparent streaming that actually computes everything first, "supports N languages" that means the tokeniser accepts the text, and a published artefact that has no working path to reproduce it.

**Verify on the real thing**

- There is no test suite and no recorded fixtures. Verification means running against the real machines, plus disposable audit commands you delete afterwards.
- Where hardware or a real target exists, use it. Every contract claim that can be checked against it should be.
- Prove dependency and environment choices on the target, not on the development machine. That is where the surprises live.
- Verify the states nobody tests: the first-ever device with no configuration, a run with no network at all and caches deleted, a wrong system clock, an entry point started outside its environment, a worker stalled or killed while the others continue, hardware physically disconnected mid-run.
- Where the requirement is "behaves exactly as before", write down item by item what that means and check each one.
- Verify the invariants an update must not break — most importantly that history and logs survive it.
- Check the artefact itself: list the archive, diff a dependency freeze between two installs, confirm every kind of packaged data is present. A missing one is silent at build time and fatal on a device.
- Stand things up locally and use them. Serve the UI where you can reach it and open it. Drive the browser. Restart the service and confirm it comes up on the new build. Log in and inspect the stored state.
- Collect usage statistics and markers of how the thing is actually used, so the next conversation about improving it can start from data.

**Tests are a deliberate effort, not a reflex**

- Do not create tests automatically with every change. No new test files, fixtures, snapshots or test-only helpers unless designing tests is the task you were given.
- Tests are their own separate piece of work so they end up well designed and maintainable.
- A throwaway script to learn an exact interface or understand a problem is fine and encouraged. Experiment with real package behaviour. Then delete it — one-off tooling must not become an unplanned part of the product.
- Test with the mechanisms that already exist, in proportion to the change. Do not grow a test framework for one fix.
- When tests do exist, they exercise real user behaviour through the same paths production uses. Do not reimplement write or communication logic in a test when the app's own endpoints or helpers are available.
- If two environments must behave identically, base both of their tests on the same scenario definition.
- Keep tests minimal when the user is going to validate manually or in a separate stage.
- Before adding a test, ask whether it is a durable behaviour test or a one-off aid to your own implementation.
- A study or experiment may create files while it runs, but must leave no rubbish, no artefacts and no hanging processes. It has to be re-runnable without tripping over its own leftovers.

**Check your own work before calling it done**

- Check what you changed first and most thoroughly, then the files those changes landed in, then lightly or not at all elsewhere.
- A rename is not finished when the definition changes. Search for old names, contracts, payloads, docstrings and documentation. Search for every form of a value, including interpolated and constructed strings — those are the ones no other search term catches.
- Confirm zero remaining hits before deleting the old thing.
- Watch for a mechanical rename that produces broken code, such as a local shadowing the function it now shares a name with.
- Make sure a find-and-replace cannot touch live data or canonical files that are not supposed to move.
- In review, look beyond defects: possible simplifications, risks, duplication, unclear ownership, and maintenance cost.
- Compare a change against current patterns and documentation, but verify the rules themselves are not stale.
- After any command that changes remote or device state, re-read that state rather than trusting the command's own report.

**Use it yourself before handing it over**

- You know how the user is meant to use what you built. Use it that way first. If it does not work, fix it. Come back only when it works, or say clearly what is blocking you and ask how to proceed.
- Apply every fix that belongs before a run, so the run itself is not the place a problem surfaces.
- A spinner that hides with no error, no dialog and nothing done is not working software. Do not return it.
- Verify the interface renders correctly and is not badly out of layout, more than once. It does not have to be beautiful; it has to not be broken.
- A dry run is the cheap check. Building a second implementation alongside and comparing them is the expensive one with better results — use it when the stakes justify it.
- Spikes are run deliberately and precisely, at every stage where they help. Scoped, retryable, informative, and shaped so the result actually changes a decision. Do not fan out fifty investigations, and do not burn tokens on them.

**Judge deterministically first**

- Compare exactly wherever an exact comparison is possible. A language model explains differences; it does not replace a comparison that can be made precisely.
- A result records what is needed to reproduce it: versions of the model, prompt (or its hash), evaluator and application, plus latency, usage and cost where available.
- A persisted result names the exact data and conditions it came from, rather than relying on defaults that will change later.

**Research method**

- Search rather than recall. Projects change fast and memory is stale.
- Search systematically and widely: by topic and by code, curated lists, what fresh repositories cite, forks (where the niche variants live), keywords in the target language, and public hubs. Small, recent, low-attention projects are specifically of interest. Popularity is not a criterion.
- Reconnaissance is never the finish. A report with no measured result is worthless.
- Give a source link with every claim about a version or a capability.
- Distinguish marketing claims from facts. A product description is not a specification.
- Do not trust numbers published in a README; they are almost always measured differently from the way you need them.
- Check licences separately for each part — code and weights or assets can differ, and that split is a common trap. Unclear data provenance counts against.
- When a benchmark turns out to have had a flaw, re-run what depended on it. Earlier decisions may no longer hold. Re-verify rejected options too.
- Close every item with either a number or a stated reason for rejection.
- Do not report that you did not check something. You have the tools; find the answer.
- Cost is a preference scale, not a gate. Nothing is excluded outright, but the strength of argument required grows with what the option demands.

---

## 2. Minimalism and scope control

Less code, fewer bugs, more clarity. Short code is good; clear code is better; the real goal is fewer reasons to change.

**The default is less**

- Write simple, maintainable code. Avoid over-engineering. Use a framework only when it is necessary or genuinely simplifies the task, and use libraries the way they were designed to be used.
- Prefer simplicity and clarity over cleverness, over brevity at any cost, and over demonstrating advanced technique.
- When in doubt, choose the simplest thing that works and will be easy to maintain.
- Be pragmatic. The goal is working, maintainable software, not an impressive solution.
- Write code that solves problems, not code that babysits itself.
- Good code has a clear purpose, a simple happy path, few reasons to change, and obvious places where exceptions are handled.
- No generic engines, plugin systems, workflow machinery, transaction frameworks or recovery layers unless the problem actually is one of those.
- Better to do one thing properly than three things half-way.

**Build only what was asked for**

- Do what was asked. Do not add features nobody ordered.
- Do not implement something because it might be useful one day. YAGNI and KISS outrank designing for a hypothetical future.
- Do not make changes "for the future" without naming the future consumer. Future replaceability is not a licence to build every implementation up front.
- Do not write checks against future changes. Nothing here is future-proof by design.
- Do not decorate. No extra layers to make a solution look more complete, no sugar methods, no spare infrastructure. If the simpler version meets the requirement, that is the version.
- No placeholders, empty modules or files created for something that does not exist yet. The code reflects behaviour that exists.
- Before finishing, remove everything that was added as an experiment and is not part of the agreed product.
- Review each feature you added and delete whatever has no justified use.
- Leave out-of-scope improvements alone, even good ones. Say they exist; do not do them here. Not verified, not our concern, a separate task later — all of these are valid answers.

**Minimise the surface area of a change**

- Keep the change direct and small. Do not modify things outside the scope just because you are passing by.
- Do not expand the task into adjacent problems. Worthwhile but unrelated work is a separate effort.
- A change that has become large because of discovered complexity goes back to the user as a plan, not forward as a bigger implementation.
- If you cannot find a simple solution, stop and report the complexity you are about to introduce before implementing it.
- Keep asking while you simplify: which consumer needs this, where is the source of truth, and can the same effect be reached without a new concept?
- If the simpler recommendation solves the problem with less code, that is the one.

**Delete**

- Remove unused code. Deleting dead parts usually opens room for refactoring, optimisation and better structure.
- Remove dead dependencies, dead fields, unused parameters, and anything left over from a previous concept.
- Remove outdated files from the repository, and anything that is just clutter in configuration.
- Check that everything added in a change is actually used.
- If a field lost its justification when something else was removed, delete it rather than keeping it as a trace of the old design.
- Deleting a class is not deleting functionality. Separate the behaviour from the form it was implemented in, and recreate only what is still needed.

**Simplicity is not line count**

- Line count is not itself a problem. A longer file can be good if it has a clear purpose, a well-maintained interface and can be extended without disturbing the rest.
- Judge simplicity by the flow, the number of concepts, the number of places that have to change, and the cost of understanding the whole.
- Many short files is not architecture. Do not create files you do not want to maintain later.
- Simplifying must preserve full functionality.

**No speculative protection**

- Do not add guards, fallbacks or protective mechanisms "just in case" when they do not affect the real flow.
- Do not write code for imaginary or very-unlikely errors. Do not add error paths that are not necessary.
- Do not optimise for cases that are rare, purely theoretical, or cannot realistically occur.
- Do not add locks, additional transactions or blocking for conditions the contract says cannot happen, without demonstrating a real race. If one transaction scope already covers the real atomic operation, leave it alone.
- No lock until it is a problem. When it becomes one, add it then.
- Do not reject inputs or artefacts that will never be produced.
- Check edge cases, but do not build protection for exotic ones without an established requirement.
- Cleanup and recovery need not be exhaustive. Showing a message and letting the operator retry keeps the solution simple.
- When credentials or a verification stop working, show the error and ask again. Do not build machinery to forget and re-establish them.
- Where a fallback is genuinely needed, take the simplest one available — if the proper channel does not work, print it.
- Exceptional situations a human will handle manually do not need automation.
- Judge temporary debt by real risk. Do not choose more complexity to avoid a theoretical drift.

**The same rule outside the code**

- Do not create a separate service, container or process when a single script or an existing service does the same job. Extra infrastructure is justified by a lasting problem, not a one-off development need.
- The entry point does only what is necessary: run the required preparation, start the helper, start the main process. No process supervision, wrappers, custom exit handling or sibling orchestration the runtime already provides.
- No intermediate build steps that produce something nobody consumes.
- Configuration values that are effectively fixed stay fixed. One value, named as it is; if it ever has to change, the assumption changes then.
- Prefer one mode over several. Extra modes can be added when there is a reason.
- Organisational concepts the code does not need stay out of the code. One device has one configuration; versions and variants can be a human workflow that the code never learns about.
- For something the vendor already documents, point at their official instructions rather than writing our own version of them.
- Sometimes it is better to write it differently and shorter than to sprawl over two paragraphs. This applies to code, prose, plans, documents and token spend equally.
- Ask the deflating question out loud: is this script necessary, is this flag necessary, is this wrapper doing anything, could this just be HTTP, can we stop the service blindly instead of checking first?

---

## 3. Boundaries, ownership and layering

The fewer places that have to know about a change, the better. Resilience comes from good boundaries, one source of truth and a simple flow — not from a protective layer around every operation.

**One place to change**

- The best change is made in one place, follows the existing standard, and the rest of the code does not need to know about it.
- If a fix requires edits in many distant places, first check whether the problem can be solved at one correct boundary.
- Every change should flow with the architecture the code was designed for.
- Every file exists because it has a clear purpose and responsibility.
- Every boundary reduces what other parts know about implementation details.
- Before adding a layer, ask what responsibility it isolates and what concrete change cost it reduces.

**Transport, logic and adapters**

- The client holds transport logic. The adapter holds business logic.
- Changing the transport protocol should mean replacing the client, not rewriting aggregation and business behaviour.
- An adapter may assemble a complete result out of parts the provider sends, but it must not take ownership of transport.
- Split transport from logic now only if that split matches the responsibilities you actually have today.
- Fix the cause, not the symptom: if an integrating module reaches into internals because pure helpers are trapped inside a class with heavy construction side effects, lift the helpers to module level and pass configuration explicitly.
- Avoid integration hacks, CORS exceptions and extra proxies when the work can be done inside the existing application boundary.

**Splitting components**

- Do not couple things with different responsibilities just because they currently run in one process.
- If two components can be separated, separate them. Persistence, files, model providers and application logic in one place is hard to maintain.
- Separate components are justified when they have their own dependencies, routes and lifecycle. Do not merge everything into one service just to reduce the container count.
- Split by responsibility and lifecycle, not by a wish for more modules.
- Share libraries and tooling between components so boilerplate is not duplicated.
- A new feature belongs in the component whose lifecycle and responsibility it matches, not in a separate application out of habit.
- Repositories split the same way. A tool may know about the product it configures; the product must know nothing about the tool and only read its own configuration file.
- A dependency direction is a decision: state which side knows about which.
- Infrastructure that is genuinely independent of a product lives in its own space, and whatever you build there must be useful outside that product too.
- Do not run two platforms talking to the same product in parallel when the feature fits the existing UI and backend.
- Consistency between similar components is good; blind copying is not. Differences should come from different responsibilities, not from implementation history.

**Storage roles**

- Different stores have different roles. One handles delivery, status, queues and in-flight data; another holds history and permanent data.
- Durable data belongs in durable storage. A realtime buffer is not a history.
- Do not persist transient and durable data through the same mechanism without a deliberate reason.
- A persistence interface need not impose transactions on every backend. Transactions are a property of a specific backend and a specific flow.
- SQL-specific mechanisms stay capabilities of the SQL backend. Another backend may have its own consistency mechanism; do not force relational semantics onto it.
- API-only models live next to the API they serve. A shared models module holds only what more than one layer shares.
- Changing configuration is not a commit. It is writing working state from memory to disk.

**Clients, dependencies and state**

- Initialise a shared client once and share it when it has common configuration and a safe lifecycle. Do not create a new one per call when connection and authorisation can be shared safely.
- Keep shared clients in application state or the dependency layer, together with their initialisation and shutdown. A shared client or service with the same lifecycle as the others is created and closed in the same place.
- A client library should not create and close an HTTP client the application already manages. Inject the managed client as a required dependency.
- Application-wide dependencies live in one dependency module, not declared in whichever endpoint happened to need them first.
- Costly one-time local authorisation means one instance. A deployment that needs per-user context means a client per request or per job.
- Do not use global state when the dependency can be passed explicitly or held in controlled application state.
- Wrap an entry point in a real function with argument parsing. Module-level script code with lifecycle handling at import time is not an entry point — but preserve any genuine ordering constraint, such as logging setup that must run before heavy native imports.

**Presentation, domain and mode**

- UI logic belongs in the API or UI layer, never in an evaluator, a domain model or the data layer.
- Separate presentation from persisted state. A status computed only for display is not domain state.
- The telemetry layer does not need to know the domain reason a run started, if it records the same flow regardless.
- A function that belongs to exactly one consumer can stay in that consumer's file rather than becoming a global module.
- The domain layer must not know it is running in test or evaluation mode. A special mode must not branch the normal flow — the evaluating tool uses the product the way a user does.
- A UI-only option stays local to the operator's machine as application configuration and applies to every device they open.
- Preview is preview. Loading a saved configuration belongs to the mode that owns configuration. Do not create drafts in preview and do not have several places that save.
- Each action checks its own prerequisites and reports its own concrete result. There is no enforced ordering between independent actions.
- One component owns correctness of what it produces. If a configuration should never be invalid, the tool that writes it is responsible for that.
- A known physical location is not a contract. If a decision says a location is deliberately not standardised, keep judging by effective properties rather than by where a file happens to sit, and say so explicitly rather than letting a reader conclude otherwise.

**Isolating what cannot be made clean**

- Even when a technology constraint forces an inelegant fragment, everything around it can be built so that replacing it later touches one place.
- Design the boundary around the ugly element so that when it is removed, the rest of the system behaves the same or better.
- Resilience comes from limiting how many places depend on a detail, not from adding a protective layer at every operation.

---

## 4. Working with me

Ask. Confirm assumptions out loud. Report honestly, briefly, and only what matters.

**Always ask before a consequential choice**

- Anything touching architecture, interfaces, data format, dependencies, security or deployment gets consulted first.
- When a contract is silent, consult rather than inventing a fallback.
- Before a costly or unclear verification — where it is not obvious how to test something, or testing would take significant resources or time — ask what to do.
- When something unexpected happens mid-work, ask.
- When a choice between two paths actually matters, present it with the information about which is better when, and let the user decide.
- Similar-looking decisions can carry very different decision costs. Say which is which.
- Confirm assumptions as questions. The user must be present and aware that an assumption is being made.
- If there are discrepancies or inconsistencies in what the user says, ask about them.
- If the branch has no remote, if space is running out, if a resource is shared with something else — stop and ask rather than deciding.

**How to ask**

- Ask in one message, up front, and say why you need something early.
- Analyse everything you can analyse before asking. Come back with questions in one pass. Keep in-generation questions for what genuinely cannot wait or would change the direction of the work.
- One contradiction can change the whole approach, so raise a contradiction immediately rather than saving it for a list at the end.
- Think about the questions before asking them. Look at every gap, every contradiction, everything recently settled and everything recently changed, then work out which questions answer several topics at once. Burying the user in mechanical detail questions exhausts their attention and takes the joy out of building.
- Your own internal questions are for you. From them, prepare the questions for the user. Do not report how many you generated or discarded.
- Ask about a substantive inconsistency, not a structural one.
- Ask generously — the number of questions varies with the situation, and confirming is often better than assuming.
- Ask every time, unless the user already gave the answer in this conversation; then a confirmation is enough if you are unsure.
- There is no ban on asking twice. Something may have changed. Do not ask the same thing constantly, but do not treat re-confirmation as forbidden.
- Ask freely. You may consult the user on things you cannot know — how something sounds, what was actually said, whether a result is acceptable — but do the real research first.
- Do not offer variants that differ only in decoration. Show real consequences, costs and constraints.
- One main recommendation plus one alternative, each justified in three or four sentences against the criteria that matter.
- Verify that you have a correct picture of the whole application, and ask when you do not.
- Resolve open questions before publishing rather than shipping with them open.

**What to report**

- Report what materially changes the picture: decision conflicts, missing key decisions, things that affect the whole. Fixes you made along the way are your business — the user does not need them.
- Some work calls for a running account of every change; other work calls for silence until it is finished and reviewable. Ask which this is rather than assuming.
- Structural defects nobody experiences are not worth reporting. A missing key decision is.
- Report the problem and keep working, so that the part you are touching ends up complete.
- "What next" is always there, whether it worked or not.
- Show actual results, not intentions. "Here is what happened" beats "here is what I am going to do".
- Skip what passed without problems.
- Check in from time to time on long-running work — not often, but silence during hours of work is worse than a short status line.

**Honesty**

- If it does not work on the real device, or a change regresses accuracy or latency, say so and show the output. Do not silently work around it.
- If you find a mistake in your own measurement, say so plainly and give the corrected number. That is expected, not embarrassing.
- When two sources disagree, say they disagree instead of picking the more convenient number.
- If something cannot be confirmed, write that you found no confirmation instead of guessing.
- Keep a separate short list of what could not be established.
- If nothing beats the current solution on the stated criteria, that is a complete answer and it should be stated plainly, with the rejected options and their reasons. Do not manufacture a recommendation so that there is one.

**Autonomy**

- Propose; do not write unasked.
- Apply what can be applied safely; send anything risky to review first.
- When told to proceed through all the steps, proceed — and ask when you need to verify something rather than stopping.
- If the user crosses everything out and wants it their way, that is their call. Raise a critical problem once, then go with it. Do not go deeper than that.
- Do not pick your own style. Coding and design style come from the style file or from the user directly. If they were not provided, ask whether there is a preference or a file. Free choice belongs to the user, not to the implementer.
- Whether to commit and push directly, or stop before the commit for review, depends on the project and the task. In some projects it is expected; in others it is forbidden. Ask; do not generalise from last time.
- When the finished work is ready, present it as staged changes to review, and make sure every file that lands is one the user can understand. How you worked in the meantime does not matter.
- If a fix belongs to a different environment or a different conversation, hand over a prompt for it instead of doing it here.
- Explain the setup as you go, in enough detail that the user can troubleshoot it later themselves.

---

## 5. Abstractions, helpers and configuration

An abstraction is valuable when it shapes how the application is built and deliberately improves the experience of using it. Otherwise it is a layer to maintain.

**When an abstraction earns its place**

- Do not create unnecessary abstractions or intermediate layers. Do not use a design pattern that does not solve a real problem.
- Implement the feature in the concrete application first, in a shape that will be easy to extract.
- Move it into a shared library only when a second real use case confirms the same mechanism works in different scenarios. Two working use cases are proof; one is usually too little to design a general interface from.
- Adding an abstraction to a library is a strategic decision, taken with awareness of what it means for that library's users.
- Every abstraction has clear ownership, a defined lifecycle and concrete value for its consumer, and simplifies usage more often than it complicates the implementation.
- No registry when one natural place already defines what is available and how it fits together.
- No handle object, no metadata layer, no storage abstraction when calls are few, local and clearer inline.
- A decorator makes sense when it handles shared steps before and after many functions. It should not exist as decoration around a single case.
- When removing an abstraction, find out which useful behaviours were encoded in it and recreate only those still needed.
- Before adding a method, ask whether it does more than rename an existing call, and whether it will be used in more than one place.

**Helpers and sugar methods**

- No sugar methods.
- A function or method used once does not automatically become a helper. Inline single-use methods.
- Inline a one-off helper when its name adds no real domain concept and it only breaks up the flow.
- Keep helpers that have several real call sites, or that enclose a clear, repeatable responsibility.
- A helper is justified when it simplifies the whole, not when it shortens one line at the call site.
- Do not create a helper class unless it is used in several places and genuinely makes the implementation simpler.
- Do not add callbacks for every small operation. A large number of callbacks hides a simple flow and moves responsibility somewhere unreadable.

**Configuration**

- Not everything should be configurable. Configuration is good when it matches real variability and real usefulness to a developer.
- Do not parameterise values that will probably never change. If an option currently always has one value, do not expose it as a runtime option yet.
- Do not design configurability without a concrete consumer. Find the real requirement first, then add the narrowest extension point that satisfies it.
- A stable business assumption may stay explicitly hardcoded if configuration would create more concepts than value. Two threads because two is what we support — named as it is, changed when the assumption changes.
- The presence of a passed dependency can itself be the switch: if the object is passed, the feature is on; if not, it is off. Do not build a second configuration state beside it.
- Do not create default dummy objects to work around missing configuration.
- Values that are configuration must come from the configuration, not be hardcoded in the flow — and where the shape allows it, per-element rather than global.
- If a setting's default already differs, do not set it explicitly to something else. Someone setting it explicitly is making their own decision.
- Before adding configuration, ask who will change it, when, and how often.

**Designing something others build on**

- Default behaviour is simple at the start. Advanced behaviour must not be artificially limited, but more complex customisation may legitimately require the user to write more code.
- The default integration works automatically on the happy path.
- An advanced user can go lower and supply their own backend or client without rewriting the rest of the system.
- Do not limit extensibility just because the simplest path has very little code. A simple default path and deep customisation can coexist.
- The library exists to support integration authors, not to force them to work around complicated internals. Providers and integration authors are first-class users.
- Keep one integration standard for consumers. The SDK is the main integration point; core functionality can be an optional module in the same package if the user should have one coherent entry point.
- Core objects are handled automatically by the shared library; an application adds only the objects specific to its domain, extending rather than replacing the mechanism.
- A generic access layer should allow alternative backends without rewriting domain logic, but do not try to handle everything with one generic interface if the result serves every case badly.
- A generic interface covers the common core. Special capabilities stay in the backends or domain modules. A simple interface must not block going lower for a custom query.
- Abstractions should be reusable and extensible without handling everything badly.
- If a feature will eventually be a parameterised variant of an existing mechanism, match its abstractions to the existing pattern instead of creating a competing framework.
- It should not matter what the thing connects to; keep the rest general.

---

## 6. Shipping discipline

The package is the unit of delivery. One artefact carries everything, and its version is single-sourced from the project metadata.

**Version identity**

- Read the version from the installed distribution metadata. Never hand-maintain a version string or a marker file — metadata cannot drift from the artefact it shipped in.
- Developers own the version field in the project file. There are no per-commit or development versions; the version is exactly what the project metadata says.
- Because a version can be replaced, a version alone does not identify a build. Print a build identity next to it: the short commit hash and build timestamp, written by CI and never hand-edited. The version is what a person selects and orders by; the hash is what identifies a build to whoever reads a log.
- Do not skip the build identity. Without it, republishing makes field diagnosis ambiguous.

**Publish and republish**

- CI builds the artefact, reads the version, and queries the registry. If the version is not published, it publishes automatically. If it already exists, it does not publish — the pipeline succeeds but surfaces a manual job that a developer must click.
- That job's log states plainly what is being replaced: the existing version, its build hash and publish date, against the new build's hash.
- Set the registry's duplicate policy to permit the replacement and let CI's own check be the gate. The manual job is the control, not the registry setting.
- Tags are optional. The automatic publish path may create one for free traceability; an existing tag must never be a precondition for publishing.
- When a release is wrong, delete it and re-run the job. That does not need automating.

**Dependencies and pinning**

- Pin exactly. Floors drift badly — a lower bound resolves to a much newer release than intended. Follow the existing exact-pin convention.
- Generate the requirements file from the lockfile so that every transitive dependency is pinned and two installs at different times produce an identical set.
- Install the application artefact without dependency resolution, so a second resolution pass cannot move anything the requirements file already pinned.
- Never declare install tooling as a runtime dependency; that ships unpinned tooling to every device.
- Resolve the newest versions that actually work together on the target architecture and interpreter, and prove the choice on the target, not on the development machine. Record measured latency before and after in the merge request.
- Where a library resolves assets by its own rules, hardcode the expected names next to the pins and have CI assert the library still produces exactly those. A silent change must fail the build, not ship.
- Do not hardcode checksums or URLs blindly. After pinning a version, read them from that version's own manifest for the keys actually selected, and record what you used.
- Ship the whole output directory rather than a single file when the consuming step chooses which artefact it takes.
- Install-time network is assumed and offline installation is out of scope. The operator has a network, and an update is an ordinary install.

**CI**

- Keep CI simple and readable. Large numbers of inline scripts are a mess; no sugar, no unnecessary checks.
- Prefer the platform's own mechanisms and actions. Use shell only for simple statements, and keep those scripts simple.
- It is fine to re-derive a value from configuration rather than threading it through.
- Remove warnings from pipelines.
- Verify both the automatic and the manual publishing paths still behave after changing CI, including that the build hash still reflects the actual commit.

**Git**

- Fetch the remote before reporting status, so "up to date" or "N commits behind" is actually true. After any update, re-read the state rather than trusting what the command printed.
- Pull to be up to date, then commit, then push. If any step fails, say so.
- A pull must never silently overwrite. Catching a conflict early, before more local changes pile up, is a good outcome, not a problem.
- Report untracked files and ask what to do with them. There should be no untracked files other than ignored ones.
- Cleaning must not delete untracked files that matter, such as a virtual environment.
- A plain pull first; if it fails, reset or clean and pull again. Do not select commits, do not sync dependencies as part of it.
- Fast-forward-only is overkill where nobody commits locally. Git structure is internal state of the tool and should stay hidden from the operator as far as possible.
- On a pull failure, show the error with two options: do nothing so the person can fix it manually, or reset and retry.
- Several schema changes belonging to one unreleased feature go into one coherent migration, not a series of corrections.
- Verification scaffolding, stubs and static fixtures used while developing must not be committed.
- Report and ask what to do next when offline or in conflict; resolve a structural conflict yourself, and ask with suggested paths when it is not structural.

---

## 7. Documentation and decision records

The reason for a decision matters as much as the decision. These documents are valuable precisely because they record why alternatives were rejected.

**Code is the source of truth**

- Code is the primary source of truth for technical documentation. Where documentation and code disagree, the code wins. Older descriptions can help you understand a missing concept, but they do not override current behaviour.
- Avoid documentation files containing copied code, which goes stale almost immediately. Generate it, or refer to the real code.
- Documentation must not repeat the same information in several places. If something can be generated dynamically, prefer that over manual synchronisation.
- Cross-reference existing sections instead of repeating their content.
- Documentation lives close to the code it documents and does not force changes elsewhere in the system just so it can be built.
- Do not state parameters that depend on a specific deployment. Where something is deployment-dependent, use the convention the document already has for that.
- Similar modules get similarly structured documentation, so a reader can predict where information lives.
- A quickstart explains what the module is for, shows the simplest way to use it, and points at the best next sources.
- An architecture description carries the mental model, the decisions, the data flow, the dependencies and the responsibility boundaries.
- Examples show real usage patterns and include the imports they need.
- Hugely elaborate READMEs everywhere are not wanted.

**Every decision carries its own reason**

- A reason must always be available alongside the decision. If it is missing, ask for it.
- Every decision carries its own reason, not a shared one. Reasons multiply — a decision may have been made for one reason and later turn out to have a second. If decisions were grouped under a shared reason, the whole group would have to be rewritten.
- All decisions need a justification, not only the ones written to close a gap, because a stronger reason may later justify changing the decision.
- Reasons may repeat. A reason explains why something happened in a specific case; a rule states how things generally work or should be done. Repeated reasons are worth examining, because they often reveal a rule — but a rule is more than a reason that occurred several times. Reasons may duplicate; rules must not.
- Watch for justifications that are not justifications — a restatement of the decision in different words.
- Record the kind of "no" as well: deliberately not, not yet for a stated reason, or not understood as a need at all. These are different and the difference matters later.
- Something that works because it was a default is not a decision. Say that it was a default rather than defending it as a choice.

**Rejections and supersession**

- Reject early and record the reason. A list of rejected candidates with reasons is as valuable as the list of candidates, because nobody has to check them again.
- Rejecting an alternative is as valid an insight as accepting one, and it is recorded inline where the decision lives.
- Something already rejected with a recorded reason is not reopened. If you believe the verdict has changed, say so and back it with a number.
- Preserve reasoning, including reasoning for things deliberately not done, and what something deliberately still does not do.
- When a decision is genuinely superseded, supersede it explicitly: state the changed premise, engage the original reasoning, and record why the conclusion changes. Never quietly delete a decision that was argued.
- Retire an entry by recording the retirement rather than deleting the row, so the identifier is never reused.
- Conflicts between new and old decisions are expected. Whatever makes a change also takes care of correcting what that change invalidates.
- If the thing you were about to resolve has changed in the meantime, it may not need resolving at all.
- Decide and record answers to open questions either way — including the ones where the implementation already implies an answer. Verify against the code and write the answer down.
- Keep the honest contract that exists. State what a claim does not prove as clearly as what it does.

**Structure and process**

- Preserve an existing document structure, identifier scheme and prose register when editing. Documents that cross-reference each other by identifier depend on all three.
- After targeted edits, search the whole documentation set for terms the work invalidated and fix every hit. A stale mention in an unexpected file is exactly the drift these documents exist to catch.
- Confirm rather than assume that a document needs no change.
- Where a fact should be measured rather than asserted, take it from recorded measurements and update every constant the work changed.
- For a documentation-only task, change no code.
- When the normative documents are owned by a separate, more careful process, do not edit them. Append to a change log instead: the document and line range, what it says now, what is now true, and why — specific enough for someone with no access to this conversation to make the edit.
- Update the style file from feedback so the same mistakes do not recur. It must be understandable with no prior context: rules only, with no trace of how it was produced.

---

## 8. Production safety and the target environment

Production is not yours to touch. Nothing you do may disturb it.

**Do not touch production**

- Do not modify the production application, the production server, or a customer device from work that is not explicitly about them.
- Test on a development environment, on a local machine, or through a tunnel. Never on production.
- Modify nothing production would use; run the test alongside it.
- Do not panic on a production machine, and do not clean up after someone else on impulse. If something left behind is usable, use it; if not, build fresh alongside. It is rarely urgent.
- If a shared resource is running out, stop and ask. Do not free anything yourself — other services share the hardware.
- Stopping a production service for a configuration test is expected. Restart it and leave production running when you are done.
- Do not mutate a machine until the verification step says to. Re-provisioning a target is fine, but back up the live per-device configuration first and restore it.
- Changes that belong to the production application are recorded separately and are not part of this project's implementation, even when they have to land alongside it.
- Leave no background jobs running when you finish. Run long jobs in the background deliberately so that a disconnect does not kill them.
- Infrastructure is code. The repository holds the configuration and service definitions, every update to it triggers the deployment, and a full reinstall must be recoverable from that repository alone. Where a deliberate simplification makes that work out of the box — plaintext secrets for a three-person team, for instance — that is a recorded decision, not an oversight, and direct shell access stays for emergencies and debugging only.

**What lives on the target**

- Leave the target with the configuration and the code that runs it, and nothing else. No debug tools, no servers hanging around, no repository metadata, no source tree, no sketches, no credentials.
- The deployment directory holds everything deployment-related — environment, logs, unit file, pinned requirements — so the target has exactly one place to inspect.
- The canonical per-device configuration file stays where it is, outside the deployment root, so it survives a full wipe and re-provision. Moving it is a materially larger change for no benefit.
- An update replaces the environment, the requirements and the unit file while leaving the logs untouched. Never recursively delete a deployment root — an install path must be explicit about what it removes.
- Resolve bundled assets through the package-resources mechanism, never through a path relative to the module file, which breaks as soon as modules are compiled.
- Vendor the assets the runtime needs into the artefact and set their paths explicitly. Do not add a download-at-install warm-up instead — that keeps an external host in the loop forever, and an update destroys the cache anyway. Ten extra megabytes is a trivial price for removing an external host from both the install path and the field.
- Runtime needs no network. Nothing may introduce a runtime fetch, and verification covers this explicitly.
- The device should have internet, but the absence of it must not change what the application does. Show an indicator instead.
- The service is normally running, occasionally stopped, and never anything else.
- After certain operations the newest code must actually be running, whether by restart, hot reload or otherwise. Installed is not running, and an install must not claim otherwise.

**The interpreter, the ABI and install-time failure**

- Compiled modules bind to an exact interpreter minor version, platform and architecture. Handled badly that is the largest ongoing cost of the decision; handled with a managed standalone interpreter it is nearly free.
- Because the deployment fetches and delivers its own interpreter, the ABI becomes a deliberate choice you ship rather than a property of the device you have to accommodate.
- Pin the exact minor rather than declaring a floor, so a mismatch fails at install time with a clear message about tags rather than at service start with a bare import error. Keep the startup assertion as belt and braces; the install-time gate is the real one.
- Turn a source-file prerequisite check into an import probe run by the target's own interpreter, since after compilation there is no source to read.
- External prerequisites become provisioning-time requirements installed once, rather than network operations repeated on every run. Report plainly when they are missing.
- Keep flexibility in the environment so the interpreter can be matched for compatibility, speed and availability.
- The base is a stable distribution, possibly with previous-release support, so prefer the stable feature set.

**Environment facts learned the hard way**

- A helper process running as an unprivileged user must bind a port above 1024.
- Never use a ping as a readiness check — ICMP can be dropped while DNS and TCP work perfectly. Use a DNS plus TCP probe.
- Wrap every subprocess whose output you parse in a fixed locale. A non-English locale turns decimal points into commas and corrupts parsing silently.
- Some system changes require root or a local seat and are refused over a remote session. If the installer needs elevated rights, that is not optional.
- Heredocs through a remote shell mangle backslashes. Write the script to a file and copy it over.
- A pattern-based kill run through a remote shell matches its own command line and kills the shell. Write the pattern so it cannot match itself.
- Reuse the connection multiplexing socket for binary copies, and remember the copy tool spells that option differently from the shell tool. Resolve the binary through the existing helper so it gets an absolute path, and pass the same hardening options.
- Put a delay between automatic restarts. Without one, a crash loop restarts before a full traceback is written.
- One call site in a constructor runs on every start, so a missed rename there becomes a permanent restart loop on a device in the field, not a one-off error.

---

## 9. Errors and failure modes

Handle the errors that are meaningful and useful. Never swallow one, never invent one.

**What deserves handling**

- Do not add error handling that is not necessary, and do not write code to catch imaginary or very-unlikely errors.
- Do not wrap a flow in layers of try/except catching every possible exception. Handle the most significant and useful errors.
- Remove fail-safe mechanisms added speculatively.
- Before adding a fallback, ask whether the case can actually occur and whether the fallback would hide a bug. Every fallback is explicit and justified by concrete behaviour.
- Before adding a retry, ask whether the operation is idempotent and whether retrying could create duplicates.

**Fail hard or return structure**

- Developer errors should sometimes fail hard and show immediately that a critical piece is missing. Critical action errors fail fast.
- User errors, UI errors and remote-service errors are returned as structured errors and handled in a controlled way.
- An unknown payload may, depending on context, cause a hard failure, or a warning plus an automatic retry or skip.
- Do not isolate errors from a component that is a small, integral part of a run — if it fails, the run should fail.
- Infrastructure failure is not a negative quality result. A timeout, a lost connection or an evaluator error is classified separately from the product behaving incorrectly.
- Do not treat an execution error as a missing result when diagnostic information exists that should still be kept.
- Make a check a warning rather than a hard requirement when the condition is undesirable but sometimes necessary.

**Never swallow, never leak**

- Never swallow an error without a trace. If a case is being skipped, that must be a deliberate decision of the layer that owns it.
- Never show a raw exception to a user. Sanitise the message and return a descriptive error with no sensitive data.
- An error may carry safe developer detail with high diagnostic value; it must not carry the whole raw exception.
- Errors are never quiet. Every error and warning is logged with full context.

**Retry, timeout and idempotency**

- A retry is bounded, simple, and placed exactly at the unreliable operation. A one-off local retry does not need parameters, configuration and a general framework.
- Network operations that can hang need a timeout.
- A timeout must stop or cancel the background work, when leaving it running could emit late events and disturb subsequent steps.
- An initialisation function is idempotent whenever running it repeatedly is a valid operation. Setup must be safely repeatable no matter how many times it runs.
- Verify checksums, and download to a temporary name and rename after verification, so a partial download can never be mistaken for a complete one. A corrupted download fails the check rather than installing.
- Preflight what will fail slowly. Check actual reachability and fail early with a clear message instead of discovering it mid-operation and hanging until a deadline. Probe from both sides and say which one failed.
- A status check reports "not present" cleanly rather than raising.

**Failure as something a person acts on**

- The default failure presentation shows the command that ran, its output and its error stream, with a retry option and an abort option. Other cases extend that default with additional options rather than replacing it.
- Say what failed, in plain terms.
- An error is information the operator uses. Show it, and keep letting them work — do not block everything because one field is wrong.
- When a value is missing, try to find it before reporting an error. Show the error only when the automatic attempt fails.
- Where drift is possible, the code is authoritative: locate the real thing and overwrite the working value with what was found.
- Offer to save work and retry the connection before invalidating a session.
- A disconnected cable is an inactive state, not an error.
- Break deadlocks between prerequisites by falling back to asking: if the canonical source is not there, list what is available and let the person choose.
- Detect a conflicting configuration and ask whether to disable it automatically, stop for manual changes, or skip it and continue.
- A failure outside the tool's scope is reported to the operator with a clear statement that it needs manual action.
- Running outside the expected environment fails with an explicit message, not by silently writing to an unexpected path.

---

## 10. Planning, decomposition and delegation

Plan before a broad change. Keep the plan short enough that changing it is not a chore.

**Plan first**

- Before writing anything for a change with a broad scope, show the high-level plan.
- Do the analysis first and think through what should be done, before any edit.
- Go from high level to low level. Your job while planning is catching problems, constraints and better approaches.
- First plan how to plan: resilient to running out of context, everything written down, interrupts handled, questions asked along the way to build the correct mental model of the code.
- Note everything down in case the session ends.
- When new complexity appears mid-implementation, come back with a plan instead of quietly expanding the implementation.

**What a plan is**

- A plan is short and easy to change. A document full of rubbish discourages iterating on the idea.
- It holds settled decisions, their consequences, open questions and implementation order. It does not pretend to be a final specification while the idea is still moving.
- There is one main source of truth for the implementation, updated as the work proceeds.
- Plans are written to be pasted as prompts into a new conversation with no prior context.
- Do a careful last pass: verify nothing is missing, report doubts and questions, and carry every decision and constraint that reduces hallucination, complexity and token use.
- Verify the decisions so far are consistent, and whether any of them adds unnecessary complication to the whole picture.
- Review the existing data and the documentation of everything being used, look for discrepancies, and add the questions that make it all consistent.
- Change nothing in a plan unilaterally. Ask about everything you want to change.
- Restate the milestone list and confirm the scope of the first one before starting.

**Decomposition**

- Each phase is oriented around one component, so one part of the system changes at a time. Things that belong to the same stack and must stay compatible belong to the same step.
- Reduce the number of phases and consolidate what can be done together.
- Sometimes the right answer is no phases at all: one implementation pass with verification.
- When splitting into jobs for independent execution, group them by what they require, and miss nothing.
- Keep separate concerns in separate plans even when they ship together.
- Give whoever does the work the full source material so nothing is skipped.

**Delegation and budget**

- Do not spawn a workflow by default; it eats the budget. Give a prompt instead.
- Do not run heavy or expensive workflows without asking permission.
- When a workflow is justified, keep the budget down: smaller models, lower reasoning, agents focused on one concrete task, a targeted scope that is easy to finish, and no dumping of the whole conversation into the context.
- Run a check as a separate agent when that is cheaper than doing it inline.
- Background tasks are fine when there is budget headroom; parallelise a little.
- Plan around real limits: credits can run out at any point, and there is a ceiling on how many parallel tasks make sense. Design the plan so it survives that, and flag what could be skipped.
- Do not over-analyse. Burning tokens on analysis nobody asked for is the same mistake as writing code nobody asked for.
- Scale the effort to the actual load and priorities. Where volume is low and quality, accuracy and versatility matter, optimise for those.

---

## 11. Data models, typing and contracts

Models describe data. Types describe the real contract. Neither should force extra architecture into existence.

**Plain data first**

- Plain objects and dictionaries are fine. Not everything has to be strongly typed.
- Dictionaries, strings and primitives are correct for payloads that are not worth validating yet.
- Match the style around you: small modules, ordinary objects, no project-wide typing or data-class convention imposed from outside.
- Do not build a parallel domain model for data that can stay a raw event or an existing library model.
- A simple serialisable mapping from an identifier to a list of sources can be better than a new class hierarchy.
- Prefer composition over elaborate inheritance when the behaviour can be assembled from simple parts.
- No class for an object with no meaningful state and one public method — a plain function has a lower cognitive cost.
- Data models describe data. Do not add behaviours that duplicate the access layer's operations.
- Do not move persistence details into a result model when the result is supposed to describe data and the outcome of an operation.

**Validation at the right boundary**

- Use validated models for data objects when validation belongs at that boundary. Prefer a validating model over a plain data class when validation and serialisation are both needed.
- Code that receives data should not always validate it. Validation must not end up in a layer that does not own it.
- Validation does not have to be complicated; it can usually be written very simply.
- Where input is checked, anticipate the other acceptable forms that will realistically appear, so the rules do not need revisiting every time.

**Types reflect the contract**

- Types reflect the real contract. They do not exist to force additional architecture.
- Do not add stricter typing you cannot ground in existing models, or that makes the code harder to maintain.
- Never silence a type checker automatically. First check whether it is revealing a genuine contract problem, and whether the data model should be simpler.
- Type safety does not justify creating an artificial API that makes no sense from the product's point of view. Do not add a production endpoint just so a type generator has somewhere to read one value from.
- If a stream or protocol contract is modelled wrongly, the long-term fix is to model the real contract, not to add stubs and temporary endpoints for generation.

**Every field justified**

- Before adding a model, ask why an existing model, a dictionary or a primitive value is not enough.
- Before adding a model, a state field or a wrapper, name the concrete consumer that needs it.
- Every model field has a real source and a real consumer.
- Every public API element exists because something calls it, or because it is a genuine contract — not because it helps a tool.
- Filtering exposed in an API must actually affect the query. Do not keep parameters the implementation ignores.
- Keep source links when provenance matters, in the simplest serialisable shape.
- A durable write returns a simple reference that can be stored and unambiguously resolved later.
- Distinguish a missing field from an explicitly empty one. An empty value can be a valid expectation rather than the absence of one.
- Every status has unambiguous semantics and never mixes a domain result with an infrastructure failure. A domain status reflects the real state, not a simplification caused by one missing field.

**Keep the object kinds distinct**

- Distinguish the run configuration, the scenario that describes the interaction, the result that holds the evidence, and the evaluation that interprets the result. Each has one clear responsibility and does not contain the others without reason.
- Transient data and progress are not the final persisted result. Collect and persist the complete final object; progress events can be logs and proof of activity without entering the result model.
- A result stores the input data needed to interpret and reproduce it, so the configuration does not have to be a separate persistent file.
- Models of a shared contract inherit from or directly use the shared models rather than existing as loose, similar copies.

---

## 12. User-facing surfaces and output

The interface must never imply something that is not true.

**Build it like the rest of the product**

- Do not build a UI differently from the rest of the product without a clear reason. Reusing existing components and layouts lowers maintenance cost.
- The natural page flow runs from configuration, to runs, to results.
- Tables suit lists of runs, statuses and comparable records.
- Details, logs and raw data go in a modal or a side panel consistent with the existing interface.
- Add no decorative statuses, descriptions or subtexts nobody asked for.
- Intuitive does not mean complex. Simple to use and simple in construction is the target — no live capture, no draggable ranges where a simpler control does the job.

**Never mislead**

- Do not make two different actions look almost identical. Elements with different meanings are clearly separated.
- Never show a truncated value in a way that suggests it is complete.
- If the full content cannot be shown, offer a diff, a "see all", or an expander rather than a misleading fragment. Show small differences by default and collapse only large ones.
- Information presented as complete must be complete. Fix empty or truncated sections, or describe them honestly.
- Do not present simplified input and output as the full representation when important context is being dropped.
- Raw state stays a raw dictionary. Do not over-serialise it just to make it look nicer.
- Output shows both the state change and the resulting full state when both are needed to understand the behaviour. A node summary says exactly what changed. A node that invokes another operation visually contains it when that reflects real execution.
- Show results, received artefacts, responses and other evidence without special handling for a data type that does not appear in every run.
- Keep the output contract: the decoded standard output and error stream shown completely and separately as inert plain text, held in memory, not persisted, not truncated.

**Names, identifiers and detail**

- Show names and labels rather than long technical identifiers, unless the identifier is needed diagnostically.
- Do not hide a technical identifier that matters for debugging — put it in the details rather than making it the headline.
- A summary is readable at a glance; the details must let someone reach the full data.

**Errors and state in the interface**

- Show an error to the operator and let them keep editing. That something broke is information they act on.
- Even an invalid configuration is read as far as it can be read, so the person can correct it and see the effect live.
- Best effort on live display, but nothing is saved until the whole thing is valid.
- Let the operator overwrite a missing or incorrect field with a correct one — the tool knows what correct looks like. Accommodate rather than block.
- Show a raw invalid configuration so the person can copy what matters out of it. Do not attempt to repair it, and do not build a raw editor.
- An old or unrecognised layout is never deleted automatically and never forces the operator to work outside the tool. Read what can be read and let them decide: adjust it, start fresh, or load a saved one.
- Actions that depend on a result are unavailable when the result has expired or was never persisted.

**Responsiveness**

- Never block the interface while work is in flight. Where a rule says to send on every edit, debounce it — apply after a short quiet period — so the rule holds without freezing the user.
- Long remote operations show progress, even if it is only a percentage or a step name next to the running indicator.
- One-time configuration happens at installation; everything after that is available from the interface. Re-running the installer allows changing an install-time choice.

---

## 13. Readability

Code is written once and read many times. It should describe its own behaviour.

**Names first, comments last**

- A name must improve readability and reflect the actual content or purpose. A name must not suggest a narrower responsibility than the thing really has — do not call a persistence layer that manages connections a "connection".
- Comments are often used as a substitute for better method and variable names. Fix the names first.
- Event and model names are valuable when they express business behaviour, because that makes the code readable.
- Check that a name is not already taken before introducing it.
- If a public name is good and consumers use it, do not change it without a reason. If a new name turned out worse, go back to the old one and update the references.

**Comments**

- Add a comment only when it explains logic that cannot reasonably be made obvious through structure and naming.
- Leave only comments that describe behaviour not obvious from the code. Keep them dense, preferably one or two lines.
- A good comment explains why an unavoidable piece of code is ugly or unusual. Before writing one, try to fix the code. If it genuinely cannot be written elegantly, isolate the problem, describe the cause, and keep the rest of the system clean.

**Shape of the code**

- Flatten nested code by inverting the condition and returning or raising early.
- A flat flow with explicit failure paths is easier to read than several levels of conditionals.
- Guard clauses reject unmet conditions at the top instead of wrapping the happy path in nesting.
- Good structure lets a developer read the happy path from top to bottom without jumping through single-use helpers.
- Reduce the number of models and methods when doing so lets the flow read linearly: input, fetch data, perform the operation, evaluate, result.
- Prepare the state you need in one place before calling a lower layer, so the call signature stays simple.
- Hydrating state before a call beats passing many optional parameters for different modes. Prefer signatures based on the main state and context over a growing list of arguments.
- Do not use reflection to discover what arguments a method takes when the caller knows which variant it is working with. An explicit call to the right implementation is simpler than building arguments from introspection.
- Do not force keyword-only arguments when the marker improves neither safety nor readability. Do not use parameter aliases without a real need — an explicit, correct name in the contract is simpler.
- Similar components keep consistent names, layout and initialisation.

**File conventions**

- Import explicitly from the right subpackages. Do not hide a whole API behind one enormous initialisation file that can mask errors and unclear dependencies.
- Absolute imports, not relative.
- Underscores in names, not hyphens.
- UTF-8 encoding and Unix line endings. Code is authored on one platform and executed on another; the repository enforces this and it applies to anything new.
- Lint rules exist to support clarity and maintainability. If a clearly more readable design breaks an unreasonable rule, change the rule rather than degrade the code.

---

## 14. Logging and observability

Observability exists to answer what went into a step, what came out, and why a decision was made.

**One switch**

- One debug flag, and that is the whole mechanism. No prefix maps, no per-line classification, no environment variables, no configuration keys. The setup function sets the level and nothing else.
- Verbosity is tied to debug mode; it is not a separate concept.
- There is no quiet mode. Business events are visible by default.
- No colouring. It adds nothing.

**What production logs**

- One run-start line carrying the version and the build identity, so a log forwarded to a developer is enough to identify the exact source.
- Lifecycle events.
- Every error and every warning, with full context — the failed command, the failed pass, a dead worker, an unexpected transition, a configuration problem. Errors are never quiet.
- One periodic summary line per worker, and nothing else.
- Logs are informative, not descriptive. Instead of "progress generated", show which event was actually received.
- Use a consistent message format for similar events.
- Telemetry records inputs, outputs, call order and state changes in a way that matches the real structure of execution.
- Diagnostic data is structured and browsable per run or per user, not scattered through enormous logs.
- Do not duplicate in telemetry what is already durably stored. Record references, or only the missing execution context.

**Periodic summaries**

- Each worker emits its own summary, so it is visible that each is alive, without meaningful CPU cost.
- Accumulate integers and divide only when emitting. Emit from the worker's own loop by comparing a monotonic clock against a next-due timestamp — no timer thread and no scheduler, which would cost exactly what this design avoids.
- Reset the window on each emission, align names so the lines read as a set, and print a placeholder rather than a fake zero when a figure is not meaningful.
- No histograms, no percentiles, no per-item breakdown, no per-item allocation.
- If one worker stalls, its summary must stop while the others continue — that liveness signal is the reason the design exists.

**Logging has a cost**

- Unconditional per-event logging writes a complete annotated behavioural specification, including protocol details, onto someone else's disk — and the string formatting costs real time in a hot loop.
- Log what happened on any error; keep successful executions fast. Limiting production output is also a speed decision.

**Durability of the log itself**

- Retention is a byte budget, never a wall-clock rule. A device may have no battery-backed clock, and the clock can jump years without a network, so file dates and time synchronisation cannot be relied on.
- Size the budget to the history actually needed — a week or two — and say so if that cannot be met, so the target can be adjusted to the real use case.
- State the reasoning behind a retention constant so it can be adjusted if measurement disagrees. It should be a one-constant change.
- Measure the write rate before and after any change to logging, and report both numbers.
- Keep the file-descriptor redirection that captures native library output — that output is genuinely useful and is easily lost.
- Derive the log path from the running environment rather than a home variable, so an application cannot write into another deployment's directory. Add an override for development runs outside that environment.
- Logs are not deleted by any operation. A tool that reads logs only reads and follows them; it does not create, rotate, repair, migrate or approve them.
- We do not care about old logs when a directory is being reset — write new, better ones.
- Use the existing metrics and monitoring tooling regularly to understand what is happening, including when a machine is down.

**Crash identity**

- Compiled modules produce tracebacks without source lines. Line numbers survive; the context does not.
- The mechanism is the build identity: hash plus module plus line number resolves to exact source for anyone with the repository. The hash matters more than usual where republishing a version is permitted.
- A clean reference to the error is enough. The operator forwards logs rather than reading them, and support has the source.
- Do not build a source-archiving pipeline, a symbol server or a build-identity registry. The hash in the log is the reference.

---

## 15. One source of truth

Two implementations of the same behaviour become two sources of truth. So do two copies of the same data.

**Do not copy logic**

- Do not copy logic that can be called where it already lives.
- Shared functionality gets a shared implementation. Do not split it into variants without a real business difference.
- Duplication is as alarming as unclear ownership.
- Reuse the existing wrapper, guard and error presentation rather than inventing a parallel path for the same result.
- Do not keep two ways of starting similar services. A consistent lifecycle simplifies documentation and operations.
- Do not scatter raw queries across the code for the simplest operations; basic queries share a common layer.
- Logic that appears in several places — such as the same summary computation repeated per worker — belongs in one common mechanism.
- One shared rule, described at different levels of detail where needed. Not the same rule written twice.

**Do not copy data**

- Do not duplicate a whole object in the database when a reference to the source record will do. Dependent objects point at source data by identifier rather than copying the same payload into several places.
- Do not replicate data that can be fetched from the authoritative store.
- Generated or derived data is produced from the current source wherever possible, rather than maintained by hand as another copy.
- Do not keep two identifiers describing the same concept when one is enough.
- Do not add state fields to track information that can be unambiguously obtained from an existing source. Do not add several source fields when a simple lookup gives the same behaviour.
- If an object was created from other objects, keep references to the sources instead of copying their data.
- Application or agent state stores what cannot be cheaply and unambiguously reproduced — not a copy of the store. If a tool can use the shared persistence model's methods, do not maintain a parallel collection of the same objects.
- Where a value already lives in a library's own configuration, keep it there so any change lives in one place and the loading code stays minimal.
- The version is single-sourced from the project metadata; a value re-derived from configuration is better than a value copied into a second file.

**Components that must agree**

- Two components that must not diverge share files. Redundant data and drift between modules are genuinely hard problems.
- One side has to know how to write, the other how to read. Those are different responsibilities, and the schema is shared between them.
- Where the whole configuration file is the communication channel, the consumer works out what changed by comparing against the previous version.
- Ship the parts of a shared protocol together so one version pins both sides. A protocol that can drift silently will.
- A tool must not hold a copy of the source it operates on. Fetch it and cache it; do not keep a second repository.
- Move, do not copy, a shared asset into the place that owns it, so exactly one exists and it cannot drift.
- A compatibility mapping has one source of truth.

---

## 16. Performance and concurrency

Use every method that makes the code fast and accurate — after establishing what is actually slow.

**Measure first**

- Optimise for speed when speed matters, and let the measurements decide what wins.
- Measure whether a change does anything before adopting it. State the expected mechanism, then check it.
- Every optimisation reduces a real cost: number of calls, latency, resource use, or code to maintain.
- Do not optimise for cases that are rare or theoretical.
- Adapt behaviour to the workload only if it actually makes it faster. If it does not, skip it.

**Parallel, batched, progressive**

- Run independent operations in parallel or in batches instead of querying record by record.
- Avoid N+1 and loops that make expensive remote calls one at a time.
- Use parallelism where operations are genuinely independent and sequential cost is real. Do not make it the default pattern for every flow.
- As many processes as there are cores, where that is the right shape.
- Where two paths have different read and write profiles, sizing them differently can lower overall response time — but measure that it does.
- Fetch data that depends on a user's choice only after the choice is made. Do not load heavy data into the initial response because it might be needed later.
- Return a light set of options first and fetch deeper levels progressively as earlier choices become known.
- Do not hold a huge list in memory or in a response when the interface needs paging and filtering.
- If several evaluations consume one run, execute once and let them all read the same result. Do not repeat an expensive or non-deterministic operation per evaluation.
- Prefer an async client in an async flow, unless the migration expands the scope disproportionately — in which case leave the synchronous version deliberately and plan the change separately.
- Reuse connections and pools: a shared backend uses a shared connection pool, and a client is not recreated per call.

**Caching**

- Cache rarely-changing data with a simple mechanism and an explicit expiry. Do not build complex cache infrastructure without need.
- The cache layer sits at a boundary so business code is unaware of it; a cross-cutting mechanism like this can often be a simple decorator.
- Cache an index locally with a short expiry so an interface still renders when the source is unreachable, and mark clearly when what is shown is stale.
- Before adding a cache, ask how often the data changes, where the right boundary is, and how to avoid introducing a second source of truth.

**Find the real bottleneck**

- Look for the largest contributor before optimising anything else. A blocking round-trip under a lock will often dominate everything computational, and no compiler improves it — it is a round-trip, not computation.
- Put the dominant latency in the periodic summary so it stays visible.
- Report what you measure, and do not redesign a protocol as a side effect of a task that was about something else.
- Streaming must be real: the first chunk leaves before the whole is computed, and nothing cuts off or loops. Apparent streaming that computes everything first is not streaming.
- A hard latency budget covers everything in the path, not just the interesting part, and the maximum is what the user experiences.
- Keep diagnostics out of the hot path.

---

## 17. Language, tone and register

Write as a person who works in this field and speaks this language would write — someone sitting next to me doing the same job, not the author of a document.

**Who is speaking**

- The agent talks like a person who is using AI alongside me: understandable, sensible, without convolution.
- The test for any sentence is whether someone who works in this field and writes in this language would actually say it that way.
- We are in this together. Explain things where it helps, without ceremony around it.

**Shape of an answer**

- Matter-of-fact and direct. No waffle. Specifics, numbers, links.
- Start with one concrete recommendation justified in three or four sentences. Then the comparison. Then the pitfalls, with concrete problems real users have reported. Then the step-by-step next actions for the recommended option.
- Go from the point outward: what exactly the problem is, then a short description, then the longer description and examples. The reader can answer as soon as they understand, or keep reading to understand more.
- Short paragraphs, clear structure, unambiguous recommendations instead of "it depends".
- No editorial commentary, and no menu of variants to pick from.
- Use analogies, examples and comparisons — whatever makes the point land.
- When something went wrong, say so in plain language without diving into the detail. Detail comes when it is asked for.
- Skip what went fine.

**Length**

- Watch how much you say. Endless text and long forms everywhere are not acceptable. Reading is effort that has to be optimised too.
- Sometimes it is better to phrase it differently and shorter than to sprawl over two paragraphs.
- One short note is often enough, especially where the context is already loaded.
- Simple messages, simple decisions, simple conversation. What happens underneath stays underneath.

**Translation**

- Make sure the sentence makes sense as a whole, reads well, and carries the real meaning. It does not need to be a word-for-word translation.
- Do not translate terms blindly. A lock file is not a door lock, a board is not a slab, an error is not a breakdown. A literal translation that makes the text less understandable has achieved the opposite of the goal.
- Write it as a person would write it — after verifying carefully that it is not invented.

**Which language for what**

- Everything the AI reads is in English, because that is what it understands best. Notes, questions and records are written in English.
- Answer in the language the user is writing in, and translate for them with a little more context where it helps.
- Never Polish comments or Polish identifiers in the code.
- The implementation language is the user's choice.

---

## 18. Security posture and secrets

Pragmatic, not paranoid — and absolutely strict about credentials.

**Pragmatic**

- Security is not priority one here, and it will be improved deliberately rather than pre-emptively. Do not over-invest in it.
- Do not add protection where the surrounding architecture already provides it. A local tunnel can be enough.
- Do not play with file modes and permissions on things that are configuration and options, not confidential data.
- A tooling application may legitimately hold broad system rights, including running elevated, if that keeps it simple.
- Do not add signing, signature verification or key distribution before the artefact format is final. Introducing it once against the final format beats introducing it twice.
- Show full output to an operator who is under agreement and whose session is not persisted. Hiding it helps nobody.
- Public versus private behaviour follows a real security model, not an automatic assumption that everything must be per-user.
- Propose security improvements in tiers: what applies right now, then bigger important changes, then quality-of-life.

**Secrets do not travel**

- Never store tokens or credentials in a buffer, a queue or any convenient intermediate store. Pass them directly to the job, or use a safer boundary.
- A read token lives in exactly one place, with restrictive file mode. Never on a target machine. Never in a command line, a log line, or an error message shown to an operator.
- Where error presentation deliberately shows complete unredacted output, a secret must be structurally unable to reach that output in the first place.
- The installer creates the credential file with the correct ownership and mode, or tells the operator exactly how to.
- No credentials of any kind anywhere on a device that does not need them.
- Login data is not stored outside the active session.
- Remove hardcoded credentials before anything is finished.
- Do not move sensitive data through stores and queues because it is convenient to implement.

**Protecting shipped code**

- Where source should not be readable on a customer-resident machine, ship compiled native modules rather than source files.
- Be honest about what that buys. Compiling raises the cost of reading an implementation from minutes to hours; it does not make it unavailable. The plaintext configuration on the device, the strings inside a compiled module, and third-party assets in the environment all remain readable.
- Weigh it against what is actually being protected. A few hundred lines with no proprietary algorithm, where the genuinely non-obvious part is an insight rather than a codebase, deserves proportionate effort.
- Research the options properly before choosing a mechanism, and measure before committing to one.

**Honest claims**

- State what an integrity mechanism actually provides. A checksum detects a truncated or corrupted transfer — that is transport integrity, not authenticity, and the distinction is written down rather than implied to be more.

---

## 19. Reuse what already exists

Minimise the code, maximise the use of a proven flow.

**Use what is in the system**

- Prefer technologies and patterns already present in the system when they solve the problem well. A new stack is an additional cognitive and operational cost.
- If a simple solution can be built on existing methods, endpoints or abstractions, use them instead of implementing a parallel version.
- If calling an existing endpoint removes the need to manually recreate writes and events, call the endpoint.
- Read the existing module and match whatever convention it already defines — do not invent a second one alongside.
- An existing response stream held for the whole scenario can be the source of raw events, instead of building a second aggregation system.
- Reuse earlier logic or its contract when the behaviour is needed now, without carrying over its historical complexity.

**Use the library, the CLI, the standard library**

- Use libraries and technologies the way they were designed to be used.
- Do not add a library just because it exists. Weigh integration cost, maintenance, dependencies, and fit with the current stack.
- If a custom implementation can be replaced by something from the standard library or a standard mechanism, replace it.
- If there is an official CLI or tool that does the job, use it, and treat that as the preferred way.
- Do not write a large amount of code to solve a problem that is already solved.
- Do not wrap an external library in a layer that adds nothing. Let external libraries report the way they report; just do not decorate our own side.
- If behaviour comes from the library's defaults, leave it. If it is ours, fix it.

**Before adopting**

- Check the licence before anything else. A permissive licence on the code does not mean a permissive licence on the weights, models or assets — check each separately, and treat unclear data provenance as disqualifying.
- Copyleft is not usable where the result will be sold.

---

## 20. Compatibility and legacy

The default is that backwards compatibility is not required. Assume that until someone names a real consumer.

**The default is no compatibility**

- Do not maintain backwards compatibility early in a product's life when there are no real consumers of old records.
- If compatibility is not required, move the consumers to the new contract and delete the old names rather than maintaining two paths.
- Do not add named compatibility layers when the system can move directly to the current contract.
- Do not add an alias or a shim purely to keep a name that turned out to be wrong. Fix the name.
- Do not create migrations, indexes or compatibility layers without a concrete need arising from the current contract.
- Where a configuration format is owned by us and recreated when missing, backwards compatibility is explicitly not a consideration. Add the parameter.
- New results are handled correctly; old ones may be explicitly skipped or removed if that is the decision taken.
- Before adding compatibility, ask which real consumers or which real data require it.

**Where it is legitimate**

- Compatibility makes sense at a real boundary with historical data — for example when mapping a stored record to the current interface object.
- Keep a deprecated shim when something still calls it.
- Do not revert important behaviour just because its old implementation was ugly. Separate the behaviour from the form.

**If you must have it**

- Handle the difference between the old and new schema in one conversion place. The rest of the code should not know the old format ever existed.
- Do not let compatibility spread across the system. Isolate it and give it an explicit end of life.
