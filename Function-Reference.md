[Built-in functions:](#built-in-functions)
* `bind`
* `with`
* `eval`
* `cons`
* `car`
* `cdr`

[Stdin and Stdout](#stdin-and-stdout)
* `puts`
* `gets`

[Built-in type manipulation](#built-in-type-manipulation)
* `+`
* `-`
* `*`
* `/`
* `i/`
* `%`
* `round`
* `.`
* `split`

[Random numbers](#random-numbers)
* `rand`

[Logical operators](#logical-operators)
* `if`
* `=`
* `==`
* `>`
* `<`

[Looping](#looping)
* `dowhile`

[Scope](#scope)
* `import`

[Extended Standard library](#extended-standard-library)

* `apply`
* `pos`
* `len`
* `not`
* `and`
* `or`
* `randint`

[Maths Library](#maths-library)

* `sin`
* `cos`
* `tan`
* `asin`
* `acos`
* `atan`
* `atan2`
* `log`
* `pi`
* `exp`

## Built-in functions:

Note: arguments to function calls are evaluated (see `EVAL`) before they are passed to the function. To pass them in literally, you need to `'` (quote) them.

---

`BIND` binds a symbol (name) to a value in the current scope and returns `NIL`. *Examples:*

    (bind 'five 5) ; binds value 5 to symbol FIVE.
    (bind 'list '(1 2 3 4 5)) ; binds a list to symbol LIST.
    (bind 'result (my-function arg1 arg2)) ; binds what MY-FUNCTION returns to symbol RESULT.
    (bind 'pointer 'five) ; binds symbol POINTER to symbol FIVE.

*Note that you must include the quote `'` before the symbol you want to bind to, otherwise `BIND` will only see what that symbol is currently bound to. If that it another symbol, it will work, but otherwise it will raise a runtime error!*

This is one of the few functions in minimalisp which has a side effect.

---

`WITH` Takes two or more arguments: an argument list (or a symbol to bind the arguments to), and 1+ lines of function body. Returns a function object which can be called using the S expression syntax, and which uses its own context (doesn't leak variables.)
*Examples:*

    (bind 'my-function (with '(arg1 arg2) ; arguments passed are bound to symbols ARG1 and ARG2.
                             '(+ arg1 arg2))) ; a one line function. returns the sum of its arguments.
    ; if more than 2 arguments are passed to MY-FUNCTION it will raise a runtime error.
    (my-function foo bar baz)
    ; if less than two are passed, remaining symbols remain unbound.
    (my-function)

    ; you can also run a function object immediately.
    ((with '(a b)
           '(puts a) ; puts is defined soon.
           '(puts b)
           NIL) "hello" "world!")

---

`EVAL` runs the function body given to it immediately, in the current scope. *Examples:*

    (eval 5) ; literals evaluate to themselves.
    (eval 'FIVE) ; 'FIVE makes it into 
    (eval '(bind 'myvar 17)) ; symbol MYVAR is bound to value 17 even after EVAL returns.

`EVAL` can also have side effects, although only those of its function body.

The power of `EVAL` becomes apparent when you realise that you can pass it lists, which are data, and run them as code. This is because lisp is [Homoiconic](http://en.wikipedia.org/wiki/Homoiconicity) (which is awesome.)

One can also use a quoted eval to run many lines of code where only one is accepted: see `IF` later.

---

`CONS`, `CAR` and `CDR` behave as expected for a lisp:

    (cons a b) ; => (a . b)
    (bind 'pair (cons a b)) ; => NIL
    (car pair) ; => a
    (cdr pair) ; => b

*For those who are mystified as to what all that means:*

Lisp lists like `(1 2 3 4)` are implemented traditionally as linked-lists of "pairs", which are the only fundamental data type (other than strings and numbers). So:

    (1 2 3 4) ; is actually:
    (1 . (2 . (3 . (4 . NIL))))

Thus, `CAR` gets you the first item in a list, and `CDR` gets you the rest of the list as a new list. You can build pairs at runtime with `CONS`, or in your source with literal pairs `(a . b)`.

---
### Stdin and Stdout

`PUTS` and `GETS` allow reading and writing values from stdin and stdout. These are some of the other very few functions which can have side effects.

    (puts "hello world!") ; prints the traditional string to the terminal.
    (bind 'input (gets)) ; reads from the terminal for input, and binds it to symbol INPUT.
    (gets 'a) ; uses prompt "A>", and binds whatever it gets to symbol A.

---

### Built-in type manipulation

Functions that manipulate numbers: `+`, `-`, `*`, `/` all do what they say on the tin. 

    (+ 1 2 3 4) ; => 10
    (- 30 7 3) ; => 20
    (* 2 3 5) ; => 30
    (/ 10 5) ; => 2
    ; warning, experienced programmers:
    (/ 11 5) ; => 2.2

If that last one surprised you, you are looking for `i/` and `%`:

    (i/ 11 5) ; => 2 (integer division)
    (% 11 5) ; => 1 (remainder)

---

`ROUND` coerces floating point values to integers:

    (round 3.1415279) ; => 3

---

String manipulation functions: `.` for concatenation and `SPLIT` for tokenisation of strings.

    (. "This " "is " "acceptable.") ; => "This is acceptable."
    (split " " "This is acceptable.") ; => ("This" "is" "acceptable.")

---

### Random numbers

`RAND` returns a pseudo-random number between 0.0 and 1.0:

    (rand) ; => 0.40125782
    (rand) ; => 0.85298527
    (rand) ; => 0.00385629

(you get the idea.)

---

### Logical Operators

`IF` will test its first argument, and if it is not `NIL`, an unbound symbol or 0 it will `EVAL` its second argument, otherwise its third (if provided.)

    (if 'test
        '(puts "if test is a non-zero number, non-empty string or a pair.")
        '(puts "if test is zero, \"\", NIL or an unbound symbol."))

---

You can build tests with comparison operators, which all return `1` or `NIL`:

    (= 5 (+ 2 3)) ; => 1
    (= "foo" (. "f" "oo")) ; => 1
    (= 13.2 13.7) ; => NIL
    
    ; == is stricter:
    (== 5 5) => NIL
    (bind 'five 5)
    (bind 'foo five)
    (== five foo) ; => 1 (point to the same immutable value.)
    
    ; > and < work on numbers and strings.
    (> 2 3.5) => NIL
    (< "abcd" "abce") ; => 1

---

### Looping

`DOWHILE` allows you to run `EVAL` in repeating loops. It takes a function body, just like `EVAL` and `WITH`, and runs it until it returns a value which `IF` takes as false (i.e. `NIL`, `0`, or an empty list.) *Example:*

    (dowhile '(if 'i NIL '(bind i 0))
             '(bind 'i (+ i 1))
             '(< i 5))
    (puts i) ; => 5

---

### Scope

`IMPORT` allows you to load other libraries and call functions from them. You specify the path to the lisp file: this function will `eval` it in its own environment (it won't see your local variables) and then any top level symbol bindings will be imported into your program. When you run an imported function, it cannot see your local scope.

    ; imports the extended standard library, when the minimalisp tree
    ; is the working directory.
    (import "lib/ext.l")

---

## Extended Standard Library 

These functions are not enabled by default, because they can be implemented in the language. They are available when running the interpreter with `-l`.)

  * `APPLY` invokes its first argument (a function) with its second as a list of arguments. This is useful if you have a list, and want to pass the list straight to a function. (broken by new scoping rules - fix TBD)
  * `POS` finds an object (`=`) in a list and returns its index.
  * `LEN` returns the length of a list.
  * `NOT` inverts logical expressions.
  * `AND` tests each argument like `IF`, and returns 1 if all are 1, otherwise `NIL`.
  * `OR` ditto, but 1 if any are 1, otherwise `NIL`.
  * `RANDINT` generates a random integer between 0 and its argument, default 256.

---

## Maths Library 

(activate these functions in the interpreter with `-m`.)

  * `SIN`, `COS`, `TAN` trigonomic functions (arguments in radians.)
  * `ASIN`, `ACOS`, `ATAN`, `ATAN2` inverse trigonomic functions (returning radians.)
  * `LOG` logarithm, second argument is the base, default 10.
  * `PI` the value of *pi* as a double precision float.
  * `EXP` raise *e* to the power of the first argument.