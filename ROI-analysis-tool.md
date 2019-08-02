This function inputs a parameter map (T1/T2) and returns the locations of all 14 spheres in a IMSRM/NIST phantom.

## How
The algorithm is a two step process. The first step, the algorithm tries to locate Sphere 1 in the map based on the true values of the sphere. The second step, based on the location of Sphere 1, the algorithm uses a location map to find the locations of other spheres. 

## Run the script
1. Pull the repository, the main script for sequence design locates in the folder **ROI_analysis_tool**.
2. Call the function NIST_ROI_ana. The function inputs a parameter map file in .mat format, the map type, map size and fov.
3. The function will return sphere_par, which is a structure that contains the center, radius, mean and std of the spheres. 

The script is based on the assumption that the relative location between each sphere and sphere 1 does not change for different maps on the same ISMRM/NIST phantom. It is largely true but sometimes small adjustments on the location maps are required for better performance. 

