## OBITools custom pipeline 

This pipeline was designed to test the efficacy of the OBITools program (Boyer et al; 2014) in the quality filtering, merging and taxonomic assignment of benthic samples. 

The creation of this pipeline is part of a collaboration with the GEANS project which aims to establish accurate and standardized methods for assessing benthic communities in the North Sea. 

To ran this pipeline you will need to install the OBITools3 software:
https://git.metabarcoding.org/obitools/obitools3

For the taxonomic annotation, the BLAST alignment tool from NCBI is required. 
https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download
  
Having **Perl** and **R** installed is also necessary for the later steps of the workflow. 
 
### The OBItools pipeline

Below is the main pipeline that utilizes a set of OBITool commands to quality filter the pair reads of a sample. 

The syntax for this command should be written as such: 

`./obi_custom_pipeline.sh R1_file.fq R2_file.fq sample_name`

The output from this pipeline is a quality filtered fasta file that includes the name of the sample in the prefix.
This output file should then be used for the BLAST session.  

Alternatively, it is possible the OBITools pipeline for both the quality filtering and taxonomic annotation (saved in the file "compl_obit_custom.sh" . For this workflow however, I found that OBITools was too strict in its assignment and would only report a few alignments after the annotation step. The similarity threshold was set from 97% down to 70% yet alignments were still scarce. So I would not recommend using this script. 

### Annotation to the database using BLAST

This step of the pipeline uses a typical BLASTn alignment command to align the samples to the GEANS database. The similarity threshold in the command is set to 97%. 

To use the BLAST command that is available here, the syntax is: 

`./blast_obi.sh obitools_output_file.fasta output_file.fa`

Also it is necessary to change the location of the database inside the code of the script. 

### Quantification of taxa

For the quantification of top aligning taxa per query, we wrote a custom perl code that does just that as well as giving a few more statistics about the quality of each aligning taxa.  
 
The syntax is as such: 

`./gross_taxa_count.pl blast_obi_file.bl > output_file.tsv`

The structure of the output is a tabulated file with the following columns: sp_name (the species/taxon name), sp_nmbr (the number of alignments to that particular species/taxon), proportion_sp_to_query (the proportion of alignments of that particular species/taxon to the total number of queries, from 0-1), sp_mean_alilength (mean alignment length of species/taxon), sp_mean_pid (average percent identity of species/taxa), sp_mean_score (mean alignment 
 quality score of species/taxon). 
 

### Citations

Boyer F., Mercier C., Bonin A., Taberlet P., Coissac E. (2014) OBITools: a Unix-inspired software package for DNA metabarcoding. Molecular Ecology Resources, submitted.