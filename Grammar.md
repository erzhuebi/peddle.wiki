# peddle Grammar (EBNF)

## Program
program        = { declaration } ;
declaration    = structDecl | functionDecl ;

## Structs
structDecl     = "struct" ident "{" fieldDecl* "}" ;
fieldDecl      = ident ":" type ;

## Functions
functionDecl   = "fn" ident "(" [ paramList ] ")" [ ":" type ] block ;

paramList      = param { "," param } ;
param          = ident ":" type ;

## Block
block          = "{" varDecl* stmt* "}" ;

## Variables
varDecl        = "var" ident ":" type ;

## Types
type           = baseType | arrayType | structType ;
baseType       = "byte" | "char" | "int" | "bool" ;
arrayType      = baseType "[" number "]" ;
structType     = ident ;

## Statements
stmt           =
      assignStmt
    | callStmt
    | whileStmt
    | ifStmt
    | returnStmt ;

## Assignment
assignStmt     = lvalue "=" expr ;

lvalue         =
      ident
    | ident "[" expr "]"
    | ident "." ident ;

## Function Calls
callStmt       = ident "(" [ argList ] ")" ;
argList        = expr { "," expr } ;

## Control Flow
whileStmt      = "while" expr block ;
ifStmt         = "if" expr block [ "else" block ] ;
returnStmt     = "return" [ expr ] ;

## Expressions
expr           = equality ;
equality       = comparison { ("==" | "!=") comparison } ;
comparison     = term { ("<" | "<=" | ">" | ">=") term } ;
term           = factor { ("+" | "-") factor } ;

factor         =
      number
    | string
    | ident
    | callExpr
    | indexExpr
    | fieldExpr
    | "(" expr ")" ;

callExpr       = ident "(" [ argList ] ")" ;
indexExpr      = ident "[" expr "]" ;
fieldExpr      = ident "." ident ;

## Literals
number         = digit { digit } ;
string         = '"' { character } '"' ;
ident          = letter { letter | digit | "_" } ;
