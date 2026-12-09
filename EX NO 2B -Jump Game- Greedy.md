
# EX 2B Jump Game using Greedy Algorithm.
## DATE:
## AIM:
To write a Java program to for given constraints.
You are given an array of integers. Each number represents the maximum number of steps you can jump forward from that position.

You start from the first element (index 0). 
Write a program to find the minimum number of jumps required to reach the last index of the array.

If it is not possible to reach the end, return -1.
## Algorithm
1. Read the size and elements of the array.
2. Initialize jumps, currentEnd and farthest to 0.
3. Traverse the array and calculate the farthest position that can be reached.
4. If the current index reaches currentEnd, increase the jump count and update currentEnd.
5. If the farthest position cannot reach the next index, return -1. Otherwise, print the minimum number of jumps.

## Program:
```
/*
Program to implement Reverse a String
Developed by: 
Register Number: 212225240166
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int n = sc.nextInt();

        int[] arr = new int[n];

        System.out.println("Enter array elements:");
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int jumps = 0, currentEnd = 0, farthest = 0;

        for (int i = 0; i < n - 1; i++) {
            farthest = Math.max(farthest, i + arr[i]);

            if (i == currentEnd) {
                if (farthest == currentEnd) {
                    jumps = -1;
                    break;
                }

                jumps++;
                currentEnd = farthest;
            }
        }

        System.out.println("Minimum jumps: " + jumps);
    }
}

```

## Output:

Enter array size: 5
Enter array elements:
2 3 1 1 4
Minimum jumps: 2

## Result:
The program successfully implemented and the expected output is verified.
