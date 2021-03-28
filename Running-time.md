Source: https://github.com/Lineage-Reconstruction-DREAM-Challenge/C2_C3_training_data_performance

### Benchmarking running time 
Each method will be tested on one randomly generated dataset of [1,000 cells with 200 targets](https://s3.msi.umn.edu/gongx030/rlib/C2_C3_training_data_performance/C2_test.tsv), and one dataset of [2,500 cells with 1,000 targets](https://s3.msi.umn.edu/gongx030/rlib/C2_C3_training_data_performance/C3_test.tsv). 

Here are a list of jupyter notebooks for the benchmark:
* Cassiopeia-Greedy: [Cassiopeia_C2.ipynb](Cassiopeia_C2.ipynb), [Cassiopeia_C3.ipynb](Cassiopeia_C3.ipynb)
* DCLEAR(WHD): [DCLEAR_WHD_C2.ipynb](DCLEAR_WHD_C2.ipynb), [DCLEAR_KRD_C3.ipynb](DCLEAR_WHD_C3.ipynb)
* DCLEAR(KRD): [DCLEAR_KRD_C2.ipynb](DCLEAR_KRD_C2.ipynb), [DCLEAR_KRD_C3.ipynb](DCLEAR_WHD_C3.ipynb)
* Liu's method: [Liu_C2.ipynb](Liu_C2.ipynb), [Liu_C3.ipynb](Liu_C3.ipynb)
* Guan's method: [Guan_C2.ipynb](Guan_C2.ipynb), [Guan_C3.ipynb](Guan_C3.ipynb)
* FastTree2: [FT2_C2.ipynb](FT2_C2.ipynb), [FT2_C3.ipynb](FT2_C3.ipynb)

Each notebook was run on a standard Google Colab node with two 2.2G Hz Xeon CPUs. 
