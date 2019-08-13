This script reconstructs images based on raw data and trajectory file. 

## Method
To run MRF_recon.m, MIRT (Michigan Image Reconstruction Toolbox) is required. The script will ask the user to locate a .dat raw data file and a .mat trajectory file to complete and reconstruction. The script will then multiply the density compensation function (dcf) with raw data.

In this implementation, because the spiral has 48 shots, the sliding window is 24 points before and 24 points after for each time points. The algorithm combines all of them to complete K-space. The idea can be shown below.
<p align="center"> <a>
    <img title="sliding window" src="https://github.com/imr-framework/mrf/blob/master/images/Sliding window.png" width="225">
  </a></p>
Depending on the location of the coil, when combining data from different coils, their phase needs to be corrected. This idea is well explained in [1].

Then it will generate reconstructed image as shown below.
<p align="center"> <a>
    <img title="Brain image" src="https://github.com/imr-framework/mrf/blob/master/images/MRF_Brain.gif" width="225">
  </a></p>

## Reference
[1] Roemer P, Edelstein W, Hayes C, Souza S, Mueller O. The NMR phased array. Magn Reson Med. 1990;16(2):192-225. doi:10.1002/mrm.1910160203