## The list of steps to be performed

### 0. Database initialization (optional)

See  [gwatch/data/db.sql](https://github.com/DobzhanskyCenterSPBU/gwatch/blob/master/data/db.sql).

### 1. Data loading via RegionsMT

The following branch of RegionsMT should be used: [https://github.com/DobzhanskyCenterSPBU/RegionsMT/tree/Load](https://github.com/DobzhanskyCenterSPBU/RegionsMT/tree/Load).

```xml
<?xml version="1.0"  encoding="UTF-8" ?> 
<!-- Main definitions --> 
<RegionsMT log="stderr">
    <Data.Load logarithm="false" path.chr="chr.csv" path.test="test.csv" path.row="row.csv" path.val="val.csv" header="true">
        <MySQL.Dispatch login="root" password="root" schema="Module_Z" host="localhost" temp.prefix="temp/tmp-"/>
    </Data.Load> 
</RegionsMT>
```
### 2. Filling the `radius_ind` and `fold_ind` tables

If the tables have not been created, then the following query (see [gwatch/data/db.sql](https://github.com/DobzhanskyCenterSPBU/gwatch/blob/master/data/db.sql)) should be used:
```mysql
create table `radius_ind` (`radius_ind` int(2) unsigned not null, `radius_type` varchar(31) not null, `radius_val` int(4) unsigned not null, primary key(`radius_ind`), key(`radius_type`, `radius_val`));
create table `fold_ind` (`fold_ind` int(2) unsigned not null, `fold_type` varchar(31) not null, `fold_list` text, primary key(`fold_ind`), key(`fold_type`));
```

MySQL query is following:
```mysql
load data local infile 'radius_ind.csv' into table `radius_ind` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n';
load data local infile 'fold_ind.csv' into table `fold_ind` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n';
```

Sample 'radius_ind.csv' file:
```csv
1,"pos",50000
2,"pos",100000
3,"nrow",10
4,"nrow",20
5,"nrow",35
6,"nrow",50
7,"nrow",100 
```

Sample 'fold_ind.csv' file:
```csv
1,"max","PCA GLM"
2,"max","PCA"
3,"max","GLM"
4,"average","PCA GLM"
5,"average","PCA"
6,"average","GLM" 
```

### 3. Creating XML using Python script and running RegionsMT

```Python
from io import BytesIO
from collections import namedtuple
import xml.etree.ElementTree as ET
from xml.dom import minidom
import MySQLdb
import sys
import time

mysqlinf = namedtuple("mysqlinf", "host port login password")
fileinf = namedtuple("fileinf", "chr test row val")
rdir = "f:/data/npc/tbl/"
wdir = "f:/data/npc/rep/"
inf = mysqlinf(host = "127.0.0.1", port=3306, login = "root", password = "root")
finf = fileinf(chr=rdir+"chr.csv", test=rdir+"test.csv", row=rdir+"row.csv", val=rdir+"val.csv")

db = MySQLdb.connect(host=inf.host, user=inf.login, passwd=inf.password, db="module_z")
cur = db.cursor()

cur.execute('select * from `radius_ind`')
rad = cur.fetchall()
cur.execute('select * from `fold_ind`')
fold = cur.fetchall()

path_log = "stderr"
root = ET.Element("RegionsMT", threads = '8', log = path_log)
ld = ET.SubElement(root, "Data.Load",{ "logarithm" : "False", "path.chr" : finf.chr, "path.test" : finf.test, "path.row" : finf.row, "path.val" : finf.val, "header" : "True" })
for r in rad:
    dns = ET.SubElement(ld, "Density", type = "average", radius = str(r[2]), pos = str(r[1] == 'pos'))
    for f in fold:
        fld = ET.SubElement(dns, "Fold", type = f[1], group = f[2])
        ET.SubElement(fld, "Report", path = wdir + 'density_' + str(r[0]) + '_' + str(f[0]) + '.csv', type = "density", limit = "5000", header = "True")
        ET.SubElement(fld, "Report", path = wdir + 'pval_' + str(r[0]) + '_' + str(f[0]) + '.csv', type = "nlpv", limit = "5000", header = "True")
        ET.SubElement(fld, "Report", path = wdir + 'qas_' + str(r[0]) + '_' + str(f[0]) + '.csv', type = "qas", limit = "5000", header = "True")

reparsed = minidom.parseString(ET.tostring(root, 'utf-8'))
print(reparsed.toprettyxml(indent="    ")) 
```

Sample output of this script:
```xml
<?xml version="1.0" ?>
<RegionsMT log="stderr" threads="8">
    <Data.Load header="True" logarithm="False" path.chr="f:/data/npc/tbl/chr.csv" path.row="f:/data/npc/tbl/row.csv" path.test="f:/data/npc/tbl/test.csv" path.val="f:/data/npc/tbl/val.csv">
        <Density pos="False" radius="10" type="average">
            <Fold group="PCA GLM" type="max">
                <Report header="True" limit="5000" path="density_3_1.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_3_1.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_3_1.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="max">
                <Report header="True" limit="5000" path="density_3_2.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_3_2.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_3_2.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="max">
                <Report header="True" limit="5000" path="density_3_3.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_3_3.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_3_3.csv" type="qas"/>
            </Fold>
            <Fold group="PCA GLM" type="average">
                <Report header="True" limit="5000" path="density_3_4.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_3_4.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_3_4.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="average">
                <Report header="True" limit="5000" path="density_3_5.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_3_5.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_3_5.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="average">
                <Report header="True" limit="5000" path="density_3_6.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_3_6.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_3_6.csv" type="qas"/>
            </Fold>
        </Density>
        <Density pos="False" radius="20" type="average">
            <Fold group="PCA GLM" type="max">
                <Report header="True" limit="5000" path="density_4_1.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_4_1.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_4_1.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="max">
                <Report header="True" limit="5000" path="density_4_2.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_4_2.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_4_2.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="max">
                <Report header="True" limit="5000" path="density_4_3.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_4_3.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_4_3.csv" type="qas"/>
            </Fold>
            <Fold group="PCA GLM" type="average">
                <Report header="True" limit="5000" path="density_4_4.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_4_4.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_4_4.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="average">
                <Report header="True" limit="5000" path="density_4_5.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_4_5.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_4_5.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="average">
                <Report header="True" limit="5000" path="density_4_6.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_4_6.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_4_6.csv" type="qas"/>
            </Fold>
        </Density>
        <Density pos="False" radius="35" type="average">
            <Fold group="PCA GLM" type="max">
                <Report header="True" limit="5000" path="density_5_1.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_5_1.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_5_1.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="max">
                <Report header="True" limit="5000" path="density_5_2.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_5_2.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_5_2.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="max">
                <Report header="True" limit="5000" path="density_5_3.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_5_3.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_5_3.csv" type="qas"/>
            </Fold>
            <Fold group="PCA GLM" type="average">
                <Report header="True" limit="5000" path="density_5_4.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_5_4.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_5_4.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="average">
                <Report header="True" limit="5000" path="density_5_5.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_5_5.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_5_5.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="average">
                <Report header="True" limit="5000" path="density_5_6.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_5_6.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_5_6.csv" type="qas"/>
            </Fold>
        </Density>
        <Density pos="False" radius="50" type="average">
            <Fold group="PCA GLM" type="max">
                <Report header="True" limit="5000" path="density_6_1.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_6_1.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_6_1.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="max">
                <Report header="True" limit="5000" path="density_6_2.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_6_2.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_6_2.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="max">
                <Report header="True" limit="5000" path="density_6_3.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_6_3.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_6_3.csv" type="qas"/>
            </Fold>
            <Fold group="PCA GLM" type="average">
                <Report header="True" limit="5000" path="density_6_4.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_6_4.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_6_4.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="average">
                <Report header="True" limit="5000" path="density_6_5.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_6_5.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_6_5.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="average">
                <Report header="True" limit="5000" path="density_6_6.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_6_6.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_6_6.csv" type="qas"/>
            </Fold>
        </Density>
        <Density pos="False" radius="100" type="average">
            <Fold group="PCA GLM" type="max">
                <Report header="True" limit="5000" path="density_7_1.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_7_1.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_7_1.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="max">
                <Report header="True" limit="5000" path="density_7_2.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_7_2.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_7_2.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="max">
                <Report header="True" limit="5000" path="density_7_3.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_7_3.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_7_3.csv" type="qas"/>
            </Fold>
            <Fold group="PCA GLM" type="average">
                <Report header="True" limit="5000" path="density_7_4.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_7_4.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_7_4.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="average">
                <Report header="True" limit="5000" path="density_7_5.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_7_5.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_7_5.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="average">
                <Report header="True" limit="5000" path="density_7_6.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_7_6.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_7_6.csv" type="qas"/>
            </Fold>
        </Density>
        <Density pos="True" radius="50000" type="average">
            <Fold group="PCA GLM" type="max">
                <Report header="True" limit="5000" path="density_1_1.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_1_1.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_1_1.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="max">
                <Report header="True" limit="5000" path="density_1_2.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_1_2.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_1_2.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="max">
                <Report header="True" limit="5000" path="density_1_3.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_1_3.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_1_3.csv" type="qas"/>
            </Fold>
            <Fold group="PCA GLM" type="average">
                <Report header="True" limit="5000" path="density_1_4.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_1_4.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_1_4.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="average">
                <Report header="True" limit="5000" path="density_1_5.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_1_5.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_1_5.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="average">
                <Report header="True" limit="5000" path="density_1_6.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_1_6.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_1_6.csv" type="qas"/>
            </Fold>
        </Density>
        <Density pos="True" radius="100000" type="average">
            <Fold group="PCA GLM" type="max">
                <Report header="True" limit="5000" path="density_2_1.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_2_1.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_2_1.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="max">
                <Report header="True" limit="5000" path="density_2_2.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_2_2.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_2_2.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="max">
                <Report header="True" limit="5000" path="density_2_3.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_2_3.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_2_3.csv" type="qas"/>
            </Fold>
            <Fold group="PCA GLM" type="average">
                <Report header="True" limit="5000" path="density_2_4.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_2_4.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_2_4.csv" type="qas"/>
            </Fold>
            <Fold group="PCA" type="average">
                <Report header="True" limit="5000" path="density_2_5.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_2_5.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_2_5.csv" type="qas"/>
            </Fold>
            <Fold group="GLM" type="average">
                <Report header="True" limit="5000" path="density_2_6.csv" type="density"/>
                <Report header="True" limit="5000" path="pval_2_6.csv" type="nlpv"/>
                <Report header="True" limit="5000" path="qas_2_6.csv" type="qas"/>
            </Fold>
        </Density>
    </Data.Load>
</RegionsMT>
 ```

### 4. Scanning folder and executing MySQL query

If the tables have not been created, then the following query (see [gwatch/data/db.sql](https://github.com/DobzhanskyCenterSPBU/gwatch/blob/master/data/db.sql)) should be used:
```MySQL
create table `report_top_hits_density` (`radius_ind` int(2) unsigned not null, `fold_ind` int(2) unsigned not null, `v_ind` int(8) unsigned not null, `r_density` int(4) unsigned not null, `density` double not null, `left_ind` int(8) unsigned not null, `right_ind` int(8) unsigned not null, `left_count` int(4) unsigned not null, `right_count` int(4) unsigned not null, `naive_p` double, `adj_p` double, primary key(`radius_ind`,`fold_ind`,`v_ind`), key(`r_density`));
create table `report_top_hits_pval` (`radius_ind` int(2) unsigned not null, `fold_ind` int(2) unsigned not null, `v_ind` int(8) unsigned not null, `r_density` int(4) unsigned not null, `density` double not null, `left_ind` int(8) unsigned not null, `right_ind` int(8) unsigned not null, `left_count` int(4) unsigned not null, `right_count` int(4) unsigned not null, primary key(`radius_ind`, `fold_ind`,`v_ind`), key(`r_density`));
create table `report_top_hits_qas` (`radius_ind` int(2) unsigned not null, `fold_ind` int(2) unsigned not null, `v_ind` int(8) unsigned not null, `r_density` int(4) unsigned not null, `density` double not null, `left_ind` int(8) unsigned not null, `right_ind` int(8) unsigned not null, `left_count` int(4) unsigned not null, `right_count` int(4) unsigned not null, primary key(`radius_ind`, `fold_ind`,`v_ind`), key(`r_density`));
```
Python script for the folder scanning:
```Python
import glob

wdir = "/mnt/f/data/npc/rep/"
wdir2 = "f:/data/npc/rep/"
gl = glob.glob(wdir + "*.csv")

for g in gl:
    t0=g.split('/')[-1]
    t1=t0.split('.')[0].split('_')
    print('load data concurrent local infile "' + wdir2 + t0 + '" into table `report_top_hits_' + t1[0] + '` fields terminated by \',\' optionally enclosed by \'"\' lines terminated by \'\\n\' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = ' + t1[1] + ', `fold_ind` = ' + t1[2] + ';')
```
Sample output of this script:
```MySQL
load data concurrent local infile "density_1_1.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 1;
load data concurrent local infile "density_1_2.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 2;
load data concurrent local infile "density_1_3.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 3;
load data concurrent local infile "density_1_4.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 4;
load data concurrent local infile "density_1_5.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 5;
load data concurrent local infile "density_1_6.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 6;
load data concurrent local infile "density_2_1.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 1;
load data concurrent local infile "density_2_2.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 2;
load data concurrent local infile "density_2_3.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 3;
load data concurrent local infile "density_2_4.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 4;
load data concurrent local infile "density_2_5.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 5;
load data concurrent local infile "density_2_6.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 6;
load data concurrent local infile "density_3_1.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 1;
load data concurrent local infile "density_3_2.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 2;
load data concurrent local infile "density_3_3.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 3;
load data concurrent local infile "density_3_4.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 4;
load data concurrent local infile "density_3_5.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 5;
load data concurrent local infile "density_3_6.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 6;
load data concurrent local infile "density_4_1.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 1;
load data concurrent local infile "density_4_2.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 2;
load data concurrent local infile "density_4_3.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 3;
load data concurrent local infile "density_4_4.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 4;
load data concurrent local infile "density_4_5.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 5;
load data concurrent local infile "density_4_6.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 6;
load data concurrent local infile "density_5_1.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 1;
load data concurrent local infile "density_5_2.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 2;
load data concurrent local infile "density_5_3.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 3;
load data concurrent local infile "density_5_4.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 4;
load data concurrent local infile "density_5_5.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 5;
load data concurrent local infile "density_5_6.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 6;
load data concurrent local infile "density_6_1.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 1;
load data concurrent local infile "density_6_2.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 2;
load data concurrent local infile "density_6_3.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 3;
load data concurrent local infile "density_6_4.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 4;
load data concurrent local infile "density_6_5.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 5;
load data concurrent local infile "density_6_6.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 6;
load data concurrent local infile "density_7_1.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 1;
load data concurrent local infile "density_7_2.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 2;
load data concurrent local infile "density_7_3.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 3;
load data concurrent local infile "density_7_4.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 4;
load data concurrent local infile "density_7_5.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 5;
load data concurrent local infile "density_7_6.csv" into table `report_top_hits_density` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 6;
load data concurrent local infile "pval_1_1.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 1;
load data concurrent local infile "pval_1_2.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 2;
load data concurrent local infile "pval_1_3.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 3;
load data concurrent local infile "pval_1_4.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 4;
load data concurrent local infile "pval_1_5.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 5;
load data concurrent local infile "pval_1_6.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 6;
load data concurrent local infile "pval_2_1.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 1;
load data concurrent local infile "pval_2_2.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 2;
load data concurrent local infile "pval_2_3.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 3;
load data concurrent local infile "pval_2_4.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 4;
load data concurrent local infile "pval_2_5.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 5;
load data concurrent local infile "pval_2_6.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 6;
load data concurrent local infile "pval_3_1.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 1;
load data concurrent local infile "pval_3_2.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 2;
load data concurrent local infile "pval_3_3.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 3;
load data concurrent local infile "pval_3_4.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 4;
load data concurrent local infile "pval_3_5.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 5;
load data concurrent local infile "pval_3_6.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 6;
load data concurrent local infile "pval_4_1.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 1;
load data concurrent local infile "pval_4_2.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 2;
load data concurrent local infile "pval_4_3.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 3;
load data concurrent local infile "pval_4_4.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 4;
load data concurrent local infile "pval_4_5.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 5;
load data concurrent local infile "pval_4_6.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 6;
load data concurrent local infile "pval_5_1.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 1;
load data concurrent local infile "pval_5_2.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 2;
load data concurrent local infile "pval_5_3.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 3;
load data concurrent local infile "pval_5_4.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 4;
load data concurrent local infile "pval_5_5.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 5;
load data concurrent local infile "pval_5_6.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 6;
load data concurrent local infile "pval_6_1.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 1;
load data concurrent local infile "pval_6_2.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 2;
load data concurrent local infile "pval_6_3.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 3;
load data concurrent local infile "pval_6_4.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 4;
load data concurrent local infile "pval_6_5.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 5;
load data concurrent local infile "pval_6_6.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 6;
load data concurrent local infile "pval_7_1.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 1;
load data concurrent local infile "pval_7_2.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 2;
load data concurrent local infile "pval_7_3.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 3;
load data concurrent local infile "pval_7_4.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 4;
load data concurrent local infile "pval_7_5.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 5;
load data concurrent local infile "pval_7_6.csv" into table `report_top_hits_pval` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 6;
load data concurrent local infile "qas_1_1.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 1;
load data concurrent local infile "qas_1_2.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 2;
load data concurrent local infile "qas_1_3.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 3;
load data concurrent local infile "qas_1_4.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 4;
load data concurrent local infile "qas_1_5.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 5;
load data concurrent local infile "qas_1_6.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 1, `fold_ind` = 6;
load data concurrent local infile "qas_2_1.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 1;
load data concurrent local infile "qas_2_2.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 2;
load data concurrent local infile "qas_2_3.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 3;
load data concurrent local infile "qas_2_4.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 4;
load data concurrent local infile "qas_2_5.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 5;
load data concurrent local infile "qas_2_6.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 2, `fold_ind` = 6;
load data concurrent local infile "qas_3_1.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 1;
load data concurrent local infile "qas_3_2.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 2;
load data concurrent local infile "qas_3_3.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 3;
load data concurrent local infile "qas_3_4.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 4;
load data concurrent local infile "qas_3_5.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 5;
load data concurrent local infile "qas_3_6.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 3, `fold_ind` = 6;
load data concurrent local infile "qas_4_1.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 1;
load data concurrent local infile "qas_4_2.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 2;
load data concurrent local infile "qas_4_3.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 3;
load data concurrent local infile "qas_4_4.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 4;
load data concurrent local infile "qas_4_5.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 5;
load data concurrent local infile "qas_4_6.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 4, `fold_ind` = 6;
load data concurrent local infile "qas_5_1.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 1;
load data concurrent local infile "qas_5_2.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 2;
load data concurrent local infile "qas_5_3.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 3;
load data concurrent local infile "qas_5_4.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 4;
load data concurrent local infile "qas_5_5.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 5;
load data concurrent local infile "qas_5_6.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 5, `fold_ind` = 6;
load data concurrent local infile "qas_6_1.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 1;
load data concurrent local infile "qas_6_2.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 2;
load data concurrent local infile "qas_6_3.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 3;
load data concurrent local infile "qas_6_4.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 4;
load data concurrent local infile "qas_6_5.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 5;
load data concurrent local infile "qas_6_6.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 6, `fold_ind` = 6;
load data concurrent local infile "qas_7_1.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 1;
load data concurrent local infile "qas_7_2.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 2;
load data concurrent local infile "qas_7_3.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 3;
load data concurrent local infile "qas_7_4.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 4;
load data concurrent local infile "qas_7_5.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 5;
load data concurrent local infile "qas_7_6.csv" into table `report_top_hits_qas` fields terminated by ',' optionally enclosed by '"' lines terminated by '\n' ignore 1 lines (`v_ind`, `r_density`, `density`, `left_ind`, `right_ind`, `left_count`, `right_count`) set `radius_ind` = 7, `fold_ind` = 6; 
```