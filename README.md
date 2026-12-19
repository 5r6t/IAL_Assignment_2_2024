# Second Assignment for Algorithms Class
## Introduction
In the second homework assignment, the following four tasks await you:
```bash
- `hashtable` - hash table (3pts),
- `btree/rec` - generic binary search tree and operations on it implemented recursively (3pts)
- `btree/iter` - generic binary search tree and operations on it implemented iteratively (3pts)
- `btree/exa` - **trivial** use of a binary search tree (1pt)
```
## Your task is to complete the function bodies in:
```bash
- `hashtable/hashtable.c`
- `btree/rec/btree.c`
- `btree/iter/btree.c`
- `btree/exa/exa.c`
```
## Submit via STUDIS with the **following naming**:
```bash
- `hashtable/hashtable.c` as `hashtable.c`,
- `btree/rec/btree.c` as `btree-rec.c`,
- `btree/iter/btree.c` as `btree-iter.c`,
- `btree/exa/exa.c` as `btree-exa.c`,
```
## Other files, your own functions
Do not submit other files and do not modify function signatures.
Helper functions should not be necessary unless explicitly mentioned.
If you use helper functions in exa.c, I strongly recommend ensuring uniqueness of identifiers, for example with the prefix _.

## Testing
A test application is attached, (`make test`, `make clean`).
The provided tests do not cover everything and it is recommended to **write your own tests**.

* The solution must be compilable and runnable on the server `eva.fit.vutbr.cz`.
* Failure to comply with the assignment (modifications to the skeleton, renaming files, failure to preserve the directory structure, etc.) will result in 0 points.
* An uncompilable solution or a solution that enters an infinite loop after execution will result in 0 points.
* Appropriate comments and proper memory deallocation.

The file exa.c must be compilable even if it is not complete (= it will be compiled and tested with the submitted btree implementations).

# Evaluation 
- 10/10?pts

## License
Any files not created by Jaroslav Mervart are governed by their own licenses and must be used accordingly.

This project is licensed under the GNU General Public License v3.0 or later.

See the [LICENSE](LICENSE) file for details.

Copyright (C) 2026 Jaroslav Mervart
