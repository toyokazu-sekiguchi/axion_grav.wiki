Following output files are created. Following description applies for _DIM=3_.

Note that output files names are in the following format:
> _rootdir/rootname\_key\_%%%.dat_  

* _rootdir_, _rootname_: The keys specified in the parameter file. They are collectively represented by $$$ in the following
* _key_: The subject of the output variables as listed below.
* %%%: The index of the time slice. 


# $$$_string\_%%%.dat  
These files exist only when _id_strings=T_ and _output_strings=T_ are specified in the parameter file. They contain the following information of the string position identified in the simulation box:
* the position (_x_,_y_,_z_)
* velocity (_v_x_,_v_y_,v_z_)
* direction (_n_x_,_n_y_,n_z_)
* goodness of fit in identification (_chi2_)
* local group ID (_ID_loc_)
* global group ID (_ID_glo_)

Each column in the file appears as follows:
> _x_  _y_  _z_  _v_x_  _v_y_  _v_z_  _n_x_  _n_y_  _n_z_  _chi2_  _ID_loc_  _ID_glo_

Note that local and global IDs are available only when _grouping_strings=T_ is used in the parameter file.

# $$$_gravspec\_%%%.dat  


# $$$_mask_%%%-@@@.dat
This file contains the grids in the vicinity of the strings, which are masked in the calculation of the axion radiation spectrum. At this moment, output of different tasks are not combined and each of these are indicated by @@@.

