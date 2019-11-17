Following combinations of flows are available:
* _[1] Test computation from scratch_ – after successful execution of this flow user should be able to perform the following sub-tasks:
  * _[1A] Computation of adjusted P-values_ – should be triggered on the user request (in future user should be able to select top hits for which adjusted P-values will be computed)
  * _[1.3] Creation of the top hits table_ – reevaluation of top hits with different count of entries supplied by user and triggered on the user request
* _[2] Creation of the database based on the precomputed P-values_ – after successful execution of this flow user should be able to perform the following sub-tasks:
  * _[2.2] Creation of the top hits table_ – reevaluation of top hits with different count of entries supplied by user and triggered on the user request

## [1] Test computation from scratch
![](https://github.com/DobzhanskyCenterSPBU/gwatch/blob/master/wiki/diagrams/Flow1Process.png)

### [1.1]  Computation of the multiple tests for the `Module_<Module suffix>`

Regarding to the structure of the initial data user may proceed with the following alternatives:

#### [1.1A] Combined Chi-Square/Fisher test:

_Command:_ `bash 1a-ChiSq.sh <Module suffix> <Test prefix>` 

_Prerequisites:_ files `phenotype.csv` and `genotype.txt`

_Output:_ files `val.csv` and `tests.csv`

_Execution sample:_ `bash 1a-ChiSq.sh 100 HIV/1:2/CAT:COV`

#### [1.1B] Classical linear regression test:

_Command:_ `bash 1b-lm.sh <Module suffix> <Test prefix>` 

_Prerequisites:_ file `<file with covariates>.csv`, where `<file with covariates>` specified via the corresponding MySQL table, and file `genotype.txt`

_Output:_ files `val.csv` and `tests.csv`

_Execution sample:_ `bash 1b-lm.sh 100 HIV/1:2/LM:COV`

### [1.2] Creation of the database for the `Module_<Module suffix>`

_Command:_ `bash 2a-Load.sh <Module suffix>`

_Prerequisites:_ files `test.csv`, `val.csv`, `row.csv`, `chr.csv`

_Output:_ newly created database `Module_<Module suffix>`. Caution: existing database with the same name will be dropped

_Execution sample:_ `bash 2a-Load.sh 100`

### [1.3] Creation of the top hits table

_Command:_ `2b-Top-Hits.sh <Module suffix> <Top hits count>`

_Prerequisites:_ see output of [1.2] `2a-Load.sh`

_Output:_ newly created table `Module_<Module suffix>.report_top_hits` which contains reports for top hits of naive P-values for density, densities, P-values, and QAS'es. Number of entries for each type of report is determined by `<Top hits count>`, which should be set to 5000

_Execution sample:_ `bash 2b-Top-Hits.sh 100 5000`

### [1.4] Loading of the MAF's and genotypes

_Command:_ `bash 2c-maf.sh <Module suffix> && bash 2d-gen.sh <Module suffix>`

_Prerequisites:_ see output of [1.2] `2a-Load.sh`

_Output:_ newly created tables `Module_<Module suffix>.maf` and `Module_<Module suffix>.genotypes`

_Execution sample:_ `bash 2c-maf.sh 100 && bash 2d-gen.sh 100`

## [1A] Computation of adjusted P-values

_Command:_ `bash 4a-Preparation.sh <Module suffix> && bash 4b-Split.sh <Module suffix> && bash 4c-Adj-P.sh <Module suffix> && bash 4d-Load.sh <Module suffix>`

_Prerequisites:_ files `phenotype.csv` and `genotype.txt`, table `Module_<Module suffix>.report_top_hits` (see [1.3])

_Output:_ newly inserted values `adj_p` into table `Module_<Module suffix>.report_top_hits`

_Execution sample:_ `bash 4a-Preparation.sh 100 && bash 4b-Split.sh 100 && bash 4c-Adj-P.sh 100 && bash 4d-Load.sh 100`

## [2] Creation of the database based on the precomputed P-values

### [2.1] Creation of the database for the `Module_<Module suffix>`

_Command:_ `bash 2a-Load.sh <Module suffix>`

_Prerequisites:_ files `test.csv`, `val.csv`, `row.csv`, `chr.csv`

_Output:_ newly created database `Module_<Module suffix>`. Caution: existing database with the same name will be dropped

_Execution sample:_ `bash 2a-Load.sh 100`

### [2.2] Creation of the top hits table

_Command:_ `2b-Top-Hits.sh <Module suffix> <Top hits count>`

_Prerequisites:_ see output of [2.1] `2a-Load.sh`

_Output:_ newly created table `Module_<Module suffix>.report_top_hits` which contains reports for top hits of naive P-values for density, densities, P-values, and QAS'es. Number of entries for each type of report is determined by `<Top hits count>`, which should be set to 5000

_Execution sample:_ `bash 2b-Top-Hits.sh 100 5000`

### [2.3] Loading of the MAF's

_Command:_ `bash 2c-maf.sh <Module suffix>`

_Prerequisites:_ see output of [2.1] `2a-Load.sh` 

_Output:_ newly created tables `Module_<Module suffix>.maf`

_Execution sample:_ `bash 2c-maf.sh 100`

