 non-stationary population Genetic Algorithm.

David A. Coley

email d.a.coley@bath.ac.uk


Version = Feb 2016


-----------------------------------------------------------------------

The method is as follows:
Start by creating a population of binary strings, for example 1000110111 (in the end our string will we thousands of digits). Each string is an individual person (and is also called a member of the population).
Each string can be sub-divided into substrings, with the number of substrings being equal to the number of unknowns in the problem.
In a problem with only 2 unknowns and the string given above, the substrings would be 10001 and 10111, because each substring is the same length.
For this program we consider each human gene to be an unknown. So, if there are 25,000 genes in a person we will need 25,000 sub-strings (i.e. 25,000 unknowns).
Having formed the substrings we need to decode these into real numbers. This requires knowing the range the numbers might take. For example in a normal GA
we might be trying to find x1 and x2 such that sin(x1)*sin(x2) takes its maximum value when x1 and x2 can take values from 0 to pi. So in this case
the range is 0 to pi. (In general, there is no need for the substring to be the same length, although the coding is more difficult it it isn't,
but the range in general can be very different for each variable.)
Having obtained the binary substrings we can easily turn these into decimal integers. In this program the normal relationship between binary and
decimal integer is used, i.e. 00011 = 3. However, it is also common for genetic algorithms to use a grey coding for this step. Having got the
integers these are mapped to reals over the range. In this program we use a simple liner mapping, so for the problem just mentioned 00000=0 and
11111=pi=3.14159 with all values between being given by linear interpolation.
Having got the reals, these are inserted into the fitness function. The fitness of an individual is given by the value of the function.

Example if:
string = 1111100000
substrings = 11111 and 00000
reals = 3.14159 and 0.0
fitness of individual = sin(3.14159)*sin(0) = 0

In a normal GA we would use the fitness to decide if an individual gets to breed. And then replace some of the population with these new individuals.
And the total number of individuals (the population) would stay the same. Here we don't fix the population, nor do we decide who breeds. We simply decide who
lives. This means rather than the main loop in the GA being over generations, it is a loop over years. If more babies are born than people die the
population increases. We don't need to preferentially breed from the fittest individuals, because the fitter individuals live longer and hence have more
babies. However we do need a function that decides who dies. We could use the roulette wheel selection often seen in a GA. But as we know the value of the
peak of the fitness function we have other simpler possibilities. For example: IF fitness < 0.3 kill. Or IF fitness < RND kill.

Program outline:

declare subroutines
define all global constants
dimension all arrays - many of these will be redimensioned as the population grows
open the output files
create initial population of strings.
decode the population into substrings, integers and reals
find the fitness of each member of the population - there are a series of base fitness functions to choose from each with a slightly different
version during each epoch, with note: these cannot be negative

loop (over all years of the simulation)
   kill off any individuals that fail the fitness test.
   the array of individuals now has many missing slots where individuals have been killed - we need to shuffle the still alive individuals up to one end
   we do this with a temporary set of arrays (NewString, NewFitness, etc.) to hold the individuals still alive
   Now refill the original arrays that hold the population so all slots are used.
   Loop (over the whole population choosing pairs to mate)
       each pair produces one offspring via crossover (i.e. a baby uses some of the binary string from each parent
   end (loop)
   apply mutation to the babies
   insert the babies into the population (using subroutine Replace)
   decode the new population into substrings, integers and reals
   find the fitness of the individuals
   print various statistics about the population to the output files
end (loop)


Experimental outline
create a wide range of fitness functions and prove our hypothesis is true for all of them
create a wide range of changes in the fitness test and show our hypothesis is true for all of them
For example if fitness = sin(x1)+sin(x2) we might after a time change this to fitness in such a way that only a high
value is generated for very high values of x2. If sin(x2) was the ability to deal with dehydration due to impact of diarrhea
caused by a virus, then this would kill all but the finest. Although intellectually easy to think about in this
way, it is hard to think about how to change the fitness function in just the right way. For example, it must
continue to generate numbers over the same range as before (for example, 0 to 1).
The alternative approach would be to leave the fitness function static, but change the kill function.
For example, this might change from
   kill if fitness < RND
to
   kill if fitness < RND or x2 <0.99
this would easily kill off those unable to deal with the virus.

The program is currently split into MaxEpoch possible epochs. In each boundary the fitness function can be different (this could be changed to the kill function
being different in each epoch. The bounadries are held in the epoch() array.




