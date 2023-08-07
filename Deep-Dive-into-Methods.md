# Methods
## Convert caller outputs to CFF format
Original authors provide a script as well to convert to CFF format, however initial testing found it to be more fruitful to create our own script to convert to CFF format.

[make_cff_from_forte.R](https://github.com/pintoa1-mskcc/MetaFusion/blob/master/scripts/make_cff_from_forte.R) meant to convert FORTE fusion caller outputs to CFF format, where t_gene1 and t_gene2 are ENSG_ids. Must be used in conjunction with FORTE specialized gene_info file for metafusion to function as expected. 


## Reformat step:
In the Metafusion.sh script, this is meant to remove chromosomes that do not fit a standard chromosome format and change NAs in the strand column to ".". However, this line of code does not sufficiently remove all chromosomes which may not exist in the bed file. This step has been rewritten in Metafusion_forte.sh to hold out fusions where at least 1 chromosome does not exist in the gene_bed file provided. 

## Rename step:
`scripts/rename_cff_file_genes.MetaFusion.py` iterates over every fusion in the input CFF, removing excess formatting in the gene name from the original callers. Each tool's gene names are converted to gene_info's preferred Symbol. 

## Reannotation Step
`scripts/reann_cff_fusion.py` iterates over every fusion reannotating the breakpoint according to the provided gene_bed file. Selects a NEW gene_name called reann_gene from gene_bed file which Metafusion will use to score and categorize the fusion pair.
### Steps:
1. Identify all gene_bed entries (transcripts and genes) where breakpoint is between the start and end positions: `matched_genes`
2. Keep renamed_gene_name if exists in `matched_genes`, otherwise test all matched_genes
3. Set possible gene fusions combinations from matched_genes according to strand information. (Reference for fusion strand biology)[https://wiki.arrayserver.com/wiki/index.php/Fusion_strand_and_strands_of_fusion_partners].
4. Score all possible gene fusion combinations, set reann gene, fusioncategory, and transcript id
5. Assign FID for every input fusion
6. Add FASTA sequence +/-100 bp of breakpoint of fusion if FASTA provided 

### Scoring
For every gene pair possible from the matched_gene lists, find the max scoring gene pair. Identify 5' -> 3' order. Most of the time, gene orders should not be changed, as Arriba, FusionCatcher and StarFusion output their fusions in the best predicted order.
For every gene in matched_gene lists first score the gene by:
1. If gene name does not exist in gene_bed file set score to 0.5 (intergenic). Break.
2. Identify if reann_gene is coding
3. Identify if breakpoint is on the boundary or close to a boundary (defined as within +/- 5bp) of a entry in the gene bed file
4. Identify region of gene_bed entry (exon/cds --> UTR --> intron)
4. Assign score according to this table:
```
        score_exon_bnd = 3
        score_exon_bnd_close = 2.9
        score_utr_bnd = 2.5
        score_utr_bnd_close = 2.4
        score_in_exon = 2
        score_in_utr = 1.5
        score_in_intron = 1
        score_intergenic = 0.5
```
Select the highest scoring reann_gene (and transcript) for 5' and 3' genes. Set reann_gene to highest scoring pair. The following values are based on selection of reann_gene:
```
            "FusionType"
            "reann_gene5_symbol",
            "reann_gene5_region",
            "reann_gene3_symbol",
            "reann_gene3_region",
            "reann_gene5_on_bndry",
            "reann_gene5_close_to_bndry",
            "reann_gene3_on_bndry",
            "reann_gene3_close_to_bndry",
            "score",
            "coding_id_distance",
            "gene_interval_distance",
            "closest_exon5",
            "closest_exon3",
            "gene5_transcript_id",
            "gene3_transcript_id"
```
## Clustering
Utilize bedtools PAIR_TO_PAIR function to identify FIDs within 100bp of one another. Identify any renamed_gene_names which match. (Note this is the gene_name that is assigned during the renamed step NOT the reannotation step). Build a graph with RBGL's ftM@graphNEL function . 

## Filtering and rank
Filters out fusions called in less than N callers, fusions on SameGene, adjacent noncoding fusions, readthrough events and blocklist filter genes. Fusions will be ranked according to number of callers calling that clustered fusion. 

# Functionality Exceptions

Occasionally when switching genes to the "primary" GTF version with the gene_bed file (in our case this is v75) results in some fusions being annotated in an odd manner. 

## Gene Name does not exist in gene_bed (AKA primary GTF)
This will happen when a different Ensembl GTF file has a gene id which does not have a matching gene name in the primary GTF version. During the renaming step, the gene will be renamed to the callers original gene name, even if that gene name doesn't exist in our primary GTF. The reann_gene will be a different gene name that maps to the same chr:breakpoint in the primary GTF. Results generated off of the calculate_score step will therefore be related to the reann_gene, not the original callers gene information.

#### Example
FusionCatcher calls IGH_locus_(b):chr14:106329468. However IGH_locus_(b) does not exist in v75 GTF. When Metafusion reannotates this breakpoint, it finds IGHJ6. Therefore, all annotations and scores are generated off of the IGHJ6:chr14:106329468 location in v75. 


## Chromosome:breakpoint not in range of any genes in primary GTF
Sometimes manually curated gtfs (gencode) will have regions of the chromosome that do not exist in other GTFs. When this happens, reann_gene will automatically be assigned as NA and will have the lowest score possible. 

### Example
Starfusion calls MALT1:chr18:56337141. However, within v75 GTF this region DOES NOT EXIST. All annotations are set to NA. Lowest score assigned. 

## Chromosome doesn't exist in gene bed
If reformatting step did not sufficiently remove all chromosomes which do not exist in the gene bed, the reannotation step will break and  subsequent fusions will not be included in further analysis.. Only fusions which had been processed prior to encountering the fusion with the unusual chromosome will be analyzed. 

### Example
Fusioncatcher has a patch chrUn_gl000228 which does not exist within v75. If a chromosome doesnt exist in the primary GTF, metafusion will STOP parsing any more lines in the CFF and break. These need to be removed prior to entering metafusion, which is the purpose of the reformatting step. 

## Annotated gene names does not match renamed/tool gene name
Possible explanations for this flag:
1) The renamed gene name does NOT exist within the gene_bed file
2) The breakpoint specified by the tool does not have the same gene locations. A different gene name exists at the breakpoint in the gene bed file. Annotated the fusion on the new found gene name
3) When scoring annotated gene fusion, fusion order was flipped due to higher scoring gene pair being identified.Theoretically should not happen with FORTE callers, but need to be aware that this is an option. 

## Example:
Starfusion calls DUX4:chr4:190996354. At the chr4:190996354 location in v75 is DUX4L6 and metafusion assigned the reann_gene_name to DUX4L6, setting all annotations off of this call. HOWEVER, clustering will be off of DUX4. 

## Warning: Input gene annotations include multiple chr, strand, or regions (5Mb away). Skipping current gene annotation.
This warning occurs with our custom gene_bed and with the original provided gene bed during creation of the GeneAnnotation object. It means that if a gene name appears on different chromosomes or strands, only the first annotation metafusion encounters will be utilized for reannotation purposes.
```
Warning: Input gene annotations include multiple chr, strand, or regions (5Mb away). Skipping current gene annotation.
set([('SNORA81', 'chr18', 'r'), ('SNORA81', 'chr21', 'f'), ('SNORA81', 'chr3', 'f')])
Warning: Input gene annotations include multiple chr, strand, or regions (5Mb away). Skipping current gene annotation.
set([('CKS1B', 'chr1', 'f'), ('CKS1B', 'chr5', 'r')])
```