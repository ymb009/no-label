<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>NO LABEL — Anti-Brand Streetwear</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Syne:wght@400;500;600;700;800&family=DM+Mono:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet"/>
<style>
/* ── RESET ──────────────────────────────────── */
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:'Syne',sans-serif;cursor:none;overflow-x:hidden}
a{color:inherit;text-decoration:none}
img{display:block;width:100%;object-fit:cover}
button{cursor:none;border:none;background:none;font-family:inherit}
input,select{font-family:inherit}

/* ── TOKENS ─────────────────────────────────── */
:root{
  --black:       #0A0A0A;
  --dark:        #161616;
  --grey-dark:   #2E2E2E;
  --grey-mid:    #6B6B6B;
  --grey-light:  #BEBEBE;
  --off-white:   #F2F0EB;
  --white:       #FDFCFA;
  --red:         #C8102E;
  --red-faded:   #8A2030;
  --red-muted:   rgba(200,16,46,0.12);
  --green:       #1A3C2A;
  --green-faded: #3D6650;
  --green-muted: rgba(26,60,42,0.15);
  --bg:          var(--off-white);
  --text:        var(--black);
  --text-muted:  var(--grey-mid);
  --border:      rgba(10,10,10,0.1);
  --border-light:rgba(10,10,10,0.05);
  --t:           0.38s cubic-bezier(.25,.46,.45,.94);
  --tf:          0.18s ease;
}

/* ── CURSOR ─────────────────────────────────── */
#cursor{position:fixed;top:0;left:0;z-index:9999;pointer-events:none}
#cursor-dot{width:6px;height:6px;border-radius:50%;background:var(--text);position:absolute;transform:translate(-50%,-50%);transition:transform .1s,background .2s}
#cursor-ring{width:34px;height:34px;border-radius:50%;border:1.5px solid var(--text);position:absolute;transform:translate(-50%,-50%);transition:width .25s,height .25s,border-color .2s;opacity:.45}
body.ch #cursor-ring{width:52px;height:52px;opacity:1;border-color:var(--red)}
body.ch #cursor-dot{background:var(--red)}

/* ── SCROLLBAR ──────────────────────────────── */
::-webkit-scrollbar{width:3px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{background:var(--grey-light)}

/* ── NAV ────────────────────────────────────── */
#nav{position:fixed;top:0;left:0;right:0;z-index:1000;padding:1.3rem 2.5rem;display:flex;align-items:center;justify-content:space-between;transition:background var(--t),border-color var(--t)}
#nav.s{background:rgba(242,240,235,.94);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);border-bottom:1px solid var(--border)}
.nav-logo{display:flex;align-items:center;gap:.7rem}
.nav-logo-word{font-family:'Bebas Neue',sans-serif;font-size:1.5rem;letter-spacing:.12em}
.nav-links{display:flex;gap:2.2rem;list-style:none}
.nav-links a{font-family:'DM Mono',monospace;font-size:.67rem;letter-spacing:.16em;text-transform:uppercase;position:relative;padding-bottom:2px}
.nav-links a::after{content:'';position:absolute;bottom:0;left:0;right:100%;height:1px;background:currentColor;transition:right var(--t)}
.nav-links a:hover::after{right:0}
.nav-actions{display:flex;align-items:center;gap:1.4rem}
.nav-actions a,.nav-actions button{font-family:'DM Mono',monospace;font-size:.67rem;letter-spacing:.16em;text-transform:uppercase;display:flex;align-items:center;gap:.4rem;color:inherit}
#cart-btn{position:relative}
#cc{position:absolute;top:-8px;right:-10px;width:16px;height:16px;border-radius:50%;background:var(--red);color:var(--white);font-size:.58rem;display:flex;align-items:center;justify-content:center;transform:scale(0);transition:transform .2s;font-family:'DM Mono',monospace}
#cc.v{transform:scale(1)}
.hbg{display:none;flex-direction:column;gap:5px}
.hbg span{display:block;width:22px;height:1px;background:currentColor;transition:var(--t)}

/* ── MOBILE MENU ────────────────────────────── */
#mob{position:fixed;inset:0;z-index:1500;background:var(--black);color:var(--white);transform:translateY(-100%);transition:transform .5s cubic-bezier(.25,.46,.45,.94);padding:5rem 2.5rem 3rem;display:flex;flex-direction:column;justify-content:space-between}
#mob.open{transform:translateY(0)}
.mob-links{list-style:none}
.mob-links li{border-bottom:1px solid rgba(255,255,255,.06)}
.mob-links a{font-family:'Bebas Neue',sans-serif;font-size:clamp(3rem,8vw,5rem);display:block;padding:.5rem 0;letter-spacing:.04em;transition:color var(--tf)}
.mob-links a:hover{color:var(--red)}

/* ── HERO ───────────────────────────────────── */
#hero{height:100svh;position:relative;overflow:hidden;background:var(--black);color:var(--white);display:flex;flex-direction:column;justify-content:flex-end}
.hero-bg{position:absolute;inset:0}
.hero-bg img{width:100%;height:100%;object-fit:cover;opacity:.35;filter:grayscale(30%)}
.hero-bg::after{content:'';position:absolute;inset:0;background:linear-gradient(to top,rgba(10,10,10,.88) 0%,rgba(10,10,10,.2) 60%,transparent 100%)}
.hero-grain{position:absolute;inset:0;opacity:.035;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");background-size:200px}
.hero-content{position:relative;z-index:2;padding:4rem 2.5rem;max-width:1400px;margin:0 auto;width:100%}
.hero-eyebrow{font-family:'DM Mono',monospace;font-size:.67rem;letter-spacing:.22em;text-transform:uppercase;color:var(--grey-light);margin-bottom:1.2rem;opacity:0;transform:translateY(20px);animation:fu .8s var(--t) .3s forwards}
.hero-title{font-family:'Bebas Neue',sans-serif;font-size:clamp(5.5rem,14vw,15rem);line-height:.88;letter-spacing:.02em;opacity:0;transform:translateY(30px);animation:fu 1s var(--t) .5s forwards}
.hero-title em{color:var(--red);font-style:normal}
.hero-sub{font-family:'Syne',sans-serif;font-size:clamp(.85rem,1.2vw,1rem);color:var(--grey-light);max-width:360px;margin-top:1.5rem;line-height:1.75;opacity:0;transform:translateY(20px);animation:fu .8s var(--t) .9s forwards}
.hero-ctas{display:flex;gap:1rem;margin-top:2.5rem;opacity:0;transform:translateY(20px);animation:fu .8s var(--t) 1.1s forwards}
.btn-p{font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.18em;text-transform:uppercase;padding:1rem 2.5rem;background:var(--white);color:var(--black);border:1.5px solid var(--white);position:relative;overflow:hidden;transition:var(--t)}
.btn-p::before{content:'';position:absolute;inset:0;background:var(--red);transform:translateX(-101%);transition:transform var(--t)}
.btn-p:hover::before{transform:translateX(0)}
.btn-p span{position:relative;z-index:1}
.btn-p:hover span{color:var(--white)}
.btn-s{font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.18em;text-transform:uppercase;padding:1rem 2.5rem;border:1.5px solid rgba(255,255,255,.25);color:var(--white);transition:var(--t)}
.btn-s:hover{border-color:var(--white);background:rgba(255,255,255,.06)}
.hero-scroll{position:absolute;bottom:2.5rem;right:2.5rem;z-index:2;display:flex;flex-direction:column;align-items:center;gap:.5rem;opacity:0;animation:fi 1s ease 1.6s forwards}
.hero-scroll span{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.2em;text-transform:uppercase;color:var(--grey-light);writing-mode:vertical-rl}
.sline{width:1px;height:50px;background:var(--grey-dark);position:relative;overflow:hidden}
.sline::after{content:'';position:absolute;top:-100%;width:100%;height:100%;background:var(--grey-light);animation:sl 1.8s ease infinite}
@keyframes sl{0%{top:-100%}100%{top:200%}}
@keyframes fu{to{opacity:1;transform:translateY(0)}}
@keyframes fi{to{opacity:1}}

/* ── TICKER ─────────────────────────────────── */
.ticker{background:var(--black);color:var(--grey-mid);padding:.75rem 0;overflow:hidden;white-space:nowrap;border-top:1px solid rgba(255,255,255,.04)}
.ticker-inner{display:inline-flex;gap:3rem;animation:ts 28s linear infinite}
.t-item{font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.22em;text-transform:uppercase;flex-shrink:0}
.t-sep{color:var(--red)}
@keyframes ts{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* ── SECTION HELPERS ────────────────────────── */
section{position:relative}
.container{max-width:1400px;margin:0 auto;padding:0 2.5rem}
.sec-hdr{display:flex;align-items:flex-end;justify-content:space-between;padding-bottom:1.4rem;border-bottom:1px solid var(--border);margin-bottom:3rem}
.sec-label{font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.22em;text-transform:uppercase;color:var(--text-muted);margin-bottom:.5rem}
.sec-title{font-family:'Bebas Neue',sans-serif;font-size:clamp(2.5rem,5vw,5rem);line-height:.9}
.lnk{font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.18em;text-transform:uppercase;display:flex;align-items:center;gap:.6rem;padding-bottom:.3rem;border-bottom:1px solid transparent;transition:var(--t)}
.lnk:hover{border-color:var(--text)}
.lnk::after{content:'→';font-size:.9rem;transition:transform var(--t)}
.lnk:hover::after{transform:translateX(4px)}
.reveal{opacity:0;transform:translateY(36px);transition:opacity .8s var(--t),transform .8s var(--t)}
.reveal.v{opacity:1;transform:translateY(0)}
.d1{transition-delay:.1s}.d2{transition-delay:.2s}.d3{transition-delay:.3s}.d4{transition-delay:.4s}

/* ── LOGO SECTION ───────────────────────────── */
#logos{padding:5rem 0;background:var(--white);border-bottom:1px solid var(--border)}
.logo-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:2px;background:var(--border)}
.logo-card{background:var(--white);padding:2.5rem 1.5rem;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:1.2rem;text-align:center;transition:background var(--t)}
.logo-card:hover{background:var(--off-white)}
.logo-card-label{font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.2em;text-transform:uppercase;color:var(--text-muted)}
/* Logo variant dark bg */
.logo-card.dark{background:var(--black)}
.logo-card.dark:hover{background:#1a1a1a}
.logo-card.dark .logo-card-label{color:rgba(255,255,255,.3)}
.logo-card.red-bg{background:var(--red)}
.logo-card.red-bg:hover{background:#a80e27}
.logo-card.red-bg .logo-card-label{color:rgba(255,255,255,.6)}
.logo-card.green-bg{background:var(--green)}
.logo-card.green-bg:hover{background:#243d2d}
.logo-card.green-bg .logo-card-label{color:rgba(255,255,255,.45)}

/* ── FEATURED DROP ──────────────────────────── */
#drop{padding:6rem 0;background:var(--off-white)}
.drop-grid{display:grid;grid-template-columns:1fr 1fr;gap:2px;background:var(--border-light)}
.drop-main{position:relative;overflow:hidden;aspect-ratio:4/5;cursor:none}
.drop-main img{width:100%;height:100%;object-fit:cover;transition:transform .8s var(--t)}
.drop-main:hover img{transform:scale(1.04)}
.drop-overlay{position:absolute;inset:0;background:linear-gradient(to top,rgba(10,10,10,.72) 0%,transparent 55%);display:flex;flex-direction:column;justify-content:flex-end;padding:2.5rem}
.drop-tag{display:inline-block;font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.2em;text-transform:uppercase;background:var(--red);color:var(--white);padding:.28rem .65rem;margin-bottom:.9rem;width:fit-content}
.drop-name{font-family:'Bebas Neue',sans-serif;font-size:clamp(2.5rem,4vw,4rem);color:var(--white);line-height:.9}
.drop-price{font-family:'DM Mono',monospace;font-size:.78rem;color:var(--grey-light);margin-top:.5rem}
.drop-sidebar{background:var(--off-white);display:flex;flex-direction:column;gap:2px}
.drop-side{flex:1;position:relative;overflow:hidden;min-height:200px;cursor:none}
.drop-side img{width:100%;height:100%;object-fit:cover;transition:transform .8s var(--t)}
.drop-side:hover img{transform:scale(1.04)}
.drop-side-overlay{position:absolute;inset:0;background:linear-gradient(to top,rgba(10,10,10,.65) 0%,transparent 60%);display:flex;flex-direction:column;justify-content:flex-end;padding:1.5rem}
.drop-side-name{font-family:'Bebas Neue',sans-serif;font-size:1.8rem;color:var(--white)}
.drop-side-price{font-family:'DM Mono',monospace;font-size:.68rem;color:var(--grey-light)}

/* ── CATEGORIES ─────────────────────────────── */
#cats{padding:5rem 0;background:var(--black);color:var(--white)}
.cat-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:1px;background:rgba(255,255,255,.05)}
.cat-item{background:var(--black);padding:2.5rem 1.5rem;display:flex;flex-direction:column;justify-content:space-between;min-height:260px;cursor:none;position:relative;overflow:hidden;transition:background var(--t)}
.cat-item::before{content:'';position:absolute;inset:0;background:var(--red);opacity:0;transition:opacity var(--t)}
.cat-item.green-accent::before{background:var(--green)}
.cat-item:hover::before{opacity:.08}
.cat-item:hover .cat-name{letter-spacing:.06em}
.cat-num{font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.2em;color:rgba(255,255,255,.25);position:relative;z-index:1}
.cat-name{font-family:'Bebas Neue',sans-serif;font-size:2rem;position:relative;z-index:1;transition:letter-spacing var(--t)}
.cat-count{font-family:'DM Mono',monospace;font-size:.62rem;letter-spacing:.15em;color:rgba(255,255,255,.3);position:relative;z-index:1}

/* ── SHOP ───────────────────────────────────── */
#shop{padding:6rem 0;background:var(--off-white)}
.filters-bar{display:flex;border:1px solid var(--border);overflow:hidden;width:fit-content;margin-bottom:3rem}
.f-btn{font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.18em;text-transform:uppercase;padding:.65rem 1.3rem;border-right:1px solid var(--border);color:var(--text-muted);transition:var(--t);white-space:nowrap;cursor:none}
.f-btn:last-child{border-right:none}
.f-btn.active,.f-btn:hover{background:var(--text);color:var(--white)}
.pgrid{display:grid;grid-template-columns:repeat(4,1fr);gap:2px;background:var(--border-light)}
.pc{background:var(--white);position:relative;overflow:hidden;cursor:none}
.pc-img{position:relative;overflow:hidden;aspect-ratio:3/4;background:var(--grey-light)}
.pc-img img{width:100%;height:100%;object-fit:cover;transition:transform .7s var(--t)}
.pc:hover .pc-img img{transform:scale(1.05)}
.pb{position:absolute;top:1rem;left:1rem;font-family:'DM Mono',monospace;font-size:.57rem;letter-spacing:.2em;text-transform:uppercase;padding:.25rem .6rem;z-index:2}
.pb-new{background:var(--black);color:var(--white)}
.pb-drop{background:var(--red);color:var(--white)}
.pb-sold{background:var(--grey-light);color:var(--white)}
.pb-green{background:var(--green);color:var(--white)}
.pqa{position:absolute;bottom:0;left:0;right:0;background:var(--black);color:var(--white);font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.18em;text-transform:uppercase;padding:.9rem;text-align:center;transform:translateY(100%);transition:transform var(--t);z-index:2}
.pc:hover .pqa{transform:translateY(0)}
.pc-info{padding:1.1rem 1rem 1.4rem;border-top:1px solid var(--border-light)}
.pc-name{font-family:'Syne',sans-serif;font-size:.87rem;font-weight:600;letter-spacing:.02em;margin-bottom:.25rem}
.pc-sub{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.12em;color:var(--text-muted);margin-bottom:.55rem}
.pc-price{font-family:'DM Mono',monospace;font-size:.78rem;letter-spacing:.06em}
.pc-swatches{display:flex;gap:4px;margin-top:.55rem}
.sw{width:13px;height:13px;border-radius:50%;border:1.5px solid transparent;transition:transform .15s;cursor:none}
.sw:hover{transform:scale(1.2)}
.sw.act{border-color:var(--black)}

/* ── CAP SPOTLIGHT ──────────────────────────── */
#cap{padding:8rem 0;background:var(--green);color:var(--white);overflow:hidden}
.cap-split{display:grid;grid-template-columns:1fr 1fr;gap:6rem;align-items:center}
.cap-label{font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.25em;text-transform:uppercase;color:rgba(255,255,255,.4);margin-bottom:1.5rem}
.cap-hl{font-family:'Bebas Neue',sans-serif;font-size:clamp(4rem,8vw,9rem);line-height:.88}
.cap-hl em{color:var(--red);font-style:normal}
.cap-desc{font-family:'Syne',sans-serif;font-size:.95rem;line-height:1.75;color:rgba(255,255,255,.6);max-width:420px;margin-top:2rem}
.cap-feats{margin-top:2.5rem;display:flex;flex-direction:column;gap:.75rem}
.cap-feat{display:flex;align-items:center;gap:1rem;font-family:'DM Mono',monospace;font-size:.68rem;letter-spacing:.12em;text-transform:uppercase;color:rgba(255,255,255,.5)}
.cap-feat-dot{width:4px;height:4px;border-radius:50%;background:var(--red);flex-shrink:0}
.cap-cta{display:inline-flex;align-items:center;gap:.8rem;margin-top:3rem;font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.18em;text-transform:uppercase;color:var(--white);padding:1rem 2.5rem;border:1.5px solid rgba(255,255,255,.3);transition:var(--t)}
.cap-cta:hover{border-color:var(--red);background:rgba(200,16,46,.15)}
.cap-cta::after{content:'→';transition:transform var(--t)}
.cap-cta:hover::after{transform:translateX(6px)}
.cap-img-wrap{position:relative;aspect-ratio:4/5;overflow:hidden}
.cap-img-wrap img{width:100%;height:100%;object-fit:cover}
.cap-float{position:absolute;bottom:-1.5rem;left:-2rem;z-index:2;background:var(--black);padding:1.5rem;width:170px}
.cap-fl{font-family:'DM Mono',monospace;font-size:.57rem;letter-spacing:.2em;text-transform:uppercase;color:var(--grey-mid);margin-bottom:.3rem}
.cap-fv{font-family:'Bebas Neue',sans-serif;font-size:2rem;color:var(--white);line-height:1}

/* ── BRAND ──────────────────────────────────── */
#brand{padding:10rem 0;background:var(--black);color:var(--white)}
.brand-inner{display:grid;grid-template-columns:1fr 2fr;gap:6rem}
.brand-manifesto{font-family:'Bebas Neue',sans-serif;font-size:clamp(2.8rem,5vw,5.5rem);line-height:.92;margin-bottom:3rem}
.brand-manifesto em{color:var(--red);font-style:normal}
.brand-body{font-family:'Syne',sans-serif;font-size:1rem;line-height:1.8;color:rgba(255,255,255,.55);max-width:620px;margin-bottom:1.8rem}
.brand-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:2px;background:rgba(255,255,255,.05);margin-top:4rem}
.bstat{background:var(--black);padding:2rem 1.5rem}
.bstat-n{font-family:'Bebas Neue',sans-serif;font-size:3.5rem;color:var(--red);line-height:1;margin-bottom:.35rem}
.bstat-l{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:rgba(255,255,255,.3)}

/* ── SIZING ─────────────────────────────────── */
#sizing{padding:6rem 0;background:var(--white)}
.sz-tabs{display:flex;border:1px solid var(--border);width:fit-content;margin-bottom:2.5rem;overflow:hidden}
.sz-tab{font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.18em;text-transform:uppercase;padding:.65rem 1.4rem;border-right:1px solid var(--border);color:var(--text-muted);transition:var(--t);cursor:none}
.sz-tab:last-child{border-right:none}
.sz-tab.act{background:var(--text);color:var(--white)}
.sz-wrap{overflow-x:auto}
table.sz{width:100%;border-collapse:collapse;font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.06em}
table.sz th{font-size:.58rem;letter-spacing:.2em;text-transform:uppercase;text-align:left;padding:1rem 1.5rem;border-bottom:1px solid var(--border);color:var(--text-muted);font-weight:400}
table.sz td{padding:1rem 1.5rem;border-bottom:1px solid var(--border-light);transition:background var(--tf)}
table.sz tr:hover td{background:rgba(10,10,10,.025)}
.sz-note{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.1em;color:var(--text-muted);margin-top:1.2rem;font-style:italic}

/* ── NEWSLETTER ─────────────────────────────── */
#nl{padding:6rem 0;background:var(--red);color:var(--white)}
.nl-inner{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center}
.nl-title{font-family:'Bebas Neue',sans-serif;font-size:clamp(3rem,5vw,5rem);line-height:.9}
.nl-sub{font-family:'DM Mono',monospace;font-size:.67rem;letter-spacing:.15em;color:rgba(255,255,255,.5);text-transform:uppercase;margin-top:.8rem}
.nl-form{display:flex;border:1.5px solid rgba(255,255,255,.3)}
.nl-in{flex:1;background:transparent;border:none;outline:none;font-family:'DM Mono',monospace;font-size:.73rem;letter-spacing:.1em;color:var(--white);padding:1.1rem 1.4rem}
.nl-in::placeholder{color:rgba(255,255,255,.35)}
.nl-btn{font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.18em;text-transform:uppercase;padding:1.1rem 1.8rem;background:var(--black);color:var(--white);transition:var(--t);cursor:none}
.nl-btn:hover{background:var(--green)}

/* ── FOOTER ─────────────────────────────────── */
footer{background:var(--black);color:var(--white);padding:5rem 0 2rem;border-top:1px solid rgba(255,255,255,.04)}
.ft-grid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:4rem;margin-bottom:4rem}
.ft-brand p{font-family:'DM Mono',monospace;font-size:.66rem;letter-spacing:.09em;color:rgba(255,255,255,.3);line-height:1.85;max-width:280px;margin-top:1.5rem}
.ft-col-t{font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.25em;text-transform:uppercase;color:rgba(255,255,255,.25);margin-bottom:1.4rem}
.ft-links{list-style:none}
.ft-links li{margin-bottom:.65rem}
.ft-links a{font-family:'Syne',sans-serif;font-size:.87rem;color:rgba(255,255,255,.55);transition:color var(--tf)}
.ft-links a:hover{color:var(--white)}
.ft-bot{border-top:1px solid rgba(255,255,255,.05);padding-top:2rem;display:flex;justify-content:space-between;align-items:center}
.ft-copy{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.12em;color:rgba(255,255,255,.2);text-transform:uppercase}
.ft-soc{display:flex;gap:1.5rem}
.ft-soc a{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;color:rgba(255,255,255,.3);transition:color var(--tf)}
.ft-soc a:hover{color:var(--white)}

/* ── CART SIDEBAR ───────────────────────────── */
#co{position:fixed;inset:0;z-index:2000;background:rgba(10,10,10,0);pointer-events:none;transition:background .4s}
#co.open{background:rgba(10,10,10,.55);pointer-events:all}
#cs{position:fixed;top:0;right:0;bottom:0;z-index:2001;width:min(460px,95vw);background:var(--white);transform:translateX(100%);transition:transform .45s cubic-bezier(.25,.46,.45,.94);display:flex;flex-direction:column}
#cs.open{transform:translateX(0)}
.cart-hdr{padding:2rem 2rem 1.4rem;border-bottom:1px solid var(--border);display:flex;justify-content:space-between;align-items:center}
.cart-title{font-family:'Bebas Neue',sans-serif;font-size:2rem;letter-spacing:.05em}
.cart-x{width:36px;height:36px;display:flex;align-items:center;justify-content:center;border:1px solid var(--border);font-size:1.1rem;cursor:none;transition:var(--t)}
.cart-x:hover{background:var(--text);color:var(--white)}
.cart-items{flex:1;overflow-y:auto;padding:1.4rem 2rem}
.cart-empty{display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;gap:1rem;color:var(--text-muted)}
.cart-empty p{font-family:'DM Mono',monospace;font-size:.68rem;letter-spacing:.15em;text-transform:uppercase}
.ci{display:grid;grid-template-columns:80px 1fr auto;gap:1rem;padding:1.1rem 0;border-bottom:1px solid var(--border-light)}
.ci-img{width:80px;height:96px;object-fit:cover;background:var(--grey-light)}
.ci-name{font-family:'Syne',sans-serif;font-size:.84rem;font-weight:600;margin-bottom:.2rem}
.ci-meta{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.1em;color:var(--text-muted);margin-bottom:.45rem}
.ci-qty{display:flex;align-items:center;gap:.55rem}
.qb{width:24px;height:24px;border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:.8rem;cursor:none;transition:var(--tf)}
.qb:hover{background:var(--text);color:var(--white)}
.qv{font-family:'DM Mono',monospace;font-size:.73rem;min-width:20px;text-align:center}
.ci-price{font-family:'DM Mono',monospace;font-size:.78rem;align-self:start}
.cart-ftr{padding:1.4rem 2rem 2rem;border-top:1px solid var(--border)}
.cart-sub{display:flex;justify-content:space-between;font-family:'DM Mono',monospace;font-size:.73rem;letter-spacing:.1em;text-transform:uppercase;margin-bottom:1.2rem}
.cart-sub strong{font-family:'Bebas Neue',sans-serif;font-size:1.3rem;font-weight:400}
.cart-co{width:100%;padding:1.2rem;background:var(--text);color:var(--white);font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.2em;text-transform:uppercase;cursor:none;transition:var(--t)}
.cart-co:hover{background:var(--red)}
.cart-note{font-family:'DM Mono',monospace;font-size:.57rem;letter-spacing:.1em;text-transform:uppercase;color:var(--text-muted);text-align:center;margin-top:.9rem}

/* ── PRODUCT MODAL ──────────────────────────── */
#mo{position:fixed;inset:0;z-index:3000;background:rgba(10,10,10,0);pointer-events:none;transition:background .4s}
#mo.open{background:rgba(10,10,10,.7);pointer-events:all}
#pm{position:fixed;top:50%;left:50%;z-index:3001;transform:translate(-50%,-48%);opacity:0;pointer-events:none;width:min(960px,95vw);max-height:90vh;background:var(--white);overflow-y:auto;transition:transform .45s var(--t),opacity .3s}
#pm.open{transform:translate(-50%,-50%);opacity:1;pointer-events:all}
.pm-inner{display:grid;grid-template-columns:1fr 1fr}
.pm-gal{position:relative;background:var(--grey-light);aspect-ratio:3/4;overflow:hidden}
.pm-gal img{width:100%;height:100%;object-fit:cover}
.pm-info{padding:2.8rem;display:flex;flex-direction:column;overflow-y:auto;max-height:90vh}
.pm-tag{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.2em;text-transform:uppercase;color:var(--text-muted);margin-bottom:.7rem}
.pm-name{font-family:'Bebas Neue',sans-serif;font-size:2.8rem;line-height:.9;margin-bottom:.7rem}
.pm-price{font-family:'DM Mono',monospace;font-size:1.05rem;letter-spacing:.05em;margin-bottom:2rem}
.pm-sl{font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.2em;text-transform:uppercase;color:var(--text-muted);margin-bottom:.7rem;display:flex;justify-content:space-between}
.sgl{color:var(--text-muted);text-decoration:underline;cursor:none}
.sz-opts{display:flex;gap:5px;flex-wrap:wrap;margin-bottom:1.4rem}
.sz-b{width:44px;height:44px;border:1px solid var(--border);font-family:'DM Mono',monospace;font-size:.67rem;letter-spacing:.06em;transition:var(--tf);cursor:none;display:flex;align-items:center;justify-content:center}
.sz-b.act,.sz-b:hover{background:var(--text);color:var(--white);border-color:var(--text)}
.sz-b.so{color:var(--grey-light);text-decoration:line-through}
.cl-l{font-family:'DM Mono',monospace;font-size:.58rem;letter-spacing:.2em;text-transform:uppercase;color:var(--text-muted);margin-bottom:.7rem}
.cl-opts{display:flex;gap:7px;margin-bottom:2rem}
.csw{width:26px;height:26px;border-radius:50%;border:2px solid transparent;cursor:none;transition:transform .15s,border-color .15s}
.csw.act,.csw:hover{border-color:var(--text);transform:scale(1.1)}
.pm-add{width:100%;padding:1.15rem;background:var(--text);color:var(--white);font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.2em;text-transform:uppercase;cursor:none;transition:var(--t);margin-bottom:.7rem}
.pm-add:hover{background:var(--red)}
.pm-acc-toggle{width:100%;display:flex;justify-content:space-between;align-items:center;font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.18em;text-transform:uppercase;padding:.75rem 0;border-top:1px solid var(--border);cursor:none}
.pm-acc-toggle::after{content:'+';font-size:1.1rem}
.pm-acc-toggle.open::after{content:'−'}
.pm-acc-body{font-family:'DM Mono',monospace;font-size:.67rem;letter-spacing:.07em;line-height:1.9;color:var(--text-muted);padding:.9rem 0;display:none}
.pm-acc-body.open{display:block}
.pm-x{position:absolute;top:1.2rem;right:1.2rem;width:38px;height:38px;display:flex;align-items:center;justify-content:center;background:var(--white);cursor:none;z-index:10;border:1px solid var(--border);font-size:1.05rem;transition:var(--t)}
.pm-x:hover{background:var(--text);color:var(--white)}

/* ── ADMIN PANEL ────────────────────────────── */
#admin-overlay{position:fixed;inset:0;z-index:5000;background:rgba(10,10,10,.8);display:none;align-items:center;justify-content:center}
#admin-overlay.open{display:flex}
#admin-panel{background:var(--white);width:min(900px,95vw);max-height:90vh;overflow-y:auto;position:relative}
.adm-hdr{display:flex;justify-content:space-between;align-items:center;padding:2rem;border-bottom:1px solid var(--border);position:sticky;top:0;background:var(--white);z-index:1}
.adm-title{font-family:'Bebas Neue',sans-serif;font-size:2rem;letter-spacing:.06em}
.adm-x{width:36px;height:36px;border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:1.1rem;cursor:pointer;transition:var(--t)}
.adm-x:hover{background:var(--text);color:var(--white)}
.adm-body{padding:2rem}
.adm-section-title{font-family:'DM Mono',monospace;font-size:.65rem;letter-spacing:.22em;text-transform:uppercase;color:var(--text-muted);margin-bottom:1.2rem;padding-bottom:.6rem;border-bottom:1px solid var(--border)}
.adm-product-row{display:grid;grid-template-columns:60px 1fr auto auto;gap:1rem;align-items:center;padding:.9rem 0;border-bottom:1px solid var(--border-light)}
.adm-prod-img{width:60px;height:72px;object-fit:cover;background:var(--grey-light)}
.adm-prod-name{font-family:'Syne',sans-serif;font-size:.85rem;font-weight:600}
.adm-prod-cat{font-family:'DM Mono',monospace;font-size:.6rem;letter-spacing:.1em;color:var(--text-muted)}
.adm-price-input{width:120px;padding:.5rem .8rem;border:1px solid var(--border);font-family:'DM Mono',monospace;font-size:.78rem;letter-spacing:.06em;outline:none;transition:border-color var(--tf)}
.adm-price-input:focus{border-color:var(--text)}
.adm-img-label{display:inline-flex;align-items:center;gap:.4rem;font-family:'DM Mono',monospace;font-size:.62rem;letter-spacing:.15em;text-transform:uppercase;padding:.45rem .9rem;border:1px solid var(--border);cursor:pointer;transition:var(--t);white-space:nowrap}
.adm-img-label:hover{background:var(--text);color:var(--white)}
.adm-img-input{display:none}
.adm-save{width:100%;margin-top:2rem;padding:1rem;background:var(--text);color:var(--white);font-family:'DM Mono',monospace;font-size:.7rem;letter-spacing:.2em;text-transform:uppercase;cursor:pointer;border:none;transition:var(--t)}
.adm-save:hover{background:var(--red)}
.adm-success{font-family:'DM Mono',monospace;font-size:.65rem;letter-spacing:.15em;text-transform:uppercase;color:var(--green);text-align:center;margin-top:.8rem;display:none}
#admin-lock{padding:3rem;text-align:center}
#admin-lock h2{font-family:'Bebas Neue',sans-serif;font-size:2.5rem;margin-bottom:1.5rem}
.lock-inp{width:100%;max-width:320px;padding:.9rem 1.2rem;border:1.5px solid var(--border);font-family:'DM Mono',monospace;font-size:.85rem;letter-spacing:.1em;outline:none;text-align:center;margin-bottom:1rem;display:block;margin:0 auto 1rem}
.lock-btn{padding:.9rem 2.5rem;background:var(--text);color:var(--white);font-family:'DM Mono',monospace;font-size:.68rem;letter-spacing:.2em;text-transform:uppercase;cursor:pointer;border:none;transition:var(--t)}
.lock-btn:hover{background:var(--red)}
.lock-err{font-family:'DM Mono',monospace;font-size:.62rem;letter-spacing:.1em;color:var(--red);margin-top:.6rem;display:none;text-align:center}

/* ── RESPONSIVE ─────────────────────────────── */
@media(max-width:1024px){
  .pgrid{grid-template-columns:repeat(3,1fr)}
  .cat-grid{grid-template-columns:repeat(3,1fr)}
  .drop-grid{grid-template-columns:1fr}
  .drop-sidebar{flex-direction:row}
  .ft-grid{grid-template-columns:1fr 1fr;gap:3rem}
  .brand-inner{grid-template-columns:1fr;gap:3rem}
  .logo-grid{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:768px){
  .container{padding:0 1.5rem}
  .nav-links{display:none}
  .hbg{display:flex}
  .pgrid{grid-template-columns:repeat(2,1fr)}
  .cat-grid{grid-template-columns:repeat(2,1fr)}
  .cap-split{grid-template-columns:1fr}
  .cap-img-wrap{display:none}
  .nl-inner{grid-template-columns:1fr}
  .pm-inner{grid-template-columns:1fr}
  .pm-gal{aspect-ratio:4/3}
  .brand-stats{grid-template-columns:1fr}
  .ft-grid{grid-template-columns:1fr}
  .logo-grid{grid-template-columns:repeat(2,1fr)}
  .adm-product-row{grid-template-columns:1fr 1fr}
}
</style>
</head>
<body>

<!-- CURSOR -->
<div id="cursor"><div id="cursor-dot"></div><div id="cursor-ring"></div></div>

<!-- NAV -->
<nav id="nav">
  <div class="nav-logo" id="logo-click-target" title="Click 5× for admin">
    <!-- Stop sign logo inline -->
    <svg width="30" height="30" viewBox="0 0 60 60" fill="none" xmlns="http://www.w3.org/2000/svg">
      <polygon points="18 2, 42 2, 58 18, 58 42, 42 58, 18 58, 2 42, 2 18" fill="#C8102E" stroke="#C8102E" stroke-width="1"/>
      <line x1="8" y1="52" x2="52" y2="8" stroke="white" stroke-width="2.5"/>
      <text x="30" y="34" text-anchor="middle" font-family="DM Mono,monospace" font-size="9" fill="white" letter-spacing="1.5" font-weight="400">label</text>
    </svg>
    <span class="nav-logo-word">NO LABEL</span>
  </div>
  <ul class="nav-links">
    <li><a href="#shop">Shop</a></li>
    <li><a href="#cap">Caps</a></li>
    <li><a href="#drop">Drops</a></li>
    <li><a href="#brand">Brand</a></li>
    <li><a href="#sizing">Sizing</a></li>
  </ul>
  <div class="nav-actions">
    <a href="#" onclick="return false">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="11" cy="11" r="7"/><path d="m21 21-4.35-4.35"/></svg>
    </a>
    <button id="cart-btn" onclick="toggleCart()">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg>
      CART <span id="cc">0</span>
    </button>
    <button class="hbg" id="hbg" onclick="toggleMob()"><span></span><span></span><span></span></button>
  </div>
</nav>

<!-- MOBILE MENU -->
<div id="mob">
  <ul class="mob-links">
    <li><a href="#shop" onclick="toggleMob()">Shop</a></li>
    <li><a href="#cap" onclick="toggleMob()">Caps</a></li>
    <li><a href="#drop" onclick="toggleMob()">Drops</a></li>
    <li><a href="#brand" onclick="toggleMob()">Brand</a></li>
    <li><a href="#sizing" onclick="toggleMob()">Sizing</a></li>
  </ul>
  <p style="font-family:'DM Mono',monospace;font-size:.62rem;letter-spacing:.2em;color:rgba(255,255,255,.2);text-transform:uppercase;">NO LABEL — EST. MMXXIV</p>
</div>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg">
    <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&w=1600&q=80" alt="Streetwear hero" loading="eager"/>
  </div>
  <div class="hero-grain"></div>
  <div class="hero-content">
    <p class="hero-eyebrow">Collection 001 — Now Available in Nairobi</p>
    <h1 class="hero-title">NO<br><em>LABEL</em></h1>
    <p class="hero-sub">Anti-hype. Anti-logo. Every piece carries only one mark — the mark of nothing. That's the point.</p>
    <div class="hero-ctas">
      <button class="btn-p" onclick="document.getElementById('shop').scrollIntoView({behavior:'smooth'})"><span>Shop The Drop</span></button>
      <button class="btn-s" onclick="document.getElementById('brand').scrollIntoView({behavior:'smooth'})">Our Philosophy</button>
    </div>
  </div>
  <div class="hero-scroll">
    <span>Scroll</span>
    <div class="sline"></div>
  </div>
</section>

<!-- TICKER -->
<div class="ticker">
  <div class="ticker-inner">
    <span class="t-item">NO LABEL</span><span class="t-sep">◆</span>
    <span class="t-item">DROP 001</span><span class="t-sep">◆</span>
    <span class="t-item">Anti-Brand. Anti-Hype.</span><span class="t-sep">◆</span>
    <span class="t-item">Fitted Caps — Nairobi</span><span class="t-sep">◆</span>
    <span class="t-item">Free Delivery Over KES 5,000</span><span class="t-sep">◆</span>
    <span class="t-item">NO LABEL</span><span class="t-sep">◆</span>
    <span class="t-item">DROP 001</span><span class="t-sep">◆</span>
    <span class="t-item">Anti-Brand. Anti-Hype.</span><span class="t-sep">◆</span>
    <span class="t-item">Fitted Caps — Nairobi</span><span class="t-sep">◆</span>
    <span class="t-item">Free Delivery Over KES 5,000</span><span class="t-sep">◆</span>
    <span class="t-item">NO LABEL</span><span class="t-sep">◆</span>
    <span class="t-item">DROP 001</span><span class="t-sep">◆</span>
    <span class="t-item">Anti-Brand. Anti-Hype.</span><span class="t-sep">◆</span>
    <span class="t-item">Fitted Caps — Nairobi</span><span class="t-sep">◆</span>
    <span class="t-item">Free Delivery Over KES 5,000</span><span class="t-sep">◆</span>
  </div>
</div>

<!-- LOGO VARIANTS -->
<section id="logos">
  <div class="container">
    <div class="sec-hdr reveal">
      <div><p class="sec-label">Identity</p><h2 class="sec-title">The Mark</h2></div>
      <p style="font-family:'DM Mono',monospace;font-size:.67rem;letter-spacing:.12em;color:var(--text-muted);max-width:340px;line-height:1.7;">Four treatments of the NO LABEL mark. One idea: the most powerful logo is the one that crosses itself out.</p>
    </div>
    <div class="logo-grid reveal">
      <!-- Logo 1: Classic stop sign, red fill -->
      <div class="logo-card red-bg">
        <svg width="80" height="80" viewBox="0 0 80 80" fill="none">
          <polygon points="24 3, 56 3, 77 24, 77 56, 56 77, 24 77, 3 56, 3 24" fill="#C8102E" stroke="rgba(255,255,255,0.2)" stroke-width="1.5"/>
          <line x1="12" y1="68" x2="68" y2="12" stroke="white" stroke-width="3"/>
          <text x="40" y="44" text-anchor="middle" font-family="DM Mono,monospace" font-size="11" fill="white" letter-spacing="2" opacity=".9">label</text>
        </svg>
        <span class="logo-card-label">Primary Mark — Red</span>
      </div>
      <!-- Logo 2: Black outline stop sign -->
      <div class="logo-card">
        <svg width="80" height="80" viewBox="0 0 80 80" fill="none">
          <polygon points="24 3, 56 3, 77 24, 77 56, 56 77, 24 77, 3 56, 3 24" fill="none" stroke="#0A0A0A" stroke-width="2"/>
          <line x1="12" y1="68" x2="68" y2="12" stroke="#C8102E" stroke-width="2.5"/>
          <text x="40" y="44" text-anchor="middle" font-family="DM Mono,monospace" font-size="11" fill="#0A0A0A" letter-spacing="2" opacity=".7">label</text>
        </svg>
        <span class="logo-card-label">Outline Mark — Light BG</span>
      </div>
      <!-- Logo 3: Green jungle version -->
      <div class="logo-card green-bg">
        <svg width="80" height="80" viewBox="0 0 80 80" fill="none">
          <polygon points="24 3, 56 3, 77 24, 77 56, 56 77, 24 77, 3 56, 3 24" fill="#1A3C2A" stroke="rgba(255,255,255,0.2)" stroke-width="1.5"/>
          <line x1="12" y1="68" x2="68" y2="12" stroke="#C8102E" stroke-width="3"/>
          <text x="40" y="44" text-anchor="middle" font-family="DM Mono,monospace" font-size="11" fill="white" letter-spacing="2" opacity=".85">label</text>
        </svg>
        <span class="logo-card-label">Green Colourway</span>
      </div>
      <!-- Logo 4: White on black -->
      <div class="logo-card dark">
        <svg width="80" height="80" viewBox="0 0 80 80" fill="none">
          <polygon points="24 3, 56 3, 77 24, 77 56, 56 77, 24 77, 3 56, 3 24" fill="none" stroke="rgba(255,255,255,0.65)" stroke-width="2"/>
          <line x1="12" y1="68" x2="68" y2="12" stroke="rgba(255,255,255,0.65)" stroke-width="2.5"/>
          <text x="40" y="44" text-anchor="middle" font-family="DM Mono,monospace" font-size="11" fill="rgba(255,255,255,0.6)" letter-spacing="2">label</text>
        </svg>
        <span class="logo-card-label">Ghost Mark — Dark BG</span>
      </div>
    </div>
  </div>
</section>

<!-- FEATURED DROP -->
<section id="drop">
  <div class="container">
    <div class="sec-hdr reveal"><div><p class="sec-label">Featured</p><h2 class="sec-title">Drop 001</h2></div><a href="#shop" class="lnk">View All</a></div>
    <div class="drop-grid reveal">
      <div class="drop-main" onclick="openProduct('cap-001')">
        <img src="https://images.unsplash.com/photo-1588850561407-ed78c282e89b?auto=format&fit=crop&w=900&q=80" alt="Fitted Cap" id="hero-cap-img"/>
        <div class="drop-overlay">
          <span class="drop-tag">Drop 001 — Hero Piece</span>
          <div class="drop-name">FITTED<br>CAP 001</div>
          <div class="drop-price" id="hero-cap-price">KES 12,500</div>
        </div>
      </div>
      <div class="drop-sidebar">
        <div class="drop-side" onclick="openProduct('tee-001')">
          <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=700&q=80" alt="Oversized Tee" id="hero-tee-img"/>
          <div class="drop-side-overlay">
            <div class="drop-side-name">NL CIRCLE TEE</div>
            <div class="drop-side-price" id="hero-tee-price">KES 8,200</div>
          </div>
        </div>
        <div class="drop-side" onclick="openProduct('hoodie-001')">
          <img src="https://images.unsplash.com/photo-1556821840-3a63f15732ce?auto=format&fit=crop&w=700&q=80" alt="Hoodie" id="hero-hoodie-img"/>
          <div class="drop-side-overlay">
            <div class="drop-side-name">TACTICAL HOODIE</div>
            <div class="drop-side-price" id="hero-hoodie-price">KES 17,800</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CATEGORIES -->
<section id="cats">
  <div class="container">
    <div class="sec-hdr reveal" style="border-color:rgba(255,255,255,.07);">
      <div><p class="sec-label" style="color:rgba(255,255,255,.28);">Browse</p><h2 class="sec-title">Categories</h2></div>
      <a href="#shop" class="lnk">View All</a>
    </div>
    <div class="cat-grid reveal">
      <div class="cat-item" onclick="filterP('caps')">
        <div class="cat-num">01</div><div class="cat-name">Caps</div><div class="cat-count">6 pieces</div>
      </div>
      <div class="cat-item green-accent" onclick="filterP('tees')">
        <div class="cat-num">02</div><div class="cat-name">Tees</div><div class="cat-count">8 pieces</div>
      </div>
      <div class="cat-item" onclick="filterP('hoodies')">
        <div class="cat-num">03</div><div class="cat-name">Hoodies</div><div class="cat-count">5 pieces</div>
      </div>
      <div class="cat-item green-accent" onclick="filterP('sweats')">
        <div class="cat-num">04</div><div class="cat-name">Sweats</div><div class="cat-count">4 pieces</div>
      </div>
      <div class="cat-item" onclick="filterP('jeans')">
        <div class="cat-num">05</div><div class="cat-name">Jeans</div><div class="cat-count">3 pieces</div>
      </div>
    </div>
  </div>
</section>

<!-- SHOP -->
<section id="shop">
  <div class="container">
    <div class="sec-hdr reveal"><div><p class="sec-label">All Products</p><h2 class="sec-title">The Collection</h2></div><span style="font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.15em;color:var(--text-muted);" id="p-count">26 pieces</span></div>
    <div class="filters-bar reveal" id="fbar">
      <button class="f-btn active" onclick="filterP('all')">All</button>
      <button class="f-btn" onclick="filterP('caps')">Caps</button>
      <button class="f-btn" onclick="filterP('tees')">Tees</button>
      <button class="f-btn" onclick="filterP('hoodies')">Hoodies</button>
      <button class="f-btn" onclick="filterP('sweats')">Sweats</button>
      <button class="f-btn" onclick="filterP('jeans')">Jeans</button>
    </div>
    <div class="pgrid" id="pgrid"></div>
  </div>
</section>

<!-- CAP SPOTLIGHT -->
<section id="cap">
  <div class="container">
    <div class="cap-split">
      <div class="reveal">
        <p class="cap-label">Signature Piece</p>
        <h2 class="cap-hl">THE<br>FITTED<br><em>CAP</em></h2>
        <p class="cap-desc">The NO LABEL fitted cap. Structured 6-panel. Premium wool-blend shell. The stop-sign mark — embroidered front-centre, quiet but commanding.</p>
        <div class="cap-feats">
          <div class="cap-feat"><span class="cap-feat-dot"></span>Premium wool-nylon blend shell</div>
          <div class="cap-feat"><span class="cap-feat-dot"></span>Structured flat brim, metal buckle back</div>
          <div class="cap-feat"><span class="cap-feat-dot"></span>Embroidered NL stop-sign mark, centred</div>
          <div class="cap-feat"><span class="cap-feat-dot"></span>Sizes: S/M — M/L — L/XL</div>
          <div class="cap-feat"><span class="cap-feat-dot"></span>4 colourways: Black, Cinder, Olive, Red</div>
        </div>
        <a href="#shop" class="cap-cta">Shop All Caps</a>
      </div>
      <div class="cap-img-wrap reveal d2">
        <img src="https://images.unsplash.com/photo-1576871337622-98d48d1cf531?auto=format&fit=crop&w=900&q=80" alt="Cap lifestyle shot"/>
        <div class="cap-float"><div class="cap-fl">From</div><div class="cap-fv">KES 12,500</div></div>
      </div>
    </div>
  </div>
</section>

<!-- BRAND -->
<section id="brand">
  <div class="container">
    <div class="brand-inner">
      <div class="reveal">
        <p class="sec-label" style="color:rgba(255,255,255,.25);">Identity</p>
        <div style="margin-top:1.5rem;">
          <svg width="64" height="64" viewBox="0 0 80 80" fill="none">
            <polygon points="24 3,56 3,77 24,77 56,56 77,24 77,3 56,3 24" fill="none" stroke="rgba(255,255,255,0.4)" stroke-width="1.5"/>
            <line x1="12" y1="68" x2="68" y2="12" stroke="rgba(200,16,46,0.7)" stroke-width="2"/>
            <text x="40" y="44" text-anchor="middle" font-family="DM Mono,monospace" font-size="11" fill="rgba(255,255,255,0.4)" letter-spacing="2">label</text>
          </svg>
          <p style="font-family:'DM Mono',monospace;font-size:.63rem;letter-spacing:.12em;color:rgba(255,255,255,.3);line-height:1.85;max-width:220px;margin-top:1.2rem;">The octagon. The line. The word crossed out. A mark that means: no mark.</p>
        </div>
      </div>
      <div class="reveal d2">
        <h2 class="brand-manifesto">WEAR<br>NOTHING<br><em>LOUDER</em></h2>
        <p class="brand-body">NO LABEL was built on a contradiction: the most powerful brand statement is no statement at all. We stripped back every logo, every collab, every seasonal hype cycle — and what was left was craft, silhouette, and intention.</p>
        <p class="brand-body">Every piece carries a single quiet mark — a stop sign with the word "label" crossed out. It's not irony. It's a belief: that what you wear should speak to the person wearing it, not the algorithm watching.</p>
        <div class="brand-stats">
          <div class="bstat"><div class="bstat-n">001</div><div class="bstat-l">Drop Released</div></div>
          <div class="bstat"><div class="bstat-n">26</div><div class="bstat-l">Pieces</div></div>
          <div class="bstat"><div class="bstat-n">0</div><div class="bstat-l">Collaborations</div></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SIZING -->
<section id="sizing">
  <div class="container">
    <div class="sec-hdr reveal"><div><p class="sec-label">Fit Guide</p><h2 class="sec-title">Sizing System</h2></div></div>
    <div class="reveal">
      <div class="sz-tabs" id="sztabs">
        <button class="sz-tab act" onclick="switchSz('tees',this)">Tees / Sweats</button>
        <button class="sz-tab" onclick="switchSz('hoodies',this)">Hoodies</button>
        <button class="sz-tab" onclick="switchSz('caps',this)">Caps</button>
        <button class="sz-tab" onclick="switchSz('jeans',this)">Jeans</button>
      </div>
      <div class="sz-wrap"><table class="sz" id="sztable"><thead id="szhead"></thead><tbody id="szbody"></tbody></table></div>
      <p class="sz-note">* All NL pieces are cut oversized by design. If you prefer a closer fit, size down one.</p>
    </div>
  </div>
</section>

<!-- NEWSLETTER -->
<section id="nl">
  <div class="container">
    <div class="nl-inner reveal">
      <div><h2 class="nl-title">FIRST<br>TO<br>KNOW</h2><p class="nl-sub">Drop alerts. No spam. No label.</p></div>
      <div>
        <div class="nl-form"><input class="nl-in" type="email" placeholder="your@email.com" id="nlemail"/><button class="nl-btn" onclick="subNL()">Subscribe</button></div>
        <p style="font-family:'DM Mono',monospace;font-size:.57rem;letter-spacing:.1em;color:rgba(255,255,255,.25);margin-top:.7rem;">No logos. No hype. Early drops only.</p>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="container">
    <div class="ft-grid">
      <div class="ft-brand">
        <div style="display:flex;align-items:center;gap:.8rem;">
          <svg width="28" height="28" viewBox="0 0 60 60" fill="none"><polygon points="18 2,42 2,58 18,58 42,42 58,18 58,2 42,2 18" fill="#C8102E"/><line x1="8" y1="52" x2="52" y2="8" stroke="white" stroke-width="2.5"/><text x="30" y="34" text-anchor="middle" font-family="monospace" font-size="9" fill="white" letter-spacing="1.5">label</text></svg>
          <span style="font-family:'Bebas Neue',sans-serif;font-size:1.35rem;letter-spacing:.12em;color:rgba(255,255,255,.75);">NO LABEL</span>
        </div>
        <p>Anti-brand streetwear. Built on craft, not hype. Every piece carries only one mark — the mark of nothing.</p>
      </div>
      <div><p class="ft-col-t">Shop</p><ul class="ft-links"><li><a href="#">New Arrivals</a></li><li><a href="#">Caps</a></li><li><a href="#">Tees</a></li><li><a href="#">Hoodies</a></li><li><a href="#">Sweats</a></li><li><a href="#">Jeans</a></li></ul></div>
      <div><p class="ft-col-t">Brand</p><ul class="ft-links"><li><a href="#">Philosophy</a></li><li><a href="#">Drop Calendar</a></li><li><a href="#">Lookbook</a></li><li><a href="#">Stockists</a></li></ul></div>
      <div><p class="ft-col-t">Support</p><ul class="ft-links"><li><a href="#">Sizing Guide</a></li><li><a href="#">Shipping & Returns</a></li><li><a href="#">Care Guide</a></li><li><a href="#">Contact</a></li></ul></div>
    </div>
    <div class="ft-bot"><p class="ft-copy">© 2024 NO LABEL. All rights reserved. Nairobi, Kenya.</p><div class="ft-soc"><a href="#">Instagram</a><a href="#">TikTok</a><a href="#">X</a></div></div>
  </div>
</footer>

<!-- CART -->
<div id="co" onclick="toggleCart()"></div>
<div id="cs">
  <div class="cart-hdr"><h3 class="cart-title">YOUR BAG</h3><button class="cart-x" onclick="toggleCart()">✕</button></div>
  <div class="cart-items" id="citems">
    <div class="cart-empty" id="cempty"><svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1"><path d="M6 2 3 6v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 0 1-8 0"/></svg><p>Your bag is empty</p></div>
  </div>
  <div class="cart-ftr" id="cftr" style="display:none">
    <div class="cart-sub"><span>Subtotal</span><strong id="ctotal">KES 0</strong></div>
    <button class="cart-co">Proceed to Checkout →</button>
    <p class="cart-note">Free delivery on orders over KES 5,000</p>
  </div>
</div>

<!-- PRODUCT MODAL -->
<div id="mo" onclick="closeModal()"></div>
<div id="pm">
  <button class="pm-x" onclick="closeModal()">✕</button>
  <div class="pm-inner">
    <div class="pm-gal"><img id="pm-img" src="" alt="Product"/></div>
    <div class="pm-info">
      <p class="pm-tag" id="pm-tag"></p>
      <h3 class="pm-name" id="pm-name"></h3>
      <p class="pm-price" id="pm-price"></p>
      <p class="pm-sl">Select Size <span class="sgl" onclick="document.getElementById('sizing').scrollIntoView({behavior:'smooth'});closeModal()">Size Guide</span></p>
      <div class="sz-opts" id="pm-sizes"></div>
      <p class="cl-l">Colour</p>
      <div class="cl-opts" id="pm-colors"></div>
      <button class="pm-add" onclick="addToCart()">Add to Bag</button>
      <div>
        <button class="pm-acc-toggle" onclick="togAcc('pa1')">Details</button>
        <div class="pm-acc-body" id="pa1"></div>
        <button class="pm-acc-toggle" onclick="togAcc('pa2')">Materials & Care</button>
        <div class="pm-acc-body" id="pa2"></div>
        <button class="pm-acc-toggle" onclick="togAcc('pa3')">Shipping & Returns</button>
        <div class="pm-acc-body" id="pa3">Standard delivery: 2–4 days (Nairobi), 5–7 days (rest of Kenya).<br>Free on orders over KES 5,000. Returns within 14 days.</div>
      </div>
    </div>
  </div>
</div>

<!-- ADMIN PANEL -->
<div id="admin-overlay">
  <div id="admin-panel">
    <div class="adm-hdr">
      <h2 class="adm-title">ADMIN — NO LABEL</h2>
      <button class="adm-x" onclick="closeAdmin()">✕</button>
    </div>
    <div id="admin-lock">
      <h2>Admin Access</h2>
      <p style="font-family:'DM Mono',monospace;font-size:.68rem;letter-spacing:.1em;color:var(--text-muted);margin-bottom:1.5rem;">Enter password to manage products.</p>
      <input class="lock-inp" type="password" id="admin-pass" placeholder="Password" onkeydown="if(event.key==='Enter')adminLogin()"/>
      <br/><button class="lock-btn" onclick="adminLogin()">Enter</button>
      <p class="lock-err" id="lock-err">Incorrect password</p>
    </div>
    <div id="admin-content" style="display:none">
      <div class="adm-body">
        <p class="adm-section-title">Product Prices & Images</p>
        <div id="adm-products"></div>
        <button class="adm-save" onclick="saveAdmin()">Save All Changes</button>
        <p class="adm-success" id="adm-success">✓ Changes saved successfully</p>
      </div>
    </div>
  </div>
</div>

<script>
// ── CURSOR ──────────────────────────────────────────
const dot=document.getElementById('cursor-dot'),ring=document.getElementById('cursor-ring');
let mx=0,my=0,rx=0,ry=0;
document.addEventListener('mousemove',e=>{mx=e.clientX;my=e.clientY});
(function loop(){dot.style.left=mx+'px';dot.style.top=my+'px';rx+=(mx-rx)*.12;ry+=(my-ry)*.12;ring.style.left=rx+'px';ring.style.top=ry+'px';requestAnimationFrame(loop)})();
document.querySelectorAll('a,button,.pc,.drop-main,.drop-side,.cat-item,.sz-b,.csw').forEach(el=>{
  el.addEventListener('mouseenter',()=>document.body.classList.add('ch'));
  el.addEventListener('mouseleave',()=>document.body.classList.remove('ch'));
});

// ── NAV SCROLL ──────────────────────────────────────
window.addEventListener('scroll',()=>document.getElementById('nav').classList.toggle('s',scrollY>60));

// ── MOBILE MENU ─────────────────────────────────────
let mobOpen=false;
function toggleMob(){
  mobOpen=!mobOpen;
  document.getElementById('mob').classList.toggle('open',mobOpen);
  const sp=document.querySelectorAll('.hbg span');
  if(mobOpen){sp[0].style.transform='translateY(6px) rotate(45deg)';sp[1].style.opacity='0';sp[2].style.transform='translateY(-6px) rotate(-45deg)'}
  else{sp.forEach(s=>{s.style.transform='';s.style.opacity=''})}
}

// ── PRODUCTS DATA ───────────────────────────────────
// Prices load from localStorage if admin has saved changes
const defaultProducts=[
  {id:'cap-001',name:'FITTED CAP 001',sub:'6-Panel Structured Wool-Blend',cat:'caps',price:12500,badge:'drop',colors:['#0A0A0A','#3D3D28','#18223A','#C8102E'],sizes:['S/M','M/L','L/XL'],img:'https://images.unsplash.com/photo-1588850561407-ed78c282e89b?auto=format&fit=crop&w=800&q=80',details:'Structured 6-panel fitted cap. Embroidered NO LABEL stop-sign mark, front-centre. Metal buckle back strap.',materials:'60% Wool / 40% Nylon. Spot clean only. Do not machine wash.'},
  {id:'cap-002',name:'FITTED CAP 002',sub:'Low-Profile Unstructured',cat:'caps',price:12500,badge:'new',colors:['#0A0A0A','#C8102E','#3D3D28'],sizes:['S/M','M/L','L/XL'],img:'https://images.unsplash.com/photo-1534215754734-18e55d13e346?auto=format&fit=crop&w=800&q=80',details:'Low-profile 6-panel. Soft unstructured crown. Tonal embroidery.',materials:'100% Cotton twill. Spot clean only.'},
  {id:'cap-003',name:'TACTICAL CAP',sub:'Nylon-Ripstop Shell',cat:'caps',price:14500,badge:'new',colors:['#3D3D28','#1A3C2A','#0A0A0A'],sizes:['S/M','M/L','L/XL'],img:'https://images.unsplash.com/photo-1521369967216-a5200e47d478?auto=format&fit=crop&w=800&q=80',details:'Technical nylon ripstop. D-ring side loop. Adjustable snapback.',materials:'100% Nylon ripstop shell. Wipe clean.'},
  {id:'tee-001',name:'NL CIRCLE TEE',sub:'Oversized Heavyweight Cotton',cat:'tees',price:8200,badge:'drop',colors:['#0A0A0A','#F2F0EB','#3D3D28'],sizes:['XS','S','M','L','XL','XXL'],img:'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=800&q=80',details:'Heavyweight 280gsm cotton. Oversized boxy fit. Chest-print NO LABEL stop-sign mark.',materials:'100% Combed cotton. Machine wash cold, inside out.'},
  {id:'tee-002',name:'VOID TEE',sub:'Cotton-Modal Blend',cat:'tees',price:8200,badge:'new',colors:['#0A0A0A','#18223A','#1A3C2A'],sizes:['XS','S','M','L','XL'],img:'https://images.unsplash.com/photo-1583743814966-8936f5b7be1a?auto=format&fit=crop&w=800&q=80',details:'Soft cotton-modal blend. Relaxed oversized silhouette. Tone-on-tone back print.',materials:'60% Cotton / 40% Modal. Machine wash cold.'},
  {id:'tee-003',name:'UTILITY LONG-SLEEVE',sub:'Heavyweight Drop-Shoulder',cat:'tees',price:9500,badge:'',colors:['#0A0A0A','#3D3D28','#BEBEBE'],sizes:['XS','S','M','L','XL'],img:'https://images.unsplash.com/photo-1618354691373-d851c5c3a990?auto=format&fit=crop&w=800&q=80',details:'Drop-shoulder long sleeve. Ribbed cuffs. Woven label replaced with stamp print.',materials:'100% Heavyweight cotton. Machine wash cold.'},
  {id:'hoodie-001',name:'TACTICAL HOODIE',sub:'400gsm French Terry',cat:'hoodies',price:17800,badge:'drop',colors:['#0A0A0A','#3D3D28','#18223A','#3D6650'],sizes:['XS','S','M','L','XL'],img:'https://images.unsplash.com/photo-1556821840-3a63f15732ce?auto=format&fit=crop&w=800&q=80',details:'400gsm French terry. Oversized fit. Kangaroo pocket. Embossed stop-sign mark on chest.',materials:'80% Cotton / 20% Polyester. Machine wash cold, inside out.'},
  {id:'hoodie-002',name:'VOID PULLOVER',sub:'Heavyweight Loopback Terry',cat:'hoodies',price:17800,badge:'new',colors:['#0A0A0A','#1A3C2A'],sizes:['XS','S','M','L','XL','XXL'],img:'https://images.unsplash.com/photo-1578768079052-aa76e52ff9ea?auto=format&fit=crop&w=800&q=80',details:'Heavy loopback terry. Raglan sleeves. Minimalist cross-out print.',materials:'100% Heavyweight cotton. Machine wash 30°C.'},
  {id:'sweat-001',name:'NL CREW SWEAT',sub:'360gsm French Terry',cat:'sweats',price:14200,badge:'new',colors:['#0A0A0A','#3D3D28','#F2F0EB'],sizes:['XS','S','M','L','XL'],img:'https://images.unsplash.com/photo-1620799140408-edc6dcb6d633?auto=format&fit=crop&w=800&q=80',details:'Crew neck sweatshirt. 360gsm French terry. Dropped shoulder. Ribbed hem and cuffs.',materials:'80% Cotton / 20% Polyester. Machine wash cold.'},
  {id:'sweat-002',name:'TACTICAL SWEATPANT',sub:'Tapered Cotton-Nylon',cat:'sweats',price:16500,badge:'drop',colors:['#0A0A0A','#3D3D28','#18223A'],sizes:['XS','S','M','L','XL'],img:'https://images.unsplash.com/photo-1591195853828-11db59a44f43?auto=format&fit=crop&w=800&q=80',details:'Tapered sweatpant. Zippered ankle. Two side pockets, one rear pocket. Tonal stop-sign mark.',materials:'70% Cotton / 30% Nylon. Machine wash cold.'},
  {id:'jean-001',name:'NL RELAXED JEAN',sub:'12oz Japanese Selvedge',cat:'jeans',price:21500,badge:'new',colors:['#18223A','#0A0A0A','#BEBEBE'],sizes:['28','30','32','34','36'],img:'https://images.unsplash.com/photo-1542272604-787c3835535d?auto=format&fit=crop&w=800&q=80',details:'Relaxed straight cut. 12oz Japanese selvedge denim. Stop-sign leather back patch.',materials:'100% Cotton selvedge denim. Machine wash cold, inside out.'},
  {id:'jean-002',name:'UTILITY CARGO PANT',sub:'Ripstop Cotton',cat:'jeans',price:19500,badge:'',colors:['#3D3D28','#0A0A0A','#1A3C2A'],sizes:['28','30','32','34','36'],img:'https://images.unsplash.com/photo-1624378439575-d8705ad7ae80?auto=format&fit=crop&w=800&q=80',details:'4-pocket cargo. Ripstop cotton. Adjustable hem. Rubberised stop-sign tag.',materials:'100% Cotton ripstop. Machine wash cold.'},
];

// Load overrides from localStorage
function loadProducts(){
  const saved=localStorage.getItem('nl_products');
  if(saved){
    const s=JSON.parse(saved);
    return defaultProducts.map(p=>{
      const o=s.find(x=>x.id===p.id);
      return o?{...p,price:o.price,img:o.img||p.img}:p;
    });
  }
  return defaultProducts;
}
let products=loadProducts();

// ── FORMAT PRICE ─────────────────────────────────────
function fmt(p){return'KES '+Number(p).toLocaleString('en-KE')}

// ── RENDER PRODUCTS ──────────────────────────────────
function renderProducts(filter='all'){
  const grid=document.getElementById('pgrid');
  const list=filter==='all'?products:products.filter(p=>p.cat===filter);
  document.getElementById('p-count').textContent=list.length+' pieces';
  grid.innerHTML=list.map(p=>`
    <div class="pc" data-id="${p.id}" onclick="openProduct('${p.id}')">
      <div class="pc-img">
        <img src="${p.img}" alt="${p.name}" loading="lazy" onerror="this.src='https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=800&q=80'"/>
        ${p.badge?`<div class="pb pb-${p.badge==='drop'?'drop':p.badge==='new'?'new':p.badge==='green'?'green':'sold'}">${p.badge.toUpperCase()}</div>`:''}
        <div class="pqa">Quick Add</div>
      </div>
      <div class="pc-info">
        <div class="pc-name">${p.name}</div>
        <div class="pc-sub">${p.sub}</div>
        <div class="pc-price">${fmt(p.price)}</div>
        <div class="pc-swatches">${p.colors.map((c,i)=>`<div class="sw${i===0?' act':''}" style="background:${c}" onclick="event.stopPropagation()"></div>`).join('')}</div>
      </div>
    </div>`).join('');
  document.querySelectorAll('.pc').forEach(el=>{
    el.addEventListener('mouseenter',()=>document.body.classList.add('ch'));
    el.addEventListener('mouseleave',()=>document.body.classList.remove('ch'));
  });
}
renderProducts();

function filterP(cat){
  document.querySelectorAll('.f-btn').forEach(b=>b.classList.remove('active'));
  const map={all:'All',caps:'Caps',tees:'Tees',hoodies:'Hoodies',sweats:'Sweats',jeans:'Jeans'};
  document.querySelectorAll('.f-btn').forEach(b=>{if(b.textContent===map[cat])b.classList.add('active')});
  renderProducts(cat);
  document.getElementById('shop').scrollIntoView({behavior:'smooth'});
}

// ── PRODUCT MODAL ────────────────────────────────────
let curP=null,selSz=null;
function openProduct(id){
  curP=products.find(p=>p.id===id);
  if(!curP)return;
  document.getElementById('pm-tag').textContent=curP.cat.charAt(0).toUpperCase()+curP.cat.slice(1);
  document.getElementById('pm-name').textContent=curP.name;
  document.getElementById('pm-price').textContent=fmt(curP.price);
  document.getElementById('pm-img').src=curP.img;
  selSz=null;
  document.getElementById('pm-sizes').innerHTML=curP.sizes.map(s=>`<button class="sz-b" onclick="selSize(this,'${s}')">${s}</button>`).join('');
  document.getElementById('pm-colors').innerHTML=curP.colors.map((c,i)=>`<div class="csw${i===0?' act':''}" style="background:${c}" onclick="selColor(this)"></div>`).join('');
  document.getElementById('pa1').innerHTML=curP.details||'';
  document.getElementById('pa2').innerHTML=curP.materials||'';
  document.querySelectorAll('.pm-acc-body,.pm-acc-toggle').forEach(e=>e.classList.remove('open'));
  document.getElementById('mo').classList.add('open');
  document.getElementById('pm').classList.add('open');
  document.body.style.overflow='hidden';
}
function closeModal(){
  document.getElementById('mo').classList.remove('open');
  document.getElementById('pm').classList.remove('open');
  document.body.style.overflow='';
}
function selSize(btn,sz){document.querySelectorAll('.sz-b').forEach(b=>b.classList.remove('act'));btn.classList.add('act');selSz=sz}
function selColor(el){document.querySelectorAll('.csw').forEach(c=>c.classList.remove('act'));el.classList.add('act')}
function togAcc(id){const c=document.getElementById(id),t=c.previousElementSibling;c.classList.toggle('open');t.classList.toggle('open')}

// ── CART ─────────────────────────────────────────────
let cartItems=[],cartOpen=false;
function toggleCart(){
  cartOpen=!cartOpen;
  document.getElementById('co').classList.toggle('open',cartOpen);
  document.getElementById('cs').classList.toggle('open',cartOpen);
  document.body.style.overflow=cartOpen?'hidden':'';
}
function addToCart(){
  if(!curP)return;
  const sz=selSz||curP.sizes[0];
  const ex=cartItems.find(i=>i.id===curP.id&&i.size===sz);
  if(ex)ex.qty++;
  else cartItems.push({...curP,size:sz,qty:1});
  renderCart();closeModal();
  setTimeout(()=>{if(!cartOpen)toggleCart()},200);
}
function renderCart(){
  const container=document.getElementById('citems'),empty=document.getElementById('cempty'),ftr=document.getElementById('cftr'),cc=document.getElementById('cc');
  const total=cartItems.reduce((a,i)=>a+i.qty,0);
  const val=cartItems.reduce((a,i)=>a+(i.price*i.qty),0);
  cc.textContent=total;cc.classList.toggle('v',total>0);
  if(!cartItems.length){empty.style.display='flex';ftr.style.display='none';container.querySelectorAll('.ci').forEach(e=>e.remove());return}
  empty.style.display='none';ftr.style.display='block';
  document.getElementById('ctotal').textContent=fmt(val);
  container.querySelectorAll('.ci').forEach(e=>e.remove());
  cartItems.forEach((item,idx)=>{
    const el=document.createElement('div');el.className='ci';
    el.innerHTML=`<img class="ci-img" src="${item.img}" alt="${item.name}" onerror="this.src='https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=200&q=60'"/><div><div class="ci-name">${item.name}</div><div class="ci-meta">${item.sub} — ${item.size}</div><div class="ci-qty"><button class="qb" onclick="chQty(${idx},-1)">−</button><span class="qv">${item.qty}</span><button class="qb" onclick="chQty(${idx},1)">+</button></div></div><div class="ci-price">${fmt(item.price)}</div>`;
    container.appendChild(el);
  });
}
function chQty(idx,d){cartItems[idx].qty+=d;if(cartItems[idx].qty<=0)cartItems.splice(idx,1);renderCart()}

// ── SIZING TABLE ─────────────────────────────────────
const szData={
  tees:{h:['Size','Chest (cm)','Length (cm)','Shoulder (cm)','Sleeve (cm)','Fit','Model'],r:[['XS','96–100','68','44','62','Oversized','175cm → XS'],['S','100–104','70','46','63','Oversized','180cm → S'],['M','106–110','73','48','64','Oversized','183cm → M'],['L','112–116','76','51','65','Oversized','186cm → L'],['XL','118–122','78','53','66','Oversized','190cm → XL'],['XXL','124–130','81','56','67','Oversized','—']]},
  hoodies:{h:['Size','Chest (cm)','Length (cm)','Shoulder (cm)','Sleeve (cm)','Fit','Model'],r:[['XS','100–104','68','46','64','Oversized','175cm → XS'],['S','104–108','70','48','65','Oversized','180cm → S'],['M','110–114','73','50','66','Oversized','183cm → M'],['L','116–120','76','53','67','Oversized','186cm → L'],['XL','122–128','79','55','68','Oversized','190cm → XL'],['XXL','130–136','82','58','69','Oversized','—']]},
  caps:{h:['Size','Head Circ. (cm)','Crown Height','Brim Length','Fit','Notes'],r:[['S/M','54–57','8cm','7cm','Fitted','Smaller head shapes'],['M/L','57–60','8.5cm','7cm','Fitted','Most popular — model size'],['L/XL','60–63','9cm','7.5cm','Fitted','Wider crown profile']]},
  jeans:{h:['Waist','Hip (cm)','Rise (cm)','Inseam (cm)','Leg Opening','Fit'],r:[['28','88–90','28','76','18cm','Relaxed'],['30','92–94','29','77','18.5cm','Relaxed'],['32','96–98','30','78','19cm','Relaxed'],['34','100–104','31','79','19.5cm','Relaxed'],['36','106–110','32','80','20cm','Relaxed']]}
};
function switchSz(tab,btn){
  document.querySelectorAll('.sz-tab').forEach(t=>t.classList.remove('act'));btn.classList.add('act');
  const d=szData[tab];
  document.getElementById('szhead').innerHTML='<tr>'+d.h.map(h=>`<th>${h}</th>`).join('')+'</tr>';
  document.getElementById('szbody').innerHTML=d.r.map(r=>'<tr>'+r.map(c=>`<td>${c}</td>`).join('')+'</tr>').join('');
}
switchSz('tees',document.querySelector('.sz-tab.act'));

// ── NEWSLETTER ───────────────────────────────────────
function subNL(){
  const inp=document.getElementById('nlemail');
  if(inp.value.includes('@')){
    const btn=document.querySelector('.nl-btn');
    btn.textContent='Subscribed ✓';btn.style.background='#1A3C2A';
    inp.value='';setTimeout(()=>{btn.textContent='Subscribe';btn.style.background=''},3000);
  }
}

// ── SCROLL REVEAL ────────────────────────────────────
const obs=new IntersectionObserver(entries=>{entries.forEach(e=>{if(e.isIntersecting)e.target.classList.add('v')})},{threshold:.08,rootMargin:'0px 0px -50px 0px'});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

// ── ADMIN ─────────────────────────────────────────────
const ADMIN_PASS='nolabel2024';
let adminUnlocked=false;
let logoClickCount=0,logoClickTimer;

document.getElementById('logo-click-target').addEventListener('click',()=>{
  logoClickCount++;
  clearTimeout(logoClickTimer);
  logoClickTimer=setTimeout(()=>{logoClickCount=0},2000);
  if(logoClickCount>=5){logoClickCount=0;openAdmin()}
});
document.addEventListener('keydown',e=>{
  if(e.ctrlKey&&e.shiftKey&&e.key==='A'){e.preventDefault();openAdmin()}
  if(e.key==='Escape'){
    closeModal();if(cartOpen)toggleCart();if(mobOpen)toggleMob();closeAdmin();
  }
});

function openAdmin(){
  document.getElementById('admin-overlay').classList.add('open');
  document.body.style.overflow='hidden';
  if(adminUnlocked)renderAdminProducts();
}
function closeAdmin(){
  document.getElementById('admin-overlay').classList.remove('open');
  document.body.style.overflow='';
}
function adminLogin(){
  const v=document.getElementById('admin-pass').value;
  if(v===ADMIN_PASS){
    adminUnlocked=true;
    document.getElementById('admin-lock').style.display='none';
    document.getElementById('admin-content').style.display='block';
    renderAdminProducts();
  } else {
    document.getElementById('lock-err').style.display='block';
    document.getElementById('admin-pass').value='';
  }
}
function renderAdminProducts(){
  const container=document.getElementById('adm-products');
  container.innerHTML=products.map(p=>`
    <div class="adm-product-row" data-id="${p.id}">
      <img class="adm-prod-img" src="${p.img}" alt="${p.name}" id="adm-img-${p.id}" onerror="this.src='https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=200&q=60'"/>
      <div><div class="adm-prod-name">${p.name}</div><div class="adm-prod-cat">${p.cat} — ${p.sub}</div></div>
      <input class="adm-price-input" type="number" value="${p.price}" id="adm-price-${p.id}" min="0" step="100"/>
      <label class="adm-img-label">
        📷 Upload Photo
        <input class="adm-img-input" type="file" accept="image/*" id="adm-file-${p.id}" onchange="previewAdminImg('${p.id}',this)"/>
      </label>
    </div>`).join('');
}
function previewAdminImg(id,input){
  if(!input.files[0])return;
  const reader=new FileReader();
  reader.onload=e=>{
    document.getElementById('adm-img-'+id).src=e.target.result;
    // Store in temp object
    window._adminImgOverrides=window._adminImgOverrides||{};
    window._adminImgOverrides[id]=e.target.result;
  };
  reader.readAsDataURL(input.files[0]);
}
function saveAdmin(){
  const saved=products.map(p=>{
    const priceEl=document.getElementById('adm-price-'+p.id);
    const newPrice=priceEl?parseInt(priceEl.value)||p.price:p.price;
    const newImg=(window._adminImgOverrides&&window._adminImgOverrides[p.id])||p.img;
    return{id:p.id,price:newPrice,img:newImg};
  });
  localStorage.setItem('nl_products',JSON.stringify(saved));
  products=loadProducts();
  renderProducts('all');
  // Update hero prices
  const cap=products.find(p=>p.id==='cap-001');
  const tee=products.find(p=>p.id==='tee-001');
  const hood=products.find(p=>p.id==='hoodie-001');
  if(cap&&document.getElementById('hero-cap-price'))document.getElementById('hero-cap-price').textContent=fmt(cap.price);
  if(tee&&document.getElementById('hero-tee-price'))document.getElementById('hero-tee-price').textContent=fmt(tee.price);
  if(hood&&document.getElementById('hero-hoodie-price'))document.getElementById('hero-hoodie-price').textContent=fmt(hood.price);
  const s=document.getElementById('adm-success');s.style.display='block';setTimeout(()=>s.style.display='none',3000);
  window._adminImgOverrides={};
}

// ── SWATCHES IN GRID ─────────────────────────────────
document.getElementById('pgrid').addEventListener('click',e=>{
  if(e.target.classList.contains('sw')){
    e.target.closest('.pc-swatches').querySelectorAll('.sw').forEach(s=>s.classList.remove('act'));
    e.target.classList.add('act');
  }
});
</script>
</body>
</html>