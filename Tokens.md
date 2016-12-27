#lexer的token
```
//number
var INTEGER_CONST = 'INTEGER_CONST'
var REAL_CONST    = 'REAL_CONST'
//operators
var PLUS          = 'PLUS'
var MINUS         = 'MINUS'
var MUL           = 'MUL'
var DIV           = 'DIV'
var MOD           = 'MOD'
var OPPO          = 'OPPO'//取反
var AND           ='AND'
var OR            ='OR'
//assign
var PLUSE         ='PLUSE'
var MINUSE        ='MINUSE'
var MULE          ='MULE'
var DIVE          ='DIVE'
var MOLE          ='MOLE'
var ANDE          ='ANDE'
var ORE           ='ORE'
var NOTE          ='NOTE'
var ASSIGN        = 'ASSIGN'
//compare
var GREATER		  = 'GREATER'
var LESS		  = 'LESS'
var EQUAL         = 'EQUAL'
var GREATERE      ='GREATERE'
var LESSE         ='LESSE'
var NOTE          ='NOTE'
//brackets
var LPAREN        = 'LPAREN'
var RPAREN        = 'RPAREN'
var MLPAREN       = 'MLPAREN'
var MRPAREN       = 'MRPAREN'
var LLPAREN       = 'LLPAREN'
var LRPAREN       = 'LRPAREN'
//identifer
var ID            = 'ID'
//signals
var COLON         = 'COLON'
var EOF           = 'EOF'
var INDENT        = 'INDENT'
/*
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
*/
//class = 'reserved' type = 'reserved'
var RESERVED_KEYWORDS = new Array('def','break','if','else','elif','for','in','and','not','continue','while','return');

function getNextToken(str){
	var Token = new Object();
	if...
		Token.category = ;
		Token.type = ;
		Token.value = ;
	return Token
}

//返回token一维数组
function getToken(line){
	var tokens = New Array();
	for (i=0;i<line.length();i++){
		tokens[i]=getNextToken(line[i]);
	}
	return tokens
}

function Lexer (text){
	//content按行拆分原程序
	var content = New Array();
	content = text.split("\n");
	//res为token对象的二维数组
	var res = New Array();
	for(i=0;i<content.length();i++){
		res[i]= New Array();
	}
	for(k=0;k<content.length();k++){
	//line为每行token的集合
		var line = New Array();
		line = content[k].split(" ");
		res[i] = getToken(line);
	}
	return res
}
```