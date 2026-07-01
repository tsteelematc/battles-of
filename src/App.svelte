<script>
  import { onMount } from 'svelte'
  import { fade, fly } from 'svelte/transition'

  const battles = [
    {
      slug: 'american-revolution',
      title: 'Battles of The American Revolution',
      years: '1775-1783',
      description: 'Placeholder page for major engagements of the American Revolution.',
      image:
        'linear-gradient(145deg, rgba(29, 78, 216, 0.2), rgba(191, 219, 254, 0.85))',
    },
    {
      slug: 'mexican-american-war',
      title: 'Battles of the Mexican American War',
      years: '1846-1848',
      description: 'Placeholder page for notable battles of the Mexican American War.',
      image:
        'linear-gradient(145deg, rgba(180, 83, 9, 0.25), rgba(253, 230, 138, 0.85))',
    },
    {
      slug: 'war-of-1812',
      title: 'Battles of the War of 1812',
      years: '1812-1815',
      description: 'Placeholder page for key engagements from the War of 1812.',
      image:
        'linear-gradient(145deg, rgba(20, 83, 45, 0.25), rgba(187, 247, 208, 0.85))',
    },
  ]

  const routeBySlug = Object.fromEntries(battles.map((battle) => [battle.slug, battle]))

  function getRouteFromHash() {
    const hashPath = window.location.hash.replace(/^#\/?/, '')
    return hashPath || 'home'
  }

  let route = 'home'

  function syncRoute() {
    route = getRouteFromHash()
  }

  function goHome() {
    window.location.hash = '/'
  }

  function openBattle(slug) {
    window.location.hash = `/${slug}`
  }

  $: selectedBattle = routeBySlug[route]

  onMount(() => {
    syncRoute()
    window.addEventListener('hashchange', syncRoute)

    return () => window.removeEventListener('hashchange', syncRoute)
  })
</script>

{#key route}
  <main class="shell" in:fade={{ duration: 240 }} out:fade={{ duration: 180 }}>
    <header class="hud">
      <div>
        <p class="hud-kicker">Hex &amp; Counter Companion</p>
        <p class="hud-title">Battles Of</p>
      </div>
      <div class="hud-tags">
        <span>Theater: North America</span>
        <span>Mode: Browse</span>
      </div>
    </header>

    {#if route === 'home'}
      <section class="home-view panel">
        <header class="header">
          <p class="eyebrow">Campaign Select</p>
          <h1>Choose a conflict to begin</h1>
        </header>

        <div class="card-grid">
          {#each battles as battle, index}
            <button
              class="battle-card"
              type="button"
              style={`--card-image: ${battle.image};`}
              on:click={() => openBattle(battle.slug)}
              in:fly={{ y: 12, duration: 360, delay: index * 90 }}
            >
              <div class="placeholder-image" aria-hidden="true"></div>
              <div class="card-copy">
                <p class="card-years">{battle.years}</p>
                <h2>{battle.title}</h2>
              </div>
            </button>
          {/each}
        </div>
      </section>
    {:else if selectedBattle}
      <section class="detail-view panel">
        <button class="back-button" type="button" on:click={goHome}>← Back to home</button>
        <div class="detail-card">
          <div
            class="placeholder-image detail-image"
            style={`--card-image: ${selectedBattle.image};`}
          ></div>
          <div class="detail-copy">
            <p class="card-years">{selectedBattle.years}</p>
            <h1>{selectedBattle.title}</h1>
            <p>{selectedBattle.description}</p>
          </div>
        </div>
      </section>
    {:else}
      <section class="detail-view panel">
        <button class="back-button" type="button" on:click={goHome}>← Back to home</button>
        <h1>Page not found</h1>
      </section>
    {/if}
  </main>
{/key}
