<script>
  import bgUrl from './assets/background.jpg'
  import sveltePkg from 'svelte/package.json';
  import vite from 'vite/package.json';
  import IPC from './IPC.svelte';
  
  const versions = {
    node: window.api.versions.node(),
    chrome: window.api.versions.chrome(),
    electron: window.api.versions.electron(),
    vite: vite.version,
    svelte: sveltePkg.version
  };
</script>

<div class="bg" style={`background-image: url('${bgUrl}')`} aria-hidden="true"></div>
<div class="overlay" aria-hidden="true"></div>

<main>
<div class="top">
  <section>
    <h1>Electron + Svelte</h1>
    <p>Minimal starter template.</p>
  </section>
  <section>
    <h2>Environment</h2>
    <p>Node: {versions.node}</p>
    <p>Chrome: {versions.chrome}</p>
    <p>Vite: {versions.vite}</p>
    <p>Electron: {versions.electron}</p>
    <p>Svelte: {versions.svelte}</p>
  </section>
</div>
<div class="bottom">
  <section>
    <IPC />
  </section>
</div>
</main>

<style>
  :root { color-scheme: light dark; }
  main { 
    display: flex;
    flex-direction: column;
    justify-content: start;
    align-items: center;
    gap: 1.5rem;
    text-align: center;
    font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Helvetica, Arial, sans-serif; padding: 24px; 
    position: relative;
    z-index: 2; 
    min-height: 100vh;
  }

  .top {
    display: flex;
    flex-direction: column;
    margin-top: 3rem;
  }

  h1 { 
    margin: 0 0 -10px 0; 
    font-size: 2.4rem; 
    background: linear-gradient(90deg, #FF3E00, #4051b1, #FF3E00);
    background-size: 200% 100%;
    background-clip: text;
    -webkit-background-clip: text; 
    color: transparent;                 
    -webkit-text-fill-color: transparent;

    animation: gradient-slide 8s linear infinite;
  }

  @keyframes gradient-slide {
    0%   { background-position: 200% 50%; }
    100% { background-position: 0% 50%; }
  }

  h2 { 
    margin: 20px 0 8px; 
    font-size: 1.4rem; 
  }
  p {
    font-size: 1.2rem;
  }

    .bg {
    position: fixed;
    inset: 0;
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    z-index: 0;
    pointer-events: none;
    filter: hue-rotate(110deg);
  }

  .overlay {
    position: fixed;
    inset: 0;
    background-color: rgba(0, 0, 0, 0.92);
    backdrop-filter: blur(4px);
    z-index: 1;
    pointer-events: none;
  }
</style>
