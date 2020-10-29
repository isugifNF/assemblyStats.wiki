### Purpose:

* Test on Ceres & Atlas

## Installation

Git clone and print help statement.

```
ml nextflow
git clone https://github.com/isugifNF/assemblyStats.git
cd assemblyStats.git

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

Rerun with Arabidopsis genome

```
nextflow run main.nf \
  --genomes "GCF_000001735.4_TAIR10.1_genomic.fna" \
  --outdir arabStat \
  --threads 16 \
  --options "-l eukaryota_odb10" \
  -profile condo,singularity \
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


## Scrap after this

<details><summary>output- error</summary>

```
N E X T F L O W  ~  version 20.07.1
Launching `main.nf` [grave_plateau] - revision: 12512c46d7
[-        ] process > runBUSCOlist         -
executor >  slurm (1)
executor >  slurm (1)
executor >  slurm (1)
executor >  slurm (2)
executor >  slurm (3)
executor >  slurm (3)
executor >  slurm (3)
executor >  slurm (3)
executor >  slurm (3)
executor >  slurm (4)
executor >  slurm (4)
executor >  slurm (4)
[-        ] process > runBUSCOlist             -
[f8/07014b] process > runAssemblyStats (1)     [100%] 1 of 1 ✔
[07/c51437] process > runAssemblathonStats (1) [100%] 1 of 1 ✔
[35/211d7c] process > setupBUSCO               [100%] 1 of 1 ✔
[43/51f7ea] process > runBUSCO (1)             [  0%] 0 of 1
Pulling Singularity image docker://swift [cache /lustre/project/isu_gif_vrsc/jenchang/github/assemblyStats/work/singularity/swift.img]
WARN: Singularity cache directory has not been defined -- Remote image will be stored in the path: /lustre/project/isu_gif_vrsc/jenchang/github/assemblyStats/work/singularity -- Use env variable NXF_SINGULARITY_CACHEDIR to specify a different location
Error executing process > 'runBUSCO (1)'

Caused by:
  Missing output file(s) `headtest/short_summary.specific.*.txt` expected by process `runBUSCO (1)`

Command executed:

  busco     -o headtest     -i headtest.fasta     --auto-lineage     -m genome     -c 16     -f

Command exit status:
  0

Command output:
  INFO:	[hmmsearch]	39 of 194 task(s) completed
  INFO:	[hmmsearch]	59 of 194 task(s) completed
  INFO:	[hmmsearch]	78 of 194 task(s) completed
  INFO:	[hmmsearch]	97 of 194 task(s) completed
  INFO:	[hmmsearch]	117 of 194 task(s) completed
  INFO:	[hmmsearch]	136 of 194 task(s) completed
  INFO:	[hmmsearch]	156 of 194 task(s) completed
  INFO:	[hmmsearch]	175 of 194 task(s) completed
  INFO:	[hmmsearch]	194 of 194 task(s) completed
  WARNING:	BUSCO did not find any match. Make sure to check the log files if this is unexpected.
  INFO:	Results:	C:0.0%[S:0.0%,D:0.0%],F:0.0%,M:100.0%,n:194	   
  
  INFO:	Downloading file 'https://busco-data.ezlab.org/v4/data/lineages/bacteria_odb10.2020-03-06.tar.gz'
  INFO:	Decompressing file '/local/bgfs/jennifer.chang/5201521/nxf.ZePY1c0zfl/busco_downloads/lineages/bacteria_odb10.tar.gz'
  INFO:	Running BUSCO using lineage dataset bacteria_odb10 (prokaryota, 2020-03-06)
  INFO:	***** Run Prodigal on input to predict and extract genes *****
  INFO:	Running Prodigal with genetic code 4 in meta mode
  INFO:	Running 1 job(s) on prodigal, starting at 10/26/2020 17:05:46
  INFO:	[prodigal]	1 of 1 task(s) completed
  INFO:	Genetic code 4 selected as optimal
  INFO:	***** Run HMMER on gene sequences *****
  INFO:	Running 124 job(s) on hmmsearch, starting at 10/26/2020 17:05:46
  INFO:	[hmmsearch]	13 of 124 task(s) completed
  INFO:	[hmmsearch]	25 of 124 task(s) completed
  INFO:	[hmmsearch]	50 of 124 task(s) completed
  INFO:	[hmmsearch]	50 of 124 task(s) completed
  INFO:	[hmmsearch]	63 of 124 task(s) completed
executor >  slurm (4)
[-        ] process > runBUSCOlist             -
[f8/07014b] process > runAssemblyStats (1)     [100%] 1 of 1 ✔
[07/c51437] process > runAssemblathonStats (1) [100%] 1 of 1 ✔
[35/211d7c] process > setupBUSCO               [100%] 1 of 1 ✔
[43/51f7ea] process > runBUSCO (1)             [100%] 1 of 1, failed: 1 ✘
Pulling Singularity image docker://swift [cache /lustre/project/isu_gif_vrsc/jenchang/github/assemblyStats/work/singularity/swift.img]
WARN: Singularity cache directory has not been defined -- Remote image will be stored in the path: /lustre/project/isu_gif_vrsc/jenchang/github/assemblyStats/work/singularity -- Use env variable NXF_SINGULARITY_CACHEDIR to specify a different location
Error executing process > 'runBUSCO (1)'

Caused by:
  Missing output file(s) `headtest/short_summary.specific.*.txt` expected by process `runBUSCO (1)`

Command executed:

  busco     -o headtest     -i headtest.fasta     --auto-lineage     -m genome     -c 16     -f

Command exit status:
  0

Command output:
  INFO:	[hmmsearch]	39 of 194 task(s) completed
  INFO:	[hmmsearch]	59 of 194 task(s) completed
  INFO: [hmmsearch]	78 of 194 task(s) completed
  INFO::[hmmsearch]genes97 of 194 task(s) completed
  INFO::[hmmsearch]CO an117 of 194 task(s) completed
  INFO::[hmmsearch]ck th136 of 194 task(s) completed
  INFO:	[hmmsearch]	156 of 194 task(s) completed
  INFO:r[hmmsearch]	175 of 194 task(s) completed
  INFO:r[hmmsearch]su_gi194 of 194 task(s) completed
  WARNING:	BUSCO did not find any match. Make sure to check the log files if this is unexpected.
  INFO:uResults:licate tC:0.0%[S:0.0%,D:0.0%],F:0.0%,M:100.0%,n:194r and   
  
  INFO:	Downloading file 'https://busco-data.ezlab.org/v4/data/lineages/bacteria_odb10.2020-03-06.tar.gz'
  INFO:	Decompressing file '/local/bgfs/jennifer.chang/5201521/nxf.ZePY1c0zfl/busco_downloads/lineages/bacteria_odb10.tar.gz'
  INFO:	Running BUSCO using lineage dataset bacteria_odb10 (prokaryota, 2020-03-06)
  INFO:	***** Run Prodigal on input to predict and extract genes *****
  INFO:	Running Prodigal with genetic code 4 in meta mode
  INFO:	Running 1 job(s) on prodigal, starting at 10/26/2020 17:05:46
  INFO:	[prodigal]	1 of 1 task(s) completed
  INFO:	Genetic code 4 selected as optimal
  INFO:	***** Run HMMER on gene sequences *****
  INFO:	Running 124 job(s) on hmmsearch, starting at 10/26/2020 17:05:46
  INFO:	[hmmsearch]	13 of 124 task(s) completed
  INFO:	[hmmsearch]	25 of 124 task(s) completed
  INFO:	[hmmsearch]	50 of 124 task(s) completed
  INFO:	[hmmsearch]	50 of 124 task(s) completed
  INFO:	[hmmsearch]	63 of 124 task(s) completed
  INFO:	[hmmsearch]	75 of 124 task(s) completed
  INFO:	[hmmsearch]	87 of 124 task(s) completed
  INFO:	[hmmsearch]	100 of 124 task(s) completed
  INFO:	[hmmsearch]	112 of 124 task(s) completed
  INFO:	[hmmsearch]	124 of 124 task(s) completed
  WARNING:	BUSCO did not find any match. Make sure to check the log files if this is unexpected.
  INFO:	Results:	C:0.0%[S:0.0%,D:0.0%],F:0.0%,M:100.0%,n:124	   
  
  INFO:	Downloading file 'https://busco-data.ezlab.org/v4/data/lineages/eukaryota_odb10.2020-09-10.tar.gz'
  INFO:	Decompressing file '/local/bgfs/jennifer.chang/5201521/nxf.ZePY1c0zfl/busco_downloads/lineages/eukaryota_odb10.tar.gz'
  INFO:	Running BUSCO using lineage dataset eukaryota_odb10 (eukaryota, 2020-09-10)
  INFO:	Running 1 job(s) on makeblastdb, starting at 10/26/2020 17:05:57
  INFO:	Creating BLAST database with input file
  INFO:	[makeblastdb]	1 of 1 task(s) completed
  INFO:	Running a BLAST search for BUSCOs against created database
  INFO:	Running 1 job(s) on tblastn, starting at 10/26/2020 17:05:57
  INFO:	[tblastn]	1 of 1 task(s) completed
  INFO:	Running Augustus gene predictor on BLAST search results.
  INFO:	Running Augustus prediction using fly as species:
  WARNING:	No jobs to run on augustus
  INFO:	Extracting predicted proteins...
  WARNING:	Augustus did not recognize any genes matching the dataset eukaryota_odb10 in the input file. If this is unexpected, check your input file and your installation of Augustus

Command error:
  ERROR:	No genes were recognized by BUSCO. Please check the content of your input file.
  ERROR:	BUSCO analysis failed !
  ERROR:	Check the logs, read the user guide, and check the BUSCO issue board on https://gitlab.com/ezlab/busco/issues

Work dir:
  /lustre/project/isu_gif_vrsc/jenchang/github/assemblyStats/work/43/51f7ea420f6e6f6c4aa6e71a0a8ccf

Tip: you can replicate the issue by changing to the process work dir and entering the command `bash .command.run`
```

</details>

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