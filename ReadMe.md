## 🌳 100. Same Tree

- 🔑 **Idea:** Recursively check both nodes.  
- ✅ **Case 1:** Both `None` → return True.  
- ❌ **Case 2:** One `None` or values differ → return False.  
- 🔄 **Recurse:** Compare left subtrees **and** right subtrees.  
- ⏱️ **Time/Space:** O(n) time, O(h) space (recursion depth).  

```python
    def isSameTree(p, q):
        if not p and not q: 
            return True
        if (p and not q) or (q and not p): 
            return False
        if p.val != q.val:
            return False
        return isSameTree(p.left, q.left) and isSameTree(p.right, q.right)
```

## 🌲 572. Subtree of Another Tree

- 🔑 **Idea:** A subtree matches if any node’s tree equals `subRoot`.  
- 🛠️ **Helper:** `sameTree(a, b)` → recursively check structure + values.  
- 🔍 **Check:** At each node → `sameTree(root, subRoot)` OR recurse left/right.  
- ⏱️ **Time/Space:** O(m·n) worst case, O(h) space (recursion stack).  

```python
def isSubtree(root, subRoot):
    def isSameTree(p, q):
        if not p and not q: 
            return True
        if (p and not q) or (q and not p): 
            return False
        if p.val != q.val:
            return False
        return isSameTree(p.left, q.left) and isSameTree(p.right, q.right)
    
    def hasSubTree(root):
        if not root:
            return False
        if isSameTree(root, subRoot):
            return True
        return hasSubTree(root.left) or hasSubTree(root.right)
    return hasSubTree(root)
```
## 🌳 543. Diameter of Binary Tree

- 🔑 **Idea:** Diameter = longest path between any two nodes.  
- 🛠️ **Helper:** DFS returns height of a node (max depth).  
- 📏 **Update:** Track `max_diameter` as `left_height + right_height`.  
- ⏱️ **Time/Space:** O(n) time (visit all nodes), O(h) space (recursion).  

```python
def diameterOfBinaryTree(self, root):
    self.max_diameter = 0
    def height(root):
        if root is None:
            return 0
        left_height = height(root.left)
        right_height = height(root.right)
        diameter = left_height + right_height
        self.max_diameter = max(diameter, self.max_diameter)
        return 1 + max(left_height, right_height)
    height(root)
    return self.max_diameter
```


