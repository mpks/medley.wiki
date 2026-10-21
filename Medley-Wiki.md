# How Medley builds the crystal

Medley combines two inputs:

- The orientation of the crystal (from DIALS experiment file).
- The positions of atoms within the unit cell (from the CIF file).

The table below explains further what comes from where.

| Quantity | Source | Notes |
|---|---|---|
| Unit-cell lengths and angles | `.expt` | The CIF cell is **not** used, except for a volume sanity check. |
| Crystal orientation | `.expt` | Static or scan-varying model. |
| Goniometer (setting rotation S, fixed rotation F, rotation axis) | `.expt` | Single-axis or multi-axis goniometers. |
| Scan information | `.expt` | Rotation angles. |
| Wavelength, beam direction | `.expt` | |
| Detector geometry | `.expt` | Single panel only. |
| Atom types and positions | CIF | Taken as **fractional coordinates**. ASE expands the CIF to the full unit cell using its symmetry operators. |
| Crystal thickness | User supplied | Neither file. |

**In short:** DIALS supplies the lattice (its size, shape, and orientation),
and the CIF supplies the atoms, as fractions of that lattice.
If the DIALS cell is slightly different from the CIF cell, the atoms move with 
the lattice, because their fractional coordinates are kept.


## Step by step: orienting the cell

DIALS describes the crystal by its setting matrix **A**, whose columns are
the reciprocal vectors **a\***, **b\***, **c\*** in the laboratory frame at
rotation angle zero. A reflection with indices **h** = (h, k, l) at rotation
angle φ has the laboratory reciprocal vector

    g(h, φ) = S · R(φ) · F · A · h

where R(φ) is the rotation by φ about the goniometer axis. medley builds
its crystal so that it produces exactly these vectors.

1. **Split A into orientation and shape.**
   From the cell lengths and angles medley builds a matrix B that
   describes only the *shape* of the reciprocal cell. The orientation U is
   the pure rotation closest to A · B⁻¹. The stored B is then recomputed as
   Uᵀ · A, so that U · B = A holds exactly.
   For a scan-varying model this is done at every scan point.

2. **Build the cell in the crystal frame.**
   The rows of B⁻¹ are the real-space cell vectors **a**, **b**, **c** in
   a frame attached to the crystal. The CIF atoms are placed into this cell
   using their fractional coordinates.

3. **Rotate the cell into the laboratory frame for each angle.**
   For every simulated angle φ (each image is split into several
   sub-angles), every cell vector is rotated by

       S · R(φ) · F · U(φ)

   For a scan-varying model, U and B are interpolated between the two
   neighbouring scan points (U by spherical interpolation, B linearly).

4. **Place the atoms in the rotated cell.**
   The atoms keep their fractional coordinates, so they rotate with the
   cell. They are then wrapped back into the unit cell.

5. **Pass the crystal to the simulator.**
   The simulator (currently abTEM) receives the atoms in the laboratory
   frame. Because the cell vectors are S·R(φ)·F·U·**a** etc., the simulator's
   reciprocal vectors are exactly S·R(φ)·F·A·**h**, the same as DIALS.

The thickness used at angle φ is `base_thickness / cos(φ)`.

## Assumptions and limitations

- Only the first experiment in the `.expt` file and the first detector panel are used.
- The CIF and `.expt` must be in the same crystal setting (see above).
- The volume check allows a 35 % difference between the CIF and DIALS cells.

## Known issue: beam direction

In a `.expt` file the beam `direction` points **from the sample towards the
source** (DIALS prints it as "sample to source direction"). The electrons
travel the opposite way: for `direction = (0, 0, 1)` they move along −z,
towards a detector placed at negative z.

abTEM always sends its beam along +z, and medley currently passes the
crystal to abTEM without accounting for this. The simulation therefore has
the electrons crossing the crystal in the opposite direction to the real
experiment. Spot positions still look correct, but each reflection is
labelled as its Friedel mate (h instead of −h), and the dynamical
intensities correspond to the inverted structure. The fix is to rotate the
crystal by 180° about an axis perpendicular to the beam before calling the
simulator, and to rotate the results back afterwards.
