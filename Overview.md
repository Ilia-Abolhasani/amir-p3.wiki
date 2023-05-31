# Overview

AmiR-P3 is an advanced ab initio plant miRNA prediction pipeline written in Python 3.*. It is designed to address the challenges associated with miRNA prediction in plants by leveraging various computational techniques and integrating several tools.

The pipeline allows users to adjust prediction criteria based on state-of-the-art biological knowledge of plant miRNA properties. It starts by finding potential homologs of known plant miRNAs in the input sequence(s) and ensures they do not overlap with protein-coding regions. Then, it computes minimum free energy structures of the presumed RNA sequences using tools such as contrafold, mfold, unafold, viennaRNA, and mxfold2 (if installed). A pre-trained deep learning classification model is used to predict potential miRNAs based on the computed structures. Finally, a set of criteria is applied to select the most likely miRNAs from the predicted set.

AmiR-P3 offers features such as comprehensive sequence analysis, compatibility with viennaRNA, and optional coding sequence filtration using diamond or blastx. It provides accurate miRNA predictions across various plant species, making it suitable for both conserved and novel miRNA discovery.

To get started with AmiR-P3, please refer to the [Installation](Installation) and [Usage](Usage) pages for detailed instructions on installation, setup, and how to run the pipeline.

