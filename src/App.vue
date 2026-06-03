<template>
  <div class="shell">
    <header class="top-bar">
      <h1>Vanitum Test Suite <span class="badge">Vue</span></h1>
      <p>Enter each service's public URL and probe its endpoints to verify the platform.</p>
    </header>

    <main class="grid">
      <div v-for="svc in services" :key="svc.slug" class="card">
        <div class="card-header" :style="{ borderLeftColor: svc.color }">
          <span class="dot" :style="{ background: svc.color }"></span>
          <strong>{{ svc.label }}</strong>
          <code class="slug">{{ svc.slug }}</code>
        </div>
        <div class="card-body">
          <div class="row">
            <input
              class="url-input"
              :placeholder="`https://${svc.slug}.yourdomain.com`"
              v-model="states[svc.slug].url"
            />
          </div>
          <div class="btn-row">
            <button @click="probe(svc.slug, '/health')"
              :disabled="!states[svc.slug].url || states[svc.slug].loading">/health</button>
            <button @click="probe(svc.slug, '/env')"
              :disabled="!states[svc.slug].url || states[svc.slug].loading">/env</button>
            <div class="call-row">
              <input class="slug-input" placeholder="target-slug"
                v-model="states[svc.slug].callSlug" />
              <button @click="probeCall(svc.slug)"
                :disabled="!states[svc.slug].url || !states[svc.slug].callSlug || states[svc.slug].loading">
                /call
              </button>
            </div>
          </div>
          <p v-if="states[svc.slug].loading" class="status loading">Fetching...</p>
          <p v-if="states[svc.slug].error" class="status error">{{ states[svc.slug].error }}</p>
          <pre v-if="states[svc.slug].result" class="result">{{ stringify(states[svc.slug].result) }}</pre>
        </div>
      </div>
    </main>

    <section class="guide">
      <h2>How to test inter-service communication</h2>
      <ol>
        <li>Deploy all three API services on Vanitum.</li>
        <li>On each app's Manage page, link the other two services.</li>
        <li>Redeploy after linking so the <code>*_INTERNAL_URL</code> env vars are injected.</li>
        <li>Use <strong>/call/[slug]</strong> — e.g. <code>/call/vanitum-test-python</code> —
          to make one service call another internally and return the result.</li>
        <li>Use <strong>/chain/[slug1]/[slug2]</strong> to test a two-hop chain.</li>
      </ol>
    </section>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const services = [
  { label: 'Node.js API',     slug: 'vanitum-test-node',   color: '#68a063' },
  { label: 'Spring Boot API', slug: 'vanitum-test-spring', color: '#6db33f' },
  { label: 'Python API',      slug: 'vanitum-test-python',  color: '#3776ab' },
]

const states = reactive(Object.fromEntries(
  services.map(s => [s.slug, { url: '', callSlug: '', loading: false, error: null, result: null }])
))

async function probe(slug, path) {
  const s = states[slug]
  if (!s.url) return
  s.loading = true; s.error = null; s.result = null
  try {
    const r = await fetch(s.url.replace(/\/$/, '') + path)
    s.result = await r.json()
  } catch (e) {
    s.error = e.message
  } finally {
    s.loading = false
  }
}

function probeCall(slug) {
  if (states[slug].callSlug) probe(slug, `/call/${states[slug].callSlug}`)
}

function stringify(data) {
  return JSON.stringify(data, null, 2)
}
</script>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: #f0f2f5; color: #111; min-height: 100vh;
}
.shell { max-width: 1100px; margin: 0 auto; padding: 32px 20px; }
.top-bar { margin-bottom: 32px; }
.top-bar h1 { font-size: 22px; font-weight: 700; margin-bottom: 6px; }
.top-bar p  { font-size: 14px; color: #555; }
.badge {
  display: inline-block; background: #fef3c7; color: #92400e;
  border-radius: 6px; padding: 2px 8px; font-size: 13px; font-weight: 600; margin-left: 8px;
}
.grid {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 20px; margin-bottom: 40px;
}
.card { background: #fff; border-radius: 12px; border: 1px solid #e5e7eb; overflow: hidden; }
.card-header {
  display: flex; align-items: center; gap: 10px;
  padding: 14px 16px; border-bottom: 2px solid #eee; border-left: 4px solid;
}
.dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; }
.slug { font-size: 11px; color: #888; margin-left: auto; }
.card-body { padding: 16px; }
.row { margin-bottom: 12px; }
.url-input {
  width: 100%; padding: 8px 10px; border: 1px solid #d1d5db;
  border-radius: 6px; font-size: 13px; outline: none;
}
.url-input:focus { border-color: #6366f1; }
.btn-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; }
button {
  padding: 7px 14px; border-radius: 6px; font-size: 12px; font-weight: 500;
  border: 1px solid #d1d5db; background: #fff; cursor: pointer; transition: background 0.15s;
}
button:hover:not(:disabled) { background: #f3f4f6; }
button:disabled { opacity: 0.4; cursor: not-allowed; }
.call-row { display: flex; gap: 6px; align-items: center; width: 100%; }
.slug-input {
  flex: 1; padding: 7px 10px; border: 1px solid #d1d5db;
  border-radius: 6px; font-size: 12px; outline: none;
}
.status { font-size: 13px; margin-bottom: 10px; }
.status.loading { color: #6366f1; }
.status.error   { color: #dc2626; }
.result {
  font-size: 12px; line-height: 1.5; background: #f9fafb; border: 1px solid #e5e7eb;
  border-radius: 6px; padding: 10px; overflow-x: auto; max-height: 220px;
  white-space: pre-wrap; word-break: break-all;
}
.guide { background: #fff; border: 1px solid #e5e7eb; border-radius: 12px; padding: 24px; }
.guide h2 { font-size: 15px; font-weight: 600; margin-bottom: 14px; }
.guide ol { padding-left: 20px; }
.guide li { font-size: 13px; color: #374151; margin-bottom: 8px; line-height: 1.5; }
.guide code { background: #f3f4f6; padding: 1px 5px; border-radius: 4px; font-size: 12px; }
</style>
