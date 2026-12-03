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

static class Math  {
    public readonly #double PI = 3.14159

    public #int sum(a, b) {
        return a + b
    }
}

static class Math2 extends Math {
    public #int multiply(a, b) {
        return a * b
    }
}

class Animal {
    public name = ""

    #Animal(#string name) { name = name }

    speak() {}
}

class Dog extends Animal {
    #Dog() { 
       #Animal("Dog")
    }
    bark() {}
}

parent class Animal  { ... }

final class Events  { ... }



// inst

new #Player player("bob", 15)
new #Player player "bob", 15
nox #Player player("bob", 15)
nox #Player player "bob", 15

new player = Player("bob", 1)
nox player = Player("bob", 1)

[behavior?][static?] class [visibility?] [extends?] {}

```
