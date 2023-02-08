Welcome to the long_read_svs wiki!

Here, I'll be describing the long-read SV calling pipeline. It's pretty straightforward with 1 or 2 tricky parts.

First of all, what are SVs? Why should we care?
Answer: Probably go over heritability, genetic architecture of autism. 

Basic facts about SVs...
- deletions, duplications, insertions, inversions, translocations or some combination thereof that are 50bp or longer
- studies have shown that insertions amount to half of SVs found in human genome
- how much do SVs take of human genome? (compared to other variants) 

Secondly, why use long reads? What are long reads? Why not use short reads?
Why long reads?
- need long reads to more accurately detect SVs in our case
- also used for making a new reference genome (T2T)

ONT:

<img width="404" alt="image" src="https://user-images.githubusercontent.com/2726542/217622856-d3e08efb-1f41-4ae3-8065-5f91581aee3e.png">

- uses nanopore that ratchets strand of DNA through
- as DNA goes through, different currents can be measured corresponding to different bases
- long but noisy reads (87 to 98% accuracy)

PacBio:

![image](https://user-images.githubusercontent.com/2726542/217622923-4cf31659-ae07-495e-bfa8-6805356b3c50.png)

- ligates "hairpins" to DNA to make a SMRTbell, which diffuses into a ZMW (zero-mode wave guide)
- polymerase binds to hairpins, and fluroescent nucleotides are introduced into SMRTcell which are incorporated by polymerase and outputs light emission that corresponds to base
- if polymerase lasts long enough, can keep sequencing multiple strands to generate "subreads", which we can then use to create a high-quality consensus sequence (CCS HiFi)



This is a flowchart of the pipeline (implemented in Nextflow):

![image](https://user-images.githubusercontent.com/2726542/217437337-959992a3-8437-402a-8624-5c8e81fd6ef6.png)


Why use Nextflow?

Pros

- Automated
- Portable (others can get your pipeline and run it themselves)
- Reproducible (mostly due to singularity/docker containers, and conda envs to a limited extent)
- Outputs useful logs that tell you about CPU, memory usage, job failures
- Helpful community
- nf-core modules: people write modules for common tools people use (e.g. samtools, minimap2) so that the user doesn’t have to reinvent the wheel

Cons

- Can be hard to use at first, clunky (e.g. making configuration file)
- Written in groovy (superset of Java language), which I doubt many people are familiar with (compared to Snakemake, which is written in Python)
- Might have to do some legwork (initially) to make it portable and reproducible (e.g. might have to make containers yourself, make sure all the tools are integrated into the workflow in a straightforward way)
- For debugging, probably have to learn more Unix (environmental variables in particular, screen sessions)

I'll walk through each step:
1. alignment (using minimap2)
2. phasing/haplotagging (using whatshap)
3. variant calling (using cutesv, pbsv, sniffles, and svim)
4. merging (using Jasmine to merge variants called by each caller in step 3)
5. genotyping (using a custom genotyper)


(1) Alignment

Align raw reads to a reference genome (GRCh38) using Minimap2. Minimap2 uses a seed-chain-align approach. Basically, uses a heuristic to find local alignments with small exact "seeds", and then extend and combine them.

<img width="629" alt="image" src="https://user-images.githubusercontent.com/2726542/217622520-692d69a1-56f9-460b-aac4-e4f352408e03.png">


(2) Phasing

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


(3) Variant calling

The basic idea for variant calling is to look at high-quality aligned reads that align imperfectly to the reference genome (GRCh38 in our case), i.e. there is evidence of variation. Each aligned read has a CIGAR string ("compact idiosyncratic gapped alignment report") that tells you how many bases match the reference, how many bases are inserted, how many are deleted, and how many mismatches there are with respect to the reference genome.

Also, different parts of an individual read can align to different parts of the reference genome (e.g. different parts of a read align to regions in different chromosomes, or to different parts of a genome due to a deletion). In this case of a "split read", one part of the aligned read would be marked as the "primary" alignment, and the other parts would be marked as "supplementary alignments". Each "primary" alignment will contain information about supplementary alignments, each of which also has its own CIGAR string.

The CIGAR strings of the aligned reads are generally what are used for identifying variation in the genome. If several high-quality reads find evidence for variation in the same part of the genome and the evidence is similar enough (e.g. the CIGAR string has insertions at roughly the same location), these reads can be clustered, and if there are enough evidence, then a variant can be called at that location (again, depending on what's in the CIGAR string).

Example of variant calling algorithm (PBSV):

![image](https://user-images.githubusercontent.com/2726542/217623301-0e4f1c10-e83e-46dd-91d7-aae4a69afd59.png)



(4) Merging

We'd like to have a unified set of SV calls across multiple callers and ultimately across individuals. We'd also like to genotype the same SVs across individuals (in the next step). However, the set of SV calls for each individual will almost certainly have differing breakpoints or coordinate representations even though some of them would be the same underlying SV (e.g. a common SV in the population). There are multiple methods for merging SVs, but we use Jasmine for to merge these variants obtained from long-read sequencing.

![image](https://user-images.githubusercontent.com/2726542/217441239-2fcc9d12-eeca-4f92-bcaf-57f834514bba.png)


Next steps...

Use Sniffles2 for joint-genotyping? It's supposed to be much faster.


References:

https://www.biorxiv.org/content/10.1101/2022.04.04.487055v1
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4908360/
https://blogs.iu.edu/ncgas/2021/11/29/introduction-to-ont-nanopore-sequencing/
https://www.sciencedirect.com/science/article/pii/S1672022915001345
https://web.archive.org/web/20230207210115/https://cmdcolin.github.io/posts/2022-02-06-sv-sam
https://web.archive.org/web/20230208221401/https://www.pacb.com/wp-content/uploads/Structural-Variant-Detection-in-SMRT-Link.pdf
https://web.archive.org/web/20230208221515/http://files.pacb.com/Training/IntroductiontoSMRTbellTemplatePreparation/story_content/external_files/Introduction%20to%20SMRTbell%E2%84%A2%20Template%20Preparation.pdf
https://youtu.be/J9TZBUwAEQo
https://gatk.broadinstitute.org/hc/en-us/articles/360035531812-GVCF-Genomic-Variant-Call-Format
https://seqan.readthedocs.io/en/seqan-v1.4.2/Tutorial/SeedAndExtend.html
https://www.biorxiv.org/content/10.1101/2021.05.27.445886v1
https://homolog.us/blogs/bioinfo/2017/10/25/intro-minimizer/
https://blogs.iu.edu/ncgas/2021/09/17/introduction-to-illumina-sequencing/
https://thesequencingcenter.com/knowledge-base/de-novo-assembly/