# Commands list &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// ‘|’ means or

`?`

Description: Asking for input and assign the input value to the variable.

Syntax: ?→{variable}

Example: ?→A

Explanation: assign (→) the input to variable A.

`→`

Description: Assign the left value to the variable on the right. RHS can be variable only.

Syntax: {expression | ?}→{variable}

Example: 1→X:X+1→X

Explanation: assign 1 to X(now X = 1) then add 1 to X. (result: X = 2.)

`:`

Description: Separates statements. Does not stop program execution.

Syntax: {Statement}:{Statement}:{Statement}:{Statement}

Example: 1→X:X+1→X

`◢`

Description: pause the program then output the result of current execution. No need `:` if you use ◢

Syntax: {Statement}◢{Statement} 

Example: ?→B◢B<sup>2</sup>◢

Explanation: display the input of B. And then display the square of B.

If user input 3. 3 is displayed then 9 is displayed.

***
[Back to： Calculator Program MENU](https://github.com/spc-comp-soc/spc-cs-db/wiki/Calculator-Program-MENU)

[Next: Relational Operators](https://github.com/spc-comp-soc/spc-cs-db/wiki/Calc-Relational-Operators)

[Home](https://github.com/spc-comp-soc/spc-cs-db/wiki)