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

Fourth, why use Nextflow?
Answer: easier to deploy, immutable containers

I'll walk through each step:
1. alignment (using minimap2)
2. phasing/haplotagging (using whatshap)
3. variant calling (using cutesv, pbsv, sniffles, and svim)
4. merging (using Jasmine to merge variants called by each caller in step 3)
5. genotyping (using a custom genotyper)


Phasing
Whatshap's phasing algorithm uses long reads to phase variants in a VCF (read-based phasing), allowing one to determine which variants reside on the same copy of a chromosome.

Why do we care about phasing?
- imputation of low-frequency variants
- analysis of compound heterozygosity
- validation of de novo variants possibly (on PacBio HiFi data)

Whatshap's haplotag algorithm can then be run to assign each read a haplotype. 
![image](https://user-images.githubusercontent.com/2726542/216790447-dff70572-b1ca-4408-9548-a222feefb214.png)



Problems:


