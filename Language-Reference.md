The minimalisp language is very simple, even for a Lisp (which are normally very simple.)

Like most programming languages, it has value types: Integers (`5`, `#5f37e`), Floats (`1.`, `0.0004`, `5.37E-4`), and strings (`"strings!"`, `"like, sentences and \"stuff\""`).

It also has a data structure called a Pair (`(a . b)`), which we can form linked lists with:

    (a . (b . (c . (d . NIL))))
    (a b c d) ; these two lines so the same thing (and this is a comment.)

This latter form is called an S expression, and we call the result of it a list. Things which aren't numbers or strings, like the letters `a` and so on above, are Symbols.

Symbols are case-insensitive (they are rendered upper case when printed out), and can be anything which doesn't parse as one of the other structures. For example, `+` is a valid symbol, as is `+a15`, but `+15` is an integer.

The only other type of object in minimalisp is a function, like `+`:

    (+ 1 2 3 4) ; => 10.

You can see all the functions that the language comes with (a very small set), in the [function reference](/joe-jordan/minimalisp/wiki/Function-Reference). There is a function `WITH`, which lets you create your own function objects.

The final piece of syntax is the quote `'(foo)`. Normally when you write an S expression like the `(+...` example above, you are telling the interpreter to run a function called `+`. But what if you just want to store the list with the `+` symbol in it? This is where you use a "quoted list": 

    '(+ 1 2 3 4) ; => (+ . (1 . (2 . (3 . (4 . NIL)))))

This concept is especially important in minimalisp, because it deliberately lacks a feature of other lisps: Macros.

    ; "normal" lisp implementation, where IF is a macro:
    (if (test with data)
        (run this if true)
        (run this if false))

This would be translated into:

    (if (test with data)
        '(run this if true)
        '(run this if false))

before being executed, so that both branches weren't run regardless of the result of the test.

In minimalisp, the second form must be explicitly used. This makes the runtime much simpler, since we don't need any special cases for special macro functions. Note that this doesn't reduce the power of the lisp: you can still transform and manipulate code before running it, because the language is still homoiconic (the S expression data structure is both data and executable as code at the same time.)

## Scope

In an earlier version of this language, scope was only prevented from *leaking out*, but it always *leaked in*: that is, when a function exited it only leaked its return value, not any local variables, but all the local variables of the calling function(s) were visible to it.

In order to enable *some* separation of concerns, scoping rules were introduced. Scope is now restricted to files, and we load other files using the `import` function. This will:

 * load the file specified in a new context containing the built in functions only.
 * execute the file in order to discover symbol bindings/function definitions, but *tag the functions as belonging to the library environment*.
 * apply the bindings into the script which called `import`.

When the script calls an `import`ed function, its local variables will not be leaked to the function: it will only see data passed in arguments from the enclosing scope. This means you don't need to worry about variable name clashes.

### Nonstandard modes of execution

*this section refers to features which may not yet have been implemented, but which are planned.*

**Permissive:** A mode which allows errors, like accessing unbound symbols, with some default behaviour, like returning `NIL`, instead of halting with a runtime error. Useful for executing randomly-generated programs without crashing.

**Symbolic:** A mode which is designed explicitly for doing symbolic mathematics. Unbound symbols are evaluated to themselves, and mathematical functions are re-defined so that they return an S expression representation of themselves which in standard mode would perform a calculation. They are aware of their inverses (being able to cancel expressions on the top and bottom of a fraction, or to deduce the overall exponent of a symbol.) Within this mode, there will be some mechanism for defining operators (like `d/dx`).

*some concrete examples of symbolic mode:*

    (+ 2 3 5) ; => 10
    (+ 2 3 seven) ; => (+ 5 seven)

    (/ 4 2) ; exact fractions => 2
    (/ 5 2) ; inexact fractions => (/ 5 2)

    (/ (* 3 x) (* 7 (^ x 2))) ; => (/ 3 (* 7 x)) 