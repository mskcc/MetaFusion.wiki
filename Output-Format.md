# Final.n#.cluster
Results from clustering, ranking and filtering step of metafusion. 
```
        "gene5_renamed_symbol" = 5' gene_info assigned name(s)
        "gene3_renamed_symbol" = 3' gene_info assigned name(s)
        "gene5_chr" = 5' chromosome
        "gene5_breakpoint" = 5' breakpoint(s), pipe separated if more than 1
        "gene3_chr" = 3' chromosome
        "gene3_breakpoint" = 3' breakpoint(s), pipe separated if more than 1
        "max_split_cnt" = Maximum split read count across all fusion calls for cluster
        "max_span_cnt" = Maximum span read count across all fusion calls for cluster
        "T_N" = tumor or normal
        "disease" = disease
        "tool" = tool(s) calling fusions in cluster
        "FusionType" = Reannotated Fusion Category
        "sample" = Sample name
        "cancer_db_hits" = OPTIONAL, currently outputting NA,.
        "FID" = All FIDs belonging to this cluster.
```



# Intermediates
## ${base}.reformat
Supposed to have removed irregular chromosomes. 

## ${base}.reformat.renamed
Rename input CFF file gene_names according to gene_info file

## ${base}.reformat.renamed.reann(.WITH_SEQ /exons) 
Add reannotation columns. This is the most data you can get out of Metafusion and corresponds to the filtered.cff file generated in FORTE. 
Column Description:
```
            "gene5_chr" = 5' gene chromosome
            "gene5_breakpoint" = 5' gene breakpoint
            "gene5_strand" = 5' gene strand
            "gene3_chr" = 3' gene chromosome
            "gene3_breakpoint" = 3' gene breakpoint
            "gene3_strand" = 3' gene strand
            "library" = RNA, DNA or NA
            "sample" = Sample name
            "T_N" = Tumor or normal
            "disease" = disease information. Currently being set to NA
            "tool" = tool name
            "max_split_cnt" = # split reads
            "max_span_cnt" = # spanning reads
            "gene5_renamed_symbol" = 5' gene info renamed symbol
            "gene5_tool_annotation" = tool's original annotation for 5' gene 
            "gene3_renamed_symbol" = 3' gene info renamed symbol 
            "gene3_tool_annotation" = tool's original annotation for 3' gene 
            "FusionType" = category according to metafusion
            "reann_gene5_symbol" = 5' reannotated gene name according to gene_bed file (cds/intron/UTR)
            "reann_gene5_region"= 5' reannotated gene region according to gene_bed file
            "reann_gene3_symbol"= 3' reannotated gene name according to gene_bed file (cds/intron/UTR)
            "reann_gene3_region"= 3' reannotated gene region according to gene_bed file
            "reann_gene5_on_bndry" = 5' reannoated gene on boundary according to gene_bed file
            "reann_gene5_close_to_bndry" = 5' reannoated gene close to boundary according to gene_bed file
            "reann_gene3_on_bndry" = 3' reannoated gene on boundary according to gene_bed file
            "reann_gene3_close_to_bndry = 3' reannoated gene close to boundary according to gene_bed file
            "score" = Fusion score according to reannotation information 
            "coding_id_distance" = # of coding genes between 5' and 3' genes if genes are on same chromosome. -1 if not on same chromsome
            "gene_interval_distance" = # bp between breakpoints if genes are on same chromosome. 
            "dnasupp" = Unsure meaning. Always -9
            "FID" = Fusion ID Number
            "gene5_seq" = Sequence according to FASTA +100 bp in front of 5' gene
            "gene3_seq" =  Sequence according to FASTA -100 bp in behind of 3' gene
            "is_inframe" = Always NA
            "closest_exon5" = gene_bed exon closest to 5' reann gene
            "closest_exon3" = gene_bed exon closest to 3' reann gene
            "captured_reads" = -1 NOT SURE MEANING
            "gene5_transcript_id" = first encountered 5' reann_transcript 
            "gene3_transcript_id" = first encountered 3' reann_transcript 
```

# Cis-sage.cluster
Any adjacent noncoding, samegene and readthrough events that may have biological significance. Same formatting as Final.n#.cluster, except additional first column called "TEST". 


### Metafusion FusionCategory description
![Metafusion, Bioinformatics Vol 37, Issue 19, October 2021](https://github.com/pintoa1-mskcc/MetaFusion/assets/90696363/9a4192f0-8287-4873-abbb-a1beceff7054)

CodingFusion: two genes which have a coding region in the gene_bed file. DOES NOT MEAN IT WILL PRODUCE PROTEIN
ReadThrough: Two genes next two each other on a strand
TruncatedCoding: A 5' coding region and a 3' non coding/intergenic region according to reannotation gene_bed information
TruncatedNoncoding: A 5' noncoding region and a 3' intergenic/coding/noncoding region. 
NoHeadGene: A 5' intergenic region and a 3' coding/noncoding/intergenic region
SameGene: 5' and 3' gene names are the same 