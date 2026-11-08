```bre

new obj = {
    name: "john"
    age: 26
    ask: () { 
        proto `Hi! my name is {self.name}` 
    }
} // or with nox

proto obj.name
proto obj.age

obj:ask()

proto obj["name"]
obj["ask"]()

new #object obj = {
    name: "john"
    age: 26
    ask: #void () { 
        proto `Hi! my name is {self.name}` 
    }
}

```