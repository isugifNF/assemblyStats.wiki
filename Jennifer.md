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
#> [-        ] process > runBUSCOlist             -
#> [63/d6606b] process > runAssemblyStats (1)     [100%] 1 of 1 ✔
#> [9d/d6f72e] process > runAssemblathonStats (1) [100%] 1 of 1 ✔
#> [-        ] process > setupBUSCO               -
#> Pulling Singularity image docker://ezlabgva/busco:v4.1.2_cv1 [cache /lustre/project/isu_gif_vrsc/jenchang/_wrkspc/2020-10-26_Andrew_assemblyStats/assemblyStats/work/singularity/ezlabgva-busco-v4.1.2_cv1.img]
#> WARN: Singularity cache directory has not been defined -- Remote image will be stored in the path: /lustre/project/isu_gif_vrsc/jenchang/_wrkspc/2020-10-26_Andrew_assemblyStats/assemblyStats/work/singularity -- Use env variable NXF_SINGULARITY_CACHEDIR to specify a different location

...waiting for it to finish, still running
```

### Notes:

Ceres busco (v4.0.2) is out of date. Current stable version can be checked at [https://busco.ezlab.org/](https://busco.ezlab.org/) which is v4.1.2 as of Oct 26th, 2020.

```
busco/1.1b1                       (L) 
busco2/2.0.1                         
busco3/3.0.2                         
busco3/3.1.0                      (D) 
busco4/4.0.2                          
```