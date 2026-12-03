---
layout: default
title: "Metagenomic taxonomic annotation workflow"
subtitle: "SOP: Metagenome 2 - Taxonomic annotation"
show_sidetoc: true
header_type: base
permalink: /docs/sop-metagenome-2-taxonomy/
---

<img src="/assets/images/Workflows_metagenome.png" alt="Metagenome overview" style="width: 100%; height: auto;">

> <i class="fa-solid fa-circle-exclamation"></i> <b>Workflow status:</b> we think that this all should be working but we haven't run through it with multiple projects yet. 
{: .alert .alert-primary .p-3}

## Introduction

The aim here is to classify your sequences taxonomically. We're assuming that you're already been through [Metagenome 1 - initial QC](/docs/sop-metagenome-1-initial-qc/) and have quality-controlled metagenomic reads with host-associated reads removed (if appropriate).

In this SOP we use Kraken 2 and a range of different databases to classify our reads taxonomically. This is based on a large amount of experience in trying to figure out the "best" way and our approach has evolved over time.
- When we first started investigating this, we noticed that we got vastly different results using Kraken 2 and MetaPhlAn 3, with MetaPhlAn often not identifying any taxa at all in our samples and Kraken identifying way too many. We published a paper ([Wright et al. 2023](https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000949)) showing that using a confidence threshold with Kraken allowed more accurate taxonomic classification than MetaPhlAn (higher precision) while retaining high recall of taxa.
- As we started to apply this to different projects, particularly environmental ones, we realised that applying confidence thresholds to samples from environments with taxa that do not share great similarity to those in reference databases quickly leads to a very small proportion of reads being classified, and we therefore wanted to investigate other methods that we could apply to our Kraken results to increase the accuracy (decrease the number of false positives), particularly in samples that have low microbial biomass/high host contamination.
- We came up with a simple method where the reads from taxa identified by Kraken (or another read-based taxonomic classifier) can be mapped back to the reference genome of the species that they have been identified as. We published that paper ([Wright et al. 2026](https://doi.org/10.1099/mgen.0.001739)) this year, along with a tool that can be used to run these analyses, [GeCoCheck](https://github.com/R-Wright-1/GeCoCheck/wiki).
- We are now wanting to combine this with using the [Genome Taxonomy Database](https://gtdb.ecogenomic.org/) for Kraken (available from the [Langmead lab page](https://benlangmead.github.io/aws-indexes/k2)), which gives more species-level classifications than NCBI taxonomy due to more taxonomic ranks being filled in. We are cautious in that we still want to use a large, complete database as a first pass to avoid [erroneous classifications that can come from incomplete databases](https://pubmed.ncbi.nlm.nih.gov/32106809/).
- Initially we were using a two-step approach where we would do a first round of classification with a large, complete database (such as our RefSeq V214 database described below), filtering out reads that mapped to bacteria/archaea, and running a second classification step on them with the GTDB database. We actually think this is likely more computationally intensive/takes longer to achieve than just classifying all reads with any databases of interest, and so that is what we show here.

This workflow therefore consists of:
- Classifying all reads with Kraken 2 + complete RefSeq V214 database (note that this includes all bacteria + archaea + viruses, only complete eukaryotic genomes, other adapter + plasmid sequences)
- Classifying all reads with Kraken 2 + GTDB r226 database (this includes all GTDB r226 genomes - based on NCBI RefSeq V226 - as well as 52,605 isolate genomes and MAGs from the Mouse Gastrointestinal Bacteria Catalogue (MGBC) and 16,626 MAGs from the Integrated Mouse Gut Metagenome Catalog (iMGMC). See the recent [paper describing GTDB](https://academic.oup.com/nar/article/54/D1/D743/8296754) for further details)
- Classifying all reads with Kraken 2 + NCBI V233 Microeukaryote database (constructed using Genbank fungi + protozoa + RefSeq non-metazoans. This database includes 28,516 genomes)
- Running GeCoCheck on all species-level GTDB r226 and MicroEuk V233 taxonomic annotations
- Combining all taxonomic annotations together for each read and determining which is the taxonomic annotation to use

Note on viral taxonomic annotation: we have not typically worked on samples that have a large viral component and we have therefore not included a step for this analysis. If this is your interest, we suggest investigating other pipelines. 

## Requirements

We are assuming here that you are already familiar with the command line and can install these packages for yourself. You will need the following conda environments:

* `kraken2-v2.17.1-github` - environment containing Kraken 2 (installed from Github so that it has the new `k2` wrapper working) and GNU parallel
* `GeCoCheck-v0.0.5` - environment containing GeCoCheck

See our [server setup tutorial](/docs/tutorials/2026-server-setup/) for more information. 

## Scripts needed

These can be downloaded from [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/scripts/):
* `get_taxonomy_dict.py`
* `merge_kraken.py`
* `get_taxonomic_annotation.py`
* `collate_taxonomic_annotation.py`

```bash
wget https://kronos.pharmacology.dal.ca:8080/public_files/MH2/scripts/merge_kraken.py
wget https://kronos.pharmacology.dal.ca:8080/public_files/MH2/scripts/get_taxonomic_annotation.py
wget https://kronos.pharmacology.dal.ca:8080/public_files/MH2/scripts/collate_taxonomic_annotation.py
wget https://kronos.pharmacology.dal.ca:8080/public_files/MH2/scripts/get_taxonomy_dict.py
```

## 1. Taxonomic assignment of sequences using Kraken 2

Whichever database(s) you are using for taxonomic classification, you will first need to activate the Kraken environment:
```bash
conda activate kraken2-v2.17.1-github
```

And set the number of threads that we'll be using for all of the steps here:
```bash
NCORES=24
```

### 1.1. Build or acquire Kraken 2 database(s)

> <i class="fa-solid fa-circle-exclamation"></i> We will try to make either our databases or instructions for replicating our databases with the latest NCBI RefSeq available soon. 
{: .alert .alert-primary .p-3}

#### 1.1.1. Get a large, complete database

We recommend one with all NCBI genomes if possible, although this does require a large amount of RAM to use (equal to the database size).

Our in-lab database uses a 1.2 TB database built using RefSeq V220 genomes (updated version of the best database described in [our paper](https://doi.org/10.1099/mgen.0.000949)): 

- all bacteria + archaea + viruses  
- only complete eukaryotic genomes  
- other adapter + plasmid sequences

You can find it [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/databases/Kraken2_RefSeqV220/).

If you are unable to use this database, our testing previously found that using the largest database you are able to is best - if you are not building this yourself, then the Kraken 2 `core_nt` database from [this page](https://benlangmead.github.io/aws-indexes/k2) is best. You can download the current version at time of writing like so:
```bash
mkdir kraken2_core_nt && cd kraken2_core_nt
wget https://genome-idx.s3.amazonaws.com/kraken/k2_core_nt_20251015.tar.gz
tar -xvf k2_core_nt_20251015.tar.gz
rm k2_core_nt_20251015.tar.gz
```
This is ~316 GB total, but will require more storage space while being decompressed. 

#### 1.1.2. Get the GTDB database for bacteria and archaea

We use the GTDB database constructed and hosted by the Langmead lab [here](https://benlangmead.github.io/aws-indexes/k2). To download:
```bash
mkdir k2_gtdb_genome_reps_20250609 && cd k2_gtdb_genome_reps_20250609
wget https://genome-idx.s3.amazonaws.com/kraken/k2_gtdb_genome_reps_20250609.tar.gz
tar -xvf k2_gtdb_genome_reps_20250609.tar.gz
rm k2_gtdb_genome_reps_20250609.tar.gz
```
This is ~644 GB total, but will require more storage space while being decompressed. 

Note that while you will see this in our publicly available files, you will be unable to open it - this is stored here for members of our lab, but for anyone else we would like you to download from the existing location to avoid extra load on our servers :) 

#### 1.1.3. Get a microeukaryote database

Again, we will try to make these available soon but our database contains:
- Eukaryotic genomes from NCBI RefSeq and Genbank (i.e. 2759, eukaryote taxonomy ID, is in the parents)
    - Non-metazoan (i.e. 33208, metazoa taxonomy ID, is not in the parents)
    - Non-streptophyta (i.e. 35493, streptophyte taxonomy ID, is not in the parents)

This is ~443 GB total.

You can find it [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/databases/kraken2_microeuk_RefSeqV233/). 

### 1.2. Run Kraken 2 with complete database

First, we'll use the Kraken 2 complete database to classify the taxa within our samples. Note that here you should rename the output folders appropriately for the database that you are using.

First, set up the output folder names and the database location:
```bash
export OUTRAW="kraken2_outraw_RefSeqV220"
export KREPORT="kraken2_kreport_RefSeqV220"
export KRAKEN_DB="/home/shared/MH2/databases/Kraken2_RefSeqV220/"
```

Then make the output directories - this step is really important because Kraken will still run if these do not exist, but no output will be saved!
```bash
mkdir $OUTRAW
mkdir $KREPORT
```

Run Kraken:
```bash
parallel -j 1 --eta 'k2 classify \
                     --db $KRAKEN_DB \
                     --use-daemon \
                     --threads $NCORES \
                     --output $OUTRAW/{= s:.*/::; s/_R1\.fastq$// =}.kraken \
                     --report $KREPORT/{= s:.*/::; s/_R1\.fastq$// =}.kreport \
                     --paired \
                     --use-names {} {= s/_R1\.fastq$/_R2.fastq/ =}' \
                     ::: kneaddata_out/*_R1.fastq
```
Note that here the `--use-daemon` flag means that the database is only going to be loaded into RAM once - this can take quite a while with a large database, so is good to avoid replicating.

And then run this step to remove the database from RAM:
```bash
k2 clean --stop-daemon
```

### 1.3. Run Kraken 2 with GTDB

Now let's do the same with the GTDB Kraken database. 

Set up the output folder names and the database location:
```bash
export OUTRAW="kraken2_outraw_GTDBr226"
export KREPORT="kraken2_kreport_GTDBr226"
export KRAKEN_DB="/home/shared/MH2/databases/k2_gtdb_genome_reps_20250609/"
```

Make the output folders:
```bash
mkdir $OUTRAW
mkdir $KREPORT
```

Run Kraken 2:
```bash
parallel -j 1 --eta 'k2 classify \
                     --db $KRAKEN_DB \
                     --use-daemon \
                     --threads $NCORES \
                     --output $OUTRAW/{= s:.*/::; s/_R1\.fastq$// =}.kraken \
                     --report $KREPORT/{= s:.*/::; s/_R1\.fastq$// =}.kreport \
                     --paired \
                     --use-names {} {= s/_R1\.fastq$/_R2.fastq/ =}' \
                     ::: kneaddata_out/*_R1.fastq
```

And then run this step to remove the database from RAM:
```bash
k2 clean --stop-daemon
```

### 1.4. Run Kraken 2 with MicroEukaryote database

And we'll do the same again with the MicroEukaryote database. 

Set up the output folder names and the database location:
```bash
export OUTRAW="kraken2_outraw_MicroEukV233"
export KREPORT="kraken2_kreport_MicroEukV233"
export KRAKEN_DB="/home/shared/MH2/databases/kraken2_microeuk_RefSeqV233/"
```

Make the output folders:
```bash
mkdir $OUTRAW
mkdir $KREPORT
```

Run Kraken 2:
```bash
parallel -j 1 --eta 'k2 classify \
                     --db $KRAKEN_DB \
                     --use-daemon \
                     --threads $NCORES \
                     --output $OUTRAW/{= s:.*/::; s/_R1\.fastq$// =}.kraken \
                     --report $KREPORT/{= s:.*/::; s/_R1\.fastq$// =}.kreport \
                     --paired \
                     --use-names {} {= s/_R1\.fastq$/_R2.fastq/ =}' \
                     ::: kneaddata_out/*_R1.fastq
```

And then run this step to remove the database from RAM:
```bash
k2 clean --stop-daemon
```

## 2. Run GeCoCheck

Next, we will run GeCoCheck on the classifications that we are particularly interested in - in this case, that is the GTDB and MicroEuk classifications, as we are just using the RefSeq database to determine which domain our reads belong to. This will confirm that the taxa identified by Kraken actually have reads that can map to the reference genomes. 

Here, GeCoCheck is expecting you to have a metadata file that has two columns, one containing sample ID's and a second with a metadata category of interest. You should also change the `project_name` to something descriptive. You can see an example on the Github [here](https://github.com/R-Wright-1/GeCoCheck/tree/main/example_data).

First, we'll activate the GeCoCheck environment:
```bash
conda activate GeCoCheck-v0.0.5
```

### 2.1. On GTDB classifications

Because we are using GTDB classifications, we need to provide the assembly summaries and already download the genomes ourselves. These are files that I modified from the Kraken taxonomy that has been used along with the GTDB metadata. These are for release 226 of GTDB and you can download these files [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/databases/GeCoCheck/GTDB/):
```bash
mkdir GeCoCheck_out_GTDBr226
cd GeCoCheck_out_GTDBr226
wget https://kronos.pharmacology.dal.ca:8080/public_files/MH2/databases/GeCoCheck/GTDB/assembly_summary_archaea.txt
wget https://kronos.pharmacology.dal.ca:8080/public_files/MH2/databases/GeCoCheck/GTDB/assembly_summary_bacteria.txt
cd ..
```

You will also want to get the GTDB genomes:
```bash
wget https://kronos.pharmacology.dal.ca:8080/public_files/MH2/databases/GeCoCheck/GTDB/gtdb_genomes.tar.gz
tar -xvf gtdb_genomes.tar.gz
rm gtdb_genomes.tar.gz
```

Now we will run GeCoCheck. There are a few parameters here that we will want to set:
```bash
export KREPORT=kraken2_kreport_GTDBr226
export OUTRAW=kraken2_outraw_GTDBr226
export GENOMES=/bigpool/shared/GeCoCheck/gtdb_genomes/gtdb_genomes
export BOWTIE2_DB=/bigpool/shared/GeCoCheck/gtdb_genomes/bowtie2_db
export READ_LIM=57
export PROJECT_NAME=project_name
export METADATA=metadata.csv
export GECO_OUT=GeCoCheck_out_GTDBr226
export FASTQ=kneaddata_out
```
Note that it is not essential to set `GENOMES` or `BOWTIE2_DB`, but if you plan to run GeCoCheck on multiple projects then this may be useful to avoid needing to download these genomes every time.

You can set the `READ_LIM` to anything you like, but this means that GeCoCheck will only be run on taxa with at least this many reads assigned in a single sample. I am currently recommending that you set this to be 0.001% of the average reads per sample. So if your average reads per sample (after KneadData) was 5,664,645, then 0.001% of this is 56.65, which rounds to 57.

`PROJECT_NAME` will be used internally for looking at the taxa that are found within any of your samples. 

And then we can run GeCoCheck:
```bash
coverage_pipeline.py \
            --processors $NCORES \
            --sample_metadata $METADATA \
            --project_name $PROJECT_NAME \
            --fastq_dir $FASTQ \
            --kraken_kreport_dir $KREPORT \
            --kraken_outraw_dir $OUTRAW \
            --output_dir $GECO_OUT \
            --genome_dir $GENOMES \
            --bowtie2_db_dir $BOWTIE2_DB \
            --coverage_program Bowtie2 \
            --read_lim $READ_LIM \
            --paired \
            --grouped_samples_only
```

Note that we are running this with the grouped_samples_only option.

### 2.2. On MicroEuk V233 classifications

Here we will do similar to above but for the MicroEuk classifications. Here the only additional thing that we will need to do is get the full Genbank assembly summary - the default is RefSeq and the MicroEuk databases uses Genbank also:
```bash
mkdir GeCoCheck_out_MicroEukV233
cd GeCoCheck_out_MicroEukV233
wget https://ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_genbank.txt
mv assembly_summary_genbank.txt assembly_summary_refseq.txt
```
Note that currently we just rename the `assembly_summary_genbank.txt` to `assembly_summary_refseq.txt` to match what GeCoCheck is expecting, but I'll update this within GeCoCheck at some point in the future!

Now we will run GeCoCheck. There are a few parameters here that we will want to set:
```bash
export KREPORT=kraken2_kreport_MicroEukV233
export OUTRAW=kraken2_outraw_MicroEukV233
export GENOMES=/bigpool/shared/GeCoCheck/genomes
export BOWTIE2_DB=/bigpool/shared/GeCoCheck/bowtie2_db
export READ_LIM=57
export PROJECT_NAME=project_name
export METADATA=metadata.csv
export GECO_OUT=GeCoCheck_out_MicroEukV233
export FASTQ=kneaddata_out
```
See the above notes on some of these.

And then we can run GeCoCheck:
```bash
coverage_pipeline.py \
            --processors $NCORES \
            --sample_metadata $METADATA \
            --project_name $PROJECT_NAME \
            --fastq_dir $FASTQ \
            --kraken_kreport_dir $KREPORT \
            --kraken_outraw_dir $OUTRAW \
            --output_dir $GECO_OUT \
            --genome_dir $GENOMES \
            --bowtie2_db_dir $BOWTIE2_DB \
            --coverage_program Bowtie2 \
            --read_lim $READ_LIM \
            --paired \
            --grouped_samples_only \
            --all_domains
```
Note that the only differences here from above are the output directory and we have added the `--all_domains` flag so that we actually check the Eukaryotes.

### 2.3. Other

If you also used another method for assigning taxonomic classifications to viral reads then feel free to add in an additional verification step here! You should also add it in as Step 3.3. below.

## 3. Filter results based on GeCoCheck output

Now that we have the GeCoCheck results, we will want to filter our output files based on these.

Here we're setting the read limit to 1, meaning that we only require a single read to be mapped to a genome across the samples to call this as present. This is the least stringent we can do so feel free to modify this as you see appropriate. Within GeCoCheck the default is to check for this read mapping across all samples, but you can change this to within sample grouping or within a single sample (using the `--samples_grouping` option). 

Also note that we have set `--unchecked classified` below - this means that both reads classified above the species level as well as taxa with fewer than the read limit set above for the GeCoCheck `coverage_pipeline.py` run will be kept in the output. These higher taxonomic rank classifications are less likely to be problematic and you may choose to filter out taxa with < your read limit set above in downstream analyses anyway.

### 3.1. On GTDB classifications

First, we'll do this for the GTDB classifications. And we'll again set some parameters to start with:
```bash
export KREPORT=kraken2_kreport_GTDBr226/
export OUTRAW=kraken2_outraw_GTDBr226/
export GECO_OUT=GeCoCheck_out_GTDBr226/
export READ_LIM=1
export PROJECT_NAME=project_name
export METADATA=metadata.csv
export NEW_OUTRAW=kraken2_outraw_GTDBr226_GeCoCheck/
export KRAKEN_DB=/home/shared/MH2/databases/k2_gtdb_genome_reps_20250609/
```

And then run this:
```bash
filter_kraken_outraw.py \
            --kraken_outraw_dir $OUTRAW \
            --gecocheck_out_dir $GECO_OUT \
            --kraken_kreport_dir $KREPORT \
            --koutraw_filt_dir $NEW_OUTRAW \
            --read_limit $READ_LIM \
            --sample_metadata $METADATA \
            --project_name $PROJECT_NAME \
            --unchecked classified \
            --for_stratified_out \
            --kraken_database $KRAKEN_DB
```

### 3.2. On MicroEuk classifications

And now we'll do this for the MicroEuk classifications. And we'll again set some parameters to start with:
```bash
export KREPORT=kraken2_kreport_MicroEukV233/
export OUTRAW=kraken2_outraw_MicroEukV233/
export GECO_OUT=GeCoCheck_out_MicroEukV233/
export READ_LIM=1
export PROJECT_NAME=project_name
export METADATA=metadata.csv
export NEW_OUTRAW=kraken2_outraw_MicroEukV233_GeCoCheck/
export KRAKEN_DB=/home/shared/MH2/databases/kraken2_microeuk_RefSeqV233/
```

And then run this:
```bash
filter_kraken_outraw.py \
            --kraken_outraw_dir $OUTRAW \
            --gecocheck_out_dir $GECO_OUT \
            --kraken_kreport_dir $KREPORT \
            --koutraw_filt_dir $NEW_OUTRAW \
            --read_limit $READ_LIM \
            --sample_metadata $METADATA \
            --project_name $PROJECT_NAME \
            --unchecked classified \
            --for_stratified_out
```

## 4. Collate all output

Now we can combine all of these taxonomic annotations together. We'll also want to get all of the taxonomic ranks for these reads, so the first thing we'll do is create a dictionary of all taxa using the taxonomy information that comes with each of the Kraken databases that we used:
```bash
python get_taxonomy_dict.py \
              --tax_folder /bigpool/shared/kraken_databases/Kraken2_RefSeqV220/taxonomy/ \
              --output_file Kraken2_RefSeqV220_taxa.dict

python get_taxonomy_dict.py \
              --tax_folder /bigpool/shared/kraken_databases/k2_gtdb_genome_reps_20250609/taxonomy/ \
              --output_file Kraken2_gtdb_20250609_taxa.dict

python get_taxonomy_dict.py \
              --tax_folder /bigpool/shared/kraken_databases/kraken2_microeuk_RefSeqV233/taxonomy/ \
              --output_file Kraken2_RefSeqV233_taxa.dict
```

Next, we will use these and our Kraken outraw files create a file that contains all of the taxonomic annotations that we have obtained for each read within each sample:
```bash
parallel -j 12 'python merge_kraken.py \
                       --reads kneaddata_out/{/.}_R1.fastq \
                       --paired \
                       --read_format fastq \
                       --kraken_results RefSeqV220 kraken2_outraw_RefSeqV220/{/} Kraken2_RefSeqV220_taxa.dict True \
                       --kraken_results GTDB_r226 kraken2_outraw_GTDBr226/{/} Kraken2_gtdb_20250609_taxa.dict False \
                       --kraken_results GTDB_r226_GeCoCheck kraken2_outraw_GTDBr226_GeCoCheck/{/} Kraken2_gtdb_20250609_taxa.dict False \
                       --kraken_results MicroEukV233 kraken2_outraw_MicroEukV233/{/} Kraken2_RefSeqV233_taxa.dict True \
                       --kraken_results MicroEukV233_GeCoCheck kraken2_outraw_MicroEukV233_GeCoCheck/{/} Kraken2_RefSeqV233_taxa.dict True \
                       --output merged_taxonomy_output/{/.}.txt' ::: kraken2_outraw_RefSeqV214/*.kraken
```
You will note here that for each of the Kraken databases we have used, we give a database name, the path to the output file, the taxonomy dictionary, and a True/False line. This True/False is whether the taxonomy ID's correspond to NCBI taxonomy ID's - so this is True for the NCBI databases and False for GTDB. This means that the taxonomy ID's will be removed from the GTDB output as they are not meaningful. We have also given the GeCoCheck output as separate lines, as we may want to be able to compare the output across these databases, but you don't have to do this if you know that you won't want one. 

Now, we will get the taxonomy that we want to use for each read. In our case, we want to:
- use RefSeq V220 to determine which domain each read belongs to
- use GTDB + GeCoCheck classifications for bacteria and archaeal reads (NCBI taxonomy ID's 2 and 2157, respectively)
- use MicroEuk V233 + GeCoCheck classifications for all non-metazoan eukaryotes (NCBI taxonomy ID 2759 for eukaryotes and then we exclude 33208, metazoans)
- use RefSeq V220 for viral reads (NCBI taxonomy ID 10238)
- reads not classified with RefSeq V220 will use GTDB + GeCoCheck classifications (if there are any)

Note that we could also choose to use RefSeq V220 for other Eukaryotic reads, but as we didn't run them through GeCoCheck and in most cases they aren't of interest to us, we haven't.

And run this:
```bash
mkdir final_taxonomy
python get_taxonomic_annotation.py \
                --filter_db RefSeqV220 \
                --unclassified GTDB_r226_GeCoCheck \
                --tax_db GTDB_r226_GeCoCheck Bacteria 2 \
                --tax_db GTDB_r226_GeCoCheck Archaea 2157 \
                --tax_db MicroEukV233_GeCoCheck Non-metazoan_Eukaryotes 2759 33208 \
                --tax_db RefSeqV220 Viruses 10238 \
                --merged_file merged_taxonomy_output/156HA1.txt \
                --output final_taxonomy/156HA1.txt
```

Now the final step is to combine these files for all samples:
```bash
python collate_taxonomic_annotation.py \
                --folder final_taxonomy \
                --output collated_final_taxonomy.csv
```

> <i class="fa-solid fa-circle-exclamation"></i> Note that if you have run this workflow with the paired option then the numbers in this final table are pairs of reads, so double these for the total number of forward and reverse reads.
{: .alert .alert-primary .p-3}



## Authors

**Authors:** Robyn Wright<br>
**First created:** 2 June 2021<br>
**Last updated:** 3 December 2026<br>
**Based on initial versions by:** André Comeau ([Metagenomics Standard Operating Procedure v3](https://github.com/LangilleLab/microbiome_helper/wiki/Metagenomics-Standard-Operating-Procedure-v3)) and Robyn Wright ([Microbiome Helper 2 Annotation of reads with Kraken2 (and taxonomic profiling with Bracken)](https://github.com/LangilleLab/microbiome_helper/wiki/Microbiome-Helper-2-Annotation-of-reads-with-Kraken2-(and-taxonomic-profiling-with-Bracken))) with Dhwani Desai & Gina Filloramo

<img src="/assets/images/MicrobiomeHelperLogo.png" alt="Microbiome Helper logo" style="width: 50%; height: auto;">
