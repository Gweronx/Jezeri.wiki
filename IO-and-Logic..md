# I/O
There are three I/O things in Jezeri. Pythons built-in `input` class, `print` and `halt`.  

You know how to use `input`, but I'll show you anyway.
```
program ...
start main()
    declare in=input()
finish
```

***

Print is used like so:
```
program ...
start main():
    print "Hi"
finish
```
And like so:
```
program ...
start main()
    declare s="Hi"
    print "{s}"
finish
```

***

`halt` just stops the program.
```
program ...
start main()
    halt
finish
```
# Logic
Another three logic things. `if`, `if otherwise` and `otherwise`.  

`if` works just like Pythons `if`, `if otherwise` is just `elif`, and `otherwise` is just `else`.
