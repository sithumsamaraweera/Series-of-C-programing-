# Series-of-C-programing-
This is a small C code for find factorial of any given number.#include <stdio.h>

int main(){
    int count;
    printf ("enter a number to find factorial :");
    scanf ("%d", &count);
    
    int total;
    for(int number=1; number<=count; number++){
        total=number+count;
        count=count +1;

    }
    
    printf ("%d",total);
    return 0;
}

