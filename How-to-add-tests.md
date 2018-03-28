When new features are added, tests are required.

# Integration tests
1) Have a very long run (lots of steps and many blocks) and wide (many nodes) to generate reference data. This reduces both the error bar and the error bar of the error bar (10x samples than long test, 100x samples than short test). A folder named qmc-ref containing input.xml, scalar.dat and output file is required with the commit. The number of blocks should be less than 200 to avoid large text files.
2) generate the short/long run input file. Use the reference error bar to appropriately estimate the error bar for the long and short tests. These error bars are sqrt(10+1) and sqrt(100+1) times larger than the very long reference.
10x grade is not a hard requirement but ref >= 10 long, long >= 10 short are required.
3) short tests must be less than 20 sec VMC, 1 min OPT/DMC on a 16 core Xeon processor.