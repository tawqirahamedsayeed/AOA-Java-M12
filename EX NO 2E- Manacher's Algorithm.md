
# EX 2E Pattern Matching using KMP Algorithm.
## DATE:
## AIM:
To write a Java program for the following constraints.
Longest Palindromic Substring
Given a string s, return the longest palindromic substring in s.
using Manacher's Algorithm

## Algorithm
1. Read the input string.
2. Transform the string by inserting special characters between each character to handle even and odd length palindromes.
3. Create an array to store the palindrome radius at each position.
4. Expand around each centre and update the palindrome radius using Manacher's Algorithm.
5. Find the maximum palindrome length and print the longest palindromic substring. 

## Program:
```
/*
Program to implement Reverse a String
Developed by: 
Register Number:  212225240166
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a string: ");
        String s = sc.nextLine();

        String str = "#";
        for (int i = 0; i < s.length(); i++) {
            str += s.charAt(i) + "#";
        }

        int n = str.length();
        int[] p = new int[n];

        int center = 0, right = 0;
        int maxLen = 0, start = 0;

        for (int i = 0; i < n; i++) {
            int mirror = 2 * center - i;

            if (i < right) {
                p[i] = Math.min(right - i, p[mirror]);
            }

            while (i + p[i] + 1 < n &&
                   i - p[i] - 1 >= 0 &&
                   str.charAt(i + p[i] + 1) ==
                   str.charAt(i - p[i] - 1)) {
                p[i]++;
            }

            if (i + p[i] > right) {
                center = i;
                right = i + p[i];
            }

            if (p[i] > maxLen) {
                maxLen = p[i];
                start = (i - maxLen) / 2;
            }
        }

        System.out.println("Longest Palindromic Substring: "
                           + s.substring(start, start + maxLen));
    }
}

```

## Output:
```
Enter a string: babad
Longest Palindromic Substring: bab
```



## Result:
The program successfully implemented and the expected output is verified.
