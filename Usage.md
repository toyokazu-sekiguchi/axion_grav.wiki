1. Edit the parameter files
The parameter file (default:_test/test.ini_) specifies the variety of parameters for the simulation. 
* __


2. Execution  
Basic usage is 
> ./axion_3d test/test.ini -b _MEMORY_ -t _TIME_ -n _IDX_  

In addition to the parameter file, three keys are required:
* _MEMORY_: the available memory per task  
* _TIME_: the available wall time for single run.  
* _IDX_: the suffix (useful for multiple realizations)  

3. Script files for the ctpu-crow server
