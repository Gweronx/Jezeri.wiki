Declaring functions is really easy. There are two keywords needed for functions. `start` and `finish`. `finish` is for indentation and `start` is for declaring the functions name.
```
program ...
start greet(name)
    print "Hello, {name}!"
finish
start main()
    declare v=input("Whats your name? ")
    call greet(v)
finish
```
_Here you can see function arguments being used aswell ._  

As you can see [[here|How to write a program (in Jezeri).]], all Jezeri programs need a main function (Like C, Rust, Kotlin etc.).