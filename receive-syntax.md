@receive
function spawn(f, args) {
  return f(args)
}

function sum(a, b): a + b

spawn sum(10, 10)

// no @receive:

spawn(sum, 10, 10)
