The framework uses [PMLib](https://github.com/avr-aics-riken/PMlib) as its embedded profiling tool. Though PMLib is not as powerful as the famous [TAU](http://tau.uoregon.edu) Performance System, the functions it provided are enough for the current requirements, and it is easily installed and used. 

PMLib records execution performance of a user code and reports the summary. It is able to use for both serial and parallel environments including hybrid(OpenMP & MPI) code. We developed a mini wrapper class for PMLib so that you can also use the framework normally without PMLib. If using PMLib for profiling, you must build and install it firstly, and then use the compile option ```-D _PMLIB_``` to activate it. 

PMLib provided several makefile templates for various platforms within its documents, only very few modification is need to compile and install it. It also support [PAPI](http://icl.cs.utk.edu/papi/) for use of hardware performance counter. In the current release,  four type operations are monitored:
* The execution time of the coarse solver, and the total iterations of linear solver within it
* The execution time of the fine solver, and the total iterations of linear solver within it
* The network communication time along the time parallel direction, including receiving and sending
* The global residual and convergence check time

The report of PMLib is as following:

