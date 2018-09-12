Any test in GWATCH has its own ID, which allows to identify the test in a module and collect main features of the test. Code for the test in GWATCH has the following 4-fields structure:
**PROJECT:PHEN / POP[:SUB] / TEST[:COV] / GENMOD**

Fields are separated by "/" and allow several parts. Fields 1-3 allow two parts and the last field has only one part. The last parts of the the fields 2-3 are optional, other parts of the code are required. We call a field or its part is "free" if it should be defined by user and is "fixed" if it should be selected from list. It is important to create code correctly for each test, because several parts of the code are related with GWATCH tools. Each part of the code is an identifier, which may have one or more attributes.

Warning. Incorrect coding of statistical test may lead to incorrect interpretation of GWAS analysis or inaccessibility of some features of GWATCH.

Description of the code fields:

## PROJECT:PHEN

1st field – PROJECT:PHEN – contains information on the project ID and the target of genome wide association study (GWAS), determined by phenotype. The field consists of two parts. 
* i) The free required part **"PROJECT"** is the project ID, which should be determined by user has two optional attributes "Full title" and "Project description" described by user.
* ii) The free required part "PHEN" should commonly specify phenotype, but other updated information on the GWAS target is also acceptable. The **"PHEN"** identifier has several attributes: 
** (1) "VarName" is a name of variable(s) from the input data file, which will be used as phenotype (required to create tests from the original data and TRAX reports); 
** (2) "VarType" the type of phenotype data ("cat" - categorical, "ord" - ordinal, "cont" - continuous, "lng" - longitudinal, "srv" - survival); 
** (3) full name of the phenotype (optional); (3) "Class" is the classification variable, selected from the list of available classes, required to identify an area and a main target of research for further meta-analysis; 
** (4). "Formula" is a formula to create phenotype variable from the input data (not available now, user should generate phenotype himself).

```
Example: In the test code of the NPC project on Nasopharyngeal carcinoma "NPC:N+E+E-/POP:SUB/TEST:COV/GENMOD"
 - main target of the GWAS research "NPC" is given in the first part, 
 - and the second part "N+E+E-" displays levels of phenotype available. 
```

## POP:SUB

2nd field - POP:SUB - contains information on subset of the original sample used for the analysis.

The free required **"POP"** part contains an information on whole population or brings selected population name in the original dataset. The main optional attributes are "Full name" and "Description". User can use also an optional "Class" attribute from the list with POP for further meta-analysis. In the case of homogeneous population this field can be changed by "ALL" by default without attributes.

The optional part **"SUB"** displays a population subset if it is not determined by the "POP" part and should be related to covariate(s) at the original dataset. The optional part "SUB" has required attribute: "VarGroup", which determines a group variable. The attribute "VarGroup" has two optional attributes "Operat" (an operation(s) from the list of "=","<",">","<=",">=","!="), "Level" (value(s) defined by user) and "Delim" ("&" or "|"). The attributes "Operat" and "Level" has the same length and the length of "Delim" less by 1. The attribute "Delim" is empty if "Operat" has length 1. The SUB variable can be determined by user without attributes, but any functions of the original data analysis (e.g. multiple tests calculations and TRAX reports) will be unavailable.The "SUB" part can be constructed from several components "POP:SUB*SUB..." if there are several variables of grouping. 

```
Example: The test code of the NPC project for Chinese female population may be started from "NPC:N+E+E-/CHN:F/TEST:COV/GENMOD". 
 - The attributes related to "F" should be the variable name "VarGroup=SEX" in the input file coded as ("M","F"), 
 - and "SubF=("=","F")".
```

## TEST:COV

3rd field - TEST:COV - contains information on statistical test used.

The fixed required part **"TEST"** should be selected from the list of tests available, or, in some exceptional cases, can be determined by user via "Other" option. In the last case some features of GWATCH related to the original data analysis (e.g. multiple tests calculations and TRAX report) will be unavailable. 

The associated optional part **"COV"** displays covariates names used for the analysis. The "COV" part is applicable for regression type tests and its architecture is related to the test used. The standard required attributes of "COV" in the standard case is "Formula", which should be constructed by user at the preliminary stage, and the "VarType" that is the vector of the same length as the number of used variables from ("V","F"); "V" for regression variables (continuous or ordinal) and "F" ("categorical" or "ordinal") for factors. In the case of mixed models the variables should have another attribute "Random" that is the vector of "0"(if the effect of the variable is fixed) and "1" (if the effect of the variable is random) of the same length as the number of variables in the model. The final formula can be constructed from several covariate variables in the input dataset by using names of the variables and the operations "+" and "*" for additive model and model with interactions respectively.

