### Questions
1. [Can I run concurrent simulations?](#concurrent)
2. [Why when I change the refractive index of a material does nothing happen?](#composite_index)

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

### Creating a RAM disk to speed up disk writes<a id="ram_disk"></a>

Hard disk write operations are about 1000x slower than accessing the computers RAM. For this reason, when the database file is being constantly written to the hard drive write time can be improved significantly by using a RAM disk. A RAM disk is an abstraction which allocates a section RAM memory and makes it available to the user as if it was an attached hard disk. This way the hard disk access speed will not limit your computation. 

This can be done in the following way on Linux:

 
`mkdir /tmp/pvtrace` - generate your work folder

`mount -t tmpfs -o size=64M tmpfs /tmp/pvtrace` - make the work folder a 64 MB RAM disk (might require root permissions)

Now copy your pvtrace files including your execution script to the work folder.

`chmod -R 700 /tmp/pvtrace` - give the file owner write,read and execute permissions on this folder

Now you can run your execution script at full speed!