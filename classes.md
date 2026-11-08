```bre

class Player {
    public name = "Victor"
    private #int age = 16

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

    constructor(name) {}

    speak() {}
}

class Dog extends Animal {
    bark() {}
}

class Animal parent { ... }

class Events final { ... }

class Math2 static public extends Math final { ... }
```