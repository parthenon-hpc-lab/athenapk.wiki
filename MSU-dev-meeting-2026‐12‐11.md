# AthenaPK Developer Meeting Notes December 11

**Attendees:** Tony Romero, Ian Freeman, Carolyn Wendeln, Tom Behling, Jax Wysong, Will Charles

## Roundtable Updates

### Tony

- Pulled in most recent parthenon update to AthenaPK sparse packs update
- Will need to be reviewed
- Still working on independent study parthenon thing - adding constrained transport
  - Wants to review Jax’s CT stuff

### Ian

- No changes since last meeting
- Reran some previous tests using singularity-eos
  - Slowdown now spans 1.5% down to 0.25%
  - From time starting to time finishing
    - Varies by architecture
  - Not as dire as previously thought
- Will open a PR before the holidays
  - Tony suggests to mark it as work-in-progress and open asap

### Jax

- No new changes since last meeting
- Working on first-order flux correction with CT
  - Some extended discussion on strategies for implementing first order flux correction
  - Discussion on the proper use, if any, of if statements in GPU code

### Carolyn

- SPARTHA paper almost done
- Still have to upgrade from legacy packs to sparse packs
- Volunteering to update parthenon hydro as she updates SPARTHA to sparse packs
- Wants to add characteristic reconstruction, eigenvalue decomposition to AthenaPK
  - Want to compare results to other codes
  - Jax says: this was also on his todo list

### Tom

- Put in two small PRs for summary outputs and for analysis variables (formerly referred to as derived fields, but derived was semantically overloaded)
  - Philipp put notes on both of them to make significant changes
- Philipp informed Tom: there exists “virtual fields” in parthenon (supposedly not in documentation) that could be helpful for, or perhaps used as, the analysis variables Tom was implementing
- Eventual goal: be able to define some custom field in the input deck, and AthenaPK will construct it for you
- Ian: Did Adam ever push his python stuff?
  - No, he has not
  - Ian: it would be very useful for this
- Virtual fields are specifically dependent on sparse packs
- Tony: feature sounds extremely useful, so if we need to get more hands on this ball that’s fine
  - Thinking maybe Philipp would have good ideas on how to do this
- Tom: Philipp suggested doing an internal fields registry
- Still working on energy transfer outputs
  - Leonard Kasselman has an ET analysis tool, but Tom has had some issues using it when using multiple GPUs - suspecting communication issue
  - On multiple GPUs it would run 50-100x slower
- Tom notes: most recent version of parthenon adds spectrum output
  - It is fast and you can do it very often
  - It is not documented anywhere
- Will be reviewing decaying turbulence problem generator
  - One thing is: there are unit tests in there used to test the problem generator
    - To get that working: made the cache2 library available by making some cmake changes
  - Tom: Should I suggest the tests to be a separate PR from the PG?
    - Tony: Sounds like it should be fine to have it in one PR

### Will

- Not in active development

## Git Discussion

- Tony wants to talk about managing PRs
  - Volunteered to be the first PR manager / tsar
- Practice: Always assign it to yourself, and assign reviewer to Tony
  - He will look at it, and then decide whether to review himself or assign it out to somebody
- We need to add labels for when we do eg MSU internal review
  - Like able to indicate that at least some of us already looked it over
- Ian: where did we land on forks vs branches?
  - Tony: We decided on doing branches
- We all work in our own branch
- Tony: majority of branches are stale by a lot
  - Only \~15-20 active branches at the moment
- It is actually pretty manageable
- Tony: only reason for forks would be if we have code we don’t want to share
  - But we are the main developers so this is probably not a concern
- Stop developing in forks now, and slowly transition to branches in the near future
- Want to avoid situation where somebody opens a huge PR for their personal branch with very many additions
- Jax: I’m waiting for CT to get merged, and in the meantime I am developing additions to the CT thing, so what do I do?
  - Tony: branch off from that branch, and don’t do a PR for that one for now
- Tom: It’s also fine to have local branches that you don’t commit back
- Will: how will we deal with duplicate work / correct order of addition for new features?
- Tony: basically Philipp is currently the single point of failure for that type of coordination
  - Part of the point of this meeting going forward is to regulate ourselves from the bottom up
- There exist a bunch of issues opened by Ben, Philipp, and Forrest in May
  - Question maybe for Philipp?
  - LLM generated issues - maybe we point an LLM at all the issues and see which matter
- Tony: If you want a feature, good idea to open issue first
- Whenever you do a PR open an issue first
  - When you submit PR link the issue then close it
- Ian: How do you add a label to an issue?
  - It turns out Ian maybe cannot do it because he is not a collaborator on AthenaPK
- For those who are not marked as collaborators, probably should message Philipp

## Main Meeting Content

- MSU Parthenon Dev Meeting Discussion Ideas
- AthenaPK sparse pack update
- Tony wants to talk about his build setup
  - We should make machine configs together for commonly used machines and commit those
  - Would want to put build systems in main repo anyway
  - PIxi env setup - could add analysis tools which would be extremely useful
- A lot of HPC systems use modules
  - Not possible to wrap in required modules
- Should get better on documentation for what number modules we need
  - Could have a page on the wiki saying what modules to load on individual machines
- Can package other things in pixi - could theoretically put everything necessary in there
  - Wouldn’t really work on HPCCs though
- Ian: if this is the route we go, will require making documentation and a tutorial

## Ideas for subsequent meetings

- We should have a meeting sooner than later on git flow / best practices
  - Ian: What are we doing here with CI/CD (unit/regression testing)?
  - Tony: we can discuss at next meeting
- Going slowly through the main loop of AthenaPK
  - Ian: On this topic, can we get rid of prim?
  - Tony: We cannot decide that
  - As far as I can tell, the problem as identified: actual conversion between primitive and conserved not always clear? Or the conversion is too expensive / has to happen too often?
  - Tony: this is out of scope for this meeting
- Jax: when we do a meeting on sparse packs, maybe it should be recorded and added to the wiki for people to reference later
- Tony: for all PRs, we need to include documentation
  - And we need to enforce this
- Plan is to meet sometime early in the new year
- Maybe Monday morning again 9am?
  - The 4th is the next AthenaPK call
  - So let’s aim for the 11th
- Tony will try to book the conference room permanently for 9am Mondays
- Next meeting: discuss formalizing documentation, pending what we end up discussing at the group AthenaPK meeting
  - Also git discussion
  - Talk about CI, do a pull request exercise
  - How to merge and stuff from within VScode or other local IDE
  - Ian will probably have pushed the singularity-EOS stuff by then, so maybe we can look at it as an example
- Sparse packs can go in the subsequent meeting