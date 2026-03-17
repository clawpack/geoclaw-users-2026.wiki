# Some recent changes to GeoClaw and new features

See also the [release notes](https://www.clawpack.org/releases.html) for recent versions of Clawpack, which generally summarize changes and new features, with links to the appropriate documentation and to the commits or pull requests where the code was changed. Some specific release notes are linked in the list below.

## A few notable changes

- Dispersive Boussinesq solvers were first added to GeoClaw in
  [v5.10.0](https://www.clawpack.org/release_5_10_0.html#changes-to-geoclaw) and improved in subsequent releases.
  See [documentation](https://www.clawpack.org/bouss2d.html).

- For shallow water equations on the sphere, a spherical source term in the mass equation is now included by default, since [v5.10.0](https://www.clawpack.org/release_5_10_0.html#changes-to-geoclaw).  This term was missing previously and so results may change. See [documentation](https://www.clawpack.org/sphere_source.html) for more   discussion and instructions for omitting this source term.

- The `fgout_tools.py` module was substantially refactored and improved in [v5.11.0](https://www.clawpack.org/release_5_11_0.html#changes-to-geoclaw) to support to support use with the Boussinesq solvers and also with [D-Claw](https://www.clawpack.org/dclaw.html).  See the [fgout documentation](https://www.clawpack.org/fgout.html) for more about capturing the solution on a fixed grid at a sequence of times (useful for making animations, or for post-processing as in tracking tsunami debris).

- A new `speed_limit` was introduced in [v5.12.0](https://www.clawpack.org/release_5_12_0.html#changes-to-geoclaw)
  that can be set in `setrun.py`, e.g.
  ```
    rundata.geo_data.speed_limit = 20.  # meters/sec
  ```
  This is used to reduce the fluid speed each time step in any cell where the
  speed exceeds this value.
  The default value is 50, which is larger than physically
  reasonable speeds for almost all problems. This fix seems to often eliminate
  problems where the code dies with `Too many dt reductions`.
  See [documentation](https://www.clawpack.org/dev/speed_limit.html) for details and more
  discussion.


**More to come.**