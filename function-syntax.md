function sum(a, b) {
   return a + b
}

function #number sub(a, b) {
   return a - b
}

function #number mul(#number a, #number b) {
   return a * b
}

function div a, b {
  return a / b
}

function #number mod #int a, #int b {
   return a % b
}

// one statement or expression, auto-return.
function sayln content: content:concat('/n')
function #string concat a, b: a + b
