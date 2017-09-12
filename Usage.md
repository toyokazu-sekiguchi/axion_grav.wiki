0. Create a symbolic link to the storage disk  
The code may create snapshot files for restart runs. The files can be even larger than hundred GB, which should not be located in the home directory. Therefore, before running the code, it is recommended to 1) first create a output directory in the storage disk of the system; 2) then create the symbolic link to that directory in the working directory (i.e. directory where **axion_grav** is installed).

1. Edit the parameter files
The parameter file (default:_test/test.ini_) specifies the variety of parameters for the simulation. The role of the keys inside are as follows:
* _rootdir_: The directory where all the output files are written.
* _rootname_: The rootname for the simulation run.
* _tmpdir_: The directory where HUGE snapshot files are written. Leave it blanck.

2. Execution  
Basic usage is 
> ./axion_3d test/test.ini -b _MEMORY_ -t _TIME_ -n _IDX_  

In addition to the parameter file, three keys are required:
* _MEMORY_: The available memory per task.  
* _TIME_: The available wall time for single run.  
* _IDX_: The suffix (useful for multiple realizations).  

3. Script files for the ctpu-crow server