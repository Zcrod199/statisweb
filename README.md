<!doctype html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#087f5b" />
    <title>BuaHAHA — Pasar Buah Segar</title>
    <style>
      :root {
        color-scheme: light;
        --emerald-950: #064e3b;
        --emerald-900: #065f46;
        --emerald-800: #087f5b;
        --emerald-700: #059669;
        --emerald-600: #10b981;
        --emerald-100: #d1fae5;
        --emerald-50: #ecfdf5;
        --white: #fff;
        --ink: #12392e;
        --muted: #648277;
        --line: #dcebe4;
        --shadow: 0 18px 50px #064e3b18;
      }

      * {
        box-sizing: border-box;
      }
      html {
        scroll-behavior: smooth;
      }
      body {
        margin: 0;
        background: var(--white);
        color: var(--ink);
        font:
          14px/1.5 Inter,
          ui-sans-serif,
          system-ui,
          -apple-system,
          "Segoe UI",
          Arial,
          sans-serif;
      }
      button,
      input,
      select {
        font: inherit;
      }
      button {
        cursor: pointer;
      }
      button:focus-visible,
      input:focus-visible,
      select:focus-visible {
        outline: 3px solid var(--emerald-600);
        outline-offset: 3px;
      }
      .shell {
        width: min(1180px, calc(100% - 40px));
        margin: 0 auto;
      }
      .header {
        position: sticky;
        z-index: 5;
        top: 0;
        background: #ffffffed;
        border-bottom: 1px solid #e8f1eb;
        backdrop-filter: blur(14px);
      }
      .nav {
        min-height: 88px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 18px;
      }
      .brand {
        display: inline-flex;
        align-items: center;
        gap: 9px;
        color: var(--emerald-950);
        text-decoration: none;
        font-size: 23px;
        font-weight: 900;
        letter-spacing: -1px;
      }
      .brand-mark {
        display: grid;
        width: 38px;
        height: 38px;
        place-items: center;
        border-radius: 50%;
        background: var(--emerald-50);
        color: var(--emerald-800);
        font-size: 20px;
      }
      .brand-name span {
        color: var(--emerald-700);
      }
      .nav-links {
        display: flex;
        align-items: center;
        gap: clamp(16px, 3vw, 37px);
      }
      .nav-links a {
        color: #355b4b;
        text-decoration: none;
        font-size: 13px;
        font-weight: 550;
      }
      .nav-links a:hover {
        color: var(--emerald-800);
      }
      .button {
        display: inline-flex;
        min-height: 42px;
        align-items: center;
        justify-content: center;
        gap: 8px;
        border: 1px solid transparent;
        border-radius: 11px;
        padding: 10px 15px;
        background: var(--emerald-100);
        color: var(--emerald-950);
        font-weight: 800;
        transition:
          transform 0.15s,
          background 0.15s;
      }
      .button:hover {
        transform: translateY(-1px);
      }
      .button-primary {
        background: #278b39;
        color: var(--white);
      }
      .button-primary:hover {
        background: var(--emerald-950);
      }
      .button-outline {
        border-color: var(--line);
        background: var(--white);
      }
      .button-small {
        min-height: 38px;
        padding: 8px 12px;
        font-size: 12px;
      }
      .nav-cart {
        display: flex;
        align-items: center;
        gap: 15px;
        border: 0;
        padding: 5px 0 5px 10px;
        background: transparent;
        color: var(--emerald-900);
        font-size: 13px;
        font-weight: 750;
      }
      .nav-cart-total {
        color: var(--emerald-700);
        white-space: nowrap;
      }
      .cart-icon {
        position: relative;
        display: grid;
        width: 39px;
        height: 39px;
        place-items: center;
        border-radius: 50%;
        background: var(--emerald-50);
        color: var(--emerald-800);
        font-size: 18px;
      }
      .count {
        position: absolute;
        top: -4px;
        right: -5px;
        display: inline-grid;
        min-width: 18px;
        height: 18px;
        place-items: center;
        border-radius: 99px;
        padding: 0 5px;
        background: var(--emerald-700);
        color: var(--white);
        font-size: 10px;
        box-shadow: 0 1px 4px #064e3b30;
      }
      main {
        padding-bottom: 55px;
      }
      .hero {
        position: relative;
        display: grid;
        width: 100vw;
        min-height: 550px;
        grid-template-columns: minmax(0, 1fr) minmax(0, 0.92fr);
        overflow: hidden;
        margin: 0 0 0 calc(50% - 50vw);
        background: linear-gradient(105deg, #fff 0%, #fbfff9 48%, #f0fae9 100%);
        color: var(--emerald-950);
      }
      .hero::after {
        position: absolute;
        right: -90px;
        bottom: -180px;
        width: 420px;
        height: 420px;
        border: 1px solid #9ed58b4d;
        border-radius: 50%;
        box-shadow:
          0 0 0 45px #a9dd8b1c,
          0 0 0 95px #a9dd8b14;
        content: "";
      }
      .hero-copy {
        z-index: 1;
        align-self: center;
        padding: 45px 7vw 45px 3vw;
      }
      .eyebrow {
        color: var(--emerald-900);
        font-family: Georgia, "Times New Roman", serif;
        font-size: 15px;
        font-weight: 850;
        letter-spacing: 0.1px;
      }
      h1 {
        max-width: 620px;
        margin: 17px 0;
        font-family: Georgia, "Times New Roman", serif;
        font-size: clamp(39px, 4.5vw, 59px);
        line-height: 1.13;
        letter-spacing: -1.8px;
      }
      .hero-copy h1 span {
        color: var(--emerald-700) !important;
      }
      .hero-copy p {
        max-width: 520px;
        color: #547064;
        font-size: 15px;
        line-height: 1.85;
      }
      .hero-actions {
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
        margin-top: 25px;
      }
      .hero-actions .button {
        min-width: 158px;
        min-height: 47px;
        border-radius: 5px;
      }
      .hero-actions .button-outline {
        display: none;
      }
      .hero-art {
        position: relative;
        z-index: 1;
        display: grid;
        min-height: 500px;
        place-items: center;
        isolation: isolate;
      }
      .hero-art::before {
        position: absolute;
        z-index: -1;
        top: 50%;
        left: 50%;
        width: min(390px, 80%);
        aspect-ratio: 1;
        border-radius: 50%;
        background: radial-gradient(circle, #e5f4d5 0 48%, #e5f4d500 49%);
        content: "";
        transform: translate(-50%, -50%);
      }
      .hero-produce {
        position: relative;
        display: grid;
        width: min(450px, 92%);
        height: 360px;
        place-items: center;
        filter: drop-shadow(0 19px 16px #335f341f);
      }
      .hero-fruit {
        position: absolute;
        display: grid;
        place-items: center;
        filter: drop-shadow(0 8px 3px #264d2524);
        line-height: 1;
        user-select: none;
      }
      .hero-fruit-main {
        z-index: 2;
        font-size: clamp(100px, 13vw, 172px);
      }
      .hero-fruit-left {
        z-index: 1;
        bottom: 20px;
        left: 5%;
        font-size: 106px;
        transform: rotate(-12deg);
      }
      .hero-fruit-right {
        z-index: 3;
        right: 6%;
        bottom: 24px;
        font-size: 100px;
        transform: rotate(12deg);
      }
      .hero-fruit-top {
        top: 1%;
        right: 16%;
        font-size: 78px;
        transform: rotate(13deg);
      }
      .hero-leaf {
        position: absolute;
        z-index: -1;
        right: 3%;
        bottom: -24px;
        color: #a9d77c80;
        font-size: 170px;
        transform: rotate(-22deg);
      }
      .fruit-note {
        position: absolute;
        right: 6%;
        bottom: 38px;
        border: 1px solid var(--line);
        border-radius: 9px;
        padding: 10px 14px;
        background: var(--white);
        color: var(--emerald-950);
        font-size: 12px;
        font-weight: 850;
        box-shadow: var(--shadow);
      }
      .stats {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 14px;
        margin-top: 17px;
      }
      .stat {
        display: flex;
        align-items: center;
        gap: 12px;
        border: 1px solid var(--line);
        border-radius: 15px;
        padding: 15px;
        background: var(--white);
      }
      .stat-icon {
        display: grid;
        width: 43px;
        height: 43px;
        place-items: center;
        border-radius: 12px;
        background: var(--emerald-100);
        font-size: 21px;
      }
      .stat strong {
        display: block;
        color: var(--emerald-950);
        font-size: 19px;
      }
      .stat small {
        color: var(--muted);
        font-size: 11px;
      }
      .section-head {
        display: flex;
        align-items: end;
        justify-content: space-between;
        gap: 15px;
        margin: 40px 0 17px;
      }
      .section-head h2 {
        margin: 3px 0;
        color: var(--emerald-950);
        font-size: 28px;
        letter-spacing: -0.8px;
      }
      .section-head p {
        margin: 0;
        color: var(--muted);
      }
      .kicker {
        color: var(--emerald-700);
        font-size: 10px;
        font-weight: 900;
        letter-spacing: 1.5px;
        text-transform: uppercase;
      }
      .search {
        display: flex;
        width: min(100%, 310px);
        height: 45px;
        align-items: center;
        gap: 9px;
        border: 1px solid var(--line);
        border-radius: 12px;
        padding: 0 13px;
        background: var(--white);
      }
      .search input {
        width: 100%;
        border: 0;
        outline: 0;
        color: var(--ink);
      }
      .categories {
        display: flex;
        gap: 8px;
        overflow-x: auto;
        margin: 0 0 17px;
        padding-bottom: 6px;
      }
      .chip {
        flex: 0 0 auto;
        border: 1px solid var(--line);
        border-radius: 99px;
        padding: 9px 14px;
        background: var(--white);
        color: var(--muted);
        font-size: 12px;
        font-weight: 800;
      }
      .chip.active {
        border-color: var(--emerald-800);
        background: var(--emerald-800);
        color: var(--white);
      }
      .catalog {
        display: grid;
        grid-template-columns: repeat(4, minmax(0, 1fr));
        gap: 16px;
      }
      .product {
        overflow: hidden;
        border: 1px solid var(--line);
        border-radius: 17px;
        background: var(--white);
        transition:
          transform 0.18s,
          box-shadow 0.18s;
      }
      .product:hover {
        transform: translateY(-3px);
        box-shadow: var(--shadow);
      }
      .product-art {
        position: relative;
        display: grid;
        height: 142px;
        place-items: center;
        background: var(--emerald-50);
        font-size: 67px;
      }
      .fresh-tag {
        position: absolute;
        top: 11px;
        left: 11px;
        border: 1px solid var(--emerald-100);
        border-radius: 99px;
        padding: 5px 8px;
        background: var(--white);
        color: var(--emerald-900);
        font-size: 10px;
        font-weight: 850;
      }
      .product-info {
        padding: 14px;
      }
      .product-info h3 {
        margin: 0 0 4px;
        color: var(--emerald-950);
        font-size: 15px;
      }
      .product-info p {
        min-height: 34px;
        margin: 0 0 11px;
        color: var(--muted);
        font-size: 11px;
      }
      .product-price {
        color: var(--emerald-900);
        font-size: 18px;
        font-weight: 900;
      }
      .product-price small {
        color: var(--muted);
        font-size: 11px;
        font-weight: 600;
      }
      .stock {
        margin-top: 3px;
        color: var(--muted);
        font-size: 10px;
      }
      .product-info .button {
        width: 100%;
        margin-top: 11px;
      }
      .empty {
        grid-column: 1 / -1;
        border: 1px dashed #9acbb4;
        border-radius: 15px;
        padding: 35px 15px;
        background: var(--white);
        color: var(--muted);
        text-align: center;
      }
      .footer {
        padding: 22px 0;
        background: var(--emerald-950);
        color: var(--white);
      }
      .footer .shell {
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
      }
      .footer small {
        color: var(--emerald-100);
      }
      .overlay {
        position: fixed;
        z-index: 20;
        inset: 0;
        display: none;
        align-items: center;
        justify-content: center;
        padding: 16px;
        background: #064e3bb5;
        backdrop-filter: blur(4px);
      }
      .overlay.open {
        display: flex;
      }
      .modal {
        display: flex;
        width: min(560px, 100%);
        max-height: min(90vh, 760px);
        flex-direction: column;
        overflow: hidden;
        border: 1px solid var(--line);
        border-radius: 18px;
        background: var(--white);
        box-shadow: 0 24px 70px #043b2d35;
      }
      .modal-head {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        border-bottom: 1px solid var(--line);
        padding: 16px 20px;
      }
      .modal-head h2 {
        margin: 0;
        color: var(--emerald-950);
        font-size: 19px;
      }
      .close {
        width: 36px;
        height: 36px;
        border: 0;
        border-radius: 10px;
        background: var(--emerald-50);
        color: var(--emerald-950);
        font-size: 21px;
      }
      .modal-body {
        overflow: auto;
        padding: 19px 20px;
      }
      .cart-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        border-bottom: 1px solid var(--line);
        padding: 12px 0;
      }
      .cart-row strong {
        display: block;
        color: var(--emerald-950);
      }
      .cart-row small {
        color: var(--muted);
      }
      .quantity {
        display: flex;
        align-items: center;
        gap: 8px;
      }
      .quantity button {
        width: 29px;
        height: 29px;
        border: 1px solid var(--line);
        border-radius: 8px;
        background: var(--white);
        color: var(--emerald-900);
        font-weight: 850;
      }
      .cart-total {
        display: flex;
        justify-content: space-between;
        gap: 10px;
        margin: 16px 0;
        color: var(--emerald-950);
        font-size: 17px;
        font-weight: 900;
      }
      .form {
        display: grid;
        gap: 12px;
      }
      .field {
        display: grid;
        gap: 6px;
        color: var(--emerald-950);
        font-size: 12px;
        font-weight: 800;
      }
      .field input,
      .field select {
        width: 100%;
        min-height: 43px;
        border: 1px solid var(--line);
        border-radius: 10px;
        padding: 10px 12px;
        background: var(--white);
        color: var(--ink);
      }
      .confirmation {
        border: 1px solid var(--emerald-100);
        border-radius: 12px;
        padding: 14px;
        background: var(--emerald-50);
        color: var(--emerald-950);
      }
      .toast {
        position: fixed;
        z-index: 30;
        bottom: 22px;
        left: 50%;
        max-width: calc(100% - 24px);
        transform: translate(-50%, 15px);
        opacity: 0;
        pointer-events: none;
        border-radius: 11px;
        padding: 12px 17px;
        background: var(--emerald-950);
        color: var(--white);
        font-weight: 700;
        box-shadow: var(--shadow);
        transition: 0.2s;
      }
      .toast.show {
        transform: translate(-50%, 0);
        opacity: 1;
      }
      @media (max-width: 900px) {
        .nav-links {
          gap: 13px;
        }
        .catalog {
          grid-template-columns: repeat(3, minmax(0, 1fr));
        }
        .hero {
          min-height: 470px;
        }
        .hero-copy {
          padding: 34px 3vw;
        }
        .hero-art {
          min-height: 440px;
        }
      }
      @media (max-width: 650px) {
        .shell {
          width: calc(100% - 26px);
        }
        .nav {
          min-height: 68px;
        }
        .brand {
          font-size: 22px;
        }
        .brand-mark {
          width: 38px;
          height: 38px;
          font-size: 19px;
        }
        .nav-links {
          display: none;
        }
        .nav-cart {
          gap: 8px;
          padding-right: 4px;
        }
        .nav-cart-total {
          font-size: 12px;
        }
        .hero {
          width: 100%;
          min-height: 0;
          grid-template-columns: 1fr;
          margin-left: 0;
        }
        .hero-copy {
          padding: 38px 23px 4px;
        }
        h1 {
          max-width: 470px;
          font-size: 40px;
        }
        .hero-art {
          min-height: 265px;
        }
        .hero-produce {
          width: min(350px, 88%);
          height: 245px;
        }
        .hero-fruit-main {
          font-size: 118px;
        }
        .hero-fruit-left,
        .hero-fruit-right {
          bottom: 9px;
          font-size: 76px;
        }
        .hero-fruit-top {
          font-size: 55px;
        }
        .hero-leaf {
          right: 0;
          bottom: -46px;
          font-size: 125px;
        }
        .fruit-note {
          right: 8%;
          bottom: 10px;
          font-size: 10px;
        }
        .stats {
          gap: 7px;
        }
        .stat {
          justify-content: center;
          padding: 10px 5px;
          text-align: center;
        }
        .stat-icon {
          display: none;
        }
        .stat strong {
          font-size: 16px;
        }
        .stat small {
          font-size: 9px;
        }
        .section-head {
          display: block;
          margin-top: 31px;
        }
        .section-head h2 {
          font-size: 24px;
        }
        .search {
          width: 100%;
          margin-top: 12px;
        }
        .catalog {
          grid-template-columns: repeat(2, minmax(0, 1fr));
          gap: 10px;
        }
        .product-art {
          height: 112px;
          font-size: 54px;
        }
        .product-info {
          padding: 11px;
        }
        .product-info h3 {
          font-size: 13px;
        }
        .product-info p {
          font-size: 10px;
        }
        .product-price {
          font-size: 16px;
        }
        .footer .shell {
          display: block;
        }
        .footer small {
          display: block;
          margin-top: 5px;
        }
      }
    </style>
  </head>
  <body>
    <header class="header">
      <div class="shell nav">
        <a class="brand" href="#" aria-label="BuaHAHA beranda">
          <span class="brand-mark">🍃</span>
          <span class="brand-name"
            >BuaHAHA
            <small
              style="
                display: block;
                margin-top: -5px;
                color: var(--emerald-900);
                font-size: 9px;
                letter-spacing: 2px;
                text-align: right;
              "
              >STORE</small
            ></span
          >
        </a>
        <nav class="nav-links" aria-label="Navigasi utama">
          <a href="#tentang">Tentang</a>
          <a href="#katalog">Semua</a>
          <a href="#katalog" data-nav-category="Buah Tropis">Buah Tropis</a>
          <a href="#kontak">Kontak</a>
        </nav>
        <button
          class="nav-cart"
          type="button"
          data-action="cart"
          aria-label="Buka keranjang"
        >
          <span class="nav-cart-total" id="cart-total">Rp0</span>
          <span class="cart-icon" aria-hidden="true"
            >🛒<span class="count" id="cart-count">0</span></span
          >
        </button>
      </div>
    </header>

    <main>
      <section class="hero" id="beranda">
        <div class="hero-art" aria-hidden="true">
          <div class="hero-produce">
            <span class="hero-fruit hero-fruit-main">🍉</span>
            <span class="hero-fruit hero-fruit-left">🍊</span>
            <span class="hero-fruit hero-fruit-right">🍓</span>
            <span class="hero-fruit hero-fruit-top">🍍</span>
          </div>
          <span class="hero-leaf">🍃</span>
          <div class="fruit-note">✦ Segar pilihan setiap hari</div>
        </div>
        <div class="hero-copy">
          <div class="eyebrow">✦ Kualitas buah terbaik</div>
          <h1>Pilih buah segar, nikmati hidup lebih <span>sehat!</span></h1>
          <p>
            Buah pilihan dari kebun dan pedagang lokal, disiapkan segar untuk
            menemani hari-harimu. Belanja mudah, langsung dari BuaHAHA.
          </p>
          <div class="hero-actions">
            <a class="button button-primary" href="#katalog"
              >🛒 &nbsp; Belanja Sekarang</a
            >
          </div>
        </div>
      </section>

      <div class="shell">
        <section class="stats" aria-label="Keunggulan BuaHAHA">
          <div class="stat">
            <span class="stat-icon">🍏</span>
            <div><strong>100%</strong><small>Buah pilihan</small></div>
          </div>
          <div class="stat">
            <span class="stat-icon">🌱</span>
            <div>
              <strong>Lokal</strong><small>Dukung petani sekitar</small>
            </div>
          </div>
          <div class="stat">
            <span class="stat-icon">🧺</span>
            <div>
              <strong>Praktis</strong><small>Belanja dalam satu tempat</small>
            </div>
          </div>
        </section>

        <section id="katalog">
          <div class="section-head">
            <div>
              <span class="kicker">Pilihan segar untukmu</span>
              <h2>Jelajahi buah favorit</h2>
              <p>Dipilih dengan teliti, siap menemani waktu makanmu.</p>
            </div>
            <label class="search"
              >🔎
              <input
                id="search"
                type="search"
                placeholder="Cari nama buah..."
                aria-label="Cari nama buah"
            /></label>
          </div>
          <div
            class="categories"
            id="categories"
            aria-label="Filter kategori buah"
          ></div>
          <div class="catalog" id="catalog" aria-live="polite"></div>
        </section>

        <section
          id="tentang"
          class="section-head"
          style="display: block; margin-top: 42px"
        >
          <span class="kicker">Dari kebun ke rumah</span>
          <h2>Belanja buah jadi lebih mudah</h2>
          <p>
            BuaHAHA menghubungkanmu dengan buah-buahan segar pilihan. Pilih
            buah, masukkan ke keranjang, lalu lanjutkan checkout demo.
          </p>
        </section>
      </div>
    </main>

    <footer class="footer">
      <div class="shell" id="kontak">
        <strong>🍃 BuaHAHA · Pasar Buah Segar</strong
        ><small>Buah pilihan untuk hari yang lebih segar.</small>
      </div>
    </footer>

    <div
      class="overlay"
      id="overlay"
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
    >
      <section class="modal">
        <header class="modal-head">
          <h2 id="modal-title">Keranjang Belanja</h2>
          <button
            class="close"
            type="button"
            data-action="close"
            aria-label="Tutup"
          >
            ×
          </button>
        </header>
        <div class="modal-body" id="modal-body"></div>
      </section>
    </div>
    <div class="toast" id="toast" role="status" aria-live="polite"></div>

    <script>
      const products = [
        {
          id: "jeruk",
          name: "Jeruk Madu",
          category: "Buah Citrus",
          emoji: "🍊",
          price: 28000,
          unit: "kg",
          description: "Manis segar, kaya vitamin C.",
          stock: 18,
        },
        {
          id: "apel",
          name: "Apel Fuji",
          category: "Buah Impor",
          emoji: "🍎",
          price: 42000,
          unit: "kg",
          description: "Renyah dengan rasa manis alami.",
          stock: 12,
        },
        {
          id: "pisang",
          name: "Pisang Cavendish",
          category: "Buah Tropis",
          emoji: "🍌",
          price: 22000,
          unit: "sisir",
          description: "Lembut dan cocok untuk camilan.",
          stock: 15,
        },
        {
          id: "mangga",
          name: "Mangga Harum Manis",
          category: "Buah Tropis",
          emoji: "🥭",
          price: 35000,
          unit: "kg",
          description: "Aroma harum dengan daging legit.",
          stock: 9,
        },
        {
          id: "semangka",
          name: "Semangka Merah",
          category: "Buah Tropis",
          emoji: "🍉",
          price: 18000,
          unit: "kg",
          description: "Segar dan berair, pas dinikmati dingin.",
          stock: 11,
        },
        {
          id: "anggur",
          name: "Anggur Hijau",
          category: "Buah Impor",
          emoji: "🍇",
          price: 56000,
          unit: "kg",
          description: "Manis, segar, praktis untuk berbagi.",
          stock: 7,
        },
        {
          id: "alpukat",
          name: "Alpukat Mentega",
          category: "Buah Tropis",
          emoji: "🥑",
          price: 32000,
          unit: "kg",
          description: "Tekstur lembut untuk jus dan roti.",
          stock: 10,
        },
        {
          id: "stroberi",
          name: "Stroberi Segar",
          category: "Buah Berry",
          emoji: "🍓",
          price: 38000,
          unit: "kotak",
          description: "Buah mungil segar untuk camilan.",
          stock: 8,
        },
      ];

      const categories = [
        "Semua Buah",
        ...new Set(products.map((product) => product.category)),
      ];
      const state = { category: "Semua Buah", query: "", cart: {} };
      const money = (amount) => "Rp" + amount.toLocaleString("id-ID");
      const catalog = document.getElementById("catalog");
      const categoryList = document.getElementById("categories");
      const overlay = document.getElementById("overlay");
      const modalTitle = document.getElementById("modal-title");
      const modalBody = document.getElementById("modal-body");
      const toastElement = document.getElementById("toast");
      let toastTimer;

      function renderCategories() {
        categoryList.innerHTML = categories
          .map(
            (category) =>
              `<button class="chip${category === state.category ? " active" : ""}" type="button" data-category="${category}">${category}</button>`,
          )
          .join("");
      }

      function renderProducts() {
        const query = state.query.trim().toLocaleLowerCase("id");
        const visible = products.filter(
          (product) =>
            (state.category === "Semua Buah" ||
              product.category === state.category) &&
            (!query ||
              `${product.name} ${product.category} ${product.description}`
                .toLocaleLowerCase("id")
                .includes(query)),
        );
        catalog.innerHTML = visible.length
          ? visible
              .map(
                (product) => `
        <article class="product">
          <div class="product-art"><span class="fresh-tag">✦ Buah segar</span><span aria-hidden="true">${product.emoji}</span></div>
          <div class="product-info">
            <h3>${product.name}</h3>
            <p>${product.description}</p>
            <div class="product-price">${money(product.price)} <small>/ ${product.unit}</small></div>
            <div class="stock">Stok tersedia: ${product.stock}</div>
            <button class="button button-primary button-small" type="button" data-add="${product.id}">＋ Tambah ke Keranjang</button>
          </div>
        </article>`,
              )
              .join("")
          : `<div class="empty">Buah yang kamu cari belum ada. Coba kata kunci lain.</div>`;
      }

      function updateCount() {
        const count = Object.values(state.cart).reduce(
          (total, quantity) => total + quantity,
          0,
        );
        document.getElementById("cart-count").textContent = count;
        const total = Object.entries(state.cart).reduce(
          (sum, [id, quantity]) => {
            const product = products.find((item) => item.id === id);
            return sum + (product ? product.price * quantity : 0);
          },
          0,
        );
        document.getElementById("cart-total").textContent = money(total);
      }

      function notify(message) {
        toastElement.textContent = message;
        toastElement.classList.add("show");
        clearTimeout(toastTimer);
        toastTimer = setTimeout(
          () => toastElement.classList.remove("show"),
          2600,
        );
      }

      function addToCart(id) {
        const product = products.find((item) => item.id === id);
        if (!product) return;
        state.cart[id] = Math.min(product.stock, (state.cart[id] || 0) + 1);
        updateCount();
        notify(`${product.name} ditambahkan ke keranjang`);
      }

      function openCart() {
        modalTitle.textContent = "🛒 Keranjang Belanja";
        const entries = Object.entries(state.cart).filter(
          ([, quantity]) => quantity > 0,
        );
        if (!entries.length) {
          modalBody.innerHTML = `<div class="empty">Keranjangmu masih kosong.<br>Pilih buah segar dari katalog, yuk!</div>`;
        } else {
          const total = entries.reduce((sum, [id, quantity]) => {
            const product = products.find((item) => item.id === id);
            return sum + product.price * quantity;
          }, 0);
          modalBody.innerHTML =
            entries
              .map(([id, quantity]) => {
                const product = products.find((item) => item.id === id);
                return `<div class="cart-row">
            <div><strong>${product.emoji} ${product.name}</strong><small>${money(product.price)} / ${product.unit}</small></div>
            <div class="quantity">
              <button type="button" data-qty="${id}" data-delta="-1" aria-label="Kurangi ${product.name}">−</button>
              <b>${quantity}</b>
              <button type="button" data-qty="${id}" data-delta="1" aria-label="Tambah ${product.name}">＋</button>
            </div>
          </div>`;
              })
              .join("") +
            `<div class="cart-total"><span>Total belanja</span><span>${money(total)}</span></div>
          <button class="button button-primary" style="width:100%" type="button" data-action="checkout">Lanjutkan Checkout →</button>`;
        }
        overlay.classList.add("open");
        document.body.style.overflow = "hidden";
        document.querySelector(".close").focus();
      }

      function closeModal() {
        overlay.classList.remove("open");
        document.body.style.overflow = "";
      }

      function checkout() {
        const entries = Object.entries(state.cart).filter(
          ([, quantity]) => quantity > 0,
        );
        if (!entries.length) return;
        const total = entries.reduce(
          (sum, [id, quantity]) =>
            sum +
            products.find((product) => product.id === id).price * quantity,
          0,
        );
        modalTitle.textContent = "Checkout · BuaHAHA";
        modalBody.innerHTML = `<div class="confirmation">🧺 Pesanan buah segarmu siap dibuat. Isi nama dan nomor WhatsApp untuk melanjutkan demo.</div>
        <form class="form" id="checkout-form" style="margin-top:14px">
          <label class="field">Nama pembeli<input name="name" required maxlength="80" placeholder="Nama lengkap"></label>
          <label class="field">Nomor WhatsApp<input name="phone" required type="tel" minlength="9" maxlength="17" placeholder="08xxxxxxxxxx"></label>
          <div class="cart-total"><span>Total belanja</span><span>${money(total)}</span></div>
          <button class="button button-primary" type="submit">Buat Pesanan Demo</button>
        </form>`;
        document
          .getElementById("checkout-form")
          .addEventListener("submit", (event) => {
            event.preventDefault();
            const formData = new FormData(event.currentTarget);
            const name = String(formData.get("name") || "").trim();
            const phone = String(formData.get("phone") || "").trim();
            modalTitle.textContent = "Pesanan Berhasil";
            modalBody.innerHTML = `<div class="confirmation"><strong>Terima kasih, ${name}!</strong><br>Pesanan demo BuaHAHA berhasil dibuat. Kami akan menghubungimu melalui WhatsApp ${phone}.</div>
          <button class="button button-primary" style="width:100%;margin-top:14px" type="button" data-action="finish">Kembali Belanja</button>`;
            state.cart = {};
            updateCount();
          });
      }

      categoryList.addEventListener("click", (event) => {
        const button = event.target.closest("[data-category]");
        if (!button) return;
        state.category = button.dataset.category;
        renderCategories();
        renderProducts();
      });

      catalog.addEventListener("click", (event) => {
        const button = event.target.closest("[data-add]");
        if (button) addToCart(button.dataset.add);
      });

      document.addEventListener("click", (event) => {
        const action = event.target.closest("[data-action]");
        if (action?.dataset.action === "cart") openCart();
        if (action?.dataset.action === "close" || event.target === overlay)
          closeModal();
        if (action?.dataset.action === "checkout") checkout();
        if (action?.dataset.action === "finish") closeModal();

        const categoryLink = event.target.closest("[data-nav-category]");
        if (categoryLink) {
          state.category = categoryLink.dataset.navCategory;
          renderCategories();
          renderProducts();
        }

        const quantityButton = event.target.closest("[data-qty]");
        if (quantityButton) {
          const id = quantityButton.dataset.qty;
          const product = products.find((item) => item.id === id);
          state.cart[id] = Math.max(
            0,
            Math.min(
              product.stock,
              (state.cart[id] || 0) + Number(quantityButton.dataset.delta),
            ),
          );
          if (!state.cart[id]) delete state.cart[id];
          updateCount();
          openCart();
        }
      });

      document.getElementById("search").addEventListener("input", (event) => {
        state.query = event.target.value;
        renderProducts();
      });

      document.addEventListener("keydown", (event) => {
        if (event.key === "Escape") closeModal();
      });

      renderCategories();
      renderProducts();
      updateCount();
    </script>
  </body>
</html>