```
Example: The GLM test code of the NPC project for Chinese female population with the 1-st and the 2-nd PC as covariates is coded as follows "NPC:N+E+E-/CHN:F/GLM:PC2/GENMOD".
 - The "PC2" part should have attributes "Formula="pc1+pc2"" 
 - and "VarType="("V","V")"" related to the variables "pc1" and "pc2" in the input dataset, because of the principal components should be used additively. 
```

## GEN MODEL

4th field – GEN MODEL – is the genetic model used for this test. This is a strictly fixed field with 4 possible values: A (Allelic), CD (CoDominant), D (Dominant) and R (Recessive).

```
Example: The full test code for GLM allelic test from the NPC project for Chinese female population with the 1-st and the 2-nd PC as covariates can be written as "NPC:N+E+E-/CHN:F/GLM:PC2/A". 
```

## Other examples

| № | Test Code | Description |
| ------------ |------------ | ------------- |
| i) | "HARVINC:LOGVL/BOT:COMB/LMM:ID/CD" | Harvard incidence research in AIDS, phenotype is Log viral load, combined Botswana cohort, Linear mixed model with the random effect ID for longitudinal data, Codominant test. The LOGV has attributes VarName="logvl","VarType="cont" and Class="AIDS". The BOT part may have the attribute Class="Africa" and the "COMB" part has no attributes because of all available individuals are involved. The LMM has an attribute "Type=A" (ANOVA) for the genotype and "ID" has attributes Formula="id", where "id" is the name of variable in the input dataset, VarType="F" and Random="1". **Note:** For Linear mixed effect model random covariate(s) is required, non random effect is optional. |
| ii) | "HARVINC:CD4/BOT:BHP010/LMM:ID-SEX/D" | Harvard incidence research in AIDS, phenotype is CD4 concentration, baseline Botswana cohort BHP010, Linear mixed model with the random effect ID and the covariate SEX for longitudinal data, Dominant test. The variable Source has two levels "bhp010" and "bhp011". The identifier BHP010 has attributes VarGroup="Source" and SubF="bhp010". The identifier ID-SEX has attribute Formula="id+sex", where "id" and "sex" are variables in the input file; attribute VarType="("F","F")" and Random="("1","0")". |
| iii) | "CEA:LogCEA/EUR:SMK/GLMS:AGE+LBMI/R" | Netherland? Serum carcinoembryonic antigen (sCEA) research, phenotype is LogCEA, cohort of smoker Europeans, the classical linear model (GLM for normal response, link identity), two covariates AGE and LBMI are used additively, Recessive test.The identifier LogCEA has attributes VarName="LogCEA" and "VarType="cont". The SMK part has attributes VarGroup="Smoke", which has an attributes Operat="==" and Level="1". The identifier "AGE+LBMI" has attributes Formula="Age+logBMI" (BMI is the body mass index) and VarType="(V,V)" required for the classical linear model. |
| iv) | "CEA:LogCEA/EUR:SMK/GLMS:AGE*LBMI/R" | Netherland? sCEA research, phenotype is LogCEA, cohort of smoker Europeans, the classical linear model (GLM for normal response, link identity), two covariates AGE and LBMI with the interaction, Recessive test. The attributes are the same as in (iii) except the Formula="Age*logBMI", which means appearing of the multiplicative part. |
| v) | "HBV:G1/UND/CAT/CD" | HBV research (categorical response 6 levels A-F), G1 grouping (A vs. BCDE), Undefined population, subset S1 (S1="ABCDE", missed, because is is determined by G1 levels and the original dataset was restricted first to G1), Codominant test. The identifier G1 should have attributes VarName="hbv" and "VarType="cat" from the reduced data file. |
| vi) | "HBV:CAT6G1/UND:S1/CAT/CD" | HBV research (categorical response 6 levels A-F), G1 grouping (A vs. BCDE), Undefined population, subset S1 (S1="ABCDE" is related to G1, the test was created from whole dataset), Codominant test. The identifier CAT6G1 has attributes VarName="hbv" and "VarType="cat". The identifier S1 has attributes VarGroup="hbv", which has attributes which has an attributes Operat="<=" and Level="F". Alternatively, one could use attributes Operat="("==","==","==","==","==")" and Level="("A","B","C","D","E")" or Operat="!=" and Level="F". |