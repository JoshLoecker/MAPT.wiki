### Installation & Setup

This project was built and tested on [Singularity](https://singularity.lbl.gov/) version 3.7.0. Reproducibility and stability cannot be guaranteed on earlier versions

Git and Miniconda are required to download the pipeline and create a new Conda environment with the required software

[Download git](https://git-scm.com/downloads)
[Download miniconda](https://docs.conda.io/en/latest/miniconda.html)

If you are running this project on SciNet, these tools are already available. Run the following commands to check their versions
`singularity --version`
`git --version`
`conda --version`

1. [Log in to SciNet](https://scinet.usda.gov/guide/ceres/#logging-in-to-scinet)
2. In your home directory, clone the GitHub repo  
   a. `git clone https://github.com/JoshLoecker/MAPT`  
   b. This will create a new folder `MAPT` in your current directory. You may move or rename this folder if you like  
   c. While a current version of the pipeline exists at `/project/brookings_minion/pipeline`, it is not possible to have multiple runs starting from the same working directory  
      1) Attempting to do so will result in an error, such as `IncompleteFilesException, the files below seem to be incomplete`  
      2) This is because snakemake attempts to determine what outputs need to be created, and 'sees' that output is unfinished (from a currently running job, using this directry)    
      3) The easiest fix is simply cloning a new version of the pipeline. This can even be done in your home directory, as the pipeline is just 4M in size  

3. Installing the environment
   a. **Note**: If you are on SciNet, a conda environment already exists. It is located at `/project/brookings_minoin/conda-envs/mapt_pipeline`  
   b. On SciNet, storage space in your home directory is limited. It is [strongly recommended](https://scinet.usda.gov/guide/ceres/#quotas-on-home-and-project-directories) to store environments in your `/project` directory.
   c. By saving environments in your `/project` directory, it is possible for everyone on your team to use the same environment, even if multiple people are running jobs at the same time.  
   d. To create a new conda environment, execute the following inside the directory that was cloned in Step 2: `conda env create -f environment.yaml -p /project/YOUR_PROJECT_NAME/conda-envs/YOUR_ENVIRONMENT_NAME`
      1) Substitute `YOUR_PROJECT_NAME` with the name of your project
	  2) Substitute `YOUR_ENVIRONMENT_NAME` with the name you would like to give your new environment.

4. Activating the environment  
   a. To activate the environment, its installation location must be known (from Step 3).  
      1) We will assume you have installed the environment under `/project/testing/conda-envs`, with the name of `my_environment`  
      2) This makes the full installation path equal to `/project/testing/conda-envs/my_environment`  
   b. Execute `conda activate /project/testing/conda-envs/my_environment` to activate the conda environment
   c. By doing so, you now have access to all the tools installed within the environment
      1) An example of these tools include `NanoPlot`, `NanoFilt`, `minimap`, `spoa`, or `cutadapt`
	  2) Running any of these command line tools with `--version` will show they are installed
   d. If you see the full path to the environment before your username (i.e., `(/project/testing/conda-envs/my_environment) USERNAME /current/directory $`), please do the following
     1) Edit the `.condarc` file by executing `nano ~/.condarc`
	 2) Navigate to the bottom of the file and add `env_prompt: ({name})`
	 3) Save the file with `CTRL + X` -> `y` -> `[ENTER]`
   
   e. To deactivate the environment, type `conda deactivate`. 	



You are now ready to use tools within the environment. 


<br>
<br>
<br>

  
4. To be able to use the Guppy suite of tools, a singularity container is available
   a. This container will be used by snakemake during its run.  
   b. For more information, view Running Guppy in a Singularity Container at the bottom of this page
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
