### Huffman-Coding
## Aim
To implement Huffman coding to compress the data using Python.

## Software Required
Anaconda - Python 3.7
## Algorithm:
Step1: Get the input string from the user.

Step2: Create tree nodes using a NodeTree class to store the left and right child nodes.

Step3: Calculate the frequency of occurrence of each character in the input string.

Step4: Construct the Huffman tree by repeatedly combining the two nodes with the lowest frequencies until only one node remains.

Step5: Generate Huffman codes by traversing the tree. Assign 0 to the left branch and 1 to the right branch. Finally, print each character and its Huffman code.

## Program:
# Get the input String
```
# Get the input String
string = "AAABBBBCCCCCDDDDDDDD"
```

# Create tree nodes
```
# Create tree nodes
class NodeTree(object):

    def __init__(self, left=None, right=None):
        self.left = left
        self.right = right

    def children(self):
        return (self.left, self.right)
```


# Main function to implement huffman coding
```
# Main function to implement huffman coding

def huffman_code_tree(node, left=True, binString=''):

    if type(node) is str:
        return {node: binString}

    (l, r) = node.children()

    d = dict()

    d.update(huffman_code_tree(l, True, binString + '0'))
    d.update(huffman_code_tree(r, False, binString + '1'))

    return d
```


# Calculate frequency of occurrence

```
# Calculate frequency of occurrence

freq = {}

for c in string:
    if c in freq:
        freq[c] += 1
    else:
        freq[c] = 1

nodes = [(value, key) for key, value in freq.items()]

while len(nodes) > 1:

    nodes = sorted(nodes, key=lambda x: x[0])

    (key1, c1) = nodes[0]
    (key2, c2) = nodes[1]

    node = NodeTree(c1, c2)

    nodes = nodes[2:]

    nodes.append((key1 + key2, node))
```


# Print the characters and its huffmancode

```
# Print the characters and its huffmancode

huffmanCode = huffman_code_tree(nodes[0][1])

print('Char | Huffman code')

for char, code in huffmanCode.items():
    print(char, '   |', code)
```

## Output:
Print the characters and its huffmancode

  <img width="985" height="316" alt="image" src="https://github.com/user-attachments/assets/85e1feb4-814e-4adb-9733-0272d19e6891" />





## Result
Thus the huffman coding was implemented to compress the data using python programming.
