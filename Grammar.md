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
- "FOR"
- "WHILE"
- "IDENTIFIER"
- "OPERATOR"
- "EXPR"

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


<test>: <or_test> ['if' <or_test> 'else' <test>]
<or_test>: <and_test> {'or' <and_test>}
<and_test>: <not_test> {'and' <not_test>}
<not_test>: <comparison> | 'not' <not_test> 

<comparison>: expr {comp_op expr}
<comp_op>: '<'|'>'|'=='|'>='|'<='|'!='|'in'|'not' 'in'
<expr>: <xor_expr> {'|' <xor_expr>}
<xor_expr>: <and_expr> {'^' <and_expr>}
<and_expr>: <arith_expr> {'&' <arith_expr>}
<arith_expr>: <term> {('+'|'-') <term>}
<term>: <factor> {('*'|'/'|'%') <factor>}
<factor>: ('+'|'-'|'~') <factor> | <factor1>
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