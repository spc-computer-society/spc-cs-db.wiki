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