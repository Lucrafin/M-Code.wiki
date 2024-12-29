Welcome to the M-Code wiki!

This section is about describing the most common uses of M-code.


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
```