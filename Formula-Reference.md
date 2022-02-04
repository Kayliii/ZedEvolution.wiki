## Constants 

## Parameters 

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
  <td align="right">2</td>
  <td><code>… ( … )</code></td>
  <td><a href="#functions">Function Call</a></td>
  <td rowspan="3">left-to-right</td>
</tr><tr>
  <td align="right" rowspan="2">3</td>
  <td><code>… %</code></td>
  <td><a href="#percent">Percent</a></td>
</tr><tr>
  <td><code>… !</code></td>
  <td><a href="#factorial">Factorial</a></td>
</tr><tr>
  <td align="right" rowspan="2">4</td>
  <td><code>- …</code></td>
  <td><a href="#unary-minus">Unary Minus</a></td>
  <td rowspan="3">right-to-left</td>
</tr><tr>
  <td><code>+ …</code></td>
  <td><a href="#unary-plus">Unary Plus</a></td>
</tr><tr>
  <td align="right">5</td>
  <td><code>… ^ …</code></td>
  <td><a href="#exponentiation">Exponentiation</a></td>
</tr><tr>
  <td align="right" rowspan="3">6</td>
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
  <td align="right" rowspan="2">7</td>
  <td><code>… + …</code></td>
  <td><a href="#addition">Addition</a></td>
</tr><tr>
  <td><code>… - …</code></td>
  <td><a href="#subtraction">Subtraction</a></td>
</tr><tr>
  <td align="right" rowspan="3">8</td>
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

## Functions

