If you are using the SLURM scheduler:

salloc --ntasks=4 --time=1:00:00 --mem-per-cpu=2GB

or 

salloc -n 4 --time=3:00:00 --mem-per-cpu=4GB --account iacc_dcn --partition investor