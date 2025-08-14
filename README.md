<!DOCTYPE html><html lang="en" class="scroll-smooth">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Keen Lore — History, Ideas, Civilization</title>
  <meta name="description" content="Keen Lore: long-form stories and lessons on history, civilizations, and ideas. Home of the YouTube channel Keen Lore." />
  <meta name="keywords" content="Keen Lore, history, Islamic history, civilizations, ideas, education, YouTube" />
  <meta name="author" content="Keen Lore" />  <!-- Open Graph / Twitter -->  <meta property="og:title" content="Keen Lore — History, Ideas, Civilization" />
  <meta property="og:description" content="Stories that illuminate the past and sharpen the present." />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="/images/keenlore-og.jpg" />
  <meta property="og:url" content="https://your-domain.com" />
  <meta name="twitter:card" content="summary_large_image" />  <!-- Favicon (replace paths when you add real icons) -->  <link rel="icon" href="/favicon.ico" />  <!-- Tailwind CSS (CDN) -->  <script src="https://cdn.tailwindcss.com"></script>  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            parchment: '#F3EBD3',
            ink: '#0F172A',
            accent: {
              50: '#f6f7f9', 100: '#e9eaf1', 200: '#cdd0df', 300: '#b2b7cd', 400: '#9ca4c1',
              500: '#838DB0', 600: '#6a7497', 700: '#555d7a', 800: '#3b4155', 900: '#242838'
            },
          },
          fontFamily: {
            serif: ["Merriweather", "ui-serif", "Georgia", "serif"],
            sans: ["Inter", "ui-sans-serif", "system-ui", "-apple-system", "Segoe UI", "Roboto", "sans-serif"],
          },
          boxShadow: {
            soft: '0 10px 30px -10px rgba(0,0,0,0.25)'
          }
        }
      }
    }
  </script>  <link rel="preconnect" href="https://i.ytimg.com">
  <style>
    /* Smooth show */
    [data-animate] { opacity: 0; transform: translateY(8px); transition: opacity .5s ease, transform .5s ease; }
    [data-animate].in { opacity: 1; transform: translateY(0); }
    /* Hide scrollbar on video grid overflow */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>  <!-- Schema.org JSON-LD -->  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "Keen Lore",
    "url": "https://your-domain.com",
    "logo": "https://your-domain.com/images/logo.png",
    "sameAs": [
      "https://www.youtube.com/@KeenLore"
    ]
  }
  </script></head>
