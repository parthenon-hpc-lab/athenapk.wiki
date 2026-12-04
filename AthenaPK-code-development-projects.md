# AthenaPK code development projects

The goal of this page is to keep track of AthenaPK-related development projects to facilitate coordination between developers.  If you're working on something please feel free to add to this list, and link to issues and PRs (including work-in-progress PRs)!

## Projects targeting near-term inclusion in the main branch of AthenaPK

* Refacorting/modularization of the code (Philipp Grete, Uni Hamburg)
* 2nd order constrained transport, with CT-contact and UCT methods, GLM backwards compatibility (Jax Wysong, Michigan State University) ([PR \#195](https://github.com/parthenon-hpc-lab/athenapk/pull/195))
* Self-gravity (Rahul Patel, University of Hamburg) ([PR \#164](https://github.com/parthenon-hpc-lab/athenapk/pull/164))
* Tabulated EOS via Singularity-EOS (Ian Freeman, Michigan State University)
* Ability to use mixed reconstruction (Vinay Kumar, ICTS Bangalore) ([PR \#183](https://github.com/parthenon-hpc-lab/athenapk/pull/183))
* Star Particle formation and feedback (Martin Fournier, IAP) ([PR \#190](https://github.com/parthenon-hpc-lab/athenapk/pull/190))
* Inclusion of energy transfer analysis code into AthenaPK for use during runtime (Tom Behling, Michigan State University, building on the standalone Parthenon-based energy transfer code of Lenard Kasslmann and Philipp Grete at Hamburg Observatory)

## Ongoing or planned projects that will likely be incorporated in the long term


* High order finite-difference WENO MHD methods (Carolyn Wendeln, Michigan State University; currently in the standalone Spartha code)
* Cosmic expansion, compton heating and radiation drag, recombination chemistry (Lenard Kasselmann, Hamburg Observatory)
* Harris sheet and coalescing flux tube problem generators, including "damped" inflow boundary conditions (Vinay Kumar, ICTS Bangalore)
* Inertial particles (Vinay Kumar, ICTS Bangalore)
* High order finite volume MHD methods (Jax Wysong, Michigan State University)
* Updates to 2nd order UCT methods to include first-order flux correction, characteristic variable projection, arbitrary combinations of reconstruction/Riemann solver pairs (Jax Wysong, Michigan State University)
* Explicit viscosity and resistivity models at high order (Jax Wysong and Carolyn Wendeln, Michigan State University)



# Completed projects

As projects are accepted, please move them from the "Ongoing projects" section to here, with a link to the merged PR(s).
