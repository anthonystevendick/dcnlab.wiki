# Python script to submit jobs for bidsify/mriqc

* e.g., bidsify.py

```import os
import os.path as op
import shutil
import subprocess
from zipfile import ZipFile
from glob import glob

workdir = '/home/data/dcnlab/AHEAD/original_scans/orig_new'
for z_file in sorted(glob(op.join(workdir, '*.zip'))):
    print(z_file)
    zid = op.basename(z_file)
    _, _, subject, _ = zid.split("-")
    newpath = op.join(workdir, subject)
    if not op.exists(newpath):
        os.makedirs(newpath)
        print(subject)
        shutil.copy(z_file, newpath)
        with ZipFile(op.join(newpath, zid), "r") as zip_ref:
            zip_ref.extractall(newpath)
        os.remove(op.join(newpath, zid))
    print("Start script!")
    subprocess.call('sbatch {0}'.format(subj_job), shell=True)
```
* e.g., bidsify_tar.py

```import os
import os.path as op
import shutil
import subprocess
from tarfile import TarFile
from glob import glob

#this is a comment

workdir = '/home/data/dcnlab/AHEAD/original_scans/ses2_food_scans'
for t_file in sorted(glob(op.join(workdir, '*.tar'))):
    #i can put a comment here
    print(t_file)
    tid = op.basename(t_file)
    _, _, subject, _ = tid.split("-")
    #newpath = op.join(workdir, subject)
    #if not op.exists(newpath):
    #    os.makedirs(newpath)
    print(subject)
    #    shutil.copy(t_file, newpath)
    #    with TarFile(op.join(newpath, tid), "r") as tf:
    #        tf.extractall(newpath)
    #    os.remove(op.join(newpath, tid))
    print("Start script!")

    template_job = "/scratch/adick/bids_jobs/sample_job_tar.sub"
    subj_job = '/scratch/adick/bids_jobs/{0}_sample_job_tar.sub'.format(subject)
    with open(template_job, 'r') as fo:
        text = fo.read()
    text = text.replace('subject', subject)
    with open(subj_job, 'w') as fo:
        fo.write(text)
    os.chmod(subj_job, 0o775)
    subprocess.call('sbatch {0}'.format(subj_job), shell=True)
```

# Python script to submit jobs to run freesurfer

```import os
import os.path as op
import shutil
import subprocess
from glob import glob

workdir = '/scratch/adick/fmriprep/dset/'
for z_file in sorted(glob(op.join(workdir, 'sub-*'))):
        print(z_file)
        zid = op.basename(z_file)
        _, subject, = zid.split("-")
        print(subject)
        print("Start script!")

        template_job = "/home/data/dcnlab/AHEAD/sub_templates/freesurfer_template.sub"
    subj_job = '/scratch/adick/fsjobs/{0}_freesurfer_AHEAD.sub'.format(subject)
        with open(template_job, 'r') as fo:
        text = fo.read()
    text = text.replace('subject', subject)
    with open(subj_job, 'w') as fo:
        fo.write(text)
        os.chmod(subj_job, 0o775)
    subprocess.call('sbatch {0}'.format(subj_job), shell=True)
