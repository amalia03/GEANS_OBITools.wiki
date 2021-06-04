## OBITools custom pipeline 

This pipeline was designed to test the efficacy of the OBITools program (Boyer et al; 2014) in the quality filtering, merging and taxonomic assignment of benthic samples. 

To ran this pipeline you will need to install the OBITools3 software:
https://git.metabarcoding.org/obitools/obitools3

For the taxonomic annotation, the BLAST alignment tool from NCBI is required. 
https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download
  
The creation of this pipeline is part of a collaboration that aims to establish accurate and standardised methods for assessing benthic communities. 
 
### The OBItools pipeline

Below is the main pipeline that utilizes a set of OBITool commands to quality filter the pair reads of a sample. 

`./obi_custom_pipeline.sh R1_file.fa R2_file.fa sample_name`

The output from this pipeline is a quality filtered fasta file with the sample name, ready for taxonomic annotation. 
Alternatively, it is possible the OBITools pipeline for both the quality filtering and taxonomic annotation. For this workflow however, I found that OBITools was too strict in its assignment and would only report a few allignments after the annotation step. 

Boyer F., Mercier C., Bonin A., Taberlet P., Coissac E. (2014) OBITools: a Unix-inspired software package for DNA metabarcoding. Molecular Ecology Resources, submitted.