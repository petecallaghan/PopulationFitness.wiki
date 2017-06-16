# Genetic Code
Each individual genetic code is represented as a concatenated string of bits, that map to real values in the range of 0 to Pi. Interpreting an individual's code and applying the fitness function comprises:
1. Split the string into distinct gene strings
1. Map each string gene to an integer
1. Map each integer to a real
1. Calculate the fitness against the real

# Generating the Generations
The model progresses year by year. Each year a proportion of the population dies, and a proportion of pairs of survivors produce offspring who inherit from their parents. The fitness function determines who dies each year. 

# Inheritance
Since each parent is represented as a string of bits, inheritance copies a combination of the parent's genes to the offspring. This done by splitting the mother's and father's genes at a point randomly selected for each offspring and copying the mother's from the left and the fathers's from the right of the split. 

# Mutation
Mutation is applied bit-by-bit to the entire gene of an offspring. A mutation probability controls the decision to mutate a gene bit or not, flipping the bit (1<->0) if it is to be mutated. 

# Data Structures
?
