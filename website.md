<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>NO LABEL — Anti-Brand Streetwear</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Syne:wght@400;500;600;700;800&family=DM+Mono:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet" />
<style>
/* ─── RESET & BASE ──────────────────────────────── */
*, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
html { scroll-behavior:smooth; font-size:16px; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Syne', sans-serif;
  cursor: none;
  overflow-x: hidden;
}
a { color: inherit; text-decoration: none; }
img { display:block; width:100%; object-fit:cover; }
button { cursor:none; border:none; background:none; font-family:inherit; }

/* ─── TOKENS ─────────────────────────────────────── */
:root {
  --bg:           #F4F1EC;
  --bg-dark:      #0C0C0B;
  --text:         #0C0C0B;
  --text-inv:     #F4F1EC;
  --text-muted:   #7A7870;
  --grey-light:   #E8E4DC;
  --grey-mid:     #C2BEB4;
  --grey-dark:    #3A3830;
  --olive:        #3D3D28;
  --green:        #233B23;
  --orange:       #C45820;
  --navy:         #18223A;
  --purple:       #3D3050;
  --white:        #FDFAF5;
  --border:       rgba(12,12,11,0.12);
  --border-light: rgba(12,12,11,0.06);
  --radius:       2px;
  --transition:   0.38s cubic-bezier(0.25,0.46,0.45,0.94);
  --transition-fast: 0.18s ease;
}

/* ─── CUSTOM CURSOR ──────────────────────────────── */
#cursor {
  position: fixed; top:0; left:0; z-index:9999;
  pointer-events:none;
}
#cursor-dot {
  width:6px; height:6px; border-radius:50%;
  background: var(--text);
  position:absolute; transform:translate(-50%,-50%);
  transition: transform 0.1s, background 0.2s;
}
#cursor-ring {
  width:36px; height:36px; border-radius:50%;
  border:1px solid var(--text);
  position:absolute; transform:translate(-50%,-50%);
  transition: width 0.25s, height 0.25s, border-color 0.2s, transform 0.08s;
  opacity:0.5;
}
body.cursor-hover #cursor-ring {
  width:54px; height:54px; opacity:1;
  border-color: var(--orange);
}
body.cursor-hover #cursor-dot { background: var(--orange); }

/* ─── SCROLLBAR ──────────────────────────────────── */
::-webkit-scrollbar { width:3px; }
::-webkit-scrollbar-track { background:transparent; }
::-webkit-scrollbar-thumb { background:var(--grey-mid); border-radius:2px; }

/* ─── TYPOGRAPHY ─────────────────────────────────── */
.display-xl {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(5rem,12vw,14rem);
  line-height:0.9; letter-spacing:0.01em;
}
.display-lg {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(3rem,7vw,8rem);
  line-height:0.92;
}
.display-md {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(2rem,4vw,4.5rem);
  line-height:0.95;
}
.label-text {
  font-family:'DM Mono',monospace;
  font-size:0.7rem; letter-spacing:0.18em;
  text-transform:uppercase; font-weight:400;
}
.body-text {
  font-family:'Syne',sans-serif;
  font-size:0.95rem; line-height:1.65;
  font-weight:400;
}

/* ─── UTILITY ────────────────────────────────────── */
.container { max-width:1400px; margin:0 auto; padding:0 2.5rem; }
.sr-only { position:absolute; width:1px; height:1px; overflow:hidden; clip:rect(0,0,0,0); }

/* ─── NO LABEL LOGO SVG ──────────────────────────── */
.nl-logo { display:inline-block; }
.nl-logo svg { display:block; }

/* ─── NAVIGATION ─────────────────────────────────── */
#nav {
  position:fixed; top:0; left:0; right:0; z-index:1000;
  padding:1.4rem 2.5rem;
  display:flex; align-items:center; justify-content:space-between;
  transition: background var(--transition), backdrop-filter var(--transition);
  mix-blend-mode:normal;
}
#nav.scrolled {
  background:rgba(244,241,236,0.9);
  backdrop-filter:blur(12px);
  border-bottom:1px solid var(--border);
}
#nav.dark-mode {
  color: var(--text-inv);
}
#nav.dark-mode.scrolled {
  background: rgba(12,12,11,0.88);
  backdrop-filter:blur(12px);
  border-bottom:1px solid rgba(255,255,255,0.08);
}
.nav-logo {
  display:flex; align-items:center; gap:0.6rem;
}
.nav-logo-text {
  font-family:'Bebas Neue',sans-serif;
  font-size:1.5rem; letter-spacing:0.12em;
}
.nav-links {
  display:flex; gap:2.5rem; list-style:none;
}
.nav-links a {
  font-family:'DM Mono',monospace;
  font-size:0.68rem; letter-spacing:0.16em;
  text-transform:uppercase;
  position:relative; padding-bottom:2px;
}
.nav-links a::after {
  content:''; position:absolute; bottom:0; left:0; right:100%;
  height:1px; background:currentColor;
  transition: right var(--transition);
}
.nav-links a:hover::after { right:0; }
.nav-actions {
  display:flex; align-items:center; gap:1.5rem;
}
.nav-actions button, .nav-actions a {
  font-family:'DM Mono',monospace;
  font-size:0.68rem; letter-spacing:0.16em;
  text-transform:uppercase;
  display:flex; align-items:center; gap:0.4rem;
  color: inherit;
}
#cart-btn { position:relative; }
#cart-count {
  position:absolute; top:-8px; right:-10px;
  width:16px; height:16px; border-radius:50%;
  background:var(--orange); color:var(--white);
  font-size:0.6rem; display:flex; align-items:center;
  justify-content:center; font-family:'DM Mono',monospace;
  transform: scale(0); transition: transform 0.2s;
}
#cart-count.visible { transform:scale(1); }
.hamburger { display:none; flex-direction:column; gap:5px; }
.hamburger span { display:block; width:24px; height:1px; background:currentColor; transition:var(--transition); }

/* ─── HERO ───────────────────────────────────────── */
#hero {
  height:100svh; position:relative; overflow:hidden;
  background:var(--bg-dark); color:var(--text-inv);
  display:flex; flex-direction:column; justify-content:flex-end;
}
.hero-bg {
  position:absolute; inset:0;
  background: linear-gradient(135deg, #0C0C0B 0%, #1A1A14 40%, #2D2D1E 100%);
}
.hero-bg::after {
  content:''; position:absolute; inset:0;
  background: radial-gradient(ellipse at 30% 60%, rgba(196,88,32,0.12) 0%, transparent 60%),
              radial-gradient(ellipse at 80% 20%, rgba(35,59,35,0.2) 0%, transparent 50%);
}
.hero-grain {
  position:absolute; inset:0; opacity:0.04;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  background-repeat: repeat;
  background-size:200px;
}
.hero-content {
  position:relative; z-index:2;
  padding:4rem 2.5rem;
  max-width:1400px; margin:0 auto; width:100%;
}
.hero-eyebrow {
  font-family:'DM Mono',monospace;
  font-size:0.68rem; letter-spacing:0.22em;
  text-transform:uppercase; color:var(--grey-mid);
  margin-bottom:1.2rem;
  opacity:0; transform:translateY(20px);
  animation: fadeUp 0.8s var(--transition) 0.3s forwards;
}
.hero-title {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(5.5rem,14vw,15rem);
  line-height:0.88; letter-spacing:0.02em;
  color:var(--text-inv);
  opacity:0; transform:translateY(30px);
  animation: fadeUp 1s var(--transition) 0.5s forwards;
}
.hero-title em { color:var(--orange); font-style:normal; }
.hero-subtitle {
  font-family:'Syne',sans-serif;
  font-size:clamp(0.85rem,1.2vw,1.05rem);
  color:var(--grey-mid); max-width:360px;
  margin-top:1.5rem; line-height:1.7; font-weight:400;
  opacity:0; transform:translateY(20px);
  animation: fadeUp 0.8s var(--transition) 0.9s forwards;
}
.hero-ctas {
  display:flex; gap:1rem; margin-top:2.5rem;
  opacity:0; transform:translateY(20px);
  animation: fadeUp 0.8s var(--transition) 1.1s forwards;
}
.btn-primary {
  font-family:'DM Mono',monospace;
  font-size:0.7rem; letter-spacing:0.18em; text-transform:uppercase;
  padding:1rem 2.5rem;
  background:var(--white); color:var(--bg-dark);
  border:1px solid var(--white);
  transition: var(--transition);
  position:relative; overflow:hidden;
}
.btn-primary::before {
  content:''; position:absolute; inset:0;
  background:var(--orange); transform:translateX(-101%);
  transition: transform var(--transition);
}
.btn-primary:hover::before { transform:translateX(0); }
.btn-primary span { position:relative; z-index:1; }
.btn-primary:hover span { color:var(--white); }
.btn-secondary {
  font-family:'DM Mono',monospace;
  font-size:0.7rem; letter-spacing:0.18em; text-transform:uppercase;
  padding:1rem 2.5rem;
  border:1px solid rgba(255,255,255,0.25);
  color:var(--text-inv);
  transition: var(--transition);
}
.btn-secondary:hover { border-color:var(--white); background:rgba(255,255,255,0.05); }
.hero-scroll-indicator {
  position:absolute; bottom:2.5rem; right:2.5rem; z-index:2;
  display:flex; flex-direction:column; align-items:center; gap:0.5rem;
  opacity:0; animation: fadeIn 1s ease 1.6s forwards;
}
.hero-scroll-indicator span {
  font-family:'DM Mono',monospace;
  font-size:0.6rem; letter-spacing:0.2em;
  text-transform:uppercase; color:var(--grey-mid);
  writing-mode:vertical-rl;
}
.scroll-line {
  width:1px; height:50px; background:var(--grey-dark);
  position:relative; overflow:hidden;
}
.scroll-line::after {
  content:''; position:absolute; top:-100%;
  width:100%; height:100%; background:var(--grey-mid);
  animation: scrollLine 1.8s ease infinite;
}
@keyframes scrollLine { 0%{top:-100%} 100%{top:200%} }
.hero-drop-badge {
  position:absolute; top:50%; right:4rem;
  transform:translateY(-50%);
  z-index:2;
  opacity:0; animation: fadeIn 1s ease 1.3s forwards;
}
.drop-badge-inner {
  width:120px; height:120px; border-radius:50%;
  border:1px solid rgba(255,255,255,0.15);
  display:flex; flex-direction:column;
  align-items:center; justify-content:center;
  gap:2px;
  animation: rotateBadge 20s linear infinite;
  position:relative;
}
@keyframes rotateBadge { from{transform:rotate(0deg)} to{transform:rotate(360deg)} }
.drop-badge-inner .badge-text {
  font-family:'DM Mono',monospace;
  font-size:0.58rem; letter-spacing:0.2em;
  text-transform:uppercase; color:var(--grey-mid);
  animation: rotateBadge 20s linear infinite reverse;
}
.badge-dot { width:4px; height:4px; border-radius:50%; background:var(--orange); }

@keyframes fadeUp {
  to { opacity:1; transform:translateY(0); }
}
@keyframes fadeIn {
  to { opacity:1; }
}

/* ─── TICKER ─────────────────────────────────────── */
.ticker {
  background:var(--bg-dark); color:var(--grey-mid);
  padding:0.8rem 0; overflow:hidden; white-space:nowrap;
  border-top:1px solid rgba(255,255,255,0.05);
}
.ticker-inner {
  display:inline-flex; gap:4rem;
  animation: tickerScroll 30s linear infinite;
}
.ticker-item {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.22em;
  text-transform:uppercase; flex-shrink:0;
}
.ticker-sep { color:var(--orange); }
@keyframes tickerScroll {
  from{transform:translateX(0)} to{transform:translateX(-50%)}
}

/* ─── SECTION SHARED ─────────────────────────────── */
section { position:relative; }
.section-header {
  display:flex; align-items:flex-end;
  justify-content:space-between;
  padding-bottom:1.5rem;
  border-bottom:1px solid var(--border);
  margin-bottom:3rem;
}
.section-label {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.22em;
  text-transform:uppercase; color:var(--text-muted);
  margin-bottom:0.6rem;
}
.section-title {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(2.5rem,5vw,5rem);
  line-height:0.9; letter-spacing:0.02em;
}
.link-arrow {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.18em;
  text-transform:uppercase;
  display:flex; align-items:center; gap:0.6rem;
  padding-bottom:0.4rem;
  border-bottom:1px solid transparent;
  transition:var(--transition);
}
.link-arrow:hover { border-color:var(--text); }
.link-arrow::after { content:'→'; font-size:0.9rem; transition:transform var(--transition); }
.link-arrow:hover::after { transform:translateX(4px); }

/* ─── FEATURED DROP ──────────────────────────────── */
#featured-drop {
  padding:6rem 0;
  background:var(--bg);
}
.drop-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:2px;
  background:var(--border);
}
.drop-main {
  background:var(--bg);
  position:relative; overflow:hidden;
  aspect-ratio:4/5;
}
.drop-main-img {
  width:100%; height:100%; object-fit:cover;
  transition:transform 0.8s cubic-bezier(0.25,0.46,0.45,0.94);
}
.drop-main:hover .drop-main-img { transform:scale(1.04); }
.drop-main-overlay {
  position:absolute; inset:0;
  background:linear-gradient(to top, rgba(12,12,11,0.7) 0%, transparent 50%);
  display:flex; flex-direction:column; justify-content:flex-end;
  padding:2.5rem;
}
.drop-tag {
  display:inline-block;
  font-family:'DM Mono',monospace;
  font-size:0.6rem; letter-spacing:0.2em;
  text-transform:uppercase;
  background:var(--orange); color:var(--white);
  padding:0.3rem 0.7rem; margin-bottom:1rem;
}
.drop-name {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(2.5rem,4vw,4rem);
  color:var(--white); line-height:0.9;
}
.drop-price {
  font-family:'DM Mono',monospace;
  font-size:0.8rem; color:var(--grey-mid);
  margin-top:0.5rem;
}
.drop-sidebar {
  background:var(--bg);
  display:flex; flex-direction:column; gap:2px;
}
.drop-side-item {
  background:var(--bg);
  flex:1; position:relative; overflow:hidden;
  min-height:200px;
}
.drop-side-item:hover .drop-side-img { transform:scale(1.04); }
.drop-side-img {
  width:100%; height:100%; object-fit:cover;
  transition:transform 0.8s cubic-bezier(0.25,0.46,0.45,0.94);
}
.drop-side-overlay {
  position:absolute; inset:0;
  background:linear-gradient(to top, rgba(12,12,11,0.6) 0%, transparent 60%);
  display:flex; flex-direction:column; justify-content:flex-end;
  padding:1.5rem;
}
.drop-side-name {
  font-family:'Bebas Neue',sans-serif;
  font-size:1.8rem; color:var(--white);
}
.drop-side-price {
  font-family:'DM Mono',monospace;
  font-size:0.7rem; color:var(--grey-mid);
}

