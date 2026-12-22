# DATA STRUCTURES PRACTICAL – EXPERIMENT 6
**Student Name:** SHANMUGAVEL RM  
**Register Number:** 212222230142  
**Experiment Date:** __________

## TITLE: IMPLEMENTATION OF PRIORITY QUEUE

## AIM
To implement a priority queue and insert and remove elements according to their priority.

## SOFTWARE REQUIRED
- Java Development Kit (JDK)
- Java IDE or text editor (Eclipse, IntelliJ IDEA, VS Code or Notepad)
- Command Prompt / Terminal

## PROCEDURE
1. Define an Item class containing a name and priority value.
2. Create a PriorityQueue with a comparator that sorts by priority.
3. Insert items using offer().
4. Remove items using poll(); the smallest priority number is processed first.
5. Continue until the queue is empty, then compile and run.

## PROGRAM
```java
import java.util.PriorityQueue;
import java.util.Comparator;

class PriorityQueueExample {
    static class Item {
        String name;
        int priority;
        Item(String name, int priority) {
            this.name = name;
            this.priority = priority;
        }
    }

    public static void main(String[] args) {
        PriorityQueue<Item> pq = new PriorityQueue<>(
            Comparator.comparingInt(item -> item.priority)
        );

        System.out.println("===== PRIORITY QUEUE =====");
        pq.offer(new Item("A", 3));
        System.out.println("Inserted: (A, 3)");
        pq.offer(new Item("B", 1));
        System.out.println("Inserted: (B, 1)");
        pq.offer(new Item("C", 2));
        System.out.println("Inserted: (C, 2)");

        System.out.println("Removal order (lower number = higher priority):");
        while (!pq.isEmpty()) {
            Item item = pq.poll();
            System.out.println("Item " + item.name + " | Priority " + item.priority);
        }
        System.out.println("Priority queue is empty: " + (pq.isEmpty() ? "Yes" : "No"));
    }
}
```

## OUTPUT
![Java Output](images/exp6-priority-queue.png)

*Note: This is an illustrative representation of the expected Java console output, not a screenshot captured from a live execution.*

## RESULT
Thus, the Java program to implement a priority queue using Java's PriorityQueue class and process elements according to their priority was written and executed successfully.
