# Interpreting the output

Run the post analysis program filter_seer or use awk

    ./filter_seer -k significant_kmers.txt --pos_beta --maf 0.05 --sort pval > seer.filtered.txt

Run map_back to find the position of significant kmers, in the assemblies they are from

    ./map_back -k seer.filtered.k31.txt -r references.txt --threads 4

Run blat or blast on the significant kmers

    cut -f 1 seer.filtered.k31.txt | awk '{print ">"NR"\n"$1}' > seer.sorted.k31.fa
    blat -noHead -stepSize=2 -minScore=15 reference.fa seer.sorted.k31.fa seer.k31.blat.psl
    blast -task blastn-short -subject reference.fa -query seer.sorted.k31.fa -outfmt 6 seer.k31.blast.txt

Reduce this to the top hits

    ./scripts/blast_top_hits.pl --input seer.k31.blat.psl --mode blat --full_query > top_hits.txt

If you have [bedops](http://bedops.readthedocs.org/en/latest/index.html) and [bedtools](http://bedtools.readthedocs.org/en/latest/) you can annotate the position of these hits, for example

    psl2bed < seer.k31.blat.psl > seer.k31.blat.bed
    gff2bed < reference.gff > reference.bed
    bedtools intersect -a seer.k31.blat.bed -b reference.bed -wb
    bedtools intersect -a reference.bed -b seer.k31.blat.bed -c | sort -n -r -t $'\t' -k11,11
