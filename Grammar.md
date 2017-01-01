### 规则  
- 缩进统一为4空格
- 一行只有一条语句，不使用封号  

### treeNode
```javascript
class treeNode{
    constructor(parentPtr, nName, nType, nValue, leftChild, rightChild, next){
        this.parentPtr = parentPtr;
        this.nName = nName;
        this.nType = nType;
        this.nValue = nValue;
        this.leftChild = leftChild;
        this.rightChild = rightChild;
        this.next = next;
    }
}
```

### nType节点(string类型)  
- "NUMBER"
- "STRING"
- "LIST"
- "FUNC"
- "FUNC_CALL"
- "LOOP"
- "BRANCH"
- "RESERVED"
- "IDENTIFIER"
- "ASSIGN"
- "EXPR"

### 各节点类型示例(属性为null的省略)
```
node.nType = "NUMBER"/"STRING"
node.nValue = 1/"hahaha"
```

```
node.nType = "LIST"
node.leftChild = var1
node.rightChild = node2

var1.nType = "NUMBER"/"STRING"/"IDENTIFIER"

node2.leftChild = var2
node2.rightChild = node3

...
```

```
node.nType = "FUNC"
node.nName = "exampleFunctionName"
node.leftChild = var1 //IDENTIFIER类型
node.rightChild = funcBody

var1.rightChild = var2 //若没有第二个参数则为null
...
```

```
node.nType = "FUNC_CALL"
node.nName = "testFunc"
node.leftChild = argListNode
```


```
node.nType = "LOOP"
node.nName = "FOR"/"WHILE"
node.leftChild = forCase/ whileCase
node.rightChild = forBody/ whileBody
```

```
node.nType = "BRANCH"
node.leftChild = ifStmt
node.rightChild = elseStmt

ifStmt.nType = "IF"
ifStmt.leftChild = caseNode
ifStmt.rightChild = bodyNode

elseStmt.nType = "ELSE"
elseStmt.leftChild = null
elseStmt.rightChild = bodyNode
```

```
node.nType = "IDENTIFIER"
node.nName = "x"
node.nValue = 0   //list index
```

```
node.nType = "EXPR"
node.nName = [
  "PLUS",     // +
  "MINUS",    // -
  "MUL",      // *
  "DIV",      // /
  "MOD",      // %
  "GREATER",  // >
  "LESS",     // <
  "EQUAL",    // ==
  "GREATERE", // >=
  "LESSE",    // <=
  "NOTE",     // !=
  "AND",      // &&
  "OR",       // ||
  "not",      // !
  "IN",       // in
  "NOTIN",    // not in
]
node.leftChild = leftNode
node.rightChild = rightNode
```

```
node.nType = "ASSIGN"
node.nName = "*=", "+=", "-=", "/=", "%=", "="
node.leftChild = identifier
node.rightChild = exprNode
```

```
node.nType = "RESERVED"
node.nName = "break", "return", "continue", "print", "true", "false"
node.leftChild = printBody (其他为null)
```

### BNF
```
<single_input>: NEWLINE | <simple_stmt> | <compound_stmt> NEWLINE

<funcdef>: 'def' NAME <parameters> ':' <suite>
<parameters>: '(' [<varargslist>] ')'
<varargslist>:  <fpdef> [',' <fpdef> ]
<fpdef>: NAME 
<suite>: <simple_stmt> | NEWLINE INDENT <stmt>+ DEDENT

<stmt>: <simple_stmt> | <compound_stmt>
<simple_stmt>: <small_stmt> NEWLINE
<small_stmt>: (<expr_stmt> | <print_stmt> | <flow_stmt>)


<expr_stmt>: <test> (<augassign> (<test>) | {'=' (<test>)})
<augassign>: ('+=' | '-=' | '*=' | '/=' | '%=' | '&=' | '|=' | '^=' |)

<print_stmt>: 'print' ( [ <test> {',' <test>} [','] ] )
<flow_stmt>: <break_stmt> | <continue_stmt> | <return_stmt>
<break_stmt>: 'break'
<continue_stmt>: 'continue'
<return_stmt>: 'return' [<test>]


<compound_stmt>: <if_stmt> | <while_stmt> | <for_stmt> |  <funcdef> | 
<if_stmt>: 'if' <test> ':' <suite> {'elif' <test> ':' <suite>} ['else' ':' <suite>]
<while_stmt>: 'while' <test> ':' <suite> ['else' ':' <suite>]
<for_stmt>: 'for' <exprlist> 'in' <test> ':' <suite> ['else' ':' <suite>]


<test>: <or_test> 
<or_test>: <and_test> {'or' <and_test>}
<and_test>: <not_test> {'and' <not_test>}
<not_test>: <comparison> | 'not' <not_test> 

<comparison>: expr {comp_op expr}
<comp_op>: '<'|'>'|'=='|'>='|'<='|'!='|'in'|'not' 'in'
<expr>: <xor_expr> {'|' <xor_expr>}
<xor_expr>: <and_expr> {'^' <and_expr>}
<and_expr>: <arith_expr> {'&' <arith_expr>}    //位操作省略了，不实现了
<arith_expr>: <term> {('+'|'-') <term>}
<term>: <factor> {('*'|'/'|'%') <factor>}
<factor>: ('+'|'-'|'~') <factor> | <factor1>   //正负号暂时未实现
<factor1>: <atom> {<trailer>}
<atom>: ('(' [<testlist_comp>] ')' |
       '[' [<listmaker>] ']' |
       NAME | NUMBER | STRING+)

<listmaker>: <test> ( {',' <test>} [','] )
<testlist_comp>: <test> ( {',' <test>} [','] )

<trailer>: '(' [<arglist>] ')' 
<exprlist>: <expr> {',' <expr>} [',']
<arglist>: {<test> ','} (<test> [','])


```