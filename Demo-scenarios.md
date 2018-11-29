**Demo scenarios**

_Main target:_ Will be added

_Selected data for demo scenarios:_

(i). Project description: Botswana microarray HIV prevalence data 

(ii). Data files should be stored at the users side in the Plink format

(a) Genotype/phenotype files: 

array.original.only.nomale.maf0.05.hwe0.0001.geno0.05.bed(.bim, .fam)

(b) Pre-calculated 4 tests results:

array.only.original.430.covarPC1.allelic.assoc.logistic
array.only.original.430.covarPC1.codominant.assoc.logistic
array.only.original.430.covarPC1.dominant.assoc.logistic
array.only.original.430.covarPC1.recessive.assoc.logistic

**Scenario 1:** Load genotype/phenotype data into GWATCH create chi-square tests results, Manhatten plots, top hits and adjusted p-values

_Stage 1(Load Data)._ User should pass the authorization and load into database 3 files 
array.original.only.nomale.maf0.05.hwe0.0001.geno0.05.bed
array.original.only.nomale.maf0.05.hwe0.0001.geno0.05.bim
array.original.only.nomale.maf0.05.hwe0.0001.geno0.05.fam

Expected time: 

_Stage 2(Creating objects. Can be done in parallel with Stage 1)._
User should select an option calculate tests and create the objects by filling form(s) according to instructions (chi-square test option without choosing subsets will be available). 

Expected time:

_Stage 3(Calculation tests)._
To start calculations user should push the button. Four chi-square multiple tests for codominant, dominant, recessive alternatives and allelic approach will be calculated. The obtained results will be loaded into database and can be displayed on the Highway. 

Expected time: 

_Stage 4(Looking to results, top hits, calculate adjusted p-values)._
User can check all features available in the old version (search, 2D/3D screenshots, polarization, Trax reports). To display these features we select 5-10 SNPs from the top hits table and display regions around the selected SNP’s.  Before looking these regions user should push a button and start calculations of the adjusted. The top hits table should be modified by adjusted P-values available. At the end of demonstration user stops adjusted P-values calculation. After the end of calculations the top hits table should be sorted (may be filtered to regions, for which the adjusted P-values are calculated) in order of decreasing adjusted P-values by user’s request. 

Expected time: 

Total expected time for Scenario 1:

**Scenario 2:** Load genotype/phenotype data and tests results into GWATCH create Manhatten plots, top hits and adjusted p-values

_Stage 1(Load Data). _User should pass the authorization and load into database
 3 files of the original data

array.original.only.nomale.maf0.05.hwe0.0001.geno0.05.bed
array.original.only.nomale.maf0.05.hwe0.0001.geno0.05.bim
array.original.only.nomale.maf0.05.hwe0.0001.geno0.05.fam

and 4 files with GLM tests results

array.only.original.430.covarPC1.allelic.assoc.logistic
array.only.original.430.covarPC1.codominant.assoc.logistic
array.only.original.430.covarPC1.dominant.assoc.logistic
array.only.original.430.covarPC1.recessive.assoc.logistic

Expected time: 

_Stage 2(Creating objects or test names only. Can be done in parallel with Stage 1)._
User should select an option load tests results and create the objects by filling form(s) according to instructions. The last field in the test name is generated automatically (as A,CD,D,R) by checking name of the related file.   

Expected time:

_Stage 4(Looking to results, top hits, calculate adjusted p-values)._
User can check all features available in the old version (search, 2D/3D screenshots, polarization, Trax reports). To display these features we select 5-10 SNPs from the top hits table and display regions around the selected SNP’s.  Before looking these regions user should push a button and start calculations of the adjusted. The top hits table should be modified by adjusted P-values available. At the end of demonstration user stops adjusted P-values calculation. After the end of calculations the top hits table should be sorted (may be filtered to regions, for which the adjusted P-values are calculated) in order of decreasing adjusted P-values by user’s request. 

Expected time: 

Total expected time for Scenario 2: