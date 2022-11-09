## About this page

This page shows the detail of the codes the application, ___AutoTestPrep___ will generate.

### Stub codes

The stub method codes will be generated if the test target function has been designed to call sub function.  
The stub method codes will be changed on the function definition.  
So, this section describes the correspondence between the function definition and the generated stub codes.  

* No return, no argument.
A sub function has no return and argument, the codes will be below:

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
