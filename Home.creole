Welcome to the buffer-social-remix wiki!

```HTML
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title> Key Features Overview</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 text-gray-800 font-sans p-8">
  <div class="max-w-6xl mx-auto">
    <h1 class="text-3xl font-bold mb-6 text-center text-indigo-700">
      </title> Key Features Overview
    </h1>

    <div class="grid md:grid-cols-2 gap-8">

      <!-- Instructions Best Practice -->
      <section class="bg-white p-6 rounded-2xl shadow">
        <h2 class="text-xl font-semibold text-indigo-600 mb-4">🗒️ Instructions Best Practice</h2>
        <p class="mb-2"><strong>Principles:</strong> Clear goals, defined constraints, and explicit tone/style. Treat the instruction like guidance for a teammate.</p>
        <ul class="list-disc ml-6 mb-2">
          <li>Define objectives, constraints, tone, and context.</li>
          <li>Ensure measurable outcomes (e.g., “3 bullet insights”).</li>
        </ul>

        <h3 class="font-medium mt-3">✅ Examples:</h3>
        <ul class="list-disc ml-6 mb-2 text-sm">
          <li><strong>Good:</strong> “Summarize this report into 3 key financial insights.”</li>
          <li><strong>Poor:</strong> “Summarize this.”</li>
        </ul>

        <h3 class="font-medium mt-3">⚠️ Common Pitfalls:</h3>
        <ul class="list-disc ml-6 text-sm">
          <li>Vague verbs – avoid “analyze” or “improve” without context.</li>
          <li>Overloaded prompts – separate unrelated tasks.</li>
          <li>Missing scope – specify length or tone.</li>
          <li>Assumed context – provide background data.</li>
        </ul>
      </section>

      <!-- Specialized Agents -->
      <section class="bg-white p-6 rounded-2xl shadow">
        <h2 class="text-xl font-semibold text-indigo-600 mb-4">🧩 Specialized Agents Configuration</h2>
        <p class="mb-2">Use specialized agents when workflows involve expert sub-tasks. Each should have a single clear purpose.</p>

        <ul class="list-disc ml-6 mb-2">
          <li><strong>Purpose:</strong> One defined mission (e.g., “Summarize customer reviews”).</li>
          <li><strong>Input Schema:</strong> Structured, validated fields.</li>
          <li><strong>Output Schema:</strong> Predictable JSON or markdown.</li>
        </ul>

        <p class="text-sm mb-2">Main agents orchestrate; specialized agents execute. Example chain:</p>
        <ul class="list-decimal ml-6 text-sm">
          <li>Research Agent → gathers context</li>
          <li>Summarizer Agent → distills insights</li>
          <li>Formatter Agent → outputs clean summary</li>
        </ul>
      </section>

      <!-- Tools -->
      <section class="bg-white p-6 rounded-2xl shadow">
        <h2 class="text-xl font-semibold text-indigo-600 mb-4">⚙️ Tools</h2>
        <p class="mb-2">Tools extend agent capabilities by performing grounded, real-world actions via APIs or functions.</p>
        <ul class="list-disc ml-6 mb-2 text-sm">
          <li><code>fetch_url()</code> – scrape data</li>
          <li><code>post_to_social()</code> – publish posts</li>
          <li><code>query_database()</code> – retrieve structured info</li>
        </ul>

        <h3 class="font-medium mt-3">Built-in vs Custom Tools</h3>
        <ul class="list-disc ml-6 text-sm">
          <li><strong>Built-in:</strong> Common ops like search, file I/O, code run.</li>
          <li><strong>Custom:</strong> Org-specific integrations (CRM, CMS, API).</li>
        </ul>

        <h3 class="font-medium mt-3">When to Create Custom Tools</h3>
        <ul class="list-disc ml-6 text-sm">
          <li>Task repeats often and needs consistency.</li>
          <li>Integration with proprietary systems.</li>
          <li>Enhanced reliability or auditability required.</li>
        </ul>
      </section>

      <!-- Workflows -->
      <section class="bg-white p-6 rounded-2xl shadow">
        <h2 class="text-xl font-semibold text-indigo-600 mb-4">🔁 Workflows</h2>
        <p class="mb-2">Workflows define how agents, tools, and decisions connect — orchestrating multi-step logic with resilience.</p>

        <h3 class="font-medium mt-3">Key Components</h3>
        <ul class="list-disc ml-6 text-sm mb-2">
          <li>Ordered tasks (sequential or parallel)</li>
          <li>Data passing between stages</li>
          <li>Error capture and retries</li>
        </ul>

        <h3 class="font-medium mt-3">Decision & Error Handling</h3>
        <ul class="list-disc ml-6 text-sm mb-2">
          <li>Conditional branches for alternate paths.</li>
          <li>Fallbacks and cached data usage.</li>
          <li>Transparent error logs.</li>
        </ul>

        <h3 class="font-medium mt-3">Ensuring Consistency</h3>
        <ul class="list-disc ml-6 text-sm">
          <li>Unified schemas across agents.</li>
          <li>Shared naming conventions.</li>
          <li>Central orchestration tracks progress.</li>
        </ul>
      </section>

    </div>

    <footer class="text-center text-gray-500 text-sm mt-10">
      Prepared for: <strong>Buffer EM Prep</strong> | © 2025
    </footer>
  </div>
</body>
</html>
```