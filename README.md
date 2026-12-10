# wgcna_fish

Jupyter Notebooks: WGCNA approach applied to fish plasma

Based on the tutorial https://moodle.france-bioinformatique.fr/pluginfile.php/703/mod_folder/content/0/WGCNA/WGCNA.html?forcedownload=1

1. WGCNA_COR_main
* Details of a workflow using the [R package WGCNA](https://cran.r-project.org/web/packages/WGCNA/index.html) (Weighted Gene Co-expression Network Analysis) to analyze NMR-based metabolomics data. This process involves constructing correlation networks between variables and subsequently identifying clusters of variables (modules) that exhibit similar expression profiles.
2. WGCNA_bootstrap_1
* An initial assessment of the overall stability of the modules, determining the proportion of variables from an original module that remain grouped together in a corresponding module following the resampling of individuals (with replacement). A "recovery score" — representing the proportion of variables from the original module that are found together in the corresponding bootstrap module — is calculated. This yields a distribution of recovery scores for each module, from which the mean and a confidence interval for the reproducibility of each module can be derived.
3. WGCNA_bootstrap_2
* A second assessment involving the construction of a stability matrix to determine how frequently each variable remains associated with its original module. To achieve this, WGCNA modules are reconstructed multiple times, each time using a different subset (80%) of the original samples. We then measure the frequency with which two variables—initially grouped within the same module—remain together. This allows for the identification of variables within each module that exhibit low stability.

**Note**

The source code provided in this repository is part of the submitted paper in the Comparative Biochemistry and Physiology - Part D: Genomics and Proteomics, entitled :
"Is there a metabolomic basis for phenotypic and quality traits in genetically-selected rainbow trout fed alternative diets ?"

Authors: Catherine Deborde, Simon Roques, Florence Lefèvre, Jérôme Bugeon, Daniel Jacob, Mathilde Dupont-Nivet, Françoise Médale, Sandrine Skiba-Cassy, Annick Moing, Benoit Fauconneau.

