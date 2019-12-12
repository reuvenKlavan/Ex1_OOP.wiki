<a href="https://fontmeme.com/star-wars-font/"><img src="https://fontmeme.com/permalink/191212/53ab14666e6719dc4539dfa378b50ee0.png" alt="star-wars-font" border="0"></a>
# The Polynom 

The polynom class represents a Polynom with add, multiply functionality witch can receive any kind of addition and subtraction of monom type objects of the form "ax^b + cx^d +e" while 'a','c' and 'e' belongs to the real numbers, and 'b' and 'd' belong to the natural numbers.

## Polynom also supports the following:
1. Riemann's Integral.
2. Finding a numerical value between two values (currently support root only f(x)=0).
3. Derivative

## The Polynom has the following functions:
1. f function - this method return the value of a Monom for the value 'x'.
2. add - adds 2 polynoms by sending every monom of p1 to the method add monom.
3. substract - substracts polynoms by multiplying every monom in p1 by -1 and adding the new monom to current polynom.
4. multiply - multiplies 2 polynoms, first creates array of polynoms in the size of p1, for every copy polynom in that array multiplies by monom from p1, and in the end summs these polynoms in the array and we get a multiplication of 2 polynoms.
5. equals - checks if this == p1 by the number of monoms in both of them and by there value.
6. isZero - check if f(x) = 0.
7. root - finds approximately x2 so f(x2) == 0, while x2 is: x0 <= x2 <= x1 (1 , f(x2) < eps (2
8. copy - copies polynom.
9. derivative - goes over every monom in this polynom and derives the monoms.
10. area - calculats approximately the area between x0, x1 and over x axis using reimann integral.
11. iterator - the iterator of monoms array list.
12. toString - Strings this polynom.