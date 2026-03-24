# c-module-2e

# EX NO:2-e) Factorial of a given number using funcions. 

# AIM: 
To write a C program to find the factorial of a given number using functions.

# ALGORITHM:
Get a input number from the user.
write a function to find the factorial of a number and call the function using the given number as argument.

# PROGRAM:
```
#include<stdio.h>
void fact(int);
void fact(int n1)
{
    long long int m=1;
    for(int i=1;i<=n1;i++)
    {
        m*=i;
    }
    printf("Factorial value is: %lld",m);
}
int main()
{
    int num;
    scanf("%d",&num);
    fact(num);
    
}
```

# OUTPUT:
<img width="900" height="96" alt="image" src="https://github.com/user-attachments/assets/d6bf218e-51aa-4f32-9d89-9197982ca74b" />

# RESULT: Thus the C program to find the factorial of a given number using functions is executed successfully.
