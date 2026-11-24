# LAB08 - Parallel Programming

In this lab I worked with MPI. The task was to calculate the sum of an array with 10000 elements using different numbers of processes.

I completed the missing parts in PartialSum.c.

I used MPI_Allgather to collect the sizes of local arrays, MPI_Scatterv to send parts of the array to each process and MPI_Reduce to get the final sum.

My computer:
- Intel Core i7-4600U
- 2 physical cores and 4 logical processors
- Ubuntu WSL

## Running the program

I compiled the program with make.

Commands I used:

    mpirun -n 2 ./PartialSum
    mpirun --oversubscribe -n 4 ./PartialSum
    mpirun --oversubscribe -n 8 ./PartialSum

## Results

2 processes:
- Elements per process: 5000
- Scatter time: 0.000075 sec
- Reduce time: 0.000016 sec
- Total sum: 50005000

4 processes:
- Elements per process: 2500
- Scatter time: 0.001166 sec
- Reduce time: 0.000858 sec
- Total sum: 50005000

8 processes:
- Elements per process: 1250
- Scatter time: 0.004406 sec
- Reduce time: 0.000013 sec
- Total sum: 50005000

At first I had an error when I tried to run the program with 4 and 8 processes. I used --oversubscribe and then the program worked.

The final sum was the same in all three tests. More processes did not make the program faster in every test because the array is small and my computer has only 2 physical cores.

In this lab I learned how to split an array between processes and how to get the total sum using MPI.
