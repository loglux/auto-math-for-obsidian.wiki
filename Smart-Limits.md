<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Smart Limits</h1>
<blockquote>
<p><strong>Difficulty:</strong> 🟢 Beginner<br>
<strong>Category:</strong> Feature<br>
<strong>Auto Math Version:</strong> 0.2.0+</p>
</blockquote>
<hr>
<h2>📖 Overview</h2>
<p>Smart Limits is Auto Math's context-aware expansion feature for integrals and summations. It automatically chooses the right formatting based on whether you're in inline math (<code>$...$</code>) or display math (<code>$$...$$</code>).</p>
<p><strong>Key principle:</strong> The same trigger (<code>\int</code> or <code>\sum</code>) expands differently depending on context, giving you the mathematically appropriate format automatically.</p>
<hr>
<h2>🎯 Quick Decision Guide</h2>
<pre><code>Typing in $...$     → Compact form (subscript/superscript)
Typing in $$...$$   → Display form (limits above/below)
Smart Limits OFF    → Always same form
</code></pre>
<hr>
<h2>💡 Why Smart Limits Exists</h2>
<h3>The Problem</h3>
<p>In LaTeX, integrals and sums need different formatting in different contexts:</p>
<p><strong>Inline math</strong> (in text):</p>
<pre><code class="language-latex">The sum $\sum_{i=1}^{n} i$ is compact.
</code></pre>
<p><strong>Renders as:</strong><br>
The sum $\sum_{i=1}^{n} i$ is compact.</p>
<p>Limits as subscript/superscript keep the line height normal.</p>
<p><strong>Display math</strong> (standalone):</p>
<pre><code class="language-latex">$$
\sum\limits_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\sum\limits_{i=1}^{n} i = \frac{n(n+1)}{2}$$</p>
<p>Limits above and below the symbol make it more readable.</p>
<h3>The Manual Approach</h3>
<p>Without Smart Limits, you'd type:</p>
<ul>
<li><code>\sum_{}^{}</code> for inline</li>
<li><code>\sum\limits_{}^{}</code> for display</li>
</ul>
<p>You have to remember which one to use where.</p>
<h3>The Smart Limits Solution</h3>
<p>With Smart Limits enabled:</p>
<ul>
<li>Type <code>\sum [space]</code> anywhere</li>
<li>Auto Math detects context automatically</li>
<li>Expands to the correct form</li>
</ul>
<p><strong>Result:</strong> One command, always correct formatting.</p>
<hr>
<h2>🔄 How It Works</h2>
<h3>1. Inline Math Context</h3>
<p><strong>You type in inline math:</strong></p>
<pre><code>The integral $\int [space]
</code></pre>
<p><strong>Auto Math expands to:</strong></p>
<pre><code class="language-latex">The integral $\int_{}^{}
</code></pre>
<p><strong>Renders as:</strong><br>
The integral $\int_{}^{}$</p>
<p>Compact form with limits as subscript/superscript.</p>
<h3>2. Display Math Context</h3>
<p><strong>You type in display math:</strong></p>
<pre><code>$$
\int [space]
$$
</code></pre>
<p><strong>Auto Math expands to:</strong></p>
<pre><code class="language-latex">$$
\int\limits_{}^{}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\int\limits_{}^{}$$</p>
<p>Display form with limits above and below.</p>
<h3>3. Multiline Display Math</h3>
<p>Smart Limits scans up to 50 lines to detect display math context.</p>
<p><strong>Example:</strong></p>
<pre><code class="language-latex">$$
f(x) = 
\int [space]  ← detects display context
$$
</code></pre>
<p><strong>Expands to:</strong></p>
<pre><code class="language-latex">$$
f(x) = 
\int\limits_{}^{}
$$
</code></pre>
<hr>
<h2>📊 Comparison Table</h2>

Context | Smart Limits ON | Smart Limits OFF
-- | -- | --
$\int [space] | \int_{}^{} | \int_{}^{}
$$\int [space]$$ | \int\limits_{}^{} | \int_{}^{}
$\sum [space] | \sum_{}^{} | \sum_{}^{}
$$\sum [space]$$ | \sum\limits_{}^{} | \sum_{}^{}


