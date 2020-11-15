### Purpose:

* Test on Ceres & Atlas

## Installation

Git clone and print help statement.

```
ml nextflow
git clone https://github.com/isugifNF/assemblyStats.git
cd assemblyStats
git checkout busco4

nextflow run main.nf --help

#> N E X T F L O W  ~  version 20.07.1
#> Launching `main.nf` [magical_allen] - revision: af24e0e991
#> ----------------------------------------------------
#>                                 \\---------//       
#>   ___  ___        _   ___  ___    \\-----//        
#>    |  (___  |  | / _   |   |_       \-//         
#>   _|_  ___) |__| \_/  _|_  |        // \        
#>                                   //-----\\       
#>                                 //---------\\       
#>   isugifNF/assemblyStats  v1.0.0       
#> ----------------------------------------------------
#> Usage:
#>   The typical command for running the pipeline are as follows:
#> 
#>   nextflow run isugifNF/assemblyStats --genomes "*fasta" --outdir newStats3 --threads 16 --options "-l eukaryota_odb10" -profile condo,singularity
#>   nextflow run isugifNF/assemblyStats --genomes "*fasta" --outdir newStats3 --threads 16 --options "-l mollusca_odb10" -profile condo,singularity --buscoOnly

#>   Mandatory arguments:
#> 
#>   --genomes                      genome assembly fasta files to run stats on. (./data/*.fasta)
#>   -profile singularity           as of now, this workflow only works using singularity and requires this profile [be sure singularity is in your path]
#> 
#>   Optional arguments:
#>   --outdir                       Output directory to place final output
#>   --threads                      Number of CPUs to use during the NanoPlot job [16]
#>   --queueSize                    Maximum number of jobs to be queued [18]
#>   --options                      ["--auto-lineage"], you may also consider  "--auto-lineage-prok","--auto-lineage-euk",""-l eukaryota_odb10"
#>   --listDatasets                 Display the list of available BUSCO lineage datasets to use in --options pipeline parameter.
#>   --buscoOnly                      When you just want to run a different lineage and not rerun the assemblathon stats
#>   --help                         This usage statement.
```

The program dependencies are provided as singularity containers (see top of `main.nf`).

## Running the Pipeline

Attempt a small test run

```
nextflow run main.nf \
  --genomes "*fasta" \
  --outdir newStats3 \
  --threads 16 \
  --options "-l eukaryota_odb10" \
  -profile condo,singularity \
  -resume

#> N E X T F L O W  ~  version 20.07.1
#> Launching `main.nf` [exotic_roentgen] - revision: af24e0e991
#> executor >  slurm (4)
#> executor >  slurm (4)
#> [-        ] process > runBUSCOlist             -
#> [8d/2809a7] process > runAssemblyStats (1)     [100%] 1 of 1 ✔
#> [74/49c5ad] process > runAssemblathonStats (1) [100%] 1 of 1 ✔
#> [e3/64372e] process > setupBUSCO               [100%] 1 of 1 ✔
#> [c3/c3fe1a] process > runBUSCO (1)             [100%] 1 of 1, failed: 1 ✘
#> Error executing process > 'runBUSCO (1)'
#> 
#> Caused by:
#>   Missing output file(s) `headtest/short_summary.specific.*.txt` expected by process `runBUSCO (1)`
#> 
#> Command executed:
#> 
#>   busco     -o headtest     -i headtest.fasta     -l eukaryota_odb10     -m genome     -c 16     -f
#> 
#> Command exit status:
#>   0
#> 
#> Command output:
#>   INFO:	***** Start a BUSCO v4.1.2 analysis, current time: 10/29/2020 13:01:04 *****
#>   INFO:	Configuring BUSCO with /busco/config/config.ini
#>   INFO:	Mode is genome
#>   INFO:	Input file is headtest.fasta
#>   INFO:	Downloading information on latest versions of BUSCO data...
#>   INFO:	Downloading file 'https://busco-data.ezlab.org/v4/data/lineages/eukaryota_odb10.2020-09-10.tar.gz'
#>   INFO:	Decompressing file '/local/bgfs/jennifer.chang/5231325/nxf.ilx7jjEAA4/busco_downloads/lineages/eukaryota_odb10.tar.gz'
#>   INFO:	Running BUSCO using lineage dataset eukaryota_odb10 (eukaryota, 2020-09-10)
#>   INFO:	Running 1 job(s) on makeblastdb, starting at 10/29/2020 13:01:18
#>   INFO:	Creating BLAST database with input file
#>   INFO:	[makeblastdb]ST 1 of 1 task(s) completed
#>   INFO:	Running a BLAST search for BUSCOs against created database
#>   INFO:	Running 1 job(s) on tblastn, starting at 10/29/2020 13:01:18
#>   INFO:	[tblastn]ugustus1 of 1 task(s) completed
#>   INFO:	Running Augustus gene predictor on BLAST search results.
#>   INFO:NRunning Augustus prediction using fly as species:
#>   WARNING:tractiNo jobs to run on augustus
#>   INFO:	Extracting predicted proteins...
#> 
#> Command error:
#>   ERROR:	Augustus did not recognize any genes matching the dataset eukaryota_odb10 in the input file. If this is unexpected, check your input file and your installation of Augustus
#>   
#>   ERROR:	BUSCO analysis failed !
#>   ERROR:	Check the logs, read the user guide, and check the BUSCO issue board on https://gitlab.com/ezlab/busco/issues
#> 
#> Work dir:
#>   /lustre/project/isu_gif_vrsc/jenchang/github/assemblyStats/work/c3/c3fe1a42075aff7fd54c15fc5e3b3f
#> 
#> Tip: view the complete command output by changing to the process work dir and entering the command `cat .command.out`
```

