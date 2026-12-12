<script lang="ts">
  import MenuCard from "#lib/MenuCard.svelte";

  let { data } = $props();

  let kataKunci = $state("");
  let kategoriDipilih = $state("Semua");

  const menuTersaring = $derived(
    data.menu.filter((item) => {
      const cocokNama = item.nama
        .toLowerCase()
        .includes(kataKunci.trim().toLowerCase());
      const cocokKategori =
        kategoriDipilih === "Semua" || item.kategori === kategoriDipilih;
      return cocokNama && cocokKategori;
    })
  );
</script>

<div class="page-head">
  <div>
    <h1>Katalog Menu</h1>
    <p class="subtitle">Pilihan sajian kafe yang diperbarui langsung dari dapur.</p>
  </div>
  <span class="status-pill" class:online={data.dariApi} class:offline={!data.dariApi}>
    {data.dariApi ? "Terhubung ke API" : "Mode Offline (Data Cadangan)"}
  </span>
</div>

<div class="filter-bar">
  <label class="cari">
    <span class="sr-only">Cari nama menu</span>
    <input
      type="text"
      bind:value={kataKunci}
      placeholder="Cari nama menu..."
    />
  </label>
  <label class="pilih">
    <span class="sr-only">Kategori</span>
    <select bind:value={kategoriDipilih}>
      <option value="Semua">Semua Kategori</option>
      <option value="Kopi">Kopi</option>
      <option value="Non-Kopi">Non-Kopi</option>
      <option value="Makanan">Makanan</option>
    </select>
  </label>
</div>

<p class="meta">Menampilkan <strong>{menuTersaring.length}</strong> menu</p>

{#if menuTersaring.length === 0}
  <div class="empty-state">
    <p>Tidak ada menu yang cocok dengan pencarianmu.</p>
  </div>
{:else}
  <div class="grid-menu">
    {#each menuTersaring as menu (menu.id)}
      <MenuCard {menu} />
    {/each}
  </div>
{/if}

<style>
  .page-head {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 1rem;
    padding-bottom: 1.4rem;
    border-bottom: 3px solid var(--blirik);
  }

  h1 {
    color: var(--blirik);
    font-stretch: 125%;
  }

  .subtitle {
    margin: 0.4rem 0 0;
    color: var(--kopi-2);
  }

  .status-pill {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.4rem 0.95rem;
    border-radius: 999px;
    font-size: 0.88rem;
    font-weight: 700;
    border: 2px solid currentColor;
  }

  .status-pill::before {
    content: "";
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background: currentColor;
  }

  .status-pill.online {
    color: var(--blirik);
    background: var(--daun);
  }

  .status-pill.offline {
    color: #8a5a00;
    background: #fbf0d6;
  }

  .filter-bar {
    display: grid;
    grid-template-columns: 1fr 240px;
    gap: 0.75rem;
    margin-top: 1.6rem;
  }

  .meta {
    margin: 1rem 0 1.2rem;
    color: var(--kopi-2);
    font-size: 0.95rem;
  }

  .meta strong {
    color: var(--kopi);
    font-variant-numeric: tabular-nums;
  }

  .grid-menu {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.1rem;
  }

  .empty-state {
    padding: 3rem 1.5rem;
    border: 2px dashed var(--garis);
    border-radius: var(--r-enamel);
    text-align: center;
    color: var(--kopi-2);
  }

  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }

  @media (max-width: 640px) {
    .filter-bar {
      grid-template-columns: 1fr;
    }
  }
</style>
