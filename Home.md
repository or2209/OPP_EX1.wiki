![](https://pbs.twimg.com/profile_images/1803503995/function_logo_400x400.gif)
# Welcome to the Object Oriented Programming EX1 wiki



# Function List
## Monom
our MONOM class is represented from shape:(-/+)Ax^b or (-/+)Ax or (-/+)A

- Monom(double a, int b) (constructor)

    init a new monom such that: a=cofficient, b=power.
 - Monom() (constructor)

          init a new monom zero such that: a=0 , b=0.

  - Monom(Monom ot)
            get a Monom ot and init our monom to Monom ot.

   - Monom derivative()
             creat a derivative to our monom.
    - double f(double x)

           Calculates the function value at the point get value x.
      - boolean isZero()

             return true if the monom is zero, else false.
      - Monom(String s)

                 get a string and convert to monom if the input string not legal-throw
exception.
      - void add(Monom m)
          get a Monom m and add it our monom.(only if the powers are equals).
       - boolean equals (Object Temp)
          get Object Temp, we check if temp is type of monom. if yes, we check that
                    our monom is equals to temp.
         - void multipy(Monom d) 
                    multiply our monom with monom d.
          - String toString()
                     convert our monom to string such as: (-/+)Ax^b or (-/+)Ax or (-/+)A.
           - Monom getNewZeroMonom()
                      return zero monom.


# POLYNOM

our POLYNOM realized by LinkedList of Monoms so that each element of the list is
Monom.

the polynom is represented from shape: (-/+)Ax^b(-/+)Bx(-/+)c |bâN A,B,CâR.

   - POLYNOM(): (constructor)

                 init a new polynom-zero polynom
   - Polynom(String s);(constructor)

                  init a Polynom from a String and build a polynom such as: (-/+)Ax^b(-/+)Bx(-/+)
   - f(double x)

                  Calculates the function value at the point get value x
   - void add(Polynom_able p1)

                   get a Polynom_able p1 and add p1 it from our polynom class
   - void add(Monom m1)

                     get a Monom m1 and and add m1 it from our polynom class
   - String toString()

                      convert our Polynom to string such as: (-/+)Ax^b(-/+)Bx(-/+)c
   - void substract(Polynom_able p1)

                        get a Polynom_able p1 and substract p1 it from our polynom class
   - void multiply(Polynom_able p1)

                        get a Polynom_able p1 and multiplies it by our polynom class
   - boolean equals(Polynom_able p1)

                        get a Polynom_able p1 and check if p1 is equals to our ploynom class
   - boolean isZero()

                        check if our polynom is a zero polynom
   - double root(double x0, double x1, double eps)

                         search Resets to function on Coordinate system. if x0>x1 our program swap them.(we assume that the user wrong).                                                                     
                         the search based on the intermidiate sentence
   - Polynom_able copy()

                          do a deep copy of polynom class
   - Polynom_able derivative()

                        creat a derivative to our polynom
   - double area(double x0, double x1, double eps)

                          given a 2 values:x0,x1-calculate the positive area of the polynom in range
                          of this values. the area calculate based reiman integral.if x0>=x1 the area is zero.
   - void multiply(Monom m1)

                          get a Monom m1 and multiply with our polynom class.

# Complex function
   -void plus(function f1)

                        Add to this complex_function the f1 complex_function

   -void mul(function f1)

                       Multiply this complex_function with the f1 complex_function

  -void mul(function f1)

                       Divides this complex_function with the f1 complex_function

  -void max(function f1)

                      Computes the maximum over this complex_function and the f1 complex_function
   
-void min(function f1)

                      Computes the minimum over this complex_function and the f1 complex_function
   
 -void comp(function f1)

                     This method wrap the f1 complex_function with this function: this.f(f1(x))
    
-function left()
                  returns the left side of the complex function
     
-function right()

                  returns the right side of the complex function

     -operation getop()

                  get the operation of the complex function

     this class is works like polynom and monom class, Performs mathematical operations on complex functions.
    In addition, the functions can be initialized through a text file and the complex function can be copied                  to the file.
   There is another function that accepts parameters and draws functions
   Another function exercised in this class is a function that reads parameters from the Jason file and draws    the function by parameters.In addition, the functions can be initialized through a text file and the complex function can be copied to the file.
There is another function that accepts parameters and draws functions
Another function exercised in this class is a function that reads parameters from the Jason file and draws the function by parameters.

# example draw function

`Polynom test = new Polynom("x");

       Polynom test1 = new Polynom("-x");

       ComplexFunction temp = new ComplexFunction(Operation.Times,test,test1);

       ComplexFunction temp1 =new ComplexFunction(Operation.Times,test, new Polynom("x"));

       Functions_GUI a = new Functions_GUI();

       a.add(temp);

       a.add(temp1);

       a.drawFunctions(1000, 600, new Range(-10,10), new Range(-5,15),600);`
![](https://i.postimg.cc/hPBK2Pq1/git.jpg)