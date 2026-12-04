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
