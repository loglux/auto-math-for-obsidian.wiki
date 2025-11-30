<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Fractions</h1>
<blockquote>
<p><strong>Difficulty:</strong> 🟢 Beginner<br>
<strong>Category:</strong> Operators</p>
</blockquote>
<hr>
<h2>📖 Overview</h2>
<p>LaTeX provides several fraction commands, each suited for different contexts. <strong>The key is choosing the right one based on where and how you use it.</strong></p>
<hr>
<h2>🎯 Quick Guide</h2>

Command | When to Use | Example
-- | -- | --
\frac | Default — use everywhere | $\frac{a}{b}$
\dfrac | Emphasize in inline math | $\dfrac{a}{b}$
\tfrac | Exponents, subscripts | $e^{\tfrac{a}{b}}$
\cfrac | Only continued fractions | See below


<hr>
<h2>1️⃣ <code>\frac</code> — Universal Fraction</h2>
<h3>In Auto Math</h3>
<pre><code>\frac [space]  →  \frac{}{}
</code></pre>
<h3>When to Use</h3>
<p>✅ <strong>Default choice</strong> — works 95% of the time<br>
✅ Adapts automatically: large in display, small in inline</p>
<h3>Examples</h3>
<p><strong>Inline math:</strong></p>
<pre><code class="language-latex">The golden ratio $\phi = \frac{1 + \sqrt{5}}{2}$ appears in nature.
</code></pre>
<p><strong>Renders as:</strong><br>
The golden ratio $\phi = \frac{1 + \sqrt{5}}{2}$ appears in nature.</p>
<p><strong>Display math:</strong></p>
<pre><code class="language-latex">$$
\frac{d}{dx}(x^n) = nx^{n-1}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\frac{d}{dx}(x^n) = nx^{n-1}$$</p>
<hr>
<h2>2️⃣ <code>\dfrac</code> — Always Large</h2>
<h3>In Auto Math</h3>
<pre><code>\dfrac [space]  →  \dfrac{}{}
</code></pre>
<h3>When to Use</h3>
<p>✅ Emphasize a fraction in inline math<br>
✅ Uniform sizing in matrices</p>
<h3>Example</h3>
<p><strong>In text:</strong></p>
<pre><code class="language-latex">The area $A = \dfrac{\pi d^2}{4}$ depends on diameter.
</code></pre>
<p><strong>Renders as:</strong><br>
The area $A = \dfrac{\pi d^2}{4}$ depends on diameter.</p>
<p><strong>Compare:</strong></p>
<ul>
<li><code>\frac</code>: $A = \frac{\pi d^2}{4}$ (small)</li>
<li><code>\dfrac</code>: $A = \dfrac{\pi d^2}{4}$ (large) ✨</li>
</ul>
<p>⚠️ <strong>Warning:</strong> May disrupt line spacing — use sparingly in paragraphs.</p>
<hr>
<h2>3️⃣ <code>\tfrac</code> — Always Small</h2>
<h3>In Auto Math</h3>
<pre><code>\tfrac [space]  →  \tfrac{}{}
</code></pre>
<h3>When to Use</h3>
<p>✅ Exponents and subscripts<br>
✅ Auxiliary fractions in display math</p>
<h3>Examples</h3>
<p><strong>In exponent:</strong></p>
<pre><code class="language-latex">$$
e^{\tfrac{i\pi}{2}} = i
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$e^{\tfrac{i\pi}{2}} = i$$</p>
<p><strong>Compare:</strong></p>
<ul>
<li><code>\frac</code>: $e^{\frac{i\pi}{2}}$ (too large)</li>
<li><code>\tfrac</code>: $e^{\tfrac{i\pi}{2}}$ (neat) ✨</li>
</ul>
<p><strong>In subscript:</strong></p>
<pre><code class="language-latex">$$
a_{\tfrac{n+1}{2}}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$a_{\tfrac{n+1}{2}}$$</p>
<hr>
<h2>4️⃣ <code>\cfrac</code> — Continued Fractions</h2>
<h3>In Auto Math</h3>
<pre><code>\cfrac [space]  →  \cfrac{}{}
</code></pre>
<h3>When to Use</h3>
<p>✅ <strong>ONLY</strong> for continued fractions<br>
❌ <strong>NOT</strong> for regular fractions</p>
<h3>Example: Golden Ratio</h3>
<pre><code class="language-latex">$$
\phi = 1 + \cfrac{1}{1 + \cfrac{1}{1 + \cfrac{1}{1 + \ddots}}}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\phi = 1 + \cfrac{1}{1 + \cfrac{1}{1 + \cfrac{1}{1 + \ddots}}}$$</p>
<h3>Why <code>\cfrac</code>?</h3>
<p><strong>With regular <code>\frac</code> (bad):</strong></p>
<p>$$1 + \frac{1}{1 + \frac{1}{1 + \frac{1}{1 + \frac{1}{x}}}}$$</p>
<p>Each level gets smaller — hard to read.</p>
<p><strong>With <code>\cfrac</code> (good):</strong></p>
<p>$$1 + \cfrac{1}{1 + \cfrac{1}{1 + \cfrac{1}{1 + \cfrac{1}{x}}}}$$</p>
<p>All levels same size — readable at any depth.</p>
<hr>
<h2>🎓 Real-World Examples</h2>
<h3>Derivative of Quotient</h3>
<pre><code class="language-latex">$$
\frac{d}{dx}\left(\frac{u}{v}\right) = \frac{v\frac{du}{dx} - u\frac{dv}{dx}}{v^2}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\frac{d}{dx}\left(\frac{u}{v}\right) = \frac{v\frac{du}{dx} - u\frac{dv}{dx}}{v^2}$$</p>
<p>Use <code>\frac</code> throughout — adapts automatically.</p>
<h3>Matrix with Uniform Fractions</h3>
<pre><code class="language-latex">$$
\begin{pmatrix}
\dfrac{1}{2} &amp; \dfrac{i}{2} \\
-\dfrac{i}{2} &amp; \dfrac{1}{2}
\end{pmatrix}
$$
</code></pre>
<p><strong>Renders as:</strong></p>
<p>$$\begin{pmatrix}
\dfrac{1}{2} &amp; \dfrac{i}{2} \
-\dfrac{i}{2} &amp; \dfrac{1}{2}
\end{pmatrix}$$</p>
<p>Use <code>\dfrac</code> for uniform element sizes.</p>
<hr>
<h2>💡 Quick Tips</h2>
<p><strong>Tip 1: Start with <code>\frac</code></strong><br>
Use it as default. Only switch to others when you have a specific reason.</p>
<p><strong>Tip 2: Avoid deep nesting</strong></p>
<pre><code class="language-latex">❌ \frac{1}{\frac{1}{\frac{1}{x}}}  (unreadable)
✅ Use \cfrac for chains
✅ Or simplify: just write x
</code></pre>
<p><strong>Tip 3: Display math for complex fractions</strong><br>
If a fraction has multiple terms or nested elements, use <code>$$...$$</code> for readability.</p>
<hr>
<h2>⚠️ Common Mistakes</h2>
<p><strong>Mistake 1: Forgetting braces</strong></p>
<pre><code class="language-latex">❌ \frac12      (breaks)
✅ \frac{1}{2}  (works)
</code></pre>
<p><strong>Mistake 2: Using <code>\cfrac</code> for simple fractions</strong></p>
<pre><code class="language-latex">❌ $\cfrac{a}{b}$  (wrong context)
✅ $\frac{a}{b}$   (correct)
</code></pre>
<p><strong>Mistake 3: Not adapting to context</strong></p>
<pre><code class="language-latex">❌ $\dfrac{a}{b}$ everywhere  (disrupts text)
✅ $\frac{a}{b}$ in paragraphs (adapts)
</code></pre>
<hr>
<h2>🔗 See Also</h2>
<ul>
<li>[[Getting Started]] — first commands to try</li>
<li>[[Smart Limits]] — another context-aware feature</li>
<li>[[Custom Rules]] — add your own fraction shortcuts</li>
</ul>
<hr>
<p><em>Last updated: 30 November 2025</em></p></body></html><!--EndFragment-->
</body>
</html>