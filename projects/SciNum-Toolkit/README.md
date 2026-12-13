# SciNum-Toolkit

Explore nonlinear roots, linear systems and dominant eigenpairs interactively.

**B · Understands the approach** · AI likely involved per account-wide statement. Exact file and team contributions unknown.

[Public repository](https://github.com/SriAswin2005/SciNum-Toolkit) · Numerical tools · Implementation present · Static review · 2026-12-13

[main @ 2ad3b9f2dd](https://github.com/SriAswin2005/SciNum-Toolkit/tree/2ad3b9f2dd5a18b5857484162e22d7acf209275b) · 2 commits · 2025-07-06 to 2025-07-06

Serve the repository root via `python -m http.server 8000` and open index.html. The navigation and display modules separate UI handling from numerical iteration. root-finding.js provides fixed point, Newton, bisection and secant methods. Bisection maintains a sign bracket for a continuous function. Newton uses a derivative and secant uses two prior iterates. Near-zero denominators and a noncontractive fixed-point map can prevent convergence.

linear-systems.js performs Gaussian elimination with pivot checks, cubic work and quadratic matrix storage. eigenvalue.js iterates the power method. A dense multiplication costs quadratic work per iteration. Equal-magnitude dominant eigenvalues or an initial vector without the dominant component can defeat convergence. Check residual norms in addition to successive iterate differences.


## Source guide

- [README.md](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/README.md)
- [css/README.md](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/css/README.md)
- [js/JAVASCRIPT_SPLIT_SUMMARY.md](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/JAVASCRIPT_SPLIT_SUMMARY.md)
- [js/app.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/app.js)
- [js/config.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/config.js)
- [js/display.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/display.js)
- [js/eigenvalue.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/eigenvalue.js)
- [js/linear-systems.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/linear-systems.js)
- [js/math-utils.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/math-utils.js)
- [js/navigation.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/navigation.js)
- [js/root-finding.js](https://github.com/SriAswin2005/SciNum-Toolkit/blob/2ad3b9f2dd5a18b5857484162e22d7acf209275b/js/root-finding.js)

16 of 21 tracked files processed as text. See [coverage](../../maintenance/COVERAGE_REPORT.md) for exclusions.

[Repository index](../../REPOSITORY_INDEX.md) · [Attribution rules](../../AI_CONTEXT.md)
