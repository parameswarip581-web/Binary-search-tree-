# Binary-search-tree-
Practice program 
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None
def insert(root, data):
    if root is None:
        return Node(data)
    if data < root.data:
        root.left = insert(root.left, data)
    else:
        root.right = insert(root.right, data)
    return root
def search(root, key):
    if root is None:
        print "Not Found"
    elif root.data == key:
        print "Found"
    elif key < root.data:
        search(root.left, key)
    else:
        search(root.right, key)
def findMin(root):
    while root.left:
root = root.left
    return root
def delete(root, key):
    if root is None:
        return root
    if key < root.data:
        root.left = delete(root.left, key)
    elif key > root.data:
        root.right = delete(root.right, key)
    else:
        if root.left is None:
            return root.right
        elif root.right is None:
            return root.left
        temp = findMin(root.right)
        root.data = temp.data
        root.right = delete(root.right, temp.data)
    return root
def display(root):
    if root:
        display(root.left)
        print root.data,
        display(root.right)
root = None
root = insert(root, 50)
root = insert(root, 30)
root = insert(root, 70)
print "BST:"
display(root)
print "\nSearch 30:"
search(root, 30)
print "Delete 30"
root = delete(root, 30)
print "BST after delete:"
display(root)
OUTPUT:

BST:
30 50 70

Search 30:
Found
Delete 30
BST after delete:
50 70
