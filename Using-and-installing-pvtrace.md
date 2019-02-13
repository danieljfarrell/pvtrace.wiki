### Using pvtrace

**If you use pvtrace please make a citation:**

Daniel J Farrell, *"pvtrace: optical ray tracing for photovoltaic devices and luminescent materials"*, http://dx.doi.org/10.5281/zenodo.12820

<img src=http://i.imgur.com/3AkUE.jpg width="300" align="right" alt="Refraction of a ray as it propagates through 3 concentric spheres.">
pvtrace is an open source tool which I am releasing free of research purposes under the GPL license. It is already a useful tool and has been used for luminescent concentrator research and geometric light-trapping for solar cell. My hope is that through collaboration pvtrace will grow ever more capable and be a useful tool for the community. At the moment, pvtrace is targeted as researchers who need to develop at ray-tracing tools but don't want to start from zero; it is not really aimed at "users". To join in follow the instructions below.

If you do interesting research with pvtrace please let me know! If you make any changes which enhance the code that I will be very happy to include them in the project.

**Please contact me regarding commercial use of this software, alternative licensing is available.**

***

## Getting started with pvtrace

I need to make installing pvtrace more user friendly, but until then please use pvtrace with its development environment.

### Getting the source code

1) Join [github.com](http://www.github.com)

2) Fork the project

![Fork the project](http://i.imgur.com/ceTAH.jpg)

3) [Set-up your SSH key following these instructions](http://help.github.com/set-up-git-redirect)

4) Use SSH and git to clone the repository onto your computer ![Use SSH and git to clone the repository onto your computer](http://i.imgur.com/cBhpV.png)

### Creating the development environment

1)  Download [Anaconda for Python 2.7](https://www.anaconda.com/distribution/) to create the environment.

2) Save the following to your computer as `environment.yml`,
 
```
name: pvtrace_env
channels:
  - defaults
  - pkgs/main
  - pkgs/free
dependencies:
  - certifi=2018.11.29=py27_0
  - numpy=1.6.2=py27_4
  - pip=19.0.1=py27_0
  - python=2.7.15=hcb6e200_7
  - setuptools=40.7.3=py27_0
  - sqlite=3.26.0=h0c8e037_0
  - vc=9=h7299396_1
  - vs2008_runtime=9.00.30729.1=hfaea7d5_1
  - wheel=0.32.3=py27_0
  - wincertstore=0.2=py27hf04cefb_0
prefix: C:\Users\daniel.farrell\AppData\Local\Continuum\anaconda3\envs\pvtrace_env
```

3) Using Anaconda Navigator click the `import` button. Name the new environment `python_env` and navigate to the `environment.yml` file you just saved. Now create the environment.

4) If running on Windows open a new Anaconda Prompt and type `activate pvtrace_env`. If running on MacOS or Linux open an new terminal window and type `source activate pvtrace_env`.

5) Add the folder named `pvtrace` (this is the one containing the README.md) to you system PYTHONPATH. On Windows you can do this in the command prompt `set PYTHONPATH=%PYTHONPATH%;C:\<path to pvtrace dir>\pvtrace`. On MacOS or Linux type `export PYTHONPATH=$PYTHONPATH:/<path to pvtrace dir>/pvtrace`. Obviously replace *<path to pvtrace dir>* with the real path! Note, this will add the path for this session only. If you close the window you will have to repeat this step. See below if you want to permanently add pvtrace to you PYTHONPATH.

### (Optional) Permanent PYTHONPATH changes

* On MacOS,

```
cd ~
echo PYTHONPATH="${PYTHONPATH}:/path/to/pvtrace/directory"; export PYTHONPATH; >> .profile
```

* On Linux,

```
cd ~
echo PYTHONPATH="${PYTHONPATH}:/path/to/pvtrace/directory"; export PYTHONPATH; >> .bash_rc
```

* On Windows see here ([HOW TO for Windows 7](http://www.windows7hacker.com/index.php/2010/05/how-to-addedit-environment-variables-in-windows-7/) and [HOW TO for Windows XP](http://support.microsoft.com/kb/310519) ).

### (Optional) Install VPython to visualise simulation

* In the Anaconda prompt or terminal window with the `pvtrace_env` activated,

```
pip install vpython
```
