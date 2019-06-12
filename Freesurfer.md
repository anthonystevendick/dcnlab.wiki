# Using Freesurfer on the HPC

To use Freesurfer on the HPC, you first have to log into the [Visualization Node](https://hpcportal.fiu.edu/enginframe/vdi/vdi.xml?_uri=//vdi/login).

**Next, you need to load the module.**
* Example: module load freesurfer/dcnlab

**Next, you need to source the set up script.**

* Example: source /home/applications/freesurfer_dcnlab/SetUpFreeSurfer.sh

**Next, you need to set the subjects directory. This is the directory containing the subject folders.**

* Example: Change directory to the directory you want. e.g., cd /home/data/dcnlab/AHEAD/freesurfer_v6.

Then, set the environment variable to the current directory.

* For bash: export SUBJECTS_DIR=${PWD}
* For tcsh: setenv SUBJECTS_DIR ${PWD}

