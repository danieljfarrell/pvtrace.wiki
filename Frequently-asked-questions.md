# Speeding up simulations

Even though ray-tracing is [http://en.wikipedia.org/wiki/Embarrassingly_parallel](embarrassingly parallel), pvtrace is currently single treated; it cannot (yet) perform ray-tracing concurrently. These is not fundamental limitation, it just has not yet been implemented. Below is a suggestion on how to improve the speed of simulation.

### Concurrent simulations

Concurrence can be achieved (in an inconvenient form) simply by executing the same script multiple times. When the simulation end, the raw data (exported histograms of statistics) can be merged, this will improve the smoothness of the results. When you execute the script multiple times make sure that the each instance write to a separate database file by changing the _database_file_ keyword argument when instantiating a `Tracer` object,

`tracer = Trace(scene=scene, ..., seed=None, database_file="/tmp/pvtracedb.sql")`

Notice that `seed=None` in the above line. This is important as it will ensure different streams of random numbers for each instance of the script.

### Creating a RAM disk on Linux

Hard disk write operations are about 1000x slower than accessing the computers RAM. For this reason, when the database file is being constantly written to the hard drive write time can be improved significantly by using a RAM disk. A RAM disk is an abstraction which allocates a section RAM memory and makes it available to the user as if it was an attached hard disk. This way the hard disk access speed will not limit your computation. 

This can be done in the following way on Linux:

 
`mkdir /tmp/pvtrace` - generate your work folder

`mount -t tmpfs -o size=64M tmpfs /tmp/pvtrace` - make the work folder a 64 MB RAM disk (might require root permissions)

Now copy your pvtrace files including your execution script to the work folder.

`chmod -R 700 /tmp/pvtrace` - give the file owner write,read and execute permissions on this folder

Now you can run your execution script at full speed!