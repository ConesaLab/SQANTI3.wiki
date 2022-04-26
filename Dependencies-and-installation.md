* <a href="#Prerequisites"> Prerequisites
* <a href="#install">Setting up SQANTI3</a>
   
<a name="Prerequisites"/>

## Prerequisites

* Perl
* Minimap2 
* Python (3.7)
* kallisto
* STAR

### Python-related libraries

* pysam
* pybedtools
* psutil
* pandas
* bx-python
* BioPython
* BCBioGFF
* [cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step#install)

### R-related libraries

* R (>= 3.4.0)
* R packages (for `sqanti3_qc.py`): ggplot2, scales, reshape, gridExtra, grid, dplyr, NOISeq, ggplotify, markdown

### External scripts

* We have downloaded gtfToGenePred from [UCSC utilities](https://hgdownload.soe.ucsc.edu/admin/exe/) and gave execution permissions, so it is no longer necessary to do it after downloading SQANTI3.


<a name="install"/>

## Installing dependencies

We recommend using Anaconda to substantially facilitate installation of all Python dependencies. 
Probably you already have Anaconda installed because you use 
[BioConda IsoSeq(3)](https://github.com/PacificBiosciences/IsoSeq) 
or [cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step). 
Please, follow the steps here to ensure an error-free installation. 
All the dependencies will be installed automatically in a conda environment, 
except for cDNA_Cupcake (more details in step 5). 
The installation will be done just once. When the environment has been entirely built, 
you just need to activate the conda environment of SQANTI3 and run it!

(0)  Make sure you have installed Anaconda and it is updated. 
Find here the generic Anaconda installation for [Linux environment](http://docs.continuum.io/anaconda/install/#linux-install). 
Currently only Linux environments are supported.

```
export PATH=$HOME/anacondaPy37/bin:$PATH
conda -V
conda update conda
```

(1)  Download the [latest stable SQANTI3 release](https://github.com/ConesaLab/SQANTI3/archive/refs/tags/v4.2.tar.gz). As of April 12th 2022, the **current version is v.4.3**.

```
## For general users
wget https://github.com/ConesaLab/SQANTI3/archive/refs/tags/v4.3.tar.gz
tar -xvf v4.3.tar.gz
```

If you have intentions of contributing to the development of SQANTI3, please clone the developer version. 
This option is **NOT** recommended for general users.

```
## For developers
 git clone https://github.com/ConesaLab/SQANTI3.git
```

(2) Move into the SQANTI3 folder and create a virtual environment with all the Python packages 
required for installation by running the `SQANTI3.conda_env.yml` script that you can find in the main folder. 
This script contains all the information necessary to install the required dependencies. 
Type `y` to agree to the interactive questions. You can change the name of the environment by using `-n` option. 
By default, the name of the environment will be **SQANTI3.env**.

```
cd SQANTI3
conda env create -f SQANTI3.conda_env.yml
source activate SQANTI3.env
```

(3) Once you have activated the virtual environment, you should see your prompt changing to something like this:

```
(SQANTI3.env)$
```

(4) You also need to install [gtfToGenePred](https://bioconda.github.io/recipes/ucsc-gtftogenepred/README.html) 
that seems to have some issues with Python 3.7 (or openssl) when installed though conda. 
At this point, the easiest solution is to download it from [UCSC Download Page](http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/) 
and add it to the `SQANTI3/utilities` folder (and give it execute permissions) or to your `PATH` variable. For Linux, users we have already done that for you, you can skip this step. If you are planning to run SQANTI3 in a mac machine, please remove the `utilities/gtfToGenePred` script and download the mac version from [here](https://hgdownload.soe.ucsc.edu/admin/exe/macOSX.x86_64/).

```
wget http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/gtfToGenePred -P <path_to>/SQANTI3/utilities/
chmod +x <path_to>/SQANTI3/utilities/gtfToGenePred 
```

(5) If you don't already have [cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step#install) installed, you can do that now. First, check that you have already activated the `SQANTI3.env` environment and then proceed with the following commands:

```
(SQANTI3.env)$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
(SQANTI3.env)$ cd cDNA_Cupcake
(SQANTI3.env)$ python setup.py build
(SQANTI3.env)$ python setup.py install
```

No installation for SQANTI3 itself is required. The scripts can be run directly.


