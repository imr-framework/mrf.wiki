This function inputs a parameter map (T1/T2) and returns the locations of all 14 spheres in a IMSRM/NIST phantom.

## method
The algorithm is a two step process. The first step, the algorithm tries to locate Sphere 1 in the map based on the true values of the sphere. The second step, based on the location of Sphere 1, the algorithm uses a location map to find the locations of other spheres. The following details each process. 

1. As an example, we use a T2 map that is rotated by 30 degrees. The algorithm is able to first detect sphere 1.
<p align="center"> <a>
    <img title="T2 map rotate" src="https://github.com/imr-framework/mrf/blob/master/images/T2_map_sphere_1.png" width="225">
  </a></p>

2. Based on the assumption that the relative location between each sphere and sphere does not change for different parameter maps on the ISMRM/NIST phantom, we can find locations of other sphere. 
<p align="center"> <a>
    <img title="T2 map rotate all spheres" src="https://github.com/imr-framework/mrf/blob/master/images/T2_map_with_ROI.png" width="225">
  </a></p>


The script is based on the assumption that the relative location between each sphere and sphere 1 does not change for different maps on the same ISMRM/NIST phantom. It is largely true but sometimes small adjustments on the location maps are required for better performance. 

