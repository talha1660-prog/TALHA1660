# TİMSAH ARENASI
<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Timsah Arenası</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:ital,wght@0,700;1,800&family=Barlow:wght@400;600&display=swap">
<style>
:root{--bg:#06321f;--panel:#0d4a2f;--line:#2b7a55;--fg:#f4fbf6;--mute:#a9cdb9;--accent:#3ddc7f;--ink:#04200f;color-scheme:dark}
*{box-sizing:border-box}
[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.45 Barlow,system-ui,sans-serif}
.wrap{max-width:560px;margin:0 auto;padding:16px 16px 40px}
.stripes{height:14px;background:repeating-linear-gradient(90deg,#f4fbf6 0 28px,#118a4b 28px 56px)}
h1{font:italic 800 clamp(40px,13vw,64px)/.95 "Barlow Condensed",sans-serif;margin:16px 0 4px;text-transform:uppercase}
p{margin:6px 0}.mute{color:var(--mute);font-size:14px}
button,input{font:inherit}
button{cursor:pointer;border:1px solid var(--line);background:var(--panel);color:var(--fg);border-radius:6px;padding:10px 14px}
button:hover{border-color:var(--accent)}
:focus-visible{outline:3px solid var(--fg);outline-offset:2px}
button.main,.tabs button[aria-selected=true]{background:var(--accent);color:var(--ink);border-color:var(--accent);font-weight:600}
.tabs{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:16px 0}
.grid{display:grid;grid-template-columns:minmax(0,.8fr) repeat(3,minmax(0,1fr));gap:5px;margin:12px 0}
.head{display:flex;align-items:center;justify-content:center;text-align:center;font:700 17px/1.1 "Barlow Condensed",sans-serif;text-transform:uppercase;padding:6px 2px}
.cell{aspect-ratio:1;padding:4px;min-width:0;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:12px;overflow-wrap:anywhere;line-height:1.15}
.cell b{font:italic 800 34px/1 "Barlow Condensed",sans-serif}
.cell.O{background:#f4fbf6;color:var(--ink)}.cell.X{background:#118a4b}
.cell.win{outline:4px solid #ffd84d}.cell.sel{border:3px solid var(--accent)}
input{width:100%;padding:11px;border-radius:6px;border:1px solid var(--line);background:var(--ink);color:var(--fg)}
.row{display:flex;flex-wrap:wrap;gap:8px;margin:8px 0}
#msg{min-height:1.5em;font-weight:600}
.opts{display:grid;gap:8px;margin:12px 0}.opts button{text-align:left}
.opts .ok{background:var(--accent);color:var(--ink)}.opts .no{background:#7a2118}
h2{font:700 26px/1.15 "Barlow Condensed",sans-serif;margin:8px 0}
</style>
</head>
<body>
