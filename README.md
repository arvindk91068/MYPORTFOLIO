<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arvind Kumar — AI/ML & Data Science Engineer</title>
<meta name="description" content="Arvind Kumar — B.Tech CSE (AI/ML & Data Science) '27. I build explainable AI systems and the web apps that ship them. 90.7% model accuracy, 0.967 ROC-AUC.">
<meta name="author" content="Arvind Kumar">
<meta name="theme-color" content="#6C63FF">
<meta name="robots" content="index,follow">

<!-- Social preview -->
<meta property="og:type" content="website">
<meta property="og:title" content="Arvind Kumar — AI/ML & Data Science Engineer">
<meta property="og:description" content="Explainable AI + full-stack web. Python, TensorFlow, Flask, React.">
<meta property="og:url" content="https://arvindk91068.github.io/">
<meta name="twitter:card" content="summary_large_image">

<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='24' fill='%236C63FF'/%3E%3Ctext x='50' y='68' font-size='52' font-family='monospace' font-weight='700' fill='white' text-anchor='middle'%3EAK%3C/text%3E%3C/svg%3E">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<script type="application/ld+json">
{
  "@context":"https://schema.org",
  "@type":"Person",
  "name":"Arvind Kumar",
  "jobTitle":"AI/ML & Data Science Student",
  "email":"mailto:shaharvind327@gmail.com",
  "url":"https://github.com/arvindk91068",
  "address":{"@type":"PostalAddress","addressLocality":"Ghaziabad","addressRegion":"Uttar Pradesh","addressCountry":"IN"},
  "sameAs":[
    "https://www.linkedin.com/in/arvind-kumar-bb7389296/",
    "https://github.com/arvindk91068"
  ],
  "alumniOf":{"@type":"CollegeOrUniversity","name":"ABES Engineering College (AKTU)"},
  "knowsAbout":["Machine Learning","Data Science","Web Development","Python","TensorFlow","Flask","React","Explainable AI"]
}
</script>

<style>
/* ============ TOKENS ============ */
:root{
  --accent:#6C63FF; --accent-2:#00C9A7;
  --grad:linear-gradient(135deg,#6C63FF 0%,#00C9A7 100%);
  --r:18px; --r-sm:12px; --maxw:1120px;
  --ease:cubic-bezier(.22,.68,.32,1);
}
[data-theme="dark"]{
  --bg:#07080f; --surface:#11131f; --surface-2:#181b2c;
  --text:#e9ebf7; --muted:#9aa0b8;
  --border:rgba(255,255,255,.09); --border-2:rgba(255,255,255,.18);
  --nav-bg:rgba(7,8,15,.72); --shadow:0 22px 55px rgba(0,0,0,.55);
  --code-bg:#0c0e18;
}
[data-theme="light"]{
  --bg:#f5f6fb; --surface:#ffffff; --surface-2:#f0f1f9;
  --text:#12142b; --muted:#5a6079;
  --border:rgba(18,20,43,.10); --border-2:rgba(18,20,43,.22);
  --nav-bg:rgba(245,246,251,.80); --shadow:0 18px 44px rgba(18,20,43,.10);
  --code-bg:#f7f8fd;
}

/* ============ BASE ============ */
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:92px}
body{
  font-family:'Inter',system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;
  background:var(--bg); color:var(--text); line-height:1.68;
  -webkit-font-smoothing:antialiased; overflow-x:hidden;
  transition:background .4s var(--ease), color .4s var(--ease);
}
body::before{
  content:''; position:fixed; inset:0; z-index:-1; pointer-events:none;
  background:
    radial-gradient(680px circle at 8% -8%, rgba(108,99,255,.20), transparent 62%),
    radial-gradient(620px circle at 94% 2%, rgba(0,201,167,.15), transparent 62%),
    radial-gradient(760px circle at 50% 112%, rgba(108,99,255,.13), transparent 62%);
}
[data-theme="light"] body::before{
  background:
    radial-gradient(680px circle at 8% -8%, rgba(108,99,255,.13), transparent 62%),
    radial-gradient(620px circle at 94% 2%, rgba(0,201,167,.11), transparent 62%),
    radial-gradient(760px circle at 50% 112%, rgba(108,99,255,.08), transparent 62%);
}
img{max-width:100%;display:block}
a{color:inherit;text-decoration:none}
button{font:inherit;cursor:pointer;border:none;background:none;color:inherit}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px;border-radius:6px}
.wrap{width:min(var(--maxw),92vw);margin-inline:auto}
.grad{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}

/* ============ PROGRESS + NAV ============ */
.progress{position:fixed;top:0;left:0;height:3px;width:0;background:var(--grad);z-index:200;transition:width .08s linear}
header{
  position:fixed;top:0;left:0;right:0;z-index:150;background:var(--nav-bg);
  backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);
  border-bottom:1px solid transparent;transition:border-color .3s,box-shadow .3s;
}
header.scrolled{border-bottom-color:var(--border);box-shadow:0 8px 30px rgba(0,0,0,.06)}
.nav{display:flex;align-items:center;justify-content:space-between;height:70px;gap:16px}
.logo{font-weight:800;font-size:1.04rem;letter-spacing:-.01em;display:flex;align-items:center;gap:9px}
.logo-mark{
  display:grid;place-items:center;width:32px;height:32px;border-radius:10px;
  background:var(--grad);color:#fff;font-family:'Fira Code',monospace;font-size:.76rem;
  font-weight:600;box-shadow:0 6px 18px rgba(108,99,255,.35)
}
.nav-links{display:flex;align-items:center;gap:4px;list-style:none}
.nav-links a{
  position:relative;font-size:.88rem;font-weight:500;color:var(--muted);
  padding:8px 12px;border-radius:9px;transition:color .25s,background .25s
}
.nav-links a:hover{color:var(--text);background:var(--surface-2)}
.nav-links a.active{color:var(--text)}
.nav-links a.active::after{
  content:'';position:absolute;left:12px;right:12px;bottom:2px;height:2px;border-radius:2px;background:var(--grad)
}
.nav-actions{display:flex;align-items:center;gap:9px}
.icon-btn{
  display:grid;place-items:center;width:40px;height:40px;border-radius:11px;
  border:1px solid var(--border);background:var(--surface);color:var(--text);transition:.25s var(--ease)
}
.icon-btn:hover{border-color:var(--accent);transform:translateY(-2px);box-shadow:0 8px 20px rgba(108,99,255,.22)}
.icon-btn svg{width:18px;height:18px;fill:currentColor}
[data-theme="dark"] .sun-icon{display:block}[data-theme="dark"] .moon-icon{display:none}
[data-theme="light"] .sun-icon{display:none}[data-theme="light"] .moon-icon{display:block}
.kbd-btn{
  display:flex;align-items:center;gap:7px;padding:0 12px;height:40px;border-radius:11px;
  border:1px solid var(--border);background:var(--surface);font-size:.78rem;color:var(--muted);
  font-family:'Fira Code',monospace;transition:.25s
}
.kbd-btn:hover{border-color:var(--accent);color:var(--text);transform:translateY(-2px)}
.kbd-btn kbd{font-family:inherit;font-size:.7rem;padding:2px 5px;border-radius:5px;background:var(--surface-2);border:1px solid var(--border)}
.hamburger{display:none}

