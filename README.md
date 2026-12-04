# EX 2A Assign Cookies using Greedy Algorithm. 
## DATE:17.10.2026
## AIM:
To Write a Java program for the following Constraints.
Assume you are an awesome parent and want to give your children some cookies. But, you should give each child at most one cookie.

Each child i has a greed factor g[i], which is the minimum size of a cookie that the child will be content with; and each cookie j has a size s[j]. If s[j] >= g[i], we can assign the cookie j to the child i, and the child i will be content. Your goal is to maximise the number of your content children and output the maximum number.

## Algorithm
1. Sort the greed array g and cookie array s in ascending order.


2. Set two pointers: i = 0 for children and j = 0 for cookies.


3. While both pointers are within their array limits (i < g.length and j < s.length), repeat steps 4–5.


4. If the current cookie s[j] can satisfy the current child g[i], increment i (child is satisfied).


5. Always increment j to check the next cookie.


6. Return i, which represents the total number of satisfied children.


## Program:
```
Program to assign cookies to children using Greedy Algorithm
Developed by: Subbiah S
Register Number: 212223220111
```
```
import java.util.*;

public class AssignCookies {
    
    public static int findContentChildren(int[] g, int[] s) {
        Arrays.sort(g);
        Arrays.sort(s);
        int i=0,j=0;
        while(i<g.length && j<s.length)
        {
            if(s[j]>=g[i])i++;
            j++;
        }
        return i;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] g = new int[n];
        for (int i = 0; i < n; i++) g[i] = sc.nextInt();
        int m = sc.nextInt();
        int[] s = new int[m];
        for (int i = 0; i < m; i++) s[i] = sc.nextInt();
        System.out.println(findContentChildren(g, s));
    }
}
```


## Output:

<img width="372" height="436" alt="image" src="https://github.com/user-attachments/assets/fb9d2ea9-d12d-4f8a-8b1d-a505efe9e181" />


## Result:
The program successfully implemented and the expected output is verified.

# EX 2B Jump Game using Greedy Algorithm.
## DATE:17.10.2026
## AIM:
To write a Java program to for given constraints.
You are given an array of integers. Each number represents the maximum number of steps you can jump forward from that position.

You start from the first element (index 0). 
Write a program to find the minimum number of jumps required to reach the last index of the array.

If it is not possible to reach the end, return -1.
## Algorithm
1. If the array length is ≤ 1 or the first element is 0, return -1 (cannot move).

2. Initialize three variables: far = 0 → farthest index reachable, end = 0 → end of current jump range, jump = 0 → number of jumps made

3. Loop from i = 0 to n - 2 and update far = max(far, i + nums[i]).

4. When i reaches end, increment jump and update end = far.

5. After updating, if end >= n - 1, break the loop (last index reachable).

6. Return jump if end reaches last index, otherwise return -1.


## Program:
```
Program to find minimum jumps to reach the end using Greedy Algorithm
Developed by: Subbiah S
Register Number: 212223220111
```
```
import java.util.Scanner;

public class MinJumpToEnd {

   
    public static int minimumJumps(int[] nums) {
        if(nums.length<=1) return -1;
        if(nums[0]==0) return -1;
        int far=0,jump=0,end=0;
        for (int i =0;i<nums.length-1;i++)
        {
            far=Math.max(far,i+nums[i]);
            if(i==end)
            {
                jump++;
                end=far;
                if(end>=nums.length-1) {
                    break;
                }
                if(end==i) return -1;
            }
        }
     return end>=nums.length-1?jump:-1;  
    }

   
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt(); // Number of elements
        int[] nums = new int[n];

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        System.out.println("Minimum jumps to reach last index: " + minimumJumps(nums));
    }
}

```


## Output:

<img width="876" height="407" alt="image" src="https://github.com/user-attachments/assets/9f8663a0-659d-4beb-ab18-f9293bd44ea0" />


## Result:
The program successfully implemented and the expected output is verified.

# EX 1C Job Sequencing using Greedy Approach
## DATE:21.10.2026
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
1. Sort all jobs in decreasing order of profit.

2. Find the maximum deadline among all jobs to determine the number of time slots needed.

3. Create a boolean array slot[] of size maxDeadline + 1 to track free time slots.

4. Initialize count = 0 (jobs done) and totalProfit = 0.

5. For each job in sorted order, try to assign it to the latest free slot before its deadline. if a free slot is found, mark it, increase count, and add the job’s
   profit.

6. After processing all jobs, return {count, totalProfit}.


## Program:
```
Program to solve Job Sequencing using Greedy Approach
Developed by: Subbiah S
Register Number: 212223220111
```
```
import java.util.*;

public class JobScheduling {

    static class Job {
        int id, deadline, profit;
        Job(int id, int deadline, int profit) {
            this.id = id;
            this.deadline = deadline;
            this.profit = profit;
        }
    }

    public static int[] jobScheduling(Job[] jobs, int n) {
        Arrays.sort(jobs, (a, b) -> b.profit - a.profit);

        int maxDeadline = 0;
        for (Job job : jobs) maxDeadline = Math.max(maxDeadline, job.deadline);

        boolean[] slot = new boolean[maxDeadline + 1];
        int count = 0, totalProfit = 0;

        for (Job job : jobs) {
            for (int j = job.deadline; j > 0; j--) {
                if (!slot[j]) {
                    slot[j] = true;
                    count++;
                    totalProfit += job.profit;
                    break;
                }
            }
        }

        return new int[]{count, totalProfit};
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        Job[] jobs = new Job[n];

        for (int i = 0; i < n; i++) {
            int id = sc.nextInt();
            int deadline = sc.nextInt();
            int profit = sc.nextInt();
            jobs[i] = new Job(id, deadline, profit);
        }

        int[] result = jobScheduling(jobs, n);
        System.out.println(result[0] + " " + result[1]);
    }
}
```


