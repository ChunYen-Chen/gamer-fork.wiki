## File structure

## `Hypre_Solver()`
1. `Hypre_PrepareSingleLevel()`

Prepare hypre grid, stencil, graph, matrix, and vectors.

2. `Hypre_FillArrays()`

Fill the hypre matrix and vectors.

3. `Hypre_Solve()`

Solve the wanted vector.

4. `HYPRE_CHECK_FUNC(   HYPRE_SStructVectorGather( Hypre_x )   );`

Gather the data from all ranks.

5. `Hypre_UpdateArrays()`

Update GAMER arrays.

6. `Hypre_Free()`

Release hypre resources.

7. `Hypre_Aux_Record()`

Record the information of hypre solver.

## Usage


## References
1. [Hypre GitHub](https://github.com/hypre-space/hypre)
2. [Hypre Document](https://hypre.readthedocs.io/en/latest/index.html)