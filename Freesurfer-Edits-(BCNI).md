If you haven't already connected to a VNC server session then you'll need to follow the instructions provided [here](https://github.com/KirstieJane/NSPN_MRIProcessing/wiki/Connecting-to-the-BCNI-from-your-PC-%28laptop-or-desktop%29) if you're on a PC and [here](https://wiki.cam.ac.uk/bmuwiki/Setting_up_a_VNC_connection) if you're on a mac.

### Step one: Change into your NSPN workspace

    cd /work/imagingG/NSPN/workspaces/${USER}/FREESURFER_EDITS```

### Step two: Update the google drive document with the subject that you're going to edit

[Here is the link](https://docs.google.com/spreadsheets/d/1M4eOzyx7ttdaht_OsenujQ9rfL-16VElN-aPbeHJG0w/edit?usp=sharing)

### Step three: Copy that subject's data into your workspace

First: set the ```nspn_id``` variable with your chosen subject ID and the ```occ``` variable with the timepoint at which they were scanned

This means you should *not* copy and paste the following code, you should type it in and replace the id values and the occ values with those on the [google drive spreadsheet](https://docs.google.com/spreadsheets/d/1M4eOzyx7ttdaht_OsenujQ9rfL-16VElN-aPbeHJG0w/edit?usp=sharing).
    
    # Don't copy and paste this! Write your own!
    nspn_id=12345
    occ=baseline

Next: Copy over the data

    # This command you can just copy and paste!
    rsync -avrtu /work/imagingG/NSPN/data_ready/1.0-preprocessed/*/SURFER/*/${nspn_id} \
                 /work/imagingG/NSPN/workspaces/${USER}/FREESURFER_EDITS/

### Step four: Take a look at the data

While Freesurfer surface reconstructions are generally very good, they often experience errors along the inferior aspects of the temporal and orbitofrontal cortices.

There are two main steps to fixing these errors:
* Fixing the brain mask
* Fixing the white matter surface

Open up the T1.mgz, brainmask.mgz and wm.mgz volumes, and overlay the left and right pial and white matter surfaces in freeview:

    # You can also just copy and paste this block of code too
    SUBJECTS_DIR=/work/imagingG/NSPN/workspaces/$USER/FREESURFER_EDITS/${nspn_id}/${occ}/

    freeview -v ${SUBJECTS_DIR}/mri/T1.mgz \
                ${SUBJECTS_DIR}/mri/brainmask.mgz \
                ${SUBJECTS_DIR}/mri/wm.mgz:colormap=heat:opacity=0.4 \
             -f ${SUBJECTS_DIR}/surf/lh.white:edgecolor=yellow \
                ${SUBJECTS_DIR}/surf/lh.pial:edgecolor=red \
                ${SUBJECTS_DIR}/surf/rh.white:edgecolor=yellow \
                ${SUBJECTS_DIR}/surf/rh.pial:edgecolor=red \
                ${SUBJECTS_DIR}/surf/lh.inflated:visible=0 \
                ${SUBJECTS_DIR}/surf/rh.inflated:visible=0 

### Step five: Edit the wm volume and add control points as necessary

We're going to conduct these two edits at the same time as they affect different regions within the brain:

- **wm.mgz** - look for white matter hyperintensities inside deep(-ish) white matter
- **control.dat** - look for parts of white matter that have been mistakenly classes as cortex

The full instructions for fixing these edits are:

* [White matter edits on wm.mgz](http://freesurfer.net/fswiki/FsTutorial/WhiteMatterEdits_freeview)
* [Adding control points](http://freesurfer.net/fswiki/FsTutorial/ControlPoints_freeview)

To manually **edit the white matter**:

* Click on the Recon Edit logo (or on the voxel edit logo and click the "recon editing" box)
* Make sure ```wm.mgz``` is highlighted in the list on the left side of the screen
* Use the mouse to fill in regions that have not been classed as white matter but should have been
* OR press shift when you click the mouse to tell ```recon-all``` that a voxel is definitely *not* white matter
* Save the ```wm.mgz``` file 

To **create or edit control points**:

* Open a new points set
* Click in the parts of white matter that have been mislabeled as cortex to add a point
* Press shift and click to remove a control point
* Save the control points as ```${SUBJECTS_DIR}/tmp/control.dat```

If you need to you can view the control points along with all the other surfaces (eg: if you're on round two of edits) use this command to open up freeview instead:

    # You can just copy and paste this block of code
    SUBJECTS_DIR=/work/imagingG/NSPN/workspaces/$USER/FREESURFER_EDITS/${nspn_id}/${occ}/

    freeview -v ${SUBJECTS_DIR}/mri/T1.mgz \
                ${SUBJECTS_DIR}/mri/brainmask.mgz \
                ${SUBJECTS_DIR}/mri/wm.mgz:colormap=heat:opacity=0.4 \
             -f ${SUBJECTS_DIR}/surf/lh.white:edgecolor=yellow \
                ${SUBJECTS_DIR}/surf/lh.pial:edgecolor=red \
                ${SUBJECTS_DIR}/surf/rh.white:edgecolor=yellow \
                ${SUBJECTS_DIR}/surf/rh.pial:edgecolor=red \
                ${SUBJECTS_DIR}/surf/lh.inflated:visible=0 \
                ${SUBJECTS_DIR}/surf/rh.inflated:visible=0 \
             -c ${SUBJECTS_DIR}/tmp/control.dat

### Step six: Change the ownership for the files you've edited

    # You can copy and paste this command
    chown ${USER}:nspn ${SUBJECTS_DIR}/mri/wm.mgz
    chown ${USER}:nspn ${SUBJECTS_DIR}/mri/brainmask.mgz
    chown ${USER}:nspn ${SUBJECTS_DIR}/tmp/control.dat

### Step seven: Sync your files back again

    # This command you can just copy and paste!
    target_dir=/work/imagingG/NSPN/data_ready/1.1-FSeditingUnderway/
    rsync -avrtu /work/imagingG/NSPN/workspaces/${USER}/FREESURFER_EDITS/ \
                 /work/imagingG/NSPN/data_ready/1.1-editingUnderway/*/SURFER/*/${nspn_id}

### Step eight: Update the google drive document

[Here is the link again](https://docs.google.com/spreadsheets/d/1M4eOzyx7ttdaht_OsenujQ9rfL-16VElN-aPbeHJG0w/edit?usp=sharing)