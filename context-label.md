```bre

@context<function>
function expect(#Token a, #Token b) {
    if !(a == b) 
        context do 
            return ErrorNode(
                "Expected x. but y",
                true
            )
}

@context<loop>
function expect(#Token a, #Token b) {
    if !(a == b) 
        context do break;
    
    context do continue;
}

while true {
    expect(TokenNew, current)
}

function expression() #Token {
    expect(TokenLiteral, current)

    // impl ...
}


```
