```bre

class Player {
    public name = "Victor"
    private #int age = 16
    #Player n, a {
      name = n
      age = a
    } // or #Player(n, a) {...}
    public speak() {}
    private attack() {}
    public readonly getName() {}
    private readonly #string getSecret() {}

}

class Player public {
    name = "Victor"
    #int age = 16

    speak() {}
    readonly getName() {}
    #string getSecret() {}
}

class Player private {
    name = "Victor"
    #int age = 16

    speak() {}
    readonly getName() {}
    #string getSecret() {}
}

class Math static {
    public readonly #double PI = 3.14159

    public #int sum(a, b) {
        return a + b
    }
}

class Math2 static extends Math {
    public #int multiply(a, b) {
        return a * b
    }
}

class Animal {
    public name = ""

    #Animal(n) { name = name }

    speak() {}
}

class Dog extends Animal {

    #Dog() { 

    self#Animal("Dog")
}
    bark() {}
}

class Animal parent { ... }

class Events final { ... }

class Math2 static public extends Math final { ... }


// inst

new #Player player("bob", 15)
new #Player player "bob", 15
nox #Player player("bob", 15)
nox #Player player "bob", 15

new player = Player("bob", 1)
nox player = Player("bob", 1)

```