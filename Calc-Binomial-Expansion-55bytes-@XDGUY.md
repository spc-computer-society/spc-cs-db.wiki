Binomial Expansion @XDGUY

Note: **C** is the button `nCr` i.e. `shift` `÷` **M-** is `shift` `-`

`^(` is the button `^` (left side of `log`)

***

| Code                                                        | Some explanation                            | Accumulative Byte (just to check if you input correctly) |
| :----------------------------------------------------------: |  :-----------------------------------------:| :--:|
| ?→A:?→B:?→C:?→D:?→Y:M **M-**:                                | Initialize M to 0                           | 23  |
| While Y≥M:Y**C**M×A^(Y-M)C^(M◢                              | Combination(Y,M) * pow(A,Y-M) * pow(C,M)    | 42  |
| B(Y-M◢                                                      | power of X                                  | 48  |
| DM◢                                                         | power of Y                                  | 51  |
| 1**M+**:WhileEnd                                            | increment operator                          | 55  |         

***
Note: follow the format of (Ax<sup>B</sup> + Cy<sup>D</sup>)<sup>Y</sup>

<details><summary>Examples</summary>
<pre>
Expand (3x<sup>2</sup>-2y<sup>3</sup>)<sup>3</sup>

3 `EXE` 2 `EXE` -2 `EXE` 3 `EXE` 3 `EXE`

Output:
27: coefficient of the 1st term is 27, `EXE`
6: the power of x, `EXE`
0: the power of Y, `EXE`
∴ first term is 27x<sup>6</sup>y<sup>0</sup>

-54: coefficient of the 2nd term is -54, `EXE`
4: the power of x, `EXE`
3: the power of Y, `EXE`
∴ first term is -54x<sup>4</sup>y<sup>3</sup>

36: coefficient of the 3rd term is 36, `EXE`
2: the power of x, `EXE`
6: the power of Y, `EXE`
∴ first term is 36x<sup>2</sup>y<sup>6</sup>

-8: coefficient of the 4th term is -8, `EXE`
0: the power of x, `EXE`
9: the power of Y, `EXE`
∴ first term is -8x<sup>0</sup>y<sup>9</sup>

∴ (3x<sup>2</sup>-2y<sup>3</sup>)<sup>3</sup> = 27x<sup>6</sup>-54x<sup>4</sup>y<sup>3</sup>+36x<sup>2</sup>y<sup>6</sup>-8y<sup>9</sup>

</pre>

<pre>
Expand (5x<sup>3</sup>+1)<sup>4</sup>

5 `EXE` 3 `EXE` -1 `EXE` 0 (as the power of x or y is 0) `EXE` 4 `EXE`

Output:
625: coefficient of the 1st term is 27, `EXE`
12: the power of x, `EXE`
0: as there is no x or y `EXE`
∴ first term is 27x<sup>6</sup>y<sup>0</sup>

-54: coefficient of the 2nd term is -54, `EXE`
4: the power of x, `EXE`
3: the power of Y, `EXE`
∴ first term is -54x<sup>4</sup>y<sup>3</sup>

36: coefficient of the 3rd term is 36, `EXE`
2: the power of x, `EXE`
6: the power of Y, `EXE`
∴ first term is 36x<sup>2</sup>y<sup>6</sup>

-8: coefficient of the 4th term is -8, `EXE`
0: the power of x, `EXE`
9: the power of Y, `EXE`
∴ first term is -8x<sup>0</sup>y<sup>9</sup>

∴ (3x<sup>2</sup>-2y<sup>3</sup>)<sup>3</sup> = 27x<sup>6</sup>-54x<sup>4</sup>y<sup>3</sup>+36x<sup>2</sup>y<sup>6</sup>-8y<sup>9</sup>

</pre>
</details>