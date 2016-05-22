## Welcome to the PyRosetta-Mutagenesis

First follow the guide made by iGEM Waterloo on how to install PyRosetta and all other software [here](https://github.com/igem-waterloo/uwaterloo-igem-2015/wiki)


You can either code in iPython which contains auto fill or just use the classic IDLE interpreter. 

To start PyRosetta begin by importing the module 
`from rosetta import *`
Next initiate the module 
`rosetta.init()`

The best way to work with PDB files is to download them. Before they can be used by PyRosetta they must first be cleaned of all hetero atoms. 
`from toolbox import cleanATOM`
`cleanATOM("protein.pdb")`
A new cleaned pdb will be made as "protein.clean.pdb"

the main object in PyRosetta is the pose. The pose contains many properties such as location of all atoms, phi and psi bond angles, and connections of each atoms. For more information about the different properties of the pose object please see the John Hopkins tutorial page

Use the command `pose = pose_from_pdb("protein.pdb")` in order to load the pose object. 
some useful command are : 
`pose.sequence()` to get the protein sequence of the protein structure. 
`pose.residue(100).name()` this command gets you the three letter code of the 100th residue 
`pose.residue(5).xyz("N")` this will give you the Cartesian coordinates of the nitrogen atom in the 5th residue. 
It is important to note that many pdb files have multiple proteins and they are numbered in a continuous order

### Energy Scoring
One of the unique features of PyRosetta is that it can be used to score the energy of a protein structure. This is done by considering the interactions such as hydrogen bonds, van der Waals forces, electrostatic interactions ect of each atom pair wise. There are a variety of different energy funtions for low and high resolution folding but when mutating residues there is not a large benefit in computational time to use centroid scoring over full atom. 

create a score function to score the energy of poses using `scorefxn = get_fa_scorefxn()`
poses of proteins can then be scored with `scorefxn(pose)`

### Mutating Residues 

PyRosetta has a module that mutates a specific residue and repack the surrounding residues to the mutated region to avoid clashes. 

Import the rest of the tool box: `from toolbox import *`
Mutating residues can be done using the function: `mutate_residue(pose, residue_num, new_res, pack_dist,score_function)` 
If no repacking distance is specified it will be 0, else PyRosetta will repack all residues that are withing pack_dist angstroms. If no score function is provided it will use the standard scoring function. 

ex `mutate_residue(pose, 250, 'A', 8.0)` will mutate residue 250 to alanine and repack all residues within 8 angstroms. 
notice how no score function was provided so the repacking was done with the default score function. 

#### Adding Ligands

consult the PyRosetta Documentation [here](http://www.pyrosetta.org/obtaining-and-preparing-ligand-pdb-files)
