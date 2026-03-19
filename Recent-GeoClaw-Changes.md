# Some recent changes to GeoClaw and new features

See also the [release notes](https://www.clawpack.org/releases.html) for recent versions of Clawpack, which generally summarize changes and new features, with links to the appropriate documentation and to the commits or pull requests where the code was changed. Some specific release notes are linked in the list below.

## A few highlights in the past few years

- Note that versions 5.13.0 and 5.13.1 should not be used, due to some bugs discussed in the [v5.14.0 release notes](https://www.clawpack.org/release_5_14_0.html#release-5-14-0).

- Dispersive Boussinesq solvers were first added to GeoClaw in
  [v5.10.0](https://www.clawpack.org/release_5_10_0.html#changes-to-geoclaw) and improved in subsequent releases.
  See [documentation](https://www.clawpack.org/bouss2d.html). One-dimensional versions for both shallow water and
  Boussinesq equations were also introduced (without AMR but supported varying mesh widths to use fine cells near
  shore but much larger cells in deep water, and there are tools for computing such grids based on keeping the
  Courant number roughly constant offshore).

- For shallow water equations on the sphere, a spherical source term in the mass equation is now included by default, since [v5.10.0](https://www.clawpack.org/release_5_10_0.html#changes-to-geoclaw).  This term was missing previously and so results may change. See [documentation](https://www.clawpack.org/sphere_source.html) for more   discussion and instructions for omitting this source term.

- The `fgout_tools.py` module was substantially refactored and improved in [v5.11.0](https://www.clawpack.org/release_5_11_0.html#changes-to-geoclaw) to support use with the Boussinesq solvers and also with [D-Claw](https://www.clawpack.org/dclaw.html).  The current fgout capabilities were added in
[v5.9.0](https://www.clawpack.org/release_5_9_0.html#changes-to-geoclaw). See the [fgout documentation](https://www.clawpack.org/fgout.html) for more about capturing the solution on a fixed grid at a sequence of times (useful for making animations, or for post-processing as in tracking tsunami debris).

- A new `speed_limit` was introduced in [v5.12.0](https://www.clawpack.org/release_5_12_0.html#changes-to-geoclaw)
  to try to eliminate problems where the code dies with `Too many dt reductions`.
  This value is used to reduce the fluid speed each time step in any cell where the speed exceeds this value.
  The default value is 50, which is larger than physically reasonable speeds for almost all problems.
  A different value can be set in `setrun.py`, e.g. this is often better to use:
  ```
    rundata.geo_data.speed_limit = 20.  # meters/sec
  ```
  See [documentation](https://www.clawpack.org/dev/speed_limit.html) for details and more
  discussion.

- Some new plot parameters were added to Visclaw in [v5.9.1](https://www.clawpack.org/release_5_9_1.html#changes-to-visclaw) that may be useful in `setplot.py`

- New tools are being developed to use [PyVista](https://docs.pyvista.org/) and perhaps
[GeoVista](https://geovista.readthedocs.io/en/latest/) for 3D plotting, e.g. for plotting inundation on 3D topography.
So far this is only on the `pyvista` branch of `visclaw`, where it can be found in
[$CLAW/visclaw/dev_pyvista](https://github.com/clawpack/visclaw/tree/pyvista/dev_pyvista).  (Click on this link to see the README file that has some links to examples.). Some other examples related to modeling Cascadia Subduction Zone earthquakes can be viewed [on this page](https://depts.washington.edu/ptha/CopesHubTsunamis/vis3d/).
There is also [an example in the GeoClaw Tsunami Tutorial](https://rjleveque.github.io/geoclaw_tsunami_tutorial/gtt/topo/pyvista/) that includes a script that is fairly well
documented. 

- Some tools were added to `clawutil` to support parameter sweeps in Clawpack codes (to specify a set of runs to be done, perhaps in parallel) all with the same `setrun_case.py`, except for a few parameters that can be passed in via a `case` dictionary).  This is not well documented or illustrated yet, but there is one example in
[$CLAW/clawutil/examples/clawmultip_advection_1d_example1](https://github.com/clawpack/clawutil/tree/master/examples/clawmultip_advection_1d_example1).
This has recently been used for several projects to loop over a set of dtopofiles specifying different hypothetical earthquakes, for example, with modeling of the same geographic region in each case.

- **Storm surge** capabilities have been expanded to include more types of parameterized storms and finally a robust way to include storm fields output on 2D grids.  This includes output from other sources such as [Oceanweather Inc.](https://www.oceanweather.com), [WRF](https://www.mmm.ucar.edu/models/wrf), [ECMWF](https://www.ecmwf.int) and climate codes supporting NetCDF and Oceanweather's ASCII format.  This coincided with the addition of a number of tools to better handle NetCDF files overall, which also positively impacted NetCDf topography.  There were also a number of enhancements to deal with the interpolation needed onto the AMR grids and to only apply the input fields into a limited time and spatial region.  There are plans to expand this feature, and implement these for parameterized storms as well.


- 