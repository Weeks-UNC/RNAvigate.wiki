JNBarcPlot contains the following functions for creating bitmap images of PAIR-MaP results, correlations, ct files, bg correlations, and No data masks from fasta files: `fastaToMask()`, `ignoredToBitmap()`, `corrsToBitmap`, `ctToBitmap()`, and `pairmapToBitmap`

It also contains functions for plotting these: `plotCorrs2D()` and `getBitmapLegendHandles()`

The following is an example of how to use these functions to create a plot.
```python
# Create the plot
fig, ax = plt.subplots(1, figsize=(10,10))

# Make and plot the bitmaps
ct = ap.toBitmap('example.ct', type='ct')
mask = ap.toBitmap('example.fa', type='fasta')
pairmap = ap.toBitmap('example-pairmap.txt', 'example.ct', type='pairmap')
ap.plotCorrs2D(axis=ax, pairmap=pairmap, ct=ct, mask=mask)

# Get legend handles and create legend and title
handles = ap.getBitmapLegendHandles()
handles = [handles['Primary'], handles['Secondary'], handles['Helices'], handles['No Data']]
ax.legend(handles=handles, bbox_to_anchor=(-0.06, 1.01, 1., 1.01), loc='lower left',
          ncol=4, borderaxespad=0.)
ax.set_title("Example PAIR-MaP", y=1.07, fontsize=40)
```
![PAIR-MaP example](https://github.com/Weeks-UNC/JNBTools/blob/master/example-plots/pairmap-bitmap.png)