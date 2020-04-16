# Quadratic equation with delta and vertex


| Code                                        | Some explanation                            | Accumulative Byte (just to check if you input correctly) |
| :----------------------------------------------------------: |  :-----------------------------------------:| :--:|
|?→A:?→B:?→C:                                               | _asking for input_                          | 12 |
|B<sup>2</sup>-4AC→D:                                       | _find delta, D for delta._                  |  21 |
|If D<0: Then D◢                                           | _if delta < 0 then output delta._            | 29 |
|Else (-B+√(D))÷2A→X◢(-B-√(D))÷2A→Y◢D◢IfEnd:                | _Else find root which is stored in X and Y_  | 62 |
|-B┘2A◢-D┘4A◢                                             | _Output the x and Y -coordinate of vertex._   | 74 |

Note: X+Y is the sum of root and XY is the product of root. (if delta < 0.)

Must input in the form of **Ax<sup>2</sup>+Bx+C**

(Recommended in fx-3650 P II as it do not have FMLA 01)

<details><summary>Examples</summary>
<p>

<pre> **1. find the root and the coordinate of vertex of 6x<sup>2</sup> + 11x - 35 = 0.**

Input 6 `exe` 

11 `exe` 

-35 `exe`

output first root (1.666666667) press a<sup>b/c</sup> to convert to fraction (5┘3)

`exe`

output second root (-3.5) press a<sup>b/c</sup> to convert to fraction (-7┘2)

`exe`

output delta (961)

`exe`

output X-coordinate of vertex (-33)

`exe`

output Y-coordinate of vertex (-2883┘2)

`exe`

program ended. `AC` to exit. 

Answer: root is X = 5┘3 OR X = -7┘2, Vertex(-33, -2883┘2)

</pre>

<pre> **2. 4x<sup>2</sup> - 7x + 12 = 0.**

Input 4 `exe` 

-7 `exe` 

12 `exe`

output delta (-143) as delta < 0, no roots

`exe`

output X-coordinate of vertex (14)

`exe`

output Y-coordinate of vertex (143)

`exe`

program ended. `AC` to exit.

</pre>
</p>
</details>

***
[Back to： Calculator Program MENU](https://github.com/spc-comp-soc/spc-cs-db/wiki/Calculator-Program-MENU)

[Home](https://github.com/spc-comp-soc/spc-cs-db/wiki)

