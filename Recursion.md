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

def inorder(root):
    inorder(root.left)
    print(root.val)
    inorder(root.right)

def postorder(root):
    postorder(root.left)
    print(root.val)
    postorder(root.right)
```
Isn't it simple? Even if you are newbie on the recursion, you will be able to catch on quick. Why?
That's because you don't need to do **conquer** here. Just dividing is enough.


## Conquer
<img width="536" alt="image" src="https://github.com/yoongon/dsa/assets/38376255/ae0f726a-062c-4061-915e-e317fb37615e">
