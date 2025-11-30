# Command Reference

Complete list of all default commands in Auto Math v0.2.1.

---

## 📋 Quick Overview

Auto Math includes **38 essential commands** that add structure and save time:

- **Fractions** — 4 variants
- **Binomial coefficients** — 3 variants
- **Text & formatting** — 7 commands
- **Sums, integrals & limits** — 9 commands
- **Subscripts & superscripts** — 3 shortcuts
- **LaTeX environments** — 9 multiline templates

---

## Fractions

|Trigger|Expands to|Use case|
|---|---|---|
|`\frac`|`\frac{}{}`|Default fraction (adapts to context)|
|`\dfrac`|`\dfrac{}{}`|Display-style (always large)|
|`\tfrac`|`\tfrac{}{}`|Text-style (always small)|
|`\cfrac`|`\cfrac{}{}`|Continued fractions only|

**Learn more:** [[Fractions]]

---

## Binomial Coefficients

|Trigger|Expands to|Use case|
|---|---|---|
|`\binom`|`\binom{}{}`|Binomial coefficient|
|`\dbinom`|`\dbinom{}{}`|Display-style binomial|
|`\tbinom`|`\tbinom{}{}`|Text-style binomial|

**Example:**

```latex
\binom [space] → \binom{n}{k}
```

**Renders as:**  
$$\binom{n}{k}$$

---

## Text & Formatting

|Trigger|Expands to|Use case|
|---|---|---|
|`\text`|`\text{}`|Regular text in math mode|
|`\sqrt`|`\sqrt{}`|Square root|
|`\root`|`\sqrt[]{}`|nth root|
|`\abs`|`\left\|{}\right\|`|Absolute value|
|`\norm`|`\left\|{}\right\|
|`\vec`|`\vec{}`|Vector arrow|
|`\hat`|`\hat{}`|Hat accent|
|`\bar`|`\bar{}`|Bar accent|
|`\overline`|`\overline{}`|Overline|
|`\underline`|`\underline{}`|Underline|

**Examples:**

```latex
\sqrt [space] → \sqrt{2}
```

**Renders as:** $\sqrt{2}$

```latex
\abs [space] → \left|x\right|
```

**Renders as:** $\left|x\right|$

---

## Sums, Integrals & Limits

|Trigger|Expands to|Use case|
|---|---|---|
|`\sum`|`\sum_{}^{}`|Summation|
|`\int`|`\int_{}^{}`|Integral|
|`\lim_`|`\lim_{}`|Limit|
|`\limsup`|`\limsup_{}`|Limit superior|
|`\liminf`|`\liminf_{}`|Limit inferior|
|`\max`|`\max_{}`|Maximum|
|`\min`|`\min_{}`|Minimum|
|`\inf`|`\inf_{}`|Infimum|
|`\sup`|`\sup_{}`|Supremum|

**Smart Limits:** `\sum` and `\int` automatically adapt to inline/display context.

**Learn more:** [[Smart Limits]]

**Examples:**

Inline: $\sum_{i=1}^{n} i$

Display: $$\sum\limits_{i=1}^{n} i = \frac{n(n+1)}{2}$$

---

## Logarithms

|Trigger|Expands to|Use case|
|---|---|---|
|`\log`|`\log_{}`|Logarithm with base|

**Example:**

```latex
\log [space] → \log_{2}(x)
```

**Renders as:** $\log_{2}(x)$

**Note:** `\ln` and `\lg` are NOT included — they're short enough to type manually.

---

## Subscripts & Superscripts

|Trigger|Expands to|Use case|
|---|---|---|
|`\pow`|`{}^{}`|Power (explicit)|
|`^^`|`^{}`|Superscript shortcut|
|`__`|`_{}`|Subscript shortcut|

**Examples:**

```latex
x^^ → x^{2}
```

**Renders as:** $x^{2}$

```latex
a__ → a_{n}
```

**Renders as:** $a_{n}$

---

## LaTeX Environments

Multiline templates for complex structures:

|Trigger|Expands to|Use case|
|---|---|---|
|`\align`|`\begin{align}...\end{align}`|Aligned equations with numbering|
|`\aligned`|`\begin{aligned}...\end{aligned}`|Aligned equations without numbering|
|`\gather`|`\begin{gather}...\end{gather}`|Centred equations|
|`\cases`|`\begin{cases}...\end{cases}`|Piecewise functions|
|`\array`|`\begin{array}{}...\end{array}`|Custom arrays|
|`\matrix`|`\begin{matrix}...\end{matrix}`|Matrix without brackets|
|`\pmatrix`|`\begin{pmatrix}...\end{pmatrix}`|Matrix with ( )|
|`\bmatrix`|`\begin{bmatrix}...\end{bmatrix}`|Matrix with [ ]|
|`\split`|`\begin{split}...\end{split}`|Split long equations|

**Example:**

```latex
$$
\align [space]
$$
```

**Expands to:**

```latex
$$
\begin{align}
| ← cursor here
\end{align}
$$
```

**Example usage:**

```latex
$$
\begin{align}
x + y &= 5 \\
x &= 5 - y
\end{align}
$$
```

**Renders as:**

$$\begin{align} x + y &= 5 \ x &= 5 - y \end{align}$$
