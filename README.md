# ParallelMatMul
MPI + GPU implenetaion of matmul

How to run on HPC hip 

hipcc main.cpp     -I/opt/rocm-7.1.0/include     -L/opt/rocm-7.1.0/lib     -lamdhip64     -I/opt/ohpc/pub/mpi/openmpi4-gnu12/4.1.8/include     -L/opt/ohpc/pub/mpi/openmpi4-gnu12/4.1.8/lib     -lmpi     -lmpi_cxx     -o main

mpirun -np 2 ./HW2_mGPU
