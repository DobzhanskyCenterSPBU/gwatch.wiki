GWATCH accepts genotype data from user in the variant call format (vcf); clinical data (phenotype) and pre-calculated tests results in the comma separated files (csv) delimited by comma and the decimal separator “.”. Quotation for string variables in all the csv-files is not important. 

### **_Genotype data:_** vcf-format (v4.0, 4.2, 4.3)

###  _Clinical data (phenotype, covariates):_ a comma separated text file with the extension ‘csv’, delimited by comma with decimal separator “.” for numeric values 

_Requirements:_

(i). The first line contains the variable names (column’s titles). 

(ii). The first column must be sample id (PID); any PID value must be unique; the set of PIDs must be one to one with the set of PIDs in the genotype data (vcf-file).

(iii). The order of id’s may be different of one used in the genotype data file. 

(iv). All the columns must have the same length; each line must have exactly the same number of delimiters as the first one.

### _Pre-calculated tests results:_ a comma separated text file with the extension ‘csv’ in a short or in a full form 

_Requirements for the short form:_

(i). Each file contains results of GWAS for a single multiple test  

(ii). The test name can be coded in the name of the csv-file, or alternatively it can be given in a separate file (see later). In the first case if one use GWATCH test code format (see Test code format) the name without extension should contains 4 fields separated by “_”. 

```Example: “HIV:INC_BOT-F_CAT_CD.csv” file name will be transformed to the “HIV:INC/BOT-F/CAT/CD” test name.``` 

(iii). Each file has a header and contains two columns “PV” (for the p-value) and “QAS” (for the test statistic)

(iv). The order of rows must be exactly the same as the order of genetic markers in the genotype csv-file. Warning: correct order of rows in the csv-file of tests results in a short form is the responsibility of user.

(v). Any values, which cannot be recognized as numeric (including the case of using incorrect decimal separator) will be considered missed

_Requirements for the full form:_

(i). Any file can contain results of a single test, a group of tests or all tests; one or more files are acceptable. 

(ii). The required fields are “CHR”(for the chromosome number/name, character),”SNP” (for the SNP id, character), “POS” (for the position on chromosome, integer), “A1” (for the minor/alternative allele, character), TEST (for the test name or test id, character), “PV” (for the p-value), “QAS” (for a test statistic); other fields will not be read.

(iii). The first line of the csv-file is the header of the form: “CHR”, “SNP”, “POS”, “A1”, “TEST”, “PV”, “QAS” (order is important)

(iv). Any values in the “PV” and “QAS” fields, which cannot be recognized as numeric (including the case of using incorrect decimal separator) will be considered missed.

(v). The set of (“CHR”,”SNP”,”POS”) in the input csv-file(s) of pre-calculated tests result in a full form must be one to one corresponded with the same characteristics in the genotype data vcf-file; for any fixed genetic marked in the case of missed records for some tests the correspondent PV and QAS values are assumed to be missed.

### _Tests characteristics:_ Additional features of tests (if required) can be loaded in a csv-file delimited by comma with the decimal separator “.”. Only one file of such type can be added

_Requirements:_

(i). The first line of the file is a header with the required fields “TEST” (character) and “NAME” (character, preferably in the “Test code format” form)

(ii). The available fields are “Description” (for the full name of the test, including the aim of testing, population etc.); “StatTest” (for a type of statistical test); “Model” (for statistical data type and model); “QAS name” (for QAS abbreviation); “QAS full name” (for QAS full name). 

(iii). The field “TEST” are corresponding to the same name field in the pre-calculated tests results file in the full form; in a presence of the test characteristics file the set of values in the “TEST” field of the test characteristics file must be one to one correspondent the set of available values of the “TEST” field in the file of pre-calculated tests results in the full form. 

(iv). Using comma within any field is not allowed.