# Instructions for creating and maintaining Minus80 database  

## Setup  

First download and install miniconda:  

```bash  
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh  
# Accept defaults...
bash Miniconda3-latest-Linux-x86_64.sh 
rm Miniconda3-latest-Linux-x86_64.sh
```

Create a miniconda environment for the stable LocusPocus release:  

```bash  
conda create -n locuspocus python=3 pip
conda activate locuspocus  
module load gcc
pip install locuspocus  
```  

You may some messages about your PATH, follow these. 

```bash
ssh lab
conda create -n locuspocus python=3 pip
conda activate locuspocus  
pip install locuspocus
#https://github.com/LinkageIO/Minus80/issues/3 to install a required unicode library.  
export BASE=/home/hirschc1/broha006/miniconda3/envs/locuspocus/
cd $BASE
wget http://archive.ubuntu.com/ubuntu/pool/main/i/icu/icu_4.8.1.1.orig.tar.gz
tar xzf icu_4.8.1.1.orig.tar.gz
rm -rf icu_4.8.1.1.orig.tar.gz
cd icu/source
./configure --prefix=$BASE
make
make install
cd $BASE
rm -rf icu

# I had some weird assembly errors trying to install bcolz via pip, so I ended up installing via conda  
conda install bcolz
#I was still getting a libcu.54 error from the apsw. I tried re-installing apsw using pip: 
pip install --user https://github.com/rogerbinns/apsw/releases/download/3.23.1-r1/apsw-3.23.1-r1.zip \
--global-option=fetch --global-option=--version --global-option=3.23.1 --global-option=--all \
--global-option=build --global-option=--enable-all-extensions
# This seemed to do the trick, the issue is possibly that apsw needs to be installed after icu. 
# I also had a message about msgpack not being installed, which I also did through conda  
conda install msgpack 
```

## Install HirschLab Fork

The steps you just took, were to install the stable version of locuspocus, which you may want to use from time to time. 
I (AB), have written some code that slightly modifies the stable version of locuspocus to do certain things. I will make pull requests to locuspocus so they can be incorporated but there is no guarantee that all of my changes will make it into the stable release since that decision is at the original authors discretion. For this reason, you will need to clone my forked version of the original repository which you can using the following code:    

```bash 
cd software # or some other dir where you put code  
git clone 
cd LocusPocus
conda install bcolz
python setup.py install
# Add these to your python path to python can find them  
export PYTHONPATH=/home/hirschc1/broha006/LocusPocus:/home/hirschc1/broha006/Minus80  
```

## Installation

Make sure you are on lab node and not mesabi before installing.



## Make database

```python
python3
from Loci import Loci
ph207 = Loci("PH207", basedir="/home/maize/shared/databases/minus80")
b73 = Loci("B73",basedir="/home/maize/shared/databases/minus80")
w22 = Loci("W22", basedir="/home/maize/shared/databases/minus80")
phb47 = Loci("PHB47", basedir="/home/maize/shared/databases/minus80")
```  

***  

## Adding GFF  

Default Parameters:  `locus_feature='gene'`, `ID_attr='ID'`, `attr_split='='`  

**Genes**  

```python
python3
from Loci import Loci
b73.add_gff('/home/maize/shared/databases/genomes/Zea_mays/B73/Zea_mays.AGPv4.33.gff3')  
ph207.add_gff('/home/maize/shared/databases/genomes/Zea_mays/PH207/ZmaysPH207_443_v1.1.gene_exons.gff3')  
w22.add_gff('/home/maize/shared/databases/genomes/Zea_mays/W22/zea_maysw22_core_fixchr.gff')  
phb47.add_gff('/home/maize/shared/databases/genomes/Zea_mays/PHB47/Zmaysvar.PHB47v1.1.gene_exons.gff3')  
```  

*Note:* I modified the GFF files to strip off any 'chr' part of the name before importing  

**Transposable_elements**  

This requires modifying the TE GFF files a bit.

We should modify the field of the GFF file to be *'transposable_element'*  

If you want to add meta information for the attributes, you should also add this information to the meta field in the GFF.  

Example:  
  * `chr1    LTRharvest      transposable_element    58453   67979   .       +       .       ID=RLC00002Zm00004b00002;Class=LTR_retrotransposon`  

Here is a stupid script that will do something like this:  

```perl   
#!/usr/bin/perl -w
use strict;
while ( my $line = <> ) {
    chomp $line;
    if ( $line =~ /^#/ ) {
        print "$line\n";
        next;
    }

    my @fields = split '\t', $line;

    my $class = ';Class=' . $fields[2];
    $fields[-1] = $fields[-1] . $class;
    $fields[2] = 'transposable_element';

    my $i = 0;
    map { print $_ . ( $i == $#fields ? "\n" : "\t") ; $i++ } @fields;
}
exit 0;
```

So for PH207 the final step would look like this:  

```python  
from Loci import Loci
b73.add_gff('/home/hirschc1/shared/projects/te-expr/data/B73v4_structural_filtered_newTIRID_detectMITE_noSINEdup.Feb92017.noDepreciatedSolos.noproblemhelitrons.gff3', locus_feature='transposable_element')
ph207.add_gff('/home/hirschc1/shared/projects/te-expr/data/PH207.maximalTEset.prelimForSarah.ab.gff3', locus_feature='transposable_element')
w22.add_gff('/home/hirschc1/shared/projects/te-expr/data/W22.allTE.withSolo_10Jan18.gff3', locus_feature='transposable_element')
```  

