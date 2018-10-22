Phenotype layout (phenotype.csv) is following:

```csv
phen_ind,sex,phenotype
1,F,2
2,M,2
3,M,1
4,M,1
...
```

To compute adjusted P-values the following script should be run:

```Python
import sys
import MySQLdb
import subprocess
import csv

def readAdjValue():
    with open('out.csv') as f:
        reader = csv.reader(f)
	for row in reader:
	    return row[0]

def eraseOut():
    open('out.csv', 'w').close()

def file_len(fname):
    with open(fname) as f:
        for i, l in enumerate(f):
            pass
    return i + 1

g_pref = "/home/user/tmp/gtype-"
phenotype = "phenotype.csv"
from collections import namedtuple

mysqlinf = namedtuple("mysqlinf", "host port login password")
inf = mysqlinf(host = "127.0.0.1", port=3306, login = "root", password = "root")
db = MySQLdb.connect(host=inf.host, user=inf.login, passwd=inf.password, db="module_z")

cur = db.cursor()
cur.execute('select * from `report_top_hits_density`')
hits = cur.fetchall()

cnt = file_len(phenotype) - 1 

g_list = [];

for h in hits:
    cur.execute('select * from `genotypes` where ind >= ' + str(h[5]) + ' and ind <= ' + str(h[6]))
    g_name = g_pref + str(h[0]) + '-' + str(h[1]) + '-' + str(h[2]) + '.csv'
    ind = 1 
    g_list.append(g_name)
    sys.stdout.write(g_name)
    with open(g_name, 'w') as f:
    	for i in range(1, cnt + 1):
            f.write(',' + str(i))
    	    #sys.stdout.write(',' + str(i))
    	f.write('\n')
        #sys.stdout.write('---\n')
    	gtypes = cur.fetchall()
    	for g in gtypes:
       	    f.write(str(ind) + ',' + ','.join(g[1]) + '\n')
            #sys.stdout.write(str(ind) + ',' + '.'.join(g[0]) + '\n')
            ind += 1
    subprocess.call(['./RegionsMT-Release', '-C', phenotype, g_name, 'out.csv'])
    adj_p = str(readAdjValue())
    radius_ind = str(h[0])
    fold_ind = str(h[1])
    v_ind = str(h[2])
    sys.stdout.write('adj_p=' + adj_p + '; radius_ind=' + radius_ind + '; fold_ind=' + fold_ind + '; v_ind=' + v_ind+'\n')
    #sys.stdout.write('UPDATE report_top_hits_density SET adj_p=' + adj_p + ' WHERE (radius_ind=' + radius_ind + ' AND fold_ind=' + fold_ind + ' AND v_ind=' + v_ind + ')')
    cur.execute("""
	UPDATE `report_top_hits_density` 
	SET adj_p=%s 
	WHERE (radius_ind=%s AND fold_ind=%s AND v_ind=%s)
    """, (adj_p, radius_ind, fold_ind, v_ind))
    db.commit()
    eraseOut()
```