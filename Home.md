Welcome to the MetaFusion wiki!

This repo was originally forked from https://github.com/ccmbioinfo/MetaFusion early 2023. 

> See the Wiki for documentation at https://github.com/ccmbioinfo/MetaFusion/wiki

> Full text can be found here: https://www.biorxiv.org/content/10.1101/2020.09.17.302307v2

> Manuscript published in Bioinformatics: https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btab249/6263829

This fork has edited the original metafusion code for production into our FORTE pipelines. Recommended use with a docker or singularity image available through cmopipeline. 

Differences from original metafusion repo include:
* Creation of gene_bed on v75.gtf
* Specialized creation of gene_info file for FORTE
* Comments on logic
* Reveal assigned transcript 
* Created make_cff_from_forte.R to convert StarFusion, Arriba and FusionCatcher outputs to CFF format, original python script from Metafusion is not compatible with FORTE's specialized gene_info file.
  * [make_cff_from_forte.R](https://github.com/pintoa1-mskcc/MetaFusion/blob/master/scripts/make_cff_from_forte.R), differs from the [standard CFF](https://github.com/ccmbioinfo/MetaFusion/wiki/metafusion-file-formats) format, instead assigning ENSG_ID to t_gene1 and t_gene2.


