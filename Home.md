```
<DEFAULT> TOKEN : {
<ASTERISK: "*">
| <BACKSLASH: "\\">
| <BACKTICK: "`">
| <CHAR_SEQUENCE: (~["*","\\","`",":","-","0"-"9",".","=",">","[","(","<","]",")","_"," ","\t","\r","\n"])+>
| <COLON: ":">
| <DASH: "-">
| <DIGITS: (["0"-"9"])+>
| <DOT: ".">
| <EOL: (" " | "\t")* ("\r" | "\n" | "\r\n")>
| <EQ: "=">
| <ESCAPED_CHAR: "\\" ["*","\\","`",":","-","0"-"9",".","=",">","[","(","<","]",")","_"]>
| <GT: ">">
| <IMAGE_LABEL: "image:">
| <LBRACK: "[">
| <LPAREN: "(">
| <LT: "<">
| <RBRACK: "]">
| <RPAREN: ")">
| <SPACE: " ">
| <TAB: "\t">
| <UNDERSCORE: "_">
}
```