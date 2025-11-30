# Getting Started with Auto Math

> A quick guide to installing the plugin and writing your first equations.

---

## 📦 Installation

### Manual Installation

1. Download the latest release from:
   [https://github.com/loglux/auto-math-for-obsidian/releases](https://github.com/loglux/auto-math-for-obsidian/releases)
2. Copy `main.js` and `manifest.json` into your vault:

```
.obsidian/plugins/auto-math/
```

3. Open **Settings → Community Plugins** and enable **Auto Math**.

---

## ⚙️ Basic Configuration

Open **Settings → Auto Math** to access plugin options.

**Key options:**

* **Enable/Disable plugin** — toggle processing on or off.
* **Smart Limits** — automatically adjusts `\int` and `\sum` based on inline vs display math.
* **Debug Logs** — optional; only needed for troubleshooting.

Auto Math works immediately with default settings.

---

## 🎯 Essential Commands

Below are the core commands you’ll use most often.

### Fraction — `\\frac`

Type:

```
$\frac [space]
```

Expands to:

```
$\frac{}{}
```

### Square Root — `\\sqrt`

Type:

```
$\sqrt [space]
```

Expands to:

```
$\sqrt{}
```

### Summation — `\\sum`

Inline math:

```
$\sum [space]
```

→ `\sum_{}^{}`

Display math (with Smart Limits):

```
$$
\sum [space]
$$
```

→ `\sum\limits_{}^{}`

### Integral — `\\int`

Inline:

```
$\int [space]
```

→ `\int_{}^{}`

---

## 📝 Your First Full Equation

Let’s write the quadratic formula:

```
$\frac [space]
```

Fill it in:

```
$\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
```

Renders as:

$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$

---

## 🔄 [Smart Limits](Smart-Limits)

Auto Math adjusts integrals and sums depending on context:

* **Inline:** compact form (`\int_{}`)
* **Display:** full limits (`\int\limits_{}`)

For details, see **[Smart Limits](Smart-Limits)**.

---

## 🔧 [Customisation](Custom-Rules)

You can add your own commands using **[Custom Rules](Custom-Rules) Editor**:

**Settings → Auto Math → Custom Rules Editor**

To learn more, visit **[Custom Rules](Custom-Rules)**.

---

## 📚 Next Steps

* **Fractions:** deeper explanation — [[Fractions](Fractions)](Fractions)
* **Smart Limits:** advanced behaviour — [[Smart Limits](Smart-Limits)](Smart-Limits)
* **Create your own shortcuts:** [[Custom Rules](Custom-Rules)](Custom-Rules)

---

You’re ready to start typing math with Auto Math! ✨