Here is a brief description of the source files.

### inifile.f90
This modules contains mainly subroutines used in reading the parameter file. This is diverted from the CAMB (See http://camb.info), as it is declared as in the public domain.

### utils.f90
This module contains global parameters subroutines controlling MPI tasks.

### subroutines.f90
This contains parameters and subroutines related to 
1. Matrix inversion
2. Random number generator.

### potential.f90
This module contains functions/subroutines associated with the Peccei-Quinn scalars. 

### settings.f90  
This module contains the most of relevant global variables quoted in the other modules. In addition, it contains subroutines for the following processes:
* Reading the parameter file and initializing the simulation
* Validation of the parameters
* Finalization of the simulation

### evolve.f90  
This module contains subroutines for time-evolution of the PQ scalar field. They perform
* Evolving the scalar fields based on the leap-frog method 
* Calling the subroutines performing the spectrum estimation and string/wall identification
* Reading/writing the snapshot files for restarting

### defect\_3d.f90 
This module contains subroutines for the string/wall identification in 3-dim simulations. They perform
* Initialization and finalization for the identification process
* Finding strings/walls
* Position and velocity identification of strings/walls
* Grouping of strings/walls
* Outputting the identified string/wall positions, velocity etc.

### defect\_2d.f90 
defect\_2d.f90 is the correspondence to defect\_3d.f90 in 2-dim simulations. Grouping of strings/walls is not supported yet. 


### grav_waves.f90
This module contains subroutines used in calculation of the gravitational wave spectrum.


### main.f90  
This contains only the main program.

 