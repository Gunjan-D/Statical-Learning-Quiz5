# qui5 (amsquiz)

## Overview
This project solves a coding problem on an array of non-negative integers.

You are given an array `numbers`. You repeatedly:
1. Find the **leftmost non-zero** element `numbers[i] = x`.
2. Starting from index `i` and moving right, subtract `x` from each element **while it is >= x**.
   - Stop when you hit an element `< x` or you reach the end.
3. Add `x` to the final answer.
4. Repeat until the array becomes all zeros.

The output is the **total sum added in step 3** over all iterations.

---

## Example
For `numbers = [3, 3, 5, 2, 3]`:

- Leftmost non-zero is `3`. Subtract from `[3,3,5]` -> array becomes `[0,0,2,2,3]`, answer += 3
- Leftmost non-zero is `2`. Subtract from `[2,2,3]` -> array becomes `[0,0,0,0,1]`, answer += 2
- Leftmost non-zero is `1`. Subtract from `[1]` -> array becomes `[0,0,0,0,0]`, answer += 1

Final answer = `3 + 2 + 1 = 6`

---

## Key Idea / Logic
- The leftmost non-zero index `i` only moves to the right.
- Each time we pick `x = numbers[i]`, we subtract it from a “run” of elements to the right that are at least `x`.
- We keep doing this until everything becomes zero.

This matches the algorithm exactly, but implemented efficiently by:
- Never scanning from the beginning again
- Modifying the array in place

---

## Algorithm (Step-by-step)
1. Set `i = 0`, `result = 0`
2. While `i < n`:
   - Move `i` right until `numbers[i] != 0`
   - If `i == n`, stop
   - Let `x = numbers[i]`
   - For `j = i` to `n-1`:
     - If `numbers[j] < x`, break
     - Else `numbers[j] -= x`
   - `result += x`
   - `i++`
3. Return `result`

---

## Time and Space Complexity
- **Time Complexity:** `O(n^2)` worst case  
  Reason: Up to `n` iterations, and each iteration can scan up to `n` elements.
- **Space Complexity:** `O(1)` extra space  
  Reason: We update the input array in place and only use a few variables.

---

## Java Solution (Copy-paste)
```java
int solution(int[] nums) {
    if (nums == null || nums.length == 0) return 0;

    int n = nums.length;
    long result = 0L;

    int i = 0;

    while (true) {
        // Step 1: find the leftmost non-zero element
        while (i < n && nums[i] == 0) i++;
        if (i == n) break; // all zeros

        int x = nums[i]; // x > 0

        // Step 2: subtract x from elements >= x starting from i
        for (int j = i; j < n; j++) {
            if (nums[j] < x) break;
            nums[j] -= x;
        }

        // Step 3: add x to the answer
        result += x;

        // Step 4: move to next index (since nums[i] is now 0)
        i++;
    }

    return (int) result;
}
