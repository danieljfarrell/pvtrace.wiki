## Using pvtrace
pvtrace is an open source tool which I am releasing free of research purposes under the GPL license. It is already a useful tool and has been used for luminescent concentrator research and geometric light-trapping for solar cell. My hope is that through collaboration pvtrace will grow ever more capable and be a useful tool for the community. To join in follow the instructions below:

1. Join [github.com](http://www.github.com)

2. Fork the project


![Fork the project](http://i.imgur.com/ceTAH.jpg)

3. [Set-up your SSH key following these instructions](http://help.github.com/set-up-git-redirect)

4. Use SSH and git to clone the repository onto your computer ![Use SSH and git to clone the repository onto your computer](http://i.imgur.com/cBhpV.png)

If you do interesting research with pvtrace I do not own any of the IP it is 100% yours, but I would like you to reference your use of the model in any publications and push any changes back to the original repository. Please make a citation to the main pvtrace project page like so:

> Daniel J Farrell, "pvtrace: optical ray tracing for photovoltaic devices and luminescent materials" 2011

Please contact me regarding commercial use of this software.

## FAQ
1. Linux install
2. MacOS install
3. Windows install

***

### Linux install

Install the following packages using apt-get (or similar), you need to use Python 2.7:

`sudo apt-get install python python-numpy python-visual python-matplotlib`

2. Join [github.com](http://www.github.com)
3. Fork the project.
4. [Set-up your SSH key following these instructions](http://help.github.com/set-up-git-redirect)
5. Use SSH and git to clone the repository onto your computer
6. Update the PYTHONPATH environmental variable:

`cd ~`

`echo PYTHONPATH="${PYTHONPATH}:/path/to/pvtrace/directory"; export PYTHONPATH; >> .bash_rc`

### MacOS install

Download and install the following:

[Python 2.7](http://www.python.org/ftp/python/2.7/python-2.7-macosx10.3.dmg)

[Numpy 1.6.1 for Python 2.7](http://sourceforge.net/projects/numpy/files/NumPy/1.6.1/numpy-1.6.1-py2.7-python.org-macosx10.3.dmg/download)

[Matplotlib for Python 2.7](http://sourceforge.net/projects/matplotlib/files/matplotlib/matplotlib-1.1.0/matplotlib-1.1.0-py2.7-python.org-macosx10.3.dmg/download)

[Visual (a.k.a. VPython) for Python 2.7](http://vpython.org/contents/download/VPython-Mac-Py2.7-5.71.zip)

2. Join [github.com](http://www.github.com)
3. Fork the project.
4. [Set-up your SSH key following these instructions](http://help.github.com/set-up-git-redirect)
5. Use SSH and git to clone the repository onto your computer
6. Update the PYTHONPATH environmental variable:

`cd ~`

`echo PYTHONPATH="${PYTHONPATH}:/path/to/pvtrace/directory"; export PYTHONPATH; >> .profile`

### Windows install

Download and install the following:

[Python 2.7](http://www.python.org/ftp/python/2.7/python-2.7.msi)

[Numpy 1.6.1 for Python 2.7](http://sourceforge.net/projects/numpy/files/NumPy/1.6.1/numpy-1.6.1-win32-superpack-python3.2.exe/download)

[Matplotlib 1.1.0 for Python 2.7](http://sourceforge.net/projects/matplotlib/files/matplotlib/matplotlib-1.1.0/matplotlib-1.1.0.win32-py2.7.exe/download)

[Visual (a.k.a VPython) for Python 2.7](http://vpython.org/contents/download/VPython-Win-Py2.7-5.71.exe)

2. Join [github.com](http://www.github.com)
3. Fork the project.
4. [Set-up your SSH key following these instructions](http://help.github.com/set-up-git-redirect)
5. Use SSH and git to clone the repository onto your computer
6. Update the PYTHONPATH environmental variable so that it includes the path to your pvtrace folder ([HOW TO for Windows 7](http://www.windows7hacker.com/index.php/2010/05/how-to-addedit-environment-variables-in-windows-7/) and [HOW TO for Windows XP](http://support.microsoft.com/kb/310519) ).