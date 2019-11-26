# 000F picat run

`picat` can work both in batch and dialog modes:
#### batch mode: run from the command line without parameters
```sh
$ picat hello.pi
Hello World
```
[hello.pi](hello.pi)
```
main =>
    println("Hello World").
```
#### batch mode: run from the command line without parameters
```sh
$ picat hello.pi with some parameters
*** Undefined procedure: main/1
```
This error means that *procedure* `main/1` must be defined with **1** parameter:
```
main(Args) =>
    printf("Hello with: %w\n",Args).
```
```sh
$ picat hello.pi with some parameters
Hello with: [with,some,parameters]
```

#### interactive mode: commands should be entered manually line by line
```
$ picat
Picat 2.7b12, (C) picat-lang.org, 2013-2019.
Type 'help' for help.
Picat> println("Iteractive Hello")
Iteractive Hello

yes

Picat> _
```

<hr>Next:

* [[0010 .pi program structure]]
