# BLUEPRINT / EPICO data loading script Data Loading Guide

At this point, you should be inside `"${HOME}/EPICO-data-loading-scripts` directory.

## Preparing a configuration profile

Before you can use any of the EPICO data loading scripts, we have to write a configuration profile, which must be based on [`epico-setup.ini` template file](/inab/EPICO-data-loading-scripts/blob/master/epico-setup.ini). This file contains several configuration sections, like the path to the used data model, EPICO database instance connection parameters, or URL patterns to fetch genomic features. And for the BLUEPRINT specific script, the configuration profile holds the paths to fetch the different metadata and data files. Most of these paths and URLs can contain key-surrounded placeholders, which take their values from the global annotations declared inside the model declared in the `main` section.

Next example is the file we used for 2016-08 BLUEPRINT data release, assuming Elasticsearch instance is running in the same machine, and it is listening to port 9200:

```ini
[main]
model=model/blueprint-model.xml

[mapper]
metadata-models=elasticsearch
loaders=elasticsearch
metadata-loaders=true
batch-size=20000
release=true

[gendoc]
template-dir=model/BLUEPRINT-doc-template
pdflatex=xelatex
#inline-terms-limit=20
#terms-limit=200
terms-limit=10000

[relational]
sql-dialect=mysql
#db=blueprint
db=blueprint_20150128
user=blue
pass=moon
host=localhost
#port=

[mongodb]
db=blueprint
host=127.0.0.1
port=27017
#user=
#pass=
#timeout=

[elasticsearch]
port=9200
nodes=127.0.0.1
#path_prefix=
#user=
#pass=
#use_https=
index_prefix=20160816_

[epico-loader]
ensembl-ftp-base-uri=ftp://ftp.ensembl.org/pub/release-{EnsemblVer}/mysql/homo_sapiens_core_{EnsemblVer}_{GRChVer}/
gencode-ftp-base-uri=ftp://ftp.sanger.ac.uk/pub/gencode/Gencode_human/release_{GENCODEVer}/
gencode-gtf=gencode.v{GENCODEVer}.annotation.gtf.gz
reactome-base-uri=http://www.reactome.org/download/archive/
reactome-bundle={ReactomeVer}.tgz
appris-base-uri=http://apprisws.bioinfo.cnio.es/pub/data/homo_sapiens/ens{EnsemblVer}.{APPRISRel}/

[dcc-loader]
protocol=ftp
host=ftp.ebi.ac.uk
#user=
#pass=
blueprint-rel=/pub/databases
index-path=blueprint/releases/20160816/homo_sapiens
public-index-file=20160816.data.index
egadatasets-path=blueprint/ega_dataset/2016-08
#metadata-protocol=
#metadata-host=
#metadata-user=
#metadata-pass=
#blueprint-metadata-rel=/
#metadata-index-path=
#data-index-file=
#exp2datasets-file=
#metadata-path=

[epico-api]
name=BLUEPRINT Release 2016-08
release=2016-08
backend=EPICO
```

Save this configuration in a file called `blueprint-setup-elasticsearch_20160816_public.ini`, for instance, as it is going to be used later.

## Data loading process

The data loading process is divided in two scripts, which are independent between them:

* The genomic features are fetched and parsed using `epico-feature-loader.pl` script. It stores the genomic features coordinates, along with their identifiers, symbols, synonyms, etc… into the database. The script takes as parameters the configuration profile and a directory where the fetched files from GRCh, EnsEMBL, GENCODE, APPRIS and Reactome sites are downloaded and cached.

  *WARNING*: This program can use more than 16GB of memory.
  
  ```bash
  perl epico-feature-loader.pl blueprint-setup-elasticsearch_20160816_public.ini "${HOME}"/cachedMetadata
  ```
  
* The BLUEPRINT project metadata and data are processed and stored using `blueprint-dcc-loader.pl` script. This script parses the public index from BLUEPRINT data releases, which is a tabular file with all the basic metadata about the donors, samples, experiments and analysis. From that information, the script also fetches the EGA/IHEC samples and experiments XML files related to the samples and experiments declared, in order to augment the gathered metadata. Also, the pipelines analysis results (in several formats) currently understood by EPICO data model are also processed and translated into the EPICO data model. Next sentence would load all the BLUEPRINT metadata and data understood by the loading script:

  ```bash
  perl blueprint-dcc-loader.pl blueprint-setup-elasticsearch_20160816_public.ini "${HOME}"/cachedMetadata
  ```

  As the data release layouts and formats used by the different epigenomic consortia usually do not match with the chosen by BLUEPRINT, loading metadata and data from other consortia could require writing a different script from scratch. There are several libraries in [libs](/inab/EPICO-data-loading-scripts/tree/master/libs) subdirectory, developed for `epico-feature-loader.pl` and `blueprint-dcc-loader.pl` scripts, which can be reused or taken as a reference implementation.