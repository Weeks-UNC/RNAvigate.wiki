This module is for the sole purpose of recreating the standard ShapeMapper2 plots using python commands. It contains the following functions:
```python
plotProfile(axis, sample, name)
plotMutationRates(axis, sample)
plotDepth(axis, sample)

```
* axis: a matplotlib axis object
* sample: a shapemapper profile in the form of a pandas dataframe
* name: a string that is to be used as the title of the plot.
Here is an example of how to use these commands:
```python
# First, import the necessary modules
import matplotlib.pyplot as plt
import pandas as pd
import shapemapperPlots as smp
import plottingTools as pt

# Second, load in a shapemapper profile as a pandas dataframe
shapedata = pd.read_csv('example_RNA_profile.txt', sep='\t')

# Finally, create the plot.
fig, ax = plt.subplots(3, 1, figsize=(pt.getWidth(sample), 15))
pt.plotProfile(ax[0], shapedata, 'DMS_1')
pt.plotMutationRates(ax[1], shapedata)
pt.plotDepth(ax[2], shapedata)
```
Output:
![Standard ShapeMapper Plots](https://github.com/Weeks-UNC/JNBTools/blob/master/example-plots/standard-shapemapper-plots.png)
