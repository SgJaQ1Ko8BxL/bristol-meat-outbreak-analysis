# Bristol Meat Mystery - rpoB Analysis

Code and figures for analysing the 100 bacterial rpoB sequences across outlets 01 to 08.

## Files
* `analysis.py` - main script for distance matrix, PCoA, k-means clustering, and protein translation
* `representative_proteins.fasta` - translated amino acid sequences for the 5 group medoids
* `fig1_pcoa_outlet.png` - PCoA plot by outlet
* `fig2_pcoa_group.png` - PCoA plot by cluster (k=5)
* `fig3_rooted_tree.png` - phylogenetic tree rooted on E. coli (NP_418414.1)

## Running the code
Put the 100 `.fasta` files in a folder and run:

pip install numpy scipy scikit-learn matplotlib
python analysis.py

For taxonomy and the tree, the translated medoids were run through NCBI BLASTP (refseq_protein), aligned in EMBL-EBI MUSCLE with reference hits and E. coli NP_418414.1, and rooted in iTOL.
