1. Log in with your user and password in one of the computers in the Graphics Room ().
2. Using the Home button, create a new folder for your `your_project`.
3. Check using on terminal that the folder is there using `ls`.
4. Enter the folder on terminal using `cd your_project`.
5. Check the status of the nodes using `sview`. For AF project check specifically on `noke6`.
6. Check the usage of the nodes using `slurm_usage`. Check that there is at least 1 GPU available and 130GB of space.
7. Add the fasta sequences that you want to model using `mousepad protein1_protein2.fasta`. You can check the protein sizes using `protein1_protein2.fasta | wc -c`. For files with more than 3000 aminoacid residues you will need more than the standard memory (120G).
8. Type `alphafold -h` for help.
9. Start the run `alphafold -p multimer -f protein1_protein2.fasta`.
10. For larger proteins (>3000 residues), type `alphafold -p multimer -f protein1_protein2.fasta -m 160G`.




