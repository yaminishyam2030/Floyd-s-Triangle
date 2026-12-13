# Floyd-s-Triangle
"A right angle triangle of consecutive natural numbers" 


C PROGRAM:
```c
#include<stdio.h>
int main()
{
int rows,n=1;
printf("enter no of rows:");
scanf("%d",& rows);
for(int i=1;i<=rows;i++)
{
 for(int j=1;j<=i;j++)
{
  printf("%d",n);
  n++;
}
  printf("\n");
}
return 0;
}
```