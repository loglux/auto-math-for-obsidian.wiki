# Custom Rules

> **Category:** Customization

Custom Rules allow you to extend Auto Math with your own LaTeX expansions. You define a trigger, and Auto Math inserts its expansion automatically when you press space inside `$...$` or `$$...$$`.

---

## 🖥️ Built-in Editor (Recommended)

The easiest way to manage Custom Rules is through the built-in editor:

**Settings → Auto Math → Custom Rules Editor**

With the GUI you can:

* add new rules
* edit existing ones
* delete rules
* import or export rule sets

The editor handles escaping automatically — you can type regular LaTeX commands like `\abs` or `\diff`.

---

## ✏️ Manual Editing (Optional)

If you want direct control, rules are stored in:

```
.obsidian/plugins/auto-math/auto-math.rules.json
```

Each rule has the form:

```json
{ "trigger": "\\cmd", "expand": "\\latex{}{}" }
```

* **trigger** — what you type
* **expand** — what Auto Math inserts

Remember: JSON uses `\\` to represent a single backslash.

---

## ➕ Adding a Rule Manually

1. Open the file `auto-math.rules.json`
2. Add a rule, for example:

```json
{ "trigger": "\\binom", "expand": "\\binom{}{}" }
```

3. Save the file — Auto Math reloads rules automatically
4. Use it in a note:

```
$\binom [space]
```

---

## 🧪 Quick Examples

### Absolute Value

```json
{ "trigger": "\\abs", "expand": "\\left|{}\\right|" }
```

Usage:

```
$\abs [space]
```

### Derivative

```json
{ "trigger": "\\diff", "expand": "\\frac{d{}}{d{}}" }
```

Usage:

```
$\diff [space]
```

---

## 🔗 Useful LaTeX Command References

If you want to create custom rule sets (math, physics, statistics, etc.), you can browse LaTeX command lists here:

* Math symbols: [https://oeis.org/wiki/List_of_LaTeX_mathematical_symbols](https://oeis.org/wiki/List_of_LaTeX_mathematical_symbols)
* Core math commands: [https://en.wikibooks.org/wiki/LaTeX/Mathematics](https://en.wikibooks.org/wiki/LaTeX/Mathematics)

Any command can be turned into a rule:

```json
{ "trigger": "\\mycmd", "expand": "\\SomeLatex{}" }
```

---
