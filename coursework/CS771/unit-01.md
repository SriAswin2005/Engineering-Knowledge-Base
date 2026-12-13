# Minor 1 · Debugging dual coordinate optimization

[Course record](README.md) · [CS771 @ 2dd3298262](https://github.com/SriAswin2005/CS771/tree/2dd3298262925736d9088e27d98c71c3d6f566cc) · 2026-12-13 · Level A

The supplied notebook studies a C-SVM on arbiter-PUF challenge–response data. One coordinate update changes αᵢ, the cached weight vector and bias. The group report adds the old coordinate to the margin correction, divides the correction by the squared row norm plus one for the regularized bias and clips to [0,C]. Update the cached state using the change in αᵢ.

The notebook’s doCoordOptCSVMDual still assigns the correction directly. It is unsafe to cite a notebook rerun as evidence for the corrected solution. Compare primal and dual traces, vary C, initialization, horizon and training size separately, and fix the split. The report describes roughly 95% accuracy at moderate C. That is experiment-specific.


## Evidence

- [minor1/CS771_Minor_Assignment_1 Report.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/minor1/CS771_Minor_Assignment_1%20Report.pdf)
- [minor1/Minor Assignment 1 - CS771 2025-26-I.ipynb](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/minor1/Minor%20Assignment%201%20-%20CS771%202025-26-I.ipynb)
- [minor1/Minor Assignment 1 - CS771 2025-26-I.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/minor1/Minor%20Assignment%201%20-%20CS771%202025-26-I.pdf)
