Welcome to the PyAMI wiki!

# Introduction

_PyAMI_ is a [Python](http://www.python.org/) package for developing/testing [IBIS](http://www.vhdl.org/ibis/) _Algorithmic Modeling Interface_ (AMI) models. It has been designed for the following 3 modes of operation:

## Interactive use, from the [PyLab](http://www.scipy.org/PyLab) command prompt.

To this end, classes have been created for the AMI model structure itself, as well as its initialization data, in order to encapsulate and store the data necessary for working with these models and obviate the need to continually retype redundant values at the PyLab command prompt. For instance, one can instantiate the _AMIModelInitializer_ class, use it to initialize an instance of the _AMIModel_ class, and then modify individual attributes, incrementally, re-initializing the model each time, in order to probe a new model's response to various initialization settings, without having to retype every piece of initialization data at every call of _amiInit_.

## Batch mode execution, as part of a larger, scripted design test flow.

The _ami_test_ module has been provided, as part of the PyAMI package, specifically to enable batch mode operation, as part of a larger, scripted/automated/unattended testing flow (i.e. - nightly regression testing). In order to support this mode of operation, ami_test has been given the following capabilities:

1. Mapping its input and output streams to _stdin_ and _stdout_, respectively, in order to facilitate operation as a component in a multi-command pipeline.
2. Reading the required testing actions from a separate file, written using a simple test specification grammar.

## Interactive use, from its own Graphical User Interface (GUI).

This mode of operation requires that the [Enthought Python Distribution (EPD)](http://www.enthought.com/products/epd_free.php) be installed and provides visual interactive model testing ability.

# Test Specification Grammar

(Definition coming soon.)
