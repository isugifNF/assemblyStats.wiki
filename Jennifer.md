### Purpose:

* Test on Ceres & Atlas

### Blind Run

```
ml nextflow
git clone https://github.com/isugifNF/assemblyStats.git


nextflow run main.nf --help

#> N E X T F L O W  ~  version 20.07.1
#> Launching `main.nf` [admiring_torricelli] - revision: dc357cdd49
#> ----------------------------------------------------
#>                                     \\---------//       
#>       ___  ___        _   ___  ___    \\-----//        
#>        |  (___  |  | / _   |   |_       \-//         
#>       _|_  ___) |__| \_/  _|_  |        // \        
#>                                       //-----\\       
#>                                     //---------\\       
#>       isugifNF/nanoQCtrim  v1.0.0       
#>     ----------------------------------------------------
#> Usage:
#>       The typical command for running the pipeline are as follows:
#> 
#>       nextflow run isugifNF/assemblyStats --genomes "*fasta" --outdir newStats3 --threads 16 --options "-l eukaryota_odb10" -profile condo,singularity
#>       nextflow run isugifNF/assemblyStats --genomes "*fasta" --outdir newStats3 --threads 16 --options "-l mollusca_odb10" -profile condo,singularity --buscoOnly
#> 
#>       Mandatory arguments:
#> 
#>       --genomes                      genome assembly fasta files to run stats on. (./data/*.fasta)
#>       -profile singularity           as of now, this workflow only works using singularity and requires this profile [be sure singularity is in your path]
#> 
#>       Optional arguments:
#>       --outdir                       Output directory to place final output
#>       --threads                      Number of CPUs to use during the NanoPlot job [16]
#>       --queueSize                    Maximum number of jobs to be queued [18]
#>       --options                      ["--auto-lineage"], you may also consider  "--auto-lineage-prok","--auto-lineage-euk",""-l eukaryota_odb10"
#>       --listDatasets                 Display the list of available BUSCO lineage datasets to use in --options pipeline parameter.
#>       buscoOnly                      When you just want to run a different lineage and not rerun the assemblathon stats
#>       --help                         This usage statement.


nextflow run main.nf --genomes "*fasta" --outdir newStats3 --threads 16 --options "-l eukaryota_odb10" -profile condo,singularity -resume

#> N E X T F L O W  ~  version 20.07.1
#> Launching `main.nf` [confident_shockley] - revision: dc357cdd49     -
#> executor >  slurm (2)
#> executor >  slurm (3)
#> [-        ] process > runBUSCOlist             -
#> [63/d6606b] process > runAssemblyStats (1)     [100%] 1 of 1 ✔
#> [9d/d6f72e] process > runAssemblathonStats (1) [100%] 1 of 1 ✔
#> [11/ff49c2] process > setupBUSCO               [100%] 1 of 1 ✔
#> Channel `genome_BUSCO` has been used twice as an input by process `runBUSCO` and another operator


find newStats3/

#> newStats3/
#> newStats3/assemblyStats
#> newStats3/assemblyStats/headtest.assemblyStats
#> newStats3/assemblathonStats
#> newStats3/assemblathonStats/headtest.assemblathonStats
#> newStats3/config
```

Start debugging and tuning for Ceres...

### Notes:

Ceres busco (v4.0.2) is out of date. Current stable version can be checked at [https://busco.ezlab.org/](https://busco.ezlab.org/) which is v4.1.2 as of Oct 26th, 2020.

```
busco/1.1b1                       (L) 
busco2/2.0.1                         
busco3/3.0.2                         
busco3/3.1.0                      (D) 
busco4/4.0.2                          
```

Atlas doesn't have busco yet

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