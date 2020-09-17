# Data management pages

## Data upload page

### Targets:
- [x] allow user to upload his files and observe uploading status;
- [ ] allow user to delete uploaded files. _**Important:** user should have an ability to immediately remove mistakenly uploaded data;_
- [ ] allow user to return to the upload page and to upload more data;
- [ ] show all of the uploaded files to user, so that he should not remember which file he uploaded recently. _**Do not allow user to upload the same file twice.**_
- [ ] uploaded files should be available from the different modules once uploaded at least during current session. Thus uploaded files should be stored in the directory associated with user, and possibly removed after the user logout. Files to be processed should be copied to the module specific directory. 

### Page layout:
![](https://raw.githubusercontent.com/DobzhanskyCenterSPBU/gwatch/master/wiki/Page01-Upload.png)

### Caveats:
Keep in mind that user file names may contain whitespaces and other critical to `bash` or `make` characters. Thus, _**these names at no means should appear in auto-generated scripts,**_ unless properly escaped. The perfect solution would be to rename file with a hash string of the old file name, however this would require additional level of bookkeeping. _We believe that current implementation provides sufficient level of escaping._

## Data classification  page

### Targets:
- [ ] Perform automatic classification of uploaded data;
- [ ] Allow user to alter types of uploaded data;
- [ ] Restrict available computational pipelines by the uploaded data classification and selection;
- [ ] Display all available pipelines for the various combinations of selected input data, e. g. if user uploaded multiple sets of plink files or vcf files.

### Page layout:
![](https://raw.githubusercontent.com/DobzhanskyCenterSPBU/gwatch/master/wiki/Page02-Classification.png)

### Caveats:
Classification should be proceeded with external scripts that should carefully inspect uploaded data. Scripts should not rely on filenames and extensions and should perform file analysis driven by its contents.

## Pipeline selection

### Targets:
- [x] allow user to select and configure **one** of (possibly many) instances of basic computation flows (plink ± long, vcf ± long, long);
- [ ] filter out computational flows not suitable for uploaded data.

### Page layout:

Basic panel with radio buttons with available pipelines. This panel may be integrated to the previous page and should be updated when the user selection or classification is changed:

![](https://raw.githubusercontent.com/DobzhanskyCenterSPBU/gwatch/master/wiki/Page03-Pipeline.png)

## Test constructor — TBD