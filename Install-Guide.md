# BLUEPRINT / EPICO data loading scripts Installation Guide (release 20160819)
## Prerequisites
In order to install and use BLUEPRINT / EPICO data loading scripts in a computer, next development tools are needed:

* Perl 5.16 or newer (version 5.20 is recommended), and its development headers
* git
* gcc
* make
* libxml2, and its development headers

If the destination computer uses Ubuntu, next command line must be run through `sudo` or as root user in order to install the tools and libraries:

```bash
apt-get install build-essential perl libperl-dev git libxml2-dev
```

## Downloading the backend libraries and data loading tools

First of all, for the database preparation and deployment you need to have a working copy of the [Bioinformatic Pantry Schema tools](/inab/BP-Schema-tools), a copy of the [EPICO data model](/inab/EPICO-data-model) and a working copy of the [EPICO data loading scripts](/inab/EPICO-data-loading-scripts). You can get them all at once using command line `git` from the account where the data loading scripts are going to be used:

```bash
cd "${HOME}"
git clone -b 20160819 --recurse-submodules https://github.com/inab/EPICO-data-loading-scripts.git
```

## Installing BP-Schema tools dependencies
The subdirectory `EPICO-data-loading-scripts/model/schema+tools` contains the Bioinformatic Pantry Schema tools and libraries. These tools are written in Perl, so you need to have installed both Perl and all the modules needed by BP-Schema-tools. The updated list of needed Perl libraries is available [here](/inab/BP-Schema-tools/blob/master/INSTALL.md). Many of the modules could already be included in your standard Perl installation. This guide explains how to install them using `cpan`.

If it is the first time we are running `cpan`, we are setting it up from a shell:

```bash
# Autoconfiguration for CPAN
(echo y;echo o conf prerequisites_policy follow;echo o conf commit)|cpan
export PERL_LOCAL_LIB_ROOT="$PERL_LOCAL_LIB_ROOT:${HOME}/perl5";
export PERL_MB_OPT="--install_base ${HOME}/perl5";
export PERL_MM_OPT="INSTALL_BASE="${HOME}"/perl5";
export PERL5LIB="${HOME}/perl5/lib/perl5:$PERL5LIB";
export PATH="${HOME}/perl5/bin:$PATH";
export NO_NETWORK_TESTING=n
```

Once it has finished, we are installing the main Perl modules used by the core of BP Schema tools:

```bash
cpan -i Archive::Zip boolean DateTime::Format::ISO8601 Digest::SHA1 Encode File::Basename File::Copy File::Spec File::Temp File::Which IO::File Log::Log4perl XML::LibXML URI Config::IniFiles JSON Sys::CPU
```

BP Schema tools includes several storage backends. As you are mostly going to use the [Elasticsearch](https://www.elastic.co/) storage backend, the next sentence, which installs additional Perl modules, is also needed:

```bash
cpan -i Search::Elasticsearch Tie::IxHash
```

After these steps, you can check whether you have all the needed dependencies in place just running:

```bash
cd "${HOME}"/EPICO-data-loading-scripts/model/schema+tools
perl -c model-signer.pl
perl -c model-mapper.pl
```

## The EPICO data model

The subdirectory `EPICO-data-loading-scripts/model` contains the EPICO data model itself (file [blueprint-model.xml](/inab/EPICO-data-model/blob/master/blueprint-model.xml)), all the controlled vocabularies and ontologies taken into account (subdirectory [cv](/inab/EPICO-data-model/blob/master/cv/)) and several tools to manage newer versions of several key controlled vocabularies (all the *.pl scripts). The blueprint-model.xml follows the [XML schema](/inab/BP-Schema-tools/blob/master/lib/BP/bp-schema.xsd) from BP-Schema-tools. If you open it, you will find several sections:

* The project name is specified at the attribute `project` from `dcc-schema` root element, and the metadata itself contains annotations which are later used along the document.
* The `metadata` element contains, for instance, the versions of Reactome, GENCODE, EnsEMBL, etc… to be downloaded using the different management tools.
* The `cv-declarations` element contains the definition of the different controlled vocabularies and ontologies to be used in the definition of the data model as such. Each controlled vocabulary or ontology either must be inline in the data model or must have a file at the `cv` subdirectory, in OWL, OBO or custom tabular format.
* The `concept-types` and `concept-domain` elements contain the data model definition, in the form of `concept-type` and `concept` elements where the different columns are described. Each column is described by its name, its data type and its restrictions.

You can generate the documentation about the data model using either program `model-doc-generator.pl` or program `model-mapper.pl` from `EPICO-data-loading-scripts/model/schema+tools`. These tools depend on a working installation of graphviz, dot2tex, TeXLive with XeLaTeX and pdfLaTeX enabled, and several LaTeX packages. All the additional dependencies are detailed in [INSTALL.md](/inab/BP-Schema-tools/blob/master/INSTALL.md) document, previously referenced.

## The EPICO data loading scripts

The EPICO data loading scripts at `EPICO-data-loading-scripts` directory fetch the external files which contain the metadata and data to be inserted. These scripts are `epico-feature-loader.pl`, which is generic to the EPICO data model, and `blueprint-dcc-loader.pl`, which has been tailored to BLUEPRINT data release formats and infrastructure. Several libraries in [libs/BP/DCCLoader](/inab/EPICO-data-loading-scripts/tree/master/libs/BP/DCCLoader) subdirectory can be more or less reused for other projects, as they are focused on specific formats from common bioinformatic programs, like MACS or Star/RSEM.

The data sources used by these scripts are both third party places like [EnsEMBL](http://www.ensembl.org/), [GENCODE](http://www.gencodegenes.org/), [Reactome](http://www.reactome.org/), [NCBI](https://www.ncbi.nlm.nih.gov/), etc… and the project specific ones (in this case, [BLUEPRINT](http://dcc.blueprint-epigenome.eu/)). These scripts parse the fetched files, extract the relevant pieces of information and integrate them in the data structures which are inserted into the database.

* The first step in order to use the scripts is assuring you have installed all the Perl dependencies they have, which are the ones from [BP-Schema-tools](/inab/BP-Schema-tools/blob/master/INSTALL.md) plus a few more detailed [here](/inab/EPICO-data-loading-scripts/blob/master/INSTALL.md).

  ```bash
  cpan -i Config::IniFiles Net::FTP::AutoReconnect Set::Scalar SQL::Statement
  ```

  You can check they were properly installed using next sentences:

  ```bash
  cd "${HOME}"/EPICO-data-loading-scripts
  perl -c epico-feature-loader.pl
  perl -c blueprint-dcc-loader.pl
  ```

* You have to install Elasticsearch (versions 1.7.x and 2.3.x were tested), and set up a pristine Elasticsearch instance, which will be the EPICO database instance. This instance is where all the metadata and data are going to be stored, and it will be listening at 9200 port with Elasticsearch default configuration. Once the instance is working, write down the machine’s host name or IP and Elasticsearch port, as it is needed in the next step.

  The instance should have `http.compression` parameter set to `true` in its `elasticsearch.yml` configuration file, so query results are compressed before being sent, in order to speed up the network transfers.

Once at this point, we have to setup a configuration profile and run the programs, which is explained in the [Data Loading Guide](Data-Loading-Guide).