/* ============ BUTTONS ============ */
.btn{
  display:inline-flex;align-items:center;gap:9px;padding:13px 22px;border-radius:12px;
  font-size:.92rem;font-weight:600;letter-spacing:.01em;transition:.3s var(--ease);white-space:nowrap
}
.btn svg{width:17px;height:17px;fill:currentColor}
.btn-primary{background:var(--grad);color:#fff;box-shadow:0 12px 30px rgba(108,99,255,.34)}
.btn-primary:hover{transform:translateY(-3px);box-shadow:0 18px 40px rgba(108,99,255,.45)}
.btn-ghost{border:1px solid var(--border-2);color:var(--text);background:var(--surface)}
.btn-ghost:hover{border-color:var(--accent);transform:translateY(-3px);box-shadow:0 12px 26px rgba(108,99,255,.18)}
.btn-sm{padding:9px 15px;font-size:.82rem;border-radius:10px}

/* ============ HERO ============ */
.hero{
  min-height:100vh;display:grid;grid-template-columns:1.08fr .92fr;
  gap:60px;align-items:center;padding:118px 0 84px
}
.pill{
  display:inline-flex;align-items:center;gap:9px;padding:7px 15px;border-radius:999px;
  border:1px solid var(--border);background:var(--surface);font-size:.77rem;font-weight:600;
  color:var(--muted);letter-spacing:.02em;margin-bottom:24px
}
.pulse{width:8px;height:8px;border-radius:50%;background:var(--accent-2);animation:pulse 2s infinite}
@keyframes pulse{
  0%{box-shadow:0 0 0 0 rgba(0,201,167,.65)}
  70%{box-shadow:0 0 0 11px rgba(0,201,167,0)}
  100%{box-shadow:0 0 0 0 rgba(0,201,167,0)}
}
.hero h1{
  font-size:clamp(2.5rem,6vw,4rem);line-height:1.04;letter-spacing:-.035em;
  font-weight:800;margin-bottom:18px
}
.hero-sub{font-size:1.04rem;color:var(--muted);max-width:56ch;margin-bottom:20px}
.typed-line{
  font-family:'Fira Code',monospace;font-size:.93rem;font-weight:500;
  color:var(--accent-2);margin-bottom:30px;min-height:1.7em;display:flex;align-items:center
}
#typed::after{
  content:'';display:inline-block;width:2px;height:1.05em;background:var(--accent-2);
  margin-left:3px;animation:blink 1s steps(2) infinite
}
@keyframes blink{50%{opacity:0}}
.hero-cta{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:34px}

/* stat strip */
.strip{
  display:grid;grid-template-columns:repeat(4,1fr);gap:14px;padding:22px 0 0;
  border-top:1px solid var(--border)
}
.strip-item .num{
  font-size:1.5rem;font-weight:800;letter-spacing:-.03em;line-height:1.1;
  font-variant-numeric:tabular-nums
}
.strip-item .lbl{
  font-size:.7rem;color:var(--muted);letter-spacing:.06em;text-transform:uppercase;
  font-weight:700;margin-top:3px
}

