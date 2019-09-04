The dictionary is simulated using Extend Phase Graph (EPG) [1]. In the MRF package, we leverage an implementation of EPG by Gehua Tong which can be found [here](https://github.com/imr-framework/epg). Please see detailed user guides and methods in the repository. The implementation is also included in the package.

## Demo
To test this module, please run **EPG_Dict_sim/gen_MRF_dict_demo.m**. This script calls **gen_MRF_dict.m** and returns a dictionary based on input T1 and T2 ranges. 

## Reference 
[1] Weigel M. Extended phase graphs: Dephasing, RF pulses, and echoes - pure and simple. Journal of Magnetic Resonance Imaging. 2014;41(2):266-295. doi:10.1002/jmri.24619