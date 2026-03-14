# reverse-array-recursion-cpp
A simple C++ program to reverse an array using recursion. This project demonstrates how recursion can be used to swap elements from the beginning and end of an array until the entire array is reversed.
# Reverse an Array using Recursion (C++)

## 📌 Overview

This project demonstrates how to **reverse an array using recursion** in C++.

Recursion works by repeatedly calling the same function with updated parameters until a **base condition** is reached.

## 🚀 Features

* Recursive array reversal
* Simple and beginner-friendly implementation
* Demonstrates swapping and recursion concepts

## 🧠 Algorithm

1. Take the array as input.
2. Start with two pointers:

   * `start` (beginning of array)
   * `end` (last index of array)
3. Swap the elements at `start` and `end`.
4. Recursively call the function with:

   * `start + 1`
   * `end - 1`
5. Stop when `start >= end`.

## 💻 Code

```cpp
#include <iostream>
using namespace std;

void reverseArray(int arr[], int start, int end) {
    if (start >= end)
        return;

    swap(arr[start], arr[end]);
    reverseArray(arr, start + 1, end - 1);
}

int main() {
    int n;
    cin >> n;

    int arr[n];

    for (int i = 0; i < n; i++)
        cin >> arr[i];

    reverseArray(arr, 0, n - 1);

    for (int i = 0; i < n; i++)
        cout << arr[i] << " ";

    return 0;
}
```

## ▶️ Example

Input

```
5
1 2 3 4 5
```

Output

```
5 4 3 2 1
```

## ⏱️ Time Complexity

**O(N)**

## 📚 Concepts Used

* Recursion
* Array Manipulation
* Swapping

## 📂 Project Structure

```
reverse-array-recursion-cpp
│
├── main.cpp
└── README.md
```
