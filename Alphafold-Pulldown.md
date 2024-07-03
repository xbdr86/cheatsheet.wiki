1. Copy scripts `AlphaPulldown_msa.sh` and `AlphaPulldown_gpu.sh` from /opt/bioxray/scripts.
2. Go to your work directory `cd 0_AlphaPulldown/`.
3. The work directory will contain two `.fasta` files containing the `targets.fasta` (multiple sequences of putative binders) and `bai.fasta` (our protein or proteins of interest). Make sure that the sequences are pasted as single lines.
4. Run `sh AlphaPulldown_msa.sh` to generate the sequence alignments (here the program uses by default MMSEQS2 instead of MSA).
5. Once all the alignments are done (under the folder `features`). Load `module load AlphaPulldown_helper`, this is used in the next and later steps.
6. Run `make_candidates` to generate the file `candidates.txt` with the names of all the .pkl files that were generated, and move it one directory up. Make a `bait.txt` containing the name of the bait(s).
7. Run `sh AlphaPulldown_gpu.sh` to model interactions.
8. Wait for all models to be generated under the folder `pulldown`. There will be one folder of results generated for each bait and target combination.
9. You can view the results with a visualization program running `PAE_viewer` from your upper folder.