### What is HPPL?

The very first platform Source was able to compile to was this not-well-known graphing calculator BASIC language called HPPL.

HPPL is the language used on the HP Prime calculator. It's a BASIC language that's compiled and fast, so making Source compile to it preserves speed of execution.

By default, Source will compile your programs into HPPL for you. The purpose of this page is to get you started in making Source programs targeted to the HP Prime.

### Compiling to HPPL

You compile to HPPL like you do to any other platform. Just write Source and run it through Source.jar to get HPPL output.

However, by default, you can't run any of the code you compile. In HPPL, functions and fields can be exported. An exported function is one that other programs and the user can invoke. Basically, it's like attaching [@main]( @main) to a function, except you can do it for multiple functions.

To make sure a function in Source is exported in HPPL, you use the [@export]( @export) directive. Put if before a function or field to expose it to the user. For example:

    @export
    function canCall() {
    	return "you called me!"
    }
    
    function cannotCall() {
    	return "you will never see this."
    }

Creates two functions in HPPL. The user can invoke `canCall` but not `cannotCall`.

### Running Compiled HPPL

To run the compiled HPPL you create, you'll have to have an HP Prime, either virtual or real. You can download the HP Prime emulator [here]( http://www.hpcalc.org/prime/pc/primevirtualcalc.exe).

To get it onto the calculator, you'll need the HP Connectivity Kit. Get that [here]( http://www.hpcalc.org/prime/pc/primeconnectivity.exe).

Once you have the software, just open up the kit, create a new program in your calculator (again, either real or virtual), and paste the compiled output into the new program.

Now, you can go into your calculator itself and run it either from the Program menu or directly from the Home screen. Function names are preserved (unless they contain a character not allowed in HPPL), so you can call them by what you named them in Source.

### Limitations of HPPL

Because of the fact that HPPL is a BASIC language on a limited platform, not all standard Source libraries are not included in the HPPL platform. When compiling to HPPL, you cannot use the following packages:
* [io]( io)
* [fs]( fs)
* [regex]( regex)

Also, there may be some rare cases where changing an array does not update references to that array. Be warned when passing arrays around!

### HPPL-Specific Libraries

When compiling to HPPL, you have the following packages to use to interact with the HPPL environment:
* [prime.core]( prime.core): Core HPPL functions and access to HPPL globals.
* [prime.draw]( prime.draw): Functions for screen manipulation.
* [prime.io]( prime.io): Functions for input acsess, waiting, and dialogs.
* [prime.base]( prime.base): Functions for manipulating HPPL based integers.
* [prime.units]( prime.units): Functions for manipulating HPPL units.
* [prime.matrix]( prime.matrix): Functions for manipulating HPPL matrices and vectors.
* [prime.math]( prime.math): HPPL-exclusive mathematical functions.
* [prime.apps]( prime.apps): Functions for manipulating the HPPL app system.
* [prime.cas]( prime.cas): CAS functions.

### SourceBox Support for HPPL

SourceBox can run Source programs using HPPL-specific packages! However, support is currently limited, and not all functions are yet implemented.