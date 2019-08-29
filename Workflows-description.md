## Test computation from scratch

### Computation of the multiple tests for the `Module_<Module suffix>`

_Command:_ `bash 1a-ChiSq.sh <Module suffix> <Test prefix>` 

_Prerequisites:_ files `phenotype.csv` and `genotype.txt`

_Output:_ files `val.csv` and `tests.csv`

_Execution sample:_ `bash 1a-ChiSq.sh 100 HIV/1:2/CAT:COV`

### Creation of the database for the `Module_<Module suffix>`

_Command:_ `bash 2a-Load.sh <Module suffix>`

_Prerequisites:_ files `test.csv`, `val.csv`, `row.csv`, `chr.csv`

_Output:_ newly created database `Module_<Module suffix>`. Caution: existing database with the same name will be dropped

_Execution sample:_ `bash 2a-Load.sh 100`

### Creation of the top hits table

_Command:_ `2b-Top-Hits.sh <Module suffix> <Top hits count>`

_Prerequisites:_ see output of `2a-Load.sh`

_Output:_ newly created table `Module_<Module suffix>.report_top_hits` which contains reports for top hits of naive P-values for density, densities, P-values, and QAS'es. Number of entries for each type of report is determined by `<Top hits count>`, which should be set to 5000

_Execution sample:_ `bash 2b-Top-Hits.sh 100 5000`

### Loading of the MAF's and genotypes

_Command:_ `bash 2c-maf.sh <Module suffix> && bash 2d-gen.sh <Module suffix>`

_Prerequisites:_ see output of `2a-Load.sh`

_Output:_ newly created tables `Module_<Module suffix>.maf` and `Module_<Module suffix>.genotypes`

_Execution sample:_ `bash 2c-maf.sh 100 && bash 2d-gen.sh 100`

## Computation of adjusted P-values