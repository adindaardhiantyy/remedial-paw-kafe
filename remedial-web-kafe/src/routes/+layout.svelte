<script lang="ts">
  import "../app.css";
  import type { Snippet } from "svelte";
  import { page } from "$app/state";
  import favicon from "#lib/assets/favicon.svg";
  import { sesi } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();

  function aktif(href: string): boolean {
    const path = page.url.pathname;
    return href === "/" ? path === "/" : path.startsWith(href);
  }
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot" aria-hidden="true">
        <svg viewBox="0 0 64 64" width="30" height="30">
          <path d="M48 26h4a8 8 0 0 1 0 16h-4" fill="none" stroke="currentColor" stroke-width="5" />
          <path d="M12 18h36v27a9 9 0 0 1-9 9H21a9 9 0 0 1-9-9z" fill="#fff" stroke="currentColor" stroke-width="4" />
          <rect x="8" y="12" width="44" height="7" rx="3.5" fill="currentColor" />
        </svg>
      </span>
      Kafe Kampus
    </a>

    <nav class="nav-links">
      <a href="/" aria-current={aktif("/") ? "page" : undefined}>Beranda</a>
      <a href="/menu" aria-current={aktif("/menu") ? "page" : undefined}>Katalog Menu</a>
      <a href="/admin/menu" aria-current={aktif("/admin") ? "page" : undefined}>Admin</a>
      {#if !sesi.token}
        <a href="/login" class="nav-cta">Masuk</a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<footer class="kaki">
  <div class="kaki-inner">
    <span>Remedial Praktikum Pengembangan Aplikasi Web 2026</span>
    <span>Adinda Dewi Ardhianti (1462400169)</span>
  </div>
</footer>

<style>
  .navbar {
    position: sticky;
    top: 0;
    z-index: 10;
    background: var(--blirik);
    color: var(--enamel);
    /* garis enamel tipis di bawah pita hijau, seperti bibir gelas blirik */
    box-shadow:
      0 3px 0 var(--enamel),
      0 5px 0 var(--blirik);
  }

  .nav-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    width: min(1120px, 100% - 2.5rem);
    min-height: 68px;
    margin-inline: auto;
  }

  .brand {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    font-size: 1.2rem;
    font-weight: 800;
    font-stretch: 125%;
    text-decoration: none;
    color: var(--enamel);
  }

  .dot {
    display: inline-grid;
    place-items: center;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    background: var(--enamel);
    color: var(--blirik);
  }

  .nav-links {
    display: flex;
    align-items: center;
    gap: 0.25rem;
    flex-wrap: wrap;
  }

  .nav-links a {
    padding: 0.45rem 0.85rem;
    border-radius: 999px;
    font-weight: 600;
    text-decoration: none;
    color: #d6e6db;
  }

  .nav-links a:hover {
    color: var(--enamel);
    background: rgb(255 255 255 / 0.1);
  }

  .nav-links a[aria-current="page"] {
    color: var(--enamel);
    text-decoration: underline;
    text-decoration-thickness: 2px;
    text-underline-offset: 6px;
  }

  .nav-links .nav-cta {
    margin-left: 0.4rem;
    background: var(--enamel);
    color: var(--blirik);
    font-weight: 700;
  }

  .nav-links .nav-cta:hover {
    background: var(--daun);
    color: var(--blirik);
  }

  .kaki {
    border-top: 2px solid var(--garis);
    color: var(--kopi-2);
    font-size: 0.85rem;
  }

  .kaki-inner {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 0.5rem;
    width: min(1120px, 100% - 2.5rem);
    margin-inline: auto;
    padding-block: 1.2rem;
  }

  @media (max-width: 640px) {
    .nav-inner {
      flex-direction: column;
      align-items: flex-start;
      padding-block: 0.75rem;
    }
  }
</style>
