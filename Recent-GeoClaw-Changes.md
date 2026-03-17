# Some recent changes to GeoClaw or new features

See also the [release notes](https://www.clawpack.org/releases.html) for recent versions of Clawpack, which generally summarize changes and new features, with links to the appropriate documentation and to the commits or pull requests where the code was changed. Some specific release notes are linked in the list below.

## A few notable changes

- Dispersive Boussinesq solvers were first added to GeoClaw in
  [v5.10.0](https://www.clawpack.org/release_5_10_0.html#changes-to-geoclaw) and improved in subsequent releases.
  See [documentation](https://www.clawpack.org/bouss2d.html).

- For shallow water equations on the sphere, a spherical source term in the mass equation is now included by default, since [v5.10.0](https://www.clawpack.org/release_5_10_0.html#changes-to-geoclaw).  This term was missing previously and so results may change. See [documentation](https://www.clawpack.org/sphere_source.html) for more   discussion and instructions for omitting this source term.

**More to come.**