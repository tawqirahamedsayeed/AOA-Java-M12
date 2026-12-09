
# EX 1C Job Sequencing using Greedy Approach
## DATE:
## AIM:
To write a Java program to for given constraints.
Given an integer array nums and an integer k, return the number of pairs (i, j) where i < j such that |nums[i] - nums[j]| == k.

The value of |x| is defined as:

x if x >= 0.
-x if x < 0.You're given N jobs, each with:

A unique jobId

A deadline (by which it must be completed)

A profit (earned only if completed on or before the deadline)

Each job:

Takes exactly 1 unit of time

Only one job can be done at a time

Your goal is to maximize total profit while completing the maximum number of jobs possible within their deadlines.

## Algorithm
1. Read the number of jobs, their job IDs, deadlines and profits.
2. Sort the jobs in descending order of profit.
3. Find the maximum deadline and create an array of available time slots.
4. For each job, find the latest available slot before or on its deadline and assign the job.
5. Calculate and display the selected jobs and maximum total profit.

## Program:
```
/*
Program to implement Reverse a String
Developed by: 
Register Number:  212225240166
*/

import java.util.*;

class Job {
    int id, deadline, profit;

    Job(int id, int deadline, int profit) {
        this.id = id;
        this.deadline = deadline;
        this.profit = profit;
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of jobs: ");
        int n = sc.nextInt();

        Job[] jobs = new Job[n];

        for (int i = 0; i < n; i++) {
            System.out.println("Enter job ID, deadline and profit:");
            int id = sc.nextInt();
            int d = sc.nextInt();
            int p = sc.nextInt();

            jobs[i] = new Job(id, d, p);
        }

        Arrays.sort(jobs, (a, b) -> b.profit - a.profit);

        int maxDeadline = 0;
        for (Job job : jobs) {
            maxDeadline = Math.max(maxDeadline, job.deadline);
        }

        int[] slot = new int[maxDeadline + 1];
        Arrays.fill(slot, -1);

        int totalProfit = 0, count = 0;

        for (Job job : jobs) {
            for (int j = job.deadline; j > 0; j--) {
                if (slot[j] == -1) {
                    slot[j] = job.id;
                    totalProfit += job.profit;
                    count++;
                    break;
                }
            }
        }

        System.out.println("Selected Jobs:");
        for (int i = 1; i <= maxDeadline; i++) {
            if (slot[i] != -1) {
                System.out.print("J" + slot[i] + " ");
            }
        }

        System.out.println("\nTotal Jobs: " + count);
        System.out.println("Maximum Profit: " + totalProfit);
    }
}


```

## Output:
Enter number of jobs: 4
Enter job ID, deadline and profit:
1 4 20
Enter job ID, deadline and profit:
2 1 10
Enter job ID, deadline and profit:
3 1 40
Enter job ID, deadline and profit:
4 1 30

Selected Jobs:
J3 J1
Total Jobs: 2
Maximum Profit: 60


## Result:
The program successfully implemented and the expected output is verified.
