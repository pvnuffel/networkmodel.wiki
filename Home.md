# How to run the programm?

Execute the progrmm in `\main` with 
 ```
.\run  
```

and specify 11 inputparameters.
* Number of timesteps
* Number of Monte Carlo steps
* Network size
* Average degree
* Network type ("fully_connected" , "random", small_world", "ring" or "lattice")
* Average initial state
* Average preference
* Variance of preference
* Average coupling constant
* Variance of coupling constant
* Seed for random number generator 

Or store them in a txt-file ``input`` and execute

 ```
.\run  < input
```

# How to compile the code?

## Install some packages

### Armadillo

Armadillo is a C++ linear algebra library. The syntax is deliberately similar to Matlab 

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

