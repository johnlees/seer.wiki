# Using mash rather than kmds

In some cases kmds may be difficult to run/install. If you are in this situation I'd recommend using [mash](http://mash.readthedocs.io/) to generate the distance matrix -- this is fast and efficient, and can be fed directly into the R_mds.pl script.

The following code will do this

    mash sketch -o reference <assemblies.fa>
    mash dist reference.msh reference.msh > mash_distances.txt
    perl scripts/mash2matrix.pl mash_distances.txt > all_distances.csv
    perl scripts/R_mds.pl -d all_distances.csv -p phenotypes.txt -o projection

**NB** to maintain order between the mash distance matrix and the .pheno file, generate the <assemblies.fa> list with

    cut -f 1 metadata.pheno | tr '\n' ' '
