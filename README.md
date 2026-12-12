# Java-Programming-Solutions
- Array operations - String manipulation - Number programs - Searching and sorting - Basic OOP concepts

import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        int max = arr[0];
        int secondMax = Integer.MIN_VALUE;

        for (int i = 1; i < n; i++) {
            if (arr[i] > max) {
                secondMax = max;
                max = arr[i];
            } else if (arr[i] > secondMax && arr[i] != max) {
                secondMax = arr[i];
            }
        }

        System.out.println("Largest: " + max);
        if (secondMax != Integer.MIN_VALUE) {
            System.out.println("Second Largest: " + secondMax);
        } else {
            System.out.println("No second largest element");
        }

        sc.close();
    }
}
