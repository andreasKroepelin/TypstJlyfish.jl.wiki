![logo](https://raw.githubusercontent.com/andreasKroepelin/juyst/main/assets/logo.svg)

Welcome to the Juyst wiki!

Juyst is a package for each Typst and Julia that allows interoperation between
the two.
You can write Julia code directly inside your Typst source and it will be
displayed as the result of the code in the final document.

There are three parts that work together to make this possible:

1. The Typst package `juyst`.
   It provides functions that annotate your given Julia with the necessary
   metadata such that the Julia side can query these information.
   It also takes care of displaying the results.
2. The Julia package `Juyst`.
   It is used rather as an executable than as a library and provides the two
   functions `watch` and `compile` that, given a Typst source file, query it
   for Julia code, execute it, find the most appropriate way to display the
   results, and finally write the computed data into a JSON file.
3. A project specific JSON file.
   It stores the results of the computations done in Julia and is read by the
   Typst package in order to display these results.
