_PyAMI_ is a [Python](http://www.python.org/) package for developing/testing [IBIS](http://www.vhdl.org/ibis/) _Algorithmic Modeling Interface_ (AMI) models. It has been designed for the following 3 modes of operation:

# Interactive use, from the [PyLab](http://www.scipy.org/PyLab) command prompt.

To this end, classes have been created for the AMI model structure itself, as well as its initialization data, in order to encapsulate and store the data necessary for working with these models and obviate the need to continually retype redundant values at the PyLab command prompt. For instance, one can instantiate the _AMIModelInitializer_ class, use it to initialize an instance of the _AMIModel_ class, and then modify individual attributes, incrementally, re-initializing the model each time, in order to probe a new model's response to various initialization settings, without having to retype every piece of initialization data at every call of _initialize_.

So, for instance, a typical session at the PyLab command prompt might resemble this:

```pylab
In [1]: import pyibisami.amimodel as amimodel
In [2]: theModel = amimodel.AMIModel('theDLL.so')
In [3]: initData = amimodel.AMIModelInitializer(ami_params_in='(rootName (Mode 1))')
In [4]: theModel.initialize(initData)
In [5]: print theModel._msg.value
**Info** Configured 1 items through parameter string.
**Warning** **SNR is only 0
In [6]: plot theModel._wave
-------> plot(theModel._wave)
Out[6]: [<matplotlib.lines.Line2D object at 0xaee87ec>]
In [7]: initData._initValues['ami_params_in'] = '(rootName (Mode 2))'
In [8]: theModel.initialize(initData)
In [9]: print theModel._msg.value
**Info** Configured 1 items through parameter string.
**Warning** **SNR is only 0
In [10]: plot theModel._wave
-------> plot(theModel._wave)
Out[10]: [<matplotlib.lines.Line2D object at 0xaebe9ec>]
```

And the resultant plot might look something like this:

![PyLab Plot](pylab_plot.png)

(Note the slight change in the impulse response, attributable to the change in the value of the _Mode_ parameter we made.)

You might then go on to investigate the difference in the frequency response of the two versions, by taking the Fast Fourier Transform (FFT) of these impulse responses. Indeed, a myriad of opportunities for further investigation exist, due to the fact that you are working from the PyLab command prompt and have all the power of Python and its various libraries (in particular, [NumPy](http://numpy.scipy.org/) and [SciPy](http://www.scipy.org/)) at your fingertips, _while the model is executing and in scope_.

__Note) The remaining 2 operational modes described, below, do not yet function correctly.
(Consider them the current "ToDo" list.)__

# Batch mode execution, as part of a larger, scripted design test flow.

The _ami_test_ module has been provided, as part of the PyAMI package, specifically to enable batch mode operation, as part of a larger, scripted/automated/unattended testing flow (i.e. - nightly regression testing). In order to support this mode of operation, ami_test has been given the following capabilities:

1. Mapping its input and output streams to _stdin_ and _stdout_, respectively, in order to facilitate operation as a component in a multi-command pipeline.
2. Reading the required testing actions from a separate file, written using a simple test specification grammar.

# Interactive use, from its own Graphical User Interface (GUI).

This mode of operation requires that the [Enthought Python Distribution (EPD)](http://www.enthought.com/products/epd_free.php) be installed and provides visual interactive model testing ability.
