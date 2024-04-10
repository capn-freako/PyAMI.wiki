**Note:** This package is now `Pip`-installable; no more Anaconda!

## Installing the _PyIBIS-AMI_ Package

**Note to _PyBERT_ users:** If you have _PyBERT_ installed then you already have _PyIBIS-AMI_ installed.
However, it is installed, via `Conda`.
You may also want it installed in your `Pip` environment.
If so then continue on.

### Installing into a Python _virtual environment_

**Note:** This is the recommended approach.

Using this approach, you will protect your existing system Python installation from any side effects of installing this package.

From your command prompt of choice:

1. `python3 -m venv ~/.venv/pyibisami`

2. `. ~/.venv/pyibisami/bin/activate` (on Windows: `. ~/.venv/pyibisami/Scripts/activate`)

    - At this point, you should start seeing "(pyibisami)" appear at the beginning of your command prompt, indicating that your new `pyibisami` Python virtual environment has been activated.

3. `pip install pyibis-ami`

### Installing into your system Python environment

**Note:** This is _not_ recommended!
It is _much_ safer to use a virtual environment to isolate this package from your system Python installation.

From your command prompt of choice:

`pip install pyibis-ami`

## Testing the _PyIBIS-AMI_ Package Installation

From your command prompt of choice:

`python -c "import pyibisami`

If there are no errors reported, then the installation has succeeded.

## Adventuring Further

Using the _Interactive use, from the PyLab command prompt_ section of the [Introduction](Introduction) page as a guide, try loading and exercising your own AMI DLL.

## Contributing to the Development of PyAMI

If you'd like to participate in the development of the Python source code for this package, _fork_ this Git repository and submit a _pull request_ when you have something to share.
