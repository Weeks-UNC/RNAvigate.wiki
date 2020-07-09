This module contains various code for plotting correlation data, as well as a python wrapper for running arcPlot.py.

It contains the following functions:
```python
ctLength(ctfile)
ignoredToBitmap(logfile, ctfile)
pairmapSensPPV(pairfile, ctfile)
corrsToBitmap(corrfile, ctfile, window=1, limit=100)
ctToBitmap(ctfile)
pairmapToBitmap(pairfile, ctfile)
arcPlot(ct=False, fasta=False, refct=False, probability=False, ringz=False,
        ringsig=False, pairmap=False, compare_pairmap=False, ntshape=False,
        dmsprofile=False, bottom=False, title=False, showGrid=False,
        bound=False, filternc=False, profile=False)
```
* ctfile: path to a .ct file
* logfile: path to the file that contains the standard output from pairmapper.py
* pairfile: path to a -pairmap.txt file
* corrfile: path to a -allcorrs.txt file or a ringmapper output file
* arcPlot inputs are the same as the flags for arcPlot.py

Example Usage:
--------------
