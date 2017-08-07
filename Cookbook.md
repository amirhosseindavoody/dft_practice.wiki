# Checklist for obtaining electronic band structure

### Define the structure
* set ```acell``` in Bohr units
* set ```rprim``` to indicate the primitive lattice vector in cartesian coordinates set by ```acell```.
* set ```xred``` to indicate the basis atoms in the reduced coordinate in terms of the lattice primitive vectors set by ```rprim```.

## What pseudopotential I should use?

### Check for conversions
1. check for ```ecut``` conversion by sweeping over different values.
2. check for correct lattice structure by using ```ionmov``` and ```optcell``` commands to relax the forces and minimize ```etotal```.
3. check for conversion with respect to the number of ```kpoint``` used in the Monkhorst-Pack grid which is used in the self-consistent calculations.

### Actual calculations
1. Use the above calculated ```acell```, ```rprim```, ```ecut```, and ```kpoint``` to in a self-consistent calculation and save the **density** of electrons.
2. Feed the calculated **density** of electrons in a non-self consistent calculation to calculate the band structure for certain values of k-vector and certain number of bands.