<html>
<body>
<h2>🧾 <strong>1️⃣ Page: Installation Guide</strong></h2>
<p><strong>Title:</strong> <code inline="">Installation-Guide</code></p>
<hr>
<h3>⚙️ Installation Guide</h3>
<p>Follow these steps to run <strong>Analytical CSV</strong> locally on your system:</p>
<hr>
<h4>🧩 Prerequisites</h4>
<ul>
<li>
<p><strong>Python 3.9+</strong></p>
</li>
<li>
<p><strong>pip</strong> (Python package installer)</p>
</li>
<li>
<p><strong>Git</strong> (optional but recommended)</p>
</li>
<li>
<p><strong>Internet connection</strong> (for dependencies)</p>
</li>
</ul>
<hr>
<h4>🪜 Step-by-Step Setup</h4>
<ol>
<li>
<p><strong>Clone the repository</strong></p>
<pre><code class="language-bash">git clone https://github.com/navvkhn/csv-analysis.git
cd csv-analysis
</code></pre>
</li>
<li>
<p><strong>Create a virtual environment</strong></p>
<pre><code class="language-bash">python -m venv venv
</code></pre>
</li>
<li>
<p><strong>Activate the environment</strong></p>
<p><strong>Windows PowerShell:</strong></p>
<pre><code class="language-bash">Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\activate
</code></pre>
<p><strong>macOS/Linux:</strong></p>
<pre><code class="language-bash">source venv/bin/activate
</code></pre>
</li>
<li>
<p><strong>Install dependencies</strong></p>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
</li>
<li>
<p><strong>Run the Streamlit app</strong></p>
<pre><code class="language-bash">streamlit run app.py
</code></pre>
</li>
<li>
<p><strong>Open in browser</strong><br>
Streamlit will open automatically, or visit:<br>
👉 <code inline="">http://localhost:8501</code></p>
</li>
</ol>
<hr>
<h4>🧠 Optional Tools</h4>
<p>If you plan to export charts as images, ensure <code inline="">kaleido</code> is installed:</p>
<pre><code class="language-bash">pip install kaleido
</code></pre>
<hr>
<h4>✅ You’re all set!</h4>
<p>Your local <strong>Analytical CSV</strong> app is ready to use!<br>
Upload your CSV, explore, and visualize your data in seconds.</p>
<hr>
