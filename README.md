<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Arvind Kumar — AI/ML & Data Science</title>
<meta name="description" content="Arvind Kumar — B.Tech CSE (AI/ML & Data Science). Python, TensorFlow, Flask, React. Building AI + Web projects." />
<meta name="theme-color" content="#6C63FF" />

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
/* ============================================================
   1. TOKENS
   ============================================================ */
:root{
  --accent:#6C63FF;
  --accent-2:#00C9A7;
  --grad:linear-gradient(135deg,#6C63FF 0%,#00C9A7 100%);
  --radius:18px;
  --radius-sm:12px;
  --maxw:1120px;
  --ease:cubic-bezier(.22,.68,.32,1);
}

[data-theme="dark"]{
  --bg:#07080f;
  --surface:#11131f;
  --surface-2:#181b2c;
  --text:#e9ebf7;
  --muted:#9aa0b8;
  --border:rgba(255,255,255,.09);
  --border-strong:rgba(255,255,255,.16);
  --nav-bg:rgba(7,8,15,.72);
  --shadow:0 22px 55px rgba(0,0,0,.55);
  --glow:0 0 0 1px rgba(108,99,255,.35), 0 18px 50px rgba(108,99,255,.22);
}

[data-theme="light"]{
  --bg:#f5f6fb;
  --surface:#ffffff;
  --surface-2:#f0f1f9;
  --text:#12142b;
  --muted:#5a6079;
  --border:rgba(18,20,43,.10);
  --border-strong:rgba(18,20,43,.20);
  --nav-bg:rgba(245,246,251,.78);
  --shadow:0 18px 44px rgba(18,20,43,.10);
  --glow:0 0 0 1px rgba(108,99,255,.30), 0 18px 44px rgba(108,99,255,.18);
}

/* ============================================================
   2. BASE
   ============================================================ */
*{margin:0;padding:0;box-sizing:border-box}

html{
  scroll-behavior:smooth;
  scroll-padding-top:96px;
}

body{
  font-family:'Inter',system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;
  background:var(--bg);
  color:var(--text);
  line-height:1.68;
  -webkit-font-smoothing:antialiased;
  overflow-x:hidden;
  transition:background .4s var(--ease), color .4s var(--ease);
}

body::before{
  content:'';
  position:fixed;
  inset:0;
  z-index:-1;
  pointer-events:none;
  background:
    radial-gradient(680px circle at 8% -8%, rgba(108,99,255,.20), transparent 62%),
    radial-gradient(620px circle at 94% 2%, rgba(0,201,167,.15), transparent 62%),
    radial-gradient(760px circle at 50% 112%, rgba(108,99,255,.13), transparent 62%);
}

[data-theme="light"] body::before{
  background:
    radial-gradient(680px circle at 8% -8%, rgba(108,99,255,.14), transparent 62%),
    radial-gradient(620px circle at 94% 2%, rgba(0,201,167,.12), transparent 62%),
    radial-gradient(760px circle at 50% 112%, rgba(108,99,255,.09), transparent 62%);
}

img{max-width:100%;display:block}
a{color:inherit;text-decoration:none}
button{font:inherit;cursor:pointer;border:none;background:none;color:inherit}

.wrap{
  width:min(var(--maxw),92vw);
  margin-inline:auto;
}

.grad{
  background:var(--grad);
  -webkit-background-clip:text;
  background-clip:text;
  color:transparent;
}

/* ============================================================
   3. SCROLL PROGRESS + NAV
   ============================================================ */
.progress{
  position:fixed;
  top:0;left:0;
  height:3px;width:0;
  background:var(--grad);
  z-index:200;
  transition:width .08s linear;
}

header{
  position:fixed;
  top:0;left:0;right:0;
  z-index:150;
  background:var(--nav-bg);
  backdrop-filter:blur(16px);
  -webkit-backdrop-filter:blur(16px);
  border-bottom:1px solid transparent;
  transition:border-color .3s var(--ease), box-shadow .3s var(--ease);
}

header.scrolled{
  border-bottom-color:var(--border);
  box-shadow:0 8px 30px rgba(0,0,0,.06);
}

.nav{
  display:flex;
  align-items:center;
  justify-content:space-between;
  height:70px;
}

.logo{
  font-weight:800;
  font-size:1.06rem;
  letter-spacing:-.01em;
  display:flex;
  align-items:center;
  gap:9px;
}

.logo-mark{
  display:grid;
  place-items:center;
  width:32px;height:32px;
  border-radius:10px;
  background:var(--grad);
  color:#fff;
  font-family:'Fira Code',monospace;
  font-size:.78rem;
  font-weight:600;
  letter-spacing:-.02em;
  box-shadow:0 6px 18px rgba(108,99,255,.35);
}

.nav-links{
  display:flex;
  align-items:center;
  gap:6px;
  list-style:none;
}

.nav-links a{
  position:relative;
  font-size:.9rem;
  font-weight:500;
  color:var(--muted);
  padding:8px 13px;
  border-radius:9px;
  transition:color .25s var(--ease), background .25s var(--ease);
}

.nav-links a:hover{color:var(--text);background:var(--surface-2)}
.nav-links a.active{color:var(--text)}
.nav-links a.active::after{
  content:'';
  position:absolute;
  left:13px;right:13px;bottom:2px;
  height:2px;
  border-radius:2px;
  background:var(--grad);
}

.nav-actions{
  display:flex;
  align-items:center;
  gap:10px;
}

.icon-btn{
  display:grid;
  place-items:center;
  width:40px;height:40px;
  border-radius:11px;
  border:1px solid var(--border);
  background:var(--surface);
  color:var(--text);
  transition:.25s var(--ease);
}

.icon-btn:hover{
  border-color:var(--accent);
  transform:translateY(-2px);
  box-shadow:0 8px 20px rgba(108,99,255,.22);
}

.icon-btn svg{width:18px;height:18px;fill:currentColor}

[data-theme="dark"] .sun-icon{display:block}
[data-theme="dark"] .moon-icon{display:none}
[data-theme="light"] .sun-icon{display:none}
[data-theme="light"] .moon-icon{display:block}

.hamburger{display:none}

/* ============================================================
   4. BUTTONS
   ============================================================ */
.btn{
  display:inline-flex;
  align-items:center;
  gap:9px;
  padding:13px 24px;
  border-radius:12px;
  font-size:.93rem;
  font-weight:600;
  letter-spacing:.01em;
  transition:.3s var(--ease);
  white-space:nowrap;
}

.btn svg{width:17px;height:17px;fill:currentColor}

.btn-primary{
  background:var(--grad);
  color:#fff;
  box-shadow:0 12px 30px rgba(108,99,255,.34);
}

.btn-primary:hover{
  transform:translateY(-3px);
  box-shadow:0 18px 40px rgba(108,99,255,.45);
}

.btn-ghost{
  border:1px solid var(--border-strong);
  color:var(--text);
  background:var(--surface);
}

.btn-ghost:hover{
  border-color:var(--accent);
  transform:translateY(-3px);
  box-shadow:0 12px 26px rgba(108,99,255,.18);
}

/* ============================================================
   5. HERO
   ============================================================ */
.hero{
  min-height:100vh;
  display:grid;
  grid-template-columns:1.1fr .9fr;
  gap:64px;
  align-items:center;
  padding:120px 0 90px;
}

.pill{
  display:inline-flex;
  align-items:center;
  gap:9px;
  padding:7px 15px;
  border-radius:999px;
  border:1px solid var(--border);
  background:var(--surface);
  font-size:.79rem;
  font-weight:600;
  color:var(--muted);
  letter-spacing:.02em;
  margin-bottom:26px;
}

.pulse{
  width:8px;height:8px;
  border-radius:50%;
  background:var(--accent-2);
  box-shadow:0 0 0 0 rgba(0,201,167,.7);
  animation:pulse 2s infinite;
}

@keyframes pulse{
  0%{box-shadow:0 0 0 0 rgba(0,201,167,.65)}
  70%{box-shadow:0 0 0 11px rgba(0,201,167,0)}
  100%{box-shadow:0 0 0 0 rgba(0,201,167,0)}
}

.hero h1{
  font-size:clamp(2.5rem,6.2vw,4.1rem);
  line-height:1.04;
  letter-spacing:-.035em;
  font-weight:800;
  margin-bottom:20px;
}

.hero-sub{
  font-size:1.06rem;
  color:var(--muted);
  max-width:56ch;
  margin-bottom:22px;
}

.typed-line{
  font-family:'Fira Code',monospace;
  font-size:.95rem;
  font-weight:500;
  color:var(--accent-2);
  margin-bottom:32px;
  min-height:1.7em;
  display:flex;
  align-items:center;
  gap:2px;
}

#typed::after{
  content:'';
  display:inline-block;
  width:2px;height:1.05em;
  background:var(--accent-2);
  margin-left:3px;
  animation:blink 1s steps(2) infinite;
  vertical-align:middle;
}

