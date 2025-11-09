<template>
  <section class="page">
    <!-- HEADER -->
    <header class="page-header fancy">
  <div class="hero-title">
    <h1>The Rick and Morty</h1>
    <p class="subtitle">Character Gallery</p>
  </div>

  <div class="toolbar">
    <button class="btn" @click="prev" :disabled="loading || page <= 1">
      ‹ Prev
    </button>
    <button class="btn" @click="next" :disabled="loading || !nextpag">
      Next ›
    </button>
    <span class="page-indicator">Page {{ page }}</span>
  </div>
</header>



    <div v-if="loading" class="state state-info">
      Loading characters…
    </div>

    <!-- control de errores  -->
    <div v-else-if="error" class="state state-error">
      {{ error }}
      <button class="btn small" style="margin-top:.75rem;" @click="reload">
        Try again
      </button>
    </div>

    
    <div v-else class="grid">
      <article v-for="c in personajes" :key="c.id" class="card">
        <img :src="c.image" :alt="c.name" class="card-image" />

        <div class="card-body">
          <h2 class="card-name">{{ c.name }}</h2>

         
          <p class="card-status">
            <span
              class="status-dot"
              :style="{ backgroundColor: getStatusColor(c.status) }"
            ></span>
            {{ c.status }} – {{ c.species }}
          </p>

          
          <p class="card-meta">
            <span class="label">Gender:</span> {{ c.gender }}
          </p>
          <p class="card-meta">
            <span class="label">Origin:</span> {{ c.origin?.name }}
          </p>
          <p class="card-meta">
            <span class="label">Last location:</span> {{ c.location?.name }}
          </p>
          <p class="card-meta">
            <span class="label">ID:</span> {{ c.id }}
          </p>
        </div>
      </article>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// Estados
const page = ref(1)
const loading = ref(false)
const error = ref('')
const personajes = ref([])
const nextpag = ref(false)

// limite de de cartas  cargadas por paguina 
const LIMIT = 20
const API = 'https://rickandmortyapi.com/api/character'

// estado de los colores de vivo o muerto 
function getStatusColor(status) {
  const s = String(status || '').toLowerCase()
  if (s === 'alive') return '#22c55e'    
  if (s === 'dead') return '#ef4444'     
  return '#9ca3af'                       
}


function reload () { load() }
function next ()   { page.value++; load() }
function prev ()   { page.value = Math.max(1, page.value - 1); load() }


async function load () {
  loading.value = true
  error.value = ''
  personajes.value = []

  try {
    const res = await fetch(`${API}?page=${page.value}`)
    if (!res.ok) throw new Error(`HTTP ${res.status}`)

    const data = await res.json()
    personajes.value = (data.results || []).slice(0, LIMIT)
    nextpag.value = Boolean(data.info?.next)
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'Unexpected error'
    nextpag.value = false
  } finally {
    loading.value = false
  }
}

onMounted(load)
</script>

<style>

body {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background: #050816;
  color: #e5e7eb;
}

.page {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem 3rem;
}


.page-header.fancy {
  flex-direction: column;
  text-align: center;
  margin-bottom: 2rem;
  position: relative;
}

.hero-title {
  position: relative;
  padding: 2rem 1rem;
  margin-bottom: 1.5rem;
}

.hero-title h1 {
  font-size: 3.2rem;
  font-weight: 800;
  letter-spacing: -1px;
  color: #0ea5e9; 
  text-shadow: 0 0 18px rgba(14,165,233,0.5);
  margin: 0;
}

.hero-title .subtitle {
  font-size: 1.2rem;
  color: #a3e635; 
  margin: .3rem 0 0;
  letter-spacing: .8px;
}

.hero-title::before {
  content: "";
  position: absolute;
  top: 45%;
  left: 50%;
  transform: translate(-50%, -50%) scale(2);
  width: 240px;
  height: 240px;
  background: radial-gradient(circle at center, rgba(14,165,233,0.15), transparent 70%);
  z-index: -1;
  border-radius: 50%;
  filter: blur(25px);
}

@media (max-width: 720px) {
  .hero-title h1 {
    font-size: 2.4rem;
  }
  .hero-title .subtitle {
    font-size: 1rem;
  }
}



.btn {
  border-radius: 999px;
  border: 1px solid #4b5563;
  background: #111827;
  color: #e5e7eb;
  padding: .45rem .9rem;
  font-size: .9rem;
  cursor: pointer;
  transition: background .15s ease, transform .05s ease, box-shadow .15s ease;
  box-shadow: 0 0 0 rgba(0,0,0,0);
}

.btn.ghost {
  background: transparent;
}

.btn.small {
  padding: .35rem .75rem;
  font-size: .85rem;
}

.btn:hover:not(:disabled) {
  background: #1f2937;
  transform: translateY(-1px);
  box-shadow: 0 6px 14px rgba(0,0,0,.4);
}

.btn:disabled {
  opacity: .5;
  cursor: not-allowed;
  box-shadow: none;
}


.state {
  border-radius: 16px;
  padding: 1rem 1.25rem;
  margin-top: .5rem;
  font-size: .95rem;
}

.state-info {
  background: #020617;
  border: 1px solid #1f2937;
  color: #e5e7eb;
}

.state-error {
  background: #1f1020;
  border: 1px solid #7f1d1d;
  color: #fecaca;
}


.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 1.5rem;
  margin-top: .5rem;
}


.card {
  background: #020617;
  border-radius: 18px;
  overflow: hidden;
  border: 1px solid #1e293b;
  box-shadow: 0 18px 45px rgba(15, 23, 42, .8);
  display: flex;
  flex-direction: column;
}

.card-image {
  width: 100%;
  height: 220px;
  object-fit: cover;
}

.card-body {
  padding: 1rem 1.1rem 1.1rem;
}

.card-name {
  margin: 0 0 .35rem;
  font-size: 1.05rem;
  font-weight: 700;
}

.card-status {
  display: flex;
  align-items: center;
  gap: .35rem;
  margin: 0 0 .6rem;
  font-size: .9rem;
  color: #e5e7eb;
}

.status-dot {
  width: .55rem;
  height: .55rem;
  border-radius: 999px;
  display: inline-block;
}

.card-meta {
  margin: .15rem 0;
  font-size: .85rem;
  color: #9ca3af;
}

.label {
  font-weight: 600;
  color: #e5e7eb;
  margin-right: .25rem;
}


@media (max-width: 720px) {
  .page-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .toolbar {
    width: 100%;
    flex-wrap: wrap;
  }
}
</style>
