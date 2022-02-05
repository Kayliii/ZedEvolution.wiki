## Constants 

| Name | Value | Definition |
| -- | -- | :--: |
| pi | `3.1415926535898` | ![c1]
| e | `2.718281828459` | ![c2]
| phi | `1.6180339887499` | ![c3]
| tau | `6.2831853071796` | ![c4]
| inf | `Infinity` | ![c5]

[c1]: https://chart.apis.google.com/chart?cht=tx&chl=\pi=\frac{C}{d}
[c2]: https://chart.apis.google.com/chart?cht=tx&chl=e=\lim_{n\rightarrow\infty}\left(1%2b\frac{1}{n}\right)^{n}
[c3]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi=\frac{1%2b\sqrt{5}}{2}
[c4]: https://chart.apis.google.com/chart?cht=tx&chl=\tau=2\pi
[c5]: http://chart.apis.google.com/chart?cht=tx&chl=\infty

## Parameters 

| Name | Description |
| -- | -- |
| seconds | The amount of seconds that have passed since the start of the game. | 
| minutes | The amount of minutes that have passed since the start of the game. |
| hours| The amount of hours that have passed since the start of the game. |
| days | The amount of days that have passed since the start of the game. |

## Functions

When calling a function with a single argument, the parentheses may be omitted.

| Name | Parameters | Default | Description |
| -- | --: | -- | -- |
| min | x<sub>1</sub> … x<sub>n</sub> | | Finds the smallest argument.
| max | x<sub>1</sub> … x<sub>n</sub> | | Finds the largest argument.
| sign | n | | Finds the sign of `n`.
| abs | n | | Finds the absolute value of `n`.
| floor | n | | Rounds `n` down to a whole number.
| ceil | n | | Rounds `n` up to a whole number.
| log | n<br>base | <br>`e` | Logarithm of `n` in the given base.
| pow | x<br>y | | Raises `x` to the power of `y`
| exp | n | | Raises `e` to the power of `n`
| sqrt | n | | Takes the square root of `n`
| deg | n | | Converts `n` from radians to degrees.
| rad | n | | Converts `n` from degrees to radians.
| sin | n | | Finds the sine of `n`.
| cos | n | | Finds the cosine of `n`.
| tan | n | | Finds the tangent of `n`.
| cot | n | | Finds the cotangent of `n`.
| sec | n | | Finds the secant of `n`.
| csc | n | | Finds the cosecant of `n`.
| sinh | n | | Finds the hyperbolic sine of `n`.
| cosh | n | | Finds the hyperbolic cosine of `n`.
| tanh | n | | Finds the hyperbolic tangent of `n`.
| coth | n | | Finds the hyperbolic cotangent of `n`.
| sech | n | | Finds the hyperbolic secant of `n`.
| csch | n | | Finds the hyperbolic cosecant of `n`.
| asin | n | | Finds the arcsine of `n`.
| acos | n | | Finds the arccosine of `n`.
| atan | n | | Finds the arctangent of `n`.
| acot | n | | Finds the arccotangent of `n`.
| asec | n | | Finds the arcsecant of `n`.
| acsc | n | | Finds the arccosecant of `n`.
| asinh | n | | Finds the hyperbolic arcsine of `n`.
| acosh | n | | Finds the hyperbolic arccosine of `n`.
| atanh | n | | Finds the hyperbolic arctangent of `n`.
| acoth | n | | Finds the hyperbolic arccotangent of `n`.
| asech | n | | Finds the hyperbolic arcsecant of `n`.
| acsch | n | | Finds the hyperbolic arccosecant of `n`.

## Operators 

<table><thead><tr>
  <th>#</th>
  <th>Operator</th>
  <th>Type</th>
  <th>Associativity</th>
</tr></thead><tbody><tr>
  <td align="right">1</td>
  <td><code>( … )</code></td>
  <td><a href="#grouping">Grouping</a></td>
  <td>n/a</td>
</tr><tr>
  <td align="right" rowspan="2">2</td>
  <td><code>… %</code></td>
  <td><a href="#percent">Percent</a></td>
  <td rowspan="2">left-to-right</td>
</tr><tr>
  <td><code>… !</code></td>
  <td><a href="#factorial">Factorial</a></td>
</tr><tr>
  <td align="right" rowspan="3">3</td>
  <td><code>- …</code></td>
  <td><a href="#unary-minus">Unary Minus</a></td>
  <td rowspan="4">right-to-left</td>
</tr><tr>
  <td><code>+ …</code></td>
  <td><a href="#unary-plus">Unary Plus</a></td>
</tr><tr>
  <td><code>… ( … )</code></td>
  <td><a href="#functions">Function Call</a></td>
</tr><tr>
  <td align="right">4</td>
  <td><code>… ^ …</code></td>
  <td><a href="#exponentiation">Exponentiation</a></td>
</tr><tr>
  <td align="right" rowspan="3">5</td>
  <td><code>… * …</code></td>
  <td><a href="#multiplication">Multiplication</a></td>
  <td rowspan="6">left-to-right</td>
</tr><tr>
  <td><code>… / …</code></td>
  <td><a href="#division">Division</a></td>
</tr><tr>
  <td><code>… % …</code></td>
  <td><a href="#modulo">Modulo</a></td>
</tr><tr>
  <td align="right" rowspan="2">6</td>
  <td><code>… + …</code></td>
  <td><a href="#addition">Addition</a></td>
</tr><tr>
  <td><code>… - …</code></td>
  <td><a href="#subtraction">Subtraction</a></td>
</tr><tr>
  <td align="right" rowspan="3">7</td>
  <td><code>… , …</code></td>
  <td><a href="#sequence">Sequence</a></td>
</tr></tbody></table>

### Grouping

By surrounding an expression in parentheses its contents are always evaluated first.

```lua
4 * (2 - 1) --> 4
4 * 2 - 1 --> 7
```

### Percent

Divides by 100.

```lua
20% --> 0.2
```

### Factorial

Computes the factorial. The algorithm used is Nemes' approximation.

```lua
4! --> 24
```

### Unary Minus

Inverts the sign.

```lua
-(4) --> -4
-(-4) --> 4
```

### Unary Plus

Does nothing, but is provided as a complement to the unary minus.

### Exponentiation

Computes the exponent.

```lua
4^2 --> 16
```

### Multiplication

Multiplies its operands.

```lua
6 * 3 --> 18
```

### Division

Divides its operands.

```lua
6 / 3 --> 2
```

### Modulo

Computes the remainder.

```lua
5.4 / 2 --> 1.4
```

### Addition

Adds its operands.

```lua
3 + 2 --> 5
```

### Subtraction

Subtracts its operands.

```lua
3 - 2 --> 1
```

### Sequence

Groups its operands together. Only usable inside a grouping operator. Its use case is to allow calling functions with multiple arguments.

Using it outside of function calls will only cause the first item in the sequence to be returned.

```lua
max(2, 10, 7) --> 10
```