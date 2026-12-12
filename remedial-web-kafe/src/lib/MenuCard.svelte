<script lang="ts">
  import type { Menu } from "#lib/api.ts";

  let { menu }: { menu: Menu } = $props();

  const tersedia = $derived(menu.stok > 0);
</script>

<article class="kartu-menu" class:tersedia class:habis={!tersedia} data-kategori={menu.kategori}>
  <div class="atas">
    <span class="kategori">{menu.kategori}</span>
    <span class="badge">
      <span class="indikator"></span>
      {tersedia ? `Stok ${menu.stok}` : "Habis"}
    </span>
  </div>

  <h3>{menu.nama}</h3>

  <div class="bawah">
    <p class="harga">Rp {menu.harga.toLocaleString("id-ID")}</p>
    <span class="ket">{tersedia ? "Tersedia" : "Kosong"}</span>
  </div>
</article>

<style>
  .kartu-menu {
    --rim: var(--blirik);
    display: flex;
    flex-direction: column;
    gap: 0.9rem;
    min-height: 196px;
    padding: 0 1.25rem 1.2rem;
    background: #fff;
    border: 2px solid var(--garis);
    border-top: 0;
    border-radius: var(--r-enamel);
    overflow: hidden;
  }

  /* Pinggiran enamel: pita tebal + garis tipis, warnanya ikut status stok */
  .kartu-menu::before {
    content: "";
    display: block;
    height: 11px;
    margin: 0 -1.25rem 0.35rem;
    background:
      linear-gradient(var(--rim), var(--rim)) top / 100% 7px no-repeat,
      linear-gradient(var(--rim), var(--rim)) bottom / 100% 2px no-repeat;
  }

  .kartu-menu.habis {
    --rim: var(--saga);
    background: #fcfbfa;
  }

  .atas {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
  }

  .kategori {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--kopi-2);
  }

  .kategori::before {
    content: "";
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: var(--kopi);
  }

  [data-kategori="Non-Kopi"] .kategori::before {
    background: var(--blirik-2);
  }

  [data-kategori="Makanan"] .kategori::before {
    background: var(--kunyit);
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.2rem 0.7rem;
    border-radius: 999px;
    font-size: 0.8rem;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
  }

  .indikator {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: currentColor;
  }

  .tersedia .badge {
    background: var(--daun);
    color: var(--blirik);
  }

  .habis .badge {
    background: var(--saga-muda);
    color: var(--saga);
  }

  h3 {
    font-size: 1.3rem;
    font-stretch: 112%;
  }

  .habis h3,
  .habis .harga {
    color: var(--kopi-2);
  }

  .bawah {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 0.75rem;
    margin-top: auto;
    padding-top: 0.8rem;
    border-top: 2px dashed var(--garis);
  }

  .harga {
    margin: 0;
    font-size: 1.45rem;
    font-weight: 800;
    font-stretch: 120%;
    font-variant-numeric: tabular-nums;
    letter-spacing: -0.01em;
  }

  .ket {
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--blirik-2);
  }

  /* Menu habis: keterangan "Kosong" tampil seperti cap stempel kasir */
  .habis .ket {
    padding: 0.15rem 0.6rem;
    border: 2px solid var(--saga);
    border-radius: 6px;
    color: var(--saga);
    font-weight: 800;
    font-stretch: 120%;
    transform: rotate(-7deg);
  }
</style>
