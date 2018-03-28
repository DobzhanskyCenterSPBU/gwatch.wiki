Any test in GWATCH has its own ID, which allows to identify the test in a model and collect main features of the test. Code for the test in GWATCH has the following 4-fields structure:
**PROJECT-PHEN/POP-SUB/TEST-COV/GENMOD**

Fields 1-3 allow two parts and the last field has only one part. The last parts of the the fields 2-3 are optional, other 
We call a field or its part is "free" if it should be defined by user and is "fixed" if it should be selected from list. In the last case a value must be selected from list. 

Description of the code fields:
1st field – PROJECT-PHEN – contains information on the project ID and the target of genome wide association study (GWAS), determined by phenotype. The field consists of two parts: i) the free required part "PROJECT" is the project ID, which should be determined by user, ii) the free required part "PHEN" should commonly   