## void sample_function()

This page describes the stub code for function like `void sample_function()`.  
(A method with no return and argument.)

### stub source file

The stub codes in source file is like below:
```
long sample_function_called_count;

void sample_function_init()
{
    sample_function_called_count = 0;
}

void sample_function()
{
    sample_function_called_count++;
}
```
A method `sample_function_init()` is a method to initialize the variable `sample_function_called_count`.

### header file

The stub code in header file is like below:

```
extern long sample_function_called_count;

void sample_function_init();
```
