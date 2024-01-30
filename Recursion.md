# Why is recursion hard?
Recursion is hard because you are not familiar with handling return value. You may have heard of "Divide and Conquer". People may already know how to **divide** it but they are not familiar with **conquer**. To master the conquer you should master handling the return value.

## Divide
Let's solve one simple problem, "Binary Search Tree Traversal"
```python
def preorder(root):
    print(root.val)
    preorder(root.left)
    preorder(root.right)

```
It's called pre order traversal. Isn't it simple? 
Let's solve one more problem. "Maximum Depth of Binary Tree"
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


# Problems
## Validate Binary Search Tree
### Base Cases
First dominoes. Let's find out the case where recursion is not required.
```python
if not root:
   return True
if not (left_limit < root.val < right_limit):
   return True
```
### Relation
Forget about the relation and focus on handling return values.
```python
l = self.check(root.left, left_limit, root.val)
r = self.check(root.left, left_limit, root.val)
if l and r:
    return True
return False
```
### Hypothesis
Combine base case code and relation code.
```python
if not root:
    return True
if not (left_limit < root.val < right_limit):
   return True
l = self.check(root.left, left_limit, root.val)
r = self.check(root.left, left_limit, root.val)
if l and r:
    return True
return False
```

### Test
Please draw recursion diagram like this one. By testing it, you will see how the recursion work.
```python
        2
     /    \
    1     4
         / \
        3   5
        
      r(2, ll=-inf, rr=inf) L3
     /                          \
    r(1, ll=-inf, rr=2)          r(4, ll=-inf, rr=2)     
      /                  \
r(None, ll=-inf, rr=1) RT ....  
             
```

### Finalize code
After testing with some test case, you will be able to find bug or improve code
```python
class Solution:
    def check(self, root, left_limit, right_limit):
        if not root:
            return True

        return left_limit < root.val < right_limit \
            and self.check(root.left, left_limit, root.val) \
            and self.check(root.right, root.val, right_limit)

    def is_valid_bst(self, root) -> bool:
        return self.check(root, -math.inf, math.inf)
```