@keyframes blink{50%{opacity:0}}

.hero-cta{
  display:flex;
  flex-wrap:wrap;
  gap:13px;
  margin-bottom:40px;
}

.stats{
  display:flex;
  flex-wrap:wrap;
  gap:34px;
  padding-top:28px;
  border-top:1px solid var(--border);
}

.stat-num{
  font-size:1.65rem;
  font-weight:800;
  letter-spacing:-.03em;
  line-height:1.1;
}

.stat-label{
  font-size:.78rem;
  color:var(--muted);
  letter-spacing:.04em;
  text-transform:uppercase;
  font-weight:600;
  margin-top:3px;
}

/* ---- Code card ---- */
.code-card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius);
  box-shadow:var(--shadow);
  overflow:hidden;
  position:relative;
  animation:float 7s ease-in-out infinite;
}

@keyframes float{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-13px)}
}

.code-card::before{
  content:'';
  position:absolute;
  inset:0;
  border-radius:var(--radius);
  padding:1px;
  background:var(--grad);
  -webkit-mask:linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite:xor;
  mask-composite:exclude;
  opacity:.55;
  pointer-events:none;
}

.code-bar{
  display:flex;
  align-items:center;
  gap:7px;
  padding:14px 18px;
  border-bottom:1px solid var(--border);
  background:var(--surface-2);
}

