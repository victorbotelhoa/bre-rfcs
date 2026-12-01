try
  print "Hi There!";
catch error {
  print "Error to print: ", error;
}


try
  print "Hi There!";
catch error:
  print "Error to print: ", error;

function foo(#int x) {
  if x < 18: throw Error("Error to verify.")
  return x
}

try
  foo(17)
catch error:
  print error;
  print
