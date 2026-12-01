Context labels são uma proposta, e não são parte da sintaxe oficial do Bre.
Context Labels são ferramentas que permitem quem uma função interaja com o contexto de onde foi chamada.

```bre

@context(ContextFunction.Function)
function #Node expect(#Token a, #Token b) {
    if !(a == b) {
        context do {
            return ErrorNode("Expected x. but y")
        }
    }
    // O código a seguir será executado.   
}

```

`@context` decorador combinado com a keyword "context", usando o ContextFunction como argumento.
`context` keyword que permite que a função acesse propriedades e funcionalidades relacionados ao contexto de onde foi chamada.
`context do` executa um bloco de código no contexto

```bre
function #Node parse(#Token[] tokens) {
    new current = tokens[0] // EqualNode
    expect current, IdentifierToken; // If current not == IdentifierToken, parse() will be return a ErrorNode().
}
```

Ao tentar executar essa função em um bloco diferente de uma função, deverá retornar erro de compilação (caso não haja uma sobrecarga para uso em outros blocos).

Ainda a rever.

```bre
@context(ContextFunction.Loop)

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
