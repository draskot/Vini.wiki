* requirements: Python 2.7, mpi4py
* setup COSMICDB_USER and COSMICDB_PASS environment variables
* download token has to be manually obtained from https://cancer.sanger.ac.uk/cosmic/download/
* default WORKING_DIR is ./genes/expressions/

Usage:

`export COSMICDB_USER=<Cosmic username/email>`

`export COSMICDB_PASS=<Cosmic password>`

`python get_gene_expression_parallel.py -g <gene Uniprot ID or file path> -t <tissue name> -n <number of cores>`

`mpiexec -n <number of cores> python calculate_gene_expression.py -g <gene name> -t <tissue name> -o <path-to-output-file>`

After execution of script get_gene_expression_parallel.py files generated in ./genes/expressions/ are **not** removed. 

Getting gene expressions from CSV list of UniprotIDs:

`python get_gene_expression_parallel.py -g <path-to-CSV-list> -t <tissue name> -n <number of cores>`

Batch download of gene expressions from CosmicDB:

`python get_gene_expression_parallel.py -g ./genes/uniprot_entries_small.txt -t breast -n 12`

Batch calculation of Z-scores for list of genes:

`python calculate_multiple_gene_expressions.py -g ./genes/uniprot_entries_small.txt -t breast -o ./genes/expression_scores.csv -n 12`