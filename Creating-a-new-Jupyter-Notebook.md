1. Open a new Jupyter Hub instance on the Longleaf cluster by logging in
   [here](https://longleaf-jupyter.its.unc.edu/hub/login), or start a new
   instance of Jupyter Notebook or Jupyter Lab using Anaconda Navigator.
2. Navigate to the directory in which you wish to do your analysis.
3. Click on New > Notebook > Python2 or Python3. I will try to keep the code
   here compatible with both versions of Python. However, RNATools and arcPlot
   are only compatible with Python2. To make them compatible with Python3, use
   the builtin python utility `2to3`.
4. Once you have a notebook up and running, use the code below to add features
   to your notebook.

Hiding code blocks
------------------------------------------------------------------------------
You can put this code in the first code block of your notebook. This will
hide your code by default and produce a button which will toggle the code
blocks off and on. This is useful for making a report more readable, and having
the option to show the code if it is needed.

```python
from IPython.display import HTML

HTML('''<script>
code_show=true;
function code_toggle() {
 if (code_show){
 $('div.input').hide();
 } else {
 $('div.input').show();
 }
 code_show = !code_show
}
$( document ).ready(code_toggle);
</script>
<form action="javascript:code_toggle()"><input type="submit" value="Click here to toggle on/off the raw code."></form>''')
```

Loading in modules
------------------------------------------------------------------------------
Modules in your path can be imported easily. You will also need matplotlib,
seaborn, and pandas. Import only the modules that you'll be using.

If you are working from the longleaf jupyter hub, you will first need to add
JNBTools, arcPlot, and RNATools to your path. Edit this code to point to the
right directory. These should go before the rest of your import statements.

```python
import sys
sys.path.append("/nas/longleaf/home/<ONYEN>/JNBTools")
sys.path.append("/nas/longleaf/home/<ONYEN>/arcPlot")
sys.path.append("/nas/longleaf/home/<ONYEN>/RNATools")

import plottingTools as pt
import JNBarcPlot as ap
import BMTools as bm
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np
import pandas as pd
```

Setting default plotting parameters
------------------------------------------------------------------------------
First, you need to tell Jupyter that you want to display your plots in the
notebook, and not to open a separate window. You will also want to set up your
plotting style defaults. Here are the ones that I use:

```python
%matplotlib inline

sns.set_style("ticks")
sns.set_context("talk")
colors = ['#a100ffff', '#edc600ff',
          '#0092edff', '#ff8300ff',
          '#ff48e9ff', '#3fd125ff']
sns.set_palette(colors)
```