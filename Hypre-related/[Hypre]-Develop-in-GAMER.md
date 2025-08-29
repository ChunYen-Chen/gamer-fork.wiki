The hypre related files are under `src/Hypre`. The machine precision of hypre is controlled by `real_hypre`, so hypre can have different machine precision from GAMER.

## Add a new hypre solver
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

   <details>

   <summary><u><I>Example: <code>src/Hypre/Hypre_PrepareSingleLevel.cpp</code></i></u></summary>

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

   <details>

   <summary><u><i>Example: <code>src/Hypre/Hypre_FillArrays.cpp</code></i></u></summary>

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

   <details>

   <summary><u><i>Example: <code>src/Hypre/Hypre_UpdateArrays.cpp</code></i></u></summary>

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

1. `Hypre_Aux_Record()`

   The last thing you need to do is to record the solve information.

   <details>

   <summary><u><i>Example: <code>src/Hypre/Hypre_Aux_Record.cpp</code></i></u></summary>

   ``` c++
   ...

   void Hypre_Aux_Record( const Hypre_SolveType_t SolveType, const int lv, const int iteration, const real residual )
   {

      ...

      switch ( SolveType )
      {
         ...
         case HYPRE_SOLVE_TYPE_NEW:  sprintf( SolveName, "NewSolver" );  break;
         default :
            Aux_Error( ERROR_INFO, "incorrect parameter %s = %d !!\n", "SolveType", SolveType );
      } // switch ( SolveType )

      ...

   } // FUNCTION : Hypre_Aux_Record
   ```
   </details>

> [!IMPORTANT]
> Thanks to hypre implementation, we do not need to modify the code a lot to use GPU resources.
> When using GAMER with hypre, all data arrays interacting with the hypre matrix/vector (`Hypre_A`, `Hypre_b`, and `Hypre_x`) must be allocated on the GPU device.
> <details>
>
> <summary><u><i>Example: <code>Hypre_UpdateArrays_Poisson()</code></i></u></summary>
>
> ```c++
> void Hypre_UpdateArrays_Poisson( const int lv, const int SaveSg_Pot )
> {
>
>    ...
>
>    real_hypre *pote;
> #  ifdef GPU
>    cudaMallocManaged( &pote, sizeof(real_hypre) * CUBE(PS1), cudaMemAttachGlobal );
> #  else
>    pote = new real_hypre [CUBE(PS1)];
> #  endif
>
>    for (int PID=0; PID<amr->NPatchComma[lv][1]; PID++)
>    {
>       HYPRE_CHECK_FUNC(   HYPRE_SStructVectorGetBoxValues( Hypre_x, part, amr->patch[0][lv][PID]->cornerL, amr->patch[0][lv][PID]->cornerR, var, pote )   );
>       ...
>    } // for (int PID=0; PID<amr->NPatchComma[lv][1]; PID++)
>
> #  ifdef GPU
>    cudaFree( pote );
> #  else
>    delete [] pote;
> #  endif
>
> } // FUNCTION : Hypre_UpdateArrays_Poisson
> ```
> </details>

## Usage
Please add the following line to where you like the hypre solver works. (Modify it if needed)
``` c++
Hypre_Solver( HYPRE_SOLVE_TYPE_NEW, lv, TimeNew, TimeOld, dt, Poi_Coeff, SaveSg_Flu, SaveSg_Mag, SaveSg_Pot );
```
> [!IMPORTANT]
> You might want to call `Buf_GetBufferData()` before or after the hypre solver to collect the ghost-zone data and send the solved data to all ranks.


## References
1. [Hypre GitHub](https://github.com/hypre-space/hypre)
2. [Hypre Document](https://hypre.readthedocs.io/en/latest/index.html)
3. [Hypre GPU wiki page](https://github.com/hypre-space/hypre/wiki/GPUs)