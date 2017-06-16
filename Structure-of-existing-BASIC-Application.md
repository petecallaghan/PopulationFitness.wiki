# Genetic Code Representation
Each individual genetic code is represented as a concatenated string of bits, that map to real values in the range of 0 to Pi. Interpreting an individual's code and applying the fitness function comprises:
1. Split the string into distinct gene strings
1. Map each string gene to an integer
1. Map each integer to a real
1. Calculate the fitness against the real

# Generating the Generations
The model progresses generation by generation. Each generation corresponds to 10 year elapsed time intervals against the epochs of fitness functions. 

Each generation a proportion of the population dies, and a proportion of pairs of survivors produce offspring who inherit from their parents. The fitness function determines who dies each generation. Each epoch has its own fitness function. 

# Inheritance
Since each parent is represented as a string of bits, inheritance copies a combination of the parent's genes to the offspring. This done by splitting the mother's and father's genes at a point randomly selected for each offspring and copying the mother's from the left and the fathers's from the right of the split. 

Each parent has just a single offspring each year at maximum. 

Mates chosen are adjacent in the collection of individuals. Because the collection is linear, with new generations appended to the end and deaths distributed, adjacent individuals are close in age but unrelated.

# Mutation
Mutation is applied bit-by-bit to the entire gene of an offspring. A mutation probability controls the decision to mutate a gene bit or not, flipping the bit (1<->0) if it is to be mutated. 

# Model Configuration
* Number of genes per individual
* Size of genes (bits per gene)
* Number of years to run the model
* Probability an individual gene bit will be mutated
* Maximum age of an individual - no individual will survive longer than this value. Note that this is the same for all individuals
* Maximum breeding age of an individual. Note that this is the same for all individuals
* Minimum breeding age of an individual. Note that this is the same for all individuals
* Epochs in which the fitness function changes 
* Fitness function(s)

# Key Data Structures

* 2D array of gene bits: Strings[ individuals, gene bits]
* 2D array of gene integers: Integers[ individuals, genes ]
* 2D array of mapped gene real numbers: Unknowns[ individuals, genes ]
* 2D array of fitness results: Fitness[ individuals ]
* 2D array of individual ages : Age[ individuals ]
* 1D array of epochs [ epoch ]
* 2D array of offspring gene bits : BabyStrings[ individuals, gene bits]

The modifications to the population are managed by copying some of these structures at each generation. 
