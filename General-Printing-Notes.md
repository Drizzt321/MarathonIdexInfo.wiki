### Profile Names
Using the official PrusaSlicer profiles, the names for the printer profiles are setup for specific types of printing:

* MONO for when printing with just one print head, T0 OR T1
* DUAL for when printing with  both T0 AND  T1
* COPY, T1 is copying everything T0 does
* MIRROR, T1 makes everything what T0 does but it will mirror the movements along X-axis

### Settings Combinations
When trying to use Variable Layer Heights, if you have multiple STL files you are trying to print, you need to select them all, and `Right Click -> Merge` which turns them into a single object, then you can use variable layer heights on for the combined object, which synchronizes the layer heights across all the parts. 

With Variable Layer Heights, Organic Supports are not supported, as per https://github.com/prusa3d/PrusaSlicer/issues/11538. However, a workaround seems to be supported, `set contact Z distance to 0 (soluble)`. Sounds like this is recommended only for soluble or specific multi-material that won't stick together (e.g. PLA with PETG detachable supports). 