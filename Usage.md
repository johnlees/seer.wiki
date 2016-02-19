An example wrapper script is given as example_wrapper.py, in the top level directory. Main programs are installed into bin. It is best to run the first two steps (kmer counting, kmds) on all the samples you have, then seer on the subset for which you have a phenotype.

See the test directory for example files.

Count your kmers
--------------
First you'll need to count the kmers which are present in your samples, which is best done from fasta files of assembled reads. If possible, we recommend the use of [distributed string mining](https://github.com/HIITMetagenomics/dsm-framework) (dsm) as this is memory efficient and selects kmer size based on entropy, rather than being a fixed arbitrary word length. If you do not have a cluster suitable for dsm, then you should try the single core version [fsm-lite](https://github.com/nvalimak/fsm-lite).

If this is not possible, use [dsk](http://minia.genouest.org/dsk/) to count your kmers, followed by the combineKmers program we provide:

    dsk -file sample1_contigs.fa -abundance-min 1 -out sample1_dsk
    dsk2ascii -file sample1_dsk.h5 -out sample1_dsk.txt
    ./combineKmers -r 21mer_samples.txt -o all_21mers_new --min_samples 2

The final step is fairly memory intensive. Taking the union of 21mers in 3000 samples took around 25Gb of RAM and about 90 minutes, however this step only needs to be completed once.

If using dsk, we've found using kmers between 21 and 41 seems to work well.

The output of both these methods can be read directly by kmds and seer.

kmds
--------------
Next, filter kmers and create a matrix representing population structure with kmds

    ./kmds -k dsm_input.txt.gz --pheno metadata.pheno --chisq 1 -o filtered

To spread this process out, run the following command on each dsm file

    ./kmds -k dsm_input.txt.gz --pheno metadata.pheno --chisq 1 --no_mds --size 10000

Then use

    ./kmds --pheno metadata.pheno --mds_concat subsampled_matrices.txt -o all_structure --threads 16

seer
--------------
Type ./seer with no options to get brief usage, or for a full option listing

    ./seer -h

Basic usage is as follows

    ./seer -k dsm_input.txt.gz --pheno metadata.pheno > significant_kmers.txt

The .pheno file format is tab separated, two columns with sample name, one with phenotype. Phenotypes of only 0 or 1 will be treated as binary, any other value and the phenotype will be treated as quantitative. Therefore for missing phenotype values the sample should simply be excluded from this file.

To use the kmds output, increase execution speed and give the most complete output

    ./seer -k filtered.gz --pheno metadata.pheno --struct filtered.dsm --no_filtering --threads 4 --print_samples

The same filtering options as in kmds are available, as well a filtering on the adjusted p-value

Output columns are sequence of element, frequency in sample set,
uncorrected p-value, corrected p-value, beta, standard error, comments on regression fit and
optionally samples the sequence element appears in

To use covariates add --covar\_file and --covar\_list. The format of the latter is the columns in the --covar\_file to use, comma separated. They are assumed to be categorical, unless a q is added. The covar_file should be tab separated, with the first column containing sample name. For example, to use columns 2, 3 and 5 where column 2 is quantitative, run

    ./seer -k dsm_input.txt.gz -p metadata.pheno --covar_file covariates.txt --covar_list 2q,3,5

Pipeline summary
--------------
1. Count kmers using one of three programs, the choice of which depends on the size of your dataset and your available resources.
2. Run kmds once, for most datasets with no filtering. This will produce .dsm files which are a subsample of all the kmers.
3. Run kmds once supplying a list of these .dsm files. This will calculate a distance matrix, and project it into three dimensions (or as specified by --pc).
4. Use this projection for running seer, which filters kmers and calculates the association statistics of those passing.