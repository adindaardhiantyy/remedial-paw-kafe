<script lang="ts">
  import { onMount } from "svelte";
  import {
    listMenu,
    createMenu,
    updateMenu,
    deleteMenu,
    ApiError,
    type Menu,
    type KategoriMenu,
  } from "#lib/api.ts";

  let daftarMenu = $state<Menu[]>([]);
  let memuat = $state(true);
  let mengirim = $state(false);
  let pesan = $state("");
  let galatField = $state<{ field: string; message: string }[]>([]);

  let editId = $state<number | null>(null);
  let nama = $state("");
  let kategori = $state<KategoriMenu>("Kopi");
  let harga = $state(15000);
  let stok = $state(10);

  async function muat() {
    memuat = true;
    try {
      daftarMenu = await listMenu();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal memuat daftar menu.";
    } finally {
      memuat = false;
    }
  }

  onMount(muat);

  function resetForm() {
    editId = null;
    nama = "";
    kategori = "Kopi";
    harga = 15000;
    stok = 10;
    galatField = [];
  }

  function mulaiEdit(item: Menu) {
    editId = item.id;
    nama = item.nama;
    kategori = item.kategori;
    harga = item.harga;
    stok = item.stok;
    pesan = "";
    galatField = [];
  }

  async function simpan(event: SubmitEvent) {
    event.preventDefault();
    mengirim = true;
    pesan = "";
    galatField = [];

    const payload = {
      nama,
      kategori,
      harga: Number(harga),
      stok: Number(stok),
    };

    try {
      if (editId !== null) {
        await updateMenu(editId, payload);
        pesan = "Menu berhasil diperbarui.";
      } else {
        await createMenu(payload);
        pesan = "Menu baru berhasil ditambahkan.";
      }
      resetForm();
      await muat();
    } catch (e) {
      if (e instanceof ApiError) {
        pesan = e.message;
        galatField = e.errors;
      } else {
        pesan = "Terjadi kesalahan tak terduga.";
      }
    } finally {
      mengirim = false;
    }
  }

  async function hapus(id: number) {
    if (!confirm("Yakin ingin menghapus menu ini?")) return;
    pesan = "";
    try {
      await deleteMenu(id);
      if (editId === id) resetForm();
      pesan = "Menu berhasil dihapus.";
      await muat();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal menghapus menu.";
    }
  }
</script>

