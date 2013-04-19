### refractive index
If you tried altering the refractive index of your material in the execution script to let's say 1.7 using:
`pmma = Material(absorption_data=abs, emission_data=ems, quantum_efficiency=0.0, refractive_index=1.7)`,
 you probably did not obtain any different result from the previous refractive index setting. 

This is because within _Materials.py_ the class `CompositeMaterial(object)` overwrites the value of the refractive index with its own setting in the `__init__` - method. The `super(Material, self).__init__()` is supposed to prevent that, by inheriting the changed settings in the execution script. However it does not work, if no refractive index has been specified, while invoking the `CompositeMaterial(object)` class.

### solution
Invoke `CompositeMaterial(object)` with the refractive index of let's say 1.7 as follows:
`lsc.material = CompositeMaterial([pmma, fluro_red], refractive_index=1.7))` rather than only
`lsc.material = CompositeMaterial([pmma, fluro_red])`