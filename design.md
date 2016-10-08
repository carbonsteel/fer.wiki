# Design choices
## grammar
    <realm> := <domain-of-the-realm>* # root of the file
    
    <w> := /[ \n]*/
    <id> := <w> /[a-zA-Z]+/
    <variable-prefix> := <w> /\./
    <domain-of-the-realm> := <w> /domain/ <domain>
    <domain> := <id> <domain-definition>?
    <domain-definition> := <w> /\{/ <variable-definition>* <sub-domain-definition>* <transform-definition>* <w> /\}/ # at least one of any <=> /\{\}/ must not match
    <sub-domain-definition> := <w> /\|/ <domain>
    <variable-definition> :=  <variable-prefix> <id> <value-expression>? <domain-expression>?
    <value-expression> := <w> /\=/ <expression>
    <domain-expression> := <w> /\:/ <expression>
    <transform-definition> := <w> /\>/ <variable-definition>* <w> /\$/ <expression>
    <expression> := <id> <expression-arguments>? <expression-lookup>?
    <expression-arguments> := <w> /\(/ <expression-argument>+ <w> /\)/
    <expression-argument> := <variable-prefix> <id> <w> /\~/ <expression>
    <expression-lookup> := <w> /\// <expression>


## blanklessness
The language is void of any meaningful whitespace and stripping them completely from a file as no impact on the semantics of the program. Formatting in general is strongly based in personal preferences and the language should make complete abstraction of these things. When viewing or editing fer, the editor should format the code according to local preferences only.