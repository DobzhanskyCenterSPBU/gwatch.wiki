## Preliminary notes

### General concepts

* The workflow should incorporate all natural possibilities of parallelism;
* All the data involved should be reusable, however it is up to user to decide which data would be reused;
* The workflow should provide basic possibilities to specialize the computation order;
* Tasks without any side effects (like disk output) should not be evaluated; the sequence of the tasks to be skipped should be resolved recursively;
* Any of the parallel tasks should not include busy waiting or waiting for the huge amount of IO. All IO should be distributed to arbitrary number of threads. Non-distributable IO such as SQL queries should be executed in dedicated threads using ``TASK_YIELD`` return status;
* The framework should allow any task to interrupt its execution and resume it later via  the ``TASK_YIELD`` return status.

### Concepts of the XML parser

* The input data for the main XML parser and external sub-parsers should be represented by the character stream;
* Parser should possess modular architecture, it should allow the external sub-parsers to be bound to it depending on the context;
* All string data should be stored in the dedicated string pool.

### Concepts of the CSV table parser

* The CSV standard assumes the using of quotes, which however in our case are not intended to escape the line breaks;
* Column contents are determined by the column header, therefore, all columns are interchangeable with respect to the column header;
* There should be no reserved column names. The interpretation of columns is fully controlled by XML attributes. 

## Prerequisites for the test computation

### Genotype data

The genotype data is described by the ``snp`` XML block:
```xml
<snp path='snp-data.csv' key='' genotype='genotype'>
    <!-- Inner structure -->
</snp>
```
The following attributes are available:
* ``path`` (string): the system path to the desired file;
* ``key`` (unsigned integer): name of the column in the desired file which contains indeces of the SNPs. The range of ``key`` values should start from 0 and should contain every value between 0 and its maximum without collisions. The absence of ``key`` implies the sequential order;
* ``genotype`` (string): name of the column which contains text-based representation of the genotype, e. g. "010203111213". The count of characters should be the same for all rows.
* ``import`` (string): comma separated list of additional columns to be processed and stored as character data.

### Phenotype data

The phenotype data is described by the ``sample`` XML block:
```xml
<sample path='sample-data.csv' key='' import='a,b,c,d'>
    <!-- Inner structure -->
</sample >
```
The following attributes are available:
* ``path`` (string): the system path to the desired file;
* ``key`` (unsigned integer): name the column which contains the integer-based index of the sample. The range of ``key`` values should start from 0 and should contain every value between 0 and its maximum without collisions. The absence of ``key`` implies the sequential order. Order established by the key is assumed to be concordant with the order of ``genotype`` entries;
* ``import`` (string): comma separated list of additional columns to be processed and stored as character data. That is where the phenotypes and covariates are generally stored.

## Test computation

### Chi-square test

Chi-square test computation task is described by the ``chisq`` XML block:
```xml
<!-- Outer structure with phenotype and genotype description -->
    <chisq phenotype='d' alternative='CD, R, D, A'>
        <!-- Inner structure -->
    </chisq>
<!-- Outer structure  -->
```
Available attribute:
* ``phenotype`` (string): reference for the imported column containing phenotype;
* ``alternative`` (string): comma-separated list of alternatives to be computed.

### Classical linear regression

Test computation task is described by the ``lm`` XML block:
```xml
<!-- Outer structure with phenotype and genotype description -->
    <lm phenotype='d' model='numeric(a) ^ 2 * categorical(b) + numeric(a) * categorical(c)' alternative='CD, R, D, A'>
        <!-- Inner structure -->
    </lm >
<!-- Outer structure  -->
```
Available attributes:
* ``phenotype`` (string): reference for the imported column containing phenotype;
* ``model`` (string): the formulaic description of the matrix of regressors for the baseline model with description of the covariate types. Available types are ``numeric`` and ``categorical``. Actual model is the following: ``phenotype`` ~ ``genotype`` + ``model``;
* ``alternative`` (string): comma-separated list of alternatives to be computed;

Constraints:
* Chunk with genotype should be imported by the ``snp`` data block;
* Phenotype and covariates mentioned in the ``model`` and ``type`` clauses should be imported by the ``sample`` data block;
* Lengths of genotype from ``snp`` block should be equal to the number of samples from ``sample`` block.

## Examples

### Computation of chi-square and linear regression test

```xml
<?xml version='1.0'?>
<root 
    thread='8' 
    log='log_file.txt'>
    <snp 
        path='snp-data.csv' 
        override='true' 
        key='' 
        genotype='genotype'>
        <sample 
            path='sample-data.csv' 
            override='true' 
            key='' 
            import='a,b,c,d'>
            <chisq 
                phenotype='d'
                alternative='CD, R, D, A'>
                <lm 
                    phenotype='d'
                    model='numeric(a) ^ 2 * categorical(b) + numeric(a) * categorical(c)' 
                    alternative='CD, R, D, A'>
                    <write 
                        path='result.csv' 
                        export=
                            'snp.key, 
                            chisq.nlpv.CD, chisq.qas.CD, 
                            chisq.nlpv.R, chisq.qas.R,
                            chisq.nlpv.D, chisq.qas.D, 
                            chisq.nlpv.A, chisq.qas.A,
                            lm.nlpv.CD, lm.qas.CD, 
                            lm.nlpv.R, lm.qas.R,
                            lm.nlpv.D, lm.qas.D, 
                            lm.nlpv.A, lm.qas.A' / >
                </lm>
            </chisq>
        </sample>
    </snp>
</root>
```

This code will do the following:
* read genotypes from the column ``genotype`` of the file ``snp-data.csv``;
* read phenotype/covariates from the columns ``a``, ``b``, ``c``, ``d`` of the file ``sample-data.csv``;
* compute chi-square test with column ``d`` as phenotypes;
* compute linear regression test with column ``d`` as phenotypes and columns ``a``, ``b``, ``c`` as covariates. Covariate ``a`` is of numeric type and covariates ``b``, ``c`` are of categorical type;
* save results into file ``result.csv``, which will contain the key (from ``snp-data.csv`` table) and 16 columns with negated decimal logarithm of P-value and QAS for each test.

Notes:
* ``snp`` and ``sample`` blocks are mutually independent and will be evaluated in parallel;
* the same applies to the ``chisq`` and ``lm`` blocks;
* all declarations of the independent blocks can be rearranged.