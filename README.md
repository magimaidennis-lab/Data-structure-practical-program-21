# Data-structure-practical-program-21
class Node:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None

def preorder(root):
    if root:
        print(root.key, end=" ")
        preorder(root.left)
        preorder(root.right)

# Creating a simple AVL-like tree
root = Node(30)
root.left = Node(20)
root.right = Node(40)
root.left.left = Node(10)
root.left.right = Node(25)

print("Preorder Traversal:")
preorder(root)
Preorder Traversal:
30 20 10 25 40