<body class="bg-white text-ink/90 dark:bg-slate-950 dark:text-slate-100 font-sans selection:bg-accent-200 selection:text-ink">  <!-- Sticky Nav -->  <header class="sticky top-0 z-40 backdrop-blur bg-white/70 dark:bg-slate-950/70 border-b border-slate-200/60 dark:border-slate-800">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <a href="#home" class="flex items-center gap-3 group">
        <span class="inline-flex h-9 w-9 items-center justify-center rounded-2xl bg-parchment text-ink shadow-soft ring-1 ring-slate-200 dark:ring-slate-800">📜</span>
        <div class="leading-tight">
          <div class="font-serif text-xl tracking-tight">Keen Lore</div>
          <div class="text-xs text-slate-500 -mt-1">History • Ideas • Civilization</div>
        </div>
      </a>
      <nav class="hidden md:flex items-center gap-6 text-sm">
        <a href="#videos" class="hover:text-accent-700 dark:hover:text-accent-300">Videos</a>
        <a href="#articles" class="hover:text-accent-700 dark:hover:text-accent-300">Articles</a>
        <a href="#about" class="hover:text-accent-700 dark:hover:text-accent-300">About</a>
        <a href="#contact" class="hover:text-accent-700 dark:hover:text-accent-300">Contact</a>
        <a href="#newsletter" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-ink text-white dark:bg-white dark:text-ink hover:opacity-90">Subscribe</a>
        <button id="themeToggle" aria-label="Toggle dark mode" class="p-2 rounded-xl border border-slate-200 dark:border-slate-800 hover:bg-slate-100 dark:hover:bg-slate-900">🌓</button>
      </nav>
      <button id="menuBtn" class="md:hidden p-2 rounded-xl border border-slate-200 dark:border-slate-800">☰</button>
    </div>
    <!-- Mobile Menu -->
    <div id="mobileMenu" class="md:hidden hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950">
      <div class="px-4 py-3 flex flex-col gap-3 text-sm">
        <a href="#videos" class="hover:text-accent-700 dark:hover:text-accent-300">Videos</a>
        <a href="#articles" class="hover:text-accent-700 dark:hover:text-accent-300">Articles</a>
        <a href="#about" class="hover:text-accent-700 dark:hover:text-accent-300">About</a>
        <a href="#contact" class="hover:text-accent-700 dark:hover:text-accent-300">Contact</a>
        <a href="#newsletter" class="inline-flex items-center justify-center px-3 py-1.5 rounded-xl bg-ink text-white dark:bg-white dark:text-ink">Subscribe</a>
      </div>
    </div>
  </header>  <!-- Hero -->  <section id="home" class="relative isolate overflow-hidden">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 pt-14 pb-16 md:pt-24 md:pb-28">
      <div class="grid md:grid-cols-2 gap-10 items-center">
        <div>
          <h1 class="font-serif text-4xl md:text-5xl tracking-tight leading-tight" data-animate>
            Stories that illuminate the past — so you can think sharper today.
          </h1>
          <p class="mt-5 text-base md:text-lg text-slate-600 dark:text-slate-300" data-animate>
            Keen Lore dives into the long arc of civilizations, Islamic history, and the ideas that shaped our world. Watch the videos, read the essays, and join the newsletter.
          </p>
          <div class="mt-6 flex flex-wrap gap-3" data-animate>
            <a href="#videos" class="px-4 py-2 rounded-xl bg-ink text-white dark:bg-white dark:text-ink">Watch videos</a>
            <a href="#articles" class="px-4 py-2 rounded-xl border border-slate-300 dark:border-slate-700">Read articles</a>
          </div>
          <div class="mt-6 text-xs text-slate-500" data-animate>
            New here? Start with: <a href="#featured" class="underline">Featured series</a>
          </div>
        </div>
        <div class="relative" data-animate>
          <div class="aspect-video w-full rounded-2xl ring-1 ring-slate-200 dark:ring-slate-800 overflow-hidden shadow-soft">
            <iframe class="w-full h-full" loading="lazy" src="https://www.youtube.com/embed/VIDEO_ID_HERE" title="Keen Lore trailer" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
          </div>
          <div class="mt-3 text-xs text-slate-500">Replace <code>VIDEO_ID_HERE</code> with your channel trailer's YouTube ID.</div>
        </div>
      </div>
    </div>
  </section>  <!-- Featured Series -->  <section id="featured" class="bg-parchment/40 dark:bg-slate-900/40 border-y border-slate-200 dark:border-slate-800">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-12 md:py-16">
      <div class="flex items-end justify-between gap-4 mb-6">
        <h2 class="font-serif text-2xl md:text-3xl">Featured Series</h2>
        <div class="flex items-center gap-3 text-sm">
          <input id="videoSearch" type="search" placeholder="Search videos…" class="w-48 md:w-64 px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-950/60" />
          <select id="videoSort" class="px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-950/60">
            <option value="newest">Newest</option>
            <option value="oldest">Oldest</option>
          </select>
        </div>
      </div>
      <div id="videoGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
      <div class="mt-6 text-center">
        <a href="#videos" class="text-sm underline">Browse all videos</a>
      </div>
    </div>
  </section>  <!-- All Videos -->  <section id="videos" class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-12 md:py-16">
    <div class="flex items-end justify-between gap-4 mb-6">
      <h2 class="font-serif text-2xl md:text-3xl">All Videos</h2>
      <a target="_blank" rel="noopener" href="https://www.youtube.com/@KeenLore" class="text-sm inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-ink text-white dark:bg-white dark:text-ink">Visit YouTube ↗</a>
    </div>
    <div id="allVideoGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
  </section>  <!-- Articles / Blog -->  <section id="articles" class="bg-parchment/40 dark:bg-slate-900/40 border-y border-slate-200 dark:border-slate-800">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-12 md:py-16">
      <div class="flex items-end justify-between gap-4 mb-6">
        <h2 class="font-serif text-2xl md:text-3xl">Latest Articles</h2>
        <a href="#" class="text-sm underline">View all</a>
      </div>
      <div id="articleGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </div>
  </section>  <!-- About -->  <section id="about" class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-12 md:py-16">
    <div class="grid md:grid-cols-3 gap-10 items-start">
      <div class="md:col-span-2">
        <h2 class="font-serif text-2xl md:text-3xl mb-4">About Keen Lore</h2>
        <p class="text-slate-600 dark:text-slate-300 leading-relaxed">
          Keen Lore is an educational project exploring history, Islamic civilization, and the ideas that built — and sometimes broke — societies. We make long-form video essays, concise explainers, and reference guides. The aim is simple: clarity without dumbing down.
        </p>
        <p class="text-slate-600 dark:text-slate-300 leading-relaxed mt-4">
          On YouTube, you’ll find series like <em>From Noah to Now</em>, <em>Islamic Golden Age</em>, and comparative thinkers such as <em>Ibn Sina vs. Freud</em>. Here on the site, you’ll get source notes, reading lists, and transcripts.
        </p>
      </div>
      <aside class="space-y-4">
        <div class="p-4 rounded-2xl border border-slate-200 dark:border-slate-800">
          <h3 class="font-serif text-xl mb-2">Support the work</h3>
          <p class="text-sm text-slate-600 dark:text-slate-300">If you find value in this project, you can support via Patreon or a one-time tip.</p>
          <div class="mt-3 flex gap-3">
            <a href="#" class="px-3 py-1.5 rounded-xl bg-ink text-white dark:bg-white dark:text-ink">Patreon</a>
            <a href="#" class="px-3 py-1.5 rounded-xl border border-slate-300 dark:border-slate-700">Tip Jar</a>
          </div>
        </div>
        <div class="p-4 rounded-2xl border border-slate-200 dark:border-slate-800">
          <h3 class="font-serif text-xl mb-2">Reading Lists</h3>
          <ul class="text-sm list-disc ml-5 space-y-1 text-slate-600 dark:text-slate-300">
            <li><a href="#" class="underline">Islamic Golden Age — Starter Books</a></li>
            <li><a href="#" class="underline">Palestine — Primary Sources</a></li>
            <li><a href="#" class="underline">Method — Thinking in Systems</a></li>
          </ul>
        </div>
      </aside>
    </div>
  </section>  <!-- Newsletter -->  <section id="newsletter" class="bg-gradient-to-b from-parchment/60 to-transparent dark:from-slate-900/60 border-y border-slate-200 dark:border-slate-800">
    <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8 py-12 md:py-16 text-center">
      <h2 class="font-serif text-2xl md:text-3xl">Get the newsletter</h2>
      <p class="mt-2 text-slate-600 dark:text-slate-300">One email, a few times a month. Notes, sources, and new videos.</p>
      <form class="mt-6 flex flex-col sm:flex-row gap-3 justify-center" action="https://example.com/subscribe" method="post">
        <input required name="email" type="email" placeholder="you@example.com" class="w-full sm:w-80 px-4 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-950/60" />
        <button type="submit" class="px-4 py-2 rounded-xl bg-ink text-white dark:bg-white dark:text-ink">Subscribe</button>
      </form>
      <div class="mt-2 text-xs text-slate-500">Replace the <code>action</code> URL with your Substack, Mailchimp, etc.</div>
    </div>
  </section>  <!-- Contact -->  <section id="contact" class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-12 md:py-16">
    <div class="grid md:grid-cols-2 gap-10">
      <div>
        <h2 class="font-serif text-2xl md:text-3xl mb-4">Contact</h2>
        <p class="text-slate-600 dark:text-slate-300">For collaborations, speaking, or permissions, reach out. We read every message.</p>
        <ul class="mt-4 text-sm text-slate-600 dark:text-slate-300 space-y-1">
          <li>✉️ <a class="underline" href="mailto:hello@your-domain.com">hello@your-domain.com</a></li>
          <li>▶️ <a class="underline" target="_blank" href="https://www.youtube.com/@KeenLore">YouTube/@KeenLore</a></li>
          <li>𝕏 <a class="underline" target="_blank" href="#">Twitter</a> • 📷 <a class="underline" target="_blank" href="#">Instagram</a></li>
        </ul>
      </div>
      <form class="p-6 rounded-2xl border border-slate-200 dark:border-slate-800 space-y-4" action="https://formspree.io/f/your-id" method="POST">
        <div class="grid sm:grid-cols-2 gap-4">
          <div>
            <label class="text-sm" for="name">Name</label>
            <input class="mt-1 w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-950/60" id="name" name="name" required />
          </div>
          <div>
            <label class="text-sm" for="email">Email</label>
            <input class="mt-1 w-full px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-950/60" id="email" type="email" name="email" required />
          </div>
        </div>
        <div>
          <label class="text-sm" for="message">Message</label>
          <textarea class="mt-1 w-full min-h-[120px] px-3 py-2 rounded-xl border border-slate-300 dark:border-slate-700 bg-white/80 dark:bg-slate-950/60" id="message" name="message" required></textarea>
        </div>
        <button class="px-4 py-2 rounded-xl bg-ink text-white dark:bg-white dark:text-ink" type="submit">Send</button>
        <div class="text-xs text-slate-500">Replace the <code>action</code> with your Formspree/Formspark/Netlify Forms endpoint.</div>
      </form>
    </div>
  </section>  <!-- Footer -->  <footer class="border-t border-slate-200 dark:border-slate-800">
    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-10 text-sm flex flex-col md:flex-row items-center justify-between gap-4">
      <div class="text-slate-500">© <span id="year"></span> Keen Lore. All rights reserved.</div>
      <div class="flex items-center gap-4 text-slate-600 dark:text-slate-300">
        <a href="#about" class="underline">About</a>
        <a href="#contact" class="underline">Contact</a>
        <a href="#" class="underline">Privacy</a>
      </div>
    </div>
  </footer>  <!-- Configuration + Data -->  <script>
    // ---- QUICK CONFIG ----
    const CONFIG = {
      channelHandle: '@KeenLore', // your YouTube handle (for links)
      featuredVideos: [
        // Put your best videos first — use plain YouTube IDs
        { id: 'dQw4w9WgXcQ', title: 'From Noah to Now — Origins', date: '2025-06-15' },
        { id: 'J---aiyznGQ', title: 'Islamic Golden Age — The Spark', date: '2025-04-18' },
        { id: 'oHg5SJYRHA0', title: 'Ibn Sina vs. Freud — Two Minds', date: '2025-07-07' }
      ],
      allVideos: [
        // Add as many as you like
        { id: 'dQw4w9WgXcQ', title: 'From Noah to Now — Origins', date: '2025-06-15' },
        { id: 'J---aiyznGQ', title: 'Islamic Golden Age — The Spark', date: '2025-04-18' },
        { id: 'oHg5SJYRHA0', title: 'Ibn Sina vs. Freud — Two Minds', date: '2025-07-07' },
        { id: 'bTqVqk7FSmY', title: 'Kashmir: A Long History', date: '2025-08-01' }
      ],
      articles: [
        {
          title: 'How to Read History Without Getting Lost',
          url: '#',
          excerpt: 'A practical system for navigating timelines, causes, and sources.',
          date: '2025-07-22'
        },
        {
          title: 'Primary vs. Secondary Sources — A Field Guide',
          url: '#',
          excerpt: 'What to trust, when to doubt, and how to triangulate.',
          date: '2025-06-30'
        },
        {
          title: 'The Baghdad House of Wisdom, Revisited',
          url: '#',
          excerpt: 'Why translation movements change the destiny of civilizations.',
          date: '2025-05-12'
        }
      ]
    }
  </script>  <!-- Scripts -->  <script>
    // Dark mode toggle with localStorage
    const root = document.documentElement;
    const themeToggle = document.getElementById('themeToggle');
    const savedTheme = localStorage.getItem('theme');
    if (savedTheme === 'dark' || (!savedTheme && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
      root.classList.add('dark');
    }
    if (themeToggle) themeToggle.addEventListener('click', () => {
      root.classList.toggle('dark');
      localStorage.setItem('theme', root.classList.contains('dark') ? 'dark' : 'light');
    });
    // Mobile menu
    const menuBtn = document.getElementById('menuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    if (menuBtn && mobileMenu) menuBtn.addEventListener('click', () => mobileMenu.classList.toggle('hidden'));
    // Year in footer
    document.getElementById('year').textContent = new Date().getFullYear();
    // Simple appear-on-scroll
    const io = new IntersectionObserver((entries) => {
      for (const e of entries) if (e.isIntersecting) e.target.classList.add('in');
    }, { threshold: 0.2 });
    document.querySelectorAll('[data-animate]').forEach(el => io.observe(el));
    // Render video cards
    function videoCardHTML(v) {
      const thumb = `https://i.ytimg.com/vi/${v.id}/hqdefault.jpg`;
      const d = new Date(v.date);
      const dateLabel = d.toLocaleDateString(undefined, { year: 'numeric', month: 'short', day: 'numeric' });
      return `
        <article class="group rounded-2xl overflow-hidden ring-1 ring-slate-200 dark:ring-slate-800 bg-white/70 dark:bg-slate-900/40 hover:shadow-soft transition">
          <a href="https://www.youtube.com/watch?v=${v.id}" target="_blank" rel="noopener" class="block">
            <div class="aspect-video w-full overflow-hidden">
              <img loading="lazy" src="${thumb}" alt="${v.title}" class="w-full h-full object-cover group-hover:scale-[1.02] transition"/>
            </div>
            <div class="p-4">
              <h3 class="font-medium">${v.title}</h3>
              <div class="mt-1 text-xs text-slate-500">${dateLabel}</div>
            </div>
          </a>
        </article>`
    }
    const videoGrid = document.getElementById('videoGrid');
    const allVideoGrid = document.getElementById('allVideoGrid');
    function renderVideos(list, container) {
      container.innerHTML = list.map(videoCardHTML).join('');
    }
    // Initial render
    renderVideos(CONFIG.featuredVideos, videoGrid);
    renderVideos(CONFIG.allVideos, allVideoGrid);
    // Search & sort on Featured section
    const searchInput = document.getElementById('videoSearch');
    const sortSelect = document.getElementById('videoSort');
    function applyFilters() {
      const q = (searchInput?.value || '').toLowerCase();
      let items = CONFIG.featuredVideos.filter(v => v.title.toLowerCase().includes(q));
      const sort = sortSelect?.value || 'newest';
      items.sort((a,b) => sort === 'newest'
