Following output files are created. Following description applies for _DIM=3_.

Note that output files names are in the following format:
> _rootdir/rootname\_key\_%%%.dat_  

_rootdir_ and _rootname_ are the keys specified in the parameter file. _key_ indicates the subject of the output variables, and %%% indicates the time slice. There are a variety of _key_s which will be described in the following.

# _string\_%%%.dat  
These files exist only when _id_strings=T_ and _output_strings=T_ are specified in the parameter file. They contain 
* the position (x,y,z)
* velocity (v_x,v_y,v_z)
* direction (n_x,n_y,n_z)
* goodness of fit in identification (chi2)
* local group ID (ID_loc)
* global group ID (ID_glo)
of the string points identified in the simulation box. The column format is as follows:
> x y z v_x v_y v_z n_x n_y n_z chi2 ID_loc ID_glob
Note that local and global IDs are available only when _grouping_strings=T_ is used in the parameter file.

# _gravspec\_%%%.dat  