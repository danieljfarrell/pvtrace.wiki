### Questions
1. [Can I run concurrent simulations?](#concurrent)
2. [Why when I change the refractive index of a material does nothing happen?](#composite_index)
3. [What units should I use for absorption coefficient data?](#absorption_spectra)
4. [What file format should I use for input data?](#abs_format)
5. [What does the data mean in the output file (optical efficiency etc.)?](#output_format)

### Tips
1. [Creating a RAM disk to speed up disk writes](#ram_disk)


***


### Can I run concurrent simulations?<a id="concurrent"></a>

Even though ray-tracing is [embarrassingly parallel](http://en.wikipedia.org/wiki/Embarrassingly_parallel), pvtrace is currently single treated; it cannot (yet) perform ray-tracing concurrently. These is not fundamental limitation, it just has not yet been implemented. Below is a suggestion on how to improve the speed of simulation.

Concurrence can be achieved (in an inconvenient form) simply by executing the same script multiple times. When the simulation end, the raw data (exported histograms of statistics) can be merged, this will improve the smoothness of the results. When you execute the script multiple times make sure that the each instance write to a separate database file by changing the _database_file_ keyword argument when instantiating a `Tracer` object,

`tracer = Trace(scene=scene, ..., seed=None, database_file="/tmp/pvtracedb.sql")`

Notice that `seed=None` in the above line. This is important as it will ensure different streams of random numbers for each instance of the script.

### Why when I change the refractive index of a material does nothing happen?<a id="composite_index"></a>

When you create a `Material` object in pvtrace it takes, amongst other things, a value of refractive index. This is used to determine the probability of reflection, and the angle of refraction at interfaces. If you are interested in ray-tracing transparent optics such as lens, then you simply need to setup your scene using `Material` objects. However, if you want to simulate a material which is host to luminescent dyes the approach described above does not work. For example, if you create a pmma and dye material with different refractive index,

`pmma = Material(absorption_data=abs, emission_data=ems, quantum_efficiency=0.0, refractive_index=1.5)`
`dye  = Material(absorption_data=abs, emission_data=ems, quantum_efficiency=1.0, refractive_index=1.7)`

Then group these materials using the `CompositeMaterial` class,

`pmma_with_dye = CompositeMaterial([pmma, fluro_red])` **incorrect**

The information regarding the refractive index data is lost. In pvtrace a material can only have one value of refractive index. To change the refractive index when using combined host-dye materials a value of refractive index needs to be specified when creating the `CompsiteMaterial`,

`pmma_with_dye = CompositeMaterial([pmma, fluro_red], refractive_index=1.7)` **correct**

Note that [Effective medium theory](http://en.wikipedia.org/wiki/Effective_medium_approximations) should be used to calculate an appropriate value for the refractive index of a composited material.

### What units should I use for absorption coefficient data?<a id="absorption_spectra"></a>

_pvtrace_ uses the natural logarithm formulation of the [Lambert-Beer Law](http://en.wikipedia.org/wiki/Beer%E2%80%93Lambert_law). That means, that the absorption spectra used must be represented as logarithms of the absorption with basis e=2.71... . If you are provided with absorption spectra represented as decadic logarithms of the absorption (basis 10) you will have to convert your log10(abs) to base e,

![Conversion from base-10 to base-e absorption coefficient.](http://i.imgur.com/E02OjNi.png)

The units of absorption coefficient are expected to be *per meter*. For spectral data the x-axis is expected to be in units of *nanometers*.

### What is the data format for input data such as absorption coefficient?<a id="abs_format"></a>

For example, to make a material using the bundled absorption coefficient data file _fluro-red.abs.txt_,

    file = os.path.join(PVTDATA, 'dyes', 'fluro-red.abs.txt')
    abs = load_spectrum(file)
    fluro_red = Material(absorption_data=abs, emission_data=ems, quantum_efficiency=0.95, refractive_index=1.5)

The spectrum _fluro-red.abs.txt_ is a text-file with two values per line, which are separated by a tab-stop or space. The first value is the wavelength (in nanometers) the second is the absorption coefficient (in inverse meters). When using your own data with _pvtrace_ please convert you absorption coefficient files to base e and place them in the work folder as such `work_folder/pvtrace/data/dyes/`.

### What does the data mean in the output file (optical efficiency etc.)?<a id="output_format"></a>

If you run one of the example scripts for a basic luminescence concentrator the output will summerise where all of the input photons ended up. Let's look at the output file lines:

    Run Time:  1692.63570747

Simply the tun time in seconds.

    Technical details:
    Generated 1000
    Killed 	49
    Thrown 	951

*Generated* is the number of rays that you specified to use for the simulation. However, ray tracing is not perfect and sometime if an error occurs or a ray is trapped in an infinite loop there needs to be a termination criteria. For these reasons sometimes rays are terminated and their presence is erased from history. *Killed* tells you the number of rays that were terminated, *Thrown* simply tells you *Generated* - *Killed*. That is, *Thrown* is the actual number of rays that entered the scene and died of natural causes.

    Summary:
    Optical efficiency 26.3932702419 %
    Photon efficiency 92.7444794953 %

By default the *Optical efficiency* is defined as the fraction of entering rays which exit from the edge surfaces. This follows the classical luminescence concentration configuration in which solar cells are attached to the edges. The *Photon efficiency* is the ratio of all entering photons to all exiting photons; it gives you a feel for the non-radiative losses in the system.

The next two blocks summarise the end point location of the photons. For connivence we distinguish between *'luminescence photons'* (those emitted by a material) and *'solar photons'* (those which are unabsorbed).

    Luminescent photons:
    left 	5.67823343849 %
    near 	8.20189274448 %
    far 	6.8349106204 %
    right 	5.67823343849 %
    top 	8.72765509989 %
    bottom 	8.30704521556 %
    lost    7.25552050473 %
    
    Solar photons (transmitted/reflected):
    left 	0.0 %
    near 	0.0 %
    far 	0.0 %
    right 	0.0 %
    top 	4.52155625657 %
    bottom 	44.7949526814 %

Note that,
 
1. For luminescence photons *'left 5.7%'* means that 54 (i.e. 951 * 5.7%) of the rays exited the left surfaces.

2. Similarly for solar photons 'left 0.0%', 'top 4.5%' and 'bottom 44.8%' mean that no rays from the light source exited from the left surface, and 4.5% of the incident rays exited the scene by reflecting from the top and 44% of the incident rays where transmitted through without being absorbed.

In summary the output files provides a nice overview for the fate of entering rays for a very simply bare plastic sheet containing dyes. For more details simulation it would be better to includes solar cells layers where you wish to collect photons and simply count the rays which hit those layers to determine the optical efficiency for you specific configuration. 

### Creating a RAM disk to speed up disk writes<a id="ram_disk"></a>

Hard disk write operations are about 1000x slower than accessing the computers RAM. For this reason, when the database file is being constantly written to the hard drive write time can be improved significantly by using a RAM disk. A RAM disk is an abstraction which allocates a section RAM memory and makes it available to the user as if it was an attached hard disk. This way the hard disk access speed will not limit your computation. 

This can be done in the following way on Linux:

 
`mkdir /tmp/pvtrace` - generate your work folder

`mount -t tmpfs -o size=64M tmpfs /tmp/pvtrace` - make the work folder a 64 MB RAM disk (might require root permissions)

Now copy your pvtrace files including your execution script to the work folder.

`chmod -R 700 /tmp/pvtrace` - give the file owner write,read and execute permissions on this folder

Now you can run your execution script at full speed!