# Installation Guide   
# **DRPBind_and_DeepDRPbind installation and use**

Download link: https://1drv.ms/u/s!AgYzkr19G8BKtYU222A5c6m4hZyiqw?e=acVinG

The predictor is available as a standalone package written and tested in MATLAB.

# **Installation**
To install DRPBind_and_DeepDRPbind on Ubuntu system

-	Unpack:  unzip DRPBind_and_DeepDRPbind.zip    
                 cd DRPBind_and_DeepDRPbind

# **Usage:**
In Ubuntu terminal type: matlab -nodisplay < Start_Prediction.m    
Or open and simulate 'Start_Prediction.m' from MATLAB GUI.

For updated version of DRPBind, use Start_Prediction_new.m 

# **Input files:** 
1. 'input.fasta' - Protein sequence fasta file, to be provided by user
2. 'PSSM.txt' - PSSM profile for the given sequence to be extracted by user using psiblast with nr database
3. 'HMM.txt' - HMM profile for the given sequence to be extracted by user using hhblits with uniprot20_2016_02 database
4. 'spider2.hsa2', spider2.hsb2' and 'spider2.spd3' files to be extracted by user using SPIDER2 package available at https://apisz.sparks-lab.org:8443/downloads/Resource/Protein/2_Protein_local_structure_prediction/old_versions/SPIDER2-hse_local.tgz

Before running the 'Start_Prediction.m' file, all the above 4 files should be placed in the 'DRPBind_and_DeepDRPbind' folder and the 'properties.txt' file in the DRPBind_and_DeepDRPbind folder must be updated as follow:
- line 6 with the full path of libsvm-3.22/matlab folder
- line 2, 4, 8 and 10 can be accordingly updated if users extract PSSM profiles, HMM profiles and spider2 files, otherwise no update of the lines required. Note: if PSSM.txt, HMM.txt and spider2 files are to be extracted for the given sequence, then in 'Start_Prediction.m' file , uncomment the lines 23, 31 and 39.


# **Output files:** 
Text file, DRPbind_ouput.txt and DeepDRPbind_ouput.txt will be saved in DRPBind_and_DeepDRPbind folder after Start_Prediction.m execution

###  Installing other compilers using command line:
 sudo apt-get install gawk

