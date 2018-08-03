My proposal was mainly divided into four parts:

### Stage 1
- [x] Solving statically indeterminate beams
- [ ] Solving Non-Prismatic Beam
    * This includes beams having `I` as a function of `self.variable`. 
    * Needs a workaround as `Integrate(self.load/I)` doesn't returns integrated expression when `I` is a function of `x`.
- [x] Point Of Contraflexure
- [x] Maximum Deflection method
- [x] `max_shear_force` and `max_bmoment` methods
- [x] Point Of Contraflexure
- [x] Function to remove load

### Stage 2
- [x] Composite beams
- [ ] Solving non-horizontal beams
    * Needed to be discussed, if it's needed or not, as user can simply take input components perpendicular to the beam (considering that there is no need to calculate the axial force in the beam).
- [x] Method to add support structures

### Stage 3
- [ ] 3D beams
    * I was only able to implement things present [here](http://homes.civil.aau.dk/jc/FemteSemester/Beams3D.pdf) and I think many key things were missing from this reference.
    * Although its PR was merged, I am not very confident about the class. Maybe someone more comfortable with 3d beam and its equations can help me in improving the class.

### Stage 4
- [ ] Plotting methods
    * Pull request was created, just needs to get merged.

### Misc Pull Requests and documentation
- [x] Ability to use units in module
- [ ] [#14446](https://github.com/sympy/sympy/pull/14446)
- [ ] Documentation
    * Some examples were added. A few more needed
