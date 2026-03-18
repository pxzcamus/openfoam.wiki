1. system/forceCoeffs.  **patchAxis** 和 **lRef** 只在计算力矩（moment)时才会用到，如果不关心力矩，只关心Cd和Cl，这两个参数可以不管。
[https://www.cfd-china.com/topic/3709/%E5%85%B3%E4%BA%8Eforcecoeffs%E7%9A%84%E4%B8%80%E7%82%B9%E9%97%AE%E9%A2%98/2](url)

2. pimpleFoam vs simpleFoam vs pisoFoam vs icoFoam
* icoFoam is **transient **solver for **incompressible, laminar flow of Newtonian fluids.**

* pimpleFoam is **large time-step transient** solver for **incompressible, flow using the PIMPLE(merged PISO-SIMPLE) algorithm.**

* pisoFoam is **transient** solver for **incompressible flow.**
Turbulence modelling is generic, i.e. laminar, RAS or LES may be selected.

* simpleFoam is **steady-state** solver for **compressible, turbulent flow**