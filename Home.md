# Guidelines for using fMRI_QC outputs  :
 
## fMRI_QC provides a various amount of nifti images that can be used to identify problems in the data quality.  
* The first one is the mean of all the images in the time series (fMRI_QC_MEAN_<yourfilename>.nii.gz). It will show you any obvious problems with the shape of the image, large amounts of ghosting, and some reconstruction problems.
* Another useful diagnostic image is the variance image contatining the voxel-wise signal variance over time (fMRI_QC_VAR_<yourfilename>.nii.gz). Variance images are useful for detecting some more uncommon image artefacts including slice droupout, radiofrequency artefact and high ghost variance. You can open them using MriCroGL or FSLview, and you will need to adjust the contrast to give you an image which shows you the levels of variance within the brain. E.g: signal dropouts in a voxel or slice can cause high variance or High ghost variance, with radiofrequency artefact can cause bright vertical line (e.g. sagittal) and dots in axial slices 
* The voxel-wise signal-to-noise ration (SNR) over time (mean/standard deviation) in the output file fMRI_QC_SNR_<yourfilename>.nii.gz gives an overview of the voxel-wise data quality. 
* The squared difference image and squared and scaled difference images can be interpreted and brightness change over time and give information about artefact and motion related problems 
* fMRI_QC also creates a binary mask (fMRI_QC_MASK_<yourfilename>.nii.gz) having ones for all voxel which have a higher mean than the defined threshold. 
  
## Additionally fMRI_QC creates an image (fMRI_QC_plots_<yourfilename>.png) containing the following plots for data quality checks:
* The top panel shows the variance from image to image; i.e the mean of the squared differences between the corresponding pixels for a pair of images in the series. Thus, the first difference image point shows the mean squared difference between the first and second image selected, difference image point 2 corresponds to the second and third image selected, etc. The variances have been divided by the mean signal intensity across all voxels and all images, to take the differences in absolute signal intensity into account. 
* The second panel shows the variance broken down by slices. Here the values for are the mean sum of squared difference for (say) slice 1 between the pairs of images. Again, the variance has been divided by the overall average voxel intensity. Each slice is displayed with a different colour. Note that one slice (shown in blue) predominates; this is the slice containing the eyes, which have high variance due to eye movements. 
* The third panel shows 1) the mean of the voxels in each image, again divided by the mean of all voxels in all images, to show any sudden shifts; 2) the variance of the brightness changes per volume to get an information about the global effect of artefact or motion related changes and 3) the sum of all movement directions 
* The last panel shows the (min, mean and max) variance by slices (as for the second panel), but this time with the slice number along the x axis instead of time. This will pick up any slices with high maximum variance, such as occurs with slice dropout. Fairly typical: relatively higher variance in lower slices, which include the eyes, brainstem etc. 
This allows you to pick up large spikes of variance, which are often associated with movement, or sever artefacts.  
  
## The last output of fMRI_QC is a textfile containing: 

_Some scan parameters:_

such as voxel size number of voxels, resolution, etc 

_Some QC values:_

Mean and SD of the signal in the masked area 

Min, max and all slice SNR (voxel-wise SNR averaged within slices) 

Mean voxel SNR (average voxel-wise SNR) 

Mean and Max of absolute and relative movements 

Number of volumes showing relative movement bigger than: 
* 0.1 mm: Data usable with care
* 0.5 mm: Careful check required if motion correction algorithm was working well. Evtl. repeat motion correction with other parameters. 
* voxelsize : in this case the data should not be used  
