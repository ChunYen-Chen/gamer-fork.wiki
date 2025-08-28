The hypre related files are under `src/Hypre`. The machine precision of hypre is controlled by `real_hypre`, so hypre can have different precision from GAMER.

## Develop
To setup your hypre solver, you have to modify the followings:
1. Add a new solve type (`HYPRE_SOLVER_TYPE_NEW`) of `Hypre_SolveType_t` in `include/Typedef.h`.
   ``` c++
   // solve type
   typedef int Hypre_SolveType_t;
   const Hypre_SolveType_t
      HYPRE_SOLVE_TYPE_POISSON = 1,
      HYPRE_SOLVE_TYPE_NEW     = 2;
   ```

1. `Hypre_PrepareSingleLevel()`

   This function prepares hypre grid, stencil, graph, matrix, and vectors.
   When you complete, the code should be like this:

   <details>

   <summary><code>src/Hypre/Hypre_PrepareSingleLevel.cpp</code></summary>

   ``` c++
   static void Hypre_PrepareSingleLevel_New( const int lv );

   ...

   void Hypre_PrepareSingleLevel( const Hypre_SolveType_t SolveType, const int lv )
   {

      switch ( SolveType )
      {
         ...
         case HYPRE_SOLVE_TYPE_NEW:
            Hypre_PrepareSingleLevel_New( lv );
            break;
         default:
            Aux_Error( ERROR_INFO, "incorrect parameter %s = %d !!\n", "SolveType", SolveType );
      } // switch ( SolveType )

   } // FUNCTION : Hypre_PrepareSingleLevel

   ...

   void Hypre_PrepareSingleLevel_New( const int lv )
   {
      ... your code here ...
   }
   ```

   </details>

1. `Hypre_FillArrays()`

   Before solving the equations, Copy GAMER arrays to hypre matrix and vectors.
   When you complete, the code should be like this:

   <details>

   <summary><code>src/Hypre/Hypre_FillArrays.cpp</code></summary>

   ``` c++
   static void Hypre_FillArrays_New( const int lv, ... );

   ...

   void Hypre_FillArrays( const Hypre_SolveType_t SolveType, const int lv, const double TimeNew, const real Poi_Coeff,
                          const int SaveSg_Pot )
   {

      switch ( SolveType )
      {
         ...
         case HYPRE_SOLVE_TYPE_NEW:
            Hypre_FillArrays_New( lv, ... );
            break;
         default:
            Aux_Error( ERROR_INFO, "incorrect parameter %s = %d !!\n", "SolveType", SolveType );
      } // switch ( SolveType )

   } // FUNCTION : Hypre_FillArrays

   ...

   void Hypre_FillArrays_New( const int lv, ... )
   {
      ... your code here ...
   }
   ```

   </details>

1. `Hypre_UpdateArrays()`

   After you solve the `Hypre_x` array, you might want to pass back the arrays from hypre.
   When you complete, the code should be like this:

   <details>

   <summary><code>src/Hypre/Hypre_UpdateArrays.cpp</code></summary>

   ``` c++
   static void Hypre_UpdateArrays_New( const int lv, ... );

   ...

   void Hypre_UpdateArrays( const Hypre_SolveType_t SolveType, const int lv, const int SaveSg_Flu,
                            const int SaveSg_Mag, const int SaveSg_Pot )
   {

      switch ( SolveType )
      {
         ...
         case HYPRE_SOLVE_TYPE_NEW:
            Hypre_UpdateArrays_New( lv, ... );
            break;
         default:
            Aux_Error( ERROR_INFO, "incorrect parameter %s = %d !!\n", "SolveType", SolveType );
      } // switch ( SolveType )

   } // FUNCTION : Hypre_UpdateArrays

   ...

   void Hypre_UpdateArrays_New( const int lv, ... )
   {
      ... your code here ...
   }
   ```

   </details>

## GPU
Thanks to hypre implementation, we do not need to modify the code a lot to use the GPU source.
The only thing you need to worried about in GAMER is that the array you passed to hypre API must be allocated on GPU device. For example, the code in `Hypre_UpdateArrays_Poisson()`:
```c++
void Hypre_UpdateArrays_Poisson( const int lv, const int SaveSg_Pot )
{

   ...

   real_hypre *pote;
#  ifdef GPU
   cudaMallocManaged( &pote, sizeof(real_hypre) * CUBE(PS1), cudaMemAttachGlobal );
#  else
   pote = new real_hypre [CUBE(PS1)];
#  endif

   for (int PID=0; PID<amr->NPatchComma[lv][1]; PID++)
   {
      HYPRE_CHECK_FUNC(   HYPRE_SStructVectorGetBoxValues( Hypre_x, part, amr->patch[0][lv][PID]->cornerL, amr->patch[0][lv][PID]->cornerR, var, pote )   );
      ...
   } // for (int PID=0; PID<amr->NPatchComma[lv][1]; PID++)

#  ifdef GPU
   cudaFree( pote );
#  else
   delete [] pote;
#  endif

} // FUNCTION : Hypre_UpdateArrays_Poisson
```

## Usage


## References
1. [Hypre GitHub](https://github.com/hypre-space/hypre)
2. [Hypre Document](https://hypre.readthedocs.io/en/latest/index.html)
3. [Hypre GPU wiki page](https://github.com/hypre-space/hypre/wiki/GPUs)