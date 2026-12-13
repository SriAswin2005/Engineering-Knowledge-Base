# Major 1.2 · Rank-one inverse model

[Course record](README.md) · [CS771 @ 2dd3298262](https://github.com/SriAswin2005/CS771/tree/2dd3298262925736d9088e27d98c71c3d6f566cc) · 2026-12-13 · Level A

The assignment asks for eight nonnegative length-32 vectors from a 1,089-element model. Top-level my_decode reshapes the input into a 33 by 33 matrix and takes a NumPy SVD. It divides the leading singular value equally between the two factors through its square root.

The inner solver fixes otherwise free terms, retains a final bias term and separates signed combinations into positive and negative parts. Multiple parameter sets can represent the same model. The group report describes near-zero reconstruction distance. Inspect the residual and the discarded singular spectrum for non-rank-one inputs. No grading data or original parameter identities were verified.


## Evidence

- [major1-2/CS771_Major_Assignment_1_2_Report.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/CS771_Major_Assignment_1_2_Report.pdf)
- [major1-2/Major Assignment 1-2 - CS771 2025-26-I.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/Major%20Assignment%201-2%20-%20CS771%202025-26-I.pdf)
- [major1-2/dummy/dummy_submit.py](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/dummy/dummy_submit.py)
- [major1-2/dummy/submit.py](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/dummy/submit.py)
- [submit.py](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/submit.py)
