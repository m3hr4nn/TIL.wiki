<h1>🧠 How This Repository Works</h1>

<p>This repository automatically generates and updates a summary <code>README.md</code> and a <code>posts.json</code> file based on your personal <code>.md</code> notes inside topic folders like <code>AI/</code>, <code>ELK/</code>, etc.</p>

<h2>🔁 Automated Workflow</h2>

<p>When you create or edit a <code>.md</code> file:</p>

<ol>
  <li>A <strong>GitHub Actions</strong> workflow is triggered.</li>
  <li>It runs the <code>update_readme.py</code> script.</li>
  <li>That script extracts metadata (title, preview, date) from each markdown file.</li>
  <li>It auto-generates:
    <ul>
      <li><code>README.md</code>: a formatted summary of all notes.</li>
      <li><code>posts.json</code>: structured data used by the GitHub Pages frontend.</li>
    </ul>
  </li>
</ol>

<h2>📈 Flowchart</h2>

<figure style="width: 300px;">
  <img src="https://github.com/user-attachments/assets/2444db81-c0c3-40e9-a58c-59f55ff22cb9" alt="Flowchart" width="300" height="300" />
  <figcaption style="display: block; margin-top: 0.5em; text-align: center; font-style: italic; font-size: 0.9em;">
    Figure 1: Workflow Flowchart
  </figcaption>
</figure>


<h2>🗃️ Key Files</h2>

<table>
  <thead>
    <tr>
      <th>File</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>update_readme.py</code></td>
      <td>Python script that extracts info and generates output</td>
    </tr>
    <tr>
      <td><code>README.md</code></td>
      <td>Markdown file summarizing all notes — auto-generated</td>
    </tr>
    <tr>
      <td><code>posts.json</code></td>
      <td>JSON file with structured note metadata — for dynamic frontend</td>
    </tr>
    <tr>
      <td><code>index.html</code></td>
      <td>GitHub Pages UI that loads <code>posts.json</code> dynamically</td>
    </tr>
    <tr>
      <td><code>requirements.txt</code></td>
      <td>Python dependency list</td>
    </tr>
    <tr>
      <td><code>.github/workflows/update-readme.yml</code></td>
      <td>GitHub Actions workflow definition</td>
    </tr>
  </tbody>
</table>

<h2>⚙️ Manual Workflow Trigger</h2>

<p>To run the workflow manually:</p>

<ol>
  <li>Go to the <strong>Actions</strong> tab</li>
  <li>Select the <strong>Update README</strong> workflow</li>
  <li>Click the <strong>"Run workflow"</strong> button</li>
</ol>

<p>This will run the Python script and regenerate both files.</p>

<h2>🌐 GitHub Pages</h2>

<p>The site at <a href="https://m3hr4nn.github.io/TIL/">https://m3hr4nn.github.io/TIL/</a> uses:</p>
<ul>
  <li><code>posts.json</code> to render the homepage dynamically</li>
  <li><code>index.html</code> to define the layout</li>
</ul>

<h2>🧪 Example Entry in <code>posts.json</code></h2>

<pre><code class="language-json">{
  "title": "Logstash Pipeline",
  "preview": "A Logstash pipeline is a configuration...",
  "date": "2025-07-16",
  "folder": "ELK",
  "url": "https://github.com/m3hr4nn/TIL/blob/main/ELK/logstash.md"
}
</code></pre>
