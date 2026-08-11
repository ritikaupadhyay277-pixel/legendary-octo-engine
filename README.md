# Rotate Image 90 Degrees Clockwise

## Problem

Given an `n x n` 2D matrix representing an image, rotate the image by **90 degrees clockwise**.

The rotation must be performed **in place**, meaning we should modify the given matrix without using another matrix.

## Approach

A 90 degree clockwise rotation can be performed in two steps:

1. **Transpose the matrix**
2. **Reverse every row**

### Step 1: Transpose

In a transpose, rows become columns.

We swap:

```cpp
matrix[i][j]
```

with:

```cpp
matrix[j][i]
```

We only iterate over the upper triangular part of the matrix:

```cpp
for (int i = 0; i < n - 1; i++) {
    for (int j = i + 1; j < n; j++) {
        swap(matrix[i][j], matrix[j][i]);
    }
}
```

For example:

```text
1 2 3
4 5 6
7 8 9
```

After transpose:

```text
1 4 7
2 5 8
3 6 9
```

### Step 2: Reverse Every Row

After transposing, reverse each row:

```cpp
for (int i = 0; i < n; i++) {
    reverse(matrix[i].begin(), matrix[i].end());
}
```

The matrix becomes:

```text
7 4 1
8 5 2
9 6 3
```

This is the matrix rotated 90 degrees clockwise.

## Algorithm

```cpp
class Solution {
public:
    void rotate(vector<vector<int>>& matrix) {
        int n = matrix.size();

        // Transpose
        for (int i = 0; i < n - 1; i++) {
            for (int j = i + 1; j < n; j++) {
                swap(matrix[i][j], matrix[j][i]);
            }
        }

        // Reverse every row
        for (int i = 0; i < n; i++) {
            reverse(matrix[i].begin(), matrix[i].end());
        }
    }
};
```

## Complexity

**Time Complexity:** `O(n²)`

Every element is processed a constant number of times.

**Space Complexity:** `O(1)`

The matrix is modified in place and no additional matrix is created.

## Key Idea

Remember:

```text
90° Clockwise Rotation
        ↓
Transpose
        ↓
Reverse Every Row
```
