* requirements: Python 2.7, mpi4py
* setup COSMICDB_USER and COSMICDB_PASS environment variables
* download token has to be manually obtained from https://cancer.sanger.ac.uk/cosmic/download/
* default WORKING_DIR is ./genes/expressions/

Usage:

`export COSMICDB_USER=<Cosmic username/email>`

`export COSMICDB_PASS=<Cosmic password>`

`python get_gene_expression_parallel.py -g <gene name> -t <tissue name> -n <number of cores>`

`mpiexec -n <number of cores> python calculate_gene_expression.py -g <gene name> -t <tissue name>`

After execution of script get_gene_expression_parallel.py files generated in ./genes/expressions/ are **not** removed. 

Getting gene expressions from CSV list of UniprotIDs:
`python get_gene_expression_parallel.py -g <path-to-CSV-list> -t <tissue name> -n <number of cores>`