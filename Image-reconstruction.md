This script reconstructs images based on raw data and trajectory file. 

## Method
To run gen_MRF_sequence_pulseq.m, Pulseq is required. In the script, a MRF sequence based on Jiang's paper [1] is implemented. The flip angles and TR used are shown below:
<p align="center"> <a>
    <img title="flip angles" src="https://github.com/imr-framework/mrf/blob/master/images/MRF_FA_all.png" width="225">
  </a></p>
<p align="center"> <a>
    <img title="TR" src="https://github.com/imr-framework/mrf/blob/master/images/MRF_TR_all.png" width="225">
  </a></p>
After running the script, a sequence plot as well as a spiral trajectory plot shown below will be displayed. 
<p align="center"> <a>
    <img title="sequence plot" src="https://github.com/imr-framework/mrf/blob/master/images/Sequence plot.png" width="225">
  </a></p>
<p align="center"> <a>
    <img title="trajector plot" src="https://github.com/imr-framework/mrf/blob/master/images/Spiral plot.png" width="225">
  </a></p>
A .seq file will also be generated in the same folder which has the name as shown below.
<p align="center"> <a>
    <img title="seq file" src="https://github.com/imr-framework/mrf/blob/master/images/Seq file.PNG" width="225">
  </a></p>
This .seq file has been verified on a scanner. User should be able to test the sequence on any scanner with the latest version of pulseq interpreter. 