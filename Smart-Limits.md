# Smart Limits

**Status:** ⚠️ Experimental feature, disabled by default

## What it does

Automatically adds `\limits` to integrals when typing in display maths (`$$...$$`).

**Without Smart Limits:**
```latex
$$\int_{a}^{b}$$ → limits positioned to the right
```

**With Smart Limits enabled:**
```latex
$$\int_{a}^{b}$$ → expands to \int\limits_{a}^{b} → limits above/below
```

## Why it exists

In Obsidian's LaTeX rendering:

**Summations** (`\sum`) automatically place limits above/below in display maths:
```latex
$$\sum_{i=1}^{n}$$ → limits appear above/below ✓
```

**Integrals** (`\int`) always place limits to the right — even in display maths:
```latex
$$\int_{a}^{b}$$ → limits appear on the right
```

To get limits above/below for integrals, you must explicitly add `\limits`:
```latex
$$\int\limits_{a}^{b}$$ → limits above/below
```

This isn't a bug — the side positioning can look visually cleaner (more compact). **Smart Limits is a matter of personal preference** — for those who want integrals to match summations with limits above/below.

## How to enable

**Settings → Auto Math → Smart Limits** — toggle ON

Default: **OFF**

## When to enable

Enable if you:
- Prefer limits positioned above/below integral symbols in display maths
- Want integrals to match the visual style of summations
- Don't want to type `\limits` manually

Keep disabled if you prefer the default side positioning (more compact, often visually cleaner).

## Technical details

**Multiline detection:** Smart Limits scans up to 50 lines to detect `$$...$$` blocks.

**Example:**
```latex
$$
f(x) = 
\int  ← automatically expands to \int\limits_{}^{}
$$
```

**Note:** Only affects `\int` — summations already work correctly without this feature.