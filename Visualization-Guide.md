<h2>📊 <strong>2️⃣ Page: Visualization Guide</strong></h2>
<p><strong>Title:</strong> <code inline="">Visualization-Guide</code></p>
<hr>
<h3>📈 Visualization Guide</h3>
<p>This guide walks you through the <strong>interactive visualization</strong> options in <strong>Analytical CSV</strong>.</p>
<hr>
<h4>🧩 Step 1 — Choose Columns</h4>
<ul>
<li>
<p>Select X and Y axes from your dataset.</p>
</li>
<li>
<p>Analytical CSV automatically detects numeric and categorical columns.</p>
</li>
</ul>
<hr>
<h4>🧩 Step 2 — Pick a Chart Type</h4>
<p>Available chart types:</p>

Category | Chart Types
-- | --
Basic | Bar, Line, Area, Scatter
Distribution | Box Plot, Histogram
Composition | Pie, Donut, Sunburst, Funnel
Specialized | Bubble Chart (size-based visual)


<hr>
<h4>🧩 Step 3 — Customize Your Chart</h4>
<p>You can modify:</p>
<ul>
<li>
<p><strong>Axis labels</strong> and types (linear, log, category)</p>
</li>
<li>
<p><strong>Aggregation</strong> (Count, Sum, Average, Min, Max)</p>
</li>
<li>
<p><strong>Color schemes</strong> and themes</p>
</li>
<li>
<p><strong>Data labels</strong> (inside/outside)</p>
</li>
<li>
<p><strong>Legend position</strong></p>
</li>
<li>
<p><strong>Facets (small multiples)</strong> for grouped comparisons</p>
</li>
</ul>
<hr>
<h4>🧩 Step 4 — Apply Filters</h4>
<p>Refine your data using:</p>
<ul>
<li>
<p><strong>Categorical filters</strong> (multi-select)</p>
</li>
<li>
<p><strong>Date range filters</strong> (slider or calendar input)</p>
</li>
</ul>
<hr>
<h4>🧩 Step 5 — Export &amp; Share</h4>
<ul>
<li>
<p>📤 <strong>Export charts as 4K PNG</strong><br>
Each visualization can be downloaded with super-high resolution.</p>
</li>
<li>
<p>📄 <strong>Download filtered CSV</strong><br>
Get your filtered data instantly for further analysis.</p>
</li>
</ul>
<hr>
<h4>💡 Pro Tip</h4>
<p>Experiment with different aggregations and chart types — sometimes a <strong>simple bar chart</strong> reveals patterns a <strong>scatter plot</strong> hides!</p>
<hr>
<h2>⚙️ <strong>3️⃣ Page: Troubleshooting</strong></h2>
<p><strong>Title:</strong> <code inline="">Troubleshooting</code></p>
<hr>
<h3>🧰 Troubleshooting Guide</h3>
<p>Common issues and their solutions for <strong>Analytical CSV</strong>.</p>
<hr>
<h4>⚠️ “ModuleNotFoundError” on Streamlit Cloud</h4>
<p><strong>Cause:</strong> Missing dependency.<br>
<strong>Fix:</strong><br>
Make sure your <code inline="">requirements.txt</code> includes:</p>
<pre><code>streamlit
pandas
plotly
kaleido
numpy
openpyxl
</code></pre>
<p>Then commit and push again — Streamlit Cloud will rebuild automatically.</p>
<hr>
<h4>⚠️ “Running scripts is disabled on this system”</h4>
<p><strong>Cause:</strong> PowerShell policy blocks <code inline="">.venv</code> activation.<br>
<strong>Fix:</strong></p>
<pre><code class="language-bash">Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\activate
</code></pre>
<hr>
<h4>⚠️ Git push errors like “non-fast-forward”</h4>
<p><strong>Cause:</strong> Remote repo has updates you don’t have.<br>
<strong>Fix:</strong></p>
<pre><code class="language-bash">git pull origin main --rebase
git push origin main
</code></pre>
<hr>
<h4>⚠️ CSV not loading correctly</h4>
<p><strong>Cause:</strong> Encoding or delimiter issue.<br>
<strong>Fix:</strong></p>
<ul>
<li>
<p>Check if the file is UTF-8 encoded.</p>
</li>
<li>
<p>Try saving CSV again with “UTF-8” encoding in Excel or Notepad++.</p>
</li>
<li>
<p>Use smaller files (&lt;200MB) for faster performance.</p>
</li>
</ul>
<hr>
<h4>⚠️ “Kaleido not found” during export</h4>
<p><strong>Fix:</strong></p>
<pre><code class="language-bash">pip install kaleido
</code></pre>
<hr>
<h4>🧩 General Tips</h4>
<ul>
<li>
<p>Always restart Streamlit after major code changes:</p>
<pre><code class="language-bash">Ctrl + C
streamlit run app.py
</code></pre>
</li>
<li>
<p>Keep your dependencies updated:</p>
<pre><code class="language-bash">pip install -U streamlit pandas plotly
</code></pre>
</li>
</ul>
<hr>
<h3>💬 Need help?</h3>
<p>Open a <a href="https://github.com/navvkhn/csv-analysis/issues">GitHub Issue</a><br>
or reach out to <strong><a href="https://github.com/navvkhn">Naved Khan</a></strong>.</p>
<hr>
<p>Would you like me to add a <strong>“Contributing Guide”</strong> page next (with PR guidelines, branch naming, etc.) so your repo looks fully professional for public collaboration?</p></body></html><!--EndFragment-->
</body>
</html>Perfect 🔥 Let’s make your **`csv-analysis` GitHub Wiki** look professional and structured — just like a polished open-source product.

