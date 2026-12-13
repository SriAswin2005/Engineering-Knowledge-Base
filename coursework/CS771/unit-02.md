# Minor 2 · Generative digit classification

[Course record](README.md) · [CS771 @ 2dd3298262](https://github.com/SriAswin2005/CS771/tree/2dd3298262925736d9088e27d98c71c3d6f566cc) · 2026-12-13 · Level A

Fit a Gaussian mixture per MNIST digit and combine each class likelihood with its prior for MAP classification. Evaluate mixtures using log-sum-exp to limit underflow. Under censored pixels, marginalize each component to the observed coordinates. For reconstruction, combine component conditional means with posterior responsibilities based on visible pixels.

The report compares complete and censored inputs and uniform versus class-specific mixture budgets. Table 7 reports 84.49% for uniform K=15 and 77.79% for the proposed nonuniform allocation. Unequal budgets can change estimation variance as well as model capacity. Only PDFs were found here. Reproduction needs the missing fitting code, preprocessing choices and splits.


## Evidence

- [minor2/CS771_Minor_Assignment_2-1.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/minor2/CS771_Minor_Assignment_2-1.pdf)
- [minor2/Minor Assignment 2 - CS771 2025-26-I.pdf](https://github.com/SriAswin2005/CS771/blob/2dd3298262925736d9088e27d98c71c3d6f566cc/minor2/Minor%20Assignment%202%20-%20CS771%202025-26-I.pdf)
