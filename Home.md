Welcome to the long_read_svs wiki!

Here, I'll be describing the long-read SV calling pipeline. It's pretty straightforward with 1 or 2 tricky parts.

First of all, what are SVs? Why should we care?
Answer: Probably go over heritability, genetic architecture of autism. Basic facts about SVs...

Secondly, why use long reads? What are long reads? Why not use short reads?
Answer: should include diagrams of SVs, reads from ONT vs. reads from PacBio vs. reads from Illumina
Pitfalls from using PacBio reads (coverage, trying to use subreads but noisy)

Third, explain the cohort.
Answer: a few hundred samples


This is a flowchart of the pipeline (implemented in Nextflow):
![image](https://user-images.githubusercontent.com/2726542/217437337-959992a3-8437-402a-8624-5c8e81fd6ef6.png)


Fourth, why use Nextflow?
Answer: easier to deploy, immutable containers

I'll walk through each step:
1. alignment (using minimap2)
2. phasing/haplotagging (using whatshap)
3. variant calling (using cutesv, pbsv, sniffles, and svim)
4. merging (using Jasmine to merge variants called by each caller in step 3)
5. genotyping (using a custom genotyper)


2. Phasing
Whatshap's phasing algorithm uses long reads to phase variants in a VCF (read-based phasing), allowing one to determine which variants reside on the same copy of a chromosome.

Why do we care about phasing?
- imputation of low-frequency variants
- analysis of compound heterozygosity

Whatshap phase is a dynamic programming algorithm that solves the wMEC (weighted Minimum Error Correction) problem of flipping alleles in a (Variant x Read) matrix until the reads can be partitioned into 2 haplotypes. (The wMEC differs from the standard MEC problem by taking Phred quality scores into account.) For dealing with long reads, which can be noisy, whatshap phase re-aligns reads to modified reference sequences that incorporate alternative alleles found in the input VCF (that is to be phased), and the alignment with a higher score has its alleles written into the (Variant x Read) matrix. Whatshap phase also selects informative reads to use when building the allele matrix (so that read coverage doesn't exceed a threshold).

PedMEC is a further modification to the wMEC problem that takes into account pedigree information such that the solution is in accordance with Mendelian inheritance and recombination.

wMEC  problem
![image](https://user-images.githubusercontent.com/2726542/216790447-dff70572-b1ca-4408-9548-a222feefb214.png)

PedMEC problem
![image](https://user-images.githubusercontent.com/2726542/217390833-dcf95b16-5def-4129-9b00-ad6551366a25.png)


Whatshap's haplotag algorithm can then be run to assign each read a haplotype.

4. Merging

We'd like to have a unified set of SV calls across multiple callers and ultimately across individuals. We'd also like to genotype the same SVs across individuals (in the next step). However, the set of SV calls for each individual will almost certainly have differing breakpoints or coordinate representations even though some of them would be the same underlying SV (e.g. a common SV in the population). There are multiple methods for merging SVs, but we use Jasmine for to merge these variants obtained from long-read sequencing.

![image](https://user-images.githubusercontent.com/2726542/217441239-2fcc9d12-eeca-4f92-bcaf-57f834514bba.png)



Problems:


