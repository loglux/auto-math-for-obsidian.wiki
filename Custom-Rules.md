# Custom Rules

> **Category:** Customization

Custom Rules allow you to extend Auto Math with your own LaTeX expansions. You define a trigger, and Auto Math inserts its expansion automatically as soon as you finish typing it inside `$...$` or `$$...$$`.

**Your rules are an overlay, not a replacement.** Since v0.2.9, `rules.json` only needs to contain what you're adding or changing — every built-in trigger you don't mention keeps working normally, including any new ones added in a later Auto Math update. Give a rule the same trigger as a built-in and it **overrides** that built-in; anything else just extends the pack.

---

## 🖥️ Built-in Editor (Recommended)

The easiest way to manage Custom Rules is through the built-in editor:

**Settings → Auto Math → Custom Rules Editor**

The **"Your rules"** list shows only your own additions/overrides (badged *Custom* or *Modified built-in* depending on whether the trigger already exists as a built-in). From there you can:

* **Add** a new rule
* edit the Trigger/Expand fields of an existing one
* **Delete** a rule
* **Save rules to file** — writes your overlay to `rules.json`
* **Discard** — throws away unsaved edits
* **Copy your rules as JSON** — copies just your overlay to the clipboard, handy as a backup or to move to another vault
* **Reset to default math pack** — clears all your customisations in one click

The editor handles escaping automatically — you can type regular LaTeX commands like `\abs` or `\diff`.

---

## ✏️ Manual Editing (Optional)

If you want direct control, rules are stored in:

```
.obsidian/plugins/auto-math/rules.json
```

Each rule has the form:

```json
{ "trigger": "\\cmd", "expand": "\\latex{}{}" }
```

* **trigger** — what you type
* **expand** — what Auto Math inserts

Remember: JSON uses `\\` to represent a single backslash. Again, only list rules you're adding or overriding — you don't need to copy the whole built-in pack in here.

---

## ➕ Adding a Rule Manually

1. Open the file `rules.json` (use **Create / open rules file** in settings if it doesn't exist yet)
2. Add a rule, for example:

```json
{ "trigger": "\\mycmd", "expand": "\\mycmd{}" }
```

3. Save the file — Auto Math reloads rules automatically
4. Use it in a note:

```
$\mycmd
```

---

## 🧪 Quick Examples

### Adding a new trigger: Derivative

```json
{ "trigger": "\\diff", "expand": "\\frac{d{}}{d{}}" }
```

Usage:

```
$\diff
```

### Overriding a built-in: bigger fraction bars

`\bmatrix` is already a built-in (`\begin{bmatrix}\n|\n\end{bmatrix}`). Reusing the same trigger with a different expansion replaces it with your own version:

```json
{ "trigger": "\\bmatrix", "expand": "\\begin{bmatrix}\n & \\\\\n\\end{bmatrix}" }
```

See [[Default Rules List]] for the full built-in pack before you decide whether to add or override.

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
