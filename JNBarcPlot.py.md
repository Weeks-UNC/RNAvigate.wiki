This module contains various code for plotting correlation data, as well as a python wrapper for running arcPlot.py.

It contains the following functions:
```python
# For arcPlot-like figures
addCT(ax, ctpath)
addCTCompare(ax, ctpath1, ctpath2)
addProfile(ax, profilepath)
addPairmap(ax, pairmappath, window=3)
setArcPlot(ax)
addArc(ax, i, j, window, color, alpha, panel)
getCTPairs(ctpath)

# For dotplot-like figures
plotCorrs2D(axis, pairmap=0, allcorrs=0, bg_corrs=0, ct=0, mask=0)
getBitmapLegendHandles()
getCmaps()
toBitmap(filepath, ctpath, type=['fasta', 'ct', 'corr', 'log', 'pairmap'], window=1, limit=200)

# Get data from files
ctLength(ctpath)
pairmapSensPPV(pairpath, ctpath)
```

Example Plots
-------------
