
# EX 2A Assign Cookies using Greedy Algorithm. 
## DATE:
## AIM:
To Write a Java program for the following Constraints.
Assume you are an awesome parent and want to give your children some cookies. But, you should give each child at most one cookie.

Each child i has a greed factor g[i], which is the minimum size of a cookie that the child will be content with; and each cookie j has a size s[j]. If s[j] >= g[i], we can assign the cookie j to the child i, and the child i will be content. Your goal is to maximise the number of your content children and output the maximum number.

## Algorithm
1. Read the greed factors of children and the sizes of cookies.
2. Sort both arrays in ascending order.
3. Initialize two pointers, one for children and one for cookies.
4. If the cookie size is greater than or equal to the child's greed factor, assign the cookie and move to the next child.
5. Move to the next cookie and repeat until all cookies or children are checked. Finally, print the maximum number of content children.

## Program:
```
/*
Program to implement Reverse a String
Register Number:  212225240166
*/


import java.util.Arrays;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of children: ");
        int n = sc.nextInt();

        int[] g = new int[n];

        System.out.println("Enter greed factors:");
        for (int i = 0; i < n; i++) {
            g[i] = sc.nextInt();
        }

        System.out.print("Enter number of cookies: ");
        int m = sc.nextInt();

        int[] s = new int[m];

        System.out.println("Enter cookie sizes:");
        for (int i = 0; i < m; i++) {
            s[i] = sc.nextInt();
        }

        Arrays.sort(g);
        Arrays.sort(s);

        int i = 0, j = 0, count = 0;

        while (i < n && j < m) {
            if (s[j] >= g[i]) {
                count++;
                i++;
            }
            j++;
        }

        System.out.println("Maximum content children: " + count);
    }
}

```

## Output:

Enter number of children: 3
Enter greed factors:
1 2 3
Enter number of cookies: 2
Enter cookie sizes:
1 1
Maximum content children: 1


## Result:
The program successfully print all the numbers from 1 to N. 