<hr>
<h2>📝 Real-World Examples</h2>
<h3>Example 1: Inline Integral</h3>
<p><strong>Writing:</strong></p>
<pre><code class="language-latex">The fundamental theorem states that $\int_{a}^{b} f'(x) dx = f(b) - f(a)$.
</code></pre>
<p><strong>Renders as:</strong><br>
The fundamental theorem states that $\int_{a}^{b} f'(x) dx = f(b) - f(a)$.</p>
<p><strong>How to type with Smart Limits:</strong></p>
<pre><code>The fundamental theorem states that $\int [space]
</code></pre>
<p>Auto expands to <code>\int_{}^{}</code> (compact).</p>
<p>Text flows naturally without extra line spacing.</p>
<hr>
<h3>Example 2: Display Integral</h3>
<p><strong>Writing:</strong></p>
<pre><code class="language-latex">$$
\int\limits_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\int\limits_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}$$</p>
<p><strong>How to type with Smart Limits:</strong></p>
<pre><code>$$
\int [space]
$$
</code></pre>
<p>Auto expands to <code>\int\limits_{}^{}</code> (display).</p>
<p>Professional-looking integral with limits clearly visible.</p>
<hr>
<h3>Example 3: Summation in Display</h3>
<p><strong>Writing:</strong></p>
<pre><code class="language-latex">$$
\sum\limits_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\sum\limits_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}$$</p>
<p><strong>How to type with Smart Limits:</strong></p>
<pre><code>$$
\sum [space]
$$
</code></pre>
<p>Auto expands to <code>\sum\limits_{}^{}</code>.</p>
<p>Clear, readable formula.</p>
<hr>
<h3>Example 4: Multiple Operators</h3>
<p><strong>Writing:</strong></p>
<pre><code class="language-latex">$$
\int\limits_{0}^{1} \sum\limits_{k=0}^{\infty} \frac{x^k}{k!} dx
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\int\limits_{0}^{1} \sum\limits_{k=0}^{\infty} \frac{x^k}{k!} dx$$</p>
<p><strong>How to type:</strong></p>
<pre><code>$$
\int [space]    → \int\limits_{}^{}
\sum [space]    → \sum\limits_{}^{}
\frac [space]   → \frac{}{}
$$
</code></pre>
<p>All operators adapt to display context automatically.</p>
<hr>
<h2>⚙️ Configuration</h2>
<h3>Enabling/Disabling Smart Limits</h3>
<p><strong>To toggle Smart Limits:</strong></p>
<ol>
<li>Open Obsidian Settings</li>
<li>Find "Auto Math" in Community Plugins</li>
<li>Toggle "Smart Limits" ON/OFF</li>
</ol>
<p><strong>Default:</strong> ON</p>
<h3>When to Disable</h3>
<p>You might want to disable Smart Limits if:</p>
<ol>
<li>
<p><strong>You prefer manual control</strong><br>
Always type <code>\limits</code> yourself when needed.</p>
</li>
<li>
<p><strong>Working with specific styles</strong><br>
Some documents have style requirements that differ from standard.</p>
</li>
<li>
<p><strong>Compatibility concerns</strong><br>
If you're copying LaTeX to another system that doesn't support <code>\limits</code>.</p>
</li>
</ol>
<hr>
<h2>📚 Additional Resources</h2>
<p><strong>LaTeX Documentation:</strong></p>
<ul>
<li><a href="https://en.wikibooks.org/wiki/LaTeX/Mathematics#Sums_and_integrals">Limits notation in LaTeX</a></li>
<li><a href="https://en.wikibooks.org/wiki/LaTeX/Mathematics#Mathematics_environments">Display vs inline math</a></li>
</ul>
<hr>
<p><strong>Last updated:</strong> 30 November 2025<br>
<strong>Feature introduced:</strong> Auto Math v0.2.0</p>
</body>
</html>