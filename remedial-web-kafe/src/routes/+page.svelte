<section class="hero">
  <div class="hero-teks">
    <span class="eyebrow">Specialty Coffee & Kitchen</span>
    <h1>Sajian Harian & Manajemen Stok Kafe</h1>
    <p class="lead">
      Jelajahi kurasi kopi, minuman non-kopi, dan camilan segar kami secara real-time,
      atau kelola ketersediaan stok langsung melalui panel admin.
    </p>
    <div class="hero-actions">
      <a href="/menu" class="btn-primary">Lihat Katalog Menu</a>
      <a href="/admin/menu" class="btn-secondary">Panel Admin</a>
    </div>
  </div>

  <figure class="hero-gambar" aria-hidden="true">
    <svg viewBox="0 0 360 340" role="img">
      <!-- uap kopi -->
      <g fill="none" stroke="#9fbfab" stroke-width="7" stroke-linecap="round">
        <path class="uap" d="M140 92c-16-18 16-30 0-50" />
        <path class="uap uap-2" d="M180 86c-16-18 16-30 0-50" />
        <path class="uap uap-3" d="M220 92c-16-18 16-30 0-50" />
      </g>
      <!-- lepek -->
      <ellipse cx="180" cy="300" rx="150" ry="26" fill="#1f5a3d" />
      <ellipse cx="180" cy="294" rx="142" ry="21" fill="#f7f8f5" />
      <ellipse cx="180" cy="294" rx="96" ry="12" fill="#e3eee6" />
      <!-- pegangan -->
      <path d="M262 150h18a38 38 0 0 1 0 76h-18" fill="none" stroke="#1f5a3d" stroke-width="18" />
      <path d="M262 150h18a38 38 0 0 1 0 76h-18" fill="none" stroke="#f7f8f5" stroke-width="7" />
      <!-- badan gelas -->
      <path d="M84 116h184v128a48 48 0 0 1-48 48h-88a48 48 0 0 1-48-48z" fill="#ffffff" stroke="#1f5a3d" stroke-width="5" />
      <!-- bibir gelas blirik -->
      <rect x="76" y="104" width="200" height="22" rx="11" fill="#1f5a3d" />
      <rect x="84" y="128" width="184" height="4" fill="#1f5a3d" />
      <!-- bintik enamel -->
      <g fill="#1f5a3d">
        <circle cx="96" cy="140" r="3" /><circle cx="112" cy="137" r="2" /><circle cx="150" cy="139" r="2.5" />
        <circle cx="205" cy="138" r="2" /><circle cx="240" cy="141" r="3" /><circle cx="258" cy="137" r="2" />
      </g>
      <!-- label menu -->
      <g transform="rotate(-6 176 205)">
        <rect x="108" y="176" width="136" height="60" rx="10" fill="#f7f8f5" stroke="#1f5a3d" stroke-width="3" />
        <text x="176" y="203" text-anchor="middle" font-family="Archivo Variable, sans-serif" font-weight="800" font-size="16" fill="#2b1d14" style="font-stretch: 112%">Kopi Tubruk</text>
        <text x="176" y="223" text-anchor="middle" font-family="Archivo Variable, sans-serif" font-weight="600" font-size="13" fill="#2f7a53">Stok 12</text>
      </g>
    </svg>
  </figure>
</section>

<style>
  .hero {
    display: grid;
    grid-template-columns: 1.15fr 0.85fr;
    align-items: center;
    gap: 2.5rem;
    min-height: calc(100vh - 220px);
    padding-block: 1.5rem;
  }

  .eyebrow {
    display: inline-block;
    margin-bottom: 1rem;
    padding: 0.25rem 0.8rem;
    border: 2px solid var(--blirik);
    border-radius: 999px;
    color: var(--blirik);
    font-size: 0.9rem;
    font-weight: 700;
  }

  h1 {
    max-width: 14ch;
    font-size: clamp(2.4rem, 5.4vw, 4.2rem);
    font-stretch: 125%;
    font-weight: 850;
    line-height: 1.02;
    color: var(--blirik);
  }

  .lead {
    max-width: 52ch;
    margin: 1.4rem 0 2rem;
    font-size: 1.12rem;
    color: var(--kopi-2);
  }

  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
  }

  .hero-gambar {
    margin: 0;
  }

  .hero-gambar svg {
    display: block;
    width: 100%;
    max-width: 420px;
    margin-inline: auto;
  }

  .uap {
    animation: naik 3.2s ease-in-out infinite;
  }

  .uap-2 {
    animation-delay: 0.5s;
  }

  .uap-3 {
    animation-delay: 1s;
  }

  @keyframes naik {
    0%,
    100% {
      opacity: 0.35;
      transform: translateY(6px);
    }
    50% {
      opacity: 1;
      transform: translateY(-4px);
    }
  }

  @media (max-width: 820px) {
    .hero {
      grid-template-columns: 1fr;
      min-height: auto;
    }

    .hero-gambar svg {
      max-width: 300px;
    }
  }
</style>