/* ─── CATEGORIES ─────────────────────────────────── */
#categories {
  padding:6rem 0;
  background:var(--bg-dark);
  color:var(--text-inv);
}
.cat-grid {
  display:grid;
  grid-template-columns:repeat(5,1fr);
  gap:1px; background:rgba(255,255,255,0.06);
}
.cat-item {
  background:var(--bg-dark);
  padding:2.5rem 1.5rem;
  display:flex; flex-direction:column; justify-content:space-between;
  min-height:280px; cursor:none;
  position:relative; overflow:hidden;
  transition:background var(--transition);
}
.cat-item::before {
  content:''; position:absolute; inset:0;
  background:var(--orange); opacity:0;
  transition:opacity var(--transition);
}
.cat-item:hover::before { opacity:0.07; }
.cat-icon {
  width:48px; height:48px; position:relative; z-index:1;
  opacity:0.7; transition:opacity var(--transition);
}
.cat-item:hover .cat-icon { opacity:1; }
.cat-num {
  font-family:'DM Mono',monospace;
  font-size:0.6rem; letter-spacing:0.2em;
  color:rgba(255,255,255,0.3); position:relative; z-index:1;
}
.cat-name {
  font-family:'Bebas Neue',sans-serif;
  font-size:2rem; color:var(--text-inv);
  position:relative; z-index:1;
  transition:letter-spacing var(--transition);
}
.cat-item:hover .cat-name { letter-spacing:0.06em; }
.cat-count {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.15em;
  color:rgba(255,255,255,0.35); position:relative; z-index:1;
}

/* ─── SHOP GRID ──────────────────────────────────── */
#shop {
  padding:6rem 0;
  background:var(--bg);
}
.filters-bar {
  display:flex; gap:0; margin-bottom:3rem;
  border:1px solid var(--border); overflow:hidden;
  width:fit-content;
}
.filter-btn {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.18em;
  text-transform:uppercase;
  padding:0.7rem 1.4rem;
  border-right:1px solid var(--border);
  color:var(--text-muted); transition:var(--transition);
  white-space:nowrap;
}
.filter-btn:last-child { border-right:none; }
.filter-btn.active, .filter-btn:hover {
  background:var(--text); color:var(--text-inv);
}
.product-grid {
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:2px; background:var(--border-light);
}
.product-card {
  background:var(--bg);
  position:relative; overflow:hidden;
  cursor:none;
}
.product-card-img-wrap {
  position:relative; overflow:hidden;
  aspect-ratio:3/4;
  background:var(--grey-light);
}
.product-card-img {
  width:100%; height:100%; object-fit:cover;
  transition:transform 0.7s cubic-bezier(0.25,0.46,0.45,0.94);
}
.product-card:hover .product-card-img { transform:scale(1.05); }
.product-badge {
  position:absolute; top:1rem; left:1rem;
  font-family:'DM Mono',monospace;
  font-size:0.58rem; letter-spacing:0.2em;
  text-transform:uppercase;
  padding:0.25rem 0.6rem;
  z-index:2;
}
.badge-new { background:var(--text); color:var(--text-inv); }
.badge-drop { background:var(--orange); color:var(--white); }
.badge-sold { background:var(--grey-mid); color:var(--white); }
.product-quick-add {
  position:absolute; bottom:0; left:0; right:0;
  background:var(--bg-dark); color:var(--text-inv);
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.18em;
  text-transform:uppercase;
  padding:1rem; text-align:center;
  transform:translateY(100%);
  transition:transform var(--transition);
  z-index:2;
}
.product-card:hover .product-quick-add { transform:translateY(0); }
.product-card-info {
  padding:1.2rem 1rem 1.5rem;
  border-top:1px solid var(--border-light);
}
.product-card-name {
  font-family:'Syne',sans-serif;
  font-size:0.88rem; font-weight:600;
  letter-spacing:0.02em; margin-bottom:0.3rem;
}
.product-card-sub {
  font-family:'DM Mono',monospace;
  font-size:0.62rem; letter-spacing:0.12em;
  color:var(--text-muted); margin-bottom:0.6rem;
}
.product-card-price {
  font-family:'DM Mono',monospace;
  font-size:0.78rem; letter-spacing:0.08em;
  font-weight:400;
}
.product-swatches {
  display:flex; gap:4px; margin-top:0.6rem;
}
.swatch {
  width:14px; height:14px; border-radius:50%;
  border:1px solid transparent;
  transition:transform 0.15s;
  cursor:none;
}
.swatch:hover { transform:scale(1.2); }
.swatch.active { border-color:var(--text); }

/* ─── CAP SPOTLIGHT ──────────────────────────────── */
#cap-spotlight {
  padding:8rem 0;
  background:var(--olive);
  color:var(--text-inv);
  overflow:hidden;
}
.cap-split {
  display:grid; grid-template-columns:1fr 1fr;
  gap:6rem; align-items:center;
}
.cap-text-side {}
.cap-label {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.25em;
  text-transform:uppercase;
  color:rgba(244,241,236,0.45);
  margin-bottom:1.5rem;
}
.cap-headline {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(4rem,8vw,9rem);
  line-height:0.88; color:var(--text-inv);
}
.cap-headline em { color:var(--orange); font-style:normal; }
.cap-desc {
  font-family:'Syne',sans-serif;
  font-size:0.95rem; line-height:1.7;
  color:rgba(244,241,236,0.6);
  max-width:420px; margin-top:2rem;
}
.cap-features {
  margin-top:2.5rem;
  display:flex; flex-direction:column; gap:0.8rem;
}
.cap-feature {
  display:flex; align-items:center; gap:1rem;
  font-family:'DM Mono',monospace;
  font-size:0.7rem; letter-spacing:0.12em;
  text-transform:uppercase;
  color:rgba(244,241,236,0.55);
}
.cap-feature-dot {
  width:4px; height:4px; border-radius:50%;
  background:var(--orange); flex-shrink:0;
}
.cap-cta {
  display:inline-flex; align-items:center; gap:0.8rem;
  margin-top:3rem;
  font-family:'DM Mono',monospace;
  font-size:0.7rem; letter-spacing:0.18em;
  text-transform:uppercase;
  color:var(--text-inv);
  padding:1rem 2.5rem;
  border:1px solid rgba(244,241,236,0.3);
  transition:var(--transition);
}
.cap-cta:hover { border-color:var(--orange); background:rgba(196,88,32,0.15); }
.cap-cta::after { content:'→'; transition:transform var(--transition); }
.cap-cta:hover::after { transform:translateX(6px); }
.cap-visual-side {
  position:relative;
}
.cap-main-img {
  width:100%; aspect-ratio:4/5; object-fit:cover;
  position:relative; z-index:1;
}
.cap-float-card {
  position:absolute; bottom:-2rem; left:-3rem; z-index:2;
  background:var(--bg-dark);
  padding:1.5rem;
  width:180px;
}
.cap-float-label {
  font-family:'DM Mono',monospace;
  font-size:0.58rem; letter-spacing:0.2em;
  text-transform:uppercase; color:var(--text-muted);
  margin-bottom:0.3rem;
}
.cap-float-val {
  font-family:'Bebas Neue',sans-serif;
  font-size:2rem; color:var(--white); line-height:1;
}
.cap-logo-watermark {
  position:absolute; top:2rem; right:2rem; z-index:2;
  opacity:0.15;
}

/* ─── BRAND STORY ────────────────────────────────── */
#brand-story {
  padding:10rem 0;
  background:var(--bg-dark);
  color:var(--text-inv);
}
.brand-inner {
  display:grid; grid-template-columns:1fr 2fr;
  gap:6rem;
}
.brand-sidebar {}
.brand-sidebar .section-label { color:rgba(255,255,255,0.3); }
.brand-sidebar-title {
  font-family:'Bebas Neue',sans-serif;
  font-size:1.2rem; letter-spacing:0.12em;
  margin-top:0.5rem;
}
.brand-main {}
.brand-manifesto {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(2.8rem,5vw,5.5rem);
  line-height:0.92; color:var(--text-inv);
  margin-bottom:3rem;
}
.brand-manifesto em { color:var(--orange); font-style:normal; }
.brand-body {
  font-family:'Syne',sans-serif;
  font-size:1rem; line-height:1.8;
  color:rgba(244,241,236,0.6);
  max-width:620px; margin-bottom:2rem;
}
.brand-stats {
  display:grid; grid-template-columns:repeat(3,1fr);
  gap:2px; background:rgba(255,255,255,0.05);
  margin-top:4rem;
}
.brand-stat {
  background:var(--bg-dark);
  padding:2rem 1.5rem;
  border-right:none;
}
.brand-stat-num {
  font-family:'Bebas Neue',sans-serif;
  font-size:3.5rem; color:var(--orange);
  line-height:1; margin-bottom:0.4rem;
}
.brand-stat-label {
  font-family:'DM Mono',monospace;
  font-size:0.62rem; letter-spacing:0.18em;
  text-transform:uppercase;
  color:rgba(255,255,255,0.35);
}
.brand-logo-full {
  display:flex; align-items:center; gap:1.5rem;
  margin-bottom:2rem;
}
.brand-logo-desc {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.12em;
  color:rgba(255,255,255,0.35); line-height:1.8;
  max-width:280px;
}

/* ─── SIZING TABLE ───────────────────────────────── */
#sizing {
  padding:6rem 0;
  background: var(--grey-light);
}
.sizing-tabs {
  display:flex; gap:0;
  border:1px solid var(--border);
  width:fit-content; margin-bottom:2.5rem; overflow:hidden;
}
.sizing-tab {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.18em;
  text-transform:uppercase;
  padding:0.7rem 1.5rem;
  border-right:1px solid var(--border);
  color:var(--text-muted); transition:var(--transition);
  cursor:none;
}
.sizing-tab:last-child { border-right:none; }
.sizing-tab.active { background:var(--text); color:var(--text-inv); }
.sizing-table-wrap { overflow-x:auto; }
.sizing-table {
  width:100%; border-collapse:collapse;
  font-family:'DM Mono',monospace; font-size:0.72rem;
  letter-spacing:0.08em;
}
.sizing-table th {
  font-size:0.6rem; letter-spacing:0.2em;
  text-transform:uppercase; text-align:left;
  padding:1rem 1.5rem; border-bottom:1px solid var(--border);
  color:var(--text-muted); font-weight:400;
}
.sizing-table td {
  padding:1rem 1.5rem; border-bottom:1px solid var(--border-light);
  transition:background var(--transition-fast);
}
.sizing-table tr:hover td { background:rgba(12,12,11,0.03); }
.sizing-note {
  font-family:'DM Mono',monospace;
  font-size:0.62rem; letter-spacing:0.1em;
  color:var(--text-muted); margin-top:1.2rem;
  font-style:italic;
}

/* ─── NEWSLETTER ─────────────────────────────────── */
#newsletter {
  padding:6rem 0;
  background:var(--navy);
  color:var(--text-inv);
}
.newsletter-inner {
  display:grid; grid-template-columns:1fr 1fr;
  gap:4rem; align-items:center;
}
.newsletter-title {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(3rem,5vw,5rem);
  line-height:0.9; margin-bottom:1rem;
}
.newsletter-subtitle {
  font-family:'DM Mono',monospace;
  font-size:0.68rem; letter-spacing:0.15em;
  color:rgba(244,241,236,0.4); text-transform:uppercase;
}
.newsletter-form {
  display:flex; border:1px solid rgba(244,241,236,0.2);
}
.newsletter-input {
  flex:1; background:transparent;
  border:none; outline:none;
  font-family:'DM Mono',monospace;
  font-size:0.75rem; letter-spacing:0.1em;
  color:var(--text-inv); padding:1.2rem 1.5rem;
}
.newsletter-input::placeholder { color:rgba(244,241,236,0.3); }
.newsletter-submit {
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.18em;
  text-transform:uppercase;
  padding:1.2rem 2rem;
  background:var(--orange); color:var(--white);
  border:none; transition:var(--transition);
  cursor:none;
}
.newsletter-submit:hover { background:var(--white); color:var(--bg-dark); }

/* ─── FOOTER ─────────────────────────────────────── */
footer {
  background:var(--bg-dark); color:var(--text-inv);
  padding:5rem 0 2rem;
  border-top:1px solid rgba(255,255,255,0.05);
}
.footer-grid {
  display:grid; grid-template-columns:2fr 1fr 1fr 1fr;
  gap:4rem; margin-bottom:4rem;
}
.footer-brand p {
  font-family:'DM Mono',monospace;
  font-size:0.68rem; letter-spacing:0.1em;
  color:rgba(255,255,255,0.35); line-height:1.8;
  max-width:280px; margin-top:1.5rem;
}
.footer-col-title {
  font-family:'DM Mono',monospace;
  font-size:0.6rem; letter-spacing:0.25em;
  text-transform:uppercase;
  color:rgba(255,255,255,0.3); margin-bottom:1.5rem;
}
.footer-links { list-style:none; }
.footer-links li {
  margin-bottom:0.7rem;
}
.footer-links a {
  font-family:'Syne',sans-serif;
  font-size:0.88rem; color:rgba(255,255,255,0.6);
  transition:color var(--transition-fast);
}
.footer-links a:hover { color:var(--white); }
.footer-bottom {
  border-top:1px solid rgba(255,255,255,0.06);
  padding-top:2rem;
  display:flex; justify-content:space-between; align-items:center;
}
.footer-copy {
  font-family:'DM Mono',monospace;
  font-size:0.62rem; letter-spacing:0.12em;
  color:rgba(255,255,255,0.2); text-transform:uppercase;
}
.footer-socials {
  display:flex; gap:1.5rem;
}
.footer-socials a {
  font-family:'DM Mono',monospace;
  font-size:0.62rem; letter-spacing:0.15em;
  text-transform:uppercase;
  color:rgba(255,255,255,0.35);
  transition:color var(--transition-fast);
}
.footer-socials a:hover { color:var(--white); }

/* ─── CART SIDEBAR ───────────────────────────────── */
#cart-overlay {
  position:fixed; inset:0; z-index:2000;
  background:rgba(12,12,11,0); pointer-events:none;
  transition:background 0.4s;
}
#cart-overlay.open {
  background:rgba(12,12,11,0.5); pointer-events:all;
}
#cart-sidebar {
  position:fixed; top:0; right:0; bottom:0; z-index:2001;
  width:min(480px, 95vw);
  background:var(--white);
  transform:translateX(100%);
  transition:transform 0.45s cubic-bezier(0.25,0.46,0.45,0.94);
  display:flex; flex-direction:column;
}
#cart-sidebar.open { transform:translateX(0); }
.cart-header {
  padding:2rem 2rem 1.5rem;
  border-bottom:1px solid var(--border);
  display:flex; justify-content:space-between; align-items:center;
}
.cart-title {
  font-family:'Bebas Neue',sans-serif;
  font-size:2rem; letter-spacing:0.05em;
}
.cart-close {
  width:36px; height:36px;
  display:flex; align-items:center; justify-content:center;
  border:1px solid var(--border);
  font-size:1.2rem; cursor:none;
  transition:var(--transition);
}
.cart-close:hover { background:var(--text); color:var(--text-inv); }
.cart-items { flex:1; overflow-y:auto; padding:1.5rem 2rem; }
.cart-empty {
  display:flex; flex-direction:column; align-items:center;
  justify-content:center; height:100%; gap:1rem;
  color:var(--text-muted);
}
.cart-empty svg { opacity:0.2; }
.cart-empty p {
  font-family:'DM Mono',monospace;
  font-size:0.7rem; letter-spacing:0.15em;
  text-transform:uppercase;
}
.cart-item {
  display:grid; grid-template-columns:80px 1fr auto;
  gap:1rem; padding:1.2rem 0;
  border-bottom:1px solid var(--border-light);
}
.cart-item-img {
  width:80px; height:96px; object-fit:cover; background:var(--grey-light);
}
.cart-item-name {
  font-family:'Syne',sans-serif;
  font-size:0.85rem; font-weight:600; margin-bottom:0.25rem;
}
.cart-item-meta {
  font-family:'DM Mono',monospace;
  font-size:0.62rem; letter-spacing:0.1em;
  color:var(--text-muted); margin-bottom:0.5rem;
}
.cart-item-qty {
  display:flex; align-items:center; gap:0.6rem;
}
.qty-btn {
  width:24px; height:24px; border:1px solid var(--border);
  display:flex; align-items:center; justify-content:center;
  font-size:0.8rem; cursor:none; transition:var(--transition-fast);
}
.qty-btn:hover { background:var(--text); color:var(--text-inv); }
.qty-val {
  font-family:'DM Mono',monospace;
  font-size:0.75rem; min-width:20px; text-align:center;
}
.cart-item-price {
  font-family:'DM Mono',monospace;
  font-size:0.8rem; letter-spacing:0.05em; align-self:start;
}
.cart-footer {
  padding:1.5rem 2rem 2rem;
  border-top:1px solid var(--border);
}
.cart-subtotal {
  display:flex; justify-content:space-between;
  font-family:'DM Mono',monospace;
  font-size:0.75rem; letter-spacing:0.1em;
  text-transform:uppercase; margin-bottom:1.2rem;
}
.cart-subtotal strong {
  font-family:'Bebas Neue',sans-serif;
  font-size:1.3rem; font-weight:400;
}
.cart-checkout {
  width:100%; padding:1.2rem;
  background:var(--text); color:var(--text-inv);
  font-family:'DM Mono',monospace;
  font-size:0.72rem; letter-spacing:0.2em;
  text-transform:uppercase; cursor:none;
  transition:var(--transition);
}
.cart-checkout:hover { background:var(--orange); }
.cart-note {
  font-family:'DM Mono',monospace;
  font-size:0.58rem; letter-spacing:0.1em;
  text-transform:uppercase; color:var(--text-muted);
  text-align:center; margin-top:1rem;
}

/* ─── PRODUCT MODAL ──────────────────────────────── */
#modal-overlay {
  position:fixed; inset:0; z-index:3000;
  background:rgba(12,12,11,0); pointer-events:none;
  transition:background 0.4s;
}
#modal-overlay.open {
  background:rgba(12,12,11,0.65); pointer-events:all;
}
#product-modal {
  position:fixed; top:50%; left:50%; z-index:3001;
  transform:translate(-50%,-48%); opacity:0; pointer-events:none;
  width:min(960px, 95vw); max-height:90vh;
  background:var(--white);
  overflow-y:auto;
  transition:transform 0.45s cubic-bezier(0.25,0.46,0.45,0.94), opacity 0.3s;
}
#product-modal.open {
  transform:translate(-50%,-50%); opacity:1; pointer-events:all;
}
.modal-inner {
  display:grid; grid-template-columns:1fr 1fr;
}
.modal-gallery {
  position:relative; background:var(--grey-light);
  aspect-ratio:3/4;
}
.modal-gallery-img {
  width:100%; height:100%; object-fit:cover;
}
.modal-gallery-thumbs {
  position:absolute; bottom:1rem; left:1rem;
  display:flex; flex-direction:column; gap:6px;
}
.modal-thumb {
  width:48px; height:60px; object-fit:cover;
  opacity:0.55; cursor:none;
  border:1px solid transparent;
  transition:var(--transition-fast);
}
.modal-thumb.active, .modal-thumb:hover { opacity:1; border-color:var(--text); }
.modal-info {
  padding:3rem;
  display:flex; flex-direction:column;
}
.modal-tag {
  font-family:'DM Mono',monospace;
  font-size:0.62rem; letter-spacing:0.2em;
  text-transform:uppercase; color:var(--text-muted);
  margin-bottom:0.8rem;
}
.modal-name {
  font-family:'Bebas Neue',sans-serif;
  font-size:2.8rem; line-height:0.9; margin-bottom:0.8rem;
}
.modal-price {
  font-family:'DM Mono',monospace;
  font-size:1.1rem; letter-spacing:0.05em;
  margin-bottom:2rem;
}
.modal-size-label {
  font-family:'DM Mono',monospace;
  font-size:0.6rem; letter-spacing:0.2em;
  text-transform:uppercase; color:var(--text-muted);
  margin-bottom:0.8rem; display:flex;
  justify-content:space-between;
}
.size-guide-link {
  color:var(--text-muted); text-decoration:underline;
  cursor:none;
}
.size-options {
  display:flex; gap:6px; flex-wrap:wrap; margin-bottom:1.5rem;
}
.size-btn {
  width:44px; height:44px;
  border:1px solid var(--border);
  font-family:'DM Mono',monospace;
  font-size:0.68rem; letter-spacing:0.08em;
  transition:var(--transition-fast); cursor:none;
  display:flex; align-items:center; justify-content:center;
}
.size-btn.active, .size-btn:hover { background:var(--text); color:var(--text-inv); border-color:var(--text); }
.size-btn.sold-out {
  color:var(--grey-mid); cursor:not-allowed;
  text-decoration:line-through;
}
.color-label {
  font-family:'DM Mono',monospace;
  font-size:0.6rem; letter-spacing:0.2em;
  text-transform:uppercase; color:var(--text-muted);
  margin-bottom:0.8rem;
}
.color-options {
  display:flex; gap:8px; margin-bottom:2rem;
}
.color-swatch-lg {
  width:28px; height:28px; border-radius:50%;
  border:2px solid transparent; cursor:none;
  transition:transform 0.15s, border-color 0.15s;
}
.color-swatch-lg.active, .color-swatch-lg:hover {
  border-color:var(--text); transform:scale(1.1);
}
.modal-add-btn {
  width:100%; padding:1.2rem;
  background:var(--text); color:var(--text-inv);
  font-family:'DM Mono',monospace;
  font-size:0.72rem; letter-spacing:0.2em;
  text-transform:uppercase; cursor:none;
  transition:var(--transition); margin-bottom:0.8rem;
}
.modal-add-btn:hover { background:var(--orange); }
.modal-details { margin-top:1.5rem; }
.modal-details-toggle {
  width:100%; display:flex; justify-content:space-between; align-items:center;
  font-family:'DM Mono',monospace;
  font-size:0.65rem; letter-spacing:0.18em;
  text-transform:uppercase;
  padding:0.8rem 0; border-top:1px solid var(--border);
  cursor:none;
}
.modal-details-toggle::after { content:'+'; font-size:1.1rem; }
.modal-details-toggle.open::after { content:'−'; }
.modal-details-content {
  font-family:'DM Mono',monospace;
  font-size:0.68rem; letter-spacing:0.08em;
  line-height:1.9; color:var(--text-muted);
  padding:1rem 0; display:none;
}
.modal-details-content.open { display:block; }
.modal-close {
  position:absolute; top:1.5rem; right:1.5rem;
  width:40px; height:40px;
  display:flex; align-items:center; justify-content:center;
  background:var(--white); cursor:none; z-index:10;
  border:1px solid var(--border); font-size:1.1rem;
  transition:var(--transition);
}
.modal-close:hover { background:var(--text); color:var(--text-inv); }

/* ─── NO LABEL LOGO ──────────────────────────────── */
.nl-circle-logo {
  display:inline-flex; align-items:center; justify-content:center;
}

/* ─── SCROLL ANIMATIONS ──────────────────────────── */
.reveal {
  opacity:0; transform:translateY(40px);
  transition:opacity 0.8s var(--transition), transform 0.8s var(--transition);
}
.reveal.visible { opacity:1; transform:translateY(0); }
.reveal-delay-1 { transition-delay:0.1s; }
.reveal-delay-2 { transition-delay:0.2s; }
.reveal-delay-3 { transition-delay:0.3s; }
.reveal-delay-4 { transition-delay:0.4s; }

/* ─── MOBILE MENU ────────────────────────────────── */
#mobile-menu {
  position:fixed; inset:0; z-index:1500;
  background:var(--bg-dark); color:var(--text-inv);
  transform:translateY(-100%); transition:transform 0.5s cubic-bezier(0.25,0.46,0.45,0.94);
  padding:5rem 2.5rem 3rem;
  display:flex; flex-direction:column; justify-content:space-between;
}
#mobile-menu.open { transform:translateY(0); }
.mobile-nav-links { list-style:none; }
.mobile-nav-links li { border-bottom:1px solid rgba(255,255,255,0.07); }
.mobile-nav-links a {
  font-family:'Bebas Neue',sans-serif;
  font-size:clamp(3rem,8vw,5rem);
  display:block; padding:0.6rem 0;
  letter-spacing:0.04em;
  transition:color var(--transition-fast);
}
.mobile-nav-links a:hover { color:var(--orange); }

/* ─── RESPONSIVE ─────────────────────────────────── */
@media (max-width:1024px) {
  .product-grid { grid-template-columns:repeat(3,1fr); }
  .cat-grid { grid-template-columns:repeat(3,1fr); }
  .drop-grid { grid-template-columns:1fr; }
  .drop-sidebar { flex-direction:row; }
  .footer-grid { grid-template-columns:1fr 1fr; gap:3rem; }
  .brand-inner { grid-template-columns:1fr; gap:3rem; }
}
@media (max-width:768px) {
  .container { padding:0 1.5rem; }
  .nav-links { display:none; }
  .hamburger { display:flex; }
  .product-grid { grid-template-columns:repeat(2,1fr); }
  .cat-grid { grid-template-columns:repeat(2,1fr); }
  .cap-split { grid-template-columns:1fr; }
  .cap-visual-side { display:none; }
  .newsletter-inner { grid-template-columns:1fr; }
  .modal-inner { grid-template-columns:1fr; }
  .modal-gallery { aspect-ratio:4/3; }
  .brand-stats { grid-template-columns:1fr; }
  .sizing-table th:nth-child(n+5), .sizing-table td:nth-child(n+5) { display:none; }
  .footer-grid { grid-template-columns:1fr; }
  .hero-drop-badge { display:none; }
}
@media (max-width:480px) {
  .product-grid { grid-template-columns:1fr 1fr; gap:1px; }
  .filters-bar { overflow-x:auto; }
}
</style>
</head>
<body>

<!-- ─── CURSOR ─────────────────────────────── -->
<div id="cursor">
  <div id="cursor-dot"></div>
  <div id="cursor-ring"></div>
</div>

<!-- ─── NAVIGATION ────────────────────────── -->
<nav id="nav">
  <div class="nav-logo">
    <!-- NO LABEL Logo -->
    <svg class="nl-logo" width="28" height="28" viewBox="0 0 28 28" fill="none" xmlns="http://www.w3.org/2000/svg">
      <circle cx="14" cy="14" r="13" stroke="currentColor" stroke-width="1.5"/>
      <line x1="4.5" y1="23.5" x2="23.5" y2="4.5" stroke="currentColor" stroke-width="1.5"/>
      <text x="14" y="17" text-anchor="middle" font-family="DM Mono, monospace" font-size="5" fill="currentColor" opacity="0.55" letter-spacing="0.5">label</text>
    </svg>
    <span class="nav-logo-text">NO LABEL</span>
  </div>
  <ul class="nav-links">
    <li><a href="#shop">Shop</a></li>
    <li><a href="#cap-spotlight">Caps</a></li>
    <li><a href="#featured-drop">Drops</a></li>
    <li><a href="#brand-story">Brand</a></li>
    <li><a href="#sizing">Sizing</a></li>
  </ul>
  <div class="nav-actions">
    <a href="#" onclick="return false">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="11" cy="11" r="7"/><path d="m21 21-4.35-4.35"/></svg>
    </a>
    <button id="cart-btn" onclick="toggleCart()">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
      CART
      <span id="cart-count">0</span>
    </button>
    <button class="hamburger" id="hamburger-btn" onclick="toggleMobileMenu()">
      <span></span><span></span><span></span>
    </button>
  </div>
</nav>

<!-- ─── MOBILE MENU ────────────────────────── -->
<div id="mobile-menu">
  <ul class="mobile-nav-links">
    <li><a href="#shop" onclick="toggleMobileMenu()">Shop</a></li>
    <li><a href="#cap-spotlight" onclick="toggleMobileMenu()">Caps</a></li>
    <li><a href="#featured-drop" onclick="toggleMobileMenu()">Drops</a></li>
    <li><a href="#brand-story" onclick="toggleMobileMenu()">Brand</a></li>
    <li><a href="#sizing" onclick="toggleMobileMenu()">Sizing</a></li>
  </ul>
  <div>
    <p class="label-text" style="color:rgba(255,255,255,0.25);margin-bottom:1rem;">NO LABEL — EST. MMXXIV</p>
  </div>
</div>

<!-- ─── HERO ───────────────────────────────── -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grain"></div>

  <div class="hero-drop-badge">
    <div class="drop-badge-inner">
      <span class="badge-dot"></span>
      <span class="badge-text">DROP 001</span>
      <span class="badge-text">AVAILABLE</span>
      <span class="badge-dot"></span>
      <span class="badge-text">NOW</span>
    </div>
  </div>

  <div class="hero-content container" style="padding-left:2.5rem;padding-right:2.5rem;max-width:100%">
    <p class="hero-eyebrow">Collection 001 — Now Available</p>
    <h1 class="hero-title">
      NO<br><em>LABEL</em>
    </h1>
    <p class="hero-subtitle">
      Anti-hype. Anti-logo. Every piece carries only one mark — the mark of nothing.
      That's the point.
    </p>
    <div class="hero-ctas">
      <button class="btn-primary" onclick="document.getElementById('shop').scrollIntoView({behavior:'smooth'})">
        <span>Shop The Drop</span>
      </button>
      <button class="btn-secondary" onclick="document.getElementById('brand-story').scrollIntoView({behavior:'smooth'})">
        Our Philosophy
      </button>
    </div>
  </div>

  <div class="hero-scroll-indicator">
    <span>Scroll</span>
    <div class="scroll-line"></div>
  </div>
</section>

<!-- ─── TICKER ─────────────────────────────── -->
<div class="ticker">
  <div class="ticker-inner" id="ticker-inner">
    <span class="ticker-item">NO LABEL</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">DROP 001</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Anti-Brand. Anti-Hype.</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Fitted Caps</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Worldwide Shipping</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">NO LABEL</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">DROP 001</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Anti-Brand. Anti-Hype.</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Fitted Caps</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Worldwide Shipping</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">NO LABEL</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">DROP 001</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Anti-Brand. Anti-Hype.</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Fitted Caps</span>
    <span class="ticker-sep">◆</span>
    <span class="ticker-item">Worldwide Shipping</span>
    <span class="ticker-sep">◆</span>
  </div>
</div>

<!-- ─── FEATURED DROP ─────────────────────── -->
<section id="featured-drop" style="padding:6rem 0;">
  <div class="container">
    <div class="section-header reveal">
      <div>
        <p class="section-label">Featured</p>
        <h2 class="section-title">Drop 001</h2>
      </div>
      <a href="#shop" class="link-arrow">View All Pieces</a>
    </div>
    <div class="drop-grid reveal">
      <div class="drop-main" onclick="openProduct('cap-001')">
        <div style="width:100%;height:100%;background:linear-gradient(135deg,#1a1a14 0%,#2d2d1e 50%,#3d3d28 100%);display:flex;align-items:center;justify-content:center;">
          <svg width="140" height="140" viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
            <!-- Cap silhouette -->
            <ellipse cx="70" cy="95" rx="60" ry="12" fill="rgba(255,255,255,0.04)"/>
            <path d="M20 85 Q70 40 120 85" stroke="rgba(255,255,255,0.15)" stroke-width="1" fill="none"/>
            <rect x="15" y="83" width="110" height="8" rx="2" fill="rgba(255,255,255,0.08)"/>
            <path d="M25 83 Q70 42 115 83 Q115 60 70 48 Q25 60 25 83Z" fill="rgba(255,255,255,0.07)"/>
            <!-- NL logo on cap -->
            <circle cx="70" cy="68" r="14" stroke="rgba(255,255,255,0.5)" stroke-width="1.2"/>
            <line x1="59" y1="79" x2="81" y2="57" stroke="rgba(255,255,255,0.5)" stroke-width="1.2"/>
            <text x="70" y="72" text-anchor="middle" font-family="monospace" font-size="6" fill="rgba(255,255,255,0.45)" letter-spacing="1">label</text>
            <!-- Brim -->
            <path d="M15 91 Q70 85 125 91" stroke="rgba(255,255,255,0.12)" stroke-width="1.5" fill="none"/>
          </svg>
        </div>
        <div class="drop-main-overlay">
          <span class="drop-tag">Drop 001 — Hero</span>
          <div class="drop-name">FITTED<br>CAP 001</div>
          <div class="drop-price">€85 — £72 — $95</div>
        </div>
      </div>
      <div class="drop-sidebar">
        <div class="drop-side-item" onclick="openProduct('tee-001')">
          <div style="width:100%;height:100%;background:linear-gradient(135deg,#1a1a14,#2a2a1e);display:flex;align-items:center;justify-content:center;">
            <svg width="80" height="80" viewBox="0 0 80 80" fill="none">
              <!-- Tee silhouette -->
              <path d="M20 15 L5 30 L18 35 L18 65 L62 65 L62 35 L75 30 L60 15 L50 20 Q40 25 30 20Z" fill="rgba(255,255,255,0.06)" stroke="rgba(255,255,255,0.2)" stroke-width="1"/>
              <circle cx="40" cy="42" r="9" stroke="rgba(255,255,255,0.45)" stroke-width="1"/>
              <line x1="33" y1="49" x2="47" y2="35" stroke="rgba(255,255,255,0.45)" stroke-width="1"/>
              <text x="40" y="45" text-anchor="middle" font-family="monospace" font-size="4" fill="rgba(255,255,255,0.4)" letter-spacing="0.5">label</text>
            </svg>
          </div>
          <div class="drop-side-overlay">
            <div class="drop-side-name">NL OVERSIZED TEE</div>
            <div class="drop-side-price">€55 — $65</div>
          </div>
        </div>
        <div class="drop-side-item" onclick="openProduct('hoodie-001')">
          <div style="width:100%;height:100%;background:linear-gradient(135deg,#233b23,#1a2a1a);display:flex;align-items:center;justify-content:center;">
            <svg width="80" height="80" viewBox="0 0 80 80" fill="none">
              <!-- Hoodie silhouette -->
              <path d="M20 20 Q30 10 40 12 Q50 10 60 20 L72 32 L60 38 L60 68 L20 68 L20 38 L8 32Z" fill="rgba(255,255,255,0.05)" stroke="rgba(255,255,255,0.18)" stroke-width="1"/>
              <path d="M30 12 Q40 18 50 12 Q48 20 40 22 Q32 20 30 12Z" fill="rgba(255,255,255,0.08)"/>
              <circle cx="40" cy="46" r="9" stroke="rgba(255,255,255,0.45)" stroke-width="1"/>
              <line x1="33" y1="53" x2="47" y2="39" stroke="rgba(255,255,255,0.45)" stroke-width="1"/>
              <text x="40" y="49" text-anchor="middle" font-family="monospace" font-size="4" fill="rgba(255,255,255,0.4)" letter-spacing="0.5">label</text>
            </svg>
          </div>
          <div class="drop-side-overlay">
            <div class="drop-side-name">TACTICAL HOODIE</div>
            <div class="drop-side-price">€120 — $140</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── CATEGORIES ─────────────────────────── -->
<section id="categories" style="padding:6rem 0;background:var(--bg-dark);color:var(--text-inv);">
  <div class="container">
    <div class="section-header reveal" style="border-color:rgba(255,255,255,0.08);">
      <div>
        <p class="section-label" style="color:rgba(255,255,255,0.3);">Browse</p>
        <h2 class="section-title" style="color:var(--text-inv);">Categories</h2>
      </div>
      <a href="#shop" class="link-arrow" style="color:var(--text-inv);">View All</a>
    </div>
    <div class="cat-grid reveal">
      <div class="cat-item" onclick="filterProducts('caps')">
        <div>
          <svg class="cat-icon" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M8 36 Q24 18 40 36" stroke="currentColor" stroke-width="1.5" fill="none"/>
            <rect x="6" y="34" width="36" height="5" rx="1" fill="none" stroke="currentColor" stroke-width="1.2"/>
            <path d="M10 34 Q24 19 38 34 Q38 24 24 20 Q10 24 10 34Z" fill="currentColor" fill-opacity="0.1" stroke="currentColor" stroke-width="1.2"/>
            <circle cx="24" cy="27" r="5" stroke="currentColor" stroke-width="1"/>
            <line x1="19.5" y1="31.5" x2="28.5" y2="22.5" stroke="currentColor" stroke-width="1"/>
          </svg>
        </div>
        <div>
          <div class="cat-num">01</div>
          <div class="cat-name">Caps</div>
          <div class="cat-count">6 pieces</div>
        </div>
      </div>
      <div class="cat-item" onclick="filterProducts('tees')">
        <div>
          <svg class="cat-icon" viewBox="0 0 48 48" fill="none">
            <path d="M14 8 L4 18 L12 22 L12 40 L36 40 L36 22 L44 18 L34 8 L29 11 Q24 14 19 11Z" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="1.2"/>
            <circle cx="24" cy="26" r="5" stroke="currentColor" stroke-width="1"/>
            <line x1="19.5" y1="30.5" x2="28.5" y2="21.5" stroke="currentColor" stroke-width="1"/>
          </svg>
        </div>
        <div>
          <div class="cat-num">02</div>
          <div class="cat-name">Tees</div>
          <div class="cat-count">8 pieces</div>
        </div>
      </div>
      <div class="cat-item" onclick="filterProducts('hoodies')">
        <div>
          <svg class="cat-icon" viewBox="0 0 48 48" fill="none">
            <path d="M14 12 Q24 7 34 12 L44 20 L36 24 L36 42 L12 42 L12 24 L4 20Z" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="1.2"/>
            <path d="M18 8 Q24 12 30 8 Q28 14 24 15 Q20 14 18 8Z" fill="currentColor" fill-opacity="0.15"/>
            <circle cx="24" cy="30" r="5" stroke="currentColor" stroke-width="1"/>
            <line x1="19.5" y1="34.5" x2="28.5" y2="25.5" stroke="currentColor" stroke-width="1"/>
          </svg>
        </div>
        <div>
          <div class="cat-num">03</div>
          <div class="cat-name">Hoodies</div>
          <div class="cat-count">5 pieces</div>
        </div>
      </div>
      <div class="cat-item" onclick="filterProducts('sweats')">
        <div>
          <svg class="cat-icon" viewBox="0 0 48 48" fill="none">
            <path d="M12 10 L8 22 L14 22 L14 40 L34 40 L34 22 L40 22 L36 10 Q24 14 12 10Z" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="1.2"/>
            <circle cx="24" cy="28" r="5" stroke="currentColor" stroke-width="1"/>
            <line x1="19.5" y1="32.5" x2="28.5" y2="23.5" stroke="currentColor" stroke-width="1"/>
          </svg>
        </div>
        <div>
          <div class="cat-num">04</div>
          <div class="cat-name">Sweats</div>
          <div class="cat-count">4 pieces</div>
        </div>
      </div>
      <div class="cat-item" onclick="filterProducts('jeans')">
        <div>
          <svg class="cat-icon" viewBox="0 0 48 48" fill="none">
            <path d="M14 8 L10 28 L10 42 L20 42 L24 28 L28 42 L38 42 L38 28 L34 8Z" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-width="1.2"/>
            <line x1="14" y1="8" x2="34" y2="8" stroke="currentColor" stroke-width="1.2"/>
            <circle cx="24" cy="18" r="4" stroke="currentColor" stroke-width="1"/>
            <line x1="20.5" y1="21.5" x2="27.5" y2="14.5" stroke="currentColor" stroke-width="1"/>
          </svg>
        </div>
        <div>
          <div class="cat-num">05</div>
          <div class="cat-name">Jeans</div>
          <div class="cat-count">3 pieces</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── SHOP GRID ──────────────────────────── -->
<section id="shop" style="padding:6rem 0;">
  <div class="container">
    <div class="section-header reveal">
      <div>
        <p class="section-label">All Products</p>
        <h2 class="section-title">The Collection</h2>
      </div>
      <div style="display:flex;align-items:center;gap:1rem;">
        <span class="label-text" style="color:var(--text-muted);" id="product-count">26 pieces</span>
      </div>
    </div>
    <div class="filters-bar reveal" id="filters-bar">
      <button class="filter-btn active" onclick="filterProducts('all')">All</button>
      <button class="filter-btn" onclick="filterProducts('caps')">Caps</button>
      <button class="filter-btn" onclick="filterProducts('tees')">Tees</button>
      <button class="filter-btn" onclick="filterProducts('hoodies')">Hoodies</button>
      <button class="filter-btn" onclick="filterProducts('sweats')">Sweats</button>
      <button class="filter-btn" onclick="filterProducts('jeans')">Jeans</button>
    </div>
    <div class="product-grid" id="product-grid">
      <!-- Generated by JS -->
    </div>
  </div>
</section>

<!-- ─── CAP SPOTLIGHT ──────────────────────── -->
<section id="cap-spotlight" style="padding:8rem 0;background:var(--olive);color:var(--text-inv);">
  <div class="container">
    <div class="cap-split">
      <div class="cap-text-side reveal">
        <p class="cap-label">Signature Piece</p>
        <h2 class="cap-headline">
          THE<br>FITTED<br><em>CAP</em>
        </h2>
        <p class="cap-desc">
          The NO LABEL fitted cap is the centrepiece of the collection.
          Structured 6-panel construction. Premium wool-blend shell.
          The circle mark — embroidered front-centre, quiet but commanding.
        </p>
        <div class="cap-features">
          <div class="cap-feature"><span class="cap-feature-dot"></span>Premium wool-nylon blend shell</div>
          <div class="cap-feature"><span class="cap-feature-dot"></span>Structured flat-brim with metal buckle</div>
          <div class="cap-feature"><span class="cap-feature-dot"></span>Embroidered NL circle mark, centred</div>
          <div class="cap-feature"><span class="cap-feature-dot"></span>Sizes: S/M — M/L — L/XL</div>
          <div class="cap-feature"><span class="cap-feature-dot"></span>4 colourways: Black, Olive, Navy, Cinder</div>
        </div>
        <a href="#shop" class="cap-cta">Shop All Caps</a>
      </div>
      <div class="cap-visual-side reveal reveal-delay-2">
        <div style="width:100%;aspect-ratio:4/5;background:linear-gradient(160deg,#2a2a1c 0%,#1a1a10 100%);display:flex;align-items:center;justify-content:center;position:relative;">
          <!-- Large cap illustration -->
          <svg width="80%" viewBox="0 0 300 300" fill="none" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <radialGradient id="capGrad" cx="50%" cy="40%" r="60%">
                <stop offset="0%" stop-color="rgba(255,255,255,0.08)"/>
                <stop offset="100%" stop-color="rgba(255,255,255,0)"/>
              </radialGradient>
            </defs>
            <!-- Cap body -->
            <path d="M60 190 Q150 80 240 190" stroke="rgba(255,255,255,0.2)" stroke-width="2" fill="none"/>
            <path d="M65 188 Q150 82 235 188 Q235 120 150 100 Q65 120 65 188Z"
              fill="url(#capGrad)" stroke="rgba(255,255,255,0.12)" stroke-width="1.5"/>
            <!-- Panel seams -->
            <path d="M150 100 Q152 155 152 188" stroke="rgba(255,255,255,0.06)" stroke-width="1"/>
            <path d="M107 102 Q110 145 117 186" stroke="rgba(255,255,255,0.04)" stroke-width="1"/>
            <path d="M193 102 Q190 145 183 186" stroke="rgba(255,255,255,0.04)" stroke-width="1"/>
            <!-- Sweatband -->
            <path d="M65 188 Q150 182 235 188" stroke="rgba(255,255,255,0.15)" stroke-width="3" fill="none" stroke-linecap="round"/>
            <!-- Brim -->
            <rect x="45" y="188" width="210" height="16" rx="3" fill="rgba(255,255,255,0.07)" stroke="rgba(255,255,255,0.12)" stroke-width="1"/>
            <path d="M45 196 Q150 185 255 196" stroke="rgba(255,255,255,0.08)" stroke-width="1" fill="none"/>
            <!-- NL Logo (large, centered) -->
            <circle cx="150" cy="148" r="28" stroke="rgba(255,255,255,0.55)" stroke-width="2"/>
            <line x1="127" y1="171" x2="173" y2="125" stroke="rgba(255,255,255,0.55)" stroke-width="2"/>
            <text x="150" y="153" text-anchor="middle" font-family="monospace" font-size="10" fill="rgba(255,255,255,0.45)" letter-spacing="2">label</text>
            <!-- Button on top -->
            <circle cx="150" cy="100" r="5" fill="rgba(255,255,255,0.15)" stroke="rgba(255,255,255,0.25)" stroke-width="1"/>
            <!-- Buckle -->
            <rect x="138" y="196" width="24" height="8" rx="1" fill="rgba(255,255,255,0.12)" stroke="rgba(255,255,255,0.2)" stroke-width="0.8"/>
          </svg>
          <div class="cap-float-card">
            <div class="cap-float-label">Starting From</div>
            <div class="cap-float-val">€85</div>
          </div>
        </div>
        <div class="cap-logo-watermark">
          <svg width="80" height="80" viewBox="0 0 80 80" fill="none">
            <circle cx="40" cy="40" r="38" stroke="rgba(255,255,255,0.2)" stroke-width="1.5"/>
            <line x1="12" y1="68" x2="68" y2="12" stroke="rgba(255,255,255,0.2)" stroke-width="1.5"/>
            <text x="40" y="44" text-anchor="middle" font-family="monospace" font-size="10" fill="rgba(255,255,255,0.15)" letter-spacing="2">label</text>
          </svg>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── BRAND STORY ─────────────────────────── -->
<section id="brand-story" style="padding:10rem 0;background:var(--bg-dark);color:var(--text-inv);">
  <div class="container">
    <div class="brand-inner">
      <div class="brand-sidebar reveal">
        <p class="section-label" style="color:rgba(255,255,255,0.3);">Identity</p>
        <div class="brand-logo-full" style="flex-direction:column;align-items:flex-start;gap:1rem;margin-top:1.5rem;">
          <svg width="64" height="64" viewBox="0 0 64 64" fill="none">
            <circle cx="32" cy="32" r="30" stroke="rgba(255,255,255,0.5)" stroke-width="1.5"/>
            <line x1="11" y1="53" x2="53" y2="11" stroke="rgba(255,255,255,0.5)" stroke-width="1.5"/>
            <text x="32" y="36" text-anchor="middle" font-family="monospace" font-size="10" fill="rgba(255,255,255,0.4)" letter-spacing="1.5">label</text>
          </svg>
          <p class="brand-logo-desc">
            The circle. The line. The word crossed out.<br>
            A mark that means: no mark.<br>
            Recognisable by the absence of recognition.
          </p>
        </div>
      </div>
      <div class="brand-main reveal reveal-delay-2">
        <h2 class="brand-manifesto">
          WEAR<br>NOTHING<br><em>LOUDER</em>
        </h2>
        <p class="brand-body">
          NO LABEL was built on a contradiction: the most powerful brand statement
          is no statement at all. We stripped back every logo, every collab, every
          seasonal hype cycle — and what was left was craft, silhouette, and intention.
        </p>
        <p class="brand-body">
          Every piece in the collection carries a single, quiet mark — a circle
          with a line through it, the word "label" crossed out. It's not irony.
          It's a belief: that what you wear should speak to the person wearing it,
          not the algorithm watching.
        </p>
        <div class="brand-stats">
          <div class="brand-stat">
            <div class="brand-stat-num">001</div>
            <div class="brand-stat-label">Drop Released</div>
          </div>
          <div class="brand-stat">
            <div class="brand-stat-num">26</div>
            <div class="brand-stat-label">Pieces</div>
          </div>
          <div class="brand-stat">
            <div class="brand-stat-num">0</div>
            <div class="brand-stat-label">Collaborations</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ─── SIZING ─────────────────────────────── -->
<section id="sizing" style="padding:6rem 0;background:var(--grey-light);">
  <div class="container">
    <div class="section-header reveal">
      <div>
        <p class="section-label">Fit Guide</p>
        <h2 class="section-title">Sizing System</h2>
      </div>
    </div>
    <div class="reveal">
      <div class="sizing-tabs" id="sizing-tabs">
        <button class="sizing-tab active" onclick="switchSizingTab('tees')">Tees / Sweats</button>
        <button class="sizing-tab" onclick="switchSizingTab('hoodies')">Hoodies</button>
        <button class="sizing-tab" onclick="switchSizingTab('caps')">Caps</button>
        <button class="sizing-tab" onclick="switchSizingTab('jeans')">Jeans</button>
      </div>
      <div class="sizing-table-wrap">
        <table class="sizing-table" id="sizing-table">
          <thead>
            <tr>
              <th>Size</th>
              <th>Chest (cm)</th>
              <th>Length (cm)</th>
              <th>Shoulder (cm)</th>
              <th>Sleeve (cm)</th>
              <th>Fit</th>
              <th>Model Ref</th>
            </tr>
          </thead>
          <tbody id="sizing-tbody">
            <tr><td>XS</td><td>96–100</td><td>68</td><td>44</td><td>62</td><td>Oversized</td><td>Model 175cm wears XS</td></tr>
            <tr><td>S</td><td>100–104</td><td>70</td><td>46</td><td>63</td><td>Oversized</td><td>Model 180cm wears S</td></tr>
            <tr><td>M</td><td>106–110</td><td>73</td><td>48</td><td>64</td><td>Oversized</td><td>Model 183cm wears M</td></tr>
            <tr><td>L</td><td>112–116</td><td>76</td><td>51</td><td>65</td><td>Oversized</td><td>Model 186cm wears L</td></tr>
            <tr><td>XL</td><td>118–122</td><td>78</td><td>53</td><td>66</td><td>Oversized</td><td>Model 190cm wears XL</td></tr>
            <tr><td>XXL</td><td>124–130</td><td>81</td><td>56</td><td>67</td><td>Oversized</td><td>—</td></tr>
          </tbody>
        </table>
      </div>
      <p class="sizing-note">* All NL pieces are cut oversized by design. If you prefer a closer fit, size down. Model measurements are provided as reference only.</p>
    </div>
  </div>
</section>

<!-- ─── NEWSLETTER ─────────────────────────── -->
<section id="newsletter" style="padding:6rem 0;background:var(--navy);color:var(--text-inv);">
  <div class="container">
    <div class="newsletter-inner reveal">
      <div>
        <h2 class="newsletter-title">FIRST<br>TO<br>KNOW</h2>
        <p class="newsletter-subtitle" style="margin-top:1rem;">Drop alerts. No spam. No label.</p>
      </div>
      <div>
        <div class="newsletter-form">
          <input class="newsletter-input" type="email" placeholder="your@email.com" id="newsletter-email"/>
          <button class="newsletter-submit" onclick="subscribeNewsletter()">Subscribe</button>
        </div>
        <p style="font-family:'DM Mono',monospace;font-size:0.58rem;letter-spacing:0.1em;color:rgba(255,255,255,0.2);margin-top:0.8rem;">
          No logos. No hype. Early drops only.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- ─── FOOTER ─────────────────────────────── -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <div style="display:flex;align-items:center;gap:0.8rem;">
          <svg width="32" height="32" viewBox="0 0 32 32" fill="none">
            <circle cx="16" cy="16" r="14.5" stroke="rgba(255,255,255,0.4)" stroke-width="1.5"/>
            <line x1="5" y1="27" x2="27" y2="5" stroke="rgba(255,255,255,0.4)" stroke-width="1.5"/>
            <text x="16" y="19" text-anchor="middle" font-family="monospace" font-size="6" fill="rgba(255,255,255,0.3)" letter-spacing="1">label</text>
          </svg>
          <span style="font-family:'Bebas Neue',sans-serif;font-size:1.4rem;letter-spacing:0.1em;color:rgba(255,255,255,0.8);">NO LABEL</span>
        </div>
        <p>Anti-brand streetwear. Built on craft, not hype. Every piece carries only one mark — the mark of nothing.</p>
      </div>
      <div>
        <p class="footer-col-title">Shop</p>
        <ul class="footer-links">
          <li><a href="#">New Arrivals</a></li>
          <li><a href="#">Caps</a></li>
          <li><a href="#">Tees</a></li>
          <li><a href="#">Hoodies</a></li>
          <li><a href="#">Sweats</a></li>
          <li><a href="#">Jeans</a></li>
        </ul>
      </div>
      <div>
        <p class="footer-col-title">Brand</p>
        <ul class="footer-links">
          <li><a href="#">Our Philosophy</a></li>
          <li><a href="#">Drop Calendar</a></li>
          <li><a href="#">Lookbook</a></li>
          <li><a href="#">Stockists</a></li>
        </ul>
      </div>
      <div>
        <p class="footer-col-title">Support</p>
        <ul class="footer-links">
          <li><a href="#">Sizing Guide</a></li>
          <li><a href="#">Shipping & Returns</a></li>
          <li><a href="#">Care Guide</a></li>
          <li><a href="#">Contact</a></li>
          <li><a href="#">Privacy Policy</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <p class="footer-copy">© 2024 NO LABEL. All Rights Reserved.</p>
      <div class="footer-socials">
        <a href="#">Instagram</a>
        <a href="#">TikTok</a>
        <a href="#">Twitter/X</a>
      </div>
    </div>
  </div>
</footer>

<!-- ─── CART SIDEBAR ────────────────────────── -->
<div id="cart-overlay" onclick="toggleCart()"></div>
<div id="cart-sidebar">
  <div class="cart-header">
    <h3 class="cart-title">YOUR BAG</h3>
    <button class="cart-close" onclick="toggleCart()">✕</button>
  </div>
  <div class="cart-items" id="cart-items-container">
    <div class="cart-empty" id="cart-empty-state">
      <svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
        <path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/>
        <line x1="3" y1="6" x2="21" y2="6"/>
        <path d="M16 10a4 4 0 0 1-8 0"/>
      </svg>
      <p>Your bag is empty</p>
    </div>
  </div>
  <div class="cart-footer" id="cart-footer" style="display:none;">
    <div class="cart-subtotal">
      <span>Subtotal</span>
      <strong id="cart-total-display">€0</strong>
    </div>
    <button class="cart-checkout">Proceed to Checkout →</button>
    <p class="cart-note">Free shipping on orders over €150</p>
  </div>
</div>

<!-- ─── PRODUCT MODAL ───────────────────────── -->
<div id="modal-overlay" onclick="closeModal()"></div>
<div id="product-modal">
  <button class="modal-close" onclick="closeModal()">✕</button>
  <div class="modal-inner">
    <div class="modal-gallery">
      <div id="modal-img" style="width:100%;height:100%;display:flex;align-items:center;justify-content:center;">
        <!-- SVG product illustration placed here by JS -->
      </div>
    </div>
    <div class="modal-info">
      <p class="modal-tag" id="modal-tag">Caps</p>
      <h3 class="modal-name" id="modal-name">FITTED CAP 001</h3>
      <p class="modal-price" id="modal-price">€85</p>

      <p class="modal-size-label">
        Select Size
        <span class="size-guide-link" onclick="document.getElementById('sizing').scrollIntoView({behavior:'smooth'});closeModal()">Size Guide</span>
      </p>
      <div class="size-options" id="modal-sizes"></div>

      <p class="color-label">Colour</p>
      <div class="color-options" id="modal-colors"></div>

      <button class="modal-add-btn" onclick="addToCart()">Add to Bag</button>

      <div class="modal-details">
        <button class="modal-details-toggle" onclick="toggleDetails('details1')">Details</button>
        <div class="modal-details-content" id="details1">
          Premium construction. Designed in-house.<br>
          NO LABEL circle mark — embroidered, front-centre.<br>
          Structured 6-panel. Metal size-buckle strap.
        </div>
        <button class="modal-details-toggle" onclick="toggleDetails('details2')">Materials & Care</button>
        <div class="modal-details-content" id="details2">
          60% Wool / 40% Nylon blend shell.<br>
          Structured sweatband. Cotton-lined interior.<br>
          Spot clean only. Do not machine wash.
        </div>
        <button class="modal-details-toggle" onclick="toggleDetails('details3')">Shipping</button>
        <div class="modal-details-content" id="details3">
          Standard: 3–5 working days (free over €150).<br>
          Express: 1–2 working days (+€12).<br>
          International: 5–10 working days.
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ─── JAVASCRIPT ─────────────────────────── -->
<script>
// ── CURSOR ──────────────────────────────────────
const dot = document.getElementById('cursor-dot');
const ring = document.getElementById('cursor-ring');
let mx = 0, my = 0, rx = 0, ry = 0;
document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
function animateCursor() {
  dot.style.left = mx + 'px'; dot.style.top = my + 'px';
  rx += (mx - rx) * 0.12; ry += (my - ry) * 0.12;
  ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
  requestAnimationFrame(animateCursor);
}
animateCursor();
document.querySelectorAll('a,button,.product-card,.drop-main,.drop-side-item,.cat-item,.size-btn,.modal-thumb').forEach(el => {
  el.addEventListener('mouseenter', () => document.body.classList.add('cursor-hover'));
  el.addEventListener('mouseleave', () => document.body.classList.remove('cursor-hover'));
});

// ── NAV SCROLL ──────────────────────────────────
const nav = document.getElementById('nav');
window.addEventListener('scroll', () => {
  if (window.scrollY > 60) nav.classList.add('scrolled');
  else nav.classList.remove('scrolled');
});

// ── MOBILE MENU ─────────────────────────────────
let mobileOpen = false;
function toggleMobileMenu() {
  mobileOpen = !mobileOpen;
  document.getElementById('mobile-menu').classList.toggle('open', mobileOpen);
  const spans = document.querySelectorAll('.hamburger span');
  if (mobileOpen) {
    spans[0].style.transform = 'translateY(6px) rotate(45deg)';
    spans[1].style.opacity = '0';
    spans[2].style.transform = 'translateY(-6px) rotate(-45deg)';
  } else {
    spans.forEach(s => { s.style.transform = ''; s.style.opacity = ''; });
  }
}

// ── PRODUCTS DATA ────────────────────────────────
const products = [
  { id:'cap-001', name:'FITTED CAP 001', sub:'6-Panel Structured', category:'caps', price:'€85', badge:'drop', colors:['#0C0C0B','#3D3D28','#18223A','#8A8A7A'], sizes:['S/M','M/L','L/XL'] },
  { id:'cap-002', name:'FITTED CAP 002', sub:'Low-Profile Unstructured', category:'caps', price:'€85', badge:'new', colors:['#0C0C0B','#C45820','#3D3050'], sizes:['S/M','M/L','L/XL'] },
  { id:'cap-003', name:'TACTICAL CAP', sub:'Nylon-Ripstop Shell', category:'caps', price:'€95', badge:'new', colors:['#3D3D28','#233B23','#0C0C0B'], sizes:['S/M','M/L','L/XL'] },
  { id:'tee-001', name:'NL CIRCLE TEE', sub:'Oversized Heavyweight', category:'tees', price:'€55', badge:'drop', colors:['#0C0C0B','#F4F1EC','#3D3D28'], sizes:['XS','S','M','L','XL','XXL'] },
  { id:'tee-002', name:'VOID TEE', sub:'Cotton/Modal Blend', category:'tees', price:'€55', badge:'new', colors:['#0C0C0B','#18223A','#233B23'], sizes:['XS','S','M','L','XL'] },
  { id:'tee-003', name:'UTILITY LONG-SLEEVE', sub:'Heavyweight Cotton', category:'tees', price:'€65', badge:'', colors:['#0C0C0B','#3D3D28','#8A8A7A'], sizes:['XS','S','M','L','XL'] },
  { id:'hoodie-001', name:'TACTICAL HOODIE', sub:'400gsm Fleece', category:'hoodies', price:'€120', badge:'drop', colors:['#0C0C0B','#3D3D28','#18223A','#3D3050'], sizes:['XS','S','M','L','XL'] },
  { id:'hoodie-002', name:'VOID PULLOVER', sub:'Heavyweight Terry', category:'hoodies', price:'€120', badge:'new', colors:['#0C0C0B','#233B23'], sizes:['XS','S','M','L','XL','XXL'] },
  { id:'sweat-001', name:'NL CREW SWEAT', sub:'360gsm French Terry', category:'sweats', price:'€95', badge:'new', colors:['#0C0C0B','#3D3D28','#F4F1EC'], sizes:['XS','S','M','L','XL'] },
  { id:'sweat-002', name:'TACTICAL SWEATPANT', sub:'Cotton-Nylon Blend', category:'sweats', price:'€110', badge:'drop', colors:['#0C0C0B','#3D3D28','#18223A'], sizes:['XS','S','M','L','XL'] },
  { id:'jean-001', name:'NL RELAXED JEAN', sub:'12oz Japanese Denim', category:'jeans', price:'€145', badge:'new', colors:['#18223A','#0C0C0B','#8A8A7A'], sizes:['28','30','32','34','36'] },
  { id:'jean-002', name:'UTILITY CARGO PANT', sub:'Ripstop Cotton', category:'jeans', price:'€135', badge:'', colors:['#3D3D28','#0C0C0B','#233B23'], sizes:['28','30','32','34','36'] },
];

// SVG Product Icons (per category)
function getProductSVG(category, colorHex = '#0C0C0B') {
  const light = 'rgba(255,255,255,0.45)';
  const body = `rgba(255,255,255,0.07)`;
  const stroke = 'rgba(255,255,255,0.18)';
  const svgs = {
    caps: `<svg width="60%" viewBox="0 0 200 200" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M40 120 Q100 52 160 120" stroke="${stroke}" stroke-width="1.5" fill="none"/>
      <path d="M43 118 Q100 54 157 118 Q157 80 100 66 Q43 80 43 118Z" fill="${body}" stroke="${stroke}" stroke-width="1.2"/>
      <rect x="35" y="117" width="130" height="10" rx="2" fill="${body}" stroke="${stroke}" stroke-width="1"/>
      <circle cx="100" cy="94" r="18" stroke="${light}" stroke-width="1.5"/>
      <line x1="85" y1="109" x2="115" y2="79" stroke="${light}" stroke-width="1.5"/>
      <text x="100" y="99" text-anchor="middle" font-family="monospace" font-size="7" fill="rgba(255,255,255,0.4)" letter-spacing="1.5">label</text>
      <circle cx="100" cy="66" r="4" fill="${body}" stroke="${stroke}" stroke-width="1"/>
      <path d="M35 127 Q100 118 165 127" stroke="${stroke}" stroke-width="1.5" fill="none"/>
    </svg>`,
    tees: `<svg width="60%" viewBox="0 0 200 200" fill="none">
      <path d="M68 40 L30 75 L58 88 L58 165 L142 165 L142 88 L170 75 L132 40 L118 48 Q100 56 82 48Z" fill="${body}" stroke="${stroke}" stroke-width="1.2"/>
      <circle cx="100" cy="115" r="20" stroke="${light}" stroke-width="1.5"/>
      <line x1="86" y1="129" x2="114" y2="101" stroke="${light}" stroke-width="1.5"/>
      <text x="100" y="120" text-anchor="middle" font-family="monospace" font-size="8" fill="rgba(255,255,255,0.4)" letter-spacing="1.5">label</text>
    </svg>`,
    hoodies: `<svg width="60%" viewBox="0 0 200 200" fill="none">
      <path d="M68 52 Q100 36 132 52 L172 80 L142 96 L142 168 L58 168 L58 96 L28 80Z" fill="${body}" stroke="${stroke}" stroke-width="1.2"/>
      <path d="M78 38 Q100 52 122 38 Q118 56 100 60 Q82 56 78 38Z" fill="${body}" stroke="${stroke}" stroke-width="1"/>
      <circle cx="100" cy="122" r="20" stroke="${light}" stroke-width="1.5"/>
      <line x1="86" y1="136" x2="114" y2="108" stroke="${light}" stroke-width="1.5"/>
      <text x="100" y="127" text-anchor="middle" font-family="monospace" font-size="8" fill="rgba(255,255,255,0.4)" letter-spacing="1.5">label</text>
    </svg>`,
    sweats: `<svg width="60%" viewBox="0 0 200 200" fill="none">
      <path d="M60 44 L34 78 L52 78 L52 168 L148 168 L148 78 L166 78 L140 44 Q100 56 60 44Z" fill="${body}" stroke="${stroke}" stroke-width="1.2"/>
      <path d="M60 44 Q100 34 140 44" stroke="${stroke}" stroke-width="1.5"/>
      <circle cx="100" cy="118" r="20" stroke="${light}" stroke-width="1.5"/>
      <line x1="86" y1="132" x2="114" y2="104" stroke="${light}" stroke-width="1.5"/>
      <text x="100" y="123" text-anchor="middle" font-family="monospace" font-size="8" fill="rgba(255,255,255,0.4)" letter-spacing="1.5">label</text>
    </svg>`,
    jeans: `<svg width="50%" viewBox="0 0 200 240" fill="none">
      <path d="M60 30 L44 110 L44 220 L84 220 L100 130 L116 220 L156 220 L156 110 L140 30Z" fill="${body}" stroke="${stroke}" stroke-width="1.2"/>
      <line x1="60" y1="30" x2="140" y2="30" stroke="${stroke}" stroke-width="1.5"/>
      <path d="M100 30 L100 80" stroke="${stroke}" stroke-width="1" stroke-dasharray="3 3"/>
      <circle cx="100" cy="58" r="12" stroke="${light}" stroke-width="1.2"/>
      <line x1="91" y1="67" x2="109" y2="49" stroke="${light}" stroke-width="1.2"/>
      <text x="100" y="62" text-anchor="middle" font-family="monospace" font-size="6" fill="rgba(255,255,255,0.4)" letter-spacing="1">label</text>
    </svg>`,
  };
  return svgs[category] || svgs.tees;
}

// Bg gradients per category
const catBg = {
  caps:    'linear-gradient(135deg,#1a1a14 0%,#2d2d1e 100%)',
  tees:    'linear-gradient(135deg,#0c0c0b 0%,#1a1a14 100%)',
  hoodies: 'linear-gradient(135deg,#233b23 0%,#1a2a1a 100%)',
  sweats:  'linear-gradient(135deg,#18223a 0%,#0c1a28 100%)',
  jeans:   'linear-gradient(135deg,#3d3050 0%,#1a1428 100%)',
};

function renderProducts(filter = 'all') {
  const grid = document.getElementById('product-grid');
  const filtered = filter === 'all' ? products : products.filter(p => p.category === filter);
  document.getElementById('product-count').textContent = filtered.length + ' pieces';
  grid.innerHTML = filtered.map(p => `
    <div class="product-card" data-id="${p.id}" data-category="${p.category}" onclick="openProduct('${p.id}')">
      <div class="product-card-img-wrap" style="background:${catBg[p.category]};">
        <div style="width:100%;height:100%;display:flex;align-items:center;justify-content:center;">
          ${getProductSVG(p.category)}
        </div>
        ${p.badge ? `<div class="product-badge badge-${p.badge}">${p.badge.toUpperCase()}</div>` : ''}
        <div class="product-quick-add">Quick Add</div>
      </div>
      <div class="product-card-info">
        <div class="product-card-name">${p.name}</div>
        <div class="product-card-sub">${p.sub}</div>
        <div class="product-card-price">${p.price}</div>
        <div class="product-swatches">
          ${p.colors.map((c,i) => `<div class="swatch${i===0?' active':''}" style="background:${c};" onclick="event.stopPropagation()"></div>`).join('')}
        </div>
      </div>
    </div>
  `).join('');

  // Re-bind cursor hover
  document.querySelectorAll('.product-card').forEach(el => {
    el.addEventListener('mouseenter', () => document.body.classList.add('cursor-hover'));
    el.addEventListener('mouseleave', () => document.body.classList.remove('cursor-hover'));
  });
}

function filterProducts(cat) {
  document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
  const catMap = { all:'All', caps:'Caps', tees:'Tees', hoodies:'Hoodies', sweats:'Sweats', jeans:'Jeans' };
  document.querySelectorAll('.filter-btn').forEach(b => {
    if (b.textContent === (catMap[cat] || 'All')) b.classList.add('active');
  });
  renderProducts(cat);
  document.getElementById('shop').scrollIntoView({ behavior:'smooth' });
}

renderProducts('all');

// ── PRODUCT MODAL ────────────────────────────────
let currentProduct = null;
let selectedSize = null;

function openProduct(id) {
  currentProduct = products.find(p => p.id === id);
  if (!currentProduct) return;

  document.getElementById('modal-tag').textContent = currentProduct.category.charAt(0).toUpperCase() + currentProduct.category.slice(1);
  document.getElementById('modal-name').textContent = currentProduct.name;
  document.getElementById('modal-price').textContent = currentProduct.price;

  // Gallery
  const imgDiv = document.getElementById('modal-img');
  imgDiv.style.background = catBg[currentProduct.category];
  imgDiv.innerHTML = getProductSVG(currentProduct.category);
  imgDiv.querySelector('svg').style.width = '65%';

  // Sizes
  selectedSize = null;
  const sizesDiv = document.getElementById('modal-sizes');
  sizesDiv.innerHTML = currentProduct.sizes.map(s =>
    `<button class="size-btn" onclick="selectSize(this,'${s}')">${s}</button>`
  ).join('');

  // Colors
  const colorsDiv = document.getElementById('modal-colors');
  colorsDiv.innerHTML = currentProduct.colors.map((c,i) =>
    `<div class="color-swatch-lg${i===0?' active':''}" style="background:${c}" onclick="selectColor(this)"></div>`
  ).join('');

  // Reset accordion
  document.querySelectorAll('.modal-details-content').forEach(d => d.classList.remove('open'));
  document.querySelectorAll('.modal-details-toggle').forEach(d => d.classList.remove('open'));

  document.getElementById('modal-overlay').classList.add('open');
  document.getElementById('product-modal').classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeModal() {
  document.getElementById('modal-overlay').classList.remove('open');
  document.getElementById('product-modal').classList.remove('open');
  document.body.style.overflow = '';
}

function selectSize(btn, size) {
  document.querySelectorAll('.size-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  selectedSize = size;
}

function selectColor(el) {
  document.querySelectorAll('.color-swatch-lg').forEach(c => c.classList.remove('active'));
  el.classList.add('active');
}

function toggleDetails(id) {
  const content = document.getElementById(id);
  const toggle = content.previousElementSibling;
  content.classList.toggle('open');
  toggle.classList.toggle('open');
}

// ── CART ──────────────────────────────────────────
let cartItems = [];
let cartOpen = false;

function toggleCart() {
  cartOpen = !cartOpen;
  document.getElementById('cart-overlay').classList.toggle('open', cartOpen);
  document.getElementById('cart-sidebar').classList.toggle('open', cartOpen);
  document.body.style.overflow = cartOpen ? 'hidden' : '';
}

function addToCart() {
  if (!currentProduct) return;
  if (!selectedSize) {
    const sizeBtns = document.querySelectorAll('.size-btn');
    if (sizeBtns.length > 0) { sizeBtns[0].click(); }
  }
  const existing = cartItems.find(i => i.id === currentProduct.id && i.size === (selectedSize || currentProduct.sizes[0]));
  if (existing) {
    existing.qty++;
  } else {
    cartItems.push({ ...currentProduct, size: selectedSize || currentProduct.sizes[0], qty: 1 });
  }
  renderCart();
  closeModal();
  setTimeout(() => { cartOpen = false; toggleCart(); }, 150);
}

function renderCart() {
  const container = document.getElementById('cart-items-container');
  const emptyState = document.getElementById('cart-empty-state');
  const footer = document.getElementById('cart-footer');
  const count = document.getElementById('cart-count');
  const totalQty = cartItems.reduce((a, i) => a + i.qty, 0);
  const totalVal = cartItems.reduce((a, i) => a + (parseInt(i.price.replace(/[^\d]/g, '')) * i.qty), 0);

  count.textContent = totalQty;
  count.classList.toggle('visible', totalQty > 0);

  if (cartItems.length === 0) {
    emptyState.style.display = 'flex';
    footer.style.display = 'none';
    container.querySelectorAll('.cart-item').forEach(el => el.remove());
    return;
  }

  emptyState.style.display = 'none';
  footer.style.display = 'block';
  document.getElementById('cart-total-display').textContent = '€' + totalVal;

  container.querySelectorAll('.cart-item').forEach(el => el.remove());
  cartItems.forEach((item, idx) => {
    const el = document.createElement('div');
    el.className = 'cart-item';
    el.innerHTML = `
      <div class="cart-item-img" style="background:${catBg[item.category]};display:flex;align-items:center;justify-content:center;font-size:0.5em;">
        <svg width="55" height="60" viewBox="0 0 200 220" fill="none" style="opacity:0.7">${getProductSVG(item.category).match(/<svg[^>]*>([\s\S]*?)<\/svg>/)?.[1]||''}</svg>
      </div>
      <div>
        <div class="cart-item-name">${item.name}</div>
        <div class="cart-item-meta">${item.sub} — Size: ${item.size}</div>
        <div class="cart-item-qty">
          <button class="qty-btn" onclick="changeQty(${idx},-1)">−</button>
          <span class="qty-val">${item.qty}</span>
          <button class="qty-btn" onclick="changeQty(${idx},1)">+</button>
        </div>
      </div>
      <div class="cart-item-price">${item.price}</div>
    `;
    container.appendChild(el);
  });
}

function changeQty(idx, delta) {
  cartItems[idx].qty += delta;
  if (cartItems[idx].qty <= 0) cartItems.splice(idx, 1);
  renderCart();
}

// ── SIZING TABLE ─────────────────────────────────
const sizingData = {
  tees: {
    heads: ['Size','Chest (cm)','Length (cm)','Shoulder (cm)','Sleeve (cm)','Fit','Model Ref'],
    rows: [
      ['XS','96–100','68','44','62','Oversized','Model 175cm wears XS'],
      ['S','100–104','70','46','63','Oversized','Model 180cm wears S'],
      ['M','106–110','73','48','64','Oversized','Model 183cm wears M'],
      ['L','112–116','76','51','65','Oversized','Model 186cm wears L'],
      ['XL','118–122','78','53','66','Oversized','Model 190cm wears XL'],
      ['XXL','124–130','81','56','67','Oversized','—'],
    ]
  },
  hoodies: {
    heads: ['Size','Chest (cm)','Length (cm)','Shoulder (cm)','Sleeve (cm)','Fit','Model Ref'],
    rows: [
      ['XS','100–104','68','46','64','Oversized','Model 175cm wears XS'],
      ['S','104–108','70','48','65','Oversized','Model 180cm wears S'],
      ['M','110–114','73','50','66','Oversized','Model 183cm wears M'],
      ['L','116–120','76','53','67','Oversized','Model 186cm wears L'],
      ['XL','122–128','79','55','68','Oversized','Model 190cm wears XL'],
      ['XXL','130–136','82','58','69','Oversized','—'],
    ]
  },
  caps: {
    heads: ['Size','Circumference (cm)','Crown Height','Brim Length','Fit','Notes'],
    rows: [
      ['S/M','54–57','8cm','7cm','Fitted','Suited to smaller head shapes'],
      ['M/L','57–60','8.5cm','7cm','Fitted','Most popular — model size'],
      ['L/XL','60–63','9cm','7.5cm','Fitted','Wider crown profile'],
    ]
  },
  jeans: {
    heads: ['Waist','Hip (cm)','Rise (cm)','Inseam (cm)','Leg Opening','Fit'],
    rows: [
      ['28','88–90','28','76','18cm','Relaxed'],
      ['30','92–94','29','77','18.5cm','Relaxed'],
      ['32','96–98','30','78','19cm','Relaxed'],
      ['34','100–104','31','79','19.5cm','Relaxed'],
      ['36','106–110','32','80','20cm','Relaxed'],
    ]
  },
};

function switchSizingTab(tab) {
  document.querySelectorAll('.sizing-tab').forEach(t => t.classList.remove('active'));
  event.target.classList.add('active');
  const data = sizingData[tab];
  const table = document.getElementById('sizing-table');
  table.querySelector('thead tr').innerHTML = data.heads.map(h => `<th>${h}</th>`).join('');
  document.getElementById('sizing-tbody').innerHTML = data.rows.map(r => `<tr>${r.map(c => `<td>${c}</td>`).join('')}</tr>`).join('');
}

// ── NEWSLETTER ───────────────────────────────────
function subscribeNewsletter() {
  const input = document.getElementById('newsletter-email');
  if (input.value && input.value.includes('@')) {
    const btn = document.querySelector('.newsletter-submit');
    btn.textContent = 'Subscribed ✓';
    btn.style.background = '#233B23';
    input.value = '';
    setTimeout(() => { btn.textContent = 'Subscribe'; btn.style.background = ''; }, 3000);
  }
}

// ── SCROLL REVEAL ────────────────────────────────
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); } });
}, { threshold: 0.1, rootMargin: '0px 0px -60px 0px' });
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

// ── SWATCH CLICK (product grid) ──────────────────
document.getElementById('product-grid').addEventListener('click', e => {
  if (e.target.classList.contains('swatch')) {
    const swatches = e.target.closest('.product-swatches').querySelectorAll('.swatch');
    swatches.forEach(s => s.classList.remove('active'));
    e.target.classList.add('active');
  }
});

// ── KEYBOARD ESC ──────────────────────────────────
document.addEventListener('keydown', e => {
  if (e.key === 'Escape') {
    if (document.getElementById('product-modal').classList.contains('open')) closeModal();
    if (cartOpen) toggleCart();
    if (mobileOpen) toggleMobileMenu();
  }
});
</script>
</body>
</html>