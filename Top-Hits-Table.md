### Table 'alias':

- ***'ind'*** int(4) unsigned NOT NULL, SNP index
- ***'alias'*** varchar(31) NOT NULL, SNP name

### Table 'chr': 

- ***'chr'*** int(2) unsigned NOT NULL, chromosome index
- ***'chrname'*** varchar(255) NOT NULL, chromosome name
 
### Table 'chrsupp': 

- ***'chr'*** int(2) unsigned NOT NULL, chromosome index
- ***'chroff'*** int(4) unsigned NOT NULL, chromosome offset
- ***'chrlen'*** int(4) unsigned NOT NULL, chromosome length
 
### Table 'col': 

- ***'col'*** int(4) unsigned NOT NULL, test index
- ***'test'*** text NOT NULL, test name
- ***'islog'*** int(11) NOT NULL, 
- ***'statname'*** int(11) NOT NULL,
- ***'bg'*** int(11) NOT NULL,

### Table 'ind':  

- ***'chr'*** int(2) unsigned NOT NULL, chromosome index
- ***'nrow'*** int(4) unsigned NOT NULL, SNP position on highway for each chromosome
- ***'ind'*** int(4) unsigned NOT NULL, SNP index on highway;
 
### Table 'maf': 

- ***'v_ind'*** int(8) unsigned NOT NULL,  value index (according to the Table 'v_ind');
- ***'maf'*** double NOT NULL, MAF

### Table 'pos': 

- ***'ind'*** int(4) unsigned NOT NULL, SNP index on highway (according to the Table 'ind');
- ***'pos'*** int(4) unsigned NOT NULL, SNP position on chromosome
 
### Table 'pval': 

- ***'v_ind'*** int(8) unsigned NOT NULL, value index (according to the Table 'v_ind');
- ***'pval'*** double NOT NULL, negative log P value


Table 'ratio':

- ***'v_ind'*** int(8) unsigned NOT NULL, value index (according to the Table 'v_ind');
- ***'ratio'*** double NOT NULL, QAS


Table 'r_pval': 

- ***'v_ind'*** int(8) unsigned NOT NULL, value index (according to the Table 'v_ind');
- ***'r_pval'*** int(8) unsigned NOT NULL, ranks of negative log P value

### Table 'r_ratio': 
 
- ***'v_ind'*** int(8) unsigned NOT NULL, value index (according to the Table 'v_ind');
- ***'r_ratio'*** int(8) unsigned NOT NULL, ranks of QAS

## TopHits reports tables
[[https://github.com/DobzhanskyCenterSPBU/gwatch/blob/master/wiki/diagrams/TopHit%20tables%20Diagram.png]]

### v_ind:

|  |  |  |
|--|--|--|
| **ind** | int(8) unsigned NOT NULL | SNP index on highway (according to the Table 'ind') |
| **col** | int(4) unsigned NOT NULL | test index |
| **v_ind** | int(8) unsigned NOT NULL | value index |
 
### radius_ind:

|  |  |  |
|--|--|--|
| **radius_ind** | int(2) unsigned not null | radius index |
| **radius_type** | varchar(31) not null | type of units on which **radius_val** is based. Can be _'pos'_ or _'nrow'_ |
| **radius_val** | int(4) unsigned | value of the density radius |

### fold_ind:

|  |  |  |
|--|--|--|
| **fold_ind** | int(2) unsigned not null | density averaging (folding) index |
| **fold_type** | varchar(31) not null | density averaging (folding) method. Can be _'max'_ or _'average'_ |
| **fold_list** | text | list of tests participating in the density averaging |

### report_top_hits_density, report_top_hits_pval, report_top_hits_qas:

|  |  |  |
|--|--|--|
| **radius_ind** | int(2) unsigned not null | radius index |
| **fold_ind** | int(2) unsigned not null | density averaging (folding) index |
| **v_ind** | int(8) unsigned not null | value index (according to the Table 'v_ind') |
| **r_density** | int(4) unsigned not null | rank of the **density** |
| **density** | double not null | value of the density |
| **left_ind** | int(8) unsigned not null | index of the left edge of the window (according to the Table 'ind') |
| **right_ind** | int(4) unsigned not null | index of the right edge of the window (according to the Table 'ind') |
| **left_cout** | int(4) unsigned not null | count of SNP in the leftmost half-window |
| **right_count** | int(4) unsigned not null | count of SNP in the rightmost half-window |
| **naive_p** | double | value of the naive p-value |
| **adj_p** | double | value of the adjusted p-value |
