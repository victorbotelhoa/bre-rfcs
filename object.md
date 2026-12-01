```bre

new obj = {
    name: "john"
    age: 26
    ask: () { 
        proto `Hi! my name is {self.name}` 
    }
} // or with nox

print obj.name
print obj.age

obj:ask()

print obj["name"]
obj["ask"]()

new #object obj = {
    name: "john"
    age: 26
}
obj.say = #void function():
    print self.name;

obj:say()

// obj.say() return a SyntaxError.

}

```
