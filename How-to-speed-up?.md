As soon as you want to throw 10000 photons you will notice, that the **CPU load does not reach its maximum**, and yet it takes quite a bit of computation time. The reason for that might be, that the database is being constantly written on the hard drive. You can circumvent that by running PVtrace in a **RAMdisk**. This way the hard disk access speed will not limit your computation. 
This can be done in the following way:

### Linux 
`mkdir /tmp/pvtrace` - generate your work folder

`mount -t tmpfs -o size=64M tmpfs /tmp/pvtrace` - make the work folder a 64 MB RAMdisk (might require root permissions)

Now copy your PVtrace files including your execution script to the work folder.

`chmod -R 700 /tmp/pvtrace` - give the file owner write,read and execute permissions on this folder

Now you can run your execution script at full speed!