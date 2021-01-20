How to obtain authentication token from Cosmic:

1. CosmicDB download link: https://cancer.sanger.ac.uk/cosmic/download

2. **Log in** 

3. Download Filtered File - write name of ANY gene  

4. Find URL for downloaded file (Firefox - open Downloads bar, right click on file -> **Copy Download Link**)

5. Copy only last number:

https://cancer.sanger.ac.uk/cosmic-download/download/index?table=V92_38_COMPLETEGENEEXPRESSION&genename=BRAF&**token=41289101233654413656054517607566104**

6. Replace TOKEN_NUMBER with this new number in **get_gene_expression_parallel.py**