# Ancestry clustering
This tutorial will show you how to do ancestry clustering using GTM (our uGTM implementation) or t-SNE (sklearn implementation).

## First step: download files
You can download files for ancestry classification using 1000 genomes Phase 3 data from here, which are already formatted for this software.

These files were constructed using plink by first applying filters (--hwe2 0.001 --geno 0.02) on each chromosome, then applying two times pruning (--indep-pairwise 1000 10 0.02 --maf 0.05) to obtain SNPs in linkage equilibrium and reduce the data dimensionality. 

For transparency, here is how the files were generated:

* Apply Hardy-Weinberg and genotyping rate filters:
`$plinkpath --snps-only --hwe2 0.001 --geno 0.02 --bfile 1000G_${chr} --out 1000G_${chr}_found --make-bed`

* Prune and exclude chromosome 6 MHC and chromosome 8 inversion SNPs:
`if [[ ${chr} == 8 ]]; then`
`$plinkpath --exclude $exclude8 --bfile 1000G_${chr}_found --indep-pairwise 1000 10 0.02 --maf 0.05 --out 1000G_${chr}_prune --make-bed;`
`elif [[ ${chr} == 6 ]]; then`
`$plinkpath --exclude $exclude6 --bfile 1000G_${chr}_found --indep-pairwise 1000 10 0.02 --maf 0.05 --out 1000G_${chr}_prune --make-bed;`
`else`
`$plinkpath --bfile 1000G_${chr}_found --indep-pairwise 1000 10 0.02 --maf 0.05 --out 1000G_${chr}_prune --make-bed;`
`fi`
* Extract previously obtained SNPs
`$plinkpath --bfile 1000G_${chr}_found --extract 1000G_${chr}_prune.prune.in --out 1000G_${chr}_prune  --make-bed`

* Prune a second time to reduce dimension even more (to 39182 SNPs, which is reasonable to handle):
`$plinkpath --bfile 1000G_${chr}_found --indep-pairwise 1000 10 0.02 --out 1000G_${chr}_prune2`
`#extract (removesnps = problematic SNPs to exclude)`
`$plinkpath --bfile 1000G_${chr} --extract 1000G_${chr}_prune2.prune.in --exclude $removesnps --out 1000G_${chr}_prune2  --make-bed`

* Finally, files are merged --recodeA generates an additive component file (.raw) where alleles are coded as (0/1/2):
`plink --merge-list tomerge --recodeA --out recoded_1000G`