You should see a message like this if everything worked:  
`2018-05-10 13:01:21,708 Loci         INFO     Adding 117071 Loci info to database`  

**Chromosomes**  

For a few scripts, namely `get-flanks.py`, I wan't to know when the chromosome ends and for this purpose it's helpful to add chromsomes and contigs into the minus80.  

```python  
b73.add_gff('/home/maize/shared/databases/genomes/Zea_mays/B73/Zea_mays.AGPv4.33.gff3', locus_feature="chromosome")
b73.add_gff('/home/maize/shared/databases/genomes/Zea_mays/B73/Zea_mays.AGPv4.33.gff3', locus_feature="contig")
```

***  

### Homologs  

Ok, for this I assume that you have already constructed gene key files for all of the genotypes of interest.

In general these have the following fields:  
  * queryChr  
  * queryStart  
  * queryEnd  
  * queryGene  
  * subjChr  
  * subjStart  
  * subjEnd  
  * subjGene  
  * evidence (SynMap, Last+Mummer, etc.)  
  * status (one-to-one, one-to-many, etc.)  

Next, you need to compile these gene-keys into a single flat file every time something is updated.  

I wrote a simple python script to do this:  

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""Usage:
    compile_homologs.py --key <arg>... (--output <arg>)

    -k KEY --key KEY             homologus gene key file
    -o OUTPUT --output OUTPUT    output file name

    Used to compile all homologous genes into a single file
"""
import sys
from docopt import docopt
from collections import defaultdict


def guessGenotype(gene):
    if gene[0:8] == "Zm00001d" or gene[0:7] == "GRMZM5G":
        genotype = "B73"
    elif gene[0:8] == "Zm00008a":
        genotype = "PH207"
    elif gene[0:8] == "Zm00004b":
        genotype = "W22"
    elif gene[0:8] == "ZePHBv11":
        genotype = "PHB47"
    else:
        sys.exit("Couldn't identify genotype", gene)
    return genotype

def getHomologs(keyfiles):
    lookup = defaultdict( lambda: defaultdict(list) )
    for keyfile in keyfiles:
        with open(keyfile) as k:
            for line in k:
                fields = line.strip().split('\t')
                query = fields[3]
                subj = fields[7]
                queryGeno = guessGenotype(query)
                subjGeno = guessGenotype(subj)

                lookup[queryGeno][query].append((subj, subjGeno))
                lookup[subjGeno][subj].append((query, queryGeno))
    return lookup

def main():
    args = docopt(__doc__)

    homolog_lookup = getHomologs(args['--key'])
    with open(args['--output'], "w") as o:
        for query_genotype in homolog_lookup:
            for query_gene in homolog_lookup[query_genotype]:
                for subj_gene, subj_genotype in homolog_lookup[query_genotype][query_gene]:
                    o.write("{}\t{}\t{}\t{}\n".format(query_genotype, query_gene, subj_genotype, subj_gene))

if __name__ == '__main__':
    main()
```  

This script will produce the following file: `maize_homolog_key_2018-05-10.tsv`  

Run it like this:  
```  
python3 munge/compile_homologs.py \
  --key /home/maize/shared/resources/gene-keys/B73-PH207_gene-key-parsed.txt \
  --key /home/maize/shared/resources/gene-keys/B73-W22_GeneKey.txt \
  --key /home/maize/shared/resources/gene-keys/w22-ph207_gene-key.txt \
  --key /home/maize/shared/resources/gene-keys/b73-phb47_gene-key.txt \
  --output data/maize_homolog_key_2018-05-10.tsv  
```

Now, you will need to repeat this step for each genome in the Minus80:  

```python  
b73.add_homologs('/home/hirschc1/shared/projects/te-expr/maize_homolog_key_2018-05-10.tsv', sep="\t", locus_col=1, skip_cols=0)
w22.add_homologs('/home/hirschc1/shared/projects/te-expr/maize_homolog_key_2018-05-10.tsv', sep="\t", locus_col=1, skip_cols=0)
ph207.add_homologs('/home/hirschc1/shared/projects/te-expr/maize_homolog_key_2018-05-10.tsv', sep="\t", locus_col=1, skip_cols=0)
phb47.add_homologs('/home/hirschc1/shared/projects/te-expr/maize_homolog_key_2018-05-10.tsv', sep="\t", locus_col=1, skip_cols=0)
```  

***  

### Feature order  

Another useful thing to add to all features is the order of the feature along the chromosome.  

You will need to explicitly do this after importing the GFFs.  

There are two ways to do this:
  1. Feature order - so this is the order with respect to the feature (geneA is 1, geneB is 2, etc.)  
  2. Global order - this is the overall order of every type of feature.  

```python  
w22.update_chr_order(feature='gene', scope='feature')
w22.update_chr_order(scope='global')
b73.update_chr_order(feature='gene', scope='feature')
b73.update_chr_order(scope='global')
phb47.update_chr_order(feature='gene', scope='feature')
phb47.update_chr_order(scope='global')
ph207.update_chr_order(feature='gene', scope='feature')
ph207.update_chr_order(scope='global')
```  

***  
