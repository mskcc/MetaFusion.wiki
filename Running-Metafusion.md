To run Metafusion the way it is originally intended please follow steps detailed in [Metafusion Manual](https://github.com/ccmbioinfo/MetaFusion/wiki/metafusion_sop#structure-of-metafusion-command), using Metafusion.sh. Please see [differences between this repo and original metafusion repo here](https://github.com/ccmbioinfo/MetaFusion/compare/master...pintoa1-mskcc:MetaFusion:master).  August 3rd 2023, primary differences are adding comments to logic, revealing assigned transcript and fixing a [bug](https://github.com/ccmbioinfo/MetaFusion/issues/11#issuecomment-1603141708) 

For results comparable to FORTE Metafusion outputs, please see [Metafusion_forte.sh](https://github.com/mskcc/forte/blob/feature/make_cff/bin/Metafusion_forte.sh) and [custom script to add cluster and flag information](https://github.com/mskcc/forte/blob/feature/make_cff/bin/add_flags_and_cluster_information.R), and utilize the cmopipeline/metafusion container built off of this repo. 

Differences between scripts include:
1. No longer requiring "script" directory to be declared
2. Removal of fusion_annotator and fusion_benchmarking functionality
3. Hold out fusions in chromosomes not belonging to gene_bed file
4. Automatic annotation of closest exons 
5. Ensure clustering by breakpoint and gene name even if annotation of closest exons occurs
6. Generate final filtered CFF output, identifying fusions belonging to final clusters and cis-sage clusters
7. Running add_flags_and_cluster_information on the final filtered CFF flags fusions metafusion struggles to annotate, assigns clusterIDs to fusions within the same cluster and adds fusions held out in 3 back to the final output.
