<script lang="ts">
  import { goto } from "$app/navigation";
  import { simpanSesi } from "#lib/auth.svelte.ts";

  const API_URL = import.meta.env.VITE_API_URL || "http://localhost:4000/api";

  let email = $state("");
  let password = $state("");
  let pesan = $state("");
  let mengirim = $state(false);

  async function kirim(event: SubmitEvent) {
    event.preventDefault();
    pesan = "";
    mengirim = true;

    try {
      const respons = await fetch(`${API_URL}/auth/login`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });
      const isi = await respons.json();

      if (!respons.ok || !isi.success) {
        pesan = isi.message ?? "Login gagal.";
        return;
      }

      simpanSesi(isi.data.token, { email });
      goto("/admin/menu");
    } catch {
      pesan = "Tidak dapat terhubung ke server API.";
    } finally {
      mengirim = false;
    }
  }
</script>

<div class="auth-wrap">
  <div class="auth-card rim">
    <div class="isi">
      <div class="auth-head">
        <h1>Masuk Admin</h1>
        <p>Gunakan akun kasir atau pengelola untuk mengatur menu & stok.</p>
      </div>

      <form onsubmit={kirim} class="form-login">
        <label>
          Email
          <input type="email" bind:value={email} placeholder="admin@kafe.com" required />
        </label>
        <label>
          Password
          <input type="password" bind:value={password} placeholder="••••••••" required />
        </label>
        <button type="submit" class="btn-submit" disabled={mengirim}>
          {mengirim ? "Memproses..." : "Masuk ke Dashboard"}
        </button>
      </form>

      {#if pesan}
        <p class="galat">{pesan}</p>
      {/if}
    </div>
  </div>
</div>

<style>
  .auth-wrap {
    display: grid;
    place-items: center;
    min-height: calc(100vh - 260px);
  }

  .auth-card {
    width: min(420px, 100%);
  }

  .isi {
    padding: 1.6rem 1.8rem 1.9rem;
  }

  .auth-head h1 {
    font-size: 1.9rem;
    font-stretch: 125%;
    color: var(--blirik);
  }

  .auth-head p {
    margin: 0.5rem 0 1.5rem;
    color: var(--kopi-2);
  }

  .form-login {
    display: grid;
    gap: 1rem;
  }

  .btn-submit {
    width: 100%;
    margin-top: 0.4rem;
  }

  .galat {
    margin: 1rem 0 0;
    padding: 0.7rem 0.9rem;
    border-left: 4px solid var(--saga);
    border-radius: 6px;
    background: var(--saga-muda);
    color: var(--saga);
    font-weight: 600;
  }
</style>
