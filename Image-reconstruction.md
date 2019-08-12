This script reconstructs images based on raw data and trajectory file. 

## Method
To run MRF_recon.m, MIRT (Michigan Image Reconstruction Toolbox) is required. The script will ask the user to locate a .dat raw data file and a .mat trajectory file to complete and reconstruction. 
In this implementation, because the spiral has 48 shots, the sliding window method will scan 24 points ahead and 24 points after for each time points, and combine all of them to complete K-space. The idea can be shown below.
<p align="center"> <a>
    <img title="sliding window" src="https://github.com/imr-framework/mrf/blob/master/images/Sliding window.png" width="225">
  </a></p>
Depending on the location of the coil, when combining data from different coils, their phase needs to be corrected. This can be shown in the figure below
<p align="center"> <a>
    <img title="Complex coil combining" src="https://github.com/imr-framework/mrf/blob/master/images/Complex coil combining.png" width="225">
  </a></p>
The script will ask for input of .dat raw data file and .mat trajectory file. Then it will generate reconstructed image as shown below.
<p align="center"> <a>
    <img title="Brain image" src="https://github.com/imr-framework/mrf/blob/master/images/MRF_Brain.gif" width="225">
  </a></p>