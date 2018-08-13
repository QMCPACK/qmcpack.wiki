When new features are added, tests are required.

# Integration tests
1) Have a very long run (many blocks >=2000) and possibly wide (many nodes) to generate reference data. This reduces both the error bar and the error bar of the error bar (10x samples than long test, 100x samples than short test). A folder named qmc-ref containing input.xml, scalar.dat and output file is required with the commit. The number of blocks should be about 200 to avoid large text files (a simple way to obtain these files is to redo the reference run with 10x fewer blocks and 10x more steps).
2) Generate the short/long run input files. Use the reference error bar to appropriately estimate the error bar for the long and short tests. These error bars are sqrt(10+1) and sqrt(100+1) times larger than the very long reference.
10x grade is not a hard requirement but ref >= 10 long, long >= 10 short are required.
3) Short tests must be less than 20 sec VMC, 1 min OPT/DMC on a 16 core Xeon processor.  Long tests are preferably in the 5-10min range.  For systems containing more than just a few electrons submitting only a long test may be appropriate.

A convenient way to proceed is as follows:
1) Perform a run ~30s in length on a 16 core machine (200 blocks min) using the CPU version of the code with 16 MPI and 1 thread per MPI.  Decide if the resulting error bar is meaningful for a test.  If so, short and long tests should be created.  If not, possibly only a long test is appropriate.
2) Perform a reference run by increasing steps and blocks by 10x each (2000 blocks) and obtain reference mean and error bars. Long and short test error bars are then sqrt(100+1) and sqrt(10+1) of the reference.
3) Generate reference scalar data by redoing the reference run with 200 blocks and 100x steps.  These data are should be committed in a qmc-ref directory with the test.
4) Create short (1x blocks, 1x steps) and long (1x blocks, 10x steps) input files (200 blocks each).  Make one set of input files for cpu runs (walkers=1) and another for gpu runs (walkers=16).
5) Create CMakeLists.txt by following the example in other tests.  CPU runs should include at least a 4 mpi, 4 thread test since this tests OpenMP, MPI, and any possible interactions between them.  A GPU test should have 1 mpi and 16 threads.
6) Create a README file with information describing the tests and the reference data.
7) Check that the tests run properly with ctest on your local machine.
8) Submit a pull request with the final tests.  