To view the files that were generated before the error.

```
find newStats3/

#> newStat3
#> newStat3/assemblyStats
#> newStat3/assemblyStats/headtest.assemblyStats
#> newStat3/assemblathonStats
#> newStat3/assemblathonStats/headtest.assemblathonStats
#> newStat3/report.html
#> newStat3/config
#> newStat3/timeline.html
```


Start debugging and tuning for Ceres...

## Pick an appropriate database

The pipeline can list the BUSCO datasets using: 

```
nextflow run main.nf \
  --listDatasets \
  -profile ceres,singularity
```

<details><summary>See BUSCO datasets</summary>

```
N E X T F L O W  ~  version 20.07.1
Launching `main.nf` [determined_jepsen] - revision: af24e0e991
executor >  slurm (1)
[55/1fbdb6] process > runBUSCOlist [  0%] 0 of 1
INFO:	Downloading information on latest versions of BUSCO data...
INFO:	Downloading file 'https://busco-data.ezlab.org/v4/data/information/lineages_list.2019-11-27.txt.tar.gz'
INFO:	Decompressing file '/local/bgfs/jennifer.chang/5231316/nxf.yWApxXU1oi/busco_downloads/information/lineages_list.2019-11-27.txt.tar.gz'

################################################

Datasets available to be used with BUSCOv4 as of 2019/11/27:

 bacteria_odb10
     - acidobacteria_odb10
     - actinobacteria_phylum_odb10
         - actinobacteria_class_odb10
             - corynebacteriales_odb10
             - micrococcales_odb10
             - propionibacteriales_odb10
             - streptomycetales_odb10
             - streptosporangiales_odb10
         - coriobacteriia_odb10
             - coriobacteriales_odb10
     - aquificae_odb10
     - bacteroidetes-chlorobi_group_odb10
         - bacteroidetes_odb10
             - bacteroidia_odb10
                 - bacteroidales_odb10
             - cytophagia_odb10
                 - cytophagales_odb10
             - flavobacteriia_odb10
                 - flavobacteriales_odb10
             - sphingobacteriia_odb10
         - chlorobi_odb10
     - chlamydiae_odb10
     - chloroflexi_odb10
     - cyanobacteria_odb10
         - chroococcales_odb10
         - nostocales_odb10
         - oscillatoriales_odb10
         - synechococcales_odb10
     - firmicutes_odb10
         - bacilli_odb10
             - bacillales_odb10
             - lactobacillales_odb10
         - clostridia_odb10
             - clostridiales_odb10
             - thermoanaerobacterales_odb10
         - selenomonadales_odb10
         - tissierellia_odb10
             - tissierellales_odb10
     - fusobacteria_odb10
         - fusobacteriales_odb10
     - planctomycetes_odb10
     - proteobacteria_odb10
         - alphaproteobacteria_odb10
             - rhizobiales_odb10
                 - rhizobium-agrobacterium_group_odb10
             - rhodobacterales_odb10
             - rhodospirillales_odb10
             - rickettsiales_odb10
             - sphingomonadales_odb10
         - betaproteobacteria_odb10
             - burkholderiales_odb10
             - neisseriales_odb10
             - nitrosomonadales_odb10
         - delta-epsilon-subdivisions_odb10
             - deltaproteobacteria_odb10
                 - desulfobacterales_odb10
                 - desulfovibrionales_odb10
                 - desulfuromonadales_odb10
             - epsilonproteobacteria_odb10
                 - campylobacterales_odb10
         - gammaproteobacteria_odb10
             - alteromonadales_odb10
             - cellvibrionales_odb10
             - chromatiales_odb10
             - enterobacterales_odb10
             - legionellales_odb10
             - oceanospirillales_odb10
             - pasteurellales_odb10
             - pseudomonadales_odb10
             - thiotrichales_odb10
             - vibrionales_odb10
             - xanthomonadales_odb10
     - spirochaetes_odb10
         - spirochaetia_odb10
             - spirochaetales_odb10
     - synergistetes_odb10
     - tenericutes_odb10
         - mollicutes_odb10
             - entomoplasmatales_odb10
             - mycoplasmatales_odb10
     - thermotogae_odb10
     - verrucomicrobia_odb10
 archaea_odb10
     - thaumarchaeota_odb10
     - thermoprotei_odb10
         - thermoproteales_odb10
         - sulfolobales_odb10
         - desulfurococcales_odb10
     - euryarchaeota_odb10
         - thermoplasmata_odb10
         - methanococcales_odb10
         - methanobacteria_odb10
         - methanomicrobia_odb10
             - methanomicrobiales_odb10
         - halobacteria_odb10
             - halobacteriales_odb10
             - natrialbales_odb10
             - haloferacales_odb10
 eukaryota_odb10
     - alveolata_odb10
         - apicomplexa_odb10
             - aconoidasida_odb10
                 - plasmodium_odb10
             - coccidia_odb10
     - euglenozoa_odb10
     - fungi_odb10
         - ascomycota_odb10
             - dothideomycetes_odb10
                 - capnodiales_odb10
                 - pleosporales_odb10
             - eurotiomycetes_odb10
                 - chaetothyriales_odb10
                 - eurotiales_odb10
                 - onygenales_odb10
             - leotiomycetes_odb10
                 - helotiales_odb10
             - saccharomycetes_odb10
             - sordariomycetes_odb10
                 - glomerellales_odb10
                 - hypocreales_odb10
         - basidiomycota_odb10
             - agaricomycetes_odb10
                 - agaricales_odb10
                 - boletales_odb10
                 - polyporales_odb10
             - tremellomycetes_odb10
         - microsporidia_odb10
         - mucoromycota_odb10
             - mucorales_odb10
     - metazoa_odb10
         - arthropoda_odb10
             - arachnida_odb10
             - insecta_odb10
                 - endopterygota_odb10
                     - diptera_odb10
                     - hymenoptera_odb10
                     - lepidoptera_odb10
                 - hemiptera_odb10
         - mollusca_odb10
         - nematoda_odb10
         - vertebrata_odb10
             - actinopterygii_odb10
                 - cyprinodontiformes_odb10
             - tetrapoda_odb10
                 - mammalia_odb10
                     - eutheria_odb10
                         - euarchontoglires_odb10
                             - glires_odb10
                             - primates_odb10
                         - laurasiatheria_odb10
                             - carnivora_odb10
                             - cetartiodactyla_odb10
                 - sauropsida_odb10
                     - aves_odb10
                         - passeriformes_odb10
     - stramenopiles_odb10
     - viridiplantae_odb10
         - chlorophyta_odb10
         - embryophyta_odb10
             - liliopsida_odb10
                 - poales_odb10
             - eudicots_odb10
                 - brassicales_odb10
                 - fabales_odb10
                 - solanales_odb10
executor >  slurm (1)
[55/1fbdb6] process > runBUSCOlist [100%] 1 of 1 ✔
```

</details>

Notice that `eukaryota_odb10` which was in the example is listed. The AUGUSTUS error is because `headtest.fasta` is too short, will need to find a genome, maybe arabidopsis an rerun with appropriate database.

## Pick an appropriate genome to test

Maybe arabidopsis... although I have a vague memory that this is a large dataset.

Check NCBI for assembled genomes, sorted by size. Pick something of reasonable quality and small size.

* [List of genomes by eukaryotic organism](https://www.ncbi.nlm.nih.gov/genome/browse#!/eukaryotes/)

Fetch dataset, from the arabidopsis genome mentioned in the Bioinformatic workbook: [RNA-Seq Data Analysis](https://bioinformaticsworkbook.org/dataAnalysis/RNA-Seq/RNA-SeqIntro/RNAseq-using-a-genome.html#gsc.tab=0)

```
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/735/GCF_000001735.4_TAIR10.1/GCF_000001735.4_TAIR10.1_genomic.fna.gz
gzip -d GCF_000001735.4_TAIR10.1_genomic.fna.gz 
```
## Rerun with Arabidopsis 

Run the following on Ceres... I already had a busco_download folder from earlier debug attempts.

```
nextflow run main.nf \
  --genomes "GCF_000001735.4_TAIR10.1_genomic.fna" \
  --outdir arabStat \
  --threads 16 \
  --options "-l eukaryota_odb10" \
  -profile ceres,singularity \
  -resume
```

Although `viridiplantae_odb10` is probably more appropriate.

See arabidopsis output below... took maybe 9 minutes on the BUSCO step.

```
N E X T F L O W  ~  version 20.07.1
Launching `main.nf` [mad_sax] - revision: af24e0e991
executor >  slurm (1)
[-        ] process > runBUSCOlist             -
[72/d691ff] process > runAssemblyStats (1)     [100%] 1 of 1, cached: 1 ✔
[a1/2bc624] process > runAssemblathonStats (1) [100%] 1 of 1, cached: 1 ✔
[e3/64372e] process > setupBUSCO               [100%] 1 of 1, cached: 1 ✔
[dd/d168f9] process > runBUSCO (1)             [100%] 1 of 1 ✔
Completed at: 29-Oct-2020 13:44:38
Duration    : 9m 16s
CPU hours   : 0.2 (5% cached)
Succeeded   : 1
Cached      : 3
```

Let's take a look at the output folder

```
find arabStat/

#> arabStat/
#> arabStat/report.html.1
#> arabStat/BUSCOResults
#> arabStat/BUSCOResults/GCF_000001735
#> arabStat/BUSCOResults/GCF_000001735/GCF_000001735
#> arabStat/BUSCOResults/GCF_000001735/GCF_000001735/short_summary.specific.eukaryota_odb10.GCF_000001735.txt
#> arabStat/assemblyStats
#> arabStat/assemblyStats/GCF_000001735.assemblyStats
#> arabStat/timeline.html.1
#> arabStat/BUSCO
#> arabStat/BUSCO/GCF_000001735
#> arabStat/BUSCO/GCF_000001735/short_summary.specific.eukaryota_odb10.GCF_000001735.txt
#> arabStat/BUSCO/GCF_000001735/run_eukaryota_odb10
#> arabStat/BUSCO/GCF_000001735/logs
#> arabStat/BUSCO/GCF_000001735/blast_db
#> arabStat/assemblathonStats
#> arabStat/assemblathonStats/GCF_000001735.assemblathonStats
#> arabStat/report.html
#> arabStat/config
#> arabStat/timeline.html
```


## Configure assemblyStat to run on both Ceres & Atlas HPCs

### Check for modules (busco, augustus, swift)

Ceres busco (v4.0.2) is out of date. Current stable version can be checked at [https://busco.ezlab.org/](https://busco.ezlab.org/) which is v4.1.2 as of Oct 26th, 2020.

```
busco/1.1b1                       (L) 
busco2/2.0.1                         
busco3/3.0.2                         
busco3/3.1.0                      (D) 
busco4/4.0.2                          
```

Ceres Augustus

```
augustus/3.2.3                
augustus/3.3.2                    (D)
```

Ceres does not have swift... as far as I can see...

Atlas doesn't have a BUSCO, Augustus, or swift module

```
--------------------------------------------------- /apps/modulefiles/core ----------------------------------------------------
   advisor/2020.2     fftw/3.3.8       intel/2020.2           namd/2.14            pgi/2020-20.4     (D)    sparsehash/2.0.4
   antlr/2.7.7        gcc/10.2.0       intelpython3/2020.2    ncl/6.6.2            pigz/2.4                 sqlite/3.32.3
   boost/1.70         gd/2.3.0         jasper/1.900.1         nco/4.9.3            plink2/2.3               szip/2.1.1
   bowtie2/2.4.1      gdal/3.1.2       jellyfish/2.3.0        netcdf/4.7.4         prodigal/2.6.3           tassel/5.2.64
   cairo/1.17.2       gempak/7.5.1     julia/1.5.1            nwchem/7.0.0         proj/7.1.0               udunits/2.2.26
   canu/2.1           geos/3.8.1       local/0.1              openblas/0.3.10      pycharm/2020.2           vep/100.4
   chapel/1.22.1      git/2.28.0       make/4.3               openjdk/14.0.2       python/3.7.5             vmd/1.9.3
   cmake/3.18.1       gnuplot/5.2.7    matlab/2019b           openmpi/4.0.4        qt/5.12.1                vtune/2020.2
   contrib/0.1        go/1.13.5        meryl/1.0              ovito/3.2.0          r/4.0.2                  w3lib/2.0.6
   cuda/11.0.3        grace/5.1.25     mesa/20.1.6            p4vasp/0.3.30        rdesktop/2.2.0           xcrysden/1.5.60
   eigen/3.3.7        gsl/2.6          minimap2/2.17          parallel/20200722    root/6.22.00             xpdf/4.02
   exonerate/2.2.0    hdf5/1.10.6      minpath/1.4            paraview/5.7.0       rstudio/1.3.1073         zlib/1.2.11
   fastqc/0.11.9      htslib/1.10.2    mkl/2020.2             pdsh/2.34            singularity/3.5.2
   ferret/7.5.0       hwloc/2.2.0      mpich/3.3.2            perl/5.32.0          slurm/20.02.4
   ffmpeg/4.3.1       impi/2020.2      munge/0.5.13           pgi/2019-19.9        snopt/7.7

  Where:
   D:  Default Module

Use "module spider" to find all possible modules and extensions.
Use "module keyword key1 key2 ..." to search for all possible modules matching any of the "keys".
```

However if I load singularity on Atlas, Augustus & Busco show up as containers

```
---------------------------------------------------- /apps/modulefiles/containers -----------------------------------------------------
   abyss/v2.1.5-7-deb_cv1           genometools/v1.5.10ds-3-deb_cv1                pplacer/1.1.alpha19--0
   augustus/v3.3.2dfsg-2-deb_cv1    gffcompare/0.11.2--hc9558a2_1                  prokka/1.14.6--pl526_0
   bamtools/v2.5.1dfsg-3-deb_cv1    hisat2/v2.1.0-2-deb_cv1                        quast/5.0.1--py27pl526ha92aebf_0
   bbmap/38.86--h1296035_0          hmmer/v3.2.1dfsg-1-deb_cv1                     rsem/v1.3.1dfsg-1-deb_cv1
   bcftools/1.9                     humann2/2.8.0--py27_0                          salmon/v0.12.0ds1-1b1-deb_cv1
   bedtools/2.28.0                  kaiju/1.7.3--h8b12597_1                        salmon/1.3.0--hf69c8f4_0           (D)
   blast/2.9.0                      kallisto/0.46.2--h4f7b962_1                    samtools/v1.9-4-deb_cv1
   braker2/2.1.5--1                 kraken2/2.0.9beta--pl526hc9558a2_0             seqtk/v1.3-1-deb_cv1
   busco/v4.1.2_cv1                 lumpy-sv/0.3.0--hfbaaabd_5                     snoscan/0.9.1--pl526h516909a_1
   bwa/0.7.17                       mafft/7.471--h516909a_0                        spades/3.14.0--h2d02072_0
   cnvnator/0.4.1--h9402c20_0       maker/2.31.10--pl526h61907ee_17                sra-tools/2.10.8--pl526haddd2b5_0
   cufflinks/2.2.1--py36_2          mauve/2.4.0.snapshot_2015_02_13--h2688d6d_2    star/2.7.5a--0
   cutadapt/2.10--py38h0213d0e_1    mikado/2.0rc2--py38h6ed170a_1                  stringtie/2.1.2--h7e0af3c_1
   diamond/0.9.36--h56fc30b_0       mummer4/4.0.0beta2--pl526he1b5a44_5            trimmomatic/v0.38dfsg-1-deb_cv1
   emboss/v6.6.0dfsg-7b1-deb_cv1    pb-assembly/0.0.8--0                           trnascan-se/2.0.5--pl526h516909a_0
   express/1.5.1--h2d50403_1        pbsuite/v15.8.24dfsg-3-deb_cv1                 vcftools/v0.1.16-1-deb_cv1
   fasttree/v2.1.10-2-deb_cv1       picard/2.23.2--0                               velvet/v1.2.10_cv3
   freebayes/v1.2.0-2-deb_cv1       pilon/v1.23dfsg-1-deb_cv1                      vsearch/v2.10.4-1-deb_cv1
   gatk4/4.1.8.0--py38h37ae868_0    portcullis/1.2.2--py38h8097dd8_1
```


## Scrap after this
There's some singularity weirdness on Atlas... 

```
[-        ] process > runBUSCOlist         -
[-        ] process > runAssemblyStats     -
[-        ] process > runAssemblathonStats -
[-        ] process > setupBUSCO           -
Error executing process > 'setupBUSCO'

Caused by:
  Failed to pull singularity image
  command: singularity pull  --name ezlabgva-busco-v4.1.2_cv1.img docker://ezlabgva/busco:v4.1.2_cv1 > /dev/null
  status : 255
  message:
    time="2020-10-26T12:27:24-05:00" level=warning msg="\"/run/user/1727000558\" directory set by $XDG_RUNTIME_DIR does not exist. Either create the directory or unset $XDG_RUNTIME_DIR.: stat /run/user/1727000558: no such file or directory: Trying to pull image in the event that it is a public image."
    FATAL:   While making image from oci registry: failed to get checksum for docker://ezlabgva/busco:v4.1.2_cv1: pinging docker registry returned: Get https://registry-1.docker.io/v2/: dial tcp 3.218.162.19:443: i/o timeout
```

been having to manually pull the images first and placing them in the `work/singularity` folder.

```
ml singularity

singularity pull --name ezlabgva-busco-v4.1.2_cv1.img docker://ezlabgva/busco:v4.1.2_cv1
singularity pull docker://quay.io/biocontainers/downpore:0.3.3--h375a9b1_0
singularity pull docker://swift

mv *.sif work/singularity/.
cd work/singularity
# rename sif to img... not sure why this matters...
mv busco:v4.1.2_cv1.sif busco:v4.1.2_cv1.img
mv downpore:0.3.3--h375a9b1_0.sif downpore:0.3.3--h375a9b1_0.img
mv swift_latest.sif swift.img
```

Fudge brackets! Gah, will get through this...maybe BUSCO submits slurm jobs? will need to add project name

```
executor >  slurm (3)
[-        ] process > runBUSCOlist             -
[-        ] process > runAssemblyStats (1)     -
[e3/aeace9] process > runAssemblathonStats (1) [100%] 1 of 1 ✔
[df/fab30a] process > setupBUSCO               [100%] 1 of 1 ✔
[8c/4c1e77] process > runBUSCO (1)             [100%] 1 of 1, failed: 1
Error executing process > 'runBUSCO (1)'

Caused by:
  Failed to submit process to grid scheduler for execution

Command executed:

  sbatch .command.run

Command exit status:
  1

Command output:
  sbatch: error: You must specify an account!
  sbatch: error: Batch job submission failed: Unspecified error

Work dir:
  /project/isu_gif_vrsc/Jennifer/github/assemblyStats/work/8c/4c1e7730f25ed44ac94ae25625cd54

Tip: you can try to figure out what's wrong by changing to the process work dir and showing the script file named `.command.sh`

```

Something's weird... it seems to be downloading files but trying to access those files before it's finished....

```
executor >  slurm (4)
[-        ] process > runBUSCOlist             -
[40/39b1d0] process > runAssemblyStats (1)     [100%] 1 of 1 ✔
[a7/a6d349] process > runAssemblathonStats (1) [100%] 1 of 1 ✔
[a6/915bdd] process > setupBUSCO               [100%] 1 of 1 ✔
[62/7a8aed] process > runBUSCO (1)             [100%] 1 of 1, failed: 1 ✘
Error executing process > 'runBUSCO (1)'

Caused by:
  Missing output file(s) `GCF_000001735/short_summary.specific.*.txt` expected by process `runBUSCO (1)`

Command executed:

  busco     -o GCF_000001735     -i GCF_000001735.4_TAIR10.1_genomic.fna     -l eukaryota_odb10     -m genome     -c 16     -f

Command exit status:
  0

Command output:
  INFO: ***** Start a BUSCO v4.1.2 analysis, current time: 10/29/2020 14:19:07 *****
  INFO: Configuring BUSCO with /busco/config/config.ini
  INFO: Mode is genome
  INFO: Input file is GCF_000001735.4_TAIR10.1_genomic.fna
  INFO: Downloading information on latest versions of BUSCO data...

Command error:
  CRITICAL:     Unhandled exception occurred:
  Traceback (most recent call last):
    File "/usr/local/lib/python3.7/dist-packages/busco/run_BUSCO.py", line 180, in run_BUSCO
      config_manager.load_busco_config(sys.argv)
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoLogger.py", line 55, in wrapped_func
      self.retval = func(*args, **kwargs)
    File "/usr/local/lib/python3.7/dist-packages/busco/ConfigManager.py", line 46, in load_busco_config
      self.config.validate()
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoConfig.py", line 248, in validate
      self._init_downloader()
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoConfig.py", line 49, in _init_downloader
      self.downloader = BuscoDownloadManager(self)
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoDownloadManager.py", line 49, in __init__
      self._load_versions()
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoDownloadManager.py", line 59, in _load_versions
      with open(versions_file, "r") as v_file:
  FileNotFoundError: [Errno 2] No such file or directory: '/tmp/nxf.6XUZAmmXlN/busco_downloads/file_versions.tsv'
  

Work dir:
  /project/isu_gif_vrsc/Jennifer/github/assemblyStats/work/62/7a8aedcbb632b4a4a4433ef5edb217

Tip: you can replicate the issue by changing to the process work dir and entering the command `bash .command.run`
```

# November 15, 2020

## Ceres HPC Test

```
ssh ceres
git clone https://github.com/isugifNF/assemblyStats.git
cd assemblyStats
git checkout dev_jennifer

#E. coli
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Yersinia_pestis/representative/GCF_000222975.1_ASM22297v1/GCF_000222975.1_ASM22297v1_genomic.fna.gz
mv GCF_000222975.1_ASM22297v1_genomic.fna.gz Ecoli.fasta.gz
gunzip Ecoli.fasta.gz

#Yersinia Pestis
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Escherichia_coli/reference/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz
mv GCF_000005845.2_ASM584v2_genomic.fna.gz Yerpes.fasta.gz
gunzip Yerpes.fasta.gz

module load nextflow
nextflow run main.nf \
  --genomes "*.fasta"  \
  --options "-l bacteria_odb10" \
  -profile singularity,ceres \
  --account ag100pest \
  -resume
```

**output**

Seems to have worked. 

```
N E X T F L O W  ~  version 20.07.1
Launching `main.nf` [golden_bernard] - revision: 4565f79756
executor >  slurm (7)
[-        ] process > runBUSCOlist             -
[1b/ef4b49] process > runAssemblyStats (2)     [100%] 2 of 2 ✔
[af/79b11d] process > runAssemblathonStats (2) [100%] 2 of 2 ✔
[ed/df2c75] process > setupBUSCO               [100%] 1 of 1 ✔
[8a/e5b4e8] process > runBUSCO (2)             [100%] 2 of 2 ✔

JobId=5289333 JobName=Stat_NextFlow
   UserId=jennifer.chang(1727000558) GroupId=jennifer.chang(1727000558) MCS_label=N/A
   Priority=1134289 Nice=0 Account=isu_gif_vrsc QOS=memlimit
   JobState=RUNNING Reason=None Dependency=(null)
   Requeue=1 Restarts=0 BatchFlag=1 Reboot=0 ExitCode=0:0
   RunTime=00:00:51 TimeLimit=1-00:00:00 TimeMin=N/A
   SubmitTime=2020-11-15T16:03:54 EligibleTime=2020-11-15T16:03:54
   AccrueTime=2020-11-15T16:03:54
   StartTime=2020-11-15T16:03:55 EndTime=2020-11-16T16:03:55 Deadline=N/A
   PreemptEligibleTime=2020-11-15T16:03:55 PreemptTime=None
   SuspendTime=None SecsPreSuspend=0 LastSchedEval=2020-11-15T16:03:55
   Partition=short AllocNode:Sid=ceres:36421
   ReqNodeList=(null) ExcNodeList=(null)
   NodeList=ceres19-compute-61
   BatchHost=ceres19-compute-61
   NumNodes=1 NumCPUs=16 NumTasks=16 CPUs/Task=1 ReqB:S:C:T=0:0:*:*
   TRES=cpu=16,mem=49600M,node=1,billing=16
   Socks/Node=* NtasksPerN:B:S:C=16:0:*:* CoreSpec=*
   MinCPUsNode=16 MinMemoryCPU=3100M MinTmpDiskNode=0
   Features=(null) DelayBoot=00:00:00
   OverSubscribe=OK Contiguous=0 Licenses=(null) Network=(null)
   Command=/lustre/project/isu_gif_vrsc/jenchang/_wrkspc/2020-11-15_NF_account/assemblyStats/submit_nf.slurm
   WorkDir=/lustre/project/isu_gif_vrsc/jenchang/_wrkspc/2020-11-15_NF_account/assemblyStats
   Comment=Time 20201115160353,  
   StdErr=/lustre/project/isu_gif_vrsc/jenchang/_wrkspc/2020-11-15_NF_account/assemblyStats/R-Stat_NextFlow.%J.err
   StdIn=/dev/null
   StdOut=/lustre/project/isu_gif_vrsc/jenchang/_wrkspc/2020-11-15_NF_account/assemblyStats/R-Stat_NextFlow.%J.out
   Power=
   MailUser=jenchang@iastate.edu MailType=BEGIN,END
```

Output files

```
$ find out_dir

out_dir
out_dir/BUSCOResults
out_dir/BUSCOResults/Ecoli
out_dir/BUSCOResults/Ecoli/Ecoli
out_dir/BUSCOResults/Ecoli/Ecoli/short_summary.specific.bacteria_odb10.Ecoli.txt
out_dir/BUSCOResults/Yerpes
out_dir/BUSCOResults/Yerpes/Yerpes
out_dir/BUSCOResults/Yerpes/Yerpes/short_summary.specific.bacteria_odb10.Yerpes.txt
out_dir/assemblyStats
out_dir/assemblyStats/Ecoli.assemblyStats
out_dir/assemblyStats/Yerpes.assemblyStats
out_dir/Busco_version.txt
out_dir/BUSCO
out_dir/BUSCO/Ecoli
out_dir/BUSCO/Ecoli/run_bacteria_odb10
out_dir/BUSCO/Ecoli/prodigal_output
out_dir/BUSCO/Ecoli/short_summary.specific.bacteria_odb10.Ecoli.txt
out_dir/BUSCO/Ecoli/logs
out_dir/BUSCO/Ecoli/blast_db
out_dir/BUSCO/Yerpes
out_dir/BUSCO/Yerpes/run_bacteria_odb10
out_dir/BUSCO/Yerpes/prodigal_output
out_dir/BUSCO/Yerpes/short_summary.specific.bacteria_odb10.Yerpes.txt
out_dir/BUSCO/Yerpes/logs
out_dir/BUSCO/Yerpes/blast_db
out_dir/assemblathonStats
out_dir/assemblathonStats/Ecoli.assemblathonStats
out_dir/assemblathonStats/Yerpes.assemblathonStats
out_dir/report.html
out_dir/config
out_dir/timeline.html
```

## Atlas HPC Test

```
ssh atlas
git clone https://github.com/isugifNF/assemblyStats.git
cd assemblyStats
git checkout dev_jennifer
```

Fetch dataset 

```
#E. coli
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Yersinia_pestis/representative/GCF_000222975.1_ASM22297v1/GCF_000222975.1_ASM22297v1_genomic.fna.gz
mv GCF_000222975.1_ASM22297v1_genomic.fna.gz Ecoli.fasta.gz
gunzip Ecoli.fasta.gz

#Yersinia Pestis
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/Escherichia_coli/reference/GCF_000005845.2_ASM584v2/GCF_000005845.2_ASM584v2_genomic.fna.gz
mv GCF_000005845.2_ASM584v2_genomic.fna.gz Yerpes.fasta.gz
gunzip Yerpes.fasta.gz
```

Pulling singularity images

```
module load singularity

singularity pull 
singularity pull  --name ezlabgva-busco-v4.1.4_cv1.img docker://ezlabgva/busco:v4.1.4_cv1
singularity pull  --name swift.img docker://swift
mkdir work
mkdir work/singularity
mv *.img work/singularity/.
```

Start nextflow pipeline

```
NEXTFLOW=/project/isu_gif_vrsc/programs/nextflow
$NEXTFLOW run main.nf \
  --genomes "*.fasta"  \
  --options "-l bacteria_odb10" \
  -profile singularity,atlas \
  --account isu_gif_vrsc \
  -resume
```

hmmm... maybe the singularity image is incomplete

```
N E X T F L O W  ~  version 20.07.1
Launching `main.nf` [pensive_poitras] - revision: 4565f79756
executor >  slurm (2)
[-        ] process > runBUSCOlist             -
[09/bacd57] process > runAssemblyStats (2)     [100%] 2 of 2, cached: 2 ✔
[64/d17fd9] process > runAssemblathonStats (1) [100%] 2 of 2, cached: 2 ✔
[1c/68ba22] process > setupBUSCO               [100%] 1 of 1, cached: 1 ✔
[0d/036693] process > runBUSCO (1)             [  0%] 0 of 2
executor >  slurm (2)
[-        ] process > runBUSCOlist             -
[09/bacd57] process > runAssemblyStats (2)     [100%] 2 of 2, cached: 2 ✔
[64/d17fd9] process > runAssemblathonStats (1) [100%] 2 of 2, cached: 2 ✔
[1c/68ba22] process > setupBUSCO               [100%] 1 of 1, cached: 1 ✔
[3e/4baffa] process > runBUSCO (2)             [100%] 1 of 1, failed: 1
Error executing process > 'runBUSCO (1)'

Caused by:
  Process `runBUSCO (1)` terminated with an error exit status (1)

Command executed:

  busco     -o Ecoli     -i Ecoli.fasta     -l bacteria_odb10     -m genome     -c 16     -f

Command exit status:
  1

Command output:
  INFO: ***** Start a BUSCO v4.1.4 analysis, current time: 11/15/2020 16:56:51 *****
  INFO:bConfiguring BUSCO with /busco/config/config.ini
  INFO:CMode is genome
  INFO:bInput file is Ecoli.fasta
  INFO:eDownloading information on latest versions of BUSCO data...

Command error:
  /bin/bash: line 0: export: `--account': not a valid identifier
  CRITICAL:usr/lUnhandled exception occurred:
  Traceback (most recent call last):
    File "/usr/local/lib/python3.7/dist-packages/busco/run_BUSCO.py", line 180, in run_BUSCO
      config_manager.load_busco_config(sys.argv)
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoLogger.py", line 55, in wrapped_func
      self.retval = func(*args, **kwargs)
    File "/usr/local/lib/python3.7/dist-packages/busco/ConfigManager.py", line 46, in load_busco_config
      self.config.validate()
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoConfig.py", line 248, in validate
      self._init_downloader()
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoConfig.py", line 49, in _init_downloader
      self.downloader = BuscoDownloadManager(self)
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoDownloadManager.py", line 49, in __init__
      self._load_versions()
    File "/usr/local/lib/python3.7/dist-packages/busco/BuscoDownloadManager.py", line 59, in _load_versions
      with open(versions_file, "r") as v_file:
  FileNotFoundError: [Errno 2] No such file or directory: '/tmp/nxf.dgDXMhR7jW/busco_downloads/file_versions.tsv'
  

Work dir:
  /project/isu_gif_vrsc/Jennifer/_wrkspc/assemblyStats/work/0d/03669382bc9161c0714d64dd3640df

Tip: when you have fixed the problem you can continue the execution adding the option `-resume` to the run command line
```