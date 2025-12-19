# C Module - 4
# PROGRAM---4

## Exp no -4(a) Datatypes and Operators
### Name : DEEPAK PRABHAKARAANN VB 
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C Program to perform bitwise OR operation of two integers. 
# Algorithm
- Start
- Input two integers, say a and b.
- Perform bitwise OR operation: result = a | b.
- Print the value of result.
- Stop
## Program 
```
#include<stdio.h>
int main()
{
    int num1,num2;
    scanf("%d %d",&num1,&num2);
    printf("Bitwise-OR result is = %d",num1|num2);
}
```
## Output
<img width="1096" height="332" alt="image" src="https://github.com/user-attachments/assets/4198af52-d83c-4249-9da4-8cb370667321" />

# Result
Thus the program to perform bitwise OR operation of two integers has been successfully executed.


## Exp  no -4(b) Control Statements
### Name : DEEPAKPRABHAKARAANN VB 
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to the input side of a triangle and check whether a triangle is valid or not using nested if-else.
# Algorithm
- Start
- Input three sides of the triangle: a, b, and c
- Check if a + b > c using if‑else
- If true, check if a + c > b using nested if‑else
- If true, check if b + c > a using nested if‑else and decide validity
- Print whether the triangle is valid or not and Stop
## Program 
```
#include<stdio.h>
int main()
{
    int n1,n2,n3;
    scanf("%d %d %d",&n1,&n2,&n3);
    if(n2>=n1&&n2>=n3)
    {
        printf("Triangle is valid.");
    }
    else
    {
        printf("Triangle is  not valid.");
    }
}
```
## Output 
<img width="1167" height="392" alt="image" src="https://github.com/user-attachments/assets/7780a890-74cf-4201-866c-ddfdda3c770d" />

# Result 
Thus the program to input the sides of a triangle and check whether the triangle is valid or not using nested if‑else has been sucessfully executed.


## Exp no -4(c) Strings L1
### Name : DEEPAK PRABHAKARAANN VB
### Reference number : 25011420
### Date : 20.12.25
# Aim
To find the length of the string 'UMBRELLA'
# Algorithm
- Start
- Initialize the string as "UMBRELLA"
- Set a counter variable length = 0
- Traverse each character of the string until the null character '\0' is reached
- Increment the counter for each character encountered
- Print the value of length and Stop
## Program
```
#include <stdio.h>
#include <string.h>
  
int main()
{
    char Str[1000];
    int i,val=0;
  
    
    scanf("%s", Str);
  
    for (i = 0; Str[i] != '\0'; ++i)
    {
        val++;
    }
  
    printf("Length of Str is %d", i);
  
    return 0;
}
```
## Output
<img width="1196" height="298" alt="image" src="https://github.com/user-attachments/assets/09738ce2-0461-4b31-83d7-a6b6e9805bfe" />

# Result
Thus the program to find the length of the string 'UMBRELLA' has been successfully executed.


## Exp no -4(d) Strings L2
### Name : DEEEPAK PRABHAKARAANN VB 
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to count the  count the number of punctuation characters exists in a string suing for loop.
# Algorithm 
- Start
- Input a string from the user
- Initialize a counter variable count = 0
- Traverse the string character by character using a for loop
- For each character, check if it is a punctuation symbol (like .,!?;:'"-()[]{} etc.) and if true, increment count
- Print the value of count and Stop
## Program 
```
#include<stdio.h>
#include<string.h>
int main()
{
    char ch[50];
    int count=0;
    fgets(ch,sizeof(ch),stdin);
    for(int val=0;ch[val]!='\n';val++)
    {
        if(ch[val]==','||ch[val]=='.'||ch[val]=='!')
        {
            count++;
        }
    }
    printf("%d",count);
}
```
## Output
<img width="892" height="315" alt="image" src="https://github.com/user-attachments/assets/ba3e5366-a088-442e-b07c-acf028f6797a" />

# Result 
Thus the program to count the number of punctuation characters in a string using for loop has been successfully executed.


## Exp no -4(e) Strings L2
### Name : DEEPAK PRABHAKARAANN VB 
### Reference number : 25011420
### Date : 20.12.25
# Aim
Write a C program to find vowels in a given string using while loop? 
# Algorithm
- Start
- Input a string from the user
- Initialize index variable i = 0
- While the current character str[i] is not the null character '\0', check each character
- If the character is a vowel (a, e, i, o, u in both uppercase and lowercase), print it
- Increment i and continue until the end of the string, then Stop
## Program
```
#include<stdio.h>
#include<string.h>
int main()
{
    char ch[20];
    int count=0;
    fgets(ch,sizeof(ch),stdin);
    for(int val=0;ch[val]!='\n';val++)
    {
        if(ch[val]=='a'||ch[val]=='e'||ch[val]=='i'||ch[val]=='o'||ch[val]=='u')
        {
            count++;
        }
    }
    printf("%d",count);
}
```
## Output
<img width="1053" height="290" alt="image" src="https://github.com/user-attachments/assets/47654c3b-d962-4237-8cf3-23b8537bfa3d" />

# Result 
Thus the program to find vowels in a given string using while loop has been successfully executed.





