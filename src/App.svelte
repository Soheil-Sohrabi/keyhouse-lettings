<script>
  const HOMES = [
    { id: 1, title: 'Four-bed townhouse with roof terrace', area: 'Earlsdon', type: 'House', beds: 4, baths: 3, sqft: 1820, rent: 2400, img: 'living', avail: 'Available now', feats: ['Roof terrace', 'Two parking spaces', 'Underfloor heating'] },
    { id: 2, title: 'Three-bed home with oak staircase', area: 'Kenilworth', type: 'House', beds: 3, baths: 2, sqft: 1350, rent: 1950, img: 'stairs', avail: 'From 15 January', feats: ['South-facing garden', 'Home office', 'EV charger'] },
    { id: 3, title: 'Two-bed apartment by the park', area: 'Leamington Spa', type: 'Apartment', beds: 2, baths: 2, sqft: 880, rent: 1450, img: 'lounge', avail: 'Available now', feats: ['Concierge', 'Balcony', 'Bike store'] },
    { id: 4, title: 'Barn conversion with stone wall', area: 'Warwick', type: 'House', beds: 4, baths: 3, sqft: 2100, rent: 2750, img: 'stone', avail: 'From 1 February', feats: ['Vaulted ceilings', 'Half-acre garden', 'Double garage'] },
    { id: 5, title: 'Open-plan five-bed family house', area: 'Kenilworth', type: 'House', beds: 5, baths: 4, sqft: 2600, rent: 3200, img: 'openplan', avail: 'Available now', feats: ['Bi-fold doors', 'Cinema room', 'Garden studio'] },
    { id: 6, title: 'One-bed apartment in the old town', area: 'Leamington Spa', type: 'Apartment', beds: 1, baths: 1, sqft: 540, rent: 995, img: 'classic', avail: 'From 8 January', feats: ['Furnished', 'Lift', 'Bills option'] },
    { id: 7, title: 'Modern three-bed with wood cladding', area: 'Earlsdon', type: 'House', beds: 3, baths: 2, sqft: 1420, rent: 1875, img: 'house1', cut: true, avail: 'Available now', feats: ['New build', 'Solar panels', 'Driveway'] },
    { id: 8, title: 'Corner-plot four-bed with terraces', area: 'Warwick', type: 'House', beds: 4, baths: 3, sqft: 1950, rent: 2550, img: 'house2', cut: true, avail: 'From 22 January', feats: ['Two terraces', 'Landscaped garden', 'Smart heating'] },
  ]
  const AREAS = ['Any area', 'Earlsdon', 'Kenilworth', 'Leamington Spa', 'Warwick']
  const KEY = 'keyhouse-saved'

  let area = $state('Any area'), type = $state('Any'), beds = $state(0), max = $state(3500), sort = $state('new')
  let saved = $state(JSON.parse(localStorage.getItem(KEY) || '[]'))
  let onlySaved = $state(false)
  let open = $state(null)
  let sent = $state(false)
  let menu = $state(false)
  let form = $state({ name: '', email: '', day: '', err: '' })

  const list = $derived.by(() => {
    let l = HOMES.filter(h => (area === 'Any area' || h.area === area) && (type === 'Any' || h.type === type) && h.beds >= beds && h.rent <= max && (!onlySaved || saved.includes(h.id)))
    if (sort === 'low') l = [...l].sort((a, b) => a.rent - b.rent)
    if (sort === 'high') l = [...l].sort((a, b) => b.rent - a.rent)
    return l
  })
  const gbp = n => '£' + n.toLocaleString('en-GB')
  function toggle(id) {
    saved = saved.includes(id) ? saved.filter(x => x !== id) : [...saved, id]
    localStorage.setItem(KEY, JSON.stringify(saved))
  }
  function reset() { area = 'Any area'; type = 'Any'; beds = 0; max = 3500; onlySaved = false }
  function show(h) { open = h; sent = false; form = { name: '', email: '', day: '', err: '' }; document.body.style.overflow = 'hidden' }
  function close() { open = null; document.body.style.overflow = '' }
  function book(e) {
    e.preventDefault()
    if (form.name.trim().length < 2) return (form.err = 'Add your name.')
    if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(form.email)) return (form.err = 'Check the email address.')
    if (!form.day) return (form.err = 'Pick a viewing day.')
    sent = true
  }
  const days = Array.from({ length: 8 }, (_, i) => { const d = new Date(); d.setDate(d.getDate() + i + 1); return d }).filter(d => d.getDay() !== 0)

  // affordability: UK referencing usually asks for annual income of 30x the monthly rent
  let rent = $state(1800), people = $state(1)
  const need = $derived(rent * 30)
  const each = $derived(Math.round(need / people))
  const deposit = $derived(Math.floor((rent * 12) / 52 * 5)) // 5 weeks' rent cap (Tenant Fees Act)
</script>

