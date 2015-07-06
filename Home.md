# How to run the programm?

Execute the programm in `\main` with 
 ```
.\run  
```

and specify 11 inputparameters.  
1. Number of timesteps  
2. Number of Monte Carlo steps  
3. Network size  
4. Network type ("fully_connected" , "random", small_world", "ring" or "lattice")  
5. Average degree  
6. Average initial state  
7. Mean preference   
8. Variance of preference  
9. Mean interaction strength  
10. Variance of coupling constant  
11. Outputfile name  
12. Seed for random number generator     
13. Rewiring probability in Watts-Strogatz algorithm (optional)  



Or store them in a txt-file ``input`` and execute

 ```
.\run  < input
```

# Tools
...

# How to compile the code?

## Install libraries

### PETsC


### Armadillo

[Armadillo](http://en.wikipedia.org/wiki/Armadillo_%28C%2B%2B_library%29) is a C++ linear algebra library. The syntax is deliberately similar to Matlab 

If not present already, install LAPACK, Boost and BLAS  with 

 ```
sudo apt-get install liblapack-dev
sudo apt-get install libblas-dev
sudo apt-get install libboost-dev
```

Install Armadillo using

``sudo apt-get install libarmadillo-dev``

You're done installing Armadillo!

## Compile

```
make
```