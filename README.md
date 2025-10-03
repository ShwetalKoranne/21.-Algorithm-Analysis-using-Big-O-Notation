# 21. Algorithm Analysis using Big O Notation 🚀

## 💡 Overview

**Big O notation** is a mathematical tool that describes the limiting behavior of a function when the argument tends towards a particular value or infinity. In computer science, it is commonly used to classify algorithms according to how their **run time** or **space requirements** grow as the **input size ($n$)** grows.

---

## What is Big O Notation?

Big O notation, written as **O($f(n)$)**, describes the **upper bound** of an algorithm's time or space complexity in the **worst-case scenario**. It gives us a standardized way to describe how the performance of an algorithm scales with the size of the input data.

### Key Characteristics:
* **Growth Rate**: How runtime increases as input size increases.
* **Worst Case**: Focuses on the maximum time/space an algorithm might need.
* **Asymptotic**: Behavior as input approaches infinity.
* **Scalability**: How well an algorithm performs with large datasets.

---

## Common Big O Time Complexities

### 1. **O(1) - Constant Time**
> 🟢 Performance: Excellent

* **Definition**: Algorithm takes the **same amount of time** regardless of input size.
* **Examples**:
    * Array element access by index.
    * Hash table lookup (average case).
    * Stack push/pop operations.
* **Graph**: Flat horizontal line.

```python
def get_first_element(arr):
    # Always takes same time regardless of array size
    return arr[0]