<svelte:window onkeydown={e => e.key === 'Escape' && open && close()} />

<a href="#main" class="skip">Skip to content</a>
<header class="nav">
  <a href="#top" class="logo" aria-label="Keyhouse home">
    <svg viewBox="0 0 24 24" width="26" height="26" aria-hidden="true"><path d="M3 11 12 4l9 7v9H3z" fill="#16233a"/><circle cx="12" cy="13" r="2.3" fill="#e8edf5"/><path d="M12 15v3" stroke="#e8edf5" stroke-width="2"/></svg>
    Keyhouse
  </a>
  <nav class:open={menu} onclick={() => (menu = false)}>
    <a href="#homes">Homes to rent</a><a href="#afford">Affordability</a><a href="#how">How it works</a><a href="#homes" onclick={() => (onlySaved = true)}>Saved ({saved.length})</a>
  </nav>
  <button class="burger" aria-label="Menu" aria-expanded={menu} onclick={() => (menu = !menu)}><i></i><i></i></button>
</header>

<main id="main">
  <section class="hero" id="top">
    <div class="wrap hero-grid">
      <div class="hero-txt">
        <h1>Homes to rent in Coventry and Warwickshire</h1>
        <p>Houses and apartments from £995 to £3,200 a month, each one visited, measured and photographed by us before it goes live.</p>
        <form class="search" onsubmit={e => { e.preventDefault(); document.getElementById('homes').scrollIntoView({ behavior: 'smooth' }) }}>
          <label><span>Area</span><select bind:value={area}>{#each AREAS as a}<option>{a}</option>{/each}</select></label>
          <label><span>Bedrooms</span><select bind:value={beds}><option value={0}>Any</option>{#each [1, 2, 3, 4, 5] as b}<option value={b}>{b}+</option>{/each}</select></label>
          <button class="btn">Search homes</button>
        </form>
        <div class="rates"><span>★★★★★</span> 4.9 from 610 tenants and landlords</div>
      </div>
      <div class="hero-pic"><img src="/img/house2.webp" alt="Modern white house with terraces and glass walls" width="488" height="422" fetchpriority="high" /></div>
    </div>
    <div class="wrap stats">
      <div><b>340+</b><span>homes let this year</span></div>
      <div><b>12 days</b><span>average time to let</span></div>
      <div><b>£0</b><span>tenant fees</span></div>
      <div><b>96%</b><span>deposits returned in full</span></div>
    </div>
  </section>

  <section id="homes" class="homes wrap">
    <div class="head">
      <h2>Homes available now</h2>
      <p>{list.length} of {HOMES.length} homes</p>
    </div>
    <div class="filters">
      <div class="seg" role="group" aria-label="Property type">
        {#each ['Any', 'House', 'Apartment'] as t}<button aria-pressed={type === t} onclick={() => (type = t)}>{t === 'Any' ? 'All types' : t + 's'}</button>{/each}
      </div>
      <label class="range"><span>Up to <b>{gbp(max)}</b> pcm</span><input type="range" min="900" max="3500" step="50" bind:value={max} /></label>
      <label class="chk"><input type="checkbox" bind:checked={onlySaved} />Saved only</label>
      <select bind:value={sort} aria-label="Sort"><option value="new">Newest</option><option value="low">Price: low to high</option><option value="high">Price: high to low</option></select>
    </div>
    {#if list.length}
      <div class="grid">
        {#each list as h (h.id)}
          <article class="card">
            <button class="pic" class:cut={h.cut} onclick={() => show(h)} aria-label={'View ' + h.title}>
              <img src={`/img/${h.img}.webp`} alt="" loading="lazy" />
              <span class="tag">{h.avail}</span>
            </button>
            <button class="heart" class:on={saved.includes(h.id)} aria-pressed={saved.includes(h.id)} aria-label="Save home" onclick={() => toggle(h.id)}>
              <svg viewBox="0 0 24 24"><path d="M12 20s-7-4.4-7-10a4 4 0 0 1 7-2.6A4 4 0 0 1 19 10c0 5.6-7 10-7 10z"/></svg>
            </button>
            <div class="body">
              <p class="price">{gbp(h.rent)} <small>pcm</small></p>
              <h3><button onclick={() => show(h)}>{h.title}</button></h3>
              <p class="area">{h.area}</p>
              <ul class="facts"><li>{h.beds} bed</li><li>{h.baths} bath</li><li>{h.sqft.toLocaleString('en-GB')} sq ft</li></ul>
            </div>
          </article>
        {/each}
      </div>
    {:else}
      <div class="empty"><p>No homes match those filters.</p><button class="btn ghost" onclick={reset}>Clear filters</button></div>
    {/if}
  </section>

  <section id="how" class="how">
    <div class="wrap how-grid">
      <img src="/img/house1.webp" alt="Three-storey house with wood cladding" width="484" height="428" loading="lazy" />
      <div>
        <h2>From first viewing to keys in two weeks</h2>
        <ol>
          <li><b>Book a viewing online.</b> Pick a slot on any listing; a local agent meets you there.</li>
          <li><b>Apply in ten minutes.</b> Upload ID and payslips from your phone. Referencing takes two to three working days.</li>
          <li><b>Sign and move in.</b> Contract signed online, deposit protected with the DPS within 30 days.</li>
        </ol>
        <a href="#homes" class="btn">See homes</a>
      </div>
    </div>
  </section>

  <section id="afford" class="afford wrap">
    <div>
      <h2>What income do you need?</h2>
      <p>Most UK referencing asks for a yearly household income of 30 times the monthly rent. Move the slider to see where you stand.</p>
      <label class="range big"><span>Monthly rent <b>{gbp(rent)}</b></span><input type="range" min="700" max="3500" step="25" bind:value={rent} /></label>
      <label class="range big"><span>People on the tenancy <b>{people}</b></span><input type="range" min="1" max="4" step="1" bind:value={people} /></label>
    </div>
    <div class="calc" aria-live="polite">
      <div><span>Household income needed</span><b>{gbp(need)}</b><small>a year</small></div>
      <div><span>Each person, split evenly</span><b>{gbp(each)}</b><small>a year</small></div>
      <div><span>Maximum deposit (5 weeks)</span><b>{gbp(deposit)}</b><small>held by the DPS</small></div>
      <button class="btn light" onclick={() => { max = Math.max(900, Math.ceil(rent / 50) * 50); document.getElementById('homes').scrollIntoView({ behavior: 'smooth' }) }}>Show homes up to {gbp(rent)}</button>
    </div>
  </section>

  <section class="band">
    <div class="wrap band-grid">
      <img src="/img/stone.webp" alt="Living room with a stone wall and glass staircase" loading="lazy" />
      <img src="/img/lounge.webp" alt="Lounge and dining area with pendant lights" loading="lazy" />
      <div>
        <h2>Letting a home?</h2>
        <p>We let 9 in 10 homes within three weeks. Full management is 10% of the rent, with no set-up fee.</p>
        <a class="btn" href="mailto:landlords@keyhouse.example">Get a rental valuation</a>
      </div>
    </div>
  </section>
</main>

<footer class="foot">
  <div class="wrap">
    <p><b>Keyhouse Lettings</b> · Earlsdon, Coventry · hello@keyhouse.example · Prices are examples for this concept site.</p>
    <p class="cred">Design and photos: <a href="https://www.figma.com/community/file/1488515836109423183" target="_blank" rel="noopener">Real Estate Website Template by Alex</a> (Figma Community, CC BY 4.0). Built by <a href="https://soheilsohrabi.com">Soheil Sohrabi</a>.</p>
  </div>
</footer>

{#if open}
  <div class="modal" role="dialog" aria-modal="true" aria-label={open.title} onclick={e => e.target === e.currentTarget && close()}>
    <div class="sheet">
      <button class="x" onclick={close} aria-label="Close">×</button>
      <div class="m-pic" class:cut={open.cut}><img src={`/img/${open.img}.webp`} alt={open.title} /></div>
      <div class="m-body">
        <p class="price">{gbp(open.rent)} <small>pcm · {open.avail}</small></p>
        <h3>{open.title}</h3>
        <p class="area">{open.area} · {open.type}</p>
        <ul class="facts"><li>{open.beds} bed</li><li>{open.baths} bath</li><li>{open.sqft.toLocaleString('en-GB')} sq ft</li></ul>
        <ul class="feats">{#each open.feats as f}<li>{f}</li>{/each}</ul>
        {#if sent}
          <div class="ok" role="status"><b>Viewing requested.</b> We'll confirm the time for {form.day} by email within two hours.</div>
        {:else}
          <form onsubmit={book} novalidate>
            <h4>Book a viewing</h4>
            <div class="vdays">{#each days as d}<button type="button" class:on={form.day === d.toLocaleDateString('en-GB', { weekday: 'short', day: 'numeric', month: 'short' })} onclick={() => (form.day = d.toLocaleDateString('en-GB', { weekday: 'short', day: 'numeric', month: 'short' }))}>{d.toLocaleDateString('en-GB', { weekday: 'short' })}<b>{d.getDate()}</b></button>{/each}</div>
            <input placeholder="Full name" bind:value={form.name} autocomplete="name" />
            <input placeholder="Email" type="email" bind:value={form.email} autocomplete="email" />
            {#if form.err}<p class="err" role="alert">{form.err}</p>{/if}
            <button class="btn full">Request viewing</button>
          </form>
        {/if}
        <button class="save" onclick={() => toggle(open.id)}>{saved.includes(open.id) ? '♥ Saved' : '♡ Save this home'}</button>
      </div>
    </div>
  </div>
{/if}
