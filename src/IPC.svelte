<script>
  import { fade } from 'svelte/transition';

  let pinged = false;
  let pong = '';
  let loading = false;
  let showPong = false; 

  const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

  const delay = async (promise, ms) => {
    const [result] = await Promise.all([promise, sleep(ms)]);
    return result;
  };

  async function doPing() {
    loading = true;
    try {
      pinged = true;
      pong = await delay(window.api.ping(), 1000);
      showPong = true;
    } finally {
      loading = false;
      setTimeout(() => {
        showPong = false; 
      }, 3000);
    }
  }
</script>

<h2>IPC Test</h2>
{#if loading}
    <div class="spinner"></div>
{:else if pong && pinged}
    {#if showPong}
    <p
        class="pong"
        in:fade={{ duration: 200 }}
        out:fade={{ duration: 500 }}
        on:outroend={() => { pinged = false; }}
    >{pong}</p>
    {/if}
{:else}
    <button id="ping-btn" on:click={doPing}>Send Ping</button>
{/if}

<style>
  h2 {
    margin: 20px 0 8px; 
  }

  button { 
    padding: 8px 12px; 
    margin: 10px 0px 10px 0px;
    background-size: 200% 100%;
    font-size: 1.2rem; 
    cursor: pointer; 
    border: none;
    border-radius: 8px;
    background: linear-gradient(160deg, #e7873d, #FF3E00);

    animation: grow 0.3s;
  }

  .pong { 
    font-size: 1.4rem; 
  }

  .spinner {
    width: 26px;
    height: 26px;
    border: 6px solid #e7873d29;
    border-top-color: #e7873d;
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
    margin-top: 18px;
    margin-left: 23px;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  @keyframes grow {
    from { font-size: 1rem; }
    to { font-size: 1.2rem; }
  }
</style>