## Symptoms
**FATAL ERROR: Multiplicity of Paramters for improper bond NRN2 HRM2 HRM2 CRN1 of 1 exceeded**

## Explanation
This has nothing to do with the force field parameter file. Most likely this is due to duplication of a group of 4 atom indices in the **IMPHI** section of the input **psf** file. 

## Solution
Modify the input **psf** file so that only one copy of the improper bond atom indices is kept.