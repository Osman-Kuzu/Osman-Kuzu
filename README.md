<h1 align="center">Osman K.</h1>
<p align="center">
  Mersin, Turkey<br>
  Prompt engineering, red team, and small Python tools an agent can call.<br>
  Currently building an AI model.
</p>

<p align="center">
  <a href="https://github.com/Osman-Kuzu?tab=repositories">repositories</a>
</p>

---

Open to security and backend work. GitHub is the portfolio. Discord is on the profile.

## What is public right now

Nineteen single-file Python functions. Each repo is one function, the standard library, a `unittest` file, and a short roadmap of what is not built yet. No package index, no dependencies, no model weights.

They are reference implementations, not libraries. If you need the formula and the edge case in one screen, start here.

| Repo | Function |
| --- | --- |
| [stabmax](https://github.com/Osman-Kuzu/stabmax) | Softmax, max subtracted before the exp |
| [logsumexp](https://github.com/Osman-Kuzu/logsumexp) | `log(sum(exp(x)))` without overflow |
| [shannon](https://github.com/Osman-Kuzu/shannon) | Shannon entropy in bits |
| [kldiv](https://github.com/Osman-Kuzu/kldiv) | KL(p \|\| q) in nats |
| [cosine](https://github.com/Osman-Kuzu/cosine) | Cosine similarity |
| [zscore](https://github.com/Osman-Kuzu/zscore) | Z-score, population sd |
| [pearson](https://github.com/Osman-Kuzu/pearson) | Pearson correlation, population form |
| [ols1](https://github.com/Osman-Kuzu/ols1) | Ordinary least squares, one variable |
| [gini](https://github.com/Osman-Kuzu/gini) | Gini impurity of class counts |
| [newtonsqrt](https://github.com/Osman-Kuzu/newtonsqrt) | Square root by Newton |
| [horner](https://github.com/Osman-Kuzu/horner) | Horner polynomial evaluation |
| [lerp](https://github.com/Osman-Kuzu/lerp) | Linear interpolation on [0, 1] |
| [conv1d](https://github.com/Osman-Kuzu/conv1d) | 1D convolution, valid mode |
| [gramschmidt](https://github.com/Osman-Kuzu/gramschmidt) | Orthonormal basis, errors on a dependent vector |
| [extgcd](https://github.com/Osman-Kuzu/extgcd) | Extended gcd, Bézout coefficients |
| [modpow](https://github.com/Osman-Kuzu/modpow) | Modular exponentiation by squaring |
| [ema](https://github.com/Osman-Kuzu/ema) | Exponential moving average |
| [affineq](https://github.com/Osman-Kuzu/affineq) | Unsigned affine quantization, 0..255 |
| [symq](https://github.com/Osman-Kuzu/symq) | Symmetric int8 quantization, skips -128 |

Run any of them with `python <name>.py`. The README shows the printout.

## Not shipped yet

These are the agent tools I want next. None of them have a repository.

| Name | Job |
| --- | --- |
| lobe | One memory page for an agent, instead of resending the whole chat |
| ward | Check tool output and web pages for instructions before the model reads them |
| hush | Redact secrets before they land in a prompt, a log, or a commit |
| leash | Decide which shell commands an agent is allowed to run |
| atlas | A one-page map of a repo, so the agent does not open every file |
| rift | Read a saved email and say what the link is asking you to do |

A tool gets a row in the table above when it runs in one command. Until then it stays here.

## How a repo from me is laid out

The first line of the README is the problem. Install is one command. The example is output from a run, not a description of a run. Dependencies stay at zero unless the README says why. Tests use small inputs. The roadmap says what is missing.

I do not publish exploits, and these tools do not scan other people's machines.
