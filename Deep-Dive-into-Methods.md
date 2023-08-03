# Methods
## Convert caller outputs to CFF format
Original authors provide a script as well to convert to CFF format, however initial testing found it to be more fruitful to create our own script to convert to CFF format.

[make_cff_from_forte.R](https://github.com/pintoa1-mskcc/MetaFusion/blob/master/scripts/make_cff_from_forte.R) meant to convert FORTE fusion caller outputs to CFF format, where t_gene1 and t_gene2 are ENSG_ids. Must be used in conjunction with FORTE specialized gene_info file for metafusion to function as expected. 


## Reformat step:
[In the Metafusion.sh script, this is meant to remove chromosomes that do not fit a standard chromosome format and change NAs in the strand column to ".".](https://github.com/pintoa1-mskcc/MetaFusion/blob/27afe32eebe1e641d084802f940cff94bb100802/scripts/MetaFusion.sh#L82)
However, this line of code does not sufficiently remove all chromosomes which may not exist in the bed file. This step has been rewritten in Metafusion_forte.sh to hold out fusions where at least 1 chromosome does not exist in the gene_bed file provided. 




# Functionality Exceptions

Occasionally when switching genes to the "primary" GTF version with the gene_bed file (in our case this is v75) results in some fusions being annotated in an odd manner. 

## Gene Name does not exist in gene_bed (AKA primary GTF)
This will happen when a different Ensembl GTF file has a gene id which does not have a matching gene name in the primary GTF version. During the renaming step, the gene will be renamed to the callers original gene name, even if that gene name doesn't exist in our primary GTF. The reann_gene will be a different gene name that maps to the same chr:breakpoint in the primary GTF. Results generated off of the calculate_score step will therefore be related to the reann_gene, not the original callers gene information.


## Chromosome:breakpoint not in range of any genes in primary GTF
Sometimes manually curated gtfs (gencode) will have regions of the chromosome that do not exist in other GTFs. When this happens, reann_gene will automatically be assigned as NA and will have the lowest score possible. 


## Chromosome doesnt exist in gene bed
If reformatting step did not suffciently remove all chromosomes which do not exist in the gene bed, the reannotation step will break and  subsequent fusions will not be included in further analysis.. Only fusions which had been processed prior to encountering the fusion with the unusual chromosome will be analyzed. 

## Warning: Input gene annotations include multiple chr, strand, or regions (5Mb away). Skipping current gene annotation.
This warning occurs with our custom gene_bed and with the original provided gene bed during creation of the GeneAnnotation object. It means that if a gene name appears on different chromosomes or strands, only the first annotation metafusion encounters will be utilized for reannotation purposes.
```
Warning: Input gene annotations include multiple chr, strand, or regions (5Mb away). Skipping current gene annotation.
set([('SNORA81', 'chr18', 'r'), ('SNORA81', 'chr21', 'f'), ('SNORA81', 'chr3', 'f')])
Warning: Input gene annotations include multiple chr, strand, or regions (5Mb away). Skipping current gene annotation.
set([('CKS1B', 'chr1', 'f'), ('CKS1B', 'chr5', 'r')])
```