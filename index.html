<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>ДСК · Повітряна обстановка</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Exo+2:wght@600;700;800&family=Inter:wght@400;600;700&family=JetBrains+Mono:wght@500;700&display=swap">
<link rel="stylesheet" href="https://cdn.maptiler.com/maptiler-sdk-js/v2.5.0/maptiler-sdk.css">
<style>
/* =====================================================================
   ДСК v3 · кіберпанк-HUD
   палітра: ніч #040912 · ціан #38d8ff · синій #2f7bff · бурштин #ffb020 · червоний #ff3d57 · зелений #2ee6a0
   шрифти: Exo 2 (заголовки) · JetBrains Mono (дані) · Inter (текст)
   ===================================================================== */
:root{
  --bg:#040912; --panel:#07111f; --card:#0a1a2e; --line:rgba(56,216,255,.16); --line2:rgba(56,216,255,.42);
  --txt:#d8ecff; --mut:#6f8fb2; --body:#a9c3e0;
  --cy:#38d8ff; --bl:#2f7bff; --gr:#2ee6a0; --am:#ffb020; --rd:#ff3d57; --ye:#ffd500;
  --glass:rgba(5,12,24,.8); --hover:#102640; --chipon:rgba(56,216,255,.12); --av:#10243b; --tagg:#10243b; --mask:#030710;
  --orange:#ffb020; --red:#ff3d57; --green:#2ee6a0; --amber:#ffb020;
  --disp:"Exo 2",Inter,system-ui,sans-serif; --mono:"JetBrains Mono",ui-monospace,Menlo,Consolas,monospace;
}
html[data-theme="black"]{ --bg:#000; --panel:#02060c; --card:#050d17; --glass:rgba(0,0,0,.84); --hover:#0b1a2c; --mask:#000; }
html[data-theme="blue"]{ --bg:#06122a; --panel:#0a1b3a; --card:#0e2450; --line:rgba(120,180,255,.24); --line2:rgba(120,180,255,.5);
  --glass:rgba(8,20,46,.82); --hover:#15336a; --mask:#06122a; --cy:#6ee0ff; --mut:#86a6d4; }
html[data-theme="light"]{ --bg:#e8eef7; --panel:#f6f9fd; --card:#e9f0fa; --line:rgba(30,90,170,.22); --line2:rgba(30,90,170,.5);
  --txt:#0d1b2e; --mut:#4b6584; --body:#27405f; --cy:#0077c8; --gr:#079669; --am:#c77700; --rd:#d4213d;
  --glass:rgba(255,255,255,.9); --hover:#dce8f7; --chipon:rgba(0,119,200,.12); --av:#d3e1f3; --tagg:#d3e1f3; --mask:#e3ebf6; }

*{ box-sizing:border-box; }
html,body{ height:100%; margin:0; color:var(--txt); overflow:hidden;
  font:13px/1.45 Inter,system-ui,-apple-system,"Segoe UI",Roboto,sans-serif; }
body{ background:
  radial-gradient(1100px 560px at 15% -10%, rgba(47,123,255,.14), transparent 60%),
  radial-gradient(900px 500px at 100% 100%, rgba(56,216,255,.09), transparent 60%), var(--bg); }
button,input{ font:inherit; color:inherit; }
button:focus-visible,input:focus-visible{ outline:2px solid var(--cy); outline-offset:2px; }
#app{ display:flex; flex-direction:column; height:100%; }
::-webkit-scrollbar{ width:6px; height:6px; } ::-webkit-scrollbar-thumb{ background:rgba(56,216,255,.25); border-radius:3px; } ::-webkit-scrollbar-track{ background:transparent; }

/* ---------- шапка ---------- */
#top{ position:relative; display:flex; align-items:center; justify-content:space-between; gap:16px; padding:12px 18px 11px;
  border-bottom:1px solid var(--line); background:linear-gradient(180deg,rgba(9,22,40,.96),rgba(5,12,22,.92)); transition:border-color .4s, box-shadow .4s; }
#top::before{ content:""; position:absolute; left:0; right:0; top:0; height:3px; background:linear-gradient(90deg,#0057b8 50%,#ffd500 50%); opacity:.9; }
#top.alarm{ border-bottom-color:rgba(255,61,87,.7); box-shadow:0 6px 30px rgba(255,61,87,.18); }
.brand{ display:flex; align-items:center; gap:14px; min-width:0; }
.logo{ width:36px; height:36px; flex:none; filter:drop-shadow(0 0 8px rgba(56,216,255,.55)); }
.brand h1{ margin:0; font:800 18px var(--disp); letter-spacing:.2em; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.brand small{ display:block; margin-top:1px; color:var(--mut); font:500 11px var(--mono); letter-spacing:.14em; white-space:nowrap; }
.secure{ display:flex; align-items:center; gap:8px; margin-left:6px; font:600 11px var(--mono); letter-spacing:.14em; color:var(--gr); white-space:nowrap; }
.secure i{ width:9px; height:9px; border-radius:50%; border:2px solid var(--gr); box-shadow:0 0 8px var(--gr); animation:glow 2.4s ease-in-out infinite; }
.hch{ display:flex; border:1px solid var(--line); background:rgba(5,12,24,.6); flex:none; }
.hch div{ padding:7px 14px; border-left:1px solid var(--line); font:500 11px var(--mono); color:var(--mut); letter-spacing:.1em; white-space:nowrap; }
.hch div:first-child{ border-left:0; }
.hch b{ margin-left:6px; color:var(--txt); font-weight:700; }
.hch b.ok{ color:var(--gr); } .hch b.bad{ color:var(--rd); animation:blink .8s infinite; }
#sync{ position:absolute; left:0; bottom:-1px; height:2px; width:0; background:linear-gradient(90deg,var(--bl),var(--cy)); box-shadow:0 0 8px var(--cy); transition:width .5s linear; }

/* ---------- стрічка зведень ---------- */
#ticker{ display:flex; align-items:center; height:32px; overflow:hidden; border-bottom:1px solid var(--line); background:rgba(4,10,20,.82); }
.tl{ flex:none; height:100%; display:flex; align-items:center; gap:9px; padding:0 14px; border-right:1px solid var(--line); font:700 11px var(--mono); letter-spacing:.16em; color:var(--cy); }
.tl::after{ content:""; width:6px; height:6px; border-radius:50%; background:var(--am); box-shadow:0 0 8px var(--am); }
.tw{ flex:1; min-width:0; overflow:hidden; white-space:nowrap; -webkit-mask-image:linear-gradient(90deg,transparent,#000 28px,#000 calc(100% - 28px),transparent); mask-image:linear-gradient(90deg,transparent,#000 28px,#000 calc(100% - 28px),transparent); }
.tt{ display:inline-block; white-space:nowrap; animation:tick 60s linear infinite; }
.ti{ display:inline-block; padding-right:64px; font:500 12px var(--mono); color:var(--body); }
.ti b{ color:var(--am); margin-right:6px; } .ti.z{ color:#ff9aa8; } .ti.ok{ color:var(--gr); }

/* ---------- каркас ---------- */
#main{ flex:1; min-height:0; display:flex; }
#left{ width:290px; flex:none; display:flex; flex-direction:column; gap:10px; padding:10px; overflow-y:auto; min-height:0;
  border-right:1px solid var(--line); background:linear-gradient(180deg,rgba(6,14,26,.92),rgba(4,9,18,.96)); }
#feed{ width:380px; flex:none; display:flex; flex-direction:column; gap:10px; padding:10px; min-height:0;
  border-left:1px solid var(--line); background:linear-gradient(180deg,rgba(6,14,26,.92),rgba(4,9,18,.96)); }
#feed.hide{ display:none; }
#mapwrap{ position:relative; flex:1; min-width:0; overflow:hidden; container-type:size; container-name:mw; }
#map{ position:absolute; inset:0; }
#map canvas{ filter:saturate(.95) contrast(1.06) brightness(.96); }

/* ---------- панелі ---------- */
.pn{ position:relative; flex:none; padding:12px; border:1px solid var(--line);
  background:linear-gradient(180deg,rgba(11,26,46,.72),rgba(6,14,26,.82)); box-shadow:inset 0 0 40px rgba(56,216,255,.03); transition:border-color .4s, box-shadow .4s; }
.pn::before,.pn::after,.hudp::before,.hudp::after{ content:""; position:absolute; width:10px; height:10px; border:2px solid var(--cy); pointer-events:none; }
.pn::before,.hudp::before{ left:-1px; top:-1px; border-right:0; border-bottom:0; }
.pn::after,.hudp::after{ right:-1px; bottom:-1px; border-left:0; border-top:0; }
.pn.alarm{ border-color:rgba(255,61,87,.65); box-shadow:0 0 26px rgba(255,61,87,.22), inset 0 0 40px rgba(255,61,87,.06); }
.pn.alarm::before,.pn.alarm::after{ border-color:var(--rd); }
.pt{ display:flex; align-items:center; gap:9px; margin:-2px 0 10px; font:700 11px var(--disp); letter-spacing:.2em; color:var(--cy); }
.pt::before{ content:""; width:6px; height:6px; flex:none; background:var(--cy); box-shadow:0 0 8px var(--cy); }
.pt::after{ content:""; flex:1; height:1px; background:linear-gradient(90deg,var(--line2),transparent); }
.pt em{ order:1; font:500 10px var(--mono); font-style:normal; color:var(--mut); letter-spacing:.1em; }
.kv{ display:flex; justify-content:space-between; gap:10px; padding:5px 0; border-bottom:1px solid rgba(56,216,255,.09); font:500 11px var(--mono); letter-spacing:.06em; color:var(--mut); }
.kv:last-child{ border-bottom:0; } .kv b{ color:var(--txt); font-weight:700; text-align:right; }

/* ---------- радар ---------- */
#radar{ position:relative; width:100%; max-width:262px; aspect-ratio:1; margin:2px auto 12px; border-radius:50%; overflow:hidden;
  border:1px solid var(--line2); background:radial-gradient(circle,rgba(47,123,255,.24),rgba(2,8,18,.75) 72%);
  box-shadow:inset 0 0 40px rgba(47,123,255,.3), 0 0 30px rgba(56,216,255,.12); }
.rr{ position:absolute; left:50%; top:50%; transform:translate(-50%,-50%); border:1px dashed rgba(56,216,255,.3); border-radius:50%; }
.r1{ width:23%; height:23%; } .r2{ width:46%; height:46%; } .r3{ width:69%; height:69%; } .r4{ width:92%; height:92%; border-style:solid; border-color:rgba(56,216,255,.38); }
#radar .rx,#radar .ry{ position:absolute; background:rgba(56,216,255,.2); } .rx{ left:0; right:0; top:50%; height:1px; } .ry{ top:0; bottom:0; left:50%; width:1px; }
.rtk{ position:absolute; inset:0; border-radius:50%; background:repeating-conic-gradient(rgba(56,216,255,.65) 0 .7deg, transparent .7deg 10deg);
  -webkit-mask:radial-gradient(circle,transparent 91%,#000 92%); mask:radial-gradient(circle,transparent 91%,#000 92%); }
.rc{ position:absolute; font:700 9px var(--mono); color:var(--cy); opacity:.85; }
.rc.n{ left:50%; top:3%; transform:translateX(-50%); } .rc.s{ left:50%; bottom:3%; transform:translateX(-50%); } .rc.e{ right:4%; top:50%; transform:translateY(-50%); } .rc.w{ left:4%; top:50%; transform:translateY(-50%); }
.rl{ position:absolute; top:50%; margin-top:-12px; font:500 8px var(--mono); color:var(--mut); } .rl1{ left:calc(50% + 11.5%); } .rl2{ left:calc(50% + 23%); } .rl4{ left:calc(50% + 34.5%); margin-left:-6px; }
.sweep{ position:absolute; inset:0; border-radius:50%; background:conic-gradient(from -80deg,transparent,rgba(56,216,255,.5) 80deg,transparent 80deg); animation:spin 4s linear infinite; }
.rdot{ position:absolute; left:50%; top:50%; width:8px; height:8px; margin:-4px; border-radius:50%; background:var(--ye); box-shadow:0 0 0 3px #0057b8, 0 0 12px var(--ye); }
#blips i{ position:absolute; width:8px; height:8px; margin:-4px; border-radius:50%; background:var(--am); box-shadow:0 0 10px var(--am); }
#blips i.crit{ background:var(--rd); box-shadow:0 0 12px var(--rd); animation:blink .7s infinite; }

/* ---------- рівень загрози ---------- */
.thr{ display:flex; align-items:baseline; justify-content:space-between; gap:10px; }
#thrL{ font:800 22px var(--disp); letter-spacing:.14em; }
.thr small{ font:500 10px var(--mono); color:var(--mut); letter-spacing:.1em; }
.bars{ display:flex; gap:5px; margin:9px 0 2px; } .bars i{ flex:1; height:10px; background:rgba(56,216,255,.1); transform:skewX(-20deg); transition:background .3s; }
.bars i.on{ background:var(--c); box-shadow:0 0 10px var(--c); }

/* ---------- ліва: зведення ---------- */
#side{ flex:1; min-height:220px; display:flex; flex-direction:column; gap:8px; }
.stamp{ font:500 10px var(--mono); color:var(--mut); letter-spacing:.1em; }
.cnts{ display:grid; grid-template-columns:repeat(3,1fr); gap:6px; }
.cp{ display:flex; align-items:center; justify-content:space-between; gap:6px; padding:6px 9px; border:1px solid var(--line); background:rgba(56,216,255,.05); font:700 15px var(--mono); }
.cp.z{ opacity:.38; } .cp b{ font-size:15px; }
.nc{ font:500 11px var(--mono); color:var(--am); } .nc:empty{ display:none; }
.lh{ margin-top:4px; font:700 10px var(--disp); letter-spacing:.2em; color:var(--mut); }
.ll{ flex:1; min-height:60px; overflow-y:auto; display:flex; flex-direction:column; gap:8px; padding-right:2px; }
.ll .card{ cursor:default; }

/* ---------- картки подій ---------- */
.card{ background:rgba(56,216,255,.045); border:1px solid var(--line); border-left:3px solid var(--am); padding:10px 12px; cursor:pointer; transition:background .15s, border-color .15s; }
.card:hover{ background:var(--hover); border-color:var(--line2); }
.card.red{ border-left-color:var(--rd); } .card.amber{ border-left-color:var(--am); }
.ch{ display:flex; align-items:center; gap:10px; margin-bottom:8px; }
.av{ width:28px; height:28px; flex:none; display:grid; place-items:center; border-radius:50%; background:var(--av); border:1px solid var(--line2); font:700 10px var(--mono); color:var(--cy); }
.src{ flex:1; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; font-weight:600; font-size:12.5px; }
.tm{ color:var(--mut); font:500 11px var(--mono); white-space:nowrap; }
.tags{ display:flex; flex-wrap:wrap; gap:6px; margin-bottom:8px; }
.tag{ padding:2px 8px; border:1px solid; font:700 10px var(--mono); letter-spacing:.06em; }
.tag.o,.tag.a{ color:var(--am); border-color:rgba(255,176,32,.5); background:rgba(255,176,32,.1); }
.tag.r{ color:#ff8a9a; border-color:rgba(255,61,87,.55); background:rgba(255,61,87,.13); }
.tag.g{ color:var(--body); border-color:var(--line2); background:rgba(56,216,255,.08); }
.city{ margin-bottom:3px; font-weight:700; }
.body{ color:var(--body); font-size:12.5px; word-break:break-word; display:-webkit-box; -webkit-line-clamp:3; -webkit-box-orient:vertical; overflow:hidden; }
.empty{ padding:40px 10px; text-align:center; color:var(--mut); font:500 12px var(--mono); }

/* ---------- права: треки + стрічка ---------- */
#trk{ max-height:178px; overflow:auto; }
.tr{ display:grid; grid-template-columns:64px 1fr 52px 62px 52px; gap:4px; margin-top:3px; padding:4px 6px; border-left:3px solid var(--am); background:rgba(255,176,32,.07); font:500 11px var(--mono); }
.tr b{ color:var(--am); }
.tr.crit{ border-left-color:var(--rd); background:rgba(255,61,87,.15); animation:blink 1.2s infinite; }
.tr.th{ margin-top:0; border-left-color:transparent; background:none; color:var(--mut); font-size:9px; letter-spacing:.1em; }
.tr.none{ display:block; border-left-color:var(--gr); background:rgba(46,230,160,.06); color:var(--gr); }
.fpn{ flex:1; min-height:0; display:flex; flex-direction:column; }
.chips{ display:flex; flex-wrap:wrap; gap:6px; margin-bottom:10px; }
.chip{ padding:4px 11px; border-radius:99px; border:1px solid var(--line); background:rgba(56,216,255,.04); color:var(--mut); font:600 11px var(--mono); cursor:pointer; transition:all .15s; }
.chip:hover{ color:var(--txt); border-color:var(--line2); }
.chip.on{ color:var(--cy); border-color:var(--cy); background:var(--chipon); box-shadow:0 0 12px rgba(56,216,255,.2); }
#list{ flex:1; min-height:0; overflow-y:auto; display:flex; flex-direction:column; gap:8px; padding-right:2px; }

/* ---------- мапа: накладки ---------- */
.gridov{ position:absolute; inset:0; z-index:2; pointer-events:none;
  background:linear-gradient(rgba(56,216,255,.05) 1px,transparent 1px) 0 0/56px 56px, linear-gradient(90deg,rgba(56,216,255,.05) 1px,transparent 1px) 0 0/56px 56px,
             radial-gradient(ellipse at center,transparent 58%,rgba(2,6,14,.62)); }
.scan{ position:absolute; inset:0; z-index:3; pointer-events:none; background:repeating-linear-gradient(0deg,rgba(0,0,0,.12) 0 1px,transparent 1px 3px); }
.cb{ position:absolute; z-index:4; width:26px; height:26px; border:2px solid var(--cy); pointer-events:none; opacity:.8; }
.cb.a{ left:8px; top:8px; border-right:0; border-bottom:0; } .cb.b{ right:8px; top:8px; border-left:0; border-bottom:0; }
.cb.c{ left:8px; bottom:8px; border-right:0; border-top:0; } .cb.d{ right:8px; bottom:8px; border-left:0; border-top:0; }
.hudp{ position:absolute; z-index:5; padding:10px 12px; background:var(--glass); border:1px solid var(--line); -webkit-backdrop-filter:blur(10px); backdrop-filter:blur(10px); box-shadow:0 8px 28px rgba(0,0,0,.35); }
.search{ position:absolute; z-index:6; top:16px; left:24px; width:210px; }
.search input{ width:100%; padding:9px 12px 9px 34px; border:1px solid var(--line); background:var(--glass); -webkit-backdrop-filter:blur(10px); backdrop-filter:blur(10px); outline:none; font:500 12px var(--mono); }
.search input:focus{ border-color:var(--cy); box-shadow:0 0 14px rgba(56,216,255,.25); }
.search::before{ content:"⌕"; position:absolute; left:12px; top:5px; z-index:1; font-size:18px; color:var(--cy); }
.status{ position:absolute; z-index:6; top:16px; left:50%; transform:translateX(-50%); display:flex; align-items:center; gap:10px; max-width:calc(100% - 560px); padding:8px 18px;
  background:var(--glass); border:1px solid rgba(46,230,160,.45); -webkit-backdrop-filter:blur(10px); backdrop-filter:blur(10px);
  font:700 12px var(--mono); letter-spacing:.06em; white-space:nowrap; box-shadow:0 0 22px rgba(46,230,160,.12); }
.status #stxt{ overflow:hidden; text-overflow:ellipsis; }
.status .dot{ flex:none; width:9px; height:9px; border-radius:50%; background:var(--gr); box-shadow:0 0 10px var(--gr); }
.status.alert{ border-color:rgba(255,61,87,.7); color:#ffb3bd; box-shadow:0 0 28px rgba(255,61,87,.3); animation:glow 2s ease-in-out infinite; }
.status.alert .dot{ background:var(--rd); box-shadow:0 0 10px var(--rd); }
.gear{ position:absolute; z-index:6; top:16px; right:24px; width:40px; height:40px; border:1px solid var(--line); background:var(--glass); font-size:18px; cursor:pointer; -webkit-backdrop-filter:blur(10px); backdrop-filter:blur(10px); }
.gear:hover,.ctrl button:hover{ border-color:var(--cy); background:var(--hover); }
#set{ position:absolute; z-index:7; top:64px; right:24px; width:270px; padding:14px; border:1px solid var(--line2); background:var(--panel); box-shadow:0 14px 40px rgba(0,0,0,.5); display:none; }
#set.open{ display:block; }
#set h3{ margin:0 0 8px; font:700 10px var(--disp); letter-spacing:.2em; color:var(--cy); }
#set .grp{ display:flex; flex-wrap:wrap; gap:6px; margin-bottom:14px; } #set .grp:last-child{ margin-bottom:0; }
.ctrl{ position:absolute; z-index:6; right:24px; bottom:44px; display:flex; flex-direction:column; gap:8px; }
.ctrl button{ width:40px; height:40px; border:1px solid var(--line); background:var(--glass); font-size:18px; cursor:pointer; -webkit-backdrop-filter:blur(10px); backdrop-filter:blur(10px); transition:all .15s; }
.ctrl button.act{ background:var(--cy)!important; color:#03101c; border-color:var(--cy); box-shadow:0 0 16px rgba(56,216,255,.5); }
.nav{ position:absolute; z-index:6; bottom:20px; left:50%; transform:translateX(-50%); display:flex; padding:4px; border:1px solid var(--line); background:var(--glass); -webkit-backdrop-filter:blur(10px); backdrop-filter:blur(10px); }
.nav button{ padding:7px 18px; border:0; background:none; color:var(--mut); font:700 11px var(--mono); letter-spacing:.1em; cursor:pointer; }
.nav button.on{ color:var(--cy); background:var(--hover); box-shadow:inset 0 -2px 0 var(--cy); }
#fold{ position:absolute; z-index:6; right:0; top:50%; width:22px; height:56px; border:1px solid var(--line); border-right:0; background:var(--glass); color:var(--mut); cursor:pointer; }

/* матриця аналізу (кільця) */
#mx{ right:24px; top:68px; width:262px; }
.rgs{ display:flex; justify-content:space-between; margin-bottom:8px; }
.rg{ position:relative; width:76px; text-align:center; }
.rg svg{ width:76px; height:76px; transform:rotate(-90deg); display:block; }
.rg circle{ fill:none; stroke-width:5; } .rg .bgc{ stroke:rgba(56,216,255,.13); }
.rg .fgc{ stroke:var(--c,#38d8ff); stroke-linecap:round; stroke-dasharray:163.36; stroke-dashoffset:163.36; transition:stroke-dashoffset .9s ease, stroke .4s; filter:drop-shadow(0 0 4px var(--c,#38d8ff)); }
.rg b{ position:absolute; left:0; right:0; top:27px; font:700 14px var(--mono); color:var(--txt); }
.rg i{ display:block; margin-top:3px; font:600 9px var(--mono); font-style:normal; letter-spacing:.14em; color:var(--mut); }

/* жива телеметрія */
#tm{ left:24px; bottom:20px; width:268px; }
.sr{ display:grid; grid-template-columns:70px 44px 1fr; align-items:center; gap:8px; padding:4px 0; font:600 9px var(--mono); letter-spacing:.1em; color:var(--mut); }
.sr b{ font:700 12px var(--mono); color:var(--txt); letter-spacing:0; }
.sp{ width:100%; height:24px; overflow:visible; } .sp polyline{ fill:none; stroke:var(--sc,#38d8ff); stroke-width:1.6; vector-effect:non-scaling-stroke; filter:drop-shadow(0 0 3px var(--sc,#38d8ff)); }
.eq{ display:flex; align-items:flex-end; gap:2px; height:34px; margin-top:8px; }
.eq i{ flex:1; background:rgba(56,216,255,.2); transition:height .6s ease; } .eq i.on{ background:var(--cy); box-shadow:0 0 6px var(--cy); }
.eqc{ display:flex; justify-content:space-between; margin-top:3px; font:500 9px var(--mono); color:var(--mut); letter-spacing:.08em; }

/* маркери на мапі */
.mk{ position:absolute; top:0; left:0; width:48px; height:48px; display:flex; align-items:center; justify-content:center; will-change:transform; cursor:pointer; line-height:1; font-size:26px; }
.mk::before{ content:""; position:absolute; left:50%; top:50%; width:52px; height:52px; margin:-26px 0 0 -26px; border:1px dashed rgba(255,176,32,.85); border-radius:50%; animation:spin 6s linear infinite; pointer-events:none; }
.mk::after{ content:""; position:absolute; left:50%; top:50%; width:40px; height:40px; margin:-20px 0 0 -20px; border:2px solid rgba(255,61,87,.85); border-radius:50%; animation:ping 1.8s ease-out infinite; pointer-events:none; }
.mk svg{ filter:drop-shadow(0 0 6px rgba(255,176,32,.7)) drop-shadow(0 2px 3px #000); }
.mk .tg{ position:absolute; left:54px; top:-4px; padding:2px 7px; background:rgba(4,10,20,.92); border:1px solid rgba(56,216,255,.45); border-left:2px solid var(--cy); color:var(--cy); font:700 10px var(--mono); white-space:nowrap; }
.mk .age{ position:absolute; left:54px; top:16px; font:700 11px var(--mono); color:var(--am); text-shadow:0 0 3px #000,0 0 3px #000; white-space:nowrap; }
.mk .cnt{ position:absolute; top:100%; left:50%; transform:translateX(-50%); margin-top:2px; padding:0 7px; background:rgba(0,0,0,.82); color:#fff; font:800 12px var(--mono); border:1px solid var(--am); }
.td{ width:9px; height:9px; border-radius:50%; background:var(--am); border:1px solid #000; box-shadow:0 0 6px var(--am); }
.td.alt{ background:#9aa3b2; box-shadow:none; opacity:.8; }
.td span{ position:absolute; left:12px; top:-4px; font:700 11px var(--mono); color:var(--am); text-shadow:0 0 3px #000,0 0 3px #000; white-space:nowrap; }
.td.alt span{ color:#cfd5df; }
.zl{ padding:3px 10px; background:rgba(255,61,87,.92); color:#fff; font:700 12px var(--mono); white-space:nowrap; box-shadow:0 0 14px rgba(255,61,87,.7); }
.bsw{ pointer-events:none; border-radius:50%; overflow:hidden; border:1px solid rgba(56,216,255,.22); width:200px; height:200px; }
.bsw .s{ position:absolute; inset:0; background:conic-gradient(from -70deg,transparent,rgba(56,216,255,.3) 70deg,transparent 70deg); animation:spin 5s linear infinite; }
.bpin{ pointer-events:none; width:14px; height:14px; border-radius:50%; background:var(--ye); border:3px solid #0057b8; box-shadow:0 0 14px var(--ye); }
.bpin::after{ content:""; position:absolute; left:50%; top:50%; width:14px; height:14px; margin:-7px; border-radius:50%; border:2px solid var(--ye); animation:ping 2.4s ease-out infinite; }
.bpin span{ position:absolute; left:20px; top:-3px; padding:1px 6px; background:rgba(4,10,20,.9); border-left:2px solid var(--ye); color:var(--ye); font:700 10px var(--mono); white-space:nowrap; }
.maplibregl-popup-content{ background:rgba(7,17,31,.96)!important; color:var(--txt)!important; border:1px solid var(--line2); border-radius:0!important; padding:12px 14px; max-width:280px; font-size:12.5px; box-shadow:0 0 24px rgba(56,216,255,.2); }
.maplibregl-popup-tip{ display:none; }
.maplibregl-ctrl-attrib{ background:rgba(4,10,20,.7)!important; color:var(--mut)!important; } .maplibregl-ctrl-attrib a{ color:var(--mut)!important; }
.esri-mode .maplibregl-ctrl-logo,.esri-mode [class*="maptiler-ctrl-logo"],.esri-mode .maptiler-logo,
.esri-mode a[href*="maptiler.com"]:has(img),.esri-mode a[href*="maptiler.com"]:has(svg){ display:none!important; }

/* ---------- підвал ---------- */
#bot{ display:flex; justify-content:space-between; gap:16px; padding:6px 18px; border-top:1px solid var(--line); background:rgba(4,10,20,.92); font:500 10px var(--mono); letter-spacing:.12em; color:var(--mut); }
#bot b{ color:var(--txt); font-weight:700; }

@keyframes spin{ to{ transform:rotate(360deg); } }
@keyframes blink{ 50%{ opacity:.35; } }
@keyframes ping{ 0%{ transform:scale(.6); opacity:.9; } 100%{ transform:scale(1.7); opacity:0; } }
@keyframes glow{ 50%{ filter:brightness(1.35); } }
@keyframes tick{ from{ transform:translateX(0); } to{ transform:translateX(-50%); } }

/* ---------- адаптив ---------- */
@container mw (max-width:900px){ .status{ top:64px; max-width:calc(100% - 48px); } }
@container mw (max-width:760px){ #tm,#mx{ display:none; } }
@media (max-width:1280px){ #left{ width:260px; } #feed{ width:340px; } .secure{ display:none; } }
@media (max-width:1000px){ .hch div:nth-child(n+4){ display:none; } .brand small{ display:none; } }
@media (max-width:820px){
  #main{ flex-direction:column; } #left{ display:none; }
  #feed{ width:100%; height:44%; border-left:0; border-top:1px solid var(--line); }
  #trk{ max-height:96px; }
  .search{ width:150px; left:16px; } .gear{ right:16px; } .ctrl{ right:16px; bottom:16px; } .nav{ display:none; } #fold{ display:none; }
  .brand{ flex:1; } .brand > div:not(.logo){ min-width:0; } .brand h1{ font-size:12px; letter-spacing:.08em; } .hch div{ display:none; } .hch div:nth-child(2){ display:block; border-left:0; }
  #bot span:nth-child(n+3){ display:none; }
}
@media (prefers-reduced-motion:reduce){ *{ animation-duration:.001s!important; animation-iteration-count:1!important; transition:none!important; } .tt{ animation:none!important; } }
</style>
</head>
<body>
<div id="app">

  <header id="top">
    <div class="brand">
      <svg class="logo" viewBox="0 0 40 40" fill="none" aria-hidden="true"><path d="M20 3l14 8v18l-14 8-14-8V11z" stroke="#38d8ff" stroke-width="1.6"/><circle cx="20" cy="20" r="7" stroke="#38d8ff" stroke-width="1.4"/><path d="M20 8v7M20 25v7M8 20h7M25 20h7" stroke="#38d8ff" stroke-width="1.4"/><circle cx="20" cy="20" r="2.2" fill="#ffd500"/></svg>
      <div><h1>ДСК · ПОВІТРЯНА ОБСТАНОВКА</h1><small>МИКОЛАЇВЩИНА / ХЕРСОНЩИНА</small></div>
      <span class="secure"><i></i>ЗАХИЩЕНИЙ КАНАЛ</span>
    </div>
    <div class="hch">
      <div>ЗАТРИМКА<b id="lat">—</b></div>
      <div>TELEGRAM<b id="kL" class="ok">● ЗВ’ЯЗОК</b></div>
      <div>ОНОВЛЕННЯ<b id="kU">5 с</b></div>
      <div>КИЇВ<b id="kT">--:--:--</b></div>
      <div>UTC<b id="kZ">--:--:--</b></div>
    </div>
    <div id="sync"></div>
  </header>

  <div id="ticker"><span class="tl">СТРІЧКА ЗВЕДЕНЬ</span><div class="tw"><div class="tt" id="tk"><span class="ti ok">Завантаження даних…</span></div></div></div>

  <div id="main">

    <aside id="left">
      <div class="pn" id="hudR">
        <div class="pt">РАДАР <em>100 КМ</em></div>
        <div id="radar">
          <div class="rr r1"></div><div class="rr r2"></div><div class="rr r3"></div><div class="rr r4"></div>
          <div class="rx"></div><div class="ry"></div><div class="rtk"></div>
          <div class="rc n">N</div><div class="rc e">E</div><div class="rc s">S</div><div class="rc w">W</div>
          <div class="rl rl1">25</div><div class="rl rl2">50</div><div class="rl rl4">100</div>
          <div class="sweep"></div><div class="rdot"></div><div id="blips"></div>
        </div>
        <div class="kv"><span>ЦІЛЕЙ</span><b id="kN">0</b></div>
        <div class="kv"><span>НАЙБЛИЖЧА</span><b id="kD">—</b></div>
        <div class="kv"><span>ПРОГНОЗ</span><b id="kV">—</b></div>
        <div class="kv"><span>ETA СНІГУРІВКА</span><b id="kE">—</b></div>
      </div>

      <div class="pn">
        <div class="pt">РІВЕНЬ ЗАГРОЗИ</div>
        <div class="thr"><b id="thrL">—</b><small>ШКАЛА 1–5</small></div>
        <div class="bars" id="thrBars"><i></i><i></i><i></i><i></i><i></i></div>
      </div>

      <div class="pn" id="side">
        <div class="pt">ЗВЕДЕННЯ <em class="stamp" id="stamp">станом на --:--:--</em></div>
        <div class="cnts" id="cnts"></div>
        <div class="nc" id="nc"></div>
        <div class="lh">ПУСКИ ТА ІНФОРМАЦІЯ</div>
        <div class="ll" id="ll"></div>
      </div>
    </aside>

    <section id="mapwrap">
      <div id="map"></div>
      <div class="gridov"></div><div class="scan"></div>
      <i class="cb a"></i><i class="cb b"></i><i class="cb c"></i><i class="cb d"></i>

      <div class="search"><input id="q" placeholder="Пошук по подіях" autocomplete="off"></div>
      <div class="status" id="status"><span class="dot"></span><span id="stxt">Наразі без загроз</span></div>
      <button class="gear" id="gear" title="Налаштування">⚙</button>
      <div id="set"></div>

      <div class="hudp" id="mx">
        <div class="pt">МАТРИЦЯ АНАЛІЗУ</div>
        <div class="rgs">
          <div class="rg" id="g1"><svg viewBox="0 0 64 64"><circle class="bgc" cx="32" cy="32" r="26"/><circle class="fgc" cx="32" cy="32" r="26"/></svg><b>0%</b><i>ЗАГРОЗА</i></div>
          <div class="rg" id="g2"><svg viewBox="0 0 64 64"><circle class="bgc" cx="32" cy="32" r="26"/><circle class="fgc" cx="32" cy="32" r="26"/></svg><b>0%</b><i>БЛИЗЬКІСТЬ</i></div>
          <div class="rg" id="g3"><svg viewBox="0 0 64 64"><circle class="bgc" cx="32" cy="32" r="26"/><circle class="fgc" cx="32" cy="32" r="26"/></svg><b>0%</b><i>СИГНАЛ</i></div>
        </div>
        <div class="kv"><span>ПОДІЙ У БУФЕРІ</span><b id="mxp">0</b></div>
        <div class="kv"><span>ЗАТРИМКА</span><b id="mxl">—</b></div>
      </div>

      <div class="hudp" id="tm">
        <div class="pt">ЖИВА ТЕЛЕМЕТРІЯ</div>
        <div class="sr"><span>ЦІЛІ</span><b id="tv1">0</b><svg class="sp" viewBox="0 0 120 26" preserveAspectRatio="none" style="--sc:#38d8ff"><polyline id="sp1" points=""/></svg></div>
        <div class="sr"><span>БЛИЗЬКІСТЬ</span><b id="tv2">—</b><svg class="sp" viewBox="0 0 120 26" preserveAspectRatio="none" style="--sc:#2ee6a0"><polyline id="sp2" points=""/></svg></div>
        <div class="sr"><span>ПОВІД./5 ХВ</span><b id="tv3">0</b><svg class="sp" viewBox="0 0 120 26" preserveAspectRatio="none" style="--sc:#ffb020"><polyline id="sp3" points=""/></svg></div>
        <div class="eq" id="eq"></div>
        <div class="eqc"><span>−30 ХВ</span><span>ПОДІЇ ЗА ХВИЛИНУ</span><span>ЗАРАЗ</span></div>
      </div>

      <div class="ctrl">
        <button id="zi" title="Збільшити">+</button>
        <button id="zo" title="Зменшити">−</button>
        <button id="fit" title="Весь регіон">⤢</button>
        <button id="fol" title="Слідкувати за найближчою ціллю">◎</button>
        <button id="snd" title="Звуковий сигнал">🔔</button>
      </div>
      <div class="nav"><button class="on" id="nmap">МАПА</button><button id="nfeed">СТРІЧКА</button></div>
      <button id="fold" title="Згорнути стрічку">›</button>
    </section>

    <aside id="feed">
      <div class="pn" id="hudB">
        <div class="pt">ТРЕКИ ЦІЛЕЙ</div>
        <div id="trk"></div>
      </div>
      <div class="pn fpn">
        <div class="pt">СТРІЧКА <em id="cnt">0 подій</em></div>
        <div class="chips" id="chips"></div>
        <div id="list"></div>
      </div>
    </aside>

  </div>

  <footer id="bot">
    <span id="cur">КУРСОР —</span>
    <span>СЕАНС <b id="up">00:00:00</b></span>
    <span>АКТИВНИХ ТРЕКІВ <b id="ft">0</b></span>
    <span>СЛАВА УКРАЇНІ</span>
  </footer>
</div>

<script src="https://cdn.maptiler.com/maptiler-sdk-js/v2.5.0/maptiler-sdk.umd.min.js"></script>
<script>
// Безкоштовний ключ: https://cloud.maptiler.com/account/keys/
maptilersdk.config.apiKey = '5LNM9yNCj9hyVFYRHbNy';

const SHAHED_SVG = '<svg viewBox="0 0 32 32" width="36" height="36" style="display:block;vertical-align:middle;filter:drop-shadow(0 0 3px #000)"><g stroke="#000" stroke-width="1" stroke-linejoin="round"><polygon points="16,1 20,12 31,27 31,30 19,25 17,30 15,30 13,25 1,30 1,27 12,12" fill="#ff4a3d"/><polygon points="31,22 31,30 28,27" fill="#ff4a3d"/><polygon points="1,22 1,30 4,27" fill="#ff4a3d"/></g><line x1="16" y1="3" x2="16" y2="26" stroke="#fff" stroke-width="1.2" opacity=".7"/></svg>';
const SHAHED_SMALL = '<svg viewBox="0 0 32 32" width="16" height="16" style="display:block;vertical-align:middle;filter:drop-shadow(0 0 3px #000)"><g stroke="#000" stroke-width="1" stroke-linejoin="round"><polygon points="16,1 20,12 31,27 31,30 19,25 17,30 15,30 13,25 1,30 1,27 12,12" fill="#ff4a3d"/><polygon points="31,22 31,30 28,27" fill="#ff4a3d"/><polygon points="1,22 1,30 4,27" fill="#ff4a3d"/></g><line x1="16" y1="3" x2="16" y2="26" stroke="#fff" stroke-width="1.2" opacity=".7"/></svg>';
const SHAHED_URL = 'https://static.wikia.nocookie.net/dronepoint/images/4/44/%D0%A7%D0%B5%D1%80%D0%BD%D1%8B%D0%B9%D0%A8%D0%B0%D1%85%D0%B5%D0%B4.png/revision/latest?cb=20250812142953&path-prefix=ru';
const _OLD_IMG = `<img src="${SHAHED_URL}" referrerpolicy="no-referrer" width="48" height="48" style="display:block;object-fit:contain;filter:drop-shadow(0 0 2px #fff) drop-shadow(0 0 4px #fff)" onerror="this.outerHTML=SHAHED_SVG">`;
const OBLAST_GEO = {"mask":{"type":"Feature","properties":{},"geometry":{"type":"Polygon","coordinates":[[[20,40],[42,40],[42,53],[20,53],[20,40]],[[31.5667,46.5504],[31.5815,46.5452],[31.7563,46.5543],[31.7902,46.5472],[31.8479,46.523],[31.8517,46.5219],[31.8517,46.5219],[31.8166,46.4832],[31.8165,46.4831],[31.8163,46.483],[31.7717,46.4958],[31.7485,46.4999],[31.7264,46.5009],[31.7107,46.4954],[31.696,46.4841],[31.6903,46.4786],[31.6865,46.4709],[31.6851,46.4614],[31.6865,46.4299],[31.6636,46.4721],[31.6558,46.4783],[31.6414,46.4821],[31.5244,46.5642],[31.5083,46.5876],[31.5403,46.57],[31.5667,46.5504]],[[31.2294,48.1572],[31.23,48.1544],[31.2292,48.1386],[31.2295,48.1349],[31.2311,48.1316],[31.2333,48.129],[31.2356,48.1269],[31.2376,48.1255],[31.2409,48.1239],[31.2503,48.1209],[31.3439,48.1118],[31.3513,48.1125],[31.3685,48.1204],[31.3843,48.1249],[31.3889,48.1238],[31.3919,48.1213],[31.3934,48.118],[31.3962,48.1146],[31.4004,48.1115],[31.4083,48.1083],[31.4145,48.1077],[31.4193,48.1088],[31.423,48.1109],[31.4313,48.1134],[31.4442,48.1159],[31.4994,48.119],[31.5037,48.1181],[31.5073,48.1162],[31.5099,48.1136],[31.5115,48.1104],[31.5126,48.103],[31.5098,48.0821],[31.5084,48.0779],[31.5065,48.0742],[31.5016,48.0689],[31.5,48.0667],[31.4997,48.0639],[31.5008,48.0602],[31.5061,48.0564],[31.5118,48.055],[31.5175,48.0549],[31.5222,48.056],[31.5254,48.0584],[31.527,48.0621],[31.5278,48.066],[31.5284,48.0782],[31.5302,48.0826],[31.5337,48.0868],[31.5421,48.0908],[31.5473,48.0902],[31.5514,48.0879],[31.5551,48.084],[31.5599,48.0828],[31.565,48.0827],[31.5805,48.0847],[31.5849,48.0862],[31.5881,48.0882],[31.5892,48.0915],[31.5884,48.1024],[31.5892,48.1062],[31.5913,48.1096],[31.5945,48.1119],[31.5998,48.1142],[31.6165,48.1187],[31.6227,48.1183],[31.6272,48.1166],[31.6403,48.1063],[31.6461,48.104],[31.656,48.1013],[31.6674,48.1027],[31.6758,48.1016],[31.6828,48.0996],[31.6919,48.0951],[31.6986,48.0938],[31.7049,48.0933],[31.7441,48.0982],[31.7525,48.0975],[31.758,48.0954],[31.7603,48.0924],[31.7668,48.0759],[31.7706,48.0699],[31.7722,48.0666],[31.773,48.0632],[31.7733,48.0593],[31.7725,48.055],[31.7713,48.0509],[31.7692,48.047],[31.7665,48.0441],[31.7628,48.0419],[31.7509,48.0364],[31.7112,48.0242],[31.7081,48.0224],[31.7081,48.0197],[31.7095,48.0168],[31.7227,48.0004],[31.7235,47.9998],[31.7554,47.9635],[31.7682,47.9526],[31.7798,47.9449],[31.7851,47.9442],[31.8102,47.9478],[31.8167,47.947],[31.8212,47.9452],[31.8265,47.94],[31.8305,47.934],[31.8315,47.9305],[31.8319,47.9267],[31.833,47.9233],[31.8347,47.9202],[31.8369,47.9174],[31.8397,47.9147],[31.8612,47.8973],[31.8634,47.8944],[31.8653,47.8913],[31.8662,47.8878],[31.8665,47.8842],[31.866,47.8804],[31.8642,47.8769],[31.8618,47.8735],[31.8445,47.8564],[31.842,47.8531],[31.84,47.8497],[31.8391,47.8459],[31.8398,47.8425],[31.8415,47.8394],[31.8495,47.8311],[31.8516,47.8283],[31.8527,47.8248],[31.8529,47.821],[31.8524,47.8169],[31.8515,47.8125],[31.8513,47.8077],[31.8524,47.8031],[31.8569,47.7977],[31.8623,47.7958],[31.8681,47.7951],[31.9553,47.7958],[31.9601,47.7966],[31.9638,47.7984],[31.9655,47.8018],[31.9668,47.8055],[31.9683,47.8094],[31.975,47.8119],[31.9859,47.8129],[32.0218,47.8098],[32.0299,47.8076],[32.0406,47.8005],[32.0639,47.7921],[32.0682,47.7898],[32.0717,47.7874],[32.0744,47.7848],[32.0831,47.7732],[32.0869,47.7672],[32.0916,47.7629],[32.0999,47.7584],[32.1193,47.7512],[32.13,47.7487],[32.1387,47.7475],[32.1494,47.7487],[32.1584,47.7512],[32.1623,47.7531],[32.1691,47.7577],[32.1804,47.7691],[32.1933,47.7866],[32.2151,47.8107],[32.2181,47.8134],[32.2216,47.8158],[32.2256,47.8177],[32.2344,47.8204],[32.2706,47.824],[32.2875,47.8224],[32.2987,47.8199],[32.3254,47.8085],[32.3429,47.7962],[32.348,47.7955],[32.3525,47.7962],[32.3644,47.7997],[32.3745,47.8018],[32.3809,47.8012],[32.3867,47.8001],[32.3913,47.7982],[32.4568,47.7822],[32.467,47.7811],[32.64,47.7996],[32.6445,47.8006],[32.6472,47.8032],[32.6483,47.8065],[32.6495,47.8222],[32.6494,47.826],[32.6503,47.8338],[32.652,47.8373],[32.6555,47.8393],[32.6762,47.8419],[32.6802,47.8433],[32.6823,47.8459],[32.6819,47.8489],[32.679,47.8513],[32.6754,47.8536],[32.6723,47.856],[32.6706,47.8592],[32.6706,47.8631],[32.672,47.8715],[32.6717,47.8753],[32.6705,47.8787],[32.6635,47.8872],[32.6616,47.8902],[32.6606,47.8936],[32.6609,47.897],[32.6627,47.9002],[32.6655,47.9029],[32.6694,47.9048],[32.6793,47.9065],[32.7063,47.9086],[32.7108,47.9097],[32.7144,47.9118],[32.7158,47.9152],[32.7162,47.9191],[32.7161,47.9267],[32.7147,47.9297],[32.7109,47.9313],[32.6939,47.9333],[32.6891,47.9348],[32.6857,47.9371],[32.6833,47.9399],[32.6819,47.9432],[32.6813,47.9468],[32.6816,47.9507],[32.6827,47.9548],[32.6846,47.9588],[32.6869,47.9622],[32.6897,47.9653],[32.6927,47.9679],[32.696,47.9703],[32.7039,47.9742],[32.7167,47.9788],[32.758,47.984],[32.7776,47.9893],[32.7831,47.9888],[32.787,47.9871],[32.7898,47.9844],[32.7969,47.9759],[32.801,47.9728],[32.8067,47.9696],[32.8179,47.9661],[32.8246,47.9656],[32.8293,47.9667],[32.8322,47.9695],[32.8344,47.973],[32.8382,47.9808],[32.8405,47.9841],[32.8444,47.9862],[32.8756,47.9907],[32.8793,47.9919],[32.8828,47.994],[32.8847,47.9966],[32.8856,47.9989],[32.8857,47.9999],[32.8856,48.0006],[32.8819,48.0106],[32.8806,48.0178],[32.881,48.0217],[32.8819,48.0255],[32.884,48.0289],[32.8882,48.0321],[32.8941,48.035],[32.9068,48.0375],[32.918,48.0372],[32.9428,48.034],[32.9493,48.0346],[32.9702,48.0443],[32.9757,48.0445],[32.9792,48.0427],[32.9811,48.0398],[32.9827,48.0365],[32.9842,48.0294],[32.9857,48.0262],[32.9878,48.0233],[32.9924,48.0177],[33.0111,48.003],[33.0132,48.0007],[33.0145,47.9992],[33.0157,47.9965],[33.0161,47.9931],[33.0148,47.9809],[33.0157,47.9774],[33.0193,47.9744],[33.0352,47.9665],[33.0461,47.9602],[33.0453,47.9539],[33.0393,47.9443],[33.0314,47.9257],[33.0317,47.9197],[33.0345,47.916],[33.0393,47.9145],[33.045,47.9141],[33.0506,47.9142],[33.0558,47.9148],[33.0623,47.9136],[33.0691,47.9109],[33.0797,47.9015],[33.0828,47.8959],[33.0823,47.8917],[33.0793,47.8889],[33.0761,47.8865],[33.0732,47.8828],[33.071,47.8774],[33.0696,47.8545],[33.0682,47.8502],[33.0662,47.8466],[33.0638,47.8431],[33.0621,47.8377],[33.0607,47.8309],[33.0603,47.7756],[33.0612,47.7687],[33.0641,47.7643],[33.0677,47.7621],[33.0719,47.7601],[33.0769,47.7559],[33.0821,47.7501],[33.0877,47.7372],[33.0869,47.7317],[33.0834,47.7288],[33.0398,47.7261],[33.0021,47.7189],[32.996,47.717],[32.9878,47.7133],[32.9837,47.71],[32.9837,47.7069],[32.9848,47.7036],[32.9907,47.6946],[33.0067,47.6747],[33.0143,47.6626],[33.0165,47.6582],[33.0185,47.6525],[33.0207,47.6426],[33.0204,47.6364],[33.0184,47.6319],[33.0126,47.6262],[33.0004,47.6177],[32.9979,47.6151],[32.9949,47.611],[32.9916,47.6032],[32.9921,47.5987],[32.9942,47.5954],[32.9977,47.5936],[33.0052,47.5917],[33.0893,47.5829],[33.0874,47.5742],[33.0868,47.5624],[33.0874,47.5549],[33.088,47.5514],[33.0893,47.548],[33.0916,47.5452],[33.0948,47.5427],[33.1097,47.5342],[33.1157,47.5297],[33.1177,47.5269],[33.1186,47.5237],[33.1182,47.52],[33.1165,47.5166],[33.1122,47.5099],[33.111,47.5061],[33.1112,47.5031],[33.1116,47.5011],[33.1118,47.5003],[33.1129,47.4982],[33.118,47.4899],[33.1202,47.4873],[33.1231,47.4828],[33.1242,47.4804],[33.125,47.4773],[33.1253,47.4738],[33.125,47.4697],[33.1231,47.4613],[33.1205,47.4529],[33.12,47.4489],[33.1203,47.4452],[33.1214,47.4417],[33.1231,47.4386],[33.1253,47.4358],[33.1288,47.4296],[33.1299,47.4262],[33.1301,47.4226],[33.1282,47.419],[33.1241,47.4164],[33.1151,47.4145],[33.0959,47.4134],[33.0902,47.414],[33.0851,47.4153],[33.0818,47.4175],[33.08,47.4207],[33.0745,47.4336],[33.0645,47.4489],[33.0618,47.4513],[33.0589,47.4522],[33.0553,47.4506],[33.0528,47.445],[33.0505,47.4361],[33.0472,47.4313],[33.0314,47.417],[33.0278,47.4121],[33.0261,47.4087],[33.0267,47.4059],[33.0281,47.4029],[33.0298,47.3998],[33.0322,47.3969],[33.0349,47.3943],[33.0387,47.392],[33.0427,47.3901],[33.0477,47.3886],[33.0536,47.3876],[33.0874,47.3874],[33.0922,47.3866],[33.0963,47.3849],[33.0993,47.3824],[33.1206,47.3494],[33.122,47.3461],[33.1239,47.3393],[33.1247,47.3337],[33.1245,47.3309],[33.1239,47.3273],[33.1211,47.3193],[33.1112,47.3004],[33.1062,47.2883],[33.1047,47.2799],[33.1047,47.276],[33.1051,47.2724],[33.1062,47.2689],[33.1078,47.2657],[33.1135,47.2568],[33.1349,47.231],[33.1366,47.2269],[33.1361,47.2243],[33.1306,47.2166],[33.1285,47.2122],[33.1273,47.2081],[33.125,47.2046],[33.1206,47.2024],[33.1127,47.2025],[33.1071,47.2038],[33.0945,47.209],[33.0896,47.2099],[33.0838,47.2089],[33.0779,47.2062],[33.0486,47.1826],[33.0432,47.1801],[33.0359,47.1779],[33.0213,47.1762],[32.9983,47.1766],[32.9954,47.1775],[32.9847,47.187],[32.9808,47.1879],[32.9761,47.1868],[32.9712,47.1812],[32.962,47.1644],[32.9363,47.1269],[32.9184,47.1104],[32.9164,47.107],[32.915,47.1035],[32.9153,47.1001],[32.916,47.097],[32.9173,47.0941],[32.9187,47.0891],[32.9198,47.0801],[32.9218,47.0773],[32.9252,47.0753],[32.9302,47.0748],[32.9456,47.076],[32.9509,47.0759],[32.956,47.075],[33.0135,47.0511],[33.0594,47.0215],[33.0614,47.0186],[33.0617,47.0153],[33.0601,47.0119],[33.058,47.0086],[33.0494,46.9998],[33.0316,46.9857],[33.0287,46.9826],[33.0275,46.9806],[33.0263,46.9776],[33.0263,46.9743],[33.0261,46.9716],[33.025,46.9699],[32.9983,46.9819],[32.9919,46.9858],[32.9859,46.9908],[32.9807,46.9961],[32.9763,46.9995],[32.9749,47.0002],[32.9713,46.9995],[32.9655,46.9974],[32.9549,46.9906],[32.9512,46.9857],[32.9495,46.9811],[32.95,46.9697],[32.9512,46.9625],[32.9524,46.9591],[32.9543,46.956],[32.9571,46.9536],[32.9608,46.9517],[32.9659,46.951],[33.0013,46.951],[33.0055,46.9502],[33.0091,46.9485],[33.012,46.9461],[33.0143,46.9433],[33.0151,46.94],[33.0101,46.9362],[32.9996,46.9325],[32.9589,46.925],[32.9461,46.9196],[32.9243,46.9027],[32.9139,46.9],[32.8165,46.8888],[32.812,46.887],[32.807,46.8822],[32.8065,46.8787],[32.8078,46.8753],[32.811,46.8729],[32.8148,46.871],[32.8188,46.8696],[32.8264,46.868],[32.8499,46.8666],[32.9038,46.8701],[32.9104,46.8685],[32.9195,46.8651],[32.9248,46.8646],[32.9348,46.8651],[32.9389,46.8644],[32.9407,46.8619],[32.9315,46.8569],[32.9141,46.8507],[32.8361,46.8318],[32.8323,46.8297],[32.8283,46.8279],[32.8221,46.8269],[32.7729,46.8284],[32.7195,46.8235],[32.7086,46.8237],[32.7057,46.8242],[32.7019,46.8257],[32.6985,46.8278],[32.6954,46.8304],[32.6927,46.833],[32.6858,46.8416],[32.683,46.8442],[32.6795,46.8465],[32.6751,46.8484],[32.6524,46.8535],[32.6476,46.8552],[32.6439,46.8573],[32.6407,46.8596],[32.6321,46.8608],[32.5929,46.8598],[32.5826,46.8616],[32.5752,46.8636],[32.5713,46.8658],[32.5628,46.8665],[32.558,46.868],[32.5546,46.8703],[32.5519,46.8728],[32.5474,46.8742],[32.5426,46.8742],[32.5384,46.8727],[32.5367,46.8683],[32.5367,46.8535],[32.5362,46.8487],[32.535,46.8442],[32.5331,46.8406],[32.5306,46.8378],[32.5279,46.8358],[32.5226,46.8331],[32.5148,46.8317],[32.4797,46.8298],[32.4697,46.8313],[32.4632,46.8336],[32.4615,46.8367],[32.4572,46.8426],[32.454,46.845],[32.4495,46.8465],[32.4442,46.8471],[32.4228,46.8458],[32.3893,46.8395],[32.3818,46.8365],[32.3741,46.8306],[32.3702,46.8259],[32.3587,46.8014],[32.3564,46.7981],[32.3511,46.7957],[32.3432,46.7946],[32.3174,46.7962],[32.2592,46.8106],[32.2482,46.8109],[32.2349,46.8093],[32.2287,46.8076],[32.2227,46.805],[32.2146,46.7993],[32.2106,46.7948],[32.2078,46.7903],[32.1979,46.7716],[32.1882,46.7586],[32.1854,46.7558],[32.1787,46.7509],[32.1716,46.7467],[32.1546,46.7417],[32.123,46.7353],[32.1122,46.7352],[32.0995,46.7382],[32.083,46.7452],[32.0777,46.7463],[32.072,46.7468],[32.0651,46.7458],[32.0574,46.7439],[32.0398,46.7355],[32.0321,46.7297],[32.0167,46.7262],[31.9664,46.727],[31.965,46.7224],[31.9649,46.7221],[31.9614,46.7276],[31.9502,46.7418],[31.9403,46.7589],[31.9362,46.8004],[31.9548,46.8314],[31.9817,46.8603],[32.0024,46.8954],[32.0075,46.9152],[32.0067,46.9305],[31.9959,46.9404],[31.946,46.9467],[31.9359,46.9548],[31.9392,46.968],[31.9689,46.9987],[31.9769,47.0093],[31.9709,47.0163],[31.9437,47.0189],[31.9001,47.0136],[31.8811,47.015],[31.8652,47.0263],[31.8932,47.0684],[31.8968,47.0927],[31.8823,47.1186],[31.8682,47.1273],[31.8557,47.1296],[31.8456,47.134],[31.8379,47.1492],[31.8347,47.1682],[31.8345,47.1789],[31.8306,47.1867],[31.8167,47.1971],[31.7577,47.2162],[31.7485,47.2285],[31.7533,47.2485],[31.7521,47.2558],[31.7417,47.2591],[31.7378,47.2553],[31.7238,47.2375],[31.7206,47.2319],[31.7268,47.2205],[31.7424,47.2092],[31.7617,47.2005],[31.8062,47.1927],[31.8163,47.1808],[31.8156,47.1226],[31.82,47.1171],[31.8447,47.113],[31.8516,47.1083],[31.8566,47.1036],[31.8618,47.1015],[31.8743,47.0938],[31.8665,47.077],[31.8523,47.0605],[31.8447,47.0537],[31.8374,47.0084],[31.869,46.9988],[31.9141,47.0031],[31.9471,46.9991],[31.9177,46.9763],[31.9043,46.9605],[31.8994,46.9438],[31.9077,46.9265],[31.9256,46.9229],[31.9476,46.9282],[31.9683,46.937],[31.9728,46.9153],[31.9634,46.8857],[31.9451,46.8595],[31.9232,46.8483],[31.8986,46.8429],[31.8774,46.8282],[31.8647,46.8066],[31.8652,46.78],[31.9028,46.7452],[31.9067,46.7382],[31.8994,46.694],[31.9023,46.677],[31.9075,46.6692],[31.9085,46.6627],[31.8994,46.6496],[31.8921,46.6436],[31.8701,46.6331],[31.8584,46.6291],[31.8147,46.623],[31.7715,46.6275],[31.6741,46.6532],[31.6144,46.6496],[31.5972,46.6432],[31.5887,46.6296],[31.5789,46.6173],[31.5568,46.6149],[31.5485,46.618],[31.5345,46.6272],[31.5254,46.6291],[31.5042,46.628],[31.493,46.6287],[31.485,46.6323],[31.481,46.6464],[31.4909,46.6634],[31.5461,46.7276],[31.5602,46.7491],[31.5598,46.7589],[31.5721,46.7663],[31.6182,46.8134],[31.6061,46.8264],[31.5978,46.8204],[31.5913,46.806],[31.584,46.7936],[31.5767,46.7894],[31.5574,46.7836],[31.5493,46.78],[31.5435,46.7748],[31.5242,46.754],[31.5229,46.7503],[31.5195,46.7474],[31.5083,46.7452],[31.4956,46.7507],[31.4816,46.7589],[31.4668,46.7836],[31.4561,46.796],[31.4407,46.8005],[31.4519,46.7755],[31.4538,46.7691],[31.4558,46.7546],[31.4619,46.7487],[31.4707,46.7453],[31.5021,46.7277],[31.5059,46.7204],[31.4983,46.7076],[31.4797,46.6872],[31.4782,46.6838],[31.4626,46.6752],[31.4286,46.6376],[31.4162,46.6291],[31.3967,46.626],[31.3522,46.6093],[31.3376,46.6013],[31.3239,46.6061],[31.2957,46.6089],[31.283,46.6149],[31.2756,46.6074],[31.2567,46.6164],[31.188,46.6289],[31.1879,46.6291],[31.1724,46.6844],[31.1724,46.7032],[31.1751,46.7078],[31.178,46.715],[31.1777,46.7209],[31.1762,46.7272],[31.1718,46.7366],[31.1648,46.8165],[31.1622,46.8254],[31.1439,46.8358],[31.1302,46.8412],[31.1268,46.8434],[31.1236,46.8466],[31.1125,46.8644],[31.1053,46.8725],[31.0986,46.8774],[31.0564,46.8974],[31.05,46.9044],[31.0412,46.917],[31.033,46.9385],[31.0315,46.9478],[31.0337,46.9523],[31.0373,46.9531],[31.088,46.9556],[31.0927,46.957],[31.0963,46.959],[31.1063,46.9713],[31.1093,46.9739],[31.1138,46.9754],[31.1189,46.9757],[31.124,46.9753],[31.1284,46.9739],[31.1352,46.9699],[31.1395,46.9692],[31.1441,46.9698],[31.1535,46.9718],[31.2145,46.9745],[31.2196,46.9753],[31.224,46.9774],[31.2294,46.9864],[31.2322,46.9895],[31.2359,46.9915],[31.257,46.998],[31.2602,47.0001],[31.2618,47.0018],[31.2677,47.0141],[31.2731,47.0293],[31.2776,47.0358],[31.2829,47.0408],[31.2882,47.0439],[31.2945,47.0504],[31.2962,47.0564],[31.2967,47.0632],[31.2962,47.0735],[31.3068,47.0905],[31.306,47.0975],[31.3042,47.1018],[31.3001,47.1045],[31.2953,47.1055],[31.2786,47.1063],[31.2728,47.1074],[31.2691,47.1104],[31.266,47.1151],[31.2629,47.123],[31.2599,47.1277],[31.2571,47.1314],[31.2545,47.134],[31.244,47.1406],[31.2399,47.1442],[31.2357,47.1489],[31.2312,47.1582],[31.2278,47.1629],[31.2235,47.1658],[31.2134,47.1658],[31.2039,47.1636],[31.1912,47.1592],[31.1865,47.1581],[31.1819,47.1577],[31.1774,47.1585],[31.1738,47.1602],[31.1631,47.1666],[31.154,47.17],[31.1299,47.1743],[31.1246,47.176],[31.1203,47.1786],[31.1164,47.1823],[31.1152,47.1864],[31.1149,47.1906],[31.116,47.1989],[31.1181,47.2069],[31.1209,47.2097],[31.1246,47.2115],[31.1293,47.2128],[31.1392,47.2145],[31.1481,47.2173],[31.1518,47.2192],[31.1656,47.2292],[31.1686,47.2336],[31.172,47.2406],[31.1696,47.2494],[31.1676,47.255],[31.1599,47.2666],[31.158,47.2686],[31.1562,47.2701],[31.1537,47.2716],[31.1498,47.2723],[31.0702,47.2603],[31.0396,47.2509],[31.0343,47.2512],[31.029,47.2533],[31.018,47.2656],[31.0135,47.2684],[31.0106,47.2691],[30.9702,47.2701],[30.9153,47.2767],[30.9023,47.2911],[30.8855,47.3165],[30.8387,47.4127],[30.8338,47.4295],[30.8461,47.4513],[30.8526,47.4672],[30.8551,47.476],[30.8563,47.4866],[30.856,47.4939],[30.8568,47.4998],[30.8576,47.5004],[30.8652,47.5031],[30.8685,47.5054],[30.8703,47.5088],[30.8716,47.5125],[30.8722,47.5223],[30.8682,47.5434],[30.8634,47.5492],[30.849,47.561],[30.8382,47.5746],[30.8315,47.5805],[30.8249,47.5835],[30.7904,47.5844],[30.7857,47.5865],[30.7856,47.5893],[30.7876,47.5924],[30.7898,47.598],[30.7909,47.6061],[30.7881,47.6235],[30.7847,47.6305],[30.7798,47.6337],[30.7238,47.625],[30.7198,47.6231],[30.7172,47.62],[30.7155,47.616],[30.7105,47.599],[30.7057,47.5922],[30.7026,47.5897],[30.6991,47.5878],[30.6948,47.5879],[30.69,47.59],[30.6852,47.5934],[30.6794,47.601],[30.6754,47.6191],[30.6712,47.6233],[30.6658,47.6256],[30.6298,47.6259],[30.6234,47.6268],[30.6169,47.6287],[30.6042,47.6356],[30.5983,47.6373],[30.5929,47.6375],[30.5882,47.6363],[30.5784,47.629],[30.5632,47.6211],[30.5545,47.6183],[30.5497,47.6176],[30.5445,47.6184],[30.5398,47.6202],[30.5353,47.6237],[30.5313,47.6261],[30.5266,47.6276],[30.5216,47.6276],[30.4759,47.6221],[30.4713,47.6233],[30.4678,47.6255],[30.458,47.6327],[30.4538,47.6349],[30.4303,47.643],[30.4203,47.6483],[30.4166,47.6529],[30.4138,47.657],[30.4104,47.6663],[30.4035,47.6789],[30.402,47.6833],[30.4015,47.6869],[30.4023,47.691],[30.404,47.6946],[30.4111,47.7043],[30.4135,47.7082],[30.4146,47.713],[30.4138,47.7197],[30.4111,47.7236],[30.4079,47.7268],[30.3953,47.7335],[30.3818,47.7426],[30.3792,47.7473],[30.3784,47.7516],[30.3801,47.7553],[30.3831,47.7582],[30.3936,47.7651],[30.3964,47.7675],[30.3984,47.7702],[30.3994,47.7723],[30.3994,47.7767],[30.3945,47.7921],[30.3897,47.7965],[30.3843,47.7992],[30.3581,47.8063],[30.3474,47.8105],[30.3314,47.8211],[30.3274,47.8258],[30.325,47.8296],[30.3233,47.8343],[30.3221,47.8372],[30.2979,47.9449],[30.2955,47.9496],[30.2926,47.9532],[30.2732,47.9682],[30.263,47.9786],[30.2591,47.9815],[30.2555,47.9836],[30.2512,47.9856],[30.2265,47.9902],[30.22,47.993],[30.2172,47.996],[30.216,47.9987],[30.2153,48.008],[30.216,48.0118],[30.2169,48.0155],[30.2248,48.0241],[30.2257,48.0276],[30.226,48.031],[30.2256,48.0345],[30.2262,48.0476],[30.2257,48.0534],[30.2223,48.0568],[30.2098,48.0621],[30.209,48.065],[30.2105,48.0678],[30.2177,48.0722],[30.2217,48.0741],[30.256,48.0842],[30.2712,48.0829],[30.2752,48.0841],[30.2816,48.0892],[30.2853,48.0912],[30.2906,48.0918],[30.2963,48.0914],[30.3017,48.0901],[30.307,48.0894],[30.3119,48.0902],[30.3153,48.093],[30.3167,48.097],[30.3164,48.1025],[30.3119,48.1055],[30.2986,48.1103],[30.2954,48.1135],[30.2943,48.118],[30.2931,48.1357],[30.3223,48.1346],[30.3305,48.1363],[30.3349,48.1421],[30.3416,48.1599],[30.3475,48.1635],[30.5018,48.1635],[30.5103,48.1622],[30.5193,48.162],[30.5273,48.161],[30.5711,48.1504],[30.6099,48.145],[30.6199,48.145],[30.6262,48.1465],[30.6288,48.149],[30.6307,48.1518],[30.6346,48.16],[30.6368,48.1627],[30.6452,48.1666],[30.6584,48.1712],[30.7048,48.1816],[30.7161,48.1825],[30.7452,48.1789],[30.7757,48.1791],[30.789,48.1778],[30.7975,48.1757],[30.7991,48.1726],[30.8,48.1691],[30.8022,48.1652],[30.8065,48.1618],[30.817,48.1591],[30.8232,48.1595],[30.8272,48.1619],[30.8338,48.1746],[30.8365,48.1777],[30.841,48.1811],[30.8503,48.1853],[30.8571,48.1862],[30.8632,48.1857],[30.8678,48.184],[30.8716,48.1818],[30.8745,48.1792],[30.8764,48.1761],[30.8773,48.1725],[30.8778,48.1688],[30.8801,48.1647],[30.8851,48.161],[30.8982,48.1577],[30.9061,48.1571],[30.9127,48.1576],[30.9168,48.1592],[30.9204,48.1614],[30.9234,48.1644],[30.9291,48.1683],[30.9375,48.1725],[30.9688,48.1792],[30.9761,48.1816],[30.9792,48.1843],[30.9816,48.1877],[30.9836,48.1913],[30.9863,48.2],[30.9938,48.2055],[31.007,48.2112],[31.0418,48.2191],[31.0626,48.221],[31.1349,48.2167],[31.1509,48.2131],[31.1686,48.2117],[31.1774,48.2101],[31.1834,48.2079],[31.1855,48.205],[31.1865,48.2016],[31.189,48.175],[31.1898,48.1715],[31.1937,48.1682],[31.2004,48.1654],[31.2232,48.1609],[31.2281,48.1589],[31.2294,48.1572]],[[32.6393,46.06],[32.7832,46.0463],[32.8521,46.0563],[32.8817,46.0554],[32.9136,46.0388],[32.9548,46.0517],[32.9787,46.0533],[32.9893,46.0426],[32.9994,46.0353],[33.0451,46.0379],[33.0575,46.0252],[33.04,46.0121],[32.6194,46.06],[32.6267,46.0659],[32.6313,46.0662],[32.6393,46.06]],[[35.0386,46.0861],[35,46.0736],[34.9821,46.0778],[34.9854,46.0875],[35.0171,46.1128],[35.0519,46.1282],[35.0491,46.132],[35.0444,46.1419],[35.1489,46.1641],[35.2004,46.183],[35.2279,46.2217],[35.2518,46.2402],[35.2622,46.2573],[35.2648,46.2605],[35.2648,46.2605],[35.2676,46.2597],[35.2795,46.2551],[35.2635,46.2422],[35.2095,46.1699],[35.1847,46.1455],[35.1618,46.1282],[35.1211,46.1185],[35.0965,46.1042],[35.0623,46.0986],[35.0386,46.0861]],[[32.1531,46.156],[32.1663,46.1494],[32.1439,46.1526],[32.1018,46.1667],[31.7372,46.2208],[31.5803,46.2628],[31.549,46.2824],[31.522,46.3132],[31.514,46.3294],[31.5051,46.3549],[31.5044,46.3734],[31.522,46.3685],[31.5384,46.3258],[31.5544,46.2963],[31.578,46.2756],[31.6182,46.2592],[31.9403,46.2046],[32.0708,46.1824],[32.1531,46.156]],[[33.3335,47.4957],[33.3394,47.4951],[33.3458,47.4953],[33.3524,47.4979],[33.3551,47.4993],[33.356,47.5004],[33.3566,47.5036],[33.3576,47.5067],[33.3593,47.5099],[33.3621,47.5125],[33.3659,47.5143],[33.3706,47.5155],[33.4767,47.5299],[33.4853,47.5327],[33.489,47.535],[33.4918,47.5376],[33.4936,47.541],[33.4939,47.5447],[33.4936,47.5483],[33.4919,47.5554],[33.4915,47.5587],[33.4921,47.5619],[33.4943,47.5641],[33.4974,47.5654],[33.5033,47.5671],[33.5629,47.5753],[33.5691,47.5746],[33.5754,47.5728],[33.583,47.5676],[33.5869,47.5637],[33.5888,47.56],[33.5885,47.5569],[33.5865,47.5539],[33.5787,47.5446],[33.5767,47.541],[33.5753,47.5376],[33.5753,47.5343],[33.579,47.5276],[33.5829,47.5179],[33.5844,47.5147],[33.5881,47.5122],[33.5945,47.5108],[33.617,47.5123],[33.6243,47.5116],[33.6302,47.5076],[33.633,47.5044],[33.6349,47.5017],[33.6403,47.4913],[33.6428,47.4885],[33.6544,47.4868],[33.7525,47.491],[33.8797,47.5137],[33.9018,47.5144],[34.0582,47.4807],[34.1575,47.4739],[34.2037,47.4784],[34.2304,47.4315],[34.2805,47.3188],[34.2903,47.3021],[34.2922,47.2978],[34.2934,47.2938],[34.294,47.2787],[34.2954,47.2751],[34.2984,47.2721],[34.3047,47.2698],[34.3103,47.2693],[34.3156,47.2699],[34.3244,47.2725],[34.3359,47.2782],[34.3405,47.2798],[34.3536,47.2808],[34.3594,47.2797],[34.3735,47.2744],[34.3786,47.2733],[34.384,47.2729],[34.3891,47.2735],[34.3933,47.2749],[34.3966,47.2774],[34.4009,47.2848],[34.4037,47.288],[34.4095,47.2934],[34.4115,47.2969],[34.4124,47.3008],[34.414,47.3047],[34.4162,47.308],[34.4199,47.3102],[34.4286,47.3129],[34.4964,47.3176],[34.5001,47.317],[34.5035,47.316],[34.5064,47.3139],[34.5083,47.3111],[34.5067,47.3071],[34.5041,47.3047],[34.5009,47.3031],[34.4861,47.2987],[34.4826,47.2967],[34.4796,47.2939],[34.4778,47.29],[34.4763,47.2857],[34.4751,47.2775],[34.4751,47.2737],[34.4762,47.2695],[34.4792,47.2657],[34.4857,47.2612],[34.5007,47.2537],[34.503,47.2508],[34.5046,47.2465],[34.5044,47.2386],[34.5026,47.2344],[34.5002,47.2318],[34.4951,47.2287],[34.493,47.226],[34.4917,47.2223],[34.4915,47.2187],[34.4922,47.2152],[34.5004,47.1878],[34.5009,47.1843],[34.5009,47.1807],[34.4974,47.1599],[34.4973,47.156],[34.4979,47.1486],[34.4991,47.1414],[34.5032,47.1279],[34.5044,47.1208],[34.5061,47.1169],[34.5096,47.1133],[34.5181,47.1097],[34.5318,47.1064],[34.5369,47.1039],[34.5404,47.0997],[34.5565,47.0524],[34.558,47.0185],[34.5597,47.0116],[34.562,47.0082],[34.5659,47.0052],[34.5743,47.0026],[34.5879,47.0005],[34.589,47.0001],[34.5921,46.9982],[34.5951,46.9948],[34.5978,46.9898],[34.601,46.9802],[34.6037,46.9655],[34.6051,46.9622],[34.6084,46.9592],[34.6149,46.9567],[34.6396,46.9531],[34.6446,46.9515],[34.6489,46.9497],[34.6604,46.943],[34.6694,46.9394],[34.7178,46.9285],[34.722,46.9265],[34.7256,46.9229],[34.7291,46.9174],[34.74,46.8854],[34.7426,46.8818],[34.7464,46.8784],[34.7538,46.8746],[34.7599,46.8734],[34.7713,46.8725],[34.7765,46.8712],[34.7808,46.8694],[34.7844,46.8672],[34.7883,46.8622],[34.7918,46.8549],[34.7965,46.8395],[34.7967,46.8317],[34.7943,46.8269],[34.7904,46.8251],[34.764,46.8173],[34.7546,46.8156],[34.7504,46.814],[34.7475,46.8117],[34.7458,46.8084],[34.7448,46.8047],[34.744,46.7818],[34.7426,46.7783],[34.7406,46.7754],[34.7339,46.7693],[34.7314,46.7664],[34.7291,46.7628],[34.7235,46.7506],[34.721,46.7474],[34.718,46.7448],[34.7141,46.7429],[34.7054,46.7403],[34.6979,46.7363],[34.692,46.7306],[34.6897,46.7272],[34.6868,46.7243],[34.6834,46.7222],[34.6787,46.7211],[34.6737,46.7203],[34.6464,46.7199],[34.6415,46.7191],[34.6371,46.7179],[34.6332,46.7158],[34.6303,46.7134],[34.628,46.7105],[34.6273,46.707],[34.6273,46.7035],[34.6292,46.6928],[34.6312,46.689],[34.6354,46.6858],[34.6455,46.6831],[34.6517,46.6833],[34.6571,46.6844],[34.6612,46.6856],[34.6671,46.6844],[34.684,46.6753],[34.6914,46.6728],[34.6984,46.6712],[34.7217,46.669],[34.7277,46.6665],[34.7327,46.6623],[34.738,46.6536],[34.7426,46.6439],[34.7445,46.6372],[34.745,46.6336],[34.7444,46.6299],[34.7426,46.6263],[34.7399,46.6232],[34.73,46.6158],[34.7246,46.6098],[34.7227,46.6063],[34.7218,46.6026],[34.7221,46.599],[34.7234,46.5957],[34.7253,46.5927],[34.7294,46.5869],[34.7537,46.5604],[34.7557,46.5568],[34.7572,46.5533],[34.7591,46.5502],[34.7622,46.5472],[34.767,46.545],[34.7763,46.5437],[34.8106,46.5447],[34.8576,46.5417],[34.8629,46.5399],[34.8663,46.5368],[34.8665,46.5306],[34.8644,46.5266],[34.8612,46.5236],[34.8578,46.5216],[34.8547,46.5192],[34.8531,46.5162],[34.8528,46.5126],[34.8531,46.5023],[34.8535,46.5009],[34.8538,46.5002],[34.8582,46.4984],[34.8714,46.4977],[34.9182,46.5008],[34.9237,46.5003],[34.9245,46.5],[34.9465,46.486],[34.9601,46.4805],[34.9689,46.4791],[34.9841,46.472],[34.9897,46.4702],[34.9949,46.4695],[35.0233,46.469],[35.0294,46.4648],[35.0353,46.4564],[35.0601,46.3844],[35.061,46.3792],[35.0602,46.3748],[35.0547,46.3631],[35.0533,46.3591],[35.0526,46.3552],[35.0533,46.3479],[35.059,46.3278],[35.0595,46.3239],[35.0596,46.306],[35.0693,46.2999],[35.105,46.295],[35.075,46.2711],[35.0308,46.2518],[34.936,46.2354],[34.9265,46.235],[34.9141,46.2381],[34.9081,46.2443],[34.9072,46.2516],[34.9048,46.2557],[34.8936,46.2518],[34.8866,46.2427],[34.8854,46.2314],[34.8822,46.2217],[34.8389,46.2076],[34.8351,46.2032],[34.8176,46.1862],[34.8123,46.1766],[34.8113,46.1662],[34.8132,46.1583],[34.8191,46.1419],[34.8242,46.0779],[34.8289,46.0634],[34.8385,46.0475],[34.8744,45.9261],[34.8835,45.9128],[34.8952,45.901],[34.905,45.8886],[34.9582,45.7895],[34.9776,45.7629],[34.9597,45.7565],[34.9451,45.7639],[34.9194,45.7746],[34.8646,45.7941],[34.799,45.8105],[34.8023,45.9006],[34.7544,45.9088],[34.7257,45.9283],[34.689,45.9546],[34.6742,45.9654],[34.6535,45.9763],[34.6337,45.9847],[34.6037,45.9941],[34.5877,45.9955],[34.5759,45.9958],[34.5633,45.994],[34.5568,45.9916],[34.5529,45.9877],[34.5472,45.9791],[34.523,45.9553],[34.5096,45.9467],[34.4955,45.9422],[34.4687,45.9464],[34.442,45.9625],[34.4238,45.9784],[34.4131,45.9893],[34.4109,45.9965],[34.4088,46.0058],[34.347,46.0556],[34.3306,46.0608],[34.2488,46.053],[34.1829,46.067],[34.1761,46.0723],[34.1548,46.0811],[34.1445,46.0875],[34.1249,46.1056],[34.0895,46.1149],[34.0803,46.1173],[34.0727,46.1173],[34.0538,46.1087],[34.0013,46.1251],[33.9883,46.1342],[33.9127,46.1606],[33.8712,46.1898],[33.8499,46.1988],[33.8389,46.201],[33.7991,46.2043],[33.7562,46.191],[33.7394,46.1853],[33.7006,46.2029],[33.6872,46.2055],[33.6642,46.2226],[33.647,46.2302],[33.614,46.2262],[33.6369,46.1411],[33.6204,46.1363],[33.6134,46.1452],[33.5965,46.1557],[33.5715,46.1494],[33.5498,46.1364],[33.5325,46.1215],[33.5312,46.1069],[33.5579,46.0947],[33.5579,46.0873],[33.5312,46.0859],[33.5056,46.0803],[33.4958,46.0678],[33.5163,46.0463],[33.5063,46.0468],[33.4855,46.0532],[33.4238,46.0533],[33.4153,46.0581],[33.3843,46.0876],[33.3578,46.1038],[33.3311,46.1075],[33.3108,46.0873],[33.3058,46.0923],[33.3014,46.0936],[33.2964,46.0936],[33.2903,46.0947],[33.3069,46.1061],[33.3177,46.1197],[33.3157,46.131],[33.2935,46.1357],[33.2146,46.1282],[33.2218,46.1415],[33.2253,46.1541],[33.2351,46.2238],[33.2119,46.2063],[33.195,46.1787],[33.175,46.1531],[33.1432,46.1419],[33.1355,46.1407],[33.1229,46.1359],[33.1128,46.1357],[33.1033,46.1384],[33.0818,46.1494],[33.0234,46.1699],[33.0325,46.141],[33.0182,46.1277],[32.9131,46.1152],[32.8993,46.1152],[32.8916,46.1167],[32.8827,46.1207],[32.8761,46.1214],[32.8532,46.1203],[32.8446,46.1214],[32.7898,46.1343],[32.7663,46.1357],[32.7513,46.133],[32.714,46.1201],[32.5882,46.1044],[32.5778,46.1015],[32.5675,46.0966],[32.551,46.0843],[32.5437,46.0804],[32.5034,46.0761],[32.3025,46.1167],[32.2805,46.1276],[32.2677,46.1266],[32.2625,46.1282],[32.2605,46.1321],[32.2573,46.145],[32.2556,46.1494],[32.2517,46.1569],[32.2474,46.1707],[32.2419,46.1766],[32.2609,46.1886],[32.2668,46.1948],[32.2693,46.2046],[32.2393,46.1953],[32.2131,46.1931],[32.1873,46.1967],[32.1426,46.208],[32.1287,46.2097],[32.1154,46.2145],[32.0779,46.2495],[32.0501,46.2661],[32.0181,46.2575],[31.9684,46.2757],[31.8857,46.32],[31.884,46.3087],[31.8879,46.2951],[31.8899,46.2838],[31.8823,46.2791],[31.8192,46.2806],[31.8011,46.285],[31.7859,46.2924],[31.7725,46.3027],[31.7673,46.3182],[31.78,46.3318],[31.7998,46.3422],[31.8167,46.348],[31.8374,46.3495],[31.8926,46.3411],[31.9683,46.351],[31.9773,46.3553],[32.0296,46.389],[32.0417,46.3908],[32.0552,46.3906],[32.0619,46.3938],[32.0536,46.406],[32.0078,46.4489],[31.9917,46.4536],[31.9546,46.451],[31.9106,46.4559],[31.8163,46.483],[31.8165,46.4831],[31.8166,46.4832],[31.8517,46.5219],[31.8618,46.5193],[31.9471,46.5193],[32.0334,46.5063],[32.0912,46.5128],[32.1117,46.5124],[32.2215,46.4954],[32.2761,46.4709],[32.3175,46.4643],[32.361,46.4669],[32.3997,46.4783],[32.427,46.4988],[32.4084,46.5173],[32.4357,46.5432],[32.5057,46.5841],[32.5247,46.5927],[32.571,46.5964],[32.5884,46.6043],[32.6038,46.6157],[32.6194,46.6235],[32.6338,46.6331],[32.6455,46.6496],[32.6218,46.6418],[32.5946,46.6283],[32.5674,46.6185],[32.5437,46.6217],[32.409,46.5689],[32.3358,46.5621],[32.2693,46.5876],[32.2538,46.6047],[32.2482,46.6074],[32.2368,46.6044],[32.2201,46.5907],[32.2109,46.5876],[32.1997,46.5865],[32.1802,46.5818],[32.1699,46.5807],[32.1463,46.5602],[32.1321,46.5703],[32.1179,46.6069],[32.1011,46.6149],[32.0396,46.6235],[32.0228,46.6291],[32.0089,46.6398],[31.9929,46.6574],[31.9798,46.6771],[31.9745,46.694],[31.9707,46.7129],[31.9649,46.7221],[31.965,46.7224],[31.9664,46.727],[32.0167,46.7262],[32.0321,46.7297],[32.0398,46.7355],[32.0574,46.7439],[32.0651,46.7458],[32.072,46.7468],[32.0777,46.7463],[32.083,46.7452],[32.0995,46.7382],[32.1122,46.7352],[32.123,46.7353],[32.1546,46.7417],[32.1716,46.7467],[32.1787,46.7509],[32.1854,46.7558],[32.1882,46.7586],[32.1979,46.7716],[32.2078,46.7903],[32.2106,46.7948],[32.2146,46.7993],[32.2227,46.805],[32.2287,46.8076],[32.2349,46.8093],[32.2482,46.8109],[32.2592,46.8106],[32.3174,46.7962],[32.3432,46.7946],[32.3511,46.7957],[32.3564,46.7981],[32.3587,46.8014],[32.3702,46.8259],[32.3741,46.8306],[32.3818,46.8365],[32.3893,46.8395],[32.4228,46.8458],[32.4442,46.8471],[32.4495,46.8465],[32.454,46.845],[32.4572,46.8426],[32.4615,46.8367],[32.4632,46.8336],[32.4697,46.8313],[32.4797,46.8298],[32.5148,46.8317],[32.5226,46.8331],[32.5279,46.8358],[32.5306,46.8378],[32.5331,46.8406],[32.535,46.8442],[32.5362,46.8487],[32.5367,46.8535],[32.5367,46.8683],[32.5384,46.8727],[32.5426,46.8742],[32.5474,46.8742],[32.5519,46.8728],[32.5546,46.8703],[32.558,46.868],[32.5628,46.8665],[32.5713,46.8658],[32.5752,46.8636],[32.5826,46.8616],[32.5929,46.8598],[32.6321,46.8608],[32.6407,46.8596],[32.6439,46.8573],[32.6476,46.8552],[32.6524,46.8535],[32.6751,46.8484],[32.6795,46.8465],[32.683,46.8442],[32.6858,46.8416],[32.6927,46.833],[32.6954,46.8304],[32.6985,46.8278],[32.7019,46.8257],[32.7057,46.8242],[32.7086,46.8237],[32.7195,46.8235],[32.7729,46.8284],[32.8221,46.8269],[32.8283,46.8279],[32.8323,46.8297],[32.8361,46.8318],[32.9141,46.8507],[32.9315,46.8569],[32.9407,46.8619],[32.9389,46.8644],[32.9348,46.8651],[32.9248,46.8646],[32.9195,46.8651],[32.9104,46.8685],[32.9038,46.8701],[32.8499,46.8666],[32.8264,46.868],[32.8188,46.8696],[32.8148,46.871],[32.811,46.8729],[32.8078,46.8753],[32.8065,46.8787],[32.807,46.8822],[32.812,46.887],[32.8165,46.8888],[32.9139,46.9],[32.9243,46.9027],[32.9461,46.9196],[32.9589,46.925],[32.9996,46.9325],[33.0101,46.9362],[33.0151,46.94],[33.0143,46.9433],[33.012,46.9461],[33.0091,46.9485],[33.0055,46.9502],[33.0013,46.951],[32.9659,46.951],[32.9608,46.9517],[32.9571,46.9536],[32.9543,46.956],[32.9524,46.9591],[32.9512,46.9625],[32.95,46.9697],[32.9495,46.9811],[32.9512,46.9857],[32.9549,46.9906],[32.9655,46.9974],[32.9713,46.9995],[32.9749,47.0002],[32.9763,46.9995],[32.9807,46.9961],[32.9859,46.9908],[32.9919,46.9858],[32.9983,46.9819],[33.025,46.9699],[33.0261,46.9716],[33.0263,46.9743],[33.0263,46.9776],[33.0275,46.9806],[33.0287,46.9826],[33.0316,46.9857],[33.0494,46.9998],[33.058,47.0086],[33.0601,47.0119],[33.0617,47.0153],[33.0614,47.0186],[33.0594,47.0215],[33.0135,47.0511],[32.956,47.075],[32.9509,47.0759],[32.9456,47.076],[32.9302,47.0748],[32.9252,47.0753],[32.9218,47.0773],[32.9198,47.0801],[32.9187,47.0891],[32.9173,47.0941],[32.916,47.097],[32.9153,47.1001],[32.915,47.1035],[32.9164,47.107],[32.9184,47.1104],[32.9363,47.1269],[32.962,47.1644],[32.9712,47.1812],[32.9761,47.1868],[32.9808,47.1879],[32.9847,47.187],[32.9954,47.1775],[32.9983,47.1766],[33.0213,47.1762],[33.0359,47.1779],[33.0432,47.1801],[33.0486,47.1826],[33.0779,47.2062],[33.0838,47.2089],[33.0896,47.2099],[33.0945,47.209],[33.1071,47.2038],[33.1127,47.2025],[33.1206,47.2024],[33.125,47.2046],[33.1273,47.2081],[33.1285,47.2122],[33.1306,47.2166],[33.1361,47.2243],[33.1366,47.2269],[33.1349,47.231],[33.1135,47.2568],[33.1078,47.2657],[33.1062,47.2689],[33.1051,47.2724],[33.1047,47.276],[33.1047,47.2799],[33.1062,47.2883],[33.1112,47.3004],[33.1211,47.3193],[33.1239,47.3273],[33.1245,47.3309],[33.1247,47.3337],[33.1239,47.3393],[33.122,47.3461],[33.1206,47.3494],[33.0993,47.3824],[33.0963,47.3849],[33.0922,47.3866],[33.0874,47.3874],[33.0536,47.3876],[33.0477,47.3886],[33.0427,47.3901],[33.0387,47.392],[33.0349,47.3943],[33.0322,47.3969],[33.0298,47.3998],[33.0281,47.4029],[33.0267,47.4059],[33.0261,47.4087],[33.0278,47.4121],[33.0314,47.417],[33.0472,47.4313],[33.0505,47.4361],[33.0528,47.445],[33.0553,47.4506],[33.0589,47.4522],[33.0618,47.4513],[33.0645,47.4489],[33.0745,47.4336],[33.08,47.4207],[33.0818,47.4175],[33.0851,47.4153],[33.0902,47.414],[33.0959,47.4134],[33.1151,47.4145],[33.1241,47.4164],[33.1282,47.419],[33.1301,47.4226],[33.1299,47.4262],[33.1288,47.4296],[33.1253,47.4358],[33.1231,47.4386],[33.1214,47.4417],[33.1203,47.4452],[33.12,47.4489],[33.1205,47.4529],[33.1231,47.4613],[33.125,47.4697],[33.1253,47.4738],[33.125,47.4773],[33.1242,47.4804],[33.1231,47.4828],[33.1202,47.4873],[33.118,47.4899],[33.1129,47.4982],[33.1118,47.5003],[33.1116,47.5011],[33.1112,47.5031],[33.111,47.5061],[33.1122,47.5099],[33.1165,47.5166],[33.1182,47.52],[33.1186,47.5237],[33.1177,47.5269],[33.1157,47.5297],[33.1097,47.5342],[33.0948,47.5427],[33.0916,47.5452],[33.0893,47.548],[33.088,47.5514],[33.0874,47.5549],[33.0868,47.5624],[33.0874,47.5742],[33.0893,47.5829],[33.1654,47.5685],[33.1701,47.5668],[33.1847,47.5577],[33.1934,47.5539],[33.2671,47.5433],[33.2834,47.5393],[33.2932,47.5356],[33.2966,47.5294],[33.3003,47.5196],[33.302,47.5165],[33.304,47.5136],[33.3067,47.5108],[33.3132,47.506],[33.3226,47.5003],[33.3335,47.4957]]]}},"lines":{"type":"FeatureCollection","features":[{"type":"Feature","properties":{},"geometry":{"type":"LineString","coordinates":[[31.5667,46.5504],[31.5815,46.5452],[31.7563,46.5543],[31.7902,46.5472],[31.8479,46.523],[31.8517,46.5219],[31.8517,46.5219],[31.8166,46.4832],[31.8165,46.4831],[31.8163,46.483],[31.7717,46.4958],[31.7485,46.4999],[31.7264,46.5009],[31.7107,46.4954],[31.696,46.4841],[31.6903,46.4786],[31.6865,46.4709],[31.6851,46.4614],[31.6865,46.4299],[31.6636,46.4721],[31.6558,46.4783],[31.6414,46.4821],[31.5244,46.5642],[31.5083,46.5876],[31.5403,46.57],[31.5667,46.5504]]}},{"type":"Feature","properties":{},"geometry":{"type":"LineString","coordinates":[[31.2294,48.1572],[31.23,48.1544],[31.2292,48.1386],[31.2295,48.1349],[31.2311,48.1316],[31.2333,48.129],[31.2356,48.1269],[31.2376,48.1255],[31.2409,48.1239],[31.2503,48.1209],[31.3439,48.1118],[31.3513,48.1125],[31.3685,48.1204],[31.3843,48.1249],[31.3889,48.1238],[31.3919,48.1213],[31.3934,48.118],[31.3962,48.1146],[31.4004,48.1115],[31.4083,48.1083],[31.4145,48.1077],[31.4193,48.1088],[31.423,48.1109],[31.4313,48.1134],[31.4442,48.1159],[31.4994,48.119],[31.5037,48.1181],[31.5073,48.1162],[31.5099,48.1136],[31.5115,48.1104],[31.5126,48.103],[31.5098,48.0821],[31.5084,48.0779],[31.5065,48.0742],[31.5016,48.0689],[31.5,48.0667],[31.4997,48.0639],[31.5008,48.0602],[31.5061,48.0564],[31.5118,48.055],[31.5175,48.0549],[31.5222,48.056],[31.5254,48.0584],[31.527,48.0621],[31.5278,48.066],[31.5284,48.0782],[31.5302,48.0826],[31.5337,48.0868],[31.5421,48.0908],[31.5473,48.0902],[31.5514,48.0879],[31.5551,48.084],[31.5599,48.0828],[31.565,48.0827],[31.5805,48.0847],[31.5849,48.0862],[31.5881,48.0882],[31.5892,48.0915],[31.5884,48.1024],[31.5892,48.1062],[31.5913,48.1096],[31.5945,48.1119],[31.5998,48.1142],[31.6165,48.1187],[31.6227,48.1183],[31.6272,48.1166],[31.6403,48.1063],[31.6461,48.104],[31.656,48.1013],[31.6674,48.1027],[31.6758,48.1016],[31.6828,48.0996],[31.6919,48.0951],[31.6986,48.0938],[31.7049,48.0933],[31.7441,48.0982],[31.7525,48.0975],[31.758,48.0954],[31.7603,48.0924],[31.7668,48.0759],[31.7706,48.0699],[31.7722,48.0666],[31.773,48.0632],[31.7733,48.0593],[31.7725,48.055],[31.7713,48.0509],[31.7692,48.047],[31.7665,48.0441],[31.7628,48.0419],[31.7509,48.0364],[31.7112,48.0242],[31.7081,48.0224],[31.7081,48.0197],[31.7095,48.0168],[31.7227,48.0004],[31.7235,47.9998],[31.7554,47.9635],[31.7682,47.9526],[31.7798,47.9449],[31.7851,47.9442],[31.8102,47.9478],[31.8167,47.947],[31.8212,47.9452],[31.8265,47.94],[31.8305,47.934],[31.8315,47.9305],[31.8319,47.9267],[31.833,47.9233],[31.8347,47.9202],[31.8369,47.9174],[31.8397,47.9147],[31.8612,47.8973],[31.8634,47.8944],[31.8653,47.8913],[31.8662,47.8878],[31.8665,47.8842],[31.866,47.8804],[31.8642,47.8769],[31.8618,47.8735],[31.8445,47.8564],[31.842,47.8531],[31.84,47.8497],[31.8391,47.8459],[31.8398,47.8425],[31.8415,47.8394],[31.8495,47.8311],[31.8516,47.8283],[31.8527,47.8248],[31.8529,47.821],[31.8524,47.8169],[31.8515,47.8125],[31.8513,47.8077],[31.8524,47.8031],[31.8569,47.7977],[31.8623,47.7958],[31.8681,47.7951],[31.9553,47.7958],[31.9601,47.7966],[31.9638,47.7984],[31.9655,47.8018],[31.9668,47.8055],[31.9683,47.8094],[31.975,47.8119],[31.9859,47.8129],[32.0218,47.8098],[32.0299,47.8076],[32.0406,47.8005],[32.0639,47.7921],[32.0682,47.7898],[32.0717,47.7874],[32.0744,47.7848],[32.0831,47.7732],[32.0869,47.7672],[32.0916,47.7629],[32.0999,47.7584],[32.1193,47.7512],[32.13,47.7487],[32.1387,47.7475],[32.1494,47.7487],[32.1584,47.7512],[32.1623,47.7531],[32.1691,47.7577],[32.1804,47.7691],[32.1933,47.7866],[32.2151,47.8107],[32.2181,47.8134],[32.2216,47.8158],[32.2256,47.8177],[32.2344,47.8204],[32.2706,47.824],[32.2875,47.8224],[32.2987,47.8199],[32.3254,47.8085],[32.3429,47.7962],[32.348,47.7955],[32.3525,47.7962],[32.3644,47.7997],[32.3745,47.8018],[32.3809,47.8012],[32.3867,47.8001],[32.3913,47.7982],[32.4568,47.7822],[32.467,47.7811],[32.64,47.7996],[32.6445,47.8006],[32.6472,47.8032],[32.6483,47.8065],[32.6495,47.8222],[32.6494,47.826],[32.6503,47.8338],[32.652,47.8373],[32.6555,47.8393],[32.6762,47.8419],[32.6802,47.8433],[32.6823,47.8459],[32.6819,47.8489],[32.679,47.8513],[32.6754,47.8536],[32.6723,47.856],[32.6706,47.8592],[32.6706,47.8631],[32.672,47.8715],[32.6717,47.8753],[32.6705,47.8787],[32.6635,47.8872],[32.6616,47.8902],[32.6606,47.8936],[32.6609,47.897],[32.6627,47.9002],[32.6655,47.9029],[32.6694,47.9048],[32.6793,47.9065],[32.7063,47.9086],[32.7108,47.9097],[32.7144,47.9118],[32.7158,47.9152],[32.7162,47.9191],[32.7161,47.9267],[32.7147,47.9297],[32.7109,47.9313],[32.6939,47.9333],[32.6891,47.9348],[32.6857,47.9371],[32.6833,47.9399],[32.6819,47.9432],[32.6813,47.9468],[32.6816,47.9507],[32.6827,47.9548],[32.6846,47.9588],[32.6869,47.9622],[32.6897,47.9653],[32.6927,47.9679],[32.696,47.9703],[32.7039,47.9742],[32.7167,47.9788],[32.758,47.984],[32.7776,47.9893],[32.7831,47.9888],[32.787,47.9871],[32.7898,47.9844],[32.7969,47.9759],[32.801,47.9728],[32.8067,47.9696],[32.8179,47.9661],[32.8246,47.9656],[32.8293,47.9667],[32.8322,47.9695],[32.8344,47.973],[32.8382,47.9808],[32.8405,47.9841],[32.8444,47.9862],[32.8756,47.9907],[32.8793,47.9919],[32.8828,47.994],[32.8847,47.9966],[32.8856,47.9989],[32.8857,47.9999],[32.8856,48.0006],[32.8819,48.0106],[32.8806,48.0178],[32.881,48.0217],[32.8819,48.0255],[32.884,48.0289],[32.8882,48.0321],[32.8941,48.035],[32.9068,48.0375],[32.918,48.0372],[32.9428,48.034],[32.9493,48.0346],[32.9702,48.0443],[32.9757,48.0445],[32.9792,48.0427],[32.9811,48.0398],[32.9827,48.0365],[32.9842,48.0294],[32.9857,48.0262],[32.9878,48.0233],[32.9924,48.0177],[33.0111,48.003],[33.0132,48.0007],[33.0145,47.9992],[33.0157,47.9965],[33.0161,47.9931],[33.0148,47.9809],[33.0157,47.9774],[33.0193,47.9744],[33.0352,47.9665],[33.0461,47.9602],[33.0453,47.9539],[33.0393,47.9443],[33.0314,47.9257],[33.0317,47.9197],[33.0345,47.916],[33.0393,47.9145],[33.045,47.9141],[33.0506,47.9142],[33.0558,47.9148],[33.0623,47.9136],[33.0691,47.9109],[33.0797,47.9015],[33.0828,47.8959],[33.0823,47.8917],[33.0793,47.8889],[33.0761,47.8865],[33.0732,47.8828],[33.071,47.8774],[33.0696,47.8545],[33.0682,47.8502],[33.0662,47.8466],[33.0638,47.8431],[33.0621,47.8377],[33.0607,47.8309],[33.0603,47.7756],[33.0612,47.7687],[33.0641,47.7643],[33.0677,47.7621],[33.0719,47.7601],[33.0769,47.7559],[33.0821,47.7501],[33.0877,47.7372],[33.0869,47.7317],[33.0834,47.7288],[33.0398,47.7261],[33.0021,47.7189],[32.996,47.717],[32.9878,47.7133],[32.9837,47.71],[32.9837,47.7069],[32.9848,47.7036],[32.9907,47.6946],[33.0067,47.6747],[33.0143,47.6626],[33.0165,47.6582],[33.0185,47.6525],[33.0207,47.6426],[33.0204,47.6364],[33.0184,47.6319],[33.0126,47.6262],[33.0004,47.6177],[32.9979,47.6151],[32.9949,47.611],[32.9916,47.6032],[32.9921,47.5987],[32.9942,47.5954],[32.9977,47.5936],[33.0052,47.5917],[33.0893,47.5829],[33.0874,47.5742],[33.0868,47.5624],[33.0874,47.5549],[33.088,47.5514],[33.0893,47.548],[33.0916,47.5452],[33.0948,47.5427],[33.1097,47.5342],[33.1157,47.5297],[33.1177,47.5269],[33.1186,47.5237],[33.1182,47.52],[33.1165,47.5166],[33.1122,47.5099],[33.111,47.5061],[33.1112,47.5031],[33.1116,47.5011],[33.1118,47.5003],[33.1129,47.4982],[33.118,47.4899],[33.1202,47.4873],[33.1231,47.4828],[33.1242,47.4804],[33.125,47.4773],[33.1253,47.4738],[33.125,47.4697],[33.1231,47.4613],[33.1205,47.4529],[33.12,47.4489],[33.1203,47.4452],[33.1214,47.4417],[33.1231,47.4386],[33.1253,47.4358],[33.1288,47.4296],[33.1299,47.4262],[33.1301,47.4226],[33.1282,47.419],[33.1241,47.4164],[33.1151,47.4145],[33.0959,47.4134],[33.0902,47.414],[33.0851,47.4153],[33.0818,47.4175],[33.08,47.4207],[33.0745,47.4336],[33.0645,47.4489],[33.0618,47.4513],[33.0589,47.4522],[33.0553,47.4506],[33.0528,47.445],[33.0505,47.4361],[33.0472,47.4313],[33.0314,47.417],[33.0278,47.4121],[33.0261,47.4087],[33.0267,47.4059],[33.0281,47.4029],[33.0298,47.3998],[33.0322,47.3969],[33.0349,47.3943],[33.0387,47.392],[33.0427,47.3901],[33.0477,47.3886],[33.0536,47.3876],[33.0874,47.3874],[33.0922,47.3866],[33.0963,47.3849],[33.0993,47.3824],[33.1206,47.3494],[33.122,47.3461],[33.1239,47.3393],[33.1247,47.3337],[33.1245,47.3309],[33.1239,47.3273],[33.1211,47.3193],[33.1112,47.3004],[33.1062,47.2883],[33.1047,47.2799],[33.1047,47.276],[33.1051,47.2724],[33.1062,47.2689],[33.1078,47.2657],[33.1135,47.2568],[33.1349,47.231],[33.1366,47.2269],[33.1361,47.2243],[33.1306,47.2166],[33.1285,47.2122],[33.1273,47.2081],[33.125,47.2046],[33.1206,47.2024],[33.1127,47.2025],[33.1071,47.2038],[33.0945,47.209],[33.0896,47.2099],[33.0838,47.2089],[33.0779,47.2062],[33.0486,47.1826],[33.0432,47.1801],[33.0359,47.1779],[33.0213,47.1762],[32.9983,47.1766],[32.9954,47.1775],[32.9847,47.187],[32.9808,47.1879],[32.9761,47.1868],[32.9712,47.1812],[32.962,47.1644],[32.9363,47.1269],[32.9184,47.1104],[32.9164,47.107],[32.915,47.1035],[32.9153,47.1001],[32.916,47.097],[32.9173,47.0941],[32.9187,47.0891],[32.9198,47.0801],[32.9218,47.0773],[32.9252,47.0753],[32.9302,47.0748],[32.9456,47.076],[32.9509,47.0759],[32.956,47.075],[33.0135,47.0511],[33.0594,47.0215],[33.0614,47.0186],[33.0617,47.0153],[33.0601,47.0119],[33.058,47.0086],[33.0494,46.9998],[33.0316,46.9857],[33.0287,46.9826],[33.0275,46.9806],[33.0263,46.9776],[33.0263,46.9743],[33.0261,46.9716],[33.025,46.9699],[32.9983,46.9819],[32.9919,46.9858],[32.9859,46.9908],[32.9807,46.9961],[32.9763,46.9995],[32.9749,47.0002],[32.9713,46.9995],[32.9655,46.9974],[32.9549,46.9906],[32.9512,46.9857],[32.9495,46.9811],[32.95,46.9697],[32.9512,46.9625],[32.9524,46.9591],[32.9543,46.956],[32.9571,46.9536],[32.9608,46.9517],[32.9659,46.951],[33.0013,46.951],[33.0055,46.9502],[33.0091,46.9485],[33.012,46.9461],[33.0143,46.9433],[33.0151,46.94],[33.0101,46.9362],[32.9996,46.9325],[32.9589,46.925],[32.9461,46.9196],[32.9243,46.9027],[32.9139,46.9],[32.8165,46.8888],[32.812,46.887],[32.807,46.8822],[32.8065,46.8787],[32.8078,46.8753],[32.811,46.8729],[32.8148,46.871],[32.8188,46.8696],[32.8264,46.868],[32.8499,46.8666],[32.9038,46.8701],[32.9104,46.8685],[32.9195,46.8651],[32.9248,46.8646],[32.9348,46.8651],[32.9389,46.8644],[32.9407,46.8619],[32.9315,46.8569],[32.9141,46.8507],[32.8361,46.8318],[32.8323,46.8297],[32.8283,46.8279],[32.8221,46.8269],[32.7729,46.8284],[32.7195,46.8235],[32.7086,46.8237],[32.7057,46.8242],[32.7019,46.8257],[32.6985,46.8278],[32.6954,46.8304],[32.6927,46.833],[32.6858,46.8416],[32.683,46.8442],[32.6795,46.8465],[32.6751,46.8484],[32.6524,46.8535],[32.6476,46.8552],[32.6439,46.8573],[32.6407,46.8596],[32.6321,46.8608],[32.5929,46.8598],[32.5826,46.8616],[32.5752,46.8636],[32.5713,46.8658],[32.5628,46.8665],[32.558,46.868],[32.5546,46.8703],[32.5519,46.8728],[32.5474,46.8742],[32.5426,46.8742],[32.5384,46.8727],[32.5367,46.8683],[32.5367,46.8535],[32.5362,46.8487],[32.535,46.8442],[32.5331,46.8406],[32.5306,46.8378],[32.5279,46.8358],[32.5226,46.8331],[32.5148,46.8317],[32.4797,46.8298],[32.4697,46.8313],[32.4632,46.8336],[32.4615,46.8367],[32.4572,46.8426],[32.454,46.845],[32.4495,46.8465],[32.4442,46.8471],[32.4228,46.8458],[32.3893,46.8395],[32.3818,46.8365],[32.3741,46.8306],[32.3702,46.8259],[32.3587,46.8014],[32.3564,46.7981],[32.3511,46.7957],[32.3432,46.7946],[32.3174,46.7962],[32.2592,46.8106],[32.2482,46.8109],[32.2349,46.8093],[32.2287,46.8076],[32.2227,46.805],[32.2146,46.7993],[32.2106,46.7948],[32.2078,46.7903],[32.1979,46.7716],[32.1882,46.7586],[32.1854,46.7558],[32.1787,46.7509],[32.1716,46.7467],[32.1546,46.7417],[32.123,46.7353],[32.1122,46.7352],[32.0995,46.7382],[32.083,46.7452],[32.0777,46.7463],[32.072,46.7468],[32.0651,46.7458],[32.0574,46.7439],[32.0398,46.7355],[32.0321,46.7297],[32.0167,46.7262],[31.9664,46.727],[31.965,46.7224],[31.9649,46.7221],[31.9614,46.7276],[31.9502,46.7418],[31.9403,46.7589],[31.9362,46.8004],[31.9548,46.8314],[31.9817,46.8603],[32.0024,46.8954],[32.0075,46.9152],[32.0067,46.9305],[31.9959,46.9404],[31.946,46.9467],[31.9359,46.9548],[31.9392,46.968],[31.9689,46.9987],[31.9769,47.0093],[31.9709,47.0163],[31.9437,47.0189],[31.9001,47.0136],[31.8811,47.015],[31.8652,47.0263],[31.8932,47.0684],[31.8968,47.0927],[31.8823,47.1186],[31.8682,47.1273],[31.8557,47.1296],[31.8456,47.134],[31.8379,47.1492],[31.8347,47.1682],[31.8345,47.1789],[31.8306,47.1867],[31.8167,47.1971],[31.7577,47.2162],[31.7485,47.2285],[31.7533,47.2485],[31.7521,47.2558],[31.7417,47.2591],[31.7378,47.2553],[31.7238,47.2375],[31.7206,47.2319],[31.7268,47.2205],[31.7424,47.2092],[31.7617,47.2005],[31.8062,47.1927],[31.8163,47.1808],[31.8156,47.1226],[31.82,47.1171],[31.8447,47.113],[31.8516,47.1083],[31.8566,47.1036],[31.8618,47.1015],[31.8743,47.0938],[31.8665,47.077],[31.8523,47.0605],[31.8447,47.0537],[31.8374,47.0084],[31.869,46.9988],[31.9141,47.0031],[31.9471,46.9991],[31.9177,46.9763],[31.9043,46.9605],[31.8994,46.9438],[31.9077,46.9265],[31.9256,46.9229],[31.9476,46.9282],[31.9683,46.937],[31.9728,46.9153],[31.9634,46.8857],[31.9451,46.8595],[31.9232,46.8483],[31.8986,46.8429],[31.8774,46.8282],[31.8647,46.8066],[31.8652,46.78],[31.9028,46.7452],[31.9067,46.7382],[31.8994,46.694],[31.9023,46.677],[31.9075,46.6692],[31.9085,46.6627],[31.8994,46.6496],[31.8921,46.6436],[31.8701,46.6331],[31.8584,46.6291],[31.8147,46.623],[31.7715,46.6275],[31.6741,46.6532],[31.6144,46.6496],[31.5972,46.6432],[31.5887,46.6296],[31.5789,46.6173],[31.5568,46.6149],[31.5485,46.618],[31.5345,46.6272],[31.5254,46.6291],[31.5042,46.628],[31.493,46.6287],[31.485,46.6323],[31.481,46.6464],[31.4909,46.6634],[31.5461,46.7276],[31.5602,46.7491],[31.5598,46.7589],[31.5721,46.7663],[31.6182,46.8134],[31.6061,46.8264],[31.5978,46.8204],[31.5913,46.806],[31.584,46.7936],[31.5767,46.7894],[31.5574,46.7836],[31.5493,46.78],[31.5435,46.7748],[31.5242,46.754],[31.5229,46.7503],[31.5195,46.7474],[31.5083,46.7452],[31.4956,46.7507],[31.4816,46.7589],[31.4668,46.7836],[31.4561,46.796],[31.4407,46.8005],[31.4519,46.7755],[31.4538,46.7691],[31.4558,46.7546],[31.4619,46.7487],[31.4707,46.7453],[31.5021,46.7277],[31.5059,46.7204],[31.4983,46.7076],[31.4797,46.6872],[31.4782,46.6838],[31.4626,46.6752],[31.4286,46.6376],[31.4162,46.6291],[31.3967,46.626],[31.3522,46.6093],[31.3376,46.6013],[31.3239,46.6061],[31.2957,46.6089],[31.283,46.6149],[31.2756,46.6074],[31.2567,46.6164],[31.188,46.6289],[31.1879,46.6291],[31.1724,46.6844],[31.1724,46.7032],[31.1751,46.7078],[31.178,46.715],[31.1777,46.7209],[31.1762,46.7272],[31.1718,46.7366],[31.1648,46.8165],[31.1622,46.8254],[31.1439,46.8358],[31.1302,46.8412],[31.1268,46.8434],[31.1236,46.8466],[31.1125,46.8644],[31.1053,46.8725],[31.0986,46.8774],[31.0564,46.8974],[31.05,46.9044],[31.0412,46.917],[31.033,46.9385],[31.0315,46.9478],[31.0337,46.9523],[31.0373,46.9531],[31.088,46.9556],[31.0927,46.957],[31.0963,46.959],[31.1063,46.9713],[31.1093,46.9739],[31.1138,46.9754],[31.1189,46.9757],[31.124,46.9753],[31.1284,46.9739],[31.1352,46.9699],[31.1395,46.9692],[31.1441,46.9698],[31.1535,46.9718],[31.2145,46.9745],[31.2196,46.9753],[31.224,46.9774],[31.2294,46.9864],[31.2322,46.9895],[31.2359,46.9915],[31.257,46.998],[31.2602,47.0001],[31.2618,47.0018],[31.2677,47.0141],[31.2731,47.0293],[31.2776,47.0358],[31.2829,47.0408],[31.2882,47.0439],[31.2945,47.0504],[31.2962,47.0564],[31.2967,47.0632],[31.2962,47.0735],[31.3068,47.0905],[31.306,47.0975],[31.3042,47.1018],[31.3001,47.1045],[31.2953,47.1055],[31.2786,47.1063],[31.2728,47.1074],[31.2691,47.1104],[31.266,47.1151],[31.2629,47.123],[31.2599,47.1277],[31.2571,47.1314],[31.2545,47.134],[31.244,47.1406],[31.2399,47.1442],[31.2357,47.1489],[31.2312,47.1582],[31.2278,47.1629],[31.2235,47.1658],[31.2134,47.1658],[31.2039,47.1636],[31.1912,47.1592],[31.1865,47.1581],[31.1819,47.1577],[31.1774,47.1585],[31.1738,47.1602],[31.1631,47.1666],[31.154,47.17],[31.1299,47.1743],[31.1246,47.176],[31.1203,47.1786],[31.1164,47.1823],[31.1152,47.1864],[31.1149,47.1906],[31.116,47.1989],[31.1181,47.2069],[31.1209,47.2097],[31.1246,47.2115],[31.1293,47.2128],[31.1392,47.2145],[31.1481,47.2173],[31.1518,47.2192],[31.1656,47.2292],[31.1686,47.2336],[31.172,47.2406],[31.1696,47.2494],[31.1676,47.255],[31.1599,47.2666],[31.158,47.2686],[31.1562,47.2701],[31.1537,47.2716],[31.1498,47.2723],[31.0702,47.2603],[31.0396,47.2509],[31.0343,47.2512],[31.029,47.2533],[31.018,47.2656],[31.0135,47.2684],[31.0106,47.2691],[30.9702,47.2701],[30.9153,47.2767],[30.9023,47.2911],[30.8855,47.3165],[30.8387,47.4127],[30.8338,47.4295],[30.8461,47.4513],[30.8526,47.4672],[30.8551,47.476],[30.8563,47.4866],[30.856,47.4939],[30.8568,47.4998],[30.8576,47.5004],[30.8652,47.5031],[30.8685,47.5054],[30.8703,47.5088],[30.8716,47.5125],[30.8722,47.5223],[30.8682,47.5434],[30.8634,47.5492],[30.849,47.561],[30.8382,47.5746],[30.8315,47.5805],[30.8249,47.5835],[30.7904,47.5844],[30.7857,47.5865],[30.7856,47.5893],[30.7876,47.5924],[30.7898,47.598],[30.7909,47.6061],[30.7881,47.6235],[30.7847,47.6305],[30.7798,47.6337],[30.7238,47.625],[30.7198,47.6231],[30.7172,47.62],[30.7155,47.616],[30.7105,47.599],[30.7057,47.5922],[30.7026,47.5897],[30.6991,47.5878],[30.6948,47.5879],[30.69,47.59],[30.6852,47.5934],[30.6794,47.601],[30.6754,47.6191],[30.6712,47.6233],[30.6658,47.6256],[30.6298,47.6259],[30.6234,47.6268],[30.6169,47.6287],[30.6042,47.6356],[30.5983,47.6373],[30.5929,47.6375],[30.5882,47.6363],[30.5784,47.629],[30.5632,47.6211],[30.5545,47.6183],[30.5497,47.6176],[30.5445,47.6184],[30.5398,47.6202],[30.5353,47.6237],[30.5313,47.6261],[30.5266,47.6276],[30.5216,47.6276],[30.4759,47.6221],[30.4713,47.6233],[30.4678,47.6255],[30.458,47.6327],[30.4538,47.6349],[30.4303,47.643],[30.4203,47.6483],[30.4166,47.6529],[30.4138,47.657],[30.4104,47.6663],[30.4035,47.6789],[30.402,47.6833],[30.4015,47.6869],[30.4023,47.691],[30.404,47.6946],[30.4111,47.7043],[30.4135,47.7082],[30.4146,47.713],[30.4138,47.7197],[30.4111,47.7236],[30.4079,47.7268],[30.3953,47.7335],[30.3818,47.7426],[30.3792,47.7473],[30.3784,47.7516],[30.3801,47.7553],[30.3831,47.7582],[30.3936,47.7651],[30.3964,47.7675],[30.3984,47.7702],[30.3994,47.7723],[30.3994,47.7767],[30.3945,47.7921],[30.3897,47.7965],[30.3843,47.7992],[30.3581,47.8063],[30.3474,47.8105],[30.3314,47.8211],[30.3274,47.8258],[30.325,47.8296],[30.3233,47.8343],[30.3221,47.8372],[30.2979,47.9449],[30.2955,47.9496],[30.2926,47.9532],[30.2732,47.9682],[30.263,47.9786],[30.2591,47.9815],[30.2555,47.9836],[30.2512,47.9856],[30.2265,47.9902],[30.22,47.993],[30.2172,47.996],[30.216,47.9987],[30.2153,48.008],[30.216,48.0118],[30.2169,48.0155],[30.2248,48.0241],[30.2257,48.0276],[30.226,48.031],[30.2256,48.0345],[30.2262,48.0476],[30.2257,48.0534],[30.2223,48.0568],[30.2098,48.0621],[30.209,48.065],[30.2105,48.0678],[30.2177,48.0722],[30.2217,48.0741],[30.256,48.0842],[30.2712,48.0829],[30.2752,48.0841],[30.2816,48.0892],[30.2853,48.0912],[30.2906,48.0918],[30.2963,48.0914],[30.3017,48.0901],[30.307,48.0894],[30.3119,48.0902],[30.3153,48.093],[30.3167,48.097],[30.3164,48.1025],[30.3119,48.1055],[30.2986,48.1103],[30.2954,48.1135],[30.2943,48.118],[30.2931,48.1357],[30.3223,48.1346],[30.3305,48.1363],[30.3349,48.1421],[30.3416,48.1599],[30.3475,48.1635],[30.5018,48.1635],[30.5103,48.1622],[30.5193,48.162],[30.5273,48.161],[30.5711,48.1504],[30.6099,48.145],[30.6199,48.145],[30.6262,48.1465],[30.6288,48.149],[30.6307,48.1518],[30.6346,48.16],[30.6368,48.1627],[30.6452,48.1666],[30.6584,48.1712],[30.7048,48.1816],[30.7161,48.1825],[30.7452,48.1789],[30.7757,48.1791],[30.789,48.1778],[30.7975,48.1757],[30.7991,48.1726],[30.8,48.1691],[30.8022,48.1652],[30.8065,48.1618],[30.817,48.1591],[30.8232,48.1595],[30.8272,48.1619],[30.8338,48.1746],[30.8365,48.1777],[30.841,48.1811],[30.8503,48.1853],[30.8571,48.1862],[30.8632,48.1857],[30.8678,48.184],[30.8716,48.1818],[30.8745,48.1792],[30.8764,48.1761],[30.8773,48.1725],[30.8778,48.1688],[30.8801,48.1647],[30.8851,48.161],[30.8982,48.1577],[30.9061,48.1571],[30.9127,48.1576],[30.9168,48.1592],[30.9204,48.1614],[30.9234,48.1644],[30.9291,48.1683],[30.9375,48.1725],[30.9688,48.1792],[30.9761,48.1816],[30.9792,48.1843],[30.9816,48.1877],[30.9836,48.1913],[30.9863,48.2],[30.9938,48.2055],[31.007,48.2112],[31.0418,48.2191],[31.0626,48.221],[31.1349,48.2167],[31.1509,48.2131],[31.1686,48.2117],[31.1774,48.2101],[31.1834,48.2079],[31.1855,48.205],[31.1865,48.2016],[31.189,48.175],[31.1898,48.1715],[31.1937,48.1682],[31.2004,48.1654],[31.2232,48.1609],[31.2281,48.1589],[31.2294,48.1572]]}},{"type":"Feature","properties":{},"geometry":{"type":"LineString","coordinates":[[32.6393,46.06],[32.7832,46.0463],[32.8521,46.0563],[32.8817,46.0554],[32.9136,46.0388],[32.9548,46.0517],[32.9787,46.0533],[32.9893,46.0426],[32.9994,46.0353],[33.0451,46.0379],[33.0575,46.0252],[33.04,46.0121],[32.6194,46.06],[32.6267,46.0659],[32.6313,46.0662],[32.6393,46.06]]}},{"type":"Feature","properties":{},"geometry":{"type":"LineString","coordinates":[[35.0386,46.0861],[35,46.0736],[34.9821,46.0778],[34.9854,46.0875],[35.0171,46.1128],[35.0519,46.1282],[35.0491,46.132],[35.0444,46.1419],[35.1489,46.1641],[35.2004,46.183],[35.2279,46.2217],[35.2518,46.2402],[35.2622,46.2573],[35.2648,46.2605],[35.2648,46.2605],[35.2676,46.2597],[35.2795,46.2551],[35.2635,46.2422],[35.2095,46.1699],[35.1847,46.1455],[35.1618,46.1282],[35.1211,46.1185],[35.0965,46.1042],[35.0623,46.0986],[35.0386,46.0861]]}},{"type":"Feature","properties":{},"geometry":{"type":"LineString","coordinates":[[32.1531,46.156],[32.1663,46.1494],[32.1439,46.1526],[32.1018,46.1667],[31.7372,46.2208],[31.5803,46.2628],[31.549,46.2824],[31.522,46.3132],[31.514,46.3294],[31.5051,46.3549],[31.5044,46.3734],[31.522,46.3685],[31.5384,46.3258],[31.5544,46.2963],[31.578,46.2756],[31.6182,46.2592],[31.9403,46.2046],[32.0708,46.1824],[32.1531,46.156]]}},{"type":"Feature","properties":{},"geometry":{"type":"LineString","coordinates":[[33.3335,47.4957],[33.3394,47.4951],[33.3458,47.4953],[33.3524,47.4979],[33.3551,47.4993],[33.356,47.5004],[33.3566,47.5036],[33.3576,47.5067],[33.3593,47.5099],[33.3621,47.5125],[33.3659,47.5143],[33.3706,47.5155],[33.4767,47.5299],[33.4853,47.5327],[33.489,47.535],[33.4918,47.5376],[33.4936,47.541],[33.4939,47.5447],[33.4936,47.5483],[33.4919,47.5554],[33.4915,47.5587],[33.4921,47.5619],[33.4943,47.5641],[33.4974,47.5654],[33.5033,47.5671],[33.5629,47.5753],[33.5691,47.5746],[33.5754,47.5728],[33.583,47.5676],[33.5869,47.5637],[33.5888,47.56],[33.5885,47.5569],[33.5865,47.5539],[33.5787,47.5446],[33.5767,47.541],[33.5753,47.5376],[33.5753,47.5343],[33.579,47.5276],[33.5829,47.5179],[33.5844,47.5147],[33.5881,47.5122],[33.5945,47.5108],[33.617,47.5123],[33.6243,47.5116],[33.6302,47.5076],[33.633,47.5044],[33.6349,47.5017],[33.6403,47.4913],[33.6428,47.4885],[33.6544,47.4868],[33.7525,47.491],[33.8797,47.5137],[33.9018,47.5144],[34.0582,47.4807],[34.1575,47.4739],[34.2037,47.4784],[34.2304,47.4315],[34.2805,47.3188],[34.2903,47.3021],[34.2922,47.2978],[34.2934,47.2938],[34.294,47.2787],[34.2954,47.2751],[34.2984,47.2721],[34.3047,47.2698],[34.3103,47.2693],[34.3156,47.2699],[34.3244,47.2725],[34.3359,47.2782],[34.3405,47.2798],[34.3536,47.2808],[34.3594,47.2797],[34.3735,47.2744],[34.3786,47.2733],[34.384,47.2729],[34.3891,47.2735],[34.3933,47.2749],[34.3966,47.2774],[34.4009,47.2848],[34.4037,47.288],[34.4095,47.2934],[34.4115,47.2969],[34.4124,47.3008],[34.414,47.3047],[34.4162,47.308],[34.4199,47.3102],[34.4286,47.3129],[34.4964,47.3176],[34.5001,47.317],[34.5035,47.316],[34.5064,47.3139],[34.5083,47.3111],[34.5067,47.3071],[34.5041,47.3047],[34.5009,47.3031],[34.4861,47.2987],[34.4826,47.2967],[34.4796,47.2939],[34.4778,47.29],[34.4763,47.2857],[34.4751,47.2775],[34.4751,47.2737],[34.4762,47.2695],[34.4792,47.2657],[34.4857,47.2612],[34.5007,47.2537],[34.503,47.2508],[34.5046,47.2465],[34.5044,47.2386],[34.5026,47.2344],[34.5002,47.2318],[34.4951,47.2287],[34.493,47.226],[34.4917,47.2223],[34.4915,47.2187],[34.4922,47.2152],[34.5004,47.1878],[34.5009,47.1843],[34.5009,47.1807],[34.4974,47.1599],[34.4973,47.156],[34.4979,47.1486],[34.4991,47.1414],[34.5032,47.1279],[34.5044,47.1208],[34.5061,47.1169],[34.5096,47.1133],[34.5181,47.1097],[34.5318,47.1064],[34.5369,47.1039],[34.5404,47.0997],[34.5565,47.0524],[34.558,47.0185],[34.5597,47.0116],[34.562,47.0082],[34.5659,47.0052],[34.5743,47.0026],[34.5879,47.0005],[34.589,47.0001],[34.5921,46.9982],[34.5951,46.9948],[34.5978,46.9898],[34.601,46.9802],[34.6037,46.9655],[34.6051,46.9622],[34.6084,46.9592],[34.6149,46.9567],[34.6396,46.9531],[34.6446,46.9515],[34.6489,46.9497],[34.6604,46.943],[34.6694,46.9394],[34.7178,46.9285],[34.722,46.9265],[34.7256,46.9229],[34.7291,46.9174],[34.74,46.8854],[34.7426,46.8818],[34.7464,46.8784],[34.7538,46.8746],[34.7599,46.8734],[34.7713,46.8725],[34.7765,46.8712],[34.7808,46.8694],[34.7844,46.8672],[34.7883,46.8622],[34.7918,46.8549],[34.7965,46.8395],[34.7967,46.8317],[34.7943,46.8269],[34.7904,46.8251],[34.764,46.8173],[34.7546,46.8156],[34.7504,46.814],[34.7475,46.8117],[34.7458,46.8084],[34.7448,46.8047],[34.744,46.7818],[34.7426,46.7783],[34.7406,46.7754],[34.7339,46.7693],[34.7314,46.7664],[34.7291,46.7628],[34.7235,46.7506],[34.721,46.7474],[34.718,46.7448],[34.7141,46.7429],[34.7054,46.7403],[34.6979,46.7363],[34.692,46.7306],[34.6897,46.7272],[34.6868,46.7243],[34.6834,46.7222],[34.6787,46.7211],[34.6737,46.7203],[34.6464,46.7199],[34.6415,46.7191],[34.6371,46.7179],[34.6332,46.7158],[34.6303,46.7134],[34.628,46.7105],[34.6273,46.707],[34.6273,46.7035],[34.6292,46.6928],[34.6312,46.689],[34.6354,46.6858],[34.6455,46.6831],[34.6517,46.6833],[34.6571,46.6844],[34.6612,46.6856],[34.6671,46.6844],[34.684,46.6753],[34.6914,46.6728],[34.6984,46.6712],[34.7217,46.669],[34.7277,46.6665],[34.7327,46.6623],[34.738,46.6536],[34.7426,46.6439],[34.7445,46.6372],[34.745,46.6336],[34.7444,46.6299],[34.7426,46.6263],[34.7399,46.6232],[34.73,46.6158],[34.7246,46.6098],[34.7227,46.6063],[34.7218,46.6026],[34.7221,46.599],[34.7234,46.5957],[34.7253,46.5927],[34.7294,46.5869],[34.7537,46.5604],[34.7557,46.5568],[34.7572,46.5533],[34.7591,46.5502],[34.7622,46.5472],[34.767,46.545],[34.7763,46.5437],[34.8106,46.5447],[34.8576,46.5417],[34.8629,46.5399],[34.8663,46.5368],[34.8665,46.5306],[34.8644,46.5266],[34.8612,46.5236],[34.8578,46.5216],[34.8547,46.5192],[34.8531,46.5162],[34.8528,46.5126],[34.8531,46.5023],[34.8535,46.5009],[34.8538,46.5002],[34.8582,46.4984],[34.8714,46.4977],[34.9182,46.5008],[34.9237,46.5003],[34.9245,46.5],[34.9465,46.486],[34.9601,46.4805],[34.9689,46.4791],[34.9841,46.472],[34.9897,46.4702],[34.9949,46.4695],[35.0233,46.469],[35.0294,46.4648],[35.0353,46.4564],[35.0601,46.3844],[35.061,46.3792],[35.0602,46.3748],[35.0547,46.3631],[35.0533,46.3591],[35.0526,46.3552],[35.0533,46.3479],[35.059,46.3278],[35.0595,46.3239],[35.0596,46.306],[35.0693,46.2999],[35.105,46.295],[35.075,46.2711],[35.0308,46.2518],[34.936,46.2354],[34.9265,46.235],[34.9141,46.2381],[34.9081,46.2443],[34.9072,46.2516],[34.9048,46.2557],[34.8936,46.2518],[34.8866,46.2427],[34.8854,46.2314],[34.8822,46.2217],[34.8389,46.2076],[34.8351,46.2032],[34.8176,46.1862],[34.8123,46.1766],[34.8113,46.1662],[34.8132,46.1583],[34.8191,46.1419],[34.8242,46.0779],[34.8289,46.0634],[34.8385,46.0475],[34.8744,45.9261],[34.8835,45.9128],[34.8952,45.901],[34.905,45.8886],[34.9582,45.7895],[34.9776,45.7629],[34.9597,45.7565],[34.9451,45.7639],[34.9194,45.7746],[34.8646,45.7941],[34.799,45.8105],[34.8023,45.9006],[34.7544,45.9088],[34.7257,45.9283],[34.689,45.9546],[34.6742,45.9654],[34.6535,45.9763],[34.6337,45.9847],[34.6037,45.9941],[34.5877,45.9955],[34.5759,45.9958],[34.5633,45.994],[34.5568,45.9916],[34.5529,45.9877],[34.5472,45.9791],[34.523,45.9553],[34.5096,45.9467],[34.4955,45.9422],[34.4687,45.9464],[34.442,45.9625],[34.4238,45.9784],[34.4131,45.9893],[34.4109,45.9965],[34.4088,46.0058],[34.347,46.0556],[34.3306,46.0608],[34.2488,46.053],[34.1829,46.067],[34.1761,46.0723],[34.1548,46.0811],[34.1445,46.0875],[34.1249,46.1056],[34.0895,46.1149],[34.0803,46.1173],[34.0727,46.1173],[34.0538,46.1087],[34.0013,46.1251],[33.9883,46.1342],[33.9127,46.1606],[33.8712,46.1898],[33.8499,46.1988],[33.8389,46.201],[33.7991,46.2043],[33.7562,46.191],[33.7394,46.1853],[33.7006,46.2029],[33.6872,46.2055],[33.6642,46.2226],[33.647,46.2302],[33.614,46.2262],[33.6369,46.1411],[33.6204,46.1363],[33.6134,46.1452],[33.5965,46.1557],[33.5715,46.1494],[33.5498,46.1364],[33.5325,46.1215],[33.5312,46.1069],[33.5579,46.0947],[33.5579,46.0873],[33.5312,46.0859],[33.5056,46.0803],[33.4958,46.0678],[33.5163,46.0463],[33.5063,46.0468],[33.4855,46.0532],[33.4238,46.0533],[33.4153,46.0581],[33.3843,46.0876],[33.3578,46.1038],[33.3311,46.1075],[33.3108,46.0873],[33.3058,46.0923],[33.3014,46.0936],[33.2964,46.0936],[33.2903,46.0947],[33.3069,46.1061],[33.3177,46.1197],[33.3157,46.131],[33.2935,46.1357],[33.2146,46.1282],[33.2218,46.1415],[33.2253,46.1541],[33.2351,46.2238],[33.2119,46.2063],[33.195,46.1787],[33.175,46.1531],[33.1432,46.1419],[33.1355,46.1407],[33.1229,46.1359],[33.1128,46.1357],[33.1033,46.1384],[33.0818,46.1494],[33.0234,46.1699],[33.0325,46.141],[33.0182,46.1277],[32.9131,46.1152],[32.8993,46.1152],[32.8916,46.1167],[32.8827,46.1207],[32.8761,46.1214],[32.8532,46.1203],[32.8446,46.1214],[32.7898,46.1343],[32.7663,46.1357],[32.7513,46.133],[32.714,46.1201],[32.5882,46.1044],[32.5778,46.1015],[32.5675,46.0966],[32.551,46.0843],[32.5437,46.0804],[32.5034,46.0761],[32.3025,46.1167],[32.2805,46.1276],[32.2677,46.1266],[32.2625,46.1282],[32.2605,46.1321],[32.2573,46.145],[32.2556,46.1494],[32.2517,46.1569],[32.2474,46.1707],[32.2419,46.1766],[32.2609,46.1886],[32.2668,46.1948],[32.2693,46.2046],[32.2393,46.1953],[32.2131,46.1931],[32.1873,46.1967],[32.1426,46.208],[32.1287,46.2097],[32.1154,46.2145],[32.0779,46.2495],[32.0501,46.2661],[32.0181,46.2575],[31.9684,46.2757],[31.8857,46.32],[31.884,46.3087],[31.8879,46.2951],[31.8899,46.2838],[31.8823,46.2791],[31.8192,46.2806],[31.8011,46.285],[31.7859,46.2924],[31.7725,46.3027],[31.7673,46.3182],[31.78,46.3318],[31.7998,46.3422],[31.8167,46.348],[31.8374,46.3495],[31.8926,46.3411],[31.9683,46.351],[31.9773,46.3553],[32.0296,46.389],[32.0417,46.3908],[32.0552,46.3906],[32.0619,46.3938],[32.0536,46.406],[32.0078,46.4489],[31.9917,46.4536],[31.9546,46.451],[31.9106,46.4559],[31.8163,46.483],[31.8165,46.4831],[31.8166,46.4832],[31.8517,46.5219],[31.8618,46.5193],[31.9471,46.5193],[32.0334,46.5063],[32.0912,46.5128],[32.1117,46.5124],[32.2215,46.4954],[32.2761,46.4709],[32.3175,46.4643],[32.361,46.4669],[32.3997,46.4783],[32.427,46.4988],[32.4084,46.5173],[32.4357,46.5432],[32.5057,46.5841],[32.5247,46.5927],[32.571,46.5964],[32.5884,46.6043],[32.6038,46.6157],[32.6194,46.6235],[32.6338,46.6331],[32.6455,46.6496],[32.6218,46.6418],[32.5946,46.6283],[32.5674,46.6185],[32.5437,46.6217],[32.409,46.5689],[32.3358,46.5621],[32.2693,46.5876],[32.2538,46.6047],[32.2482,46.6074],[32.2368,46.6044],[32.2201,46.5907],[32.2109,46.5876],[32.1997,46.5865],[32.1802,46.5818],[32.1699,46.5807],[32.1463,46.5602],[32.1321,46.5703],[32.1179,46.6069],[32.1011,46.6149],[32.0396,46.6235],[32.0228,46.6291],[32.0089,46.6398],[31.9929,46.6574],[31.9798,46.6771],[31.9745,46.694],[31.9707,46.7129],[31.9649,46.7221],[31.965,46.7224],[31.9664,46.727],[32.0167,46.7262],[32.0321,46.7297],[32.0398,46.7355],[32.0574,46.7439],[32.0651,46.7458],[32.072,46.7468],[32.0777,46.7463],[32.083,46.7452],[32.0995,46.7382],[32.1122,46.7352],[32.123,46.7353],[32.1546,46.7417],[32.1716,46.7467],[32.1787,46.7509],[32.1854,46.7558],[32.1882,46.7586],[32.1979,46.7716],[32.2078,46.7903],[32.2106,46.7948],[32.2146,46.7993],[32.2227,46.805],[32.2287,46.8076],[32.2349,46.8093],[32.2482,46.8109],[32.2592,46.8106],[32.3174,46.7962],[32.3432,46.7946],[32.3511,46.7957],[32.3564,46.7981],[32.3587,46.8014],[32.3702,46.8259],[32.3741,46.8306],[32.3818,46.8365],[32.3893,46.8395],[32.4228,46.8458],[32.4442,46.8471],[32.4495,46.8465],[32.454,46.845],[32.4572,46.8426],[32.4615,46.8367],[32.4632,46.8336],[32.4697,46.8313],[32.4797,46.8298],[32.5148,46.8317],[32.5226,46.8331],[32.5279,46.8358],[32.5306,46.8378],[32.5331,46.8406],[32.535,46.8442],[32.5362,46.8487],[32.5367,46.8535],[32.5367,46.8683],[32.5384,46.8727],[32.5426,46.8742],[32.5474,46.8742],[32.5519,46.8728],[32.5546,46.8703],[32.558,46.868],[32.5628,46.8665],[32.5713,46.8658],[32.5752,46.8636],[32.5826,46.8616],[32.5929,46.8598],[32.6321,46.8608],[32.6407,46.8596],[32.6439,46.8573],[32.6476,46.8552],[32.6524,46.8535],[32.6751,46.8484],[32.6795,46.8465],[32.683,46.8442],[32.6858,46.8416],[32.6927,46.833],[32.6954,46.8304],[32.6985,46.8278],[32.7019,46.8257],[32.7057,46.8242],[32.7086,46.8237],[32.7195,46.8235],[32.7729,46.8284],[32.8221,46.8269],[32.8283,46.8279],[32.8323,46.8297],[32.8361,46.8318],[32.9141,46.8507],[32.9315,46.8569],[32.9407,46.8619],[32.9389,46.8644],[32.9348,46.8651],[32.9248,46.8646],[32.9195,46.8651],[32.9104,46.8685],[32.9038,46.8701],[32.8499,46.8666],[32.8264,46.868],[32.8188,46.8696],[32.8148,46.871],[32.811,46.8729],[32.8078,46.8753],[32.8065,46.8787],[32.807,46.8822],[32.812,46.887],[32.8165,46.8888],[32.9139,46.9],[32.9243,46.9027],[32.9461,46.9196],[32.9589,46.925],[32.9996,46.9325],[33.0101,46.9362],[33.0151,46.94],[33.0143,46.9433],[33.012,46.9461],[33.0091,46.9485],[33.0055,46.9502],[33.0013,46.951],[32.9659,46.951],[32.9608,46.9517],[32.9571,46.9536],[32.9543,46.956],[32.9524,46.9591],[32.9512,46.9625],[32.95,46.9697],[32.9495,46.9811],[32.9512,46.9857],[32.9549,46.9906],[32.9655,46.9974],[32.9713,46.9995],[32.9749,47.0002],[32.9763,46.9995],[32.9807,46.9961],[32.9859,46.9908],[32.9919,46.9858],[32.9983,46.9819],[33.025,46.9699],[33.0261,46.9716],[33.0263,46.9743],[33.0263,46.9776],[33.0275,46.9806],[33.0287,46.9826],[33.0316,46.9857],[33.0494,46.9998],[33.058,47.0086],[33.0601,47.0119],[33.0617,47.0153],[33.0614,47.0186],[33.0594,47.0215],[33.0135,47.0511],[32.956,47.075],[32.9509,47.0759],[32.9456,47.076],[32.9302,47.0748],[32.9252,47.0753],[32.9218,47.0773],[32.9198,47.0801],[32.9187,47.0891],[32.9173,47.0941],[32.916,47.097],[32.9153,47.1001],[32.915,47.1035],[32.9164,47.107],[32.9184,47.1104],[32.9363,47.1269],[32.962,47.1644],[32.9712,47.1812],[32.9761,47.1868],[32.9808,47.1879],[32.9847,47.187],[32.9954,47.1775],[32.9983,47.1766],[33.0213,47.1762],[33.0359,47.1779],[33.0432,47.1801],[33.0486,47.1826],[33.0779,47.2062],[33.0838,47.2089],[33.0896,47.2099],[33.0945,47.209],[33.1071,47.2038],[33.1127,47.2025],[33.1206,47.2024],[33.125,47.2046],[33.1273,47.2081],[33.1285,47.2122],[33.1306,47.2166],[33.1361,47.2243],[33.1366,47.2269],[33.1349,47.231],[33.1135,47.2568],[33.1078,47.2657],[33.1062,47.2689],[33.1051,47.2724],[33.1047,47.276],[33.1047,47.2799],[33.1062,47.2883],[33.1112,47.3004],[33.1211,47.3193],[33.1239,47.3273],[33.1245,47.3309],[33.1247,47.3337],[33.1239,47.3393],[33.122,47.3461],[33.1206,47.3494],[33.0993,47.3824],[33.0963,47.3849],[33.0922,47.3866],[33.0874,47.3874],[33.0536,47.3876],[33.0477,47.3886],[33.0427,47.3901],[33.0387,47.392],[33.0349,47.3943],[33.0322,47.3969],[33.0298,47.3998],[33.0281,47.4029],[33.0267,47.4059],[33.0261,47.4087],[33.0278,47.4121],[33.0314,47.417],[33.0472,47.4313],[33.0505,47.4361],[33.0528,47.445],[33.0553,47.4506],[33.0589,47.4522],[33.0618,47.4513],[33.0645,47.4489],[33.0745,47.4336],[33.08,47.4207],[33.0818,47.4175],[33.0851,47.4153],[33.0902,47.414],[33.0959,47.4134],[33.1151,47.4145],[33.1241,47.4164],[33.1282,47.419],[33.1301,47.4226],[33.1299,47.4262],[33.1288,47.4296],[33.1253,47.4358],[33.1231,47.4386],[33.1214,47.4417],[33.1203,47.4452],[33.12,47.4489],[33.1205,47.4529],[33.1231,47.4613],[33.125,47.4697],[33.1253,47.4738],[33.125,47.4773],[33.1242,47.4804],[33.1231,47.4828],[33.1202,47.4873],[33.118,47.4899],[33.1129,47.4982],[33.1118,47.5003],[33.1116,47.5011],[33.1112,47.5031],[33.111,47.5061],[33.1122,47.5099],[33.1165,47.5166],[33.1182,47.52],[33.1186,47.5237],[33.1177,47.5269],[33.1157,47.5297],[33.1097,47.5342],[33.0948,47.5427],[33.0916,47.5452],[33.0893,47.548],[33.088,47.5514],[33.0874,47.5549],[33.0868,47.5624],[33.0874,47.5742],[33.0893,47.5829],[33.1654,47.5685],[33.1701,47.5668],[33.1847,47.5577],[33.1934,47.5539],[33.2671,47.5433],[33.2834,47.5393],[33.2932,47.5356],[33.2966,47.5294],[33.3003,47.5196],[33.302,47.5165],[33.304,47.5136],[33.3067,47.5108],[33.3132,47.506],[33.3226,47.5003],[33.3335,47.4957]]}}]}};

const droneSvg = t => t === 'jet'
  ? '<svg viewBox="0 0 48 48" width="44" height="44" style="display:block"><path d="M24 2 27 16 42 36 41 40 27 34 26 44 22 44 21 34 7 40 6 36 21 16Z" fill="#ffc933" stroke="#1a1200" stroke-width="1.4" stroke-linejoin="round"/><path d="M24 8v22" stroke="#1a1200" stroke-width="1.2"/><circle cx="24" cy="45" r="2.2" fill="#ff6a3d"/></svg>'
  : '<svg viewBox="0 0 48 48" width="44" height="44" style="display:block"><path d="M24 3 29 20 44 38 44 42 28 36 26 44 22 44 20 36 4 42 4 38 19 20Z" fill="#ff5a4d" stroke="#1a0604" stroke-width="1.4" stroke-linejoin="round"/></svg>';
const SHAHED_IMG = droneSvg('shahed');
const lab = (id, cls, minzoom, size, font) => ({ id, type: 'symbol', source: 'omt', 'source-layer': 'place', minzoom,
  filter: ['==', ['get', 'class'], cls],
  layout: { 'text-field': ['coalesce', ['get', 'name:uk'], ['get', 'name']], 'text-font': [font], 'text-size': size, 'text-max-width': 8 },
  paint: { 'text-color': '#ffffff', 'text-halo-color': 'rgba(0,0,0,0.85)', 'text-halo-width': 1.4 } });
// супутник Esri + підписи українською з OpenFreeMap (безкоштовно, без ключа)
const ESRI_STYLE = { version: 8,
  glyphs: 'https://tiles.openfreemap.org/fonts/{fontstack}/{range}.pbf',
  sources: {
    esri: { type: 'raster', tiles: ['https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}'], tileSize: 256, maxzoom: 18, attribution: 'Esri World Imagery' },
    omt:  { type: 'vector', url: 'https://tiles.openfreemap.org/planet', attribution: '© OpenMapTiles © OpenStreetMap' } },
  layers: [
    { id: 'esri', type: 'raster', source: 'esri' },
    lab('pl-hamlet', 'hamlet', 10, 11, 'Noto Sans Regular'),
    lab('pl-village', 'village', 8.5, 12, 'Noto Sans Regular'),
    lab('pl-town', 'town', 6.5, 14, 'Noto Sans Bold'),
    lab('pl-city', 'city', 0, 17, 'Noto Sans Bold') ] };

const vl = (id, type, sl, paint, extra = {}) => ({ id, type, source: 'omt', 'source-layer': sl, paint, ...extra });
const NIGHT_STYLE = { version: 8, glyphs: ESRI_STYLE.glyphs, sources: { omt: ESRI_STYLE.sources.omt }, layers: [
  { id: 'bg', type: 'background', paint: { 'background-color': '#0d1626' } },
  vl('wood', 'fill', 'landcover', { 'fill-color': '#0f2230', 'fill-opacity': 0.8 }, { filter: ['in', 'class', 'wood', 'forest'] }),
  vl('grass', 'fill', 'landcover', { 'fill-color': '#11202f', 'fill-opacity': 0.7 }, { filter: ['in', 'class', 'grass', 'farmland'] }),
  vl('urban', 'fill', 'landuse', { 'fill-color': '#16233a' }, { filter: ['in', 'class', 'residential', 'industrial', 'commercial'] }),
  vl('water', 'fill', 'water', { 'fill-color': '#08233f' }),
  vl('waterway', 'line', 'waterway', { 'line-color': '#0c3157', 'line-width': 1 }),
  vl('road-minor', 'line', 'transportation', { 'line-color': '#1c2b45', 'line-width': 0.6 }, { minzoom: 9, filter: ['in', 'class', 'secondary', 'tertiary', 'minor'] }),
  vl('road-major', 'line', 'transportation', { 'line-color': '#2d4466', 'line-width': 1.2 }, { filter: ['in', 'class', 'motorway', 'trunk', 'primary'] }),
  vl('border', 'line', 'boundary', { 'line-color': '#5a7aa8', 'line-width': 1, 'line-dasharray': [3, 2], 'line-opacity': 0.7 }, { filter: ['<=', 'admin_level', 4] }),
  ...ESRI_STYLE.layers.filter(l => l.id.startsWith('pl-')) ] };
const THEMES = { dark: 'Темна', black: 'Чорна', blue: 'Синя', light: 'Світла' };
const BASES = { night: 'Нічна (CARTO)', esri: 'Супутник (Esri)', sat: 'Супутник (MapTiler)', dark: 'Темна карта', light: 'Світла карта' };
const store = (k, v) => { try { if (v === undefined) return localStorage.getItem(k); localStorage.setItem(k, v); } catch (e) { return null; } };
let theme = store('theme') in THEMES ? store('theme') : 'dark';
let base = store('base2') in BASES ? store('base2') : 'night';
document.documentElement.dataset.theme = theme;
document.body.classList.toggle('esri-mode', base === 'esri' || base === 'night');
const styleFor = b => b === 'night' ? NIGHT_STYLE : b === 'sat' ? maptilersdk.MapStyle.HYBRID : b === 'dark' ? maptilersdk.MapStyle.STREETS.DARK
                    : b === 'light' ? maptilersdk.MapStyle.STREETS.LIGHT : ESRI_STYLE;

const map = new maptilersdk.Map({
  container: 'map',
  style: styleFor(base),
  center: [32.6, 47.0],
  zoom: 7.3,
  minZoom: 6.5,
  maxBounds: [[29.6, 45.4], [36.0, 48.8]],
  navigationControl: false,
  geolocateControl: false
});
const maskColor = () => getComputedStyle(document.documentElement).getPropertyValue('--mask').trim() || '#0a0d11';

const TTL = 30 * 60;
const META = {
  shahed:  { label: 'Шахеди', tag: 'o', cls: '' },
  jet:     { label: 'Реактивні', tag: 'o', cls: '' },
  molniya: { label: 'Молнії', tag: 'a', cls: 'amber' },
  missile: { label: 'Ракети', tag: 'r', cls: 'red' },
  kab:     { label: 'КАБ',    tag: 'r', cls: 'red' },
  drone:   { label: 'БпЛА',   tag: 'a', cls: 'amber' }
};
const $ = id => document.getElementById(id);
const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
// куди «дивиться» значок без повороту (градуси від півночі). Якщо картинка шахеда на мапі
// дивиться не вгору — поміняй 0 на потрібний кут. 🚀 за замовчуванням летить на північний схід (45°).
const ROT = { shahed: 0, jet: 0, missile: 45 };
const iconHTML = (e, hd) => {
  const inner = (e.type === 'shahed' || e.type === 'jet') ? droneSvg(e.type) : esc(e.icon);
  if (hd == null || !(e.type in ROT)) return inner;
  return `<span style="display:inline-block;line-height:1;transform:rotate(${Math.round(hd - ROT[e.type])}deg)">${inner}</span>`;
};
const COMPASS = ['північ','північний схід','схід','південний схід','південь','південний захід','захід','північний захід'];
const compass = d => COMPASS[Math.round(d / 45) % 8];
const bearing = (a, b) => { const r = Math.PI / 180, dl = (b.lon - a.lon) * r;
  const y = Math.sin(dl) * Math.cos(b.lat * r), x = Math.cos(a.lat * r) * Math.sin(b.lat * r) - Math.sin(a.lat * r) * Math.cos(b.lat * r) * Math.cos(dl);
  return (Math.atan2(y, x) / r + 360) % 360; };
const circle = (lat, lon, km) => { const pts = []; for (let i = 0; i <= 64; i++) { const a = i / 64 * 2 * Math.PI;
  pts.push([lon + km / 111.32 / Math.cos(lat * Math.PI / 180) * Math.sin(a), lat + km / 110.57 * Math.cos(a)]); } return pts; };

let data = [], markers = [], zones = [], zoneMarkers = [], filter = 'all', query = '';

// фільтри-чіпи
[['all','Усі'],['shahed','Шахеди'],['jet','Реактивні'],['molniya','Молнії'],['missile','Ракети'],['kab','КАБ'],['drone','БпЛА']].forEach(([k, t]) => {
  const b = document.createElement('button');
  b.className = 'chip' + (k === 'all' ? ' on' : ''); b.textContent = t;
  b.onclick = () => { filter = k; document.querySelectorAll('.chip').forEach(x => x.classList.remove('on')); b.classList.add('on'); render(); };
  $('chips').appendChild(b);
});
$('q').oninput = ev => { query = ev.target.value.trim().toLowerCase(); render(); };

// кнопки
$('zi').onclick = () => map.zoomIn();
$('zo').onclick = () => map.zoomOut();
const fit = () => map.fitBounds([[30.2, 45.75], [35.3, 48.25]], { padding: 20 });
$('fit').onclick = fit;
$('fold').onclick = () => { $('feed').classList.toggle('hide'); $('fold').textContent = $('feed').classList.contains('hide') ? '‹' : '›'; setTimeout(() => map.resize(), 50); };
$('nmap').onclick = () => { $('feed').classList.add('hide'); $('nmap').classList.add('on'); $('nfeed').classList.remove('on'); map.resize(); };
$('nfeed').onclick = () => { $('feed').classList.remove('hide'); $('nfeed').classList.add('on'); $('nmap').classList.remove('on'); map.resize(); };

function openOnMap(e) {
  if (e.lat == null) return;
  map.flyTo({ center: [e.lon, e.lat], zoom: 10, duration: 800 });
  new maptilersdk.Popup({ offset: 20 }).setLngLat([e.lon, e.lat])
    .setHTML(`<b>${esc(e.city)}</b><br>${esc(e.text)}`).addTo(map);
}


// ---- плавний політ значка: маркери постійні, між оновленнями летять до нової точки ----
// реальні крейсерські швидкості, км/год (Герань-2 ~180, реактивний Герань-3 ~550, Молнія ~90, крилата ракета ~850, КАБ ~650)
const SPEEDS = { shahed: 180, jet: 550, molniya: 90, missile: 850, kab: 650, drone: 110 };
const SIM = 1;  // 1 = реальний час; 0.3 = у 3 рази повільніше (для наочності)
const spdOf = t => (SPEEDS[t] || 110) * SIM;
const headMk = new Map(); let headSeq = 0, rafId = 0;
// точка на km кілометрів від (lat,lon) у бік азимута brg (0=північ, 90=схід)
const offsetPt = (lat, lon, km, brg) => { const r = Math.PI / 180, b = brg * r, d = km / 111.2;
  return { lat: lat + d * Math.cos(b), lon: lon + d * Math.sin(b) / Math.cos(lat * r) }; };
const distKm = (a, b) => { const r = Math.PI / 180, dLa = (b.lat - a.lat) * r, dLo = (b.lon - a.lon) * r;
  const h = Math.sin(dLa / 2) ** 2 + Math.cos(a.lat * r) * Math.cos(b.lat * r) * Math.sin(dLo / 2) ** 2;
  return 12742 * Math.asin(Math.sqrt(h)); };
function setRot(m, hd, type) {
  if (hd == null || !(type in ROT)) { m.rotEl.style.transform = ''; return; }
  const target = hd - ROT[type];
  if (m.rot == null) m.rot = target;
  else m.rot += (((target - m.rot) % 360) + 540) % 360 - 180;  // крутимось найкоротшим шляхом
  m.rotEl.style.transform = `rotate(${m.rot}deg)`;
}
function makeHead(e, from) {
  const el = document.createElement('div'); el.className = 'mk'; el.style.zIndex = 5;
  const rotEl = document.createElement('span');
  rotEl.style.cssText = 'display:inline-block;line-height:1;transition:transform 1.5s ease-in-out';
  const ageEl = document.createElement('span'); ageEl.className = 'age';
  const tgEl = document.createElement('span'); tgEl.className = 'tg';
  const cntEl = document.createElement('span'); cntEl.className = 'cnt';
  el.append(rotEl, ageEl, cntEl, tgEl);
  const cs = (CS[e.type] || 'БПЛ') + '-' + String((callN[e.type] = (callN[e.type] || 0) + 1)).padStart(2, '0');
  const m = { id: ++headSeq, cs, el, rotEl, ageEl, cntEl, tgEl, e, type: e.type, key: '', chains: new Set(), iconKey: null,
    rot: null, heading: null, pos: { lat: from.lat, lon: from.lon }, from: null, to: null, t0: 0, dur: 0, ghost: false };
  el.onclick = ev => { ev.stopPropagation(); openOnMap(m.e); };
  m.marker = new maptilersdk.Marker({ element: el }).setLngLat([from.lon, from.lat]).addTo(map);
  return m;
}
function flyTo(m, tgt) {
  if (m.to && Math.abs(m.to.lat - tgt.lat) < 1e-6 && Math.abs(m.to.lon - tgt.lon) < 1e-6) return;
  const cur = m.pos, d = distKm(cur, tgt);
  m.from = { lat: cur.lat, lon: cur.lon }; m.to = { lat: tgt.lat, lon: tgt.lon };
  m.t0 = performance.now();
  m.dur = d < 0.05 ? 0 : Math.min(1800, Math.max(1.5, d / spdOf(m.type) * 3600)) * 1000;
  m.heading = d < 0.05 ? m.heading : bearing(cur, tgt);
  startLoop();
}
function tick(now) {
  rafId = 0; let busy = false;
  headMk.forEach(m => {
    if (!m.to) return;
    const k = m.dur ? Math.max(0, Math.min(1, (now - m.t0) / m.dur)) : 1;
    m.pos = { lat: m.from.lat + (m.to.lat - m.from.lat) * k, lon: m.from.lon + (m.to.lon - m.from.lon) * k };
    m.marker.setLngLat([m.pos.lon, m.pos.lat]);
    if (k < 1) busy = true;
    else if (m.ghost) { m.marker.remove(); headMk.delete(m.id); }
  });
  if (busy) rafId = requestAnimationFrame(tick);
}
function startLoop() { if (!rafId) rafId = requestAnimationFrame(tick); }
const overlap = (a, b) => { for (const c of a) if (b.has(c)) return true; return false; };
function syncHeads(heads, now) {
  const groups = [...heads.entries()].map(([key, g]) => ({ key, g }));
  const olds = [...headMk.values()], claimed = new Map(), taken = new Set();
  groups.forEach(({ key }) => { const o = olds.find(m => !m.ghost && !taken.has(m) && m.key === key); if (o) { claimed.set(key, o); taken.add(o); } });
  groups.forEach(({ key, g }) => { if (claimed.has(key)) return;
    const o = olds.find(m => !m.ghost && !taken.has(m) && m.type === g.newest.type && overlap(g.chains, m.chains));
    if (o) { claimed.set(key, o); taken.add(o); } });
  groups.forEach(({ key, g }) => { if (claimed.has(key)) return;
    const lim = Math.max(30, spdOf(g.newest.type) * 0.25); let best = null, bd = Infinity;
    olds.forEach(m => { if (m.ghost || taken.has(m) || m.type !== g.newest.type) return;
      const d = distKm(m.to || m.pos, g.newest); if (d <= lim && d < bd) { bd = d; best = m; } });
    if (best) { claimed.set(key, best); taken.add(best); } });
  // старі маркери без пари: або долітають до цілі, з якою злились, або зникають
  olds.forEach(m => {
    if (taken.has(m)) return;
    if (m.ghost && m.to && performance.now() - m.t0 < m.dur) return;
    const tg = groups.find(({ g }) => g.newest.type === m.type && overlap(g.chains, m.chains));
    if (tg && !m.ghost) {
      m.ghost = true; m.chains = new Set(); m.ageEl.style.display = 'none'; m.cntEl.style.display = 'none'; m.tgEl.style.display = 'none';
      flyTo(m, { lat: tg.g.newest.lat, lon: tg.g.newest.lon });
      if (!m.dur) { m.marker.remove(); headMk.delete(m.id); }
    } else { m.marker.remove(); headMk.delete(m.id); }
  });
  [...groups].sort((x, y) => (x.g.start ?? 0) - (y.g.start ?? 0)).forEach(({ key, g }) => {   // нові маркери нумеруються від найстарішої цілі
    const e = g.newest, tgt = { lat: e.lat, lon: e.lon };
    let m = claimed.get(key);
    if (!m) {  // нова ціль; якщо відділилась від існуючої — вилітає з її місця
      const src = olds.find(o => o.type === e.type && overlap(g.chains, o.chains));
      const fresh = (now - e.ts) < 600, st = src ? src.pos : (g.prev && fresh ? g.prev : tgt);
      m = makeHead(e, st);
      if (src) m.rot = src.rot;
      headMk.set(m.id, m);
    }
    m.key = key; m.type = e.type; m.chains = g.chains; m.e = e;
    flyTo(m, tgt);
    const ik = e.type + '|' + e.icon;
    if (m.iconKey !== ik) { m.iconKey = ik; m.rotEl.innerHTML = (e.type === 'shahed' || e.type === 'jet') ? droneSvg(e.type) : esc(e.icon); }
    setRot(m, g.heading ?? m.heading, e.type);
    m.ageEl.style.display = ''; m.ageEl.textContent = Math.max(1, Math.round((now - e.ts) / 60)) + ' хв';
    m.cntEl.style.display = g.count > 1 ? '' : 'none'; m.cntEl.textContent = '×' + g.count;
    m.tgEl.style.display = ''; m.tgEl.textContent = m.cs + ' · ' + (SPEEDS[e.type] || 110) + ' км/г';
    m.el.style.opacity = Math.max(0.35, 1 - (now - e.ts) / TTL);
  });
  if (!headMk.size) for (const k in callN) delete callN[k];
}


// ---- ДСК-інтерфейс: радар, трекі, рівень загрози, годинники ----
const BASE = { lat: 47.079, lon: 32.810 };  // Снігурівка — центр радара
const CS = { shahed: 'ШХД', jet: 'РШД', molniya: 'МЛН', missile: 'РКТ', kab: 'КАБ', drone: 'БПЛ' };
const callN = {};
const az = d => String(Math.round(d) % 360).padStart(3, '0');
let lastOk = Date.now();
function renderHud() {
  const rows = [...headMk.values()].filter(m => !m.ghost).map(m => {
    const d = distKm(m.pos, BASE), sp = SPEEDS[m.type] || 110;
    const as = assess(m, d, sp); return { m, d, sp, as, eta: as.eta, hd: m.heading ?? m.e.heading, crit: d < 30 && as.k !== 'ВІД' };
  }).sort((a, b) => a.d - b.d);
  $('trk').innerHTML = '<div class="tr th"><b>ПОЗИВ</b><span>ШВИДК.</span><span>КУРС</span><span>ДО БАЗИ</span><span>ETA</span></div>' +
    (rows.length ? rows.map(r => `<div class="tr${r.crit ? ' crit' : ''}"><b>${r.m.cs}</b><span>${esc(r.m.e.icon)} ${r.sp}</span><span>${r.hd == null ? '---' : az(r.hd) + '°'}</span><span>${Math.round(r.d)} км</span><span>${!isFinite(r.eta) ? '—' : r.eta < 1 ? '<1' : Math.round(r.eta)} хв</span></div>`).join('')
      : '<div class="tr none">ТРЕКІВ НЕМАЄ · ПРОСТІР ЧИСТИЙ</div>');
  $('blips').innerHTML = rows.map(r => { const b = bearing(BASE, r.m.pos) * Math.PI / 180, k = Math.min(r.d, 100) / 100 * 46;
    return `<i class="${r.crit ? 'crit' : ''}" style="left:${50 + k * Math.sin(b)}%;top:${50 - k * Math.cos(b)}%"></i>`; }).join('');
  const near = rows.find(r => r.as.k !== 'ВІД') || rows[0], hasZone = zones.length > 0;
  const ed = rows.length ? Math.min(...rows.map(r => r.as.off == null || r.as.off < 60 ? r.d : r.d * 1.8)) : 0;
  let lvl = !rows.length ? 1 : ed < 15 ? 5 : ed < 35 ? 4 : ed < 70 ? 3 : 2;
  if (hasZone) lvl = Math.max(lvl, 4);
  const L = [['', '', ''], ['НИЗЬКИЙ', '#22c55e'], ['ЗАГАЛЬНИЙ', '#a3e635'], ['ПІДВИЩЕНИЙ', '#ffd500'], ['ВИСОКИЙ', '#f97316'], ['КРИТИЧНИЙ', '#ff3b30']][lvl];
  $('thrL').textContent = L[0]; $('thrL').style.color = L[1];
  $('thrBars').style.setProperty('--c', L[1]);
  [...$('thrBars').children].forEach((x, i) => x.className = i < lvl ? 'on' : '');
  $('hudR').classList.toggle('alarm', lvl >= 4);
  smart(rows, near, lvl);
  window.HS = { rows, near, lvl };
  $('kN').textContent = rows.length;
  $('kD').textContent = near ? Math.round(near.d) + ' км' : '—';
  $('kE').textContent = near && isFinite(near.eta) ? (near.eta < 1 ? '<1 хв' : Math.round(near.eta) + ' хв') : '—';
  const ago = (Date.now() - lastOk) / 1000, ok = ago < 15;
  $('kL').textContent = ok ? '● ЗВ’ЯЗОК' : '✕ ВТРАЧЕНО'; $('kL').className = ok ? 'ok' : 'bad';
  $('kU').textContent = Math.max(0, 5 - Math.floor(ago)) + ' с';
  const n = new Date();
  $('kT').textContent = n.toLocaleTimeString('uk', { timeZone: 'Europe/Kyiv', hour12: false });
  $('kZ').textContent = n.toISOString().slice(11, 19) + 'Z';
}
const dest = (a, hd, km) => { const r = Math.PI / 180, d = km / 6371, b = hd * r, la = a.lat * r, lo = a.lon * r;
  const la2 = Math.asin(Math.sin(la) * Math.cos(d) + Math.cos(la) * Math.sin(d) * Math.cos(b));
  return { lat: la2 / r, lon: (lo + Math.atan2(Math.sin(b) * Math.sin(d) * Math.cos(la), Math.cos(d) - Math.sin(la) * Math.sin(la2))) / r }; };
// чи летить ціль НА базу: кут між курсом і напрямком на базу, промах повз, ETA за швидкістю зближення
const assess = (m, d, sp) => { const hd = m.heading ?? m.e.heading; if (hd == null) return { k: '?', off: null, miss: 0, eta: d / sp * 60 };
  const off = Math.abs(((bearing(m.pos, BASE) - hd + 540) % 360) - 180), c = Math.cos(off * Math.PI / 180);
  return { off, miss: d * Math.sin(Math.min(off, 90) * Math.PI / 180), k: off < 25 ? 'НА БАЗУ' : off < 60 ? 'ПОБЛИЗУ' : off < 100 ? 'ПОВЗ' : 'ВІД', eta: c > 0.2 ? d / (sp * c) * 60 : Infinity }; };
let lastLvl = 1, follow = false, snd = store('snd') !== '0', actx;
function beep() { if (!snd) return; try { actx = actx || new AudioContext(); [0, .25].forEach(t => { const o = actx.createOscillator(), g = actx.createGain(), T = actx.currentTime + t;
  o.frequency.value = 880; g.gain.setValueAtTime(.0001, T); g.gain.exponentialRampToValueAtTime(.15, T + .02); g.gain.exponentialRampToValueAtTime(.0001, T + .2); o.connect(g).connect(actx.destination); o.start(T); o.stop(T + .22); }); } catch (e) {} }
function smart(rows, near, lvl) {
  if (lvl >= 4 && lastLvl < 4) beep(); lastLvl = lvl;
  $('kV').textContent = !near ? '—' : near.as.k === 'НА БАЗУ' ? 'НА СНІГУРІВКУ' : near.as.k === 'ВІД' ? 'ВІД БАЗИ' : near.as.off == null ? 'КУРС НЕВІДОМИЙ' : 'ПОВЗ · ' + Math.round(near.as.miss) + ' км';
  const fc = rows.filter(r => r.hd != null).map(r => { const p = r.m.pos, L = Math.max(25, Math.min(90, r.d * 1.1));
    return { type: 'Feature', properties: {}, geometry: { type: 'Polygon', coordinates: [[[p.lon, p.lat], ...[-9, -3, 3, 9].map(a => { const q = dest(p, r.hd + a, L); return [q.lon, q.lat]; }), [p.lon, p.lat]]] } }; });
  try { const s = map.getSource('fc'); if (s) s.setData({ type: 'FeatureCollection', features: fc }); } catch (e) {}
  if (follow && near) map.easeTo({ center: [near.m.pos.lon, near.m.pos.lat], duration: 900 });
}
$('fol').onclick = () => { follow = !follow; $('fol').classList.toggle('act', follow); };
$('snd').onclick = () => { snd = !snd; store('snd', snd ? '1' : '0'); $('snd').textContent = snd ? '🔔' : '🔕'; beep(); };
$('snd').textContent = snd ? '🔔' : '🔕';
setInterval(renderHud, 500);
map.on('mousemove', e => { $('cur').textContent = 'КУРСОР ' + e.lngLat.lat.toFixed(4) + '°N ' + e.lngLat.lng.toFixed(4) + '°E · Z' + map.getZoom().toFixed(1); });

function render() {
  const now = Date.now() / 1000;
  const list = data.filter(e => (filter === 'all' || e.type === filter) &&
    (!query || (e.city + ' ' + e.text).toLowerCase().includes(query)))
    .sort((a, b) => b.ts - a.ts);

  // стрічка
  const box = $('list'); box.innerHTML = '';
  const feed = list.filter(e => !e.syn);
  if (!feed.length) box.innerHTML = '<div class="empty">Подій поки немає</div>';
  feed.forEach(e => {
    const m = META[e.type] || META.drone;
    const min = Math.max(1, Math.round((now - e.ts) / 60));
    const src = e.src || 'Telegram';
    const d = document.createElement('div');
    d.className = 'card ' + m.cls;
    d.innerHTML = `<div class="ch"><div class="av">${esc(src.slice(0, 2).toUpperCase())}</div>
      <div class="src">${esc(src)}</div>
      <div class="tm">${new Date(e.ts * 1000).toLocaleTimeString('uk', { hour: '2-digit', minute: '2-digit' })} · ${min} хв</div></div>
      <div class="tags"><span class="tag ${m.tag}">Загроза</span><span class="tag g">${m.label}${e.count > 1 ? " ×" + e.count : ""}</span>${e.launch ? '<span class="tag r">Пуск</span>' : ""}</div>
      <div class="city">${esc(e.icon)} ${esc(e.city)}${e.heading != null ? ' · курс: ' + compass(e.heading) : ''}</div>
      <div class="body">${esc(e.text)}</div>`;
    d.onclick = () => openOnMap(e);
    box.appendChild(d);
  });
  $('cnt').textContent = feed.length + ' подій';

  // статус зверху
  const st = $('status');
  const total = chainsOf(data).reduce((a, e) => a + (e.count || 1), 0);
  if (data.length || zones.length) {
    st.classList.add('alert');
    $('stxt').textContent = [zones.length ? zones.map(z => (z.label || 'Тривога').toUpperCase() + ': ' + z.name).join(' · ') : '', data.length ? 'Загроз зараз: ' + total : ''].filter(Boolean).join(' · ');
  }
  else { st.classList.remove('alert'); $('stxt').textContent = 'Наразі без загроз'; }

  renderSide();

  // мітки на мапі
  markers.forEach(x => x.remove()); markers = [];
  // ланцюжок = одна ціль: останню точку малюємо значком, попередні — точками зі слідом і хвилинами
  const chains = new Map();
  list.forEach(e => {
    if (e.lat == null) return;
    const k = e.chain || e.mid || (e.ts + e.city);
    if (!chains.has(k)) chains.set(k, []);
    chains.get(k).push(e);
  });
  const heads = new Map(), lines = [];
  chains.forEach((pts, ck) => {
    pts.sort((a, b) => a.ts - b.ts);
    const main = pts.filter(p => !p.alt);
    const seq = main.length ? main : pts;
    const head = seq[seq.length - 1];
    const trail = seq.slice(-6);
    if (trail.length > 1) lines.push({ type: 'Feature', properties: {}, geometry: { type: 'LineString', coordinates: trail.map(p => [p.lon, p.lat]) } });
    trail.slice(0, -1).forEach(p => {
      if (p.lat === head.lat && p.lon === head.lon) return;
      const d = document.createElement('div'); d.className = 'td';
      d.innerHTML = `<span>${Math.max(1, Math.round((now - p.ts) / 60))} хв</span>`;
      markers.push(new maptilersdk.Marker({ element: d }).setLngLat([p.lon, p.lat]).addTo(map));
    });
    pts.filter(p => p.alt).forEach(p => {  // запасні напрямки ("Поляну/Явкине") — тьмяні точки
      const d = document.createElement('div'); d.className = 'td alt'; d.title = p.city;
      d.innerHTML = `<span>${esc(p.city)}?</span>`;
      markers.push(new maptilersdk.Marker({ element: d }).setLngLat([p.lon, p.lat]).addTo(map));
    });
    // курс: явно з тексту ("прямує на північ"), інакше — напрямок від попередньої точки до нової
    const prev = [...seq].reverse().find(p => p.lat !== head.lat || p.lon !== head.lon);
    const hd = head.heading != null ? head.heading : (prev ? bearing(prev, head) : null);
    const key = head.city + '|' + head.type, g = heads.get(key) || { newest: head, count: 0, heading: hd, chains: new Set(), prev: prev || null };
    g.chains.add(ck);
    g.start = Math.min(g.start ?? Infinity, pts[0].ts);   // коли цілі з'явились: за цим порядком даємо позивні РШД-01, РШД-02…
    g.count += (head.count || 1);
    if (head.ts > g.newest.ts) { g.newest = head; g.heading = hd; g.prev = prev || null; }
    heads.set(key, g);
  });
  if (map.getSource('trail')) map.getSource('trail').setData({ type: 'FeatureCollection', features: lines });
  syncHeads(heads, now);
  drawZones();
}

// червона зона тривоги навколо міста (ракетна небезпека / повітряна тривога)
function drawZones() {
  const s = map.getSource('zones');
  if (s) s.setData({ type: 'FeatureCollection', features: zones.map(z => ({ type: 'Feature', properties: {},
    geometry: { type: 'Polygon', coordinates: [circle(z.lat, z.lon, z.radius || 7)] } })) });
  zoneMarkers.forEach(m => m.remove()); zoneMarkers = [];
  zones.forEach(z => {
    const el = document.createElement('div'); el.className = 'zl'; el.textContent = '🔴 ' + (z.label || 'Тривога') + ' · ' + z.name;
    zoneMarkers.push(new maptilersdk.Marker({ element: el, anchor: 'bottom', offset: [0, -30] }).setLngLat([z.lon, z.lat]).addTo(map));
  });
}

const uniqByMid = arr => { const m = new Map(); arr.forEach(e => { const k = e.mid || (e.ts + e.type + e.city); if (!m.has(k)) m.set(k, e); }); return [...m.values()]; };
const ICON_SMALL = { shahed: SHAHED_SMALL, jet: SHAHED_SMALL, molniya: '⚡', missile: '🚀', kab: '💣', drone: '🛸' };
// один ланцюжок відповідей у каналі = одна ціль; беремо її останню точку
const chainsOf = arr => { const m = new Map(); arr.forEach(e => { const k = e.chain || e.mid || (e.ts + e.city); const c = m.get(k); if (!c || e.ts > c.ts) m.set(k, e); }); return [...m.values()]; };

function renderSide() {
  const u = uniqByMid(data), now = Date.now() / 1000, ch = chainsOf(data);
  const sums = {}; Object.keys(META).forEach(k => sums[k] = 0);
  ch.forEach(e => { if (!e.nocourse) sums[e.type] = (sums[e.type] || 0) + (e.count || 1); });
  const nc = ch.filter(e => e.nocourse).reduce((a, e) => a + (e.count || 1), 0);
  $('cnts').innerHTML = Object.entries(sums).map(([k, v]) =>
    `<div class="cp ${v ? '' : 'z'}" title="${META[k].label}">${ICON_SMALL[k]}<b>${v}</b></div>`).join('');
  $('nc').textContent = nc ? `ще ${nc} без курсу` : '';

  const box = $('ll'); box.innerHTML = '';
  const rows = u.filter(e => e.nocourse || e.launch).sort((a, b) => b.ts - a.ts);
  if (!rows.length) box.innerHTML = '<div class="empty" style="padding:14px 4px;text-align:left">Пусків не зафіксовано</div>';
  rows.forEach(e => {
    const m = META[e.type] || META.drone, src = e.src || 'Telegram';
    const min = Math.max(1, Math.round((now - e.ts) / 60));
    const d = document.createElement('div'); d.className = 'card ' + m.cls;
    d.innerHTML = `<div class="ch"><div class="av">${esc(src.slice(0, 2).toUpperCase())}</div><div class="src">${esc(src)}</div>
      <div class="tm">${new Date(e.ts * 1000).toLocaleTimeString('uk', { hour: '2-digit', minute: '2-digit' })} · ${min} хв</div></div>
      <div class="tags"><span class="tag r">${e.launch ? 'Пуск' : 'Загроза'}</span><span class="tag g">${m.label}${e.count > 1 ? ' ×' + e.count : ''}</span></div>
      <div class="body">${esc(e.text)}</div>`;
    box.appendChild(d);
  });
}
setInterval(() => { $('stamp').textContent = 'станом на ' + new Date().toLocaleTimeString('uk'); }, 1000);

// ===== РОЗУМНИЙ РОЗБІР ПОВІДОМЛЕНЬ БЕЗ КООРДИНАТ =====
// Розуміє: «з Херсона на Миколаїв», «в районі Нової Одеси курсом на північ», «з південного сходу на Снігурівку»,
// «через Баштанку», «на Миколаївщину з півдня» тощо. Відмінки (Херсона/Херсону/Херсоні), укр. і рос. написання.
// Позиція орієнтовна: рахується вздовж маршруту за швидкістю цілі та часом від повідомлення.
const gz = (name, lat, lon, re, region) => ({ name, lat, lon, region: !!region, re: new RegExp(' (?:' + re + ')(?= )', 'g') });
const GAZ = [
  gz('Миколаїв', 46.975, 31.994, 'миколаї?є?в(?:а|у|і|ом)?|николаев(?:а|у|е|ом)?'),
  gz('Херсон', 46.636, 32.617, 'херсон(?:а|у|і|ом|е)?'),
  gz('Снігурівка', 47.079, 32.810, 'снігурівк(?:а|и|у|ою)|снігурівці|снегировк(?:а|и|у|е|ой)'),
  gz('Нова Одеса', 47.310, 31.791, 'нов(?:а|ої|ій|у|ою) одес(?:а|и|і|у|ою)|нов(?:ая|ой|ую) одесс(?:а|ы|е|у)'),
  gz('Вознесенськ', 47.568, 31.334, 'вознесенськ(?:а|у|ом|ові)?|вознесенск(?:а|у|е|ом)?'),
  gz('Первомайськ', 48.045, 30.850, 'первомайськ(?:а|у|ом|ові)?'),
  gz('Баштанка', 47.405, 32.437, 'баштанк(?:а|и|у|ою)|баштанці'),
  gz('Очаків', 46.608, 31.541, 'очаків(?:а|у|і|ом)?|очаков(?:а|у|е|ом)?'),
  gz('Південноукраїнськ', 47.820, 31.180, 'південноукраїнськ(?:а|у|ом)?|южноукраїнськ(?:а|у|ом)?'),
  gz('Нова Каховка', 46.754, 33.367, 'нов(?:а|ої|ій|у|ою) каховк(?:а|и|у|ою)|нов(?:ої|ій) каховці'),
  gz('Каховка', 46.810, 33.487, 'каховк(?:а|и|у|ою)|каховці'),
  gz('Берислав', 46.835, 33.427, 'берислав(?:а|у|і|ом)?'),
  gz('Олешки', 46.623, 33.090, 'олешк(?:и|ів|ам|ах)'),
  gz('Гола Пристань', 46.515, 32.510, 'гол(?:а|ої|ій|у|ою) пристан(?:ь|і|ю|ею)'),
  gz('Білозерка', 46.678, 32.432, 'білозерк(?:а|и|у|ою)|білозерці'),
  gz('Казанка', 47.841, 32.841, 'казанк(?:а|и|у|ою)|казанці'),
  gz('Новий Буг', 47.682, 32.527, 'нов(?:ий|ого|ому|им|ім) буг(?:а|у|ом|і)?'),
  gz('Березнегувате', 47.311, 32.851, 'березнегуват(?:е|ого|ому|им|ім)'),
  gz('Арбузинка', 47.887, 31.300, 'арбузинк(?:а|и|у|ою)|арбузинці'),
  gz('Врадіївка', 47.870, 30.630, 'врадіївк(?:а|и|у|ою)|врадіївці'),
  gz('Доманівка', 47.640, 31.390, 'доманівк(?:а|и|у|ою)|доманівці'),
  gz('Кривий Ріг', 47.911, 33.392, 'крив(?:ий|ого|ому|им|ім) р(?:іг|огу|огом|озі)'),
  gz('Новоукраїнка', 48.323, 31.524, 'новоукраїнк(?:а|и|у|ою|і)|новоукраинк(?:а|и|у|е|ой)'),
  gz('Одеса', 46.485, 30.723, 'одес(?:а|и|і|у|ою)|одесс(?:а|ы|е|у)'),
  gz('Скадовськ', 46.117, 32.912, 'скадовськ(?:а|у|ом)?'),
  // області (центр — лише орієнтир)
  Object.assign(gz('Миколаївщина', 47.25, 31.95, 'миколаївщин(?:а|и|у|і|ою)|миколаївськ[а-яіїєґ]* област[а-яіїєґ]*|николаевщин[а-я]*|николаевск[а-я]* област[а-я]*', true),
    {}),
  gz('Херсонщина', 46.65, 33.40, 'херсонщин(?:а|и|у|і|ою)|херсонськ[а-яіїєґ]* област[а-яіїєґ]*|херсонщин[а-я]*', true)
];
const CARD = '((?:півн|півд)[а-яіїєґ]*(?:[ -]+(?:сх|зах)[а-яіїєґ]*)?|сх[а-яіїєґ]*|зах[а-яіїєґ]*)';
const FROM_C = new RegExp('(?: з| зі| із| від)(?: боку)? ' + CARD + '(?= )');
const TO_C = new RegExp('(?: на| курсом на| курс на| в напрямку| у напрямку| в бік| напрямок| напрямку)(?: боку)? ' + CARD + '(?= )');
const SEA_RE = / (?:з|зі|із) (?:акваторії )?чорного моря| з боку моря/;
const dirOf = w => { const p = w.replace(/-/g, ' ').split(' '), a = p[0], b = p[1] || '';
  if (/^півн/.test(a)) return /^сх/.test(b) ? 45 : /^зах/.test(b) ? 315 : 0;
  if (/^півд/.test(a)) return /^сх/.test(b) ? 135 : /^зах/.test(b) ? 225 : 180;
  if (/^сх/.test(a)) return 90; if (/^зах/.test(a)) return 270; return null; };
const normTxt = t => ' ' + t.replace(/[’ʼ`]/g, "'").replace(/[,;.!?:()\n—–]+/g, ' , ').replace(/[^а-яіїєґa-z0-9', -]+/g, ' ').replace(/\s+/g, ' ') + ' ';
const FILL = /^(міста|місто|селища|селище|села|села|населеного)$/;
function roleOf(w) {
  const l = w[w.length - 1] || '', l2 = w[w.length - 2] || '';
  if (!l || l === ',') return 'near';
  if (/^(з|зі|із|від|из|от)$/.test(l)) return 'from';
  if (/^(боку|району|території|околиць|напрямку|напрямі|акваторії)$/.test(l) && /^(з|зі|із|від|из|от)$/.test(l2)) return 'from';
  if (/^(на|до|к)$/.test(l)) return 'to';
  if (/^(напрямку|напрямок|напрям|бік|сторону|курс|курсом|убік|напрямі)$/.test(l)) return 'to';
  if (/^(околиці|околицю|район)$/.test(l) && /^(на|до)$/.test(l2)) return 'to';
  if (/^(через|повз|над|поблизу|біля|районі|околицях|околиці|межах)$/.test(l)) return 'via';
  return 'near';
}
const pathLen = p => p.slice(1).reduce((a, q, i) => a + distKm(p[i], q), 0);
function along(path, km) {
  if (path.length < 2) return { lat: path[0].lat, lon: path[0].lon, hd: null };
  for (let i = 0; i < path.length - 1; i++) {
    const a = path[i], b = path[i + 1], d = distKm(a, b);
    if (km <= d || i === path.length - 2) { const k = d ? Math.max(0, Math.min(1, km / d)) : 1;
      return { lat: a.lat + (b.lat - a.lat) * k, lon: a.lon + (b.lon - a.lon) * k, hd: bearing(a, b) }; }
    km -= d;
  }
}
function parseCount(t) {
  let m = /(?:^|\s)(\d{1,2})\s*(?:х\s*)?(?:реактивн|бпла|шахед|ракет|каб)/.exec(t) || /[×x](\d{1,2})(?!\d)/.exec(t);
  if (m) return +m[1];
  if (/(?:^|\s)(?:два|дві|2)\s+(?:реактивн|бпла|шахед)/.test(t)) return 2;
  if (/(?:^|\s)три\s/.test(t)) return 3;
  return 0;
}
function parseRoute(t) {
  const s = normTxt(t), hits = [];
  GAZ.forEach(g => { g.re.lastIndex = 0; let m; while ((m = g.re.exec(s))) hits.push({ g, a: m.index + 1, b: m.index + m[0].length }); });
  hits.sort((x, y) => x.a - y.a || (y.b - y.a) - (x.b - x.a));
  const keep = []; let last = -1;
  hits.forEach(h => { if (h.a >= last) { keep.push(h); last = h.b; } });   // «Нова Одеса» перебиває «Одеса»
  keep.forEach(h => { const w = s.slice(0, h.a).trim().split(' '); while (w.length && FILL.test(w[w.length - 1])) w.pop(); h.role = roleOf(w.slice(-3)); });
  const pl = keep.filter(h => !h.g.region), rg = keep.filter(h => h.g.region);
  const reg = (rg.find(h => h.role === 'to') || rg[0] || {}).g;
  const fc = FROM_C.exec(s), tc = TO_C.exec(s);
  let fromB = fc ? dirOf(fc[1]) : (SEA_RE.test(s) ? 180 : null);
  const toB = tc ? dirOf(tc[1]) : null;
  let O = (pl.find(h => h.role === 'from') || {}).g;
  const D = ([...pl].reverse().find(h => h.role === 'to') || {}).g;
  const mid = pl.filter(h => h.role === 'via' || h.role === 'near').map(h => h.g);
  if (!O && mid.length && (D || toB != null)) O = mid.find(g => g !== D);
  const KH = GAZ.find(g => g.name === 'Херсон');
  const vias = mid.filter(g => g !== O && g !== D);
  let path = null;
  if (O && D) path = [O, ...vias.sort((a, b) => distKm(O, a) - distKm(O, b)), D];
  else if (D && fromB != null) path = [offsetPt(D.lat, D.lon, 60, fromB), D];
  else if (O && toB != null) path = [O, offsetPt(O.lat, O.lon, 60, toB)];
  else if (O && reg) path = [O, reg];
  else if (!O && !D && reg && fromB != null) {
    path = [offsetPt(reg.lat, reg.lon, 70, fromB), offsetPt(reg.lat, reg.lon, 25, fromB)];   // «на Миколаївщину з півдня»: входить в область з півдня, цілі ще не видно
  }
  else if (O) path = [O];
  const rf = rg.find(h => h.role === 'from'), rt = rg.find(h => h.role === 'to');
  if (!path && rf && rt && rf !== rt) path = [rf.g, rt.g];            // «з Херсонщини на Миколаївщину»
  if (!path && !D && mid.length) path = [mid[0]];                      // «в районі Баштанки» — без напрямку
  if (!path) return null;
  const label = [O, ...vias, D].filter(Boolean).map(g => g.name).join(' → ') || (reg && reg.name) || '';
  return { path, label, hd: path.length < 2 ? (toB != null ? toB : fromB != null ? (fromB + 180) % 360 : null) : null };
}
// «Ще реактивний», «ще один», «ще 2 бпла» — без місця в тексті: це ще одна ціль того ж напрямку, що й попереднє повідомлення
const MORE_RE = /^[\s,.!-]*(?:і |та |а |й )?(?:ще|еще|також|теж|так само)(?=[\s,.!-]|$)/;
function enrichEvents(arr) {
  const out = [], now = Date.now() / 1000, routed = new Set(), done = new Map();   // done: ключ повідомлення -> { e, r, head }
  const rememberHead = (k, e, r, head) => { if (head && head.lat != null) done.set(k, { e, r, head }); };
  arr = arr.slice().sort((a, b) => a.ts - b.ts);   // батьківське повідомлення має оброблятись раніше за відповідь
  arr.forEach(e => {
    const t = String(e.text || '').toLowerCase();
    if (/реактивн|геран[ьи]?[\s-]?3(?!\d)|\bрш[дд]\b/.test(t) && e.type !== 'jet') e = { ...e, type: 'jet' };   // реактивний БпЛА = РШД
    if (!e.count) { const c = parseCount(t); if (c > 1) e = { ...e, count: c }; }
    const r = parseRoute(t);
    const myKey = e.mid || e.ts;
    if (!r && e.lat == null && MORE_RE.test(t)) {
      // шукаємо «батька»: за chain/mid, інакше — найсвіжіше попереднє повідомлення того ж типу (до 30 хв)
      let par = (e.chain && done.get(e.chain)) || null;
      if (!par) { let best = null;
        done.forEach(v => { if (v.e.ts <= e.ts && e.ts - v.e.ts < 1800 && v.e.type === e.type && (!best || v.e.ts > best.e.ts)) best = v; });
        par = best; }
      if (par) {
        const base = par.head;
        let lat = base.lat, lon = base.lon, hd = base.heading;
        if (par.r && par.r.path.length > 1) {   // нова ціль летить тим самим шляхом, але стартує в момент цього повідомлення
          const L = pathLen(par.r.path), trav = Math.min(spdOf(e.type) * Math.max(0, now - e.ts) / 3600, L * 0.95);
          const p = along(par.r.path, trav); lat = p.lat; lon = p.lon; if (p.hd != null) hd = p.hd;
        }
        const c = e.count && e.count > 1 ? e.count : (parseCount(t) || 1);
        const ev = { ...e, count: c, chain: 'm:' + myKey, lat, lon, heading: hd, nocourse: false, approx: true, city: base.city, inherited: true };
        out.push(ev); rememberHead(myKey, e, par.r, ev);
        return;
      }
    }
    // координати від сервера лишаємо, лише якщо в тексті нема маршруту (звідки/куди); інакше маршрут з тексту головніший
    if (!r || (e.lat != null && r.path.length < 2)) { out.push(e); rememberHead(myKey, e, null, e); return; }
    const fromServer = e.lat != null;
    // сервер дає одне повідомлення кількома подіями (звідки/куди) — маршрут з тексту будуємо один раз
    const rk = 'r:' + (e.mid || e.ts);
    if (routed.has(rk)) return;
    routed.add(rk);
    const L = pathLen(r.path), trav = Math.min(spdOf(e.type) * Math.max(0, now - e.ts) / 3600, L * 0.95);
    const p = along(r.path, trav), hd = p.hd != null ? p.hd : r.hd;
    const ck = e.chain || e.mid || e.ts,   // той самий ланцюжок: відповіді («На Баштанку») продовжують слід, а не телепортують ціль
      city = fromServer ? r.label : (e.city || r.label);
    if (r.path.length > 1) out.push({ ...e, syn: true, chain: ck, mid: (e.mid || e.ts) + '_p', ts: e.ts - 120, lat: r.path[0].lat, lon: r.path[0].lon,
      heading: hd, launch: false, nocourse: false, city });
    const headEv = { ...e, chain: ck, lat: p.lat, lon: p.lon, heading: hd, nocourse: false, approx: true, city: city + ' (орієнт.)' };
    out.push(headEv); rememberHead(myKey, e, r, headEv);
  });
  return out;
}

async function load() {
  try { const _t = performance.now(); const _j = await (await fetch('/events')).json(); window.LAT = Math.round(performance.now() - _t); data = enrichEvents(_j); lastOk = Date.now(); } catch (err) { console.error(err); }
  try { zones = await (await fetch('/zones')).json(); } catch (err) { zones = []; }
  render();
}

function addOverlay() {
  // усе поза Миколаївською і Херсонською областями — закрите маскою
  if (!map.getSource('mask')) map.addSource('mask', { type: 'geojson', data: OBLAST_GEO.mask });
  if (!map.getLayer('mask-fill')) map.addLayer({ id: 'mask-fill', type: 'fill', source: 'mask', paint: { 'fill-color': maskColor(), 'fill-opacity': 0.8 } });
  if (!map.getSource('zones')) map.addSource('zones', { type: 'geojson', data: { type: 'FeatureCollection', features: [] } });
  if (!map.getLayer('zones-fill')) map.addLayer({ id: 'zones-fill', type: 'fill', source: 'zones', paint: { 'fill-color': '#ef4444', 'fill-opacity': 0.28 } });
  if (!map.getLayer('zones-line')) map.addLayer({ id: 'zones-line', type: 'line', source: 'zones', paint: { 'line-color': '#ef4444', 'line-width': 3 } });
  drawZones();
  if (!map.getSource('rings')) map.addSource('rings', { type: 'geojson', data: { type: 'FeatureCollection', features: [25, 50, 100].map(km =>
    ({ type: 'Feature', properties: {}, geometry: { type: 'LineString', coordinates: circle(47.079, 32.810, km) } })).concat([{ type: 'Feature', properties: {}, geometry: { type: 'Point', coordinates: [32.810, 47.079] } }]) } });
  if (!map.getLayer('rings')) map.addLayer({ id: 'rings', type: 'line', source: 'rings', filter: ['==', '$type', 'LineString'], paint: { 'line-color': '#38d8ff', 'line-width': 1, 'line-opacity': 0.55, 'line-dasharray': [1, 3] } });
  if (!map.getLayer('basept')) map.addLayer({ id: 'basept', type: 'circle', source: 'rings', filter: ['==', '$type', 'Point'], paint: { 'circle-radius': 5, 'circle-color': '#38d8ff', 'circle-stroke-color': '#0b3a7a', 'circle-stroke-width': 3 } });
  if (!map.getSource('trail')) map.addSource('trail', { type: 'geojson', data: { type: 'FeatureCollection', features: [] } });
  if (!map.getLayer('trail')) map.addLayer({ id: 'trail', type: 'line', source: 'trail', paint: { 'line-color': '#ffb020', 'line-width': 2, 'line-opacity': 0.9, 'line-dasharray': [2, 2] } });
  if (!map.getSource('fc')) map.addSource('fc', { type: 'geojson', data: { type: 'FeatureCollection', features: [] } });
  if (!map.getLayer('fc-fill')) map.addLayer({ id: 'fc-fill', type: 'fill', source: 'fc', paint: { 'fill-color': '#ffb020', 'fill-opacity': 0.14 } });
  if (!map.getLayer('fc-line')) map.addLayer({ id: 'fc-line', type: 'line', source: 'fc', paint: { 'line-color': '#ffb020', 'line-width': 1, 'line-opacity': 0.6 } });
  if (!map.getSource('oblast-lines')) map.addSource('oblast-lines', { type: 'geojson', data: OBLAST_GEO.lines });
  if (!map.getLayer('oblast-lines')) map.addLayer({ id: 'oblast-lines', type: 'line', source: 'oblast-lines',
    paint: { 'line-color': '#38d8ff', 'line-width': 1.6, 'line-opacity': 0.7 } });
}
map.on('style.load', () => {
  addOverlay();
  if (base !== 'esri' && base !== 'night') { try { map.setLanguage(maptilersdk.Language.UKRAINIAN); } catch (e) {} }
});
map.on('load', () => {
  map.fitBounds([[30.2, 45.75], [35.3, 48.25]], { padding: 20, duration: 0 });
  load(); setInterval(load, 5000);
});

// ---- налаштування: тема і підложка ----
function buildSettings() {
  const box = $('set'); box.innerHTML = '';
  const group = (title, items, cur, onPick) => {
    const h = document.createElement('h3'); h.textContent = title; box.appendChild(h);
    const g = document.createElement('div'); g.className = 'grp'; box.appendChild(g);
    Object.entries(items).forEach(([k, t]) => {
      const b = document.createElement('button'); b.className = 'chip' + (k === cur ? ' on' : ''); b.textContent = t;
      b.onclick = () => { onPick(k); buildSettings(); }; g.appendChild(b);
    });
  };
  group('Тема', THEMES, theme, t => {
    theme = t; document.documentElement.dataset.theme = t; store('theme', t);
    if (map.getLayer('mask-fill')) map.setPaintProperty('mask-fill', 'fill-color', maskColor());
  });
  group('Підложка мапи', BASES, base, b => {
    base = b; store('base2', b); document.body.classList.toggle('esri-mode', b === 'esri' || b === 'night'); map.setStyle(styleFor(b));
  });
}
buildSettings();
$('gear').onclick = () => $('set').classList.toggle('open');
map.on('click', () => $('set').classList.remove('open'));

// ===== ДСК v3: додаткові індикатори (кільця, телеметрія, стрічка зведень, радар на мапі) =====
(() => {
  const CIRC = 163.36, N = 48, T0 = Date.now();
  const LV = ['', '#2ee6a0', '#a3e635', '#ffd500', '#ff8a1f', '#ff3d57'];
  const H = { t: [], d: [], r: [] };
  const setG = (id, pct, col) => {
    const g = $(id); if (!g) return;
    pct = Math.max(0, Math.min(100, Math.round(pct)));
    g.style.setProperty('--c', col);
    g.querySelector('.fgc').style.strokeDashoffset = CIRC * (1 - pct / 100);
    g.querySelector('b').textContent = pct + '%';
  };
  const push = (a, v) => { a.push(v); while (a.length > N) a.shift(); };
  const spark = (id, arr, max) => {
    $(id).setAttribute('points', arr.map((v, i) => (i / (N - 1) * 120).toFixed(1) + ',' + (25 - Math.min(1, v / max) * 23).toFixed(1)).join(' '));
  };
  const recent = () => { const now = Date.now() / 1000; return data.filter(e => !e.syn && now - e.ts < 300).length; };

  // кільцеві індикатори, годинник сеансу, смуга синхронізації
  function ui() {
    const S = window.HS; if (!S) return;
    const { near, lvl } = S, ago = (Date.now() - lastOk) / 1000, ok = ago < 15;
    setG('g1', lvl * 20, LV[lvl]);
    const prox = near ? Math.max(0, 100 - Math.min(100, near.d)) : 0;
    setG('g2', prox, near && near.d < 35 ? LV[4] : '#38d8ff');
    setG('g3', ok ? Math.max(30, 100 - ago * 5) : 0, ok ? '#2ee6a0' : '#ff3d57');
    const lat = window.LAT != null ? window.LAT + ' мс' : '—';
    $('lat').textContent = lat; $('mxl').textContent = lat; $('mxp').textContent = data.length;
    $('sync').style.width = Math.min(100, ago / 5 * 100) + '%';
    const s = Math.floor((Date.now() - T0) / 1000);
    $('up').textContent = [s / 3600, s / 60 % 60, s % 60].map(v => String(Math.floor(v)).padStart(2, '0')).join(':');
    $('ft').textContent = S.rows.length;
    $('top').classList.toggle('alarm', lvl >= 4);
  }

  // спарклайни телеметрії
  function sample() {
    const S = window.HS; if (!S) return;
    const rec = recent();
    push(H.t, S.rows.length);
    push(H.d, S.near ? Math.max(0, 100 - Math.min(100, S.near.d)) : 0);
    push(H.r, rec);
    spark('sp1', H.t, Math.max(3, ...H.t)); spark('sp2', H.d, 100); spark('sp3', H.r, Math.max(5, ...H.r));
    $('tv1').textContent = S.rows.length;
    $('tv2').textContent = S.near ? Math.round(S.near.d) + ' км' : '—';
    $('tv3').textContent = rec;
  }

  // гістограма подій за останні 30 хвилин
  function eq() {
    const now = Date.now() / 1000, b = new Array(30).fill(0);
    data.forEach(e => { if (e.syn) return; const i = 29 - Math.floor((now - e.ts) / 60); if (i >= 0 && i < 30) b[i]++; });
    const mx = Math.max(1, ...b), el = $('eq');
    if (!el.children.length) el.innerHTML = '<i></i>'.repeat(30);
    [...el.children].forEach((x, i) => { x.style.height = (8 + b[i] / mx * 92) + '%'; x.className = b[i] ? 'on' : ''; });
  }

  // біжучий рядок з останніми повідомленнями (оновлюється лише коли змінився склад)
  let tkKey = '';
  function ticker() {
    const items = data.filter(e => !e.syn).sort((a, b) => b.ts - a.ts).slice(0, 8);
    const key = items.map(e => e.mid || e.ts).join('|') + '#' + zones.map(z => z.name).join(',');
    if (key === tkKey) return; tkKey = key;
    const parts = [];
    zones.forEach(z => parts.push('<span class="ti z">🔴 ' + esc(z.label || 'Тривога') + ' · ' + esc(z.name) + '</span>'));
    items.forEach(e => {
      const t = new Date(e.ts * 1000).toLocaleTimeString('uk', { hour: '2-digit', minute: '2-digit' });
      parts.push('<span class="ti"><b>' + t + '</b>' + esc(String(e.text || '').slice(0, 170)) + '</span>');
    });
    if (!parts.length) parts.push('<span class="ti ok">Повідомлень про загрози немає · простір чистий</span>');
    const h = parts.join(''), tk = $('tk');
    tk.innerHTML = h + h;
    tk.style.animationDuration = Math.max(30, h.length / 9) + 's';
  }

  // радарна розгортка навколо Снігурівки: розмір = 100 км у пікселях при поточному масштабі
  const swEl = document.createElement('div'); swEl.className = 'bsw'; swEl.innerHTML = '<div class="s"></div>';
  const swMk = new maptilersdk.Marker({ element: swEl, anchor: 'center' }).setLngLat([BASE.lon, BASE.lat]).addTo(map);
  const pinEl = document.createElement('div'); pinEl.className = 'bpin'; pinEl.innerHTML = '<span>СНІГУРІВКА</span>';
  new maptilersdk.Marker({ element: pinEl, anchor: 'center' }).setLngLat([BASE.lon, BASE.lat]).addTo(map);
  function sizeSweep() {
    try {
      const a = map.project([BASE.lon, BASE.lat]), q = dest(BASE, 90, 100), b = map.project([q.lon, q.lat]);
      const r = Math.hypot(b.x - a.x, b.y - a.y);
      swEl.style.display = r > 1600 ? 'none' : '';
      swEl.style.width = swEl.style.height = (2 * r) + 'px';
    } catch (e) {}
  }
  map.on('zoom', sizeSweep); map.on('load', sizeSweep); sizeSweep();

  setInterval(ui, 500); setInterval(sample, 3000); setInterval(eq, 5000); setInterval(ticker, 1500);
  setTimeout(() => { ui(); sample(); eq(); ticker(); }, 800);
})();
</script>
</body>
</html>
