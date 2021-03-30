Using thee sample data found at `/project/brookings_minion/examples/fast5`, the entirety of the pipeline was able to be
completed using a 10 minute run using 72 cores of the GPU node plus a 5 minute run using 72 cores of a CPU node.

The entire workflow can be ran by utilizing the `slurm_governor.slurm` file, found at `/project/brookings_minion/examples/slurm`

You should first edit this file, **only** modifying the line that starts with `MAPT_DIR`. This should be modified to the location
of the pipeline you are testing. Within your own pipeline directory, follow the instructions under 
[Sample Data - Running Your Own Tests](https://github.com/JoshLoecker/MAPT/wiki/Sample-Data#Running-Your-Own-Tests)

[Return to Wiki Homepage](https://github.com/JoshLoecker/MAPT/wiki)  
[Continue to Potential Errors](https://github.com/JoshLoecker/MAPT/wiki/Potential-errors)
