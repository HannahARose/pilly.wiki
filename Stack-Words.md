let [a, b, c, d, ...] be the stack with the leftmost items being the top, the following are the stack after executing the following functions:

DUP:
[a, a, b, c, d, ...]

DROP:
[b, c, d, ...]

SWAP:
[b, a, c, d, ...]

OVER:
[b, a, b, c, d, ...]

ROT:
[c, a, b, d, ...]

2DUP:
[a, b, a, b, c, d, ...]

2DROP:
[c, d, ...]

2SWAP:
[c, d, a, b, ...]

2OVER:
[c, d, a, b, c, d, ...]