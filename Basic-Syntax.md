This is the basic syntax that is offered by Barcelona.

### Echo
```
echo "Hello world";
```

### Variable
Variables in Barcelona's Syntax is very similiar to Python with the exception of adding "var" at the beginning of every statement.
```
var x = "Hello world";
echo x; /* "Hello world" /*

var x = 2;
echo x;
```
**Sidenote:**
Barcelona does offer a garbage syntax to clean up variables (if you prefer low memory management)
```
var x = "Hello Mom!"
echo x;
garbage(x);
```

### If / While Statements
If and white statements are similiar to Rust's syntax.
```
If <input1> ==/!= <input2> {
    echo "Hello world";
}

var x = "Hello world";
While x == "Hello world" {
    echo "SPAM!"; /* spam */
}
```