# MSU AthenaPK developer meeting

Attendees:  Tony Romero, Carolyn Wendeln, Blake McPeak, Tom Behling, Jax Wysong, Will Charles, Brian O'Shea

## Agenda:

* Roundtable
* How do we want to handle git internally?  How do we want to think about PRs?  (Overall organization discussion)

## What have people been up to?  (Roundtable)

* Tony: AthenaPK sparse pack transition (PR in right now; Philipp needs to go through it; we need to advise everybody it's happening because it will break a lot of stuff).  One thing we'll do in this meeting is talk through that.  Also put in some helper functions that are merged into Parthenon.  We will also switch when Kharma (and maybe Parthenon-hydro) are updated.  Also working on his own MHD code as part of an independent study project w/Brian (learning project).  Will be adding CT, using lots of new Parthenon features + loop abstractions.  Also using package features, which will hopefully be useful.
* Tom: small handful of mostly-finished things.  Working on in-situ analysis for a variety of things during simulation runtime: system for more easily adding "derived variables" (needs to be renamed; namespace conflict with other things in the code).  Added a "summary" output that is a more easy to modify History output (to put more global information; can provide name of variable pack and give min/max/sum/sum of value^2/mean/etc. - give a list of those and it will give all of those); if that's hooked into derived fields it's easy to get this info without post-processing, which is much faster than doing it afterward.  This is currently a CSV file to make it easier to parse automatically than a whitespace-delimited file, and is very low overhead.  Also working on extending Lenard Kasselman's energy transfer analysis so you can do it during simulation runtime.  Power spectrum is very fast; energy transfer analysis is slow on multiple GPUs and that's a work in progress.  Not sure when to put in PRs.
* Jax: high order FV volume to look at turbulence simulations, also using energy transfer code.  Submitted CT PR to A-PK a couple months ago; some other things he wants to add to that soon.  Only works for RK2 + PLM + HLLD; wants to extend it to more things.  Not sure if he'll extend it to VL2 predictor/corrector integration (may need to get feedback from broader community to see if it's interesting to people, and why).  Right now he's working on implementing 1st order flux correction for CT as a fallback for positivity preservation.  After that will put in explicit viscosity, resistivity terms in the CT solver.
* Will: Not doing APK active development right now.  Near future: will be doing in-situ neural network evaluation for surrogate models to model kinetic effects.
* Blake: figuring out which parts of A-PK are not covered by regression tests and coming up with tests for those (helped by LLM).  Focusing on scientific correctness more than unit tests.  Mostly standard tests, looking to expand it.  Longer term, want to split up test suite into subsets based on runtime - "quick check" for local development, "long check" for PRs.  Also want to get the GitHub CI set up so it runs on the HPCC to avoid resource limitations and use different architectures.  Also updating the YT frontend for OpenPMD; supports both HDF5 and ADIOS2, also JSON (though JSON is not interesting to us).  This is all in a variety of branches and forks.  Updated frontend seems to work sensibly with AMR grids; particles are as-yet-untested.  Sample data would be very helpful - could use data + expected output that would be helpful.  Main sticking point is that field names are not standardized across Parthenon codes and OpenPMD (will probably use dictionaries to correct this).  Has also developed a first-draft agents.md and skills.md file that could be included in the A-PK repository; do we want to have a defined way that we want agents to interact with our code?
* Brian: no code development at the moment, just money and admin. (For the record: he is very sad about this.) 
* Carolyn: not much Spartha development recently.  It's different than AthenaPK b/c it uses finite difference instead of finite volume.  May never get merged into AthenaPK.  Experimenting with non-characteristic reconstruction.  Will extend it to viscosity and resistivity.  Needs to update Spartha to not use legacy packs, will also volunteer to update parthenon-hydro when she does that (this should in principle be straightforward and can leverage Tony's work with A-PK; it's mostly an API update).  (seems to be some consensus that we can be guinea pigs for this.)
* Ian: 

## Misc notes/to-dos/discussions:

* Parthenon-hydro is due for an update, it is very out-of-date compared to the current cutting edge of Parthenon.
* As per Blake's update: do we want to have a defined way that we want agents to interact with our code? Do we want to standardize using [codegraph](https://github.com/colbymchenry/codegraph)?  This is a point for future discussion.


