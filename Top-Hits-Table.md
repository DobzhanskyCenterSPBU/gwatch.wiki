## TopHits reports tables
[[https://github.com/DobzhanskyCenterSPBU/gwatch/blob/master/wiki/diagrams/TopHit%20tables%20Diagram.png]]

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
| **left_count** | int(4) unsigned not null | count of SNP in the leftmost half-window |
| **right_count** | int(4) unsigned not null | count of SNP in the rightmost half-window |
| **naive_p** | double | value of the naive p-value |
| **adj_p** | double | value of the adjusted p-value |