## Output:

<img width="365" height="501" alt="image" src="https://github.com/user-attachments/assets/8d4d8525-ad30-4bcb-8e04-a582c6240662" />


## Result:
The program successfully implemented and the expected output is verified.

# EX 2D Pattern Matching using Naive Approach.
## DATE:21.10.2026
## AIM:
To write a Java program to for given constraints.
Given text string with length n and a pattern with length m, the task is to prints all occurrences of pattern in text.
Note: You may assume that n > m.

Examples: 

Input:  text = "THIS IS A TEST TEXT", pattern = "TEST"
Output: Pattern found at index 10

Input:  text =  "AABAACAADAABAABA", pattern = "AABA"
Output: Pattern found at index 0, Pattern found at index 9, Pattern found at index 12
## Algorithm
1. Read the text string and pattern string.

2. Compute lengths: n = text.length() and m = pattern.length().

3. Loop i from 0 to n − m (possible starting positions in text).

4. For each i, compare the pattern with the text starting at position i.

5. If all characters match (inner loop completes), report the match index i.

6. Continue until all positions are checked.


## Program:
```
Program to perform Pattern Matching using Naive Approach
Developed by: Subbiah S
Register Number: 212223220111
```
```
import java.util.Scanner;

public class NaivePatternSearch {
    static void search(String text,String pattern){
        int n=text.length();
        int m=pattern.length();
        for(int i =0;i<=n-m;i++){
            int j;
            for( j=0;j<m;j++){
                if(text.charAt(i+j) != pattern.charAt(j))
                   break;
            }
            if(j==m)
                System.out.println("Pattern found at index " +i);
}
}
 

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

       
        String text = scanner.nextLine();

        String pattern = scanner.nextLine();

       
        search(text, pattern);

        scanner.close();
    }
}

```


## Output:
<img width="716" height="361" alt="image" src="https://github.com/user-attachments/assets/18502c1c-b457-46b5-b785-46ae1679356c" />


## Result:
The program successfully implemented and the expected output is verified.

# EX 2E Pattern Matching using KMP Algorithm.
## DATE:22.10.2026
## AIM:
To write a Java program for the following constraints.
Longest Palindromic Substring
Given a string s, return the longest palindromic substring in s.
using Manacher's Algorithm

## Algorithm
1. Transform the string by inserting # between characters (e.g., "babad" → #b#a#b#a#d#) to handle odd/even palindromes uniformly.

2. Create an array palindromeRadii[] to store the palindrome radius at each index and initialize center = 0, radius = 0.

3. Scan each position i in the transformed string and compute its mirror index using mirror = 2 * center - i.

4. If i is within the current right boundary radius, initialize palindromeRadii[i] = min(radius - i, palindromeRadii[mirror]).

5. Expand around index i while characters match on both sides and update the radius length for that center. If the palindrome expands beyond the current boundary,
   update center and radius.

6. After scanning all positions, find the index with the maximum radius, convert it back to the corresponding start index in the original string, and return the
   substring.


## Program:
```
Program to find longest palindromic substring using Manacher's Algorithm
Developed by: Subbiah S
Register Number: 212223220111
```
```
import java.util.Scanner;

public class Solution {
    public String longestPalindrome(String s) {
        
        StringBuilder sPrime = new StringBuilder("#");
        for (char c : s.toCharArray()) {
            sPrime.append(c).append("#");
        }

        int n = sPrime.length();
        int[] palindromeRadii = new int[n];
        int center = 0;
        int radius = 0;

       
        for (int i = 0; i < n; i++) {
            int mirror = 2 * center - i;

            if (i < radius) {
                palindromeRadii[i] = Math.min(radius - i, palindromeRadii[mirror]);
            }

            while (
                i + 1 + palindromeRadii[i] < n &&
                i - 1 - palindromeRadii[i] >= 0 &&
                sPrime.charAt(i + 1 + palindromeRadii[i]) == sPrime.charAt(i - 1 - palindromeRadii[i])
            ) {
                palindromeRadii[i]++;
            }

            if (i + palindromeRadii[i] > radius) {
                center = i;
                radius = i + palindromeRadii[i];
            }
        }

        
        int maxLength = 0;
        int centerIndex = 0;
        for (int i = 0; i < n; i++) {
            if (palindromeRadii[i] > maxLength) {
                maxLength = palindromeRadii[i];
                centerIndex = i;
            }
        }

        int startIndex = (centerIndex - maxLength) / 2;
        return s.substring(startIndex, startIndex + maxLength);
    }

   
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        //System.out.println("Enter a string:");
        String input = scanner.nextLine();

        Solution sol = new Solution();
        String result = sol.longestPalindrome(input);

        System.out.println("Longest Palindromic Substring: " + result);
        scanner.close();
    }
}

```


## Output:

<img width="781" height="305" alt="image" src="https://github.com/user-attachments/assets/d29a698a-aabf-4009-bd76-9b2dd87ea132" />


## Result:
The program successfully implemented and the expected output is verified.
