# Plane-wave DFT:
- expands the KS orbitals in terms of plane waves, up to a certain max kinetic energy ('KE cutoff'),
- heavily relies on performing certain stages in reciprocal space (FFTs), and thus traditionally assumes your system is fully periodic ,
- perfect for crystals, where extremely small unit cells can be used, and k-point sampling can be utilised,
- more tricky in the absence of periodicity in one or more directions. You can still pretend your system is periodic by padding it with vacuum (in your case -- only in one direction), but this is easier said than done. For caveats and overview of approaches to mitigate, see [1]. Mixed periodicity (like in your case) is slightly more tricky still, might want to look at [2]. Many, but not all, PW-DFT codes implement at least some of the approaches discussed in [1]. You might want to check that your code of choice does,
- the choice of plane waves as a basis set means that one usually "pays for vacuum" (more padding means more computational effort and higher memory requirements),
- plane waves do not move with atoms, meaning there are no Pulay forces (makes MD and geometry optimisation easier),
- similarly, no basis-set superposition error (BSSE),
- PW basis set depends on KE cutoff, and thus on grid spacing. This makes varying the simulation cell size or shape tricky, although not impossible. In many applications you don't need to vary the box size or shape. Notable exceptions: NpT MD, geometry optimisation of crystals.
- Pseudopotential approximation almost always necessary, because the all-electron wavefunction oscillates rapidly close to the nucleus. Use of pseudopotentials introduces subtle or not-so-subtle transferability issues. The nasty effects of pseudopotentials can be mitigated with PAW (worth checking if your code supports it). 
- usually costs O(N^3) with the number of atoms.
- cost of using hybrid functionals comparatively high.
- (some) notable examples: **CASTEP**, **Quantum espresso**, **VASP**, **CPMD**, **ABINIT**.

# Basis set:
* **plane-wave** (PW): good for physicists, periodic systems with small unit cells.
* 