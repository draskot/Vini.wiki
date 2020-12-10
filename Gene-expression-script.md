* requirements: Python 2.7, mpi4py
* setup COSMICDB_USER and COSMICDB_PASS environment variables
* download token has to be manually obtained from https://cancer.sanger.ac.uk/cosmic/download/
* default WORKING_DIR is ./genes/expressions/

Usage:

`export COSMICDB_USER=<Cosmic username/email>`

`export COSMICDB_PASS=<Cosmic password>`

`python get_gene_expressions_parallel.py -g <gene name> -t <tissue name> -n <number of cores>`

`mpiexec -n <number of cores> python calculate_gene_expressions.py -g <gene name> -t <tissue name>`