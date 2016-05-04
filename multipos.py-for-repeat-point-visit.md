#multipos.py for repeat point visit.

## Installation

You can install [Anaconda](https://www.continuum.io/downloads) and multipos.py will have all the required libraries. Namely, Tk and numpy. If you decide to use the [official install](https://www.python.org/downloads/), you will need to additionally install [numpy](https://pypi.python.org/pypi/numpy).

To create a Windows Desktop shortcut, you can follow our shortcut properties:

![Shortcut properties](multipos_shortcut.png)

I saved the multipos.py file in c:\Anaconda2\Tools\multipos\

Then the target line of the shortcut reads:

C:\Anaconda2\pythonw.exe "C:\Anaconda2\Tools\multipos\multipos.py" "C:\ProgramData\Intelligent Imaging Innovations\SlideBook 6.0\Users\Default User"

The SlideBook path is the path where our position files are normally saved.

## Usage:

The interface is pretty bare. Input file, Output file, (total) number of repeats, clone button.

![UI screenshot](multipos_ui.png)

Select the input and output files, and the number of repeats. Then press the Clone! button.

## Use case:

(TODO)

