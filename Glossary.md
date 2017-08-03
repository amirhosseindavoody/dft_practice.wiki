# Plane-wave DFT:
- expands the KS orbitals in terms of plane waves, up to a certain max kinetic energy ('KE cutoff'),
- heavily relies on performing certain stages in reciprocal space (FFTs), and thus traditionally assumes your system is fully periodic ,
- perfect for **crystals**, where **extremely small unit cells** can be used, and k-point sampling can be utilised,
- more tricky in the absence of periodicity in one or more directions. You can still pretend your system is periodic by padding it with vacuum. Be aware that more padding means more computational effort.
- plane waves do not move with atoms, meaning there are no Pulay forces (**easier MD and geometry optimisation**),
- similarly, no **basis-set superposition error** (BSSE),
- PW basis set depends on **KE cutoff**, and thus on grid spacing. This makes **varying the simulation cell size or shape tricky** for example in **NpT MD**, **geometry optimisation of crystals**.
- **Pseudopotential approximation** almost always necessary, because the all-electron wavefunction oscillates rapidly close to the nucleus. The nasty effects of pseudopotentials can be mitigated with **PAW**. 
- usually costs **O(N^3)** with the number of atoms.
- cost of using **hybrid functionals** comparatively high.
- examples of software packages: **CASTEP**, **Quantum espresso**, **VASP**, **CPMD**, **ABINIT**.

# Localised-orbital (typically Gaussian) ("chemist's") DFT:
- uses strictly-localised or (more often) fast-decaying orbitals,
- more freedom in the choice of boundary conditions, as periodicity is usually not assumed,
- usually no or comparatively little cost for **vaccuum**,
- basis functions move with atoms, leading to **Pulay forces**. This makes MD and geometry optimisation more difficult (but it's mostly a worry for the developers),
- **basis-set superposition error** needs to be taken into account (important!),
- free of the pseudopotential approximation,
- usually costs **O(N^3)** with the number of atoms.
- cost of using **hybrid functionals** comparatively low.
- likely to be faster than PW-DFT for **small systems**, especially if using hybrid functionals or if satisfied with lower-quality basis sets.
- cost very quickly increases once you need **high accuracy**.
- software package examples: **NWCHEM**, **Gaussian**, **ADF**, **TURBOMOLE**.

# Standard DFT:
- almost universally scales as **O(N^3)**,
- for time-dependent DFT (**TDDFT**) and **DFTMD** only very small systems will be practical.
- however, standard DFT has been around for a long while, and the codes are more mature, so you can expect more functionality and properties (spectra, etc).

# Linear-scaling DFT:
- scales as **O(N)** for large systems, between O(N^3) and O(N) for small and medium-size systems,
- for small systems (roughly 50 atoms), it will not be faster than standard DFT,
- for single-point energy calculations you should be able to do 2000-5000 atoms with 96 cores.
- similarly smaller system sizes admissible to geopt, TD-DFT, DFTMD.
- introduces additional approximations on top of DFT. While accuracy is usually well-controllable, meaning you can get arbitrarily close to the "true-DFT" result, this requires some experience.
- **It's much easier to get garbage with LS-DFT than DFT if you are not careful.**
- has seen only about **25 years of development** to date, so codes are generally less mature.
- notable examples: **ONETEP**, **SIESTA**, **CONQUEST**, **BigDFT**. 

# Basis set:
* **plane-wave** (PW): good for physicists, periodic systems with small unit cells.
* 