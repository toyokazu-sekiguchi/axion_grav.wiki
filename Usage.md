0. Create a symbolic link to the storage disk  
The code may create snapshot files for restart runs. The files can be even larger than hundred GB, which should not be located in the home directory. Therefore, before running the code, it is recommended to 1) first create a output directory in the storage disk of the system; 2) then create the symbolic link to that directory in the working directory (i.e. directory where **axion_grav** is installed).

1. Edit the parameter files
The parameter file (default:_test/test.ini_) specifies the variety of parameters for the simulation. The role of the keys inside are as follows:
  * _rootdir_: The directory where all the output files are written.
  * _rootname_: The rootname for the simulation run.
  * _tmpdir_: The directory where snapshot files are written. Leave it blank since this has only obsolete functionality.
  * _ss_: The seed for the random number generation used only for thermal initial condition. Leave it blank for loop configuration.  
  * _ngrid_: The number of grids in each locus. 
  * _n_chk_: The number of time slices for snapshot.
  * _n_id_: The number of time slices with identification of the defects. _n_id_ should not be larger than _n_chk_.
  * _n_mod_eps_: The modulo of time slices with spectral calculation in the those with the defects identification. The number of spectral calculation is given by _n_id_/_n_mod_eps_.  
  * _degrade_spec_: The degradation number of the resolution adopted in the calculation of gravitational waves. Use _degrade_spec_=0_ for no degradation.  
  * _num_bin_: The number of bins in the spectrum.
  * _dry_run_: If _dry_run_=T_, the code quits before entering the simulation part. This is useful to validate the parameters. For normal run, use _dry_run_=F_.
  * _initial_loop_: If _initial_loop=T_, a single-loop configuration is adopted. If _initial_loop=F_, thermal initial condition at the PQ phase transition is adopted.
  * _loop_radius_: The ratio of the loop radius to the simulation box. This should be smaller than 0.5.
  * _loop_velocity_: The initial rotational velocity of the loop in units of the speed of light.
  * _loop_velocity_in_: The initial inward velocity of the loop in units of the speed of light.

2. Execution  
Basic usage is as follows:
> ./axion_3d test/test.ini -b _MEMORY_ -t _TIME_ -n _IDX_  
In addition to the parameter file, three keys are required:
* _MEMORY_: The available memory per task.  
* _TIME_: The available wall time for single run.  
* _IDX_: The suffix (useful for multiple realizations).  

3. Script files for the ctpu-crow server