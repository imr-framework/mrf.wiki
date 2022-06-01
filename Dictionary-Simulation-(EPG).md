The dictionary is simulated using Extend Phase Graph (EPG) [1]. In the MRF package, we leverage an implementation of EPG by Gehua Tong which can be found [here](https://github.com/imr-framework/epg). Please see detailed user guides and methods in the repository. The implementation is also included in the package.

## Demo
1. The script reads in TR, TE and flip angles used in the sequence generated in the Sequence Design module. T1 ranges are between 0 and 4 seconds while T2 ranges are between 0 and 2 seconds. 

2. The script performs EPG simulation for each combination of T1 and T2 values. 

3. The script generates a structure called **MRF_dict** which contains a look up table for T1 and T2 values of each dictionary entry, dictionary entry before sliding window, dictionary after sliding window, and dictionary after sliding window and after normalization by the norm of each entry.  

4. Three signal evolution representing Sphere 1, Sphere 5, and Sphere 10 of ISMRM/NIST phantom is shown below.
<p align="center"> <a>
    <img title="signal evo" src="https://github.com/imr-framework/mrf/blob/master/images/dict_evo.png" width="225">
  </a></p>

5. We compared our implementation of EPG to Shaihan Malik's EPG implementation [EPG-X](https://github.com/mriphysics/EPG-X). The comparison of T1 = 782.1 ms and T2 = 62.51 ms are shown below.
<p align="center"> <a>
    <img title="comparison" src="https://github.com/imr-framework/mrf/blob/master/images/comparison.png" width="225">
  </a></p>

## Reference 
[1] Weigel M. Extended phase graphs: Dephasing, RF pulses, and echoes - pure and simple. Journal of Magnetic Resonance Imaging. 2014;41(2):266-295. doi:10.1002/jmri.24619