This script construct a MRF sequence using Pulseq framework. 

## Method
To run gen_MRF_sequence_pulseq.m, Pulseq is required. In the script, a MRF sequence based on Jiang's paper [1] is implemented. The flip angles and TR used are shown below:
<p align="center"> <a>
    <img title="flip angles" src="https://github.com/imr-framework/mrf/blob/master/images/MRF_FA_all.png" width="225">
  </a></p>
<p align="center"> <a>
    <img title="TR" src="https://github.com/imr-framework/mrf/blob/master/images/MRF_TR_all.png" width="225">
  </a></p>
After running the script, a **.seq** file will be generated at the current folder. A plot shown below will be displayed. 
<p align="center"> <a>
    <img title="sequence_plot" src="https://github.com/imr-framework/mrf/blob/master/images/Sequence plot.png" width="225">
  </a></p>