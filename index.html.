<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Philips | Creador de contenido</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
<style>
:root{
  color-scheme:dark;
  --bg:#0a0505; --panel:#150b0b; --line:#4a1a1a; --glow:#ff3b3b; --text:#f7e8e8; --muted:#b59696;
  --px:"Press Start 2P",ui-monospace,Menlo,Consolas,monospace;
  --sans:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
}
html{scroll-behavior:smooth;scroll-padding-top:calc(76px + env(safe-area-inset-top,0px))}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--text);font-family:var(--sans);line-height:1.6;background-image:radial-gradient(ellipse at 50% 0%,rgba(255,59,59,.18),transparent 65%),radial-gradient(ellipse at 50% 100%,rgba(255,59,59,.12),transparent 60%);background-attachment:fixed}
#bg{position:fixed;top:0;left:0;z-index:-1;pointer-events:none}
a{color:inherit;text-decoration:none}
.wrap{max-width:960px;margin:0 auto;padding:0 20px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;padding:12px 0;backdrop-filter:blur(8px);background:rgba(10,5,5,.8)}
.bar{display:flex;align-items:center;justify-content:space-between;gap:12px;border:1px solid var(--line);border-radius:14px;padding:10px 14px;background:var(--panel)}
.logo{display:flex;align-items:center;gap:10px;font-weight:700}
.logo i{display:grid;place-items:center;width:30px;height:30px;border:1px solid var(--glow);border-radius:8px;font:normal 13px var(--px);color:var(--glow)}
nav{display:flex;gap:16px;font-size:14px;color:var(--muted);overflow-x:auto}
nav a:hover,nav a:focus-visible{color:var(--glow)}
.hero{padding:64px 0 40px}
h1{font:normal clamp(30px,10vw,76px)/1.1 var(--px);margin:0 0 22px;color:var(--glow);text-shadow:0 0 24px rgba(255,59,59,.55);overflow-wrap:anywhere}
.hero p{max-width:52ch;color:var(--muted);font-size:17px;margin:0 0 26px}
.btns{display:flex;flex-wrap:wrap;gap:10px}
.btn{display:inline-block;padding:12px 20px;border:1px solid var(--line);border-radius:12px;background:var(--panel);font-weight:600}
.btn.main{background:var(--glow);color:#1a0303;border-color:var(--glow);box-shadow:0 0 22px rgba(255,59,59,.35)}
.btn:hover,.btn:focus-visible{border-color:var(--glow);outline:none}
.handles{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px;margin-top:22px;max-width:420px}
.handles div{border:1px solid var(--line);border-radius:12px;padding:10px 14px;background:var(--panel);font-size:14px}
.handles small{display:block;color:var(--muted);font-size:11px}
section{padding:46px 0}
h2{font:normal clamp(18px,5vw,30px)/1.3 var(--px);margin:0 0 8px;text-align:center}
.sub{text-align:center;color:var(--muted);margin:0 0 28px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}
.card{border:1px solid var(--line);border-radius:16px;padding:22px;background:var(--panel)}
.card{cursor:pointer;transition:border-color .2s,box-shadow .2s}.card.hot{border-color:var(--glow);box-shadow:0 0 28px rgba(255,59,59,.2)}.card.hot .btn{background:var(--glow);color:#1a0303;border-color:var(--glow);box-shadow:0 0 22px rgba(255,59,59,.35)}.btn:active{background:var(--glow);color:#1a0303;border-color:var(--glow)}nav a.on{color:var(--glow)}
*{-webkit-tap-highlight-color:transparent}
.viewer{max-width:360px;margin:0 auto;border:1px solid var(--line);border-radius:22px;padding:12px;background:var(--panel)}
#sk{display:block;width:100%;height:340px;touch-action:pan-y;cursor:grab;border-radius:14px}
.ctl{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:10px}
.ctl .btn{padding:8px 14px;border-radius:10px;font:600 13px var(--sans);color:var(--text);cursor:pointer}
.ctl .btn.on{background:var(--glow);color:#1a0303;border-color:var(--glow)}
button.btn{font:600 16px var(--sans);color:var(--text);cursor:pointer}
.modal{position:fixed;inset:0;z-index:20;display:flex;align-items:center;justify-content:center;padding:20px;background:rgba(5,2,2,.7);backdrop-filter:blur(6px);-webkit-backdrop-filter:blur(6px);opacity:0;visibility:hidden;pointer-events:none;transition:opacity .35s ease,visibility .35s}
.modal.open{opacity:1;visibility:visible;pointer-events:auto}
.mbox{width:100%;max-width:340px;border:1px solid var(--glow);border-radius:20px;padding:26px 20px;background:var(--panel);text-align:center;box-shadow:0 0 28px rgba(255,59,59,.2)}
.mbox h3{margin:0 0 14px;font:normal 15px var(--px)}
.mbox .u{font:normal 14px/1.5 var(--px);color:var(--glow);margin:0 0 22px;overflow-wrap:anywhere}
.mrow{display:flex;gap:10px;justify-content:center;flex-wrap:wrap}
@media (prefers-reduced-motion:reduce){.modal{transition:none}}
.card,.btn,nav a{-webkit-user-select:none;user-select:none}
.card{transition:border-color .45s ease,box-shadow .45s ease}
.btn,nav a{transition:background-color .45s ease,color .45s ease,border-color .45s ease,box-shadow .45s ease}
@media (prefers-reduced-motion:reduce){.card,.btn,nav a{transition:none}}
.card h3{margin:0 0 6px;font-size:18px}
.price{font:normal 18px/1.4 var(--px);color:var(--glow);margin:10px 0}
.card p{margin:0 0 18px;color:var(--muted);font-size:15px}
.card .btn{width:100%;text-align:center;font-size:14px}
.step b{font:normal 16px var(--px);color:var(--glow);display:block;margin-bottom:10px}
.list{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px}
.list div{border:1px solid var(--line);border-radius:12px;padding:16px 18px;background:var(--panel)}
.list strong{font:normal 13px var(--px);display:block;margin-bottom:6px;overflow-wrap:anywhere}
.list span{color:var(--muted);font-size:14px}
.contact{text-align:center;border:1px solid var(--line);border-radius:20px;padding:34px 20px;background:var(--panel);max-width:560px;margin:0 auto}
.contact p{margin:0 0 18px;font-size:18px;overflow-wrap:anywhere}
footer{padding:26px 0 34px;color:var(--muted);font-size:13px;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}
footer b{font:normal 12px var(--px);color:var(--glow)}
@media (prefers-reduced-motion:no-preference){.main{transition:transform .15s,background-color .45s ease,box-shadow .45s ease}.main:hover{transform:translateY(-2px)}}
