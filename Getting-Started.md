## Installing Python
(Skip this step, if you've already got Python installed on your machine.)

1. Visit this link:

[Anaconda Download](https://www.anaconda.com/products/distribution)

and download the appropriate installer for your system.
Then launch it and follow the prompts.

## Installing the _PyAMI_ Package

**Note to _PyBERT_ users:** If you have _PyBERT_ installed then you already have _PyAMI_ installed.

**Note to _Windows_ users:** Be sure to use the _Anaconda Command Prompt_, not the normal Windows command prompt, for the following!

From your _Anaconda Command Prompt_:

`conda install -c dbanas -c defaults pyibis-ami`

## Testing the _PyAMI_ Package Installation

From your _Anaconda Command Prompt_:

`import pyibisami.amimodel`

If there are no errors reported, then the installation has succeeded.

## Adventuring Further

Using the _Interactive use, from the PyLab command prompt_ section of the [Introduction](Introduction) page as a guide, try loading and exercising your own AMI DLL.

## Contributing to the Development of PyAMI

If you'd like to participate in the development of the Python source code for this package, _fork_ this Git repository and submit a _pull request_ when you have something to share.
