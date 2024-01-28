# Why is recursion hard?
Recursion is hard because you are not familiar with handling return value. You may have heard of "Divide and Conquer". People may already know how to **divide** it but they are not familiar with **conquer**. To master the conquer you should master handling the return value.

## Divide
Let's solve one simple problem, "Binary Search Tree Traversal"
Here is sample solution
```python
def preorder(root):
    print(root.val)
    preorder(root.left)
    preorder(root.right)

```
Isn't it simple? Let's solve one more problem. "Maximum Depth of Binary Tree"
Some of you solve this problem with this code.
```python
class Solution:
    def __init__(self):
        self.maxi = 0

    def sol(self, root, depth):
        if root:
            self.maxi = max(self.maxi, depth)
            self.sol(root.left, depth+1)
            self.sol(root.right, depth+1)

    def max_depth(self, root):
        self.sol(root, 1)
        return self.maxi
```
Iterating over the tree and save maximum depth onto the global variable.
BTW, can you solve without using global variable? If I ask you to solve with this it might becomes tricky to you.
That is because you are not familiar with handling return value. Let's see the detail. 

## Conquer
Divide is simple. To master the recursion, you need to master conquer.
<img width="536" alt="image" src="https://github.com/yoongon/dsa/assets/38376255/ae0f726a-062c-4061-915e-e317fb37615e">
