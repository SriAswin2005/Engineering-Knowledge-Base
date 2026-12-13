# Major 1.1 · Product kernel

[Course record](README.md) · [CS771 @ 2dd3298262](https://github.com/SriAswin2005/CS771/tree/2dd3298262925736d9088e27d98c71c3d6f566cc) · 2026-12-13 · Level A

The model multiplies a scalar x by a function of z and adds an intercept. Scaling the z-feature map by x and appending a constant yields the kernel xᵢxⱼ(1 + zᵢᵀzⱼ)² + 1. Top-level submit.py uses scikit-learn polynomial_kernel with degree 2 and unit gamma and offset, multiplies elementwise by the scalar outer product and adds one. The dense n by m Gram matrix uses O(nm) storage and O(nmd) work for d-dimensional z.

The assignment fixes the function interface and limits libraries. The dummy submission is incomplete. The group report gives R² near 0.97. A separate audit check using NumPy default_rng(17), nine scalar x values and nine two-feature z rows reproduced the formula with maximum absolute difference 0. Passing three x columns produced a shape error because the code flattens x. This checks the input contract and formula only.


## Evidence

- [major1-2/CS771_Major_Assignment_1_2_Report.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/CS771_Major_Assignment_1_2_Report.pdf)
- [major1-2/Major Assignment 1-2 - CS771 2025-26-I.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/Major%20Assignment%201-2%20-%20CS771%202025-26-I.pdf)
- [major1-2/dummy/dummy_submit.py](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/dummy/dummy_submit.py)
- [major1-2/dummy/submit.py](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/major1-2/dummy/submit.py)
- [submit.py](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/submit.py)
