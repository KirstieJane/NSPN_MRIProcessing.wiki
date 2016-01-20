The information stored in the ```.bashrc``` file is loaded every time you open a new terminal (although sometimes it needs a new vnc server session if it's being particularly delicate). You shouldn't have to edit your ```.bashrc``` file very often, but if you want to use a new version of software or have some things set up automatically then this is the place to do it. 

To edit your ```.bashrc``` file you need to be in your home directory (type ```cd ~``` at the command line) and have the file open in a text editor (type ```gedit .bashrc``` at the command line).

## Freesurfer

Add the following lines to your ```.bashrc``` file. Replacing the information inside the square brackets (```[ ]```) as appropriate.

    #======== FREESURFER ==========
    # Setting up the freesurfer environment
    #
    # By [INSERT YOUR NAME HERE]
    # On [INSERT TODAY'S DATE]
    # Using Kirstie's template from her NSPN_MRIProcessing GitHub wiki
    #
    FREESURFER_HOME=/usr/local/freesurfer6
    FS_OVERRIDE=1
    export FREESURFER_HOME
    source $FREESURFER_HOME/SetUpFreeSurfer.sh

## Matlab

    #======== MATLAB ==============
    # Setting up the matlab environment
    #
    # By [INSERT YOUR NAME HERE]
    # On [INSERT TODAY'S DATE]
    # Using Kirstie's template from her NSPN_MRIProcessing GitHub wiki
    #
    matlab=/usr/local/MATLAB/R2012b/bin/matlab
    alias matlab=$matlab

## FSL

    #======== FSL =================
    # Setting up the FSL environment
    #
    # By [INSERT YOUR NAME HERE]
    # On [INSERT TODAY'S DATE]
    # Using Kirstie's template from her NSPN_MRIProcessing GitHub wiki
    #
    FSLDIR=/usr/local/fsl5/
    . ${FSLDIR}/etc/fslconf/fsl.sh
    PATH=${FSLDIR}/bin:${PATH}
    export FSLDIR
    export PATH

## Save and exit

And you're done. Close that terminal and open a new one. You should be all set up to use Freesurfer, matlab and FSL commands.