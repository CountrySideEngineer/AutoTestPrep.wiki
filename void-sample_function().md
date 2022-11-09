h2. void sample_function()

The function has no return value and argument, the application will generate code below:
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