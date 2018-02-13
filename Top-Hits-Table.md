### TABLE `alias`:

- ***`ind`*** int(4) unsigned NOT NULL,
- ***`alias`*** varchar(31) NOT NULL,

### TABLE `chr`: 

- ***`chr`*** int(2) unsigned NOT NULL,
- ***`chrname`*** varchar(255) NOT NULL,
 
### TABLE `chrsupp`: 

- ***`chr`*** int(2) unsigned NOT NULL,
- ***`chroff`*** int(4) unsigned NOT NULL,
- ***`chrlen`*** int(4) unsigned NOT NULL,
 
### TABLE `col`: 

- ***`col`*** int(4) unsigned NOT NULL,
- ***`test`*** text NOT NULL,
- ***`islog`*** int(11) NOT NULL,
- ***`statname`*** int(11) NOT NULL,
- ***`bg`*** int(11) NOT NULL,

### TABLE `ind`:  

- ***`chr`*** int(2) unsigned NOT NULL,
- ***`nrow`*** int(4) unsigned NOT NULL,
- ***`ind`*** int(4) unsigned NOT NULL,
 
### TABLE `maf`: 

- ***`v_ind`*** int(8) unsigned NOT NULL,
- ***`maf`*** double NOT NULL,

### TABLE `pos`: 

- ***`ind`*** int(4) unsigned NOT NULL,
- ***`pos`*** int(4) unsigned NOT NULL,
 
### TABLE `pval`: 

- ***`v_ind`*** int(8) unsigned NOT NULL,
- ***`pval`*** double NOT NULL,


TABLE `ratio`:

- ***`v_ind`*** int(8) unsigned NOT NULL,
- ***`ratio`*** double NOT NULL,


TABLE `r_pval`: 

- ***`v_ind`*** int(8) unsigned NOT NULL,
- ***`r_pval`*** int(8) unsigned NOT NULL,

### TABLE `r_ratio`: 
 
- ***`v_ind`*** int(8) unsigned NOT NULL,
- ***`r_ratio`*** int(8) unsigned NOT NULL,

### TABLE `v_ind`: 

- ***`ind`*** int(8) unsigned NOT NULL,
- ***`col`*** int(4) unsigned NOT NULL,
- ***`v_ind`*** int(8) unsigned NOT NULL,
 
### Table 'radius_ind':

- **radius_ind** (int(2) unsigned not null): radius index;
- **radius_type** (varchar(31) not null): type of units on which **radius_val** is based. Can be _'pos'_ or _'nrow'_;
- **radius_val** (int(4) unsigned): value of the density radius;

### Table 'fold_ind':

- **fold_ind** (int(2) unsigned not null): density averaging (folding) index;
- **fold_type** (varchar(31) not null): density averaging (folding) method. Can be _'max'_ or _'average'_;
- **fold_list** (text): list of tests participating in the density averaging;

### Tables 'report_top_hits_density', 'report_top_hits_pval', 'report_top_hits_qas':

- **radius_ind** (int(2) unsigned not null): radius index;
- **fold_ind** (int(2) unsigned not null): density averaging (folding) index;
- **v_ind** (int(8) unsigned not null): value index (according to the table 'v_ind');
- **r_density** (int(4) unsigned not null): rank of the **density**;  
- **density** (double not null): value of the density;
- **left_ind** (int(8) unsigned not null): index of the left edge of the window (according to the table 'ind');
- **right_ind** (int(4) unsigned not null): index of the right edge of the window (according to the table 'ind');
- **left_count** (int(4) unsigned not null): count of SNP in the leftmost half-window;
- **right_count** (int(4) unsigned not null): count of SNP in the rightmost half-window.