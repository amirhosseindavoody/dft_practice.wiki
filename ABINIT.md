# Compiling issues:
There was an error related to compiling 
``` fortran
call random_seed(put=seed)
```
in file m_vcoul.f90. We had to change the size of **seed** variable to 33 and change the initialization condition right before we call ```random_seed(put=seed)```.