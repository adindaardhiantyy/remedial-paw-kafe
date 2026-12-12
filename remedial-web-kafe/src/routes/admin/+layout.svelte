<script lang="ts">
  import type { Snippet } from "svelte";
  import { goto } from "$app/navigation";
  import { sesi, logout } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();

  $effect(() => {
    if (!sesi.token) {
      goto("/login");
    }
  });
</script>

{#if sesi.token}
  <div class="admin-bar">
    <div class="admin-info">
      <span class="admin-title">Dashboard Admin</span>
      <span class="user-pill">{sesi.user?.email ?? "Admin"}</span>
    </div>
    <button class="btn-logout" onclick={logout}>Keluar</button>
  </div>

  {@render children()}
{:else}
  <p class="redirect-msg">Mengalihkan ke halaman login...</p>
{/if}

<style>
  .admin-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-bottom: 1.5rem;
    padding: 0.85rem 1rem 0.85rem 1.25rem;
    background: var(--daun);
    border: 2px solid var(--blirik);
    border-radius: var(--r-enamel);
  }

  .admin-info {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.75rem;
  }

  .admin-title {
    font-size: 1.15rem;
    font-weight: 800;
    font-stretch: 122%;
    color: var(--blirik);
  }

  .user-pill {
    padding: 0.2rem 0.75rem;
    border-radius: 999px;
    background: var(--blirik);
    color: var(--enamel);
    font-size: 0.85rem;
    font-weight: 600;
  }

  .btn-logout {
    min-height: 40px;
    padding: 0 1.1rem;
    border: 2px solid var(--saga);
    border-radius: 999px;
    background: #fff;
    color: var(--saga);
    font: inherit;
    font-weight: 700;
    cursor: pointer;
  }

  .btn-logout:hover {
    background: var(--saga-muda);
  }

  .redirect-msg {
    padding: 3rem 0;
    text-align: center;
    font-weight: 600;
    color: var(--kopi-2);
  }
</style>