/* code card */
.code-card{
  background:var(--surface);border:1px solid var(--border);border-radius:var(--r);
  box-shadow:var(--shadow);overflow:hidden;position:relative;animation:float 7s ease-in-out infinite
}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-13px)}}
.code-card::before{
  content:'';position:absolute;inset:0;border-radius:var(--r);padding:1px;background:var(--grad);
  -webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
  -webkit-mask-composite:xor;mask-composite:exclude;opacity:.55;pointer-events:none
}
.code-bar{
  display:flex;align-items:center;gap:7px;padding:13px 18px;
  border-bottom:1px solid var(--border);background:var(--surface-2)
}
.code-bar i{width:11px;height:11px;border-radius:50%;background:var(--border-2)}
.code-bar i:nth-child(1){background:#ff5f57}
.code-bar i:nth-child(2){background:#febc2e}
.code-bar i:nth-child(3){background:#28c840}
.code-bar em{margin-left:auto;font-family:'Fira Code',monospace;font-style:normal;font-size:.72rem;color:var(--muted)}
.code-card pre{
  padding:22px 20px;font-family:'Fira Code',monospace;font-size:.8rem;
  line-height:1.95;overflow-x:auto;background:var(--code-bg);color:var(--muted)
}
.c-k{color:#c792ea}.c-f{color:#82aaff}.c-s{color:#00C9A7}.c-c{color:#ffcb6b;opacity:.85}.c-m{opacity:.55}
[data-theme="light"] .c-k{color:#8b3dd6}[data-theme="light"] .c-f{color:#2b5fd9}
[data-theme="light"] .c-s{color:#0a8f78}[data-theme="light"] .c-c{color:#b8860b}

/* ============ SECTIONS ============ */
.section{padding:92px 0}
.section-head{margin-bottom:46px}
.eyebrow{
  font-family:'Fira Code',monospace;font-size:.76rem;font-weight:600;
  letter-spacing:.14em;text-transform:uppercase;margin-bottom:11px
}
.section-head h2{
  font-size:clamp(1.8rem,3.8vw,2.5rem);font-weight:800;letter-spacing:-.03em;
  line-height:1.15;margin-bottom:12px
}
.section-head p{color:var(--muted);max-width:64ch;font-size:.98rem}

/* reveal */
.reveal{opacity:0;transform:translateY(26px);transition:opacity .7s var(--ease),transform .7s var(--ease)}
.reveal.in{opacity:1;transform:none}

/* about */
.about-grid{display:grid;grid-template-columns:1.25fr .75fr;gap:52px;align-items:start}
.about-text p{color:var(--muted);margin-bottom:16px;font-size:1rem}
.about-text strong{color:var(--text);font-weight:600}
.facts{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:24px;box-shadow:var(--shadow)}
.fact{display:flex;gap:12px;padding:13px 0;border-bottom:1px dashed var(--border)}
.fact:last-child{border-bottom:none;padding-bottom:0}
.fact:first-child{padding-top:0}
.fact-ico{
  flex-shrink:0;width:34px;height:34px;display:grid;place-items:center;border-radius:9px;
  background:linear-gradient(135deg,rgba(108,99,255,.18),rgba(0,201,167,.18));font-size:.92rem
}
.fact-lbl{font-size:.7rem;text-transform:uppercase;letter-spacing:.09em;color:var(--muted);font-weight:700}
.fact-val{font-size:.9rem;font-weight:500;margin-top:2px}

/* skills */
.skills-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(256px,1fr));gap:20px}
.skill-card{
  background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:24px;
  transition:.35s var(--ease);position:relative;overflow:hidden
}
.skill-card::before{
  content:'';position:absolute;top:0;left:0;right:0;height:3px;background:var(--grad);
  transform:scaleX(0);transform-origin:left;transition:transform .4s var(--ease)
}
.skill-card:hover{transform:translateY(-6px);border-color:var(--border-2);box-shadow:var(--shadow)}
.skill-card:hover::before{transform:scaleX(1)}
.skill-card h3{font-size:.94rem;font-weight:700;margin-bottom:16px;display:flex;align-items:center;gap:8px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{
  font-family:'Fira Code',monospace;font-size:.76rem;font-weight:500;padding:6px 12px;
  border-radius:9px;background:var(--surface-2);border:1px solid var(--border);
  color:var(--muted);transition:.25s var(--ease)
}
.chip:hover{color:var(--text);border-color:var(--accent);transform:translateY(-2px)}

/* projects */
.filters{display:flex;flex-wrap:wrap;gap:9px;margin-bottom:28px}
.filter-btn{
  padding:8px 17px;border-radius:999px;border:1px solid var(--border);background:var(--surface);
  font-size:.82rem;font-weight:600;color:var(--muted);transition:.25s var(--ease)
}
.filter-btn:hover{color:var(--text);border-color:var(--border-2)}
.filter-btn.active{background:var(--grad);color:#fff;border-color:transparent;box-shadow:0 8px 22px rgba(108,99,255,.32)}
.projects-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(310px,1fr));gap:22px}
.project{
  background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:26px;
  display:flex;flex-direction:column;transition:.38s var(--ease);position:relative;overflow:hidden
}
.project::after{
  content:'';position:absolute;inset:0;border-radius:var(--r);padding:1px;background:var(--grad);
  -webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
  -webkit-mask-composite:xor;mask-composite:exclude;opacity:0;transition:opacity .38s;pointer-events:none
}
.project:hover{transform:translateY(-8px);box-shadow:var(--shadow)}
.project:hover::after{opacity:1}
.project-top{display:flex;align-items:flex-start;justify-content:space-between;gap:14px;margin-bottom:14px}
.project-ico{
  width:46px;height:46px;display:grid;place-items:center;border-radius:13px;font-size:1.3rem;
  background:linear-gradient(135deg,rgba(108,99,255,.16),rgba(0,201,167,.16));border:1px solid var(--border)
}
.project-link{
  display:grid;place-items:center;width:36px;height:36px;border-radius:10px;
  border:1px solid var(--border);color:var(--muted);transition:.25s
}
.project-link:hover{color:var(--text);border-color:var(--accent);transform:translateY(-2px)}
.project-link svg{width:16px;height:16px;fill:currentColor}
.project h3{font-size:1.05rem;font-weight:700;letter-spacing:-.01em;margin-bottom:4px}
.project .role{font-size:.78rem;color:var(--accent-2);font-weight:600;margin-bottom:10px;letter-spacing:.01em}
.project p{font-size:.88rem;color:var(--muted);margin-bottom:16px;flex:1}
.metrics{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:14px}
.metric{
  font-family:'Fira Code',monospace;font-size:.72rem;font-weight:600;padding:5px 10px;
  border-radius:8px;background:linear-gradient(135deg,rgba(108,99,255,.14),rgba(0,201,167,.14));
  border:1px solid var(--border);color:var(--text)
}
.project .tags{display:flex;flex-wrap:wrap;gap:7px}
.tag{
  font-family:'Fira Code',monospace;font-size:.7rem;padding:4px 9px;border-radius:7px;
  background:var(--surface-2);border:1px solid var(--border);color:var(--muted)
}

/* timeline */
.timeline{position:relative;padding-left:32px}
.timeline::before{
  content:'';position:absolute;left:8px;top:6px;bottom:6px;width:2px;
  background:linear-gradient(180deg,var(--accent),var(--accent-2),transparent)
}
.tl-item{position:relative;padding-bottom:34px}
.tl-item:last-child{padding-bottom:0}
.tl-item::before{
  content:'';position:absolute;left:-30px;top:6px;width:13px;height:13px;border-radius:50%;
  background:var(--bg);border:2.5px solid var(--accent);box-shadow:0 0 0 4px rgba(108,99,255,.14)
}
.tl-date{font-family:'Fira Code',monospace;font-size:.75rem;font-weight:600;color:var(--accent-2);margin-bottom:5px}
.tl-item h3{font-size:1rem;font-weight:700;margin-bottom:3px}
.tl-item .inst{font-size:.86rem;color:var(--muted);margin-bottom:5px}
.tl-item .score{
  display:inline-block;font-size:.76rem;font-weight:600;padding:3px 10px;border-radius:7px;
  background:var(--surface-2);border:1px solid var(--border);color:var(--text)
}

/* certs */
.certs-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:16px}
.cert{
  display:flex;gap:14px;align-items:flex-start;background:var(--surface);
  border:1px solid var(--border);border-radius:var(--r-sm);padding:18px 20px;transition:.3s var(--ease)
}
.cert:hover{border-color:var(--border-2);transform:translateY(-4px);box-shadow:var(--shadow)}
.cert-ico{
  flex-shrink:0;width:38px;height:38px;display:grid;place-items:center;border-radius:10px;
  background:linear-gradient(135deg,rgba(108,99,255,.16),rgba(0,201,167,.16));font-size:1rem
}
.cert h4{font-size:.9rem;font-weight:700;margin-bottom:2px;line-height:1.35}
.cert .issuer{font-size:.78rem;color:var(--muted)}
.cert .year{
  font-family:'Fira Code',monospace;font-size:.7rem;font-weight:600;color:var(--accent-2);
  margin-top:4px;display:inline-block
}

/* github */
.gh-wrap{
  background:var(--surface);border:1px solid var(--border);border-radius:var(--r);
  padding:26px;box-shadow:var(--shadow);text-align:center
}
.gh-wrap img{margin-inline:auto;border-radius:var(--r-sm)}
.gh-wrap .contrib{margin-top:18px}
.gh-badges{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin-bottom:20px}
.gh-badges img{border-radius:8px}

/* contact */
.contact{
  background:var(--surface);border:1px solid var(--border);border-radius:24px;
  padding:52px 40px;text-align:center;position:relative;overflow:hidden;box-shadow:var(--shadow)
}
.contact::before{
  content:'';position:absolute;inset:0;border-radius:24px;padding:1px;background:var(--grad);
  -webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);
  -webkit-mask-composite:xor;mask-composite:exclude;opacity:.5;pointer-events:none
}
.contact h2{font-size:clamp(1.6rem,3.4vw,2.2rem);font-weight:800;letter-spacing:-.03em;margin-bottom:12px}
.contact p{color:var(--muted);max-width:52ch;margin:0 auto 28px}
.contact-actions{display:flex;flex-wrap:wrap;gap:12px;justify-content:center}
.email-box{
  display:inline-flex;align-items:center;gap:10px;padding:11px 18px;border-radius:12px;
  background:var(--surface-2);border:1px dashed var(--border-2);
  font-family:'Fira Code',monospace;font-size:.86rem;margin-bottom:22px;cursor:pointer;
  transition:.25s var(--ease)
}
.email-box:hover{border-color:var(--accent);transform:translateY(-2px)}
.email-box svg{width:15px;height:15px;fill:currentColor}

/* footer */
footer{padding:40px 0;border-top:1px solid var(--border);text-align:center}
footer p{font-size:.82rem;color:var(--muted)}
footer .heart{color:var(--accent)}

/* ============ FLOATING UI ============ */
.totop{
  position:fixed;right:22px;bottom:22px;width:46px;height:46px;border-radius:13px;
  display:grid;place-items:center;background:var(--grad);color:#fff;
  box-shadow:0 12px 28px rgba(108,99,255,.4);opacity:0;pointer-events:none;
  transform:translateY(14px);transition:.35s var(--ease);z-index:120
}
.totop.show{opacity:1;pointer-events:auto;transform:none}
.totop svg{width:20px;height:20px;fill:currentColor}

.toast{
  position:fixed;left:50%;bottom:30px;transform:translate(-50%,20px);
  background:var(--surface);border:1px solid var(--border-2);color:var(--text);
  padding:12px 22px;border-radius:12px;font-size:.86rem;font-weight:500;
  box-shadow:var(--shadow);opacity:0;pointer-events:none;transition:.35s var(--ease);z-index:300;
  max-width:90vw;text-align:center
}
.toast.show{opacity:1;transform:translate(-50%,0)}

/* command palette */
.cmdk{
  position:fixed;inset:0;z-index:250;display:none;align-items:flex-start;justify-content:center;
  padding-top:14vh;background:rgba(0,0,0,.55);backdrop-filter:blur(6px)
}
.cmdk.open{display:flex}
.cmdk-panel{
  width:min(560px,92vw);background:var(--surface);border:1px solid var(--border-2);
  border-radius:16px;box-shadow:0 30px 80px rgba(0,0,0,.5);overflow:hidden;
  animation:cmdkIn .22s var(--ease)
}
@keyframes cmdkIn{from{opacity:0;transform:translateY(-12px) scale(.98)}to{opacity:1;transform:none}}
.cmdk-input{
  width:100%;padding:18px 20px;background:transparent;border:none;border-bottom:1px solid var(--border);
  color:var(--text);font-size:.96rem;font-family:inherit;outline:none
}
.cmdk-input::placeholder{color:var(--muted)}
.cmdk-list{max-height:340px;overflow-y:auto;padding:8px}
.cmdk-item{
  display:flex;align-items:center;gap:12px;padding:11px 14px;border-radius:10px;
  font-size:.88rem;cursor:pointer;transition:background .15s
}
.cmdk-item:hover,.cmdk-item.sel{background:var(--surface-2)}
.cmdk-item .hint{
  margin-left:auto;font-family:'Fira Code',monospace;font-size:.7rem;
  color:var(--muted);letter-spacing:.04em
}
.cmdk-item .ico{
  width:26px;height:26px;display:grid;place-items:center;border-radius:7px;
  background:var(--surface-2);font-size:.8rem
}
.cmdk-empty{padding:22px;text-align:center;color:var(--muted);font-size:.86rem}

/* ============ RESPONSIVE ============ */
@media (max-width:960px){
  .hero{grid-template-columns:1fr;gap:48px;padding-top:100px;min-height:auto}
  .about-grid{grid-template-columns:1fr;gap:34px}
  .code-card{animation:none}
  .strip{grid-template-columns:repeat(2,1fr);gap:18px}
  .kbd-btn{display:none}
}
@media (max-width:760px){
  .nav-links{
    position:fixed;top:70px;left:0;right:0;flex-direction:column;align-items:stretch;
    background:var(--surface);border-bottom:1px solid var(--border);padding:14px;
    gap:2px;transform:translateY(-140%);transition:transform .35s var(--ease);
    box-shadow:0 18px 40px rgba(0,0,0,.25)
  }
  .nav-links.open{transform:none}
  .nav-links a{padding:12px 14px}
  .nav-links a.active::after{display:none}
  .hamburger{display:grid;place-items:center}
  .section{padding:70px 0}
  .contact{padding:38px 22px}
  .strip{grid-template-columns:1fr 1fr}
  .hero-cta .btn{flex:1;justify-content:center}
}

/* ============ REDUCED MOTION ============ */
.reduce-motion *{animation:none!important;transition:none!important}
.reduce-motion .reveal{opacity:1;transform:none}

/* ============ PRINT (recruiter PDF) ============ */
@media print{
  header,.progress,.totop,.cmdk,.toast,.filters,.hamburger,.kbd-btn,.hero-cta,.code-card,
  .gh-wrap,.contact-actions,.email-box{display:none!important}
  body{background:#fff;color:#000}
  body::before{display:none}
  .section{padding:18px 0;break-inside:avoid}
  .project,.cert,.skill-card,.facts,.contact{box-shadow:none;border-color:#ddd;break-inside:avoid}
  .reveal{opacity:1;transform:none}
  a{color:#000;text-decoration:underline}
  .hero{min-height:auto;padding:0 0 20px;grid-template-columns:1fr}
}
</style>
</head>
<body>

<div class="progress" aria-hidden="true"></div>

<!-- ================= NAV ================= -->
<header id="header">
  <div class="wrap nav">
    <a href="#top" class="logo" aria-label="Arvind Kumar — home">
      <span class="logo-mark">AK</span>
      <span>Arvind<span class="grad">.</span></span>
    </a>

    <ul class="nav-links" id="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#education">Education</a></li>
      <li><a href="#certs">Certifications</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>

    <div class="nav-actions">
      <button class="kbd-btn" id="open-palette" aria-label="Open command palette">
        <kbd>Ctrl</kbd><kbd>K</kbd>
      </button>
      <button class="icon-btn" id="theme-toggle" aria-label="Toggle color theme">
        <svg class="sun-icon" viewBox="0 0 24 24"><path d="M12 17a5 5 0 1 0 0-10 5 5 0 0 0 0 10zm0-13a1 1 0 0 1 1 1v1a1 1 0 0 1-2 0V5a1 1 0 0 1 1-1zm0 14a1 1 0 0 1 1 1v1a1 1 0 0 1-2 0v-1a1 1 0 0 1 1-1zM4 12a1 1 0 0 1 1-1h1a1 1 0 0 1 0 2H5a1 1 0 0 1-1-1zm14 0a1 1 0 0 1 1-1h1a1 1 0 0 1 0 2h-1a1 1 0 0 1-1-1zM6.34 6.34a1 1 0 0 1 1.42 0l.7.7a1 1 0 0 1-1.41 1.42l-.71-.71a1 1 0 0 1 0-1.41zm9.9 9.9a1 1 0 0 1 1.42 0l.7.7a1 1 0 0 1-1.41 1.42l-.71-.71a1 1 0 0 1 0-1.41zM17.66 6.34a1 1 0 0 1 0 1.41l-.7.71a1 1 0 0 1-1.42-1.42l.71-.7a1 1 0 0 1 1.41 0zM7.76 16.24a1 1 0 0 1 0 1.41l-.7.71a1 1 0 0 1-1.42-1.42l.71-.7a1 1 0 0 1 1.41 0z"/></svg>
        <svg class="moon-icon" viewBox="0 0 24 24"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
      </button>
      <button class="icon-btn hamburger" id="hamburger" aria-label="Toggle menu" aria-expanded="false">
        <svg viewBox="0 0 24 24"><path d="M3 6h18v2H3V6zm0 5h18v2H3v-2zm0 5h18v2H3v-2z"/></svg>
      </button>
    </div>
  </div>
</header>

<main id="top">

<!-- ================= HERO ================= -->
<section class="wrap hero">
  <div>
    <div class="pill">
      <span class="pulse"></span> Open to internships &amp; 2027 new-grad roles
    </div>

    <h1>Arvind Kumar<br><span class="grad">AI/ML &amp; Data Science</span></h1>

    <p class="hero-sub">
      I build <strong>explainable deep-learning systems</strong> and the full-stack web apps
      that put them in front of real users — from VGG16 chest X-ray diagnosis with
      Grad-CAM heatmaps to React + Node delivery platforms.
    </p>

    <div class="typed-line" aria-hidden="true"><span id="typed"></span></div>

    <div class="hero-cta">
      <a href="#projects" class="btn btn-primary">
        <svg viewBox="0 0 24 24"><path d="M12 2L2 7l10 5 10-5-10-5zm0 7.2L4.5 5.7 12 4.2l7.5 1.5L12 9.2zM2 12l10 5 10-5v3.5L12 21 2 15.5V12z"/></svg>
        View Projects
      </a>
      <a href="resume.pdf" download id="resume-link" class="btn btn-ghost">
        <svg viewBox="0 0 24 24"><path d="M12 16l-5-5h3V4h4v7h3l-5 5zm-7 3h14v2H5v-2z"/></svg>
        Download Resume
      </a>
    </div>

    <div class="strip">
      <div class="strip-item">
        <div class="num"><span class="grad" data-count="90.7">0</span><span class="grad">%</span></div>
        <div class="lbl">Best model accuracy</div>
      </div>
      <div class="strip-item">
        <div class="num"><span class="grad" data-count="0.967">0</span></div>
        <div class="lbl">ROC-AUC (PulmoScan)</div>
      </div>
      <div class="strip-item">
        <div class="num"><span class="grad" data-count="5">0</span></div>
        <div class="lbl">Shipped projects</div>
      </div>
      <div class="strip-item">
        <div class="num"><span class="grad" data-count="6">0</span></div>
        <div class="lbl">Certifications</div>
      </div>
    </div>
  </div>

  <div class="code-card" aria-hidden="true">
    <div class="code-bar">
      <i></i><i></i><i></i>
      <em>pulmoscan.py</em>
    </div>
<pre><span class="c-m"># VGG16 transfer learning — pneumonia detection</span>
<span class="c-k">from</span> tensorflow.keras.applications <span class="c-k">import</span> VGG16

base = VGG16(
    weights=<span class="c-s">"imagenet"</span>,
    include_top=<span class="c-k">False</span>,
    input_shape=(<span class="c-c">224</span>, <span class="c-c">224</span>, <span class="c-c">3</span>)
)
base.trainable = <span class="c-k">False</span>

model = build_head(base)
model.fit(X_train, y_train, epochs=<span class="c-c">25</span>)

<span class="c-m"># → accuracy 90.7%  |  recall 95.4%  |  AUC 0.967</span>
<span class="c-m"># → Grad-CAM heatmaps + PDF reports in Flask</span></pre>
  </div>
</section>

<!-- ================= ABOUT ================= -->
<section class="section" id="about">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow grad">01 — About</div>
      <h2>Engineer who ships end-to-end</h2>
      <p>I don't stop at a notebook. Every model I train gets a UI, a database, and a reason for users to trust it.</p>
    </div>

    <div class="about-grid">
      <div class="about-text reveal">
        <p>
          I'm a <strong>B.Tech CSE (AI/ML &amp; Data Science)</strong> student at
          <strong>ABES Engineering College</strong> (AKTU), graduating in <strong>2027</strong>.
          My focus is the full loop: dataset → model → explainability → web app → real user.
        </p>
        <p>
          My flagship project, <strong>PulmoScan AI</strong>, improves pneumonia detection
          accuracy from 82.9% to <strong>90.7%</strong> with 95.4% recall and 0.967 ROC-AUC
          using VGG16 transfer learning — wrapped in a Flask app with secure login, scan
          history, <strong>Grad-CAM heatmaps</strong> and PDF reports so clinicians can see
          <em>why</em> the model flagged an image.
        </p>
        <p>
          I'm currently deepening <strong>cloud deployment</strong> and <strong>DSA</strong>,
          and I'm open to open-source collaboration and internship opportunities.
        </p>
      </div>

      <aside class="facts reveal">
        <div class="fact">
          <div class="fact-ico">🎓</div>
          <div><div class="fact-lbl">Degree</div><div class="fact-val">B.Tech CSE — AI/ML &amp; Data Science</div></div>
        </div>
        <div class="fact">
          <div class="fact-ico">🏫</div>
          <div><div class="fact-lbl">College</div><div class="fact-val">ABES Engineering College (AKTU)</div></div>
        </div>
        <div class="fact">
          <div class="fact-ico">📅</div>
          <div><div class="fact-lbl">Graduating</div><div class="fact-val">July 2027 · CGPA 7.0</div></div>
        </div>
        <div class="fact">
          <div class="fact-ico">📍</div>
          <div><div class="fact-lbl">Location</div><div class="fact-val">Ghaziabad, Uttar Pradesh, India</div></div>
        </div>
        <div class="fact">
          <div class="fact-ico">💼</div>
          <div><div class="fact-lbl">Status</div><div class="fact-val">Open to internships &amp; new-grad roles</div></div>
        </div>
      </aside>
    </div>
  </div>
</section>

<!-- ================= SKILLS ================= -->
<section class="section" id="skills">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow grad">02 — Tech Stack</div>
      <h2>Tools I build with</h2>
      <p>Grouped by how I actually use them — from data prep to deployment.</p>
    </div>

    <div class="skills-grid">
      <div class="skill-card reveal">
        <h3><span>🧠</span> Languages</h3>
        <div class="chips">
          <span class="chip">Python</span><span class="chip">C++</span>
          <span class="chip">JavaScript</span><span class="chip">SQL</span>
        </div>
      </div>

      <div class="skill-card reveal">
        <h3><span>🤖</span> Machine Learning &amp; Data</h3>
        <div class="chips">
          <span class="chip">TensorFlow</span><span class="chip">Keras</span>
          <span class="chip">scikit-learn</span><span class="chip">OpenCV</span>
          <span class="chip">Pandas</span><span class="chip">NumPy</span>
          <span class="chip">Matplotlib</span><span class="chip">Power BI</span>
          <span class="chip">Jupyter</span>
        </div>
      </div>

      <div class="skill-card reveal">
        <h3><span>🌐</span> Web Development</h3>
        <div class="chips">
          <span class="chip">Flask</span><span class="chip">FastAPI</span>
          <span class="chip">Streamlit</span><span class="chip">React</span>
          <span class="chip">Node.js</span><span class="chip">Express</span>
          <span class="chip">MongoDB</span><span class="chip">HTML5</span>
          <span class="chip">CSS3</span>
        </div>
      </div>

      <div class="skill-card reveal">
        <h3><span>🛠️</span> Tools &amp; Platforms</h3>
        <div class="chips">
          <span class="chip">Git</span><span class="chip">GitHub</span>
          <span class="chip">Postman</span><span class="chip">SQLite</span>
          <span class="chip">VS Code</span><span class="chip">Excel</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= PROJECTS ================= -->
<section class="section" id="projects">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow grad">03 — Projects</div>
      <h2>Things I've built</h2>
      <p>Filter by category. Each project links to its repository with metrics where applicable.</p>
    </div>

    <div class="filters reveal" role="tablist" aria-label="Project categories">
      <button class="filter-btn active" data-filter="all">All</button>
      <button class="filter-btn" data-filter="ai">AI / ML</button>
      <button class="filter-btn" data-filter="web">Web</button>
      <button class="filter-btn" data-filter="data">Data</button>
    </div>

    <div class="projects-grid" id="projects-grid">

      <article class="project reveal" data-cat="ai web">
        <div class="project-top">
          <div class="project-ico">🫁</div>
          <a class="project-link" href="https://github.com/arvindk91068" target="_blank" rel="noopener" aria-label="PulmoScan AI repository">
            <svg viewBox="0 0 24 24"><path d="M14 3h7v7h-2V6.41l-9.29 9.3-1.42-1.42 9.3-9.29H14V3zM5 5h5v2H7v10h10v-3h2v5H5V5z"/></svg>
          </a>
        </div>
        <h3>PulmoScan AI</h3>
        <div class="role">Pneumonia detection from chest X-rays</div>
        <p>
          VGG16 transfer learning lifted test accuracy from 82.9% to <strong>90.7%</strong>.
          Flask app with secure login, scan history, Grad-CAM heatmaps and PDF reports.
        </p>
        <div class="metrics">
          <span class="metric">90.7% acc</span>
          <span class="metric">95.4% recall</span>
          <span class="metric">0.967 AUC</span>
        </div>
        <div class="tags">
          <span class="tag">Python</span><span class="tag">TensorFlow</span>
          <span class="tag">Keras</span><span class="tag">Flask</span>
          <span class="tag">SQLite</span><span class="tag">OpenCV</span>
        </div>
      </article>

      <article class="project reveal" data-cat="ai web">
        <div class="project-top">
          <div class="project-ico">🌾</div>
          <a class="project-link" href="https://github.com/arvindk91068" target="_blank" rel="noopener" aria-label="CropHealth repository">
            <svg viewBox="0 0 24 24"><path d="M14 3h7v7h-2V6.41l-9.29 9.3-1.42-1.42 9.3-9.29H14V3zM5 5h5v2H7v10h10v-3h2v5H5V5z"/></svg>
          </a>
        </div>
        <h3>CropHealth</h3>
        <div class="role">Crop disease detection from leaf images</div>
        <p>
          CNN-based web app with a disease knowledge base covering causes, symptoms,
          treatment and prevention — plus Grad-CAM visualization for interpretability.
        </p>
        <div class="metrics"><span class="metric">CNN</span><span class="metric">Grad-CAM</span></div>
        <div class="tags">
          <span class="tag">Python</span><span class="tag">Flask</span>
          <span class="tag">TensorFlow</span><span class="tag">CNN</span>
        </div>
      </article>

      <article class="project reveal" data-cat="ai data">
        <div class="project-top">
          <div class="project-ico">🚗</div>
          <a class="project-link" href="https://github.com/arvindk91068" target="_blank" rel="noopener" aria-label="Car Price Predictor repository">
            <svg viewBox="0 0 24 24"><path d="M14 3h7v7h-2V6.41l-9.29 9.3-1.42-1.42 9.3-9.29H14V3zM5 5h5v2H7v10h10v-3h2v5H5V5z"/></svg>
          </a>
        </div>
        <h3>Car Price Predictor</h3>
        <div class="role">Used-car resale price prediction</div>
        <p>
          Random Forest model with one-hot encoded features and an interactive
          Streamlit interface for real-time predictions.
        </p>
        <div class="metrics"><span class="metric">Random Forest</span></div>
        <div class="tags">
          <span class="tag">Python</span><span class="tag">scikit-learn</span>
          <span class="tag">Pandas</span><span class="tag">Streamlit</span>
        </div>
      </article>

      <article class="project reveal" data-cat="web">
        <div class="project-top">
          <div class="project-ico">🍔</div>
          <a class="project-link" href="https://github.com/arvindk91068/react-projects-foody-zone-fronted" target="_blank" rel="noopener" aria-label="Foody Zone frontend repository">
            <svg viewBox="0 0 24 24"><path d="M14 3h7v7h-2V6.41l-9.29 9.3-1.42-1.42 9.3-9.29H14V3zM5 5h5v2H7v10h10v-3h2v5H5V5z"/></svg>
          </a>
        </div>
        <h3>Foody Zone</h3>
        <div class="role">Full-stack food delivery app</div>
        <p>
          Node/Express backend with menu CRUD, category filter &amp; search, cart with promo
          codes, delivery fee + tax calculation, order tracking and JWT authentication.
        </p>
        <div class="metrics"><span class="metric">JWT auth</span><span class="metric">REST API</span></div>
        <div class="tags">
          <span class="tag">React</span><span class="tag">Node.js</span>
          <span class="tag">Express</span><span class="tag">MongoDB</span>
          <span class="tag">JWT</span>
        </div>
      </article>

      <article class="project reveal" data-cat="data">
        <div class="project-top">
          <div class="project-ico">📊</div>
          <a class="project-link" href="https://github.com/arvindk91068" target="_blank" rel="noopener" aria-label="Sales Analysis Dashboard repository">
            <svg viewBox="0 0 24 24"><path d="M14 3h7v7h-2V6.41l-9.29 9.3-1.42-1.42 9.3-9.29H14V3zM5 5h5v2H7v10h10v-3h2v5H5V5z"/></svg>
          </a>
        </div>
        <h3>Sales Analysis Dashboard</h3>
        <div class="role">Data cleaning and business insights</div>
        <p>
          Cleans sales data, handles missing values and outliers, and builds interactive
          Power BI visualizations for decision-making.
        </p>
        <div class="metrics"><span class="metric">Power BI</span></div>
        <div class="tags">
          <span class="tag">Python</span><span class="tag">Pandas</span>
          <span class="tag">Matplotlib</span><span class="tag">Power BI</span>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- ================= EDUCATION ================= -->
<section class="section" id="education">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow grad">04 — Education</div>
      <h2>Academic background</h2>
    </div>

    <div class="timeline reveal">
      <div class="tl-item">
        <div class="tl-date">2023 — Expected 2027</div>
        <h3>B.Tech CSE — AI/ML &amp; Data Science</h3>
        <div class="inst">ABES Engineering College (AKTU)</div>
        <span class="score">CGPA 7.0</span>
      </div>
      <div class="tl-item">
        <div class="tl-date">2022</div>
        <h3>Class 12th</h3>
        <div class="inst">SSSSS Inter College Bahuara</div>
        <span class="score">79%</span>
      </div>
      <div class="tl-item">
        <div class="tl-date">2020</div>
        <h3>Class 10th</h3>
        <div class="inst">SSSSS Inter College Bahuara</div>
        <span class="score">70%</span>
      </div>
    </div>
  </div>
</section>

<!-- ================= CERTIFICATIONS ================= -->
<section class="section" id="certs">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow grad">05 — Certifications</div>
      <h2>Verified learning</h2>
      <p>Six certifications across ML, SQL, JavaScript, front-end, Python and Google AI.</p>
    </div>

    <div class="certs-grid">
      <div class="cert reveal">
        <div class="cert-ico">🧠</div>
        <div>
          <h4>Machine Learning with Python</h4>
          <div class="issuer">Cognitive Class (IBM Developer Skills Network)</div>
          <span class="year">2025</span>
        </div>
      </div>
      <div class="cert reveal">
        <div class="cert-ico">🗄️</div>
        <div>
          <h4>SQL</h4>
          <div class="issuer">HackerRank</div>
          <span class="year">2025</span>
        </div>
      </div>
      <div class="cert reveal">
        <div class="cert-ico">⚡</div>
        <div>
          <h4>JavaScript (Basic)</h4>
          <div class="issuer">HackerRank</div>
          <span class="year">2025</span>
        </div>
      </div>
      <div class="cert reveal">
        <div class="cert-ico">🎨</div>
        <div>
          <h4>Introduction to Front-End Development</h4>
          <div class="issuer">Meta (Coursera)</div>
          <span class="year">2026</span>
        </div>
      </div>
      <div class="cert reveal">
        <div class="cert-ico">🐍</div>
        <div>
          <h4>Learn Python Programming: Beginner to Master</h4>
          <div class="issuer">Udemy</div>
          <span class="year">2024</span>
        </div>
      </div>
      <div class="cert reveal">
        <div class="cert-ico">✨</div>
        <div>
          <h4>Gemini Certified University Student</h4>
          <div class="issuer">Google for Education</div>
          <span class="year">2026</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= GITHUB ================= -->
<section class="section" id="github">
  <div class="wrap">
    <div class="section-head reveal">
      <div class="eyebrow grad">06 — GitHub Activity</div>
      <h2>Shipping in public</h2>
    </div>

    <div class="gh-wrap reveal">
      <div class="gh-badges">
        <img src="https://img.shields.io/github/followers/arvindk91068?label=Followers&style=for-the-badge&logo=github&color=6C63FF" alt="GitHub followers">
        <img src="https://img.shields.io/badge/dynamic/json?url=https://api.github.com/users/arvindk91068&query=public_repos&label=Public%20Repos&style=for-the-badge&logo=github&color=00C9A7" alt="Public repositories">
      </div>

      <img class="contrib"
        src="https://ghchart.rshah.org/6C63FF/arvindk91068"
        alt="GitHub contribution graph for arvindk91068"
        loading="lazy">
    </div>
  </div>
</section>

<!-- ================= CONTACT ================= -->
<section class="section" id="contact">
  <div class="wrap">
    <div class="contact reveal">
      <div class="eyebrow grad">07 — Contact</div>
      <h2>Let's build something</h2>
      <p>
        I'm actively looking for <strong>AI/ML internships</strong> and
        <strong>2027 new-grad roles</strong>. Fastest way to reach me is email.
      </p>

      <div class="email-box" id="email-box" role="button" tabindex="0" aria-label="Copy email address">
        <svg viewBox="0 0 24 24"><path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"/></svg>
        shaharvind327@gmail.com
      </div>

      <div class="contact-actions">
        <a class="btn btn-primary" href="mailto:shaharvind327@gmail.com">
          <svg viewBox="0 0 24 24"><path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"/></svg>
          Email me
        </a>
        <a class="btn btn-ghost" href="https://www.linkedin.com/in/arvind-kumar-bb7389296/" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24"><path d="M4.98 3.5a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5zM3 9h4v12H3V9zm7 0h3.8v1.64h.05c.53-1 1.83-2.05 3.77-2.05C21.4 8.6 22 11 22 14.1V21h-4v-6.1c0-1.46-.03-3.34-2.04-3.34-2.04 0-2.35 1.6-2.35 3.24V21h-4V9z"/></svg>
          LinkedIn
        </a>
        <a class="btn btn-ghost" href="https://github.com/arvindk91068" target="_blank" rel="noopener">
          <svg viewBox="0 0 24 24"><path d="M12 2a10 10 0 0 0-3.16 19.49c.5.09.68-.22.68-.48v-1.7c-2.78.6-3.37-1.34-3.37-1.34-.45-1.16-1.11-1.47-1.11-1.47-.91-.62.07-.61.07-.61 1 .07 1.53 1.03 1.53 1.03.9 1.53 2.35 1.09 2.92.83.09-.65.35-1.09.63-1.34-2.22-.25-4.56-1.11-4.56-4.94 0-1.09.39-1.98 1.03-2.68-.1-.25-.45-1.27.1-2.65 0 0 .84-.27 2.75 1.02a9.6 9.6 0 0 1 5 0c1.91-1.29 2.75-1.02 2.75-1.02.55 1.38.2 2.4.1 2.65.64.7 1.03 1.59 1.03 2.68 0 3.84-2.34 4.69-4.57 4.94.36.31.68.92.68 1.85v2.74c0 .27.18.58.69.48A10 10 0 0 0 12 2z"/></svg>
          GitHub
        </a>
      </div>
    </div>
  </div>
</section>

</main>

<footer>
  <div class="wrap">
    <p>© <span id="year"></span> Arvind Kumar · Built with <span class="heart">♥</span> and vanilla code</p>
  </div>
</footer>

<!-- ================= FLOATING UI ================= -->
<button class="totop" id="totop" aria-label="Back to top">
  <svg viewBox="0 0 24 24"><path d="M12 4l8 8-1.41 1.41L13 7.83V20h-2V7.83L5.41 13.41 4 12l8-8z"/></svg>
</button>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<!-- ================= COMMAND PALETTE ================= -->
<div class="cmdk" id="cmdk" role="dialog" aria-modal="true" aria-label="Command palette">
  <div class="cmdk-panel">
    <input class="cmdk-input" id="cmdk-input" type="text" placeholder="Type a command or jump to a section…" autocomplete="off" spellcheck="false">
    <div class="cmdk-list" id="cmdk-list"></div>
  </div>
</div>

<script>
(function(){
  'use strict';
  const root = document.documentElement;
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (reduceMotion) root.classList.add('reduce-motion');

  /* ---------- Theme ---------- */
  const saved = localStorage.getItem('theme');
  if (saved === 'light' || saved === 'dark') root.setAttribute('data-theme', saved);

  function toggleTheme(){
    const next = root.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
    root.setAttribute('data-theme', next);
    localStorage.setItem('theme', next);
    toast(next === 'dark' ? 'Dark mode on' : 'Light mode on');
  }
  document.getElementById('theme-toggle').addEventListener('click', toggleTheme);

  /* ---------- Toast ---------- */
  let toastTimer;
  function toast(msg){
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => el.classList.remove('show'), 2300);
  }

  /* ---------- Typing ---------- */
  const phrases = [
    'AI/ML Engineer in the making',
    'Python · TensorFlow · Flask',
    'Explainable AI with Grad-CAM',
    'Data Science & Web Development'
  ];
  const typedEl = document.getElementById('typed');
  let pi = 0, ci = 0, deleting = false;

  function type(){
    if (reduceMotion){
      typedEl.textContent = phrases[0];
      return;
    }
    const word = phrases[pi];
    if (!deleting){
      typedEl.textContent = word.slice(0, ++ci);
      if (ci === word.length){
        deleting = true;
        return setTimeout(type, 1800);
      }
    } else {
      typedEl.textContent = word.slice(0, --ci);
      if (ci === 0){
        deleting = false;
        pi = (pi + 1) % phrases.length;
        return setTimeout(type, 350);
      }
    }
    setTimeout(type, deleting ? 42 : 78);
  }
  type();

  /* ---------- Scroll: progress, header, back-to-top ---------- */
  const progress = document.querySelector('.progress');
  const header = document.getElementById('header');
  const totop = document.getElementById('totop');

  function onScroll(){
    const h = document.documentElement;
    const max = h.scrollHeight - h.clientHeight;
    const pct = max > 0 ? (h.scrollTop / max) * 100 : 0;
    progress.style.width = pct + '%';
    header.classList.toggle('scrolled', h.scrollTop > 8);
    totop.classList.toggle('show', h.scrollTop > 620);
  }
  window.addEventListener('scroll', onScroll, {passive:true});
  onScroll();

  totop.addEventListener('click', () => window.scrollTo({top:0, behavior: reduceMotion ? 'auto' : 'smooth'}));

  /* ---------- Active nav via IntersectionObserver ---------- */
  const sections = Array.from(document.querySelectorAll('main section[id]'));
  const navAnchors = Array.from(document.querySelectorAll('.nav-links a'));

  const navObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (!entry.isIntersecting) return;
      const id = entry.target.id;
      navAnchors.forEach(a => {
        a.classList.toggle('active', a.getAttribute('href') === '#' + id);
      });
    });
  }, {rootMargin: '-45% 0px -50% 0px', threshold: 0});

  sections.forEach(s => navObserver.observe(s));

  /* ---------- Reveal animations ---------- */
  const revealObs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting){
        e.target.classList.add('in');
        revealObs.unobserve(e.target);
      }
    });
  }, {threshold: 0.12});

  document.querySelectorAll('.reveal').forEach(el => revealObs.observe(el));

  /* ---------- Animated counters ---------- */
  const counters = document.querySelectorAll('[data-count]');
  const countObs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (!e.isIntersecting) return;
      const el = e.target;
      const raw = el.dataset.count;
      const target = parseFloat(raw);
      const decimals = (raw.split('.')[1] || '').length;

      if (reduceMotion){
        el.textContent = target.toFixed(decimals);
        countObs.unobserve(el);
        return;
      }

      const duration = 1400;
      const start = performance.now();

      function step(now){
        const t = Math.min((now - start) / duration, 1);
        const eased = 1 - Math.pow(1 - t, 3);
        el.textContent = (target * eased).toFixed(decimals);
        if (t < 1) requestAnimationFrame(step);
      }
      requestAnimationFrame(step);
      countObs.unobserve(el);
    });
  }, {threshold: 0.5});

  counters.forEach(c => countObs.observe(c));

  /* ---------- Project filter ---------- */
  const filterBtns = document.querySelectorAll('.filter-btn');
  const projectEls = document.querySelectorAll('.project');

  filterBtns.forEach(btn => {
    btn.addEventListener('click', () => {
      filterBtns.forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      const f = btn.dataset.filter;

      projectEls.forEach(p => {
        const cats = (p.dataset.cat || '').split(' ');
        const show = f === 'all' || cats.includes(f);
        p.style.display = show ? '' : 'none';
      });
    });
  });

  /* ---------- Copy email ---------- */
  async function copyEmail(){
    const email = 'shaharvind327@gmail.com';
    try {
      await navigator.clipboard.writeText(email);
      toast('Email copied to clipboard');
    } catch {
      toast('Copy failed — email: ' + email);
    }
  }
  const emailBox = document.getElementById('email-box');
  emailBox.addEventListener('click', copyEmail);
  emailBox.addEventListener('keydown', (e) => {
    if (e.key === 'Enter' || e.key === ' '){ e.preventDefault(); copyEmail(); }
  });

  /* ---------- Mobile menu ---------- */
  const hamburger = document.getElementById('hamburger');
  const navLinks = document.getElementById('nav-links');

  hamburger.addEventListener('click', () => {
    const open = navLinks.classList.toggle('open');
    hamburger.setAttribute('aria-expanded', String(open));
  });

  navLinks.querySelectorAll('a').forEach(a => {
    a.addEventListener('click', () => {
      navLinks.classList.remove('open');
      hamburger.setAttribute('aria-expanded', 'false');
    });
  });

  /* ---------- Command palette ---------- */
  const cmdk = document.getElementById('cmdk');
  const cmdkInput = document.getElementById('cmdk-input');
  const cmdkList = document.getElementById('cmdk-list');

  const scrollToId = (id) => {
    const el = document.getElementById(id);
    if (el) el.scrollIntoView({behavior: reduceMotion ? 'auto' : 'smooth', block: 'start'});
  };

  const commands = [
    { label:'Go to About',            hint:'section', ico:'👤', run: () => scrollToId('about') },
    { label:'Go to Skills',           hint:'section', ico:'🧩', run: () => scrollToId('skills') },
    { label:'Go to Projects',         hint:'section', ico:'🚀', run: () => scrollToId('projects') },
    { label:'Go to Education',        hint:'section', ico:'🎓', run: () => scrollToId('education') },
    { label:'Go to Certifications',   hint:'section', ico:'🏆', run: () => scrollToId('certs') },
    { label:'Go to Contact',          hint:'section', ico:'✉️', run: () => scrollToId('contact') },
    { label:'Toggle theme',           hint:'appearance', ico:'🌗', run: toggleTheme },
    { label:'Copy email address',     hint:'action', ico:'📋', run: copyEmail },
    { label:'Download resume',        hint:'action', ico:'📄', run: () => document.getElementById('resume-link').click() },
    { label:'Open LinkedIn',          hint:'link', ico:'💼', run: () => window.open('https://www.linkedin.com/in/arvind-kumar-bb7389296/', '_blank', 'noopener') },
    { label:'Open GitHub profile',    hint:'link', ico:'🐙', run: () => window.open('https://github.com/arvindk91068', '_blank', 'noopener') },
    { label:'Open Foody Zone repo',   hint:'link', ico:'🍔', run: () => window.open('https://github.com/arvindk91068/react-projects-foody-zone-fronted', '_blank', 'noopener') }
  ];

  let filtered = commands.slice();
  let selected = 0;

  function renderCmds(query){
    const q = (query || '').trim().toLowerCase();
    filtered = commands.filter(c =>
      c.label.toLowerCase().includes(q) || c.hint.toLowerCase().includes(q)
    );
    if (selected >= filtered.length) selected = 0;

    cmdkList.innerHTML = '';

    if (filtered.length === 0){
      const empty = document.createElement('div');
      empty.className = 'cmdk-empty';
      empty.textContent = 'No matching commands';
      cmdkList.appendChild(empty);
      return;
    }

    filtered.forEach((c, i) => {
      const item = document.createElement('div');
      item.className = 'cmdk-item' + (i === selected ? ' sel' : '');
      item.innerHTML =
        '<span class="ico">' + c.ico + '</span>' +
        '<span>' + c.label + '</span>' +
        '<span class="hint">' + c.hint + '</span>';
      item.addEventListener('click', () => { closePalette(); c.run(); });
      item.addEventListener('mouseenter', () => {
        selected = i;
        renderCmds(cmdkInput.value);
      });
      cmdkList.appendChild(item);
    });
  }

  function openPalette(){
    cmdk.classList.add('open');
    cmdkInput.value = '';
    selected = 0;
    renderCmds('');
    setTimeout(() => cmdkInput.focus(), 30);
  }

  function closePalette(){
    cmdk.classList.remove('open');
  }

  document.getElementById('open-palette').addEventListener('click', openPalette);

  cmdkInput.addEventListener('input', () => {
    selected = 0;
    renderCmds(cmdkInput.value);
  });

  cmdk.addEventListener('click', (e) => {
    if (e.target === cmdk) closePalette();
  });

  document.addEventListener('keydown', (e) => {
    const isOpen = cmdk.classList.contains('open');

    if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k'){
      e.preventDefault();
      isOpen ? closePalette() : openPalette();
      return;
    }

    if (!isOpen) return;

    if (e.key === 'Escape'){
      closePalette();
    } else if (e.key === 'ArrowDown'){
      e.preventDefault();
      selected = (selected + 1) % Math.max(filtered.length, 1);
      renderCmds(cmdkInput.value);
    } else if (e.key === 'ArrowUp'){
      e.preventDefault();
      selected = (selected - 1 + filtered.length) % Math.max(filtered.length, 1);
      renderCmds(cmdkInput.value);
    } else if (e.key === 'Enter'){
      e.preventDefault();
      const cmd = filtered[selected];
      if (cmd){ closePalette(); cmd.run(); }
    }
  });

  /* ---------- Year ---------- */
  document.getElementById('year').textContent = new Date().getFullYear();

  /* ---------- Resume link fallback ---------- */
  const resumeLink = document.getElementById('resume-link');
  resumeLink.addEventListener('click', (e) => {
    // If resume.pdf is missing, fall back to print-to-PDF.
    fetch('resume.pdf', {method:'HEAD'})
      .then(r => { if (!r.ok) throw new Error(); })
      .catch(() => {
        e.preventDefault();
        toast('resume.pdf not found — opening print dialog');
        setTimeout(() => window.print(), 400);
      });
  });
})();
</script>
</body>
</html>
