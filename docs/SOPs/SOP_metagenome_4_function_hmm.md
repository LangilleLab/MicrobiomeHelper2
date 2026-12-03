---
layout: default
title: "Metagenomic functional annotation of sequences with custom HMM"
subtitle: "SOP: Metagenome 4 - Functional annotation with custom HMM"
show_sidetoc: true
show_toc: true
header_type: base
permalink: /docs/sop-metagenome-4-function-hmm/
---

## Introduction

This workflow is simple in theory, as we are just creating a Hidden Markov Model (HMM) with a known gene of interest and using that to search our sequences (reads, contigs, whatever you would like to search), but there are a few options:
- Validation in representative genomes - we assume that you have some idea of how common you expect this to be in representative genomes, so using it on these first will give an idea of how the HMM with your gene is working (you could also just use whichever genomes you took the genes from to begin with to validate that you get the same ones back)
- Normalisation with Single Copy Core Genes (SCGs) - these are a set of genes that that are known to appear as single copies in most genomes (YchF [COG0012], PheS [COG0016], ArgS [COG0018], SerS [COG0172], CysS [COG0215], LeuS [COG0495], ValS [COG0525], TsaD [COG0533], Ffh [COG0541], and FtsY [COG0552]; as used by [Delmont et al. 2018](https://www.nature.com/articles/s41564-018-0176-9)). If you are looking in reads, in particular, it may be useful to also use these for a rough idea of normalising your gene of interest by the approximate number of genomes in your samples

**Representative genomes**
We have used the GTDB reference database for this, and have taken one genome from each genus at random - hopefully this adequately captures microbial diversity without creating too much of an unweildy database.

We pull out the SCGs from these representative genomes, and you could use similar scripts to also pull out genes of interest - this works best for a function that you are relatively confident in the annotation of. Otherwise, I recommend only using genes with experimentally validated functions.

> <i class="fa-solid fa-bell"></i> If you are using the HMMs for a gene of interest that has already been validated and our SCG HMMs, you can skip straight to step 4.
{: .alert .alert-info .p-3}

## Requirements

We are assuming here that you are already familiar with the command line and can install these packages for yourself. You will need the following conda environments:

* `hmm annotation` - environment containing Biopython, Clustal omega, HMMER, RAxML, EPA-ng, GAPPA, Castor, Pandas, & ete3

See our [server setup tutorial](/docs/tutorials/2026-server-setup/) for more information. 

### Data needed

* Contigs, MAGs/genomes or reads for searching for the gene(s) of interest
* Fasta file containing representative sequences of gene of interest (example file [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/hmm_annotation/alkB_nt.fasta))
* HMMs of single copy genes (these are [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/hmm_annotation/single_copy_genes/))
* Genus representatives to be used as a sanity check (these are [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/hmm_annotation/genus_genomes.tar.gz))

Note that the genus representatives were created by:
* Downloading all GTDB genomes
* Identifying a representative of each genus at random

The single copy genes HMMs were created using these genus representatives by getting sequences matching the SCG names from the NCBI annotations and creating HMMs in the same way as described below for a gene of interest. 

### Scripts needed

* filter_hits.py
* check_alignment.py
* get_known_tips.py
* distance_to_reference.R

These can all be found [here](https://kronos.pharmacology.dal.ca:8080/public_files/MH2/scripts/).

## 1. Creating the Hidden Markov Model with a gene of interest

First activate the environment that we will be using:
```bash
conda activate hmm_annotation
```

Align the sequence file with Clustal Omega:
```bash
clustalo --in=alkB_nt.fasta --out=alkB_nt.sto --force --outfmt=st --wrap=80 --threads 24
```

Convert the alignment to aligned fasta format:
```bash
esl-reformat -o alkB_nt.afa afa alkB_nt.sto
```

Build HMMs with HMMER (hmmbuild):
```bash
hmmbuild --cpu 24 alkB_nt.hmm alkB_nt.sto
```

**Optional** build tree with RAxML:
```bash
mkdir raxml_trees
raxml-ng --all --msa alkB_nt.afa --model GTR+G --prefix raxml_trees/alkB_nt --seed 12345 --threads 24 --bs-trees autoMRE
```
Note that this step is only necessary if you would like to be able to use the phylogenetic tree for validation in some of the later steps.

## 2. Validate HMM with gene of interest and SCG HMMs

In this next step, we will validate our HMM with a gene of interest and the SCG HMMs. While here you could use all of the genus genomes if you like, I would recommend using a few genomes where you are expecting to find your gene of interest (maybe some of the genomes that you took the sequences used to construct the HMM from) and a few where you would not expect to find it. 

I will assume that you'll put some selected genomes in a folder called `select_genomes`.

## 2.1. Search SCGs in genomes

Search in genomes using HMMER:
```bash
mkdir hmmsearch_SCG_select_genomes
parallel -j 4 --eta 'hmmsearch --cpu 12 --tblout hmmsearch_SCG_select_genomes/{1/.}-{2/.}.out {1} {2}' ::: single_copy_genes/*.hmm ::: 
select_genomes/*
```

Filter hits e-value <10<sup>-25</sup> from output:
```bash
mkdir SCG_hits_select_genomes
parallel -j 12 --eta 'python /home/shared/MH2/scripts/filter_hits.py -hf hmmsearch_SCG_select_genomes/{1/.}-{2/.}.out -g {1/.} -sn {2/.} -o SCG_hits_select_genomes/{1/.}-{2/.}.hits' ::: single_copy_genes/*.hmm ::: select_genomes/*
```

Make count table:
```bash
cat SCG_hits_select_genomes/* > SCG_hits_select_genomes.hits
```
And check whether this is the expected number of hits per genome (i.e. we're expecting a median of 1 hit per genome)

Note that some of these always seem to give more hits... we took these genes from those used by Delmont et al., as mentioned above, but this is what you can expect in our experience:
| Gene    | Median copies      |
|---------|-----------|
| ArgS   | 1  |
| CysS     | 1 |
| Ffh | 2 |
| FtsY | 2 |
| LeuS | 1 |
| PheS | 1 |
| SerS | 1 |
| TsaD | 1 |
| ValS | 3 |
| YchF | 1 |

## 2.2. Search gene of interest in genomes

Search in genomes using HMMER:
```bash
mkdir hmmsearch_select_genomes
parallel -j 4 --eta 'hmmsearch --cpu 12 --tblout hmmsearch_select_genomes/{1.}-{2/.}.out {1} {2}' ::: alkB_nt.hmm ::: select_genomes/*
```

Filter hits e-value <10<sup>-25</sup> from output:
```bash
mkdir hmm_hits_select_genomes
parallel -j 12 --eta 'python /home/shared/MH2/scripts/filter_hits.py -hf hmmsearch_select_genomes/{1/.}-{2/.}.out -g {1/.} -sn {2/.} -o hmm_hits_select_genomes/{1/.}-{2/.}.hits -f --in_fasta {2} --out_fasta hmm_hits_select_genomes/{1/.}-{2/.}.fasta' ::: alkB_nt.hmm ::: select_genomes/*```
```

Combine counts:
```bash
cat hmm_hits_select_genomes/*hits > alkB_hits_select_genomes.hits
```

Combine sequences:
```bash
cat hmm_hits_select_genomes/*fasta > alkB_hits_select_genomes.fasta
```

## 2.3. Verify that hits to gene of interest are valid

Align hit sequences against reference sequences:
```bash
clustalo --in=alkB_hits_select_genomes.fasta --out=alkB_hits_select_genomes.afa --force --outfmt=a2m --threads 24 --profile1 alkB_nt.afa 
```

And filter aligned output file to include only hits (not reference sequences):
```{bash, eval=FALSE}
python get_hit_aligned_only.py -i alkB_hits_select_genomes.afa -r alkB_nt.afa -o alkB_hits_select_genomes_only.afa
```

Discard hit sequences that don't align well with reference:
```bash

```

**Optional** insert hit sequences into reference tree with EPA-NG:
```bash

```

**Optional** get distances to the nearest reference tips in tree using castor:
```bash

```

**Optional** visualise tree:
```bash

```

## 3. Use validated HMMs to search reads/contigs/genomes of interest

If you are using contigs/genomes (or long reads) then you will need to run Prodigal for gene calling first:
```bash
cd ..
mkdir mags_prodigal
mkdir contigs_prodigal

parallel -j 24 --eta 'prodigal -i {} -o mags_prodigal/{/.}.genes -d mags_prodigal/{/}' ::: MAG_fasta_nr/*
prodigal -i contigs/SW_contigs_not_in_MAGs.fasta -d contigs_prodigal/SW_contigs_not_in_MAGs.genes -d contigs_prodigal/SW_contigs_not_in_MAGs.fasta -p meta
prodigal -i contigs/WWTP_contigs_not_in_MAGs.fasta -d contigs_prodigal/WWTP_contigs_not_in_MAGs.genes -d contigs_prodigal/WWTP_contigs_not_in_MAGs.fasta -p meta
```

I have been running this on MAGs, contigs, and reads, so will show this for all of these below. 

### 4.1. Run hmmsearch with SCGs

Run this in contigs first:
```bash
mkdir hmmsearch_contigs
parallel -j 2 --eta 'hmmsearch --cpu 24 --tblout hmmsearch_contigs/{1/.}-{2/.}.out {1} {2}' ::: single_copy_genes/*.hmm ::: contigs_prodigal/*.fasta
```

Next run this in MAGs:
```bash
mkdir hmmsearch_mags
parallel -j 4 --eta 'hmmsearch --cpu 12 --tblout hmmsearch_mags/{1/.}-{2/.}.out {1} {2}' ::: single_copy_genes/*.hmm ::: mags_prodigal/*.fa
```

And now run this in reads:
```bash
mkdir hmmsearch_reads
parallel -j 4 --eta 'hmmsearch --cpu 12 --tblout hmmsearch_reads/{1/.}-{2/.}.out {1} {2}' ::: single_copy_genes/*.hmm ::: cat_reads/*.fasta
```

### 4.2. Filter SCG hits e-value <10<sup>-25</sup> from output

### 4.3. Run hmmsearch with gene of interest

### 4.4. Filter gene of interest hits e-value <10<sup>-25</sup> from output

### 4.5. Align hit sequences against reference sequences

### 4.6. Discard hit sequences that don't align well with reference

### 4.7. Insert hit sequences into reference tree with EPA-NG

### 4.8. Get distances to the nearest reference tips in tree using castor

## 5. Normalise hits to gene of interest by SCG hits


## Authors

**Authors:** Robyn Wright<br>
**First created:** 18 December 2024<br>
**Last updated:** 16 October 2026<br>
**Based on initial versions by:** Robyn Wright ([Microbiome Helper 2 Functional annotation of metagenomic reads with HMMs](https://github.com/LangilleLab/microbiome_helper/wiki/Microbiome-Helper-2-Functional-annotation-of-metagenomic-reads-with-HMMs))

<img src="/assets/images/MicrobiomeHelperLogo.png" alt="Microbiome Helper logo" style="width: 50%; height: auto;">
