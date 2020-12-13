* requirements: Python 2.7, mpi4py
* setup COSMICDB_USER and COSMICDB_PASS environment variables
* download token has to be manually obtained from https://cancer.sanger.ac.uk/cosmic/download/
* default WORKING_DIR is ./genes/expressions/

Usage:

`export COSMICDB_USER=<Cosmic username/email>`

`export COSMICDB_PASS=<Cosmic password>`

Get expression data for single gene from CosmicDB:

`python get_gene_expression_parallel.py -g <gene Uniprot ID or file path> -t <tissue name> -n <number of cores>`

Calculate average expression for single gene:

`mpiexec -n <number of cores> python calculate_gene_expression.py -g <gene name> -t <tissue name> -o <path-to-output-file>`

After execution of script get_gene_expression_parallel.py files generated in ./genes/expressions/ are **not** removed. 

Batch download of expression data from a list in file:

`python get_gene_expression_parallel.py -g <path-to--gene-list-file> -t <tissue name> -n <number of cores>`

Example of batch download from CosmicDB:

`python get_gene_expression_parallel.py -g ./genes/uniprot_entries_small.txt -t breast -n 12`

Batch calculation of Z-scores for list of genes:

`python batch_calculate_gene_expressions.py -g ./genes/uniprot_entries_small.txt -t breast -o ./genes/expression_scores.csv -n 12`