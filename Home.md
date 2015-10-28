```ohm

Lisp {
  SExpression = atomic_symbol
    | List
    
  List = ''('' SExpression* '')''
    
  atomic_symbol
    =  letter alnum*
}

```