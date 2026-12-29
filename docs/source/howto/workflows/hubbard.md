(howto-workflows-hubbard)=

# `SelfConsistentHubbardWorkChain`

## Start the SCF from the relaxed charge density

By default the SCF with smearing starts from atomic densities, even after a relaxation.
In a magnetic system this can lead to a different electronic state at the same geometry.
To start from the final density of each relaxation, set the following input on the builder before submitting it.

```python
from aiida import orm

builder.reuse_relax_density = orm.Bool(True)
```

The workflow passes the relaxation's remote folder to the SCF and sets `startingpot = 'file'`.
It starts a new SCF without reusing the wavefunctions, so the k-point mesh can change.
Iterations that skip the relaxation do not reuse a density from an earlier iteration.

Run the relaxation and SCF on the same computer with compatible settings, including the same `nspin`.
The relaxation must write the charge density and Hubbard occupations to disk.
If `clean_workdir` is enabled, the workflow defers cleanup of the relaxation until the end of the iteration.

Convergence of the Hubbard parameters alone does not establish that the electronic state was preserved.
Check the site-resolved occupation matrices during the relaxation and in the SCF used by `hp.x`.
Reusing the final density cannot correct a change of state at an earlier ionic step.
