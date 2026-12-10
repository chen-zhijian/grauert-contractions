# Grauert contractions with a very ample first effective power

**Zhijian Chen** · Version 1

[Read the paper](papers/paper_v1.pdf) · [LaTeX source](papers/src/main.tex) · [Personal website](https://chen-zhijian.github.io/)

Deng, Li, Liu and Zhou asked whether global generation of the next tensor power follows when the first effective power of an ample line bundle is very ample. Every smooth plane curve of even degree $d\ge6$ carries a line bundle $A$ whose square is the hyperplane bundle and whose first effective odd power is $A^{d-1}$. In particular, its cube has no sections.

The total space of the dual bundle normalizes the ordinary blow-up of the contracted vertex. Along the exceptional curve this blow-up has transverse equation $v^2=u^{d-3}$. On a general smooth plane curve of even degree at least eight, the cube of every square root of the hyperplane bundle has no sections.

## Build the paper

Run the following command from the repository root with Python 3 and pdfLaTeX installed.

```sh
python verification/scripts/build.py
```

The script runs three LaTeX passes, checks the final log for unresolved references, and writes the compiled PDF to `build/main.pdf`. The [licensing notice](LICENSE-NOTICE.md) records the manuscript’s licensing status.
