Welcome to the M-Code wiki!

This section is about describing the most common uses of M-code.

Exempel: The sum of the first n natural numbers is given by the formula: (n * (n + 1)) / 2.



```
List.Accumulate(
   list as list,
   seed as any,
   accumulator as function,
) as any

```
```
// Output 15
 List.Accumulate(
    {1..5},
    0,
    (s, c) => s + c
 )

//            s    c    s + c
// Step 1:    0    1      1
// Step 2:    1    2      3
// Step 3:    3    3      6
// Step 4:    6    4     10
// Step 5:   10    5     15

```
```
// Output {2, 4, 6, 8, 10}
 List.Accumulate(
    { 1..5 },
    {},
    (s, c) => s & { c * 2 }
 )

```
```

List.Generate(
   initial as function,
   condition as function,
   next as function,
   optional selector as nullable function,
) as list

```
```
// Output {2, 4, 6, 8, 10}
List.Generate(
    () => 2,
    each _ <= 10,
    each _ + 2
 )
```
```
List.TransformMany(
   list as list,
   collectionTransform as function,
   resultTransform as function,
) as list

```
```
List.TransformMany(
     { 1..5 },                   
     ( x )    => { List.Repeat( {0}, 5 ) },          // x is an element in the input list.
     ( x, y ) => List.ReplaceRange( y, x-1, 1, {1} ) // x is an element from the original list, and 
                                                     // y is an element from the intermediate list generated in the first stage
)
// Output
// { 1, 0, 0, 0, 0 }
// { 0, 1, 0, 0, 0 }
// { 0, 0, 1, 0, 0 }
// { 0, 0, 0, 1, 0 }
// { 0, 0, 0, 0, 1 }

```
```
// Extract individual digits from a number and represent them as a list

( n ) => if n <= 9 then { n } else @f( Number.IntegerDivide( n, 10 ) ) & { Number.Mod( n, 10 ) }

```
```

// Function to calculate the factorial of a number recursively
let
    Factorial = (number as number) as number =>
        if number = 0 then
            1
        else
            number * @Factorial(number - 1)
in
    Factorial

```