<div class="admin-grid">
  <section class="panel form-panel rim" class:mode-edit={editId !== null}>
    <div class="isi">
      <h2>{editId !== null ? `Edit Menu #${editId}` : "Tambah Menu"}</h2>

      <form onsubmit={simpan} novalidate class="form-menu">
        <label>
          Nama Menu
          <input type="text" bind:value={nama} placeholder="Contoh: Es Kopi Susu" />
        </label>

        <label>
          Kategori
          <select bind:value={kategori}>
            <option value="Kopi">Kopi</option>
            <option value="Non-Kopi">Non-Kopi</option>
            <option value="Makanan">Makanan</option>
          </select>
        </label>

        <div class="row-2">
          <label>
            Harga (Rp)
            <input type="number" bind:value={harga} />
          </label>
          <label>
            Stok
            <input type="number" bind:value={stok} />
          </label>
        </div>

        <div class="aksi-form">
          <button type="submit" class="btn-primary" disabled={mengirim}>
            {#if mengirim}
              Menyimpan...
            {:else if editId !== null}
              Simpan Perubahan
            {:else}
              Tambah Menu
            {/if}
          </button>
          {#if editId !== null}
            <button type="button" class="btn-ghost" onclick={resetForm}>Batal</button>
          {/if}
        </div>
      </form>

      {#if pesan}
        <p class="pesan" class:is-error={galatField.length > 0}>{pesan}</p>
      {/if}

      {#if galatField.length > 0}
        <ul class="galat">
          {#each galatField as g (g.field + g.message)}
            <li><strong>{g.field}</strong>: {g.message}</li>
          {/each}
        </ul>
      {/if}
    </div>
  </section>

  <section class="panel table-panel rim">
    <div class="isi">
      <div class="panel-head">
        <h2>Daftar Menu</h2>
        <span class="count">{daftarMenu.length} item</span>
      </div>

      {#if memuat}
        <p class="muted">Memuat data menu...</p>
      {:else if daftarMenu.length === 0}
        <p class="muted">Belum ada menu di database.</p>
      {:else}
        <div class="table-wrap">
          <table class="tabel-menu">
            <thead>
              <tr>
                <th>Menu</th>
                <th>Harga</th>
                <th>Stok</th>
                <th class="right">Aksi</th>
              </tr>
            </thead>
            <tbody>
              {#each daftarMenu as item (item.id)}
                <tr class:editing={editId === item.id}>
                  <td>
                    <div class="item-name">{item.nama}</div>
                    <div class="item-cat">{item.kategori}</div>
                  </td>
                  <td class="nowrap">Rp {item.harga.toLocaleString("id-ID")}</td>
                  <td>
                    <span class="stok-tag" class:habis={item.stok === 0}>
                      {item.stok}
                    </span>
                  </td>
                  <td class="aksi-kolom">
                    <button class="btn-sm" onclick={() => mulaiEdit(item)}>Edit</button>
                    <button class="btn-sm danger" onclick={() => hapus(item.id)}>Hapus</button>
                  </td>
                </tr>
              {/each}
            </tbody>
          </table>
        </div>
      {/if}
    </div>
  </section>
</div>

<style>
  .admin-grid {
    display: grid;
    grid-template-columns: 360px 1fr;
    align-items: start;
    gap: 1.25rem;
  }

  .isi {
    padding: 1.2rem 1.4rem 1.5rem;
  }

  h2 {
    color: var(--blirik);
    font-stretch: 122%;
  }

  .form-panel {
    position: sticky;
    top: 92px;
  }

  /* Saat mode edit, pinggiran enamel berganti kunyit sebagai penanda */
  .form-panel.mode-edit::before {
    background:
      linear-gradient(var(--kunyit), var(--kunyit)) top / 100% 6px no-repeat,
      linear-gradient(var(--kunyit), var(--kunyit)) bottom / 100% 2px no-repeat;
  }

  .form-menu {
    display: grid;
    gap: 0.95rem;
    margin-top: 1.1rem;
  }

  .row-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.75rem;
  }

  .aksi-form {
    display: flex;
    gap: 0.6rem;
    margin-top: 0.3rem;
  }

  .aksi-form .btn-primary {
    flex: 1;
  }

  .pesan {
    margin: 1rem 0 0;
    padding: 0.7rem 0.9rem;
    border-left: 4px solid var(--blirik-2);
    border-radius: 6px;
    background: var(--daun);
    color: var(--blirik);
    font-weight: 600;
  }

  .pesan.is-error {
    border-left-color: var(--saga);
    background: var(--saga-muda);
    color: var(--saga);
  }

  .galat {
    margin: 0.6rem 0 0;
    padding: 0.75rem 0.9rem 0.75rem 2rem;
    border: 2px dashed #e2b4b0;
    border-radius: 8px;
    color: var(--saga);
    font-size: 0.92rem;
  }

  .galat li + li {
    margin-top: 0.25rem;
  }

  .panel-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 0.9rem;
  }

  .count {
    padding: 0.2rem 0.75rem;
    border-radius: 999px;
    background: var(--daun);
    color: var(--blirik);
    font-size: 0.85rem;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
  }

  .muted {
    margin: 0;
    padding: 2rem 0;
    color: var(--kopi-2);
  }

  .table-wrap {
    overflow-x: auto;
  }

  .tabel-menu {
    width: 100%;
    border-collapse: collapse;
    font-variant-numeric: tabular-nums;
  }

  th {
    padding: 0.55rem 0.6rem;
    border-bottom: 2px solid var(--blirik);
    text-align: left;
    font-size: 0.85rem;
    font-weight: 700;
    color: var(--kopi-2);
  }

  td {
    padding: 0.7rem 0.6rem;
    border-bottom: 1px solid var(--garis);
    vertical-align: middle;
  }

  tr.editing td {
    background: #fbf4e2;
  }

  .item-name {
    font-weight: 700;
  }

  .item-cat {
    font-size: 0.82rem;
    color: var(--kopi-2);
  }

  .nowrap {
    white-space: nowrap;
  }

  .stok-tag {
    display: inline-block;
    min-width: 2.4rem;
    padding: 0.15rem 0.55rem;
    border-radius: 999px;
    background: var(--daun);
    color: var(--blirik);
    text-align: center;
    font-weight: 700;
  }

  .stok-tag.habis {
    background: var(--saga-muda);
    color: var(--saga);
  }

  .right,
  .aksi-kolom {
    text-align: right;
  }

  .aksi-kolom {
    white-space: nowrap;
  }

  .btn-sm {
    min-height: 34px;
    padding: 0 0.85rem;
    border: 2px solid var(--garis);
    border-radius: 999px;
    background: #fff;
    color: var(--kopi);
    font: inherit;
    font-size: 0.85rem;
    font-weight: 700;
    cursor: pointer;
  }

  .btn-sm:hover {
    border-color: var(--blirik);
    color: var(--blirik);
  }

  .btn-sm.danger {
    margin-left: 0.3rem;
    color: var(--saga);
  }

  .btn-sm.danger:hover {
    border-color: var(--saga);
    background: var(--saga-muda);
  }

  @media (max-width: 900px) {
    .admin-grid {
      grid-template-columns: 1fr;
    }

    .form-panel {
      position: static;
    }
  }
</style>
