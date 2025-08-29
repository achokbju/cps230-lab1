# Lab 1 Getting Started with C
- Asher Chok (achok@bju.edu)
- Hours spent: ~1 hour

# Issues encountered
None

# Q&A
1. What is different about the output when you remove the “\n” from the “hello, world!\n” part?

- ANS: For some very strange reason `⏺ % clang -g -ohello hello.c && ./hello` returns `hello, world!% ` if without `\n` but `hello, world!` if with `\n`.
2. What happens when you remove the quotes surrounding “hello, world!\n”?
```
clang -g -ohello hello.c && ./hello
hello.c:4:12: error: use of undeclared identifier 'hello'; did you mean 'ftello'?
    4 |     printf(hello, world!);
      |            ^~~~~
      |            ftello
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/include/_stdio.h:429:8: note: 'ftello' declared here
  429 | off_t    ftello(FILE * __stream);
      |          ^
hello.c:4:19: error: use of undeclared identifier 'world'
    4 |     printf(hello, world!);
      |                   ^
2 errors generated.
```
3. What happens when you remove one of the parentheses? One of the curly braces?
```
clang -g -ohello hello.c && ./hello
hello.c:4:27: error: expected ')'
    4 |     printf("hello, world!";
      |                           ^
hello.c:4:11: note: to match this '('
    4 |     printf("hello, world!";
      |           ^
1 error generated.
```
4. What happens if you delete the very first line (i.e., the line starting with #include)?
```
clang -g -ohello hello.c && ./hello
hello.c:2:5: error: call to undeclared library function 'printf' with type 'int (const char *, ...)'; ISO C99 and later do not support implicit function declarations [-Wimplicit-function-declaration]
    2 |     printf("hello, world!");
      |     ^
hello.c:2:5: note: include the header <stdio.h> or explicitly provide a declaration for 'printf'
1 error generated.
```
5. What happens if you remove the -ohello option from the command to compile the code?
- ANS: Missing `-ohello` simply compiles the `.c` file but doesn't have any executable.