
## 📌 Odd-Even Linked List Rearrangement

This repository contains a C++ implementation to solve the **Odd-Even Linked List** problem using a `for` loop. The algorithm rearranges nodes so that all nodes at odd indices appear before even indices, while maintaining their original relative order.

---

### 🧠 Problem Statement

Given a singly linked list, group all the nodes with **odd indices** together followed by the nodes with **even indices**, and return the reordered list.

> **Note:** Indexing is **1-based**, i.e., the head node is at index 1 (odd).

---

### ✅ Example

**Input:**

```
1 -> 2 -> 3 -> 4 -> 5
```

**Output:**

```
1 -> 3 -> 5 -> 2 -> 4
```

---

### 🧾 Code

```cpp
/**
 * Definition for singly-linked list.
 * struct ListNode {
 *     int val;
 *     ListNode *next;
 *     ListNode() : val(0), next(nullptr) {}
 *     ListNode(int x) : val(x), next(nullptr) {}
 *     ListNode(int x, ListNode *next) : val(x), next(next) {}
 * };
 */
class Solution {
private:
    int lengthLL(ListNode* head){
        ListNode* count_temp = head;
        int count = 0;
        while (count_temp) {
            count_temp = count_temp->next;
            count++;
        }
        return count;
    }
public:
    ListNode* oddEvenList(ListNode* head) {
        int n = lengthLL(head);
        if (!head || !head->next) return head;

        ListNode* oddList = head;
        ListNode* evenList = head->next;
        ListNode* temp = evenList;
        ListNode* oddTemp = oddList;
        ListNode* evenTemp = evenList;

        for (int i = 2; i < n; i++) {
            temp = temp->next;
            if (i % 2 != 0) {
                oddTemp->next = temp;
                oddTemp = oddTemp->next;
            } else {
                evenTemp->next = temp;
                evenTemp = evenTemp->next;
            }
        }

        oddTemp->next = evenList;
        evenTemp->next = nullptr;
        return oddList;
    }
};
```

---

### 🧩 How It Works

1. First calculates the length of the list.
2. Splits nodes into two chains: **odd-indexed** and **even-indexed**.
3. Uses a `for` loop to traverse through the list.
4. Reconnects odd and even lists at the end.
5. Ensures the last even node’s `next` is `nullptr`.

---

### ⏱️ Time & Space Complexity

| Metric | Value |
| ------ | ----- |
| Time   | O(n)  |
| Space  | O(1)  |

