Any test in GWATCH has its own ID, which allows to identify the test in a module and collect main features of the test. Code for the test in GWATCH has the following 4-fields structure:
**PROJECT:PHEN/POP:SUB/TEST:COV/GENMOD**

Fields are separated by "/" and allow several parts. Fields 1-3 allow two parts and the last field has only one part. The last parts of the the fields 2-3 are optional, other parts of the code are required. We call a field or its part is "free" if it should be defined by user and is "fixed" if it should be selected from list. It is important to create code correctly for each test, because several parts of the code are related with GWATCH tools. 

Warning. Incorrect coding of statistical test may lead to incorrect interpretation of GWAS analysis or inaccessibility of some features of GWATCH.

Description of the code fields:

1st field – PROJECT:PHEN – contains information on the project ID and the target of genome wide association study (GWAS), determined by phenotype. The field consists of two parts: i) the free required part "PROJECT" is the project ID, which should be determined by user, ii) the free required part "PHEN" should commonly specify phenotype, but other updated information on the GWAS target is also acceptable. In most cases target of research 

Example: In the test code of the NPC project on Nasopharyngeal carcinoma "NPC:N+E+E-/POP:SUB/TEST:COV/GENMOD" main target of the GWAS research "NPC" is given in the first part, and the second part "N+E+E-" displays levels of phenotype available. 

2nd field - POP:SUB - contains information on subset of the original sample used for the analysis. The free required "POP" part contains an information on whole population or brings selected population name in the original dataset. In the case of homogeneous population this field can be changed by "ALL" by default. The optional part "SUB" displays a population subset if it is not determined by the "POP" part and should be related to covariate(s) at the original dataset. The "SUB" part may be constructed from several components "POP-SUB-SUB..." if there are several ways of grouping. If there is no original data the "SUB" part can be determined by user, but some features of GWATCH (e.g. TRAX report) will be unavailable. Note that if there are different populations of the original dataset in the same module, the population should be displayed (doubled) in the "SUB" part, because the "POP" part is not related with GWATCH tools.  
Example: The test code of the NPC project for Chinese female population may be started from "NPC-N+E+E-/CHN-F/TEST-COV/GENMOD". 

3rd field - TEST:COV - contains information on statistical test used. The fixed required part "TEST" should be selected from the list of tests available, or, in some exceptional cases, can be determined by user via "Other" option. In the last case some features of GWATCH (e.g. TRAX report) will be unavailable. The associated optional part "COV" displays covariates names used for the analysis and it is not related with GWATCH tools. Moreover, the "COV" part is applicable for regression tests only. 

Example: The GLM test code of the NPC project for Chinese female population with the 1-st and the 2-nd PC as covariates is coded as follows "NPC:N+E+E-/CHN:F/GLM:PC2/GENMOD". 

4th field – GEN MODEL – is the genetic model used for this test. This is a strictly fixed field with 4 possible values: A (Allelic), CD (CoDominant), D (Dominant) and R (Recessive).

Example: The full test code for GLM allelic test from the NPC project for Chinese female population with the 1-st and the 2-nd PC as covariates can be written as "NPC:N+E+E-/CHN:F/GLM:PC2/A". 

Other examples:

i) "HARVINC:LOGVL/BOT:COMB/LMM:ID/CD" - Harvard incidence research in AIDS, phenotype is Log viral load, combined Botswana cohort, Linear mixed model with the random effect ID for longitudinal data, Codominant test. 

Note: For Linear mixed effect model random covariate(s) is required, non random effect is optional.

ii) "HARVINC:CD4/BOT:BHP010/LMM:ID-SEX/D" - Harvard incidence research in AIDS, phenotype is CD4 concentration, baseline Botswana cohort BHP010, Linear mixed model with the random effect ID and the covariate SEX for longitudinal data, Dominant test. 

iii) "CEA:LogCEA/EUR:SMK/GLMS:AGE+LBMI/R" - Netherland? CEA research, phenotype is LogCEA, cohort of smoker Europeans, the classical linear model (GLM for normal response, link identity), two covariates AGE and LBMI are used additively, Recessive test.

iv) "CEA:LogCEA/EUR:SMK/GLMS:AGE*LBMI/R" - Netherland? CEA research, phenotype is LogCEA, cohort of smoker Europeans, the classical linear model (GLM for normal response, link identity), two covariates AGE and LBMI with the interaction, Recessive test.

v) "HBV:G1/UND/CAT/CD" - HBV research (categorical response 6 levels A-F), G1 grouping (A vs. BCDE), Undefined population, subset S1 (S1="ABCDE", missed, because is is determined by G1 levels and the original dataset was restricted first to G1), Codominant test.

vi) "HBV:CAT6G1/UND:S1/CAT/CD" - HBV research (categorical response 6 levels A-F), G1 grouping (A vs. BCDE), Undefined population, subset S1 (S1="ABCDE" is related to G1, the test was created from whole dataset), Codominant test.       