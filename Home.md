# Welcome to the fpcost wiki!

Authors: Samuel D. Pollard and Hammad Ather

## Notes:
Let x be a vector.
  - f(y) = 1.0/sqrt(y)
  - norm2(x) = x . x =  x_1 * x_1 + x_2 * x_2 + ... + x_n * x_n;
  - x . y            =  x_1 * y_1 + ... + x_n * y_n
  - .* or ./ is MATLAB notation for "apply to each element of "
  - normalize_v0(x) = library implementation
  - normalize_v1(x) = x ./ sqrt(norm2(x))
  - normalize_v2(x) = x .* f(norm2(x))
  - normalize_v3(x) =
     y = f(norm2(x))
     x = x .* y
The goal is, for each version of normalize, to get 2 pieces of information
   1. The error
     How do we measure error?
     Do the operation in high precision, then low precision and compare
   2. The speed
     How to measure speed?
     1. Increase size of vector
     2. Increase number of times f is evaluated
     Some considerations when measuring performance
     "Twelve Ways to Fool the Masses When Giving Performance Results on
     Parallel Computers"
     https://www.davidhbailey.com/dhbpapers/twelve-ways.pdf
                                                                                 
 Way to distribute work
    - Sam's job will be to make the function skeletons and manage dependencies
    - Hammad's job will be to "scale things up" and put in timers correctly,
      put in random numbers correctly, and such things, and to print timers.
                                                                                 
Long-term goal (by end of summer '21)
    - QR Factorization (numerical linear algebra)
      Essentially this is doing a lot of normalizations of vectors or elements
      We wish to analyze the accuracy/speed tradeoff of different ways to do QR.
    - There are 3 main ways to do QR factorization
      1. Householder
      2. Standard QR
      3. Modified QR ("numerically stable")
                                                                                 
## Longer Term Next steps to do:
0. Measure performance
1. Get an implementation as fast as possible.
   b. Try vectorization
2. Do this for float4, float8, double8
   a. Then do, e.g., 100,000 iterations of this
3. Add in BLAS _DOT
   a. http://www.netlib.org/lapack/lug/node145.html

# 4/16 Next Steps
## Part 1: RNG
- Add files called `rand.hxx` and `rand.cxx`
- Make a class called `Generator` which does two things:
  1. Initialize a random number generator with a seed (as a class constructor).
     Constructor will look like `Generator(int seed, double a, double b)`.
  2. `gen` function which returns a random `double`.
- Example code in random_norm2 may help, also the `<random>`.
## Part 2: Random Normalized Vector
- Another class function called `std::vector<double> gen_vector(int length)`
## Part 3: Normalize a vector
- Inside `rand.cxx`, function called `void normalize(std::vector<double> x)`
   1. Compute <x,x>
   2. Multiply each element by 1/sqrt(<x,x>)
## Part 4: Timing this
   1. New file called `normalize.cxx` with a main
   2. Run timing for large-ish vector size (~2 seconds per vector normalization)
   3. Run 10 trials and print out each in a TSV
   4. Header will look like `Type\tOperation\tLength\tTime(s)`
   5. Run with the following: `make normalize`

## April 23rd
1. Make a new function called `void normalize_r(vector...)`
   which is almost the same as `normalize` but
   ```
   double rsqrt = 1/sqrt(norm(x));
   x[i] *= rsqrt;
   ```
2. Make a new function called `void normalize_xmm(double *x, int length)`
  which takes the pointer you already made as `myvector.data()`.
3. Do the same thing, but vectorized. (Look at `xmmintrin.h`) to vectorize the `normalize_xmm` function. There's an example in `rsqrt.cxx`