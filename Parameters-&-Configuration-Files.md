# Parameters & Configuration Files

*Note: Please view the [Installation](https://github.com/JoshLoecker/MAPT/wiki/Installation) section, as this portion requires files from GitHub*

Within the `MAPT` directory that was downloaded in Step 2 from the Installation Wiki section, the following structure exists

```
MAPT
-- | Example Slurm Scripts
-- | scripts
-- | setup
-- | statistics
-- | config.yaml
-- | environment.yaml
-- | README.md
-- | Snakefile
```

The main target of interest in this section of the Wiki is the file `config.yaml` (hereby known as the config file). It contains settings Snakemake will pull from when running the pipleine

Within the config file are a few main headers, `results`, `basecall_files`, `barcode_files`, and `reference_database`

1. `results`  
   a. This is the directory you would like to save your results into. It can have any name, and the results of Snakemake will end in this directory.    
   b. The path does not have to end in `reults` specifically. It can have a trailing slash (`/`), or not. This is your preference  
2. `basecall_files`  
   a. This is where your input `fast5` files are located.  
   b. As with `results`, it can end in any directory. Guppy will look into **all** subdirectories, recursively, to find fast5 file to process.  
   c. It may or may not have a trailing slash (`/`). This is your preference.  
3. `barcode_files`  
   a. Basecalling with the pipeline is optional  
   b. Under the `basecall:perform_basecall` is a `True` or `False` option  
      1) If this is set to `False`, you **must** have a path entered for `barcode_files`  
      2) If this is set to `True`, the `barcode_files` option can be left as-is  
	
   c. As with `results`, it can end in any directory. `.fastq` files are the input files basecalling is searching for  
   d. It may or may not have a trailing slash (`/`). This is your preference.  
4. `reference_database`
   a. This is the location of the reference database
   b. As of now, three reference databases exist under the `/project/brookings_minoin/reference_databases` directory
   c. These databases are `silva_reference.fasta`, `zymogen_reference.fasta`, and `zymogen_modified_reference.fasta`
   d. As of now, the pipeline defaults to using `zymogen_reference.fasta`.
   

Following this, is a section named `# -------- DEFAULT VALES --------`  
This section has values that are (on average) acceptable for running the pipeline. We will go over these options now
1. `guppy_container`: This path **should not be changed** unless you know of another instance of the guppy container
2. `basecall`
   a. `perform_basecall`: This is a straightforward option. Should Guppy Basecalling be done?
   b. `configuration`: This is the configuration to use with Guppy Basecalling. [All basecalling options can be found here](https://denbi-nanopore-training-course.readthedocs.io/en/latest/basecalling/basecalling.html)  
3. `barcode`
  a. `kit`: This is the barcode kit to use with Guppy Barcoder. [All barcoding kits can be found here](https://github.com/JoshLoecker/MAPT/wiki/Basecall-Configuration)






5. The final step is to edit several lines within the `pipeline/config.yaml` file  
    a. First, set the `results`, `basecall_files` (or `barcode_files`), `reference_database`, and `guppy_container` to their appropriate locations  
	1) `results` is where you would like results of the pipeline to be stored.  
	2) `basecall_files` holds your fast5/fastq files for Guppy.
	   a) If you are going to skip basecalling and do only barcoding, the `basecall_files` config can be left empty (i.e. `""`)
	3) `reference_database` is the database you will be using with MiniMap for alignments.  
	4) `guppy_container` is the location of the guppy container you will be using.  
		a) It can most likely be left as-is
	
	b. Set any other values required under the `DEFAULT VALUES` section.

**NOTE**: Any values not changed during in the `pipeline/config.yaml` file will be used during the execution of the pipeline. **This can lead to unexpected outcomes**.