.code-bar span{
  width:11px;height:11px;
  border-radius:50%;
  background:var(--border-strong);
}

.code-bar span:nth-child(1){background:#ff5f57}
.code-bar span:nth-child(2){background:#febc2e}
.code-bar span:nth-child(3){background:#28c840}

.code-bar em{
  margin-left:auto;
  font-family:'Fira Code',monospace;
  font-style:normal;
  font-size:.74rem;
  color:var(--muted);
}

.code-card pre{
  padding:24px 22px;
  font-family:'Fira Code',monospace;
  font-size:.83rem;
  line-height:1.95;
  overflow-x:auto;
  color:var(--muted);
}

.code-card .k{color:#c792ea}
.code-card .c{color:#ffcb6b}
.code-card .s{color:#00C9A7}
.code-card .p{color:#82aaff}
.code-card .cm{color:var(--muted);opacity:.65}

[data-theme="light"] .code-card .k{color:#8b3dd6}
[data-theme="light"] .code-card .c{color:#b8860b}
[data-theme="light"] .code-card .s{color:#0a8f78}
[data-theme="light"] .code-card .p{color:#2b5fd9}

/* ============================================================
   6. SECTIONS
   ============================================================ */
.section{padding:96px 0}

.section-head{margin-bottom:52px}

.eyebrow{
  font-family:'Fira Code',monospace;
  font-size:.79rem;
  font-weight:600;
  letter-spacing:.13em;
  text-transform:uppercase;
  margin-bottom:12px;
}

.section-head h2{
  font-size:clamp(1.85rem,4vw,2.6rem);
  font-weight:800;
  letter-spacing:-.03em;
  line-height:1.15;
  margin-bottom:14px;
}

.section-head p{
  color:var(--muted);
  max-width:62ch;
  font-size:1rem;
}

/* ---- About ---- */
.about-grid{
  display:grid;
  grid-template-columns:1.3fr .7fr;
  gap:56px;
  align-items:start;
}

.about-text p{
  color:var(--muted);
  margin-bottom:18px;
  font-size:1.02rem;
}

.about-text strong{color:var(--text);font-weight:600}

.facts{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius);
  padding:26px;
  box-shadow:var(--shadow);
}

.fact{
  display:flex;
  gap:13px;
  padding:14px 0;
  border-bottom:1px dashed var(--border);
}

.fact:last-child{border-bottom:none;padding-bottom:0}
.fact:first-child{padding-top:0}

.fact-icon{
  flex-shrink:0;
  width:34px;height:34px;
  display:grid;place-items:center;
  border-radius:9px;
  background:linear-gradient(135deg,rgba(108,99,255,.18),rgba(0,201,167,.18));
  font-size:.95rem;
}

.fact-label{
  font-size:.74rem;
  text-transform:uppercase;
  letter-spacing:.08em;
  color:var(--muted);
  font-weight:700;
}

.fact-value{
  font-size:.92rem;
  font-weight:500;
  margin-top:2px;
}

/* ---- Skills ---- */
.skills-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(258px,1fr));
  gap:22px;
}

.skill-card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius);
  padding:26px;
  transition:.35s var(--ease);
  position:relative;
  overflow:hidden;
}

.skill-card::before{
  content:'';
  position:absolute;
  top:0;left:0;right:0;
  height:3px;
  background:var(--grad);
  transform:scaleX(0);
  transform-origin:left;
  transition:transform .4s var(--ease);
}

.skill-card:hover{
  transform:translateY(-6px);
  border-color:var(--border-strong);
  box-shadow:var(--shadow);
}

.skill-card:hover::before{transform:scaleX(1)}

.skill-card h3{
  font-size:.96rem;
  font-weight:700;
  letter-spacing:-.01em;
  margin-bottom:18px;
  display:flex;
  align-items:center;
  gap:9px;
}

.skill-card h3 span{font-size:1.1rem}

.chips{display:flex;flex-wrap:wrap;gap:9px}

.chip{
  font-family:'Fira Code',monospace;
  font-size:.79rem;
  font-weight:500;
  padding:7px 13px;
  border-radius:9px;
  background:var(--surface-2);
  border:1px solid var(--border);
  color:var(--muted);
  transition:.25s var(--ease);
}

.chip:hover{
  color:var(--text);
  border-color:var(--accent);
  transform:translateY(-2px);
}

/* ---- Projects ---- */
.projects-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
  gap:24px;
}

.project{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius);
  padding:28px;
  display:flex;
  flex-direction:column;
  transition:.38s var(--ease);
  position:relative;
  overflow:hidden;
}

.project::after{
  content:'';
  position:absolute;
  inset:0;
  border-radius:var(--radius);
  padding:1px;
  background:var(--grad);
  -webkit-mask:linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite:xor;
  mask-composite:exclude;
  opacity:0;
  transition:opacity .38s var(--ease);
  pointer-events:none;
}

.project:hover{
  transform:translateY(-8px);
  box-shadow:var(--shadow);
}

.project:hover::after{opacity:1}

.project-top{
  display:flex;
  align-items:flex-start;
  justify-content:space-between;
  gap:16px;
  margin-bottom:16px;
}

.project-icon{
  width:48px;height:48px;
  display:grid;place-items:center;
  border-radius:13px;
  font-size:1.35rem;
  background:linear-gradient(135deg,rgba(108,99,255,.16),rgba(0,201,167,.16));
  border:1px solid var(--border);
}

.project-link{
  display:grid;
  place-items:center;
  width:36px;height
