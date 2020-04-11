# Relational Operators

Relational operators is a programming language construct or operator that tests or defines some kind of relation between two entities. i.e. Check 2 expressions if the statement is true or false and return the result.

Note: there are no true and false in Calculator. If the statement is true, **1** is returned. If the statement is false, **0** is returned.

`=` `≠` `>` `<` `≥` `≤`

Syntax: {expression} {relational operator} {expression} 

Note: the expression has a higher precedence than relational operator. i.e. the expression will be calculated first then the check the expression.

Example: 87=59

Explanation: check if 87 is equals to 59, return 0 as the statements is false. (who knows if that true or false ? 🤪) 

### Exercise 1: What does 

1→A:1→B:3→C:1=A=B≠C≥A

returns?

<details><summary>ANS</summary>
<p>
1
Left to right one by one
</p>
</details>


### Exercise 2 : What does

1=1+3=1

returns?

<details><summary>ANS</summary>
<p>
0

It's actually 1=4=1
</p>
</details>

### Exercise 3 : What does

(1=1)+(3=1)

returns?

<details><summary>ANS</summary>
<p>
1

It's actually: 
execute 1=1 and 3=1 first then add the return value. i.e. 1+0=1
</p>
</details>

***
[Back to： Calculator Program MENU](https://github.com/spc-comp-soc/spc-cs-db/wiki/Calculator-Program-MENU)

[Next: Control Structure Commands](https://github.com/spc-comp-soc/spc-cs-db/wiki/Calc-Control-Structure-Commands)

[Home](https://github.com/spc-comp-soc/spc-cs-db/wiki)