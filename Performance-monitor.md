The framework uses [PMLib](https://github.com/avr-aics-riken/PMlib) as its embedded profiling tool. Though PMLib is not as powerful as the famous [TAU](http://tau.uoregon.edu) Performance System, the functions it provided are enough for the current requirements, and it is easily installed and used. 

PMLib records execution performance of a user code and reports the summary. It is able to use for both serial and parallel environments including hybrid(OpenMP & MPI) code. We developed a mini wrapper class for PMLib so that you can also use the framework normally without PMLib. If using PMLib for profiling, you must build and install it firstly, and then use the compile option ```-D _PMLIB_``` to activate it. 

PMLib provided several makefile templates for various platforms within its documents, only very few modification is need to compile and install it. It also support [PAPI](http://icl.cs.utk.edu/papi/) for use of hardware performance counter. In the current release,  four type operations will be monitored automatically:
* The execution time of the coarse solver, and the total iterations of linear solver within it
* The execution time of the fine solver, and the total iterations of linear solver within it
* The network communication time along the time parallel direction, including receiving and sending
* The global residual and convergence check time

The report of PMLib is intuitive.
```
# PMlib Basic Report -------------------------------------------------------

    Timing Statistics Report from PMlib version 5.8.1
    Linked PMlib supports: MPI, OpenMP, no-HWPC, no-OTF
    Host name : ITO Supercomputer in Kyushu University
    Date      : 2018/03/13 : 19:48:12
    The PinT performance test framework
    Parallel Mode:   FlatMPI (320 processes)


    Total execution time            = 8.975789e+03 [sec]
    Total time of measured sections = 8.975789e+03 [sec]

    Exclusive sections statistics per process and total job.
    Inclusive sections are marked with (*)

    Section         |    call  |        accumulated time[sec]           | [user defined counter values ]
    Label           |          |      avr   avr[%]     sdv    avr/call  |      avr      sdv    speed
    ----------------+----------+----------------------------------------+----------------------------
    F Solver        :        5   6.039e+03  67.28  3.61e+01  1.208e+03    5.000e+05  0.00e+00   0.00 Mflops
    Recv Slice      :        6   1.914e+03  21.32  8.06e+02  3.189e+02    0.000e+00  0.00e+00   0.00 MB/sec
    Residual        :        5   7.299e+02   8.13  4.64e+02  1.460e+02    0.000e+00  0.00e+00   0.00 Mflops
    C Solver        :        6   2.928e+02   3.26  4.02e+02  4.881e+01    2.174e+03  3.12e+03   0.00 Mflops
    Send Slice      :        6   3.134e-01   0.00  9.95e-01  5.224e-02    0.000e+00  0.00e+00   0.00 MB/sec
    ----------------+----------+----------------------------------------+----------------------------
    Sections per process         7.062e+03     -Exclusive CALC sections-  5.022e+05             0.00 Mflops
    ----------------+----------+----------------------------------------+----------------------------
    Sections total job           7.062e+03     -Exclusive CALC sections-  1.607e+08             0.02 Mflops

# PMlib Process Report --- Elapsed time for individual MPI ranks ------

Label  F Solver
Header ID  :     call   time[s] time[%]  t_wait[s]  t[s]/call   counter     speed
Rank     0 :        5  6.061e+03   67.5  3.638e+01  1.212e+03  5.000e+05  8.249e+01 Flops
Rank     1 :        5  6.061e+03   67.5  3.638e+01  1.212e+03  5.000e+05  8.249e+01 Flops
Rank     2 :        5  6.061e+03   67.5  3.638e+01  1.212e+03  5.000e+05  8.249e+01 Flops
Rank     3 :        5  6.061e+03   67.5  3.638e+01  1.212e+03  5.000e+05  8.249e+01 Flops
Rank     4 :        5  6.061e+03   67.5  3.638e+01  1.212e+03  5.000e+05  8.249e+01 Flops
Rank     5 :        5  6.061e+03   67.5  3.638e+01  1.212e+03  5.000e+05  8.249e+01 Flops
```
The format and the contents of the report are as follows:
* basic report
  * section label : the name of monitored operation
  * call : the number of the monitored section being invoked
  * accumulated time[sec]：
    * avr : average accumulated time
    * avr[%] : the ratio of the whole time
    * sdv : the standard deviation
    * avr/call : the consumed time for per calling
  * flop counts or byte counts : the quantity of computing or network communication 
    * avr : average accumulated amount of computing or data transferring 
    * sdv ： the standard deviation
    * the speed of computing or the network communication
* detail report (for each MPI process)
   * Header ID: MPI process rank ID
   * call ： the number of monitored section being called
   * time[s] : the used time in the process
   * time[%] : the ratio of the used time in the current process to the maximal one in all the processes
   * t wait[s] : the idle time for waiting all other processes to complete the section
   * t[s]/call :  average time for per call
   * flop j msg : the quantity of computing or data transferring
   * speed : the speed of computing or the throughput of data transferring

You can also add any monitored section as needed, please see the example code in the ```Driver``` class.