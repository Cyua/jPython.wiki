#lexer的token
```
//number
INTEGER_CONST = 'INTEGER_CONST'
REAL_CONST    = 'REAL_CONST'
//operators
PLUS          = 'PLUS'
MINUS         = 'MINUS'
MUL           = 'MUL'
DIV           = 'DIV'
MOD           = 'MOD'
OPPO          = 'OPPO'//取反
AND           ='AND'
OR            ='OR'
//assign
PLUSE         ='PLUSE'
MINUSE        ='MINUSE'
MULE          ='MULE'
DIVE          ='DIVE'
MOLE          ='MOLE'
ANDE          ='ANDE'
ORE           ='ORE'
NOTE          ='NOTE'
//compare
GREATER		  = 'GREATER'
LESS		  = 'LESS'
EQUAL         = 'EQUAL'
GREATERE      ='GREATERE'
LESSE         ='LESSE'
NOTE          ='NOTE'
//brackets
LPAREN        = 'LPAREN'
RPAREN        = 'RPAREN'
MLPAREN       = 'MLPAREN'
MRPAREN       = 'MRPAREN'
LLPAREN       = 'LLPAREN'
LRPAREN       = 'LRPAREN'
//identifer
ID            = 'ID'
//assign
ASSIGN        = 'ASSIGN'
//signals
COLON         = 'COLON'
EOF           = 'EOF'

RESERVED_KEYWORDS = {
    'def': Token('def', 'def'),
    'break': Token('break', 'break'),
    'if': Token('if', 'if'),
    'else': Token('else', 'else'),
    'elif': Token('elif', 'elif'),
    'for': Token('for', 'for'),
    'in': Token('in', 'in'),
    'and': Token('and', 'and'),
    'not': Token('not', 'not'),
    'continue': Token('continue', 'continue'),
    'while': Token('while', 'while'),
    'return': Token('return', 'return'),
}


class Token():
{
	return 'Token({type}, {value})'.format(
            type=self.type,
            value=repr(self.value)
        )
}
```