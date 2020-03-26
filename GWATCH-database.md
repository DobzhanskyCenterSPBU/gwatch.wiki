### Table 'genes':

<p align="center"> 
  <img src="https://github.com/DobzhanskyCenterSPBU/gwatch/blob/master/wiki/diagrams/Genes%20tables%20Diagram.png">
</p>

- `build` -  int(8), Genome build
- `chr` -  int(8), chromosome index
- `posstart` -  int(11), start gene position
- `posend` -  int(11), end gene position 
- `strand` -   int(11), DNA direction
- `gene` - varchar(255) ,gene name

### Table 'path_calccsv':

- module 			- dataset number
- col 			- entry id
- testnames 		- comma separated tests names from long format file 
- filenames 		- long format filename 
- done 			- test complete flag ( 1 - completed )


### Table 'path_calcplink':

- module 			- dataset number
- col 			- entry id
- prefix 			- .bed, .bim, .fam common prexix filename
- typeoftest 		- type of test (CAT, LM, NA)
- typeofdata 		- type of data (categorical, numeric, ordinal)
- testnames 		- comma separeted tests names from long format or from form
- filenames 		- comma separeted file names ( long format or short format )
- done 			- test complete flag ( 1 - completed )


### Table 'path_calcvcf':

- module 			- dataset number
- col 			- entry id
- prefix 			- .vcf & .txt common prefix filename
- typeoftest 		- type of test (CAT, LM, NA)
- typeofdata 		- type of data (categorical, numeric, ordinal)
- testnames 		- comma separated tests names from long format or short format
- filenames 		- comma separated file names ( long format or short format )
- done 			- test complete flag ( 1 - completed )


### Table 'path_rawplink':

- module 			- dataset number
- col 			- entry id
- projectname 	- part of testname on highway ( 5 letters max )	
- prefix 			- .bed, .bim, .fam common prexix filename
- typeoftest 		- type of test (CAT, LM, NA)
- phenotypename 	- part of testname on hihgway ( 5 letters max )	
- typeofdata 		- type of data (numeric, ordinal, )
- phenotypefile 	- phenotype file name
- phenotypefield 	- field in phenotype file
- population 		- part of testname on hihgway ( 5 letters max )	
- subpopulation 	- part of testname on hihgway ( 5 letters max )	
- covariate 		- part of testname on hihgway ( 5 letters max )	
- covariatefile 	- covariate file name
- covariatefields - field in covariate file	
- formula 		- json encoded formula
- done 			- test complete flag ( 1 - completed )


### Table 'path_rawvcf':

- module 			- dataset number
- col 			- entry id
- projectname 	- part of testname on hihgway ( 5 letters max )	
- prefix 			- .vcf & .txt common prexix filename
- typeoftest 		- type of test (CAT, LM, NA)
- phenotypename 	- part of testname on hihgway ( 5 letters max )	
- typeofdata 		- type of data (categorical, numeric, ordinal)
- phenotypefile 	- phenotype file name
- phenotypefield 	- field in phenotype file
- population 		- part of testname on hihgway ( 5 letters max )	
- subpopulation 	- part of testname on hihgway ( 5 letters max )	
- covariate 		- part of testname on hihgway ( 5 letters max )	
- covariatefile 	- covariate file name
- covariatefields - field in covariate file	
- formula 		- json encoded formula
- done 			- test complete flag ( 1 - completed )