Below are **three subpages** you can directly paste into your GitHub Wiki.
Each one complements your **Home page** nicely.

---

## 🧾 **1️⃣ Page: Installation Guide**

**Title:** `Installation-Guide`

---

### ⚙️ Installation Guide

Follow these steps to run **Analytical CSV** locally on your system:

---

#### 🧩 Prerequisites

* **Python 3.9+**
* **pip** (Python package installer)
* **Git** (optional but recommended)
* **Internet connection** (for dependencies)

---

#### 🪜 Step-by-Step Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/navvkhn/csv-analysis.git
   cd csv-analysis
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv venv
   ```

3. **Activate the environment**

   **Windows PowerShell:**

   ```bash
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   .\venv\Scripts\activate
   ```

   **macOS/Linux:**

   ```bash
   source venv/bin/activate
   ```

4. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

5. **Run the Streamlit app**

   ```bash
   streamlit run app.py
   ```

6. **Open in browser**
   Streamlit will open automatically, or visit:
   👉 `http://localhost:8501`

---

#### 🧠 Optional Tools

If you plan to export charts as images, ensure `kaleido` is installed:

```bash
pip install kaleido
```

---

#### ✅ You’re all set!

Your local **Analytical CSV** app is ready to use!
Upload your CSV, explore, and visualize your data in seconds.

---

## 📊 **2️⃣ Page: Visualization Guide**

**Title:** `Visualization-Guide`

---

### 📈 Visualization Guide

This guide walks you through the **interactive visualization** options in **Analytical CSV**.

---

#### 🧩 Step 1 — Choose Columns

* Select X and Y axes from your dataset.
* Analytical CSV automatically detects numeric and categorical columns.

---

#### 🧩 Step 2 — Pick a Chart Type

Available chart types:

| Category     | Chart Types                      |
| ------------ | -------------------------------- |
| Basic        | Bar, Line, Area, Scatter         |
| Distribution | Box Plot, Histogram              |
| Composition  | Pie, Donut, Sunburst, Funnel     |
| Specialized  | Bubble Chart (size-based visual) |

---

#### 🧩 Step 3 — Customize Your Chart

You can modify:

* **Axis labels** and types (linear, log, category)
* **Aggregation** (Count, Sum, Average, Min, Max)
* **Color schemes** and themes
* **Data labels** (inside/outside)
* **Legend position**
* **Facets (small multiples)** for grouped comparisons

---

#### 🧩 Step 4 — Apply Filters

Refine your data using:

* **Categorical filters** (multi-select)
* **Date range filters** (slider or calendar input)

---

#### 🧩 Step 5 — Export & Share

* 📤 **Export charts as 4K PNG**
  Each visualization can be downloaded with super-high resolution.
* 📄 **Download filtered CSV**
  Get your filtered data instantly for further analysis.

---

#### 💡 Pro Tip

Experiment with different aggregations and chart types — sometimes a **simple bar chart** reveals patterns a **scatter plot** hides!

---

## ⚙️ **3️⃣ Page: Troubleshooting**

**Title:** `Troubleshooting`

---

### 🧰 Troubleshooting Guide

Common issues and their solutions for **Analytical CSV**.

---

#### ⚠️ “ModuleNotFoundError” on Streamlit Cloud

**Cause:** Missing dependency.
**Fix:**
Make sure your `requirements.txt` includes:

```
streamlit
pandas
plotly
kaleido
numpy
openpyxl
```

Then commit and push again — Streamlit Cloud will rebuild automatically.

---

#### ⚠️ “Running scripts is disabled on this system”

**Cause:** PowerShell policy blocks `.venv` activation.
**Fix:**

```bash
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\activate
```

---

#### ⚠️ Git push errors like “non-fast-forward”

**Cause:** Remote repo has updates you don’t have.
**Fix:**

```bash
git pull origin main --rebase
git push origin main
```

---

#### ⚠️ CSV not loading correctly

**Cause:** Encoding or delimiter issue.
**Fix:**

* Check if the file is UTF-8 encoded.
* Try saving CSV again with “UTF-8” encoding in Excel or Notepad++.
* Use smaller files (<200MB) for faster performance.

---

#### ⚠️ “Kaleido not found” during export

**Fix:**

```bash
pip install kaleido
```

---

#### 🧩 General Tips

* Always restart Streamlit after major code changes:

  ```bash
  Ctrl + C
  streamlit run app.py
  ```
* Keep your dependencies updated:

  ```bash
  pip install -U streamlit pandas plotly
  ```

---

### 💬 Need help?

Open a [[GitHub Issue](https://github.com/navvkhn/csv-analysis/issues)](https://github.com/navvkhn/csv-analysis/issues)
or reach out to **[[Naved Khan](https://github.com/navvkhn)](https://github.com/navvkhn)**.
