## Preliminary notes

### General concepts

* The workflow should incorporate all natural possibilities of parallelism;
* All the data used should be reusable, however it is up to user to decide which data would be reused;
* The workflow should provide flexibility to specialize the computation order;
* Tasks without any side effects (like disk output) should not be evaluated; the sequence of the tasks to be skipped should be resolved recursively;
* Any of parallel tasks should not include busy waiting or waiting for the huge amount of IO. All IO should be distributed to arbitrary number of threads. Non-distributable IO such as SQL queries should be executed in dedicated threads;
* The framework should provide any task to interrupt its execution and resume it later via  ``TASK_YIELD`` return status.

### Concepts of the XML parser

* The input data for the main XML parser and external sub-parsers should be represented by the character stream;
* Parser should possess modular architecture, it should allow the external sub-parsers to be bound to it depending on the context;
* All string data should be stored in the dedicated string pool;

### Concepts of the CSV table parser

* The CSV standard assumes the using of quotes, which however in our case are not intended to escape the line breaks;
* Column contents are determined by the column header, therefore, all columns are interchangeable with respect to the column heder;
* There can be reserved column names for the special functionality.

## Prerequisites for the test computation

### Genotype data

The genotype data is described by the ``snp`` XML block:
```xml
<snp path='snp-data.csv' override='true'>
   <!-- Inner structure -->
</snp>
```
The structure of the file ``genotype-data.csv`` is determined by its header. Following column names are reserved:
* ``<Blank space>`` (optional): the order (integer value) of the SNP. Unique items generate warnings and overrides the previous values depending on the ``override`` attribute
* ``genotype`` (optional): text-based representation of the genotype, e. g. "0100010200230".