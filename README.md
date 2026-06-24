<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TechSwap — Sell, Buy & Repair Tech</title>
<style>
  :root{
    --bg:#F4F5F7; --panel:#FFFFFF; --ink:#1A1A2E; --sub:#6B7280; --line:#E8EAF0;
    --brand:#EA1B25; --brand2:#C20F18; --lime:#16A34A; --chip:#FDECEC;
  }
  [data-theme="dark"]{
    --bg:#0E0F14; --panel:#191B22; --ink:#F3F4F6; --sub:#9CA3AF; --line:#262932;
    --brand:#FF3B43; --brand2:#FF6168; --lime:#34D399; --chip:#2A1416;
  }
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--ink);font-family:'Inter',system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
  button{font-family:inherit}
  a{color:inherit}
  .wrap{max-width:1180px;margin:0 auto;padding:0 20px}
  .btn{cursor:pointer;border:none;transition:transform .12s,box-shadow .2s,background .2s}
  .btn:hover{transform:translateY(-1px)}
  .cta{background:var(--brand);color:#fff;padding:10px 18px;border-radius:11px;font-weight:700;font-size:14px;display:inline-flex;align-items:center;gap:7px;box-shadow:0 6px 18px rgba(234,27,37,.27)}
  .ghost{background:transparent;border:1.5px solid var(--line);color:var(--ink);padding:9px 16px;border-radius:11px;font-weight:700;font-size:14px;display:inline-flex;align-items:center;gap:7px;cursor:pointer}
  .icon-btn{width:38px;height:38px;border-radius:10px;display:grid;place-items:center;background:var(--chip);color:var(--ink);position:relative;border:none;cursor:pointer}
  /* nav */
  header.nav{position:sticky;top:0;z-index:40;background:color-mix(in srgb,var(--panel) 95%,transparent);backdrop-filter:blur(12px);border-bottom:1px solid var(--line)}
  .nav-inner{display:flex;justify-content:space-between;align-items:center;padding:12px 20px;max-width:1180px;margin:0 auto}
  .logo{background:none;border:none;cursor:pointer;font-weight:800;font-size:22px;display:flex;align-items:center;gap:6px;letter-spacing:-.5px;color:var(--ink)}
  .navlink{background:none;border:none;cursor:pointer;padding:8px 12px;border-radius:9px;font-size:14px;font-weight:600;color:var(--sub)}
  .navlink.active{color:var(--brand);background:var(--chip)}
  .badge{position:absolute;top:-4px;right:-4px;background:var(--brand);color:#fff;font-size:11px;font-weight:700;min-width:18px;height:18px;border-radius:9px;display:grid;place-items:center;padding:0 4px}
  .avatar{width:30px;height:30px;border-radius:50%;background:var(--brand);color:#fff;display:grid;place-items:center;font-weight:800;font-size:14px}
  .acct-btn{display:inline-flex;align-items:center;gap:8px;padding:5px 10px 5px 5px;border-radius:999px;background:var(--chip);border:none;cursor:pointer;color:var(--ink)}
  .menu{position:absolute;top:52px;right:20px;background:var(--panel);border:1px solid var(--line);border-radius:12px;min-width:190px;box-shadow:0 16px 40px rgba(20,20,60,.18);overflow:hidden;z-index:50}
  .menu button{display:flex;align-items:center;gap:10px;padding:11px 14px;font-size:14px;font-weight:500;color:var(--ink);width:100%;background:none;border:none;cursor:pointer;text-align:left}
  .menu button:hover{background:var(--chip)}
  /* hero */
  .hero{background:linear-gradient(135deg,var(--brand),var(--brand2));padding:52px 20px 64px;text-align:center}
  .hero h1{color:#fff;font-size:40px;font-weight:800;letter-spacing:-1px;margin:0 0 10px;line-height:1.1}
  .hero p{color:rgba(255,255,255,.9);font-size:16px;max-width:560px;margin:0 auto 26px;line-height:1.5}
  .pillrow{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-bottom:18px}
  .pill{background:rgba(255,255,255,.18);color:#fff;font-size:12.5px;font-weight:600;padding:6px 12px;border-radius:999px}
  .bigsearch{display:flex;align-items:center;gap:12px;background:#fff;border-radius:14px;padding:8px 8px 8px 18px;max-width:620px;margin:0 auto;box-shadow:0 12px 40px rgba(0,0,0,.18)}
  .bigsearch input{flex:1;border:none;outline:none;font-size:15.5px;color:#1A1A2E;background:none}
  .bigsearch button{background:var(--brand);color:#fff;padding:12px 26px;border-radius:10px;font-weight:700;font-size:15px;border:none;cursor:pointer}
  .quickrow{display:flex;gap:8px;justify-content:center;flex-wrap:wrap;margin-top:18px;align-items:center}
  .quick{color:#fff;font-size:13px;font-weight:600;padding:5px 12px;border-radius:999px;border:1px solid rgba(255,255,255,.4);background:none;cursor:pointer}
  /* category strip */
  .catstrip{background:var(--panel);border-radius:18px;padding:18px 12px;display:grid;grid-template-columns:repeat(8,1fr);gap:4px;box-shadow:0 10px 30px rgba(20,20,60,.10);border:1px solid var(--line);max-width:1100px;margin:0 auto}
  .catitem{display:flex;flex-direction:column;align-items:center;padding:10px 4px;border-radius:12px;color:var(--ink);background:none;border:none;cursor:pointer}
  .catitem:hover{background:var(--chip)}
  .caticon{width:46px;height:46px;border-radius:50%;background:var(--chip);color:var(--brand);display:grid;place-items:center;font-size:20px}
  .catitem span{font-size:11.5px;margin-top:7px;font-weight:600;text-align:center}
  /* action cards */
  .actions{display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px}
  .action{border-radius:18px;padding:24px 26px;min-height:96px;color:#fff;text-align:left;cursor:pointer;border:none;box-shadow:0 10px 30px rgba(20,20,60,.12)}
  .action .lbl{font-size:13px;opacity:.9;font-weight:600}
  .action .big{font-size:21px;font-weight:800;margin:4px 0 8px}
  .action .go{display:inline-flex;align-items:center;gap:6px;background:rgba(255,255,255,.22);padding:8px 16px;border-radius:10px;font-weight:700;font-size:14px}
  /* cards */
  .grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:14px;transition:transform .15s,box-shadow .2s,border-color .2s}
  .card:hover{transform:translateY(-3px);box-shadow:0 16px 40px rgba(20,20,60,.14);border-color:color-mix(in srgb,var(--brand) 40%,transparent)}
  .cardimg{height:130px;border-radius:12px;background:var(--chip);margin-bottom:12px;background-size:70%;background-position:center;background-repeat:no-repeat;position:relative}
  .offtag{position:absolute;top:8px;left:8px;background:var(--brand);color:#fff;font-size:11px;font-weight:700;padding:3px 8px;border-radius:7px}
  .gradepill{font-size:11px;font-weight:700;color:var(--brand);background:var(--chip);padding:4px 8px;border-radius:7px}
  .price{font-weight:800;font-size:17px}
  .mrp{color:var(--sub);text-decoration:line-through;font-size:13px}
  .chip{font-size:13px;font-weight:600;padding:9px 14px;border-radius:10px;border:1.5px solid var(--line);color:var(--ink);background:var(--panel);cursor:pointer}
  .chip.on{border-color:var(--brand);color:#fff;background:var(--brand)}
  .panel{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:24px}
  .select{width:100%;padding:11px 12px;border-radius:10px;border:1.5px solid var(--line);background:var(--panel);color:var(--ink);font-size:14px}
  .seg{display:inline-flex;background:var(--chip);border-radius:12px;padding:4px;margin-bottom:22px}
  .seg button{padding:9px 18px;border-radius:9px;font-weight:700;font-size:14px;color:var(--sub);background:none;border:none;cursor:pointer}
  .seg button.on{color:#fff;background:var(--brand)}
  .quote{position:sticky;top:90px;background:var(--brand);color:#fff}
  .repairrow{display:flex;justify-content:space-between;align-items:center;padding:13px 16px;border-radius:12px;border:1.5px solid var(--line);background:var(--panel);cursor:pointer;width:100%}
  .repairrow.on{border-color:var(--brand);background:var(--chip)}
  .field{margin-bottom:18px}
  .field label{display:block;font-size:13px;font-weight:600;margin-bottom:7px;color:var(--sub)}
  .toggle{display:flex;align-items:center;gap:8px;background:none;border:none;cursor:pointer;color:var(--ink)}
  .knob{width:38px;height:22px;border-radius:999px;background:var(--line);position:relative;transition:background .2s}
  .knob.on{background:var(--brand)}
  .knob i{position:absolute;top:2px;left:2px;width:18px;height:18px;border-radius:999px;background:#fff;transition:left .2s;box-shadow:0 1px 3px rgba(0,0,0,.3)}
  .knob.on i{left:18px}
  .sectionhead h2{margin:0;font-size:26px;letter-spacing:-.5px}
  .sectionhead p{color:var(--sub);margin:4px 0 0}
  .stats{background:var(--brand);border-radius:20px;padding:36px 24px;display:grid;grid-template-columns:repeat(4,1fr);gap:16px;color:#fff;text-align:center}
  .stats .n{font-size:32px;font-weight:800}
  .stats .l{font-size:13px;opacity:.85}
  .tradein{background:var(--panel);border:1px solid var(--line);border-radius:20px;padding:32px}
  .step{background:var(--bg);border-radius:14px;padding:20px;position:relative;border:1px solid var(--line)}
  .stepnum{position:absolute;top:16px;right:16px;width:26px;height:26px;border-radius:8px;background:var(--chip);color:var(--brand);font-weight:800;display:grid;place-items:center;font-size:13px}
  .quotecard{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:22px}
  details.faq{background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:16px 18px;margin-bottom:12px}
  details.faq summary{cursor:pointer;font-weight:600;font-size:16px}
  footer{border-top:1px solid var(--line);background:var(--panel);padding:44px 0 28px;margin-top:40px}
  .footgrid{display:grid;grid-template-columns:1.5fr 1fr 1fr 1fr;gap:28px}
  .footlink{display:block;color:var(--sub);font-size:14px;padding:5px 0;background:none;border:none;cursor:pointer;text-align:left}
  /* overlay/modal/drawer */
  .overlay{position:fixed;inset:0;background:rgba(8,10,20,.55);backdrop-filter:blur(3px);z-index:60;display:flex;justify-content:center;padding:20px;overflow-y:auto}
  .modal{background:var(--panel);border-radius:20px;padding:28px;max-width:760px;width:92vw;margin:auto;position:relative;max-height:88vh;overflow-y:auto}
  .drawer{position:fixed;top:0;right:0;width:min(420px,92vw);height:100%;background:var(--bg);padding:24px;overflow-y:auto;box-shadow:-20px 0 60px rgba(0,0,0,.3)}
  .cartrow{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid var(--line)}
  .authcard{background:var(--panel);border-radius:20px;padding:30px;max-width:400px;width:92vw;margin:auto;position:relative;box-shadow:0 24px 70px rgba(0,0,0,.35);height:fit-content}
  .authrow{display:flex;align-items:center;gap:10px;border:1.5px solid var(--line);border-radius:11px;padding:0 12px;margin-bottom:12px;background:var(--panel)}
  .authrow input{flex:1;border:none;outline:none;font-size:15px;color:var(--ink);padding:12px 0;background:none}
  .authrow .ic{color:var(--sub);font-size:15px}
  .authbtn{background:var(--brand);color:#fff;padding:13px;border-radius:11px;font-weight:700;font-size:15px;width:100%;border:none;cursor:pointer;margin-top:4px;box-shadow:0 6px 18px rgba(234,27,37,.27)}
  .autherr{color:var(--brand);font-size:13px;margin:2px 0 10px;font-weight:600}
  .authlinks{display:flex;justify-content:space-between;align-items:center;margin-top:16px;gap:8px;flex-wrap:wrap}
  .linkbtn{color:var(--brand);font-weight:700;font-size:13px;background:none;border:none;cursor:pointer}
  .codenote{background:var(--chip);color:var(--ink);border-radius:10px;padding:10px 14px;font-size:13px;margin-bottom:14px;border:1px dashed var(--brand)}
  .toast{position:fixed;bottom:26px;left:50%;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:12px 20px;border-radius:12px;font-weight:600;font-size:14px;z-index:80;box-shadow:0 10px 30px rgba(0,0,0,.3)}
  .statuspill{font-size:12px;font-weight:700;color:var(--lime);background:var(--chip);padding:5px 10px;border-radius:8px}
  /* ===== Volt Wave careers ===== */
  .vw-hero{position:relative;overflow:hidden;border-radius:24px;padding:48px 40px;color:#fff;background:radial-gradient(120% 140% at 0% 0%,#1b2a6b 0%,#0b1437 45%,#070b1f 100%)}
  .vw-grid-bg{position:absolute;inset:0;background-image:linear-gradient(rgba(120,160,255,.12) 1px,transparent 1px),linear-gradient(90deg,rgba(120,160,255,.12) 1px,transparent 1px);background-size:34px 34px;mask-image:radial-gradient(120% 100% at 50% 0%,#000 30%,transparent 80%);z-index:1}
  .vw-badge{display:inline-block;font-size:12px;font-weight:800;letter-spacing:1.5px;color:#bcd0ff;background:rgba(120,160,255,.14);border:1px solid rgba(120,160,255,.3);padding:7px 14px;border-radius:999px;margin-bottom:18px}
  .vw-title{font-size:clamp(30px,5vw,52px);font-weight:900;letter-spacing:-1.5px;margin:0 0 14px;background:linear-gradient(90deg,#fff,#9fc0ff);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
  .vw-lead{font-size:16px;line-height:1.7;max-width:680px;margin:0 0 14px;color:#d6def5}
  .vw-cta{background:linear-gradient(90deg,#3b6bff,#7c4dff);color:#fff;border:none;cursor:pointer;padding:13px 26px;border-radius:12px;font-weight:800;font-size:15px;box-shadow:0 10px 30px rgba(80,90,255,.4)}
  .vw-cta:hover{transform:translateY(-1px)}
  .vw-chips{display:flex;gap:8px;flex-wrap:wrap;margin-top:24px}
  .vw-chip{font-size:12px;font-weight:600;color:#cdd9ff;background:rgba(255,255,255,.06);border:1px solid rgba(160,180,255,.2);padding:6px 12px;border-radius:999px}
  .vw-sec{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:24px;margin-bottom:14px;position:relative}
  .vw-secnum{position:absolute;top:20px;right:20px;width:34px;height:34px;border-radius:10px;background:linear-gradient(90deg,#3b6bff,#7c4dff);color:#fff;font-weight:800;display:grid;place-items:center;font-size:15px}
  .vw-h3{margin:0 0 14px;font-size:18px;font-weight:800;padding-right:44px}
  .vw-fields{display:grid;grid-template-columns:1fr 1fr;gap:10px 22px}
  .vw-field{display:flex;align-items:center;gap:10px;font-size:14px;color:var(--ink);padding:6px 0}
  .vw-dot{width:7px;height:7px;border-radius:50%;background:linear-gradient(90deg,#3b6bff,#7c4dff);flex-shrink:0}
  .vw-tags{display:flex;gap:8px;flex-wrap:wrap}
  .vw-tag{font-size:13px;font-weight:600;color:var(--ink);background:var(--chip);border:1px solid var(--line);padding:8px 14px;border-radius:10px}
  .vw-note{color:var(--sub);font-size:13.5px;margin:0 0 12px}
  .vw-apply{display:flex;justify-content:space-between;align-items:center;gap:18px;flex-wrap:wrap;background:linear-gradient(120deg,rgba(59,107,255,.08),rgba(124,77,255,.08));border:1px solid var(--line);border-radius:16px;padding:24px;margin:18px 0}
  .vw-close{text-align:center;border:1px dashed var(--line);border-radius:16px;padding:22px;color:var(--ink)}
  @media(max-width:560px){ .vw-fields{grid-template-columns:1fr} .vw-hero{padding:34px 22px} }
  .hide-sm{}
  @media(max-width:900px){ .grid{grid-template-columns:1fr 1fr} .actions{grid-template-columns:1fr} .footgrid{grid-template-columns:1fr 1fr} .catstrip{grid-template-columns:repeat(4,1fr)} .twocol{grid-template-columns:1fr!important} .hide-sm{display:none!important} .adminstats{grid-template-columns:repeat(3,1fr)!important} }
  @media(max-width:560px){ .grid{grid-template-columns:1fr} .catstrip{grid-template-columns:repeat(3,1fr)} .hero h1{font-size:30px} }
</style>
</head>
<body>
<div id="app"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script>
const CATS=[{id:"phone",name:"Smartphones"},{id:"laptop",name:"Laptops"},{id:"tablet",name:"Tablets"},{id:"watch",name:"Smartwatches"},{id:"glasses",name:"Smart Glasses"},{id:"console",name:"Gaming"},{id:"earbuds",name:"Earbuds"},{id:"headphone",name:"Headphones"},{id:"camera",name:"Cameras"},{id:"printer",name:"Printers"},{id:"speaker",name:"Speakers"},{id:"tv",name:"Smart TVs"},{id:"drone",name:"Drones"},{id:"monitor",name:"Monitors"},{id:"keyboard",name:"Keyboards"},{id:"mouse",name:"Mice"},{id:"router",name:"Routers"},{id:"powerbank",name:"Power Banks"},{id:"projector",name:"Projectors"},{id:"vr",name:"VR Headsets"},{id:"ereader",name:"E-Readers"},{id:"desktop",name:"Desktops"},{id:"storage",name:"Storage Drives"},{id:"mic",name:"Microphones"}];

const PRODUCTS=[
{id:1,name:"Apple iPhone 15 Pro Max (128GB)",cat:"phone",brand:"Apple",grade:"B",price:54300,mrp:76200,warranty:"6 months",rating:4.7,reviews:358},
{id:2,name:"Apple iPhone 15 Pro Max (512GB)",cat:"phone",brand:"Apple",grade:"A",price:94500,mrp:122600,warranty:"6 months",rating:4.2,reviews:131},
{id:3,name:"Apple iPhone 15 Pro Max (1TB)",cat:"phone",brand:"Apple",grade:"A",price:36200,mrp:64100,warranty:"6 months",rating:4.7,reviews:226},
{id:4,name:"Apple iPhone 15 Pro (64GB)",cat:"phone",brand:"Apple",grade:"A",price:45600,mrp:84900,warranty:"6 months",rating:4.1,reviews:93},
{id:5,name:"Apple iPhone 15 Pro (256GB)",cat:"phone",brand:"Apple",grade:"A",price:33700,mrp:68400,warranty:"6 months",rating:4.4,reviews:59},
{id:6,name:"Apple iPhone 15 Pro (512GB)",cat:"phone",brand:"Apple",grade:"B",price:61200,mrp:102200,warranty:"6 months",rating:4.7,reviews:385},
{id:7,name:"Apple iPhone 15 Pro (1TB)",cat:"phone",brand:"Apple",grade:"A",price:84100,mrp:111200,warranty:"6 months",rating:4.3,reviews:333},
{id:8,name:"Apple iPhone 15 (64GB)",cat:"phone",brand:"Apple",grade:"B",price:35500,mrp:62400,warranty:"6 months",rating:4.1,reviews:128},
{id:9,name:"Apple iPhone 14 Pro (64GB)",cat:"phone",brand:"Apple",grade:"B",price:78700,mrp:107600,warranty:"6 months",rating:4.4,reviews:355},
{id:10,name:"Apple iPhone 14 Pro (128GB)",cat:"phone",brand:"Apple",grade:"A",price:35300,mrp:56900,warranty:"6 months",rating:4.3,reviews:248},
{id:11,name:"Apple iPhone 14 Pro (256GB)",cat:"phone",brand:"Apple",grade:"A",price:40000,mrp:69600,warranty:"6 months",rating:4.8,reviews:409},
{id:12,name:"Apple iPhone 14 Pro (512GB)",cat:"phone",brand:"Apple",grade:"A",price:62500,mrp:94700,warranty:"6 months",rating:4.2,reviews:302},
{id:13,name:"Apple iPhone 14 (64GB)",cat:"phone",brand:"Apple",grade:"B",price:59500,mrp:115700,warranty:"6 months",rating:4.6,reviews:85},
{id:14,name:"Apple iPhone 14 (128GB)",cat:"phone",brand:"Apple",grade:"A",price:45000,mrp:80900,warranty:"6 months",rating:4.4,reviews:310},
{id:15,name:"Apple iPhone 14 (256GB)",cat:"phone",brand:"Apple",grade:"A",price:30300,mrp:48300,warranty:"6 months",rating:4.2,reviews:36},
{id:16,name:"Apple iPhone 14 (1TB)",cat:"phone",brand:"Apple",grade:"A",price:73800,mrp:122700,warranty:"6 months",rating:4.4,reviews:317},
{id:17,name:"Apple iPhone 13 (128GB)",cat:"phone",brand:"Apple",grade:"A",price:8600,mrp:15000,warranty:"6 months",rating:4.2,reviews:286},
{id:18,name:"Apple iPhone 13 (1TB)",cat:"phone",brand:"Apple",grade:"B",price:92300,mrp:126000,warranty:"6 months",rating:4.1,reviews:381},
{id:19,name:"Apple iPhone 13 mini (128GB)",cat:"phone",brand:"Apple",grade:"A",price:36900,mrp:58800,warranty:"6 months",rating:4.2,reviews:332},
{id:20,name:"Apple iPhone 13 mini (256GB)",cat:"phone",brand:"Apple",grade:"A",price:47100,mrp:64100,warranty:"6 months",rating:4.7,reviews:288},
{id:21,name:"Apple iPhone 12 (128GB)",cat:"phone",brand:"Apple",grade:"B",price:12800,mrp:17100,warranty:"6 months",rating:4.4,reviews:169},
{id:22,name:"Apple iPhone 12 (256GB)",cat:"phone",brand:"Apple",grade:"A",price:24600,mrp:32600,warranty:"6 months",rating:4.5,reviews:47},
{id:23,name:"Apple iPhone 12 (1TB)",cat:"phone",brand:"Apple",grade:"A",price:26600,mrp:45700,warranty:"6 months",rating:4.9,reviews:96},
{id:24,name:"Apple iPhone SE (3rd Gen) (64GB)",cat:"phone",brand:"Apple",grade:"A",price:60300,mrp:122900,warranty:"6 months",rating:4.8,reviews:398},
{id:25,name:"Apple iPhone SE (3rd Gen) (256GB)",cat:"phone",brand:"Apple",grade:"B",price:56100,mrp:116600,warranty:"6 months",rating:4.6,reviews:236},
{id:26,name:"Apple iPhone SE (3rd Gen) (1TB)",cat:"phone",brand:"Apple",grade:"A",price:53900,mrp:70900,warranty:"6 months",rating:4.1,reviews:295},
{id:27,name:"Apple iPhone 11 (64GB)",cat:"phone",brand:"Apple",grade:"A",price:10500,mrp:13900,warranty:"6 months",rating:4.6,reviews:129},
{id:28,name:"Apple iPhone 11 (128GB)",cat:"phone",brand:"Apple",grade:"A",price:74800,mrp:98600,warranty:"6 months",rating:4.3,reviews:354},
{id:29,name:"Apple iPhone 11 (256GB)",cat:"phone",brand:"Apple",grade:"A",price:26300,mrp:46700,warranty:"6 months",rating:4.8,reviews:307},
{id:30,name:"Apple iPhone 11 (512GB)",cat:"phone",brand:"Apple",grade:"B",price:85800,mrp:118700,warranty:"6 months",rating:4.2,reviews:232},
{id:31,name:"Apple iPhone 11 (1TB)",cat:"phone",brand:"Apple",grade:"B",price:70000,mrp:134400,warranty:"6 months",rating:4.1,reviews:346},
{id:32,name:"Samsung Galaxy S24 Ultra (128GB)",cat:"phone",brand:"Samsung",grade:"B",price:54500,mrp:100900,warranty:"6 months",rating:4.2,reviews:110},
{id:33,name:"Samsung Galaxy S24 Ultra (256GB)",cat:"phone",brand:"Samsung",grade:"B",price:31800,mrp:48700,warranty:"6 months",rating:4.3,reviews:139},
{id:34,name:"Samsung Galaxy S24 Ultra (1TB)",cat:"phone",brand:"Samsung",grade:"A",price:28800,mrp:37700,warranty:"6 months",rating:4.9,reviews:19},
{id:35,name:"Samsung Galaxy S24 (512GB)",cat:"phone",brand:"Samsung",grade:"B",price:98900,mrp:138200,warranty:"6 months",rating:4.4,reviews:42},
{id:36,name:"Samsung Galaxy S24 (1TB)",cat:"phone",brand:"Samsung",grade:"A",price:80100,mrp:114300,warranty:"6 months",rating:4.7,reviews:244},
{id:37,name:"Samsung Galaxy S23 Ultra (64GB)",cat:"phone",brand:"Samsung",grade:"A",price:102400,mrp:139600,warranty:"6 months",rating:4.3,reviews:41},
{id:38,name:"Samsung Galaxy S23 Ultra (128GB)",cat:"phone",brand:"Samsung",grade:"A",price:15600,mrp:28000,warranty:"6 months",rating:4.1,reviews:311},
{id:39,name:"Samsung Galaxy S23 Ultra (256GB)",cat:"phone",brand:"Samsung",grade:"A",price:40700,mrp:53300,warranty:"6 months",rating:4.5,reviews:107},
{id:40,name:"Samsung Galaxy S23 Ultra (512GB)",cat:"phone",brand:"Samsung",grade:"A",price:48600,mrp:73700,warranty:"6 months",rating:4.9,reviews:303},
{id:41,name:"Samsung Galaxy S23 Ultra (1TB)",cat:"phone",brand:"Samsung",grade:"A",price:13300,mrp:22400,warranty:"6 months",rating:4.4,reviews:310},
{id:42,name:"Samsung Galaxy S23 (64GB)",cat:"phone",brand:"Samsung",grade:"B",price:57800,mrp:80400,warranty:"6 months",rating:4.7,reviews:134},
{id:43,name:"Samsung Galaxy S23 (128GB)",cat:"phone",brand:"Samsung",grade:"A",price:58200,mrp:90600,warranty:"6 months",rating:4.8,reviews:49},
{id:44,name:"Samsung Galaxy S23 (256GB)",cat:"phone",brand:"Samsung",grade:"A",price:29000,mrp:38200,warranty:"6 months",rating:4.3,reviews:147},
{id:45,name:"Samsung Galaxy S23 (512GB)",cat:"phone",brand:"Samsung",grade:"B",price:15500,mrp:30000,warranty:"6 months",rating:4.4,reviews:92},
{id:46,name:"Samsung Galaxy S23 (1TB)",cat:"phone",brand:"Samsung",grade:"A",price:54500,mrp:91300,warranty:"6 months",rating:4.9,reviews:346},
{id:47,name:"Samsung Galaxy S22 (64GB)",cat:"phone",brand:"Samsung",grade:"A",price:45300,mrp:90500,warranty:"6 months",rating:4.2,reviews:80},
{id:48,name:"Samsung Galaxy S22 (128GB)",cat:"phone",brand:"Samsung",grade:"A",price:36800,mrp:52700,warranty:"6 months",rating:4.6,reviews:379},
{id:49,name:"Samsung Galaxy S22 (256GB)",cat:"phone",brand:"Samsung",grade:"B",price:91500,mrp:144500,warranty:"6 months",rating:4.8,reviews:38},
{id:50,name:"Samsung Galaxy S22 (512GB)",cat:"phone",brand:"Samsung",grade:"B",price:64800,mrp:84500,warranty:"6 months",rating:4.4,reviews:78},
{id:51,name:"Samsung Galaxy Z Flip 5 (64GB)",cat:"phone",brand:"Samsung",grade:"B",price:75900,mrp:124100,warranty:"6 months",rating:4.2,reviews:365},
{id:52,name:"Samsung Galaxy Z Flip 5 (256GB)",cat:"phone",brand:"Samsung",grade:"B",price:33100,mrp:50800,warranty:"6 months",rating:4.1,reviews:198},
{id:53,name:"Samsung Galaxy Z Fold 5 (256GB)",cat:"phone",brand:"Samsung",grade:"A",price:26200,mrp:38900,warranty:"6 months",rating:4.5,reviews:220},
{id:54,name:"Samsung Galaxy A54 (128GB)",cat:"phone",brand:"Samsung",grade:"A",price:30100,mrp:58400,warranty:"6 months",rating:4.1,reviews:389},
{id:55,name:"Samsung Galaxy A54 (1TB)",cat:"phone",brand:"Samsung",grade:"A",price:60000,mrp:81900,warranty:"6 months",rating:4.7,reviews:207},
{id:56,name:"Samsung Galaxy A34 (256GB)",cat:"phone",brand:"Samsung",grade:"B",price:71400,mrp:103700,warranty:"6 months",rating:4.7,reviews:128},
{id:57,name:"Samsung Galaxy A34 (512GB)",cat:"phone",brand:"Samsung",grade:"A",price:79400,mrp:116500,warranty:"6 months",rating:4.8,reviews:407},
{id:58,name:"Samsung Galaxy A34 (1TB)",cat:"phone",brand:"Samsung",grade:"A",price:67300,mrp:116800,warranty:"6 months",rating:4.8,reviews:181},
{id:59,name:"Samsung Galaxy M34 (128GB)",cat:"phone",brand:"Samsung",grade:"B",price:35600,mrp:58800,warranty:"6 months",rating:4.9,reviews:31},
{id:60,name:"Samsung Galaxy M34 (256GB)",cat:"phone",brand:"Samsung",grade:"B",price:57600,mrp:102600,warranty:"6 months",rating:4.4,reviews:322},
{id:61,name:"Samsung Galaxy M34 (1TB)",cat:"phone",brand:"Samsung",grade:"A",price:43500,mrp:61800,warranty:"6 months",rating:4.7,reviews:12},
{id:62,name:"OnePlus 12 (64GB)",cat:"phone",brand:"OnePlus",grade:"A",price:42700,mrp:63700,warranty:"6 months",rating:4.2,reviews:352},
{id:63,name:"OnePlus 12 (1TB)",cat:"phone",brand:"OnePlus",grade:"B",price:99600,mrp:144900,warranty:"6 months",rating:4.4,reviews:218},
{id:64,name:"OnePlus 12R (128GB)",cat:"phone",brand:"OnePlus",grade:"A",price:70900,mrp:122200,warranty:"6 months",rating:4.4,reviews:395},
{id:65,name:"OnePlus 12R (512GB)",cat:"phone",brand:"OnePlus",grade:"B",price:72900,mrp:118400,warranty:"6 months",rating:4.1,reviews:158},
{id:66,name:"OnePlus 12R (1TB)",cat:"phone",brand:"OnePlus",grade:"A",price:61800,mrp:96500,warranty:"6 months",rating:4.5,reviews:121},
{id:67,name:"OnePlus 11 (64GB)",cat:"phone",brand:"OnePlus",grade:"A",price:23800,mrp:34200,warranty:"6 months",rating:4.6,reviews:329},
{id:68,name:"OnePlus 11 (128GB)",cat:"phone",brand:"OnePlus",grade:"A",price:66600,mrp:93400,warranty:"6 months",rating:4.3,reviews:24},
{id:69,name:"OnePlus 11 (256GB)",cat:"phone",brand:"OnePlus",grade:"B",price:20000,mrp:31100,warranty:"6 months",rating:4.8,reviews:306},
{id:70,name:"OnePlus 11 (512GB)",cat:"phone",brand:"OnePlus",grade:"B",price:93500,mrp:141600,warranty:"6 months",rating:4.2,reviews:364},
{id:71,name:"OnePlus 11 (1TB)",cat:"phone",brand:"OnePlus",grade:"A",price:88200,mrp:123400,warranty:"6 months",rating:4.7,reviews:368},
{id:72,name:"OnePlus 11R (64GB)",cat:"phone",brand:"OnePlus",grade:"A",price:39000,mrp:77300,warranty:"6 months",rating:4.2,reviews:80},
{id:73,name:"OnePlus 11R (1TB)",cat:"phone",brand:"OnePlus",grade:"B",price:94100,mrp:144300,warranty:"6 months",rating:4.8,reviews:240},
{id:74,name:"OnePlus Nord 3 (256GB)",cat:"phone",brand:"OnePlus",grade:"B",price:40600,mrp:76800,warranty:"6 months",rating:4.3,reviews:410},
{id:75,name:"OnePlus Nord 3 (512GB)",cat:"phone",brand:"OnePlus",grade:"A",price:54400,mrp:84000,warranty:"6 months",rating:4.7,reviews:132},
{id:76,name:"OnePlus Nord 3 (1TB)",cat:"phone",brand:"OnePlus",grade:"B",price:24400,mrp:33100,warranty:"6 months",rating:4.3,reviews:367},
{id:77,name:"OnePlus Nord CE 3 (64GB)",cat:"phone",brand:"OnePlus",grade:"A",price:18900,mrp:28800,warranty:"6 months",rating:4.4,reviews:250},
{id:78,name:"OnePlus Nord CE 3 (128GB)",cat:"phone",brand:"OnePlus",grade:"A",price:81000,mrp:122100,warranty:"6 months",rating:4.7,reviews:368},
{id:79,name:"OnePlus Nord CE 3 (256GB)",cat:"phone",brand:"OnePlus",grade:"A",price:71100,mrp:111700,warranty:"6 months",rating:4.9,reviews:164},
{id:80,name:"OnePlus 10 Pro (128GB)",cat:"phone",brand:"OnePlus",grade:"A",price:44200,mrp:69800,warranty:"6 months",rating:4.3,reviews:260},
{id:81,name:"OnePlus 10 Pro (256GB)",cat:"phone",brand:"OnePlus",grade:"B",price:66400,mrp:118000,warranty:"6 months",rating:4.8,reviews:77},
{id:82,name:"OnePlus 10 Pro (1TB)",cat:"phone",brand:"OnePlus",grade:"B",price:14400,mrp:19100,warranty:"6 months",rating:4.4,reviews:248},
{id:83,name:"OnePlus 10T (64GB)",cat:"phone",brand:"OnePlus",grade:"B",price:76000,mrp:111400,warranty:"6 months",rating:4.5,reviews:184},
{id:84,name:"OnePlus 10T (256GB)",cat:"phone",brand:"OnePlus",grade:"B",price:41400,mrp:78100,warranty:"6 months",rating:4.5,reviews:395},
{id:85,name:"OnePlus 10T (512GB)",cat:"phone",brand:"OnePlus",grade:"B",price:41400,mrp:70800,warranty:"6 months",rating:4.7,reviews:345},
{id:86,name:"OnePlus 10T (1TB)",cat:"phone",brand:"OnePlus",grade:"A",price:55300,mrp:76800,warranty:"6 months",rating:4.1,reviews:90},
{id:87,name:"OnePlus Nord 2T (64GB)",cat:"phone",brand:"OnePlus",grade:"B",price:25700,mrp:42000,warranty:"6 months",rating:4.3,reviews:370},
{id:88,name:"OnePlus Nord 2T (128GB)",cat:"phone",brand:"OnePlus",grade:"B",price:33500,mrp:56000,warranty:"6 months",rating:4.9,reviews:379},
{id:89,name:"OnePlus Nord 2T (256GB)",cat:"phone",brand:"OnePlus",grade:"A",price:69900,mrp:93500,warranty:"6 months",rating:4.1,reviews:171},
{id:90,name:"OnePlus Nord 2T (512GB)",cat:"phone",brand:"OnePlus",grade:"B",price:57700,mrp:116000,warranty:"6 months",rating:4.3,reviews:315},
{id:91,name:"Google Pixel 8 Pro (128GB)",cat:"phone",brand:"Google",grade:"B",price:23600,mrp:43700,warranty:"6 months",rating:4.6,reviews:33},
{id:92,name:"Google Pixel 8 Pro (256GB)",cat:"phone",brand:"Google",grade:"B",price:82800,mrp:109100,warranty:"6 months",rating:4.6,reviews:18},
{id:93,name:"Google Pixel 8 (64GB)",cat:"phone",brand:"Google",grade:"B",price:75200,mrp:132500,warranty:"6 months",rating:4.4,reviews:387},
{id:94,name:"Google Pixel 8 (128GB)",cat:"phone",brand:"Google",grade:"B",price:88800,mrp:138700,warranty:"6 months",rating:4.8,reviews:315},
{id:95,name:"Google Pixel 8 (256GB)",cat:"phone",brand:"Google",grade:"A",price:24200,mrp:34700,warranty:"6 months",rating:4.5,reviews:396},
{id:96,name:"Google Pixel 8 (512GB)",cat:"phone",brand:"Google",grade:"A",price:75600,mrp:111300,warranty:"6 months",rating:4.5,reviews:178},
{id:97,name:"Google Pixel 8 (1TB)",cat:"phone",brand:"Google",grade:"A",price:56800,mrp:105000,warranty:"6 months",rating:4.4,reviews:317},
{id:98,name:"Google Pixel 7 Pro (128GB)",cat:"phone",brand:"Google",grade:"A",price:73000,mrp:147400,warranty:"6 months",rating:4.2,reviews:380},
{id:99,name:"Google Pixel 7 Pro (256GB)",cat:"phone",brand:"Google",grade:"A",price:43000,mrp:75000,warranty:"6 months",rating:4.6,reviews:263},
{id:100,name:"Google Pixel 7 Pro (512GB)",cat:"phone",brand:"Google",grade:"A",price:25200,mrp:36400,warranty:"6 months",rating:4.4,reviews:136},
{id:101,name:"Google Pixel 7 Pro (1TB)",cat:"phone",brand:"Google",grade:"A",price:69400,mrp:108700,warranty:"6 months",rating:4.5,reviews:229},
{id:102,name:"Google Pixel 7 (128GB)",cat:"phone",brand:"Google",grade:"B",price:91500,mrp:130900,warranty:"6 months",rating:4.3,reviews:73},
{id:103,name:"Google Pixel 7 (512GB)",cat:"phone",brand:"Google",grade:"A",price:43700,mrp:60500,warranty:"6 months",rating:4.7,reviews:153},
{id:104,name:"Google Pixel 7a (128GB)",cat:"phone",brand:"Google",grade:"B",price:20400,mrp:38400,warranty:"6 months",rating:4.3,reviews:196},
{id:105,name:"Google Pixel 7a (256GB)",cat:"phone",brand:"Google",grade:"A",price:31500,mrp:45200,warranty:"6 months",rating:4.9,reviews:295},
{id:106,name:"Google Pixel 7a (512GB)",cat:"phone",brand:"Google",grade:"A",price:105400,mrp:140700,warranty:"6 months",rating:4.1,reviews:157},
{id:107,name:"Google Pixel 7a (1TB)",cat:"phone",brand:"Google",grade:"B",price:73400,mrp:101300,warranty:"6 months",rating:4.1,reviews:256},
{id:108,name:"Google Pixel 6a (64GB)",cat:"phone",brand:"Google",grade:"A",price:74000,mrp:117000,warranty:"6 months",rating:4.6,reviews:363},
{id:109,name:"Google Pixel 6a (128GB)",cat:"phone",brand:"Google",grade:"A",price:69100,mrp:91600,warranty:"6 months",rating:4.3,reviews:297},
{id:110,name:"Google Pixel 6a (512GB)",cat:"phone",brand:"Google",grade:"A",price:39000,mrp:71200,warranty:"6 months",rating:4.4,reviews:238},
{id:111,name:"Google Pixel 6a (1TB)",cat:"phone",brand:"Google",grade:"A",price:85600,mrp:124400,warranty:"6 months",rating:4.6,reviews:324},
{id:112,name:"Xiaomi 14 Pro (128GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:47200,mrp:67300,warranty:"6 months",rating:4.2,reviews:134},
{id:113,name:"Xiaomi 14 Pro (256GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:41300,mrp:53000,warranty:"6 months",rating:4.5,reviews:316},
{id:114,name:"Xiaomi 14 Pro (512GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:50400,mrp:72700,warranty:"6 months",rating:4.3,reviews:244},
{id:115,name:"Xiaomi 14 Pro (1TB)",cat:"phone",brand:"Xiaomi",grade:"A",price:44300,mrp:81400,warranty:"6 months",rating:4.6,reviews:350},
{id:116,name:"Xiaomi 14 (128GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:41500,mrp:70900,warranty:"6 months",rating:4.8,reviews:84},
{id:117,name:"Xiaomi 14 (256GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:55700,mrp:92600,warranty:"6 months",rating:4.8,reviews:159},
{id:118,name:"Xiaomi 14 (512GB)",cat:"phone",brand:"Xiaomi",grade:"B",price:52300,mrp:91700,warranty:"6 months",rating:4.9,reviews:268},
{id:119,name:"Xiaomi 14 (1TB)",cat:"phone",brand:"Xiaomi",grade:"B",price:19900,mrp:33100,warranty:"6 months",rating:4.8,reviews:388},
{id:120,name:"Xiaomi 13 Pro (64GB)",cat:"phone",brand:"Xiaomi",grade:"B",price:14100,mrp:18800,warranty:"6 months",rating:4.9,reviews:306},
{id:121,name:"Xiaomi 13 Pro (128GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:50100,mrp:82600,warranty:"6 months",rating:4.7,reviews:101},
{id:122,name:"Xiaomi 13 Pro (256GB)",cat:"phone",brand:"Xiaomi",grade:"B",price:61600,mrp:84900,warranty:"6 months",rating:4.6,reviews:337},
{id:123,name:"Xiaomi 13 (64GB)",cat:"phone",brand:"Xiaomi",grade:"B",price:68000,mrp:99400,warranty:"6 months",rating:4.2,reviews:94},
{id:124,name:"Xiaomi 13 (128GB)",cat:"phone",brand:"Xiaomi",grade:"B",price:50900,mrp:87600,warranty:"6 months",rating:4.4,reviews:401},
{id:125,name:"Xiaomi 13 (256GB)",cat:"phone",brand:"Xiaomi",grade:"B",price:24100,mrp:35100,warranty:"6 months",rating:4.4,reviews:407},
{id:126,name:"Xiaomi 13 (512GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:7200,mrp:12300,warranty:"6 months",rating:4.5,reviews:223},
{id:127,name:"Xiaomi 13 (1TB)",cat:"phone",brand:"Xiaomi",grade:"A",price:63400,mrp:106800,warranty:"6 months",rating:4.5,reviews:238},
{id:128,name:"Xiaomi Redmi Note 13 Pro (128GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:23200,mrp:46300,warranty:"6 months",rating:4.5,reviews:369},
{id:129,name:"Xiaomi Redmi Note 13 Pro (256GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:42400,mrp:74700,warranty:"6 months",rating:4.3,reviews:19},
{id:130,name:"Xiaomi Redmi Note 13 Pro (512GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:34200,mrp:70900,warranty:"6 months",rating:4.8,reviews:248},
{id:131,name:"Xiaomi Redmi Note 12 (128GB)",cat:"phone",brand:"Xiaomi",grade:"B",price:82600,mrp:145400,warranty:"6 months",rating:4.4,reviews:259},
{id:132,name:"Xiaomi Redmi Note 12 (512GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:33200,mrp:49900,warranty:"6 months",rating:4.8,reviews:272},
{id:133,name:"Xiaomi 12 Pro (64GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:46300,mrp:84400,warranty:"6 months",rating:4.8,reviews:186},
{id:134,name:"Xiaomi 12 Pro (256GB)",cat:"phone",brand:"Xiaomi",grade:"A",price:48400,mrp:86100,warranty:"6 months",rating:4.8,reviews:308},
{id:135,name:"Xiaomi 12 Pro (1TB)",cat:"phone",brand:"Xiaomi",grade:"A",price:79800,mrp:129100,warranty:"6 months",rating:4.4,reviews:294},
{id:136,name:"Vivo X100 Pro (128GB)",cat:"phone",brand:"Vivo",grade:"B",price:29900,mrp:61500,warranty:"6 months",rating:4.3,reviews:208},
{id:137,name:"Vivo X100 Pro (256GB)",cat:"phone",brand:"Vivo",grade:"B",price:16000,mrp:23400,warranty:"6 months",rating:4.5,reviews:207},
{id:138,name:"Vivo X100 Pro (512GB)",cat:"phone",brand:"Vivo",grade:"A",price:69600,mrp:141800,warranty:"6 months",rating:4.2,reviews:314},
{id:139,name:"Vivo X100 Pro (1TB)",cat:"phone",brand:"Vivo",grade:"A",price:95600,mrp:127400,warranty:"6 months",rating:4.8,reviews:19},
{id:140,name:"Vivo X90 (128GB)",cat:"phone",brand:"Vivo",grade:"A",price:20200,mrp:31600,warranty:"6 months",rating:4.9,reviews:185},
{id:141,name:"Vivo X90 (512GB)",cat:"phone",brand:"Vivo",grade:"A",price:51400,mrp:98100,warranty:"6 months",rating:4.8,reviews:206},
{id:142,name:"Vivo V29 (256GB)",cat:"phone",brand:"Vivo",grade:"A",price:12700,mrp:21400,warranty:"6 months",rating:4.3,reviews:362},
{id:143,name:"Vivo V27 (128GB)",cat:"phone",brand:"Vivo",grade:"A",price:24800,mrp:38300,warranty:"6 months",rating:4.7,reviews:26},
{id:144,name:"Vivo V27 (256GB)",cat:"phone",brand:"Vivo",grade:"A",price:59800,mrp:88900,warranty:"6 months",rating:4.4,reviews:137},
{id:145,name:"Vivo V27 (512GB)",cat:"phone",brand:"Vivo",grade:"A",price:43200,mrp:59200,warranty:"6 months",rating:4.2,reviews:207},
{id:146,name:"Vivo V27 (1TB)",cat:"phone",brand:"Vivo",grade:"A",price:72100,mrp:142500,warranty:"6 months",rating:4.2,reviews:248},
{id:147,name:"Vivo Y200 (128GB)",cat:"phone",brand:"Vivo",grade:"A",price:68300,mrp:134000,warranty:"6 months",rating:4.6,reviews:92},
{id:148,name:"Vivo Y200 (256GB)",cat:"phone",brand:"Vivo",grade:"B",price:53200,mrp:90400,warranty:"6 months",rating:4.4,reviews:140},
{id:149,name:"Vivo Y200 (512GB)",cat:"phone",brand:"Vivo",grade:"B",price:30800,mrp:64200,warranty:"6 months",rating:4.8,reviews:66},
{id:150,name:"Vivo Y200 (1TB)",cat:"phone",brand:"Vivo",grade:"A",price:64500,mrp:106100,warranty:"6 months",rating:4.9,reviews:163},
{id:151,name:"Oppo Find X7 (64GB)",cat:"phone",brand:"Oppo",grade:"B",price:65300,mrp:84000,warranty:"6 months",rating:4.8,reviews:410},
{id:152,name:"Oppo Find X7 (256GB)",cat:"phone",brand:"Oppo",grade:"A",price:75400,mrp:142200,warranty:"6 months",rating:4.8,reviews:409},
{id:153,name:"Oppo Find X7 (1TB)",cat:"phone",brand:"Oppo",grade:"B",price:40900,mrp:69400,warranty:"6 months",rating:4.6,reviews:359},
{id:154,name:"Oppo Reno 11 Pro (512GB)",cat:"phone",brand:"Oppo",grade:"A",price:15300,mrp:22300,warranty:"6 months",rating:4.5,reviews:308},
{id:155,name:"Oppo Reno 11 Pro (1TB)",cat:"phone",brand:"Oppo",grade:"A",price:18100,mrp:35600,warranty:"6 months",rating:4.4,reviews:224},
{id:156,name:"Oppo Reno 10 (64GB)",cat:"phone",brand:"Oppo",grade:"A",price:67000,mrp:107900,warranty:"6 months",rating:4.8,reviews:96},
{id:157,name:"Oppo Reno 10 (128GB)",cat:"phone",brand:"Oppo",grade:"B",price:49700,mrp:89400,warranty:"6 months",rating:4.4,reviews:70},
{id:158,name:"Oppo Reno 10 (256GB)",cat:"phone",brand:"Oppo",grade:"A",price:27100,mrp:48900,warranty:"6 months",rating:4.3,reviews:358},
{id:159,name:"Oppo F23 (256GB)",cat:"phone",brand:"Oppo",grade:"B",price:10900,mrp:15600,warranty:"6 months",rating:4.2,reviews:200},
{id:160,name:"Nothing Phone (2) (64GB)",cat:"phone",brand:"Nothing",grade:"B",price:23300,mrp:40400,warranty:"6 months",rating:4.5,reviews:329},
{id:161,name:"Nothing Phone (2) (256GB)",cat:"phone",brand:"Nothing",grade:"A",price:41000,mrp:70000,warranty:"6 months",rating:4.6,reviews:249},
{id:162,name:"Nothing Phone (2) (1TB)",cat:"phone",brand:"Nothing",grade:"B",price:31400,mrp:42600,warranty:"6 months",rating:4.9,reviews:167},
{id:163,name:"Nothing Phone (2a) (128GB)",cat:"phone",brand:"Nothing",grade:"A",price:31600,mrp:47600,warranty:"6 months",rating:4.4,reviews:392},
{id:164,name:"Nothing Phone (2a) (512GB)",cat:"phone",brand:"Nothing",grade:"A",price:27000,mrp:52500,warranty:"6 months",rating:4.6,reviews:262},
{id:165,name:"Nothing Phone (2a) (1TB)",cat:"phone",brand:"Nothing",grade:"B",price:11800,mrp:20600,warranty:"6 months",rating:4.3,reviews:239},
{id:166,name:"Nothing Phone (1) (256GB)",cat:"phone",brand:"Nothing",grade:"B",price:80800,mrp:106000,warranty:"6 months",rating:4.3,reviews:74},
{id:167,name:"Motorola Edge 40 (64GB)",cat:"phone",brand:"Motorola",grade:"A",price:13500,mrp:17600,warranty:"6 months",rating:4.4,reviews:76},
{id:168,name:"Motorola Edge 40 (256GB)",cat:"phone",brand:"Motorola",grade:"A",price:40100,mrp:66300,warranty:"6 months",rating:4.8,reviews:131},
{id:169,name:"Motorola Edge 40 (512GB)",cat:"phone",brand:"Motorola",grade:"A",price:8800,mrp:12700,warranty:"6 months",rating:4.9,reviews:78},
{id:170,name:"Motorola Edge 40 (1TB)",cat:"phone",brand:"Motorola",grade:"A",price:23700,mrp:40800,warranty:"6 months",rating:4.1,reviews:19},
{id:171,name:"Motorola Edge 50 Pro (64GB)",cat:"phone",brand:"Motorola",grade:"A",price:75100,mrp:96900,warranty:"6 months",rating:4.3,reviews:76},
{id:172,name:"Motorola Edge 50 Pro (256GB)",cat:"phone",brand:"Motorola",grade:"A",price:88300,mrp:136800,warranty:"6 months",rating:4.4,reviews:315},
{id:173,name:"Motorola Edge 50 Pro (512GB)",cat:"phone",brand:"Motorola",grade:"A",price:34800,mrp:70100,warranty:"6 months",rating:4.1,reviews:413},
{id:174,name:"Motorola G84 (128GB)",cat:"phone",brand:"Motorola",grade:"A",price:13400,mrp:27900,warranty:"6 months",rating:4.8,reviews:230},
{id:175,name:"Motorola G84 (512GB)",cat:"phone",brand:"Motorola",grade:"B",price:16000,mrp:31300,warranty:"6 months",rating:4.4,reviews:87},
{id:176,name:"Motorola G84 (1TB)",cat:"phone",brand:"Motorola",grade:"B",price:64700,mrp:97200,warranty:"6 months",rating:4.6,reviews:162},
{id:177,name:"Motorola G54 (64GB)",cat:"phone",brand:"Motorola",grade:"A",price:93600,mrp:124800,warranty:"6 months",rating:4.7,reviews:347},
{id:178,name:"Motorola G54 (1TB)",cat:"phone",brand:"Motorola",grade:"B",price:47200,mrp:71900,warranty:"6 months",rating:4.8,reviews:216},
{id:179,name:"Apple MacBook Pro 16 M3 (256GB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:74300,mrp:113900,warranty:"6 months",rating:4.6,reviews:203},
{id:180,name:"Apple MacBook Pro 16 M3 (2TB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:40900,mrp:54400,warranty:"6 months",rating:4.2,reviews:390},
{id:181,name:"Apple MacBook Pro 14 M3 (256GB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:135500,mrp:177800,warranty:"6 months",rating:4.9,reviews:299},
{id:182,name:"Apple MacBook Pro 14 M3 (512GB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:94100,mrp:139700,warranty:"6 months",rating:4.6,reviews:396},
{id:183,name:"Apple MacBook Pro 14 M3 (1TB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:64400,mrp:107400,warranty:"6 months",rating:4.4,reviews:307},
{id:184,name:"Apple MacBook Pro 14 M3 (2TB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:129700,mrp:204200,warranty:"6 months",rating:4.8,reviews:191},
{id:185,name:"Apple MacBook Air 15 M2 (512GB SSD)",cat:"laptop",brand:"Apple",grade:"B",price:130000,mrp:182500,warranty:"6 months",rating:4.4,reviews:299},
{id:186,name:"Apple MacBook Air 13 M2 (256GB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:23200,mrp:38900,warranty:"6 months",rating:4.6,reviews:367},
{id:187,name:"Apple MacBook Air 13 M2 (512GB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:59000,mrp:103600,warranty:"6 months",rating:4.3,reviews:185},
{id:188,name:"Apple MacBook Air 13 M2 (1TB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:42500,mrp:69600,warranty:"6 months",rating:4.4,reviews:84},
{id:189,name:"Apple MacBook Air M1 (512GB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:59000,mrp:88400,warranty:"6 months",rating:4.5,reviews:92},
{id:190,name:"Apple MacBook Air M1 (1TB SSD)",cat:"laptop",brand:"Apple",grade:"B",price:117200,mrp:235600,warranty:"6 months",rating:4.6,reviews:38},
{id:191,name:"Apple MacBook Air M1 (2TB SSD)",cat:"laptop",brand:"Apple",grade:"A",price:26000,mrp:45000,warranty:"6 months",rating:4.3,reviews:350},
{id:192,name:"Dell XPS 15 (256GB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:97000,mrp:147900,warranty:"6 months",rating:4.3,reviews:274},
{id:193,name:"Dell XPS 15 (512GB SSD)",cat:"laptop",brand:"Dell",grade:"B",price:42500,mrp:61100,warranty:"6 months",rating:4.6,reviews:261},
{id:194,name:"Dell XPS 15 (1TB SSD)",cat:"laptop",brand:"Dell",grade:"B",price:31300,mrp:43900,warranty:"6 months",rating:4.9,reviews:40},
{id:195,name:"Dell XPS 15 (2TB SSD)",cat:"laptop",brand:"Dell",grade:"B",price:48100,mrp:87400,warranty:"6 months",rating:4.7,reviews:160},
{id:196,name:"Dell XPS 13 (256GB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:90300,mrp:162400,warranty:"6 months",rating:4.2,reviews:206},
{id:197,name:"Dell XPS 13 (512GB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:99900,mrp:163100,warranty:"6 months",rating:4.6,reviews:193},
{id:198,name:"Dell XPS 13 (1TB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:113400,mrp:146400,warranty:"6 months",rating:4.8,reviews:172},
{id:199,name:"Dell XPS 13 (2TB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:78300,mrp:138000,warranty:"6 months",rating:4.4,reviews:70},
{id:200,name:"Dell Inspiron 15 (256GB SSD)",cat:"laptop",brand:"Dell",grade:"B",price:41600,mrp:77100,warranty:"6 months",rating:4.6,reviews:365},
{id:201,name:"Dell Inspiron 15 (1TB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:62200,mrp:95800,warranty:"6 months",rating:4.4,reviews:52},
{id:202,name:"Dell Inspiron 15 (2TB SSD)",cat:"laptop",brand:"Dell",grade:"B",price:154300,mrp:227500,warranty:"6 months",rating:4.4,reviews:98},
{id:203,name:"Dell Inspiron 14 (256GB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:107300,mrp:171100,warranty:"6 months",rating:4.8,reviews:190},
{id:204,name:"Dell Inspiron 14 (512GB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:70300,mrp:93900,warranty:"6 months",rating:4.3,reviews:100},
{id:205,name:"Dell Inspiron 14 (1TB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:38800,mrp:78400,warranty:"6 months",rating:4.6,reviews:249},
{id:206,name:"Dell Latitude 7440 (512GB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:118200,mrp:200600,warranty:"6 months",rating:4.6,reviews:333},
{id:207,name:"Dell Latitude 7440 (1TB SSD)",cat:"laptop",brand:"Dell",grade:"B",price:31900,mrp:49900,warranty:"6 months",rating:4.6,reviews:419},
{id:208,name:"Dell Latitude 7440 (2TB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:78000,mrp:124300,warranty:"6 months",rating:4.3,reviews:243},
{id:209,name:"Dell G15 Gaming (256GB SSD)",cat:"laptop",brand:"Dell",grade:"B",price:81200,mrp:107300,warranty:"6 months",rating:4.8,reviews:58},
{id:210,name:"Dell G15 Gaming (512GB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:85100,mrp:132800,warranty:"6 months",rating:4.5,reviews:417},
{id:211,name:"Dell G15 Gaming (2TB SSD)",cat:"laptop",brand:"Dell",grade:"A",price:146800,mrp:202900,warranty:"6 months",rating:4.6,reviews:268},
{id:212,name:"HP Spectre x360 (256GB SSD)",cat:"laptop",brand:"HP",grade:"A",price:112400,mrp:150100,warranty:"6 months",rating:4.8,reviews:187},
{id:213,name:"HP Spectre x360 (1TB SSD)",cat:"laptop",brand:"HP",grade:"A",price:29900,mrp:42300,warranty:"6 months",rating:4.5,reviews:236},
{id:214,name:"HP Spectre x360 (2TB SSD)",cat:"laptop",brand:"HP",grade:"A",price:49400,mrp:73600,warranty:"6 months",rating:4.8,reviews:210},
{id:215,name:"HP Envy 14 (256GB SSD)",cat:"laptop",brand:"HP",grade:"B",price:126100,mrp:210000,warranty:"6 months",rating:4.7,reviews:343},
{id:216,name:"HP Envy 14 (512GB SSD)",cat:"laptop",brand:"HP",grade:"B",price:34800,mrp:56800,warranty:"6 months",rating:4.4,reviews:141},
{id:217,name:"HP Pavilion 15 (1TB SSD)",cat:"laptop",brand:"HP",grade:"A",price:151900,mrp:206000,warranty:"6 months",rating:4.4,reviews:347},
{id:218,name:"HP Pavilion 14 (256GB SSD)",cat:"laptop",brand:"HP",grade:"A",price:108600,mrp:217800,warranty:"6 months",rating:4.3,reviews:204},
{id:219,name:"HP Pavilion 14 (1TB SSD)",cat:"laptop",brand:"HP",grade:"A",price:118200,mrp:207700,warranty:"6 months",rating:4.9,reviews:362},
{id:220,name:"HP Omen 16 (256GB SSD)",cat:"laptop",brand:"HP",grade:"B",price:111000,mrp:165300,warranty:"6 months",rating:4.4,reviews:104},
{id:221,name:"HP Omen 16 (1TB SSD)",cat:"laptop",brand:"HP",grade:"B",price:58600,mrp:82300,warranty:"6 months",rating:4.2,reviews:51},
{id:222,name:"HP Omen 16 (2TB SSD)",cat:"laptop",brand:"HP",grade:"A",price:90600,mrp:165100,warranty:"6 months",rating:4.8,reviews:281},
{id:223,name:"HP Victus 15 (256GB SSD)",cat:"laptop",brand:"HP",grade:"B",price:138500,mrp:232900,warranty:"6 months",rating:4.6,reviews:90},
{id:224,name:"HP Victus 15 (512GB SSD)",cat:"laptop",brand:"HP",grade:"A",price:124300,mrp:244100,warranty:"6 months",rating:4.7,reviews:34},
{id:225,name:"HP Victus 15 (1TB SSD)",cat:"laptop",brand:"HP",grade:"A",price:88600,mrp:148400,warranty:"6 months",rating:4.7,reviews:413},
{id:226,name:"HP Victus 15 (2TB SSD)",cat:"laptop",brand:"HP",grade:"A",price:65100,mrp:94700,warranty:"6 months",rating:4.7,reviews:252},
{id:227,name:"Lenovo ThinkPad X1 Carbon (512GB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:94600,mrp:147500,warranty:"6 months",rating:4.3,reviews:207},
{id:228,name:"Lenovo ThinkPad X1 Carbon (1TB SSD)",cat:"laptop",brand:"Lenovo",grade:"B",price:39900,mrp:74500,warranty:"6 months",rating:4.7,reviews:82},
{id:229,name:"Lenovo ThinkPad E14 (256GB SSD)",cat:"laptop",brand:"Lenovo",grade:"B",price:79300,mrp:129300,warranty:"6 months",rating:4.2,reviews:276},
{id:230,name:"Lenovo ThinkPad E14 (1TB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:66800,mrp:103500,warranty:"6 months",rating:4.5,reviews:235},
{id:231,name:"Lenovo ThinkPad E14 (2TB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:158700,mrp:246100,warranty:"6 months",rating:4.4,reviews:25},
{id:232,name:"Lenovo Legion 5 Pro (256GB SSD)",cat:"laptop",brand:"Lenovo",grade:"B",price:109300,mrp:163600,warranty:"6 months",rating:4.4,reviews:53},
{id:233,name:"Lenovo Legion 5 Pro (512GB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:57800,mrp:115500,warranty:"6 months",rating:4.8,reviews:344},
{id:234,name:"Lenovo Legion 5 Pro (1TB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:52300,mrp:68100,warranty:"6 months",rating:4.8,reviews:253},
{id:235,name:"Lenovo Legion 5 (256GB SSD)",cat:"laptop",brand:"Lenovo",grade:"B",price:89100,mrp:149600,warranty:"6 months",rating:4.8,reviews:21},
{id:236,name:"Lenovo Legion 5 (512GB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:87600,mrp:175900,warranty:"6 months",rating:4.6,reviews:228},
{id:237,name:"Lenovo Legion 5 (1TB SSD)",cat:"laptop",brand:"Lenovo",grade:"B",price:65000,mrp:94300,warranty:"6 months",rating:4.1,reviews:226},
{id:238,name:"Lenovo IdeaPad Slim 5 (512GB SSD)",cat:"laptop",brand:"Lenovo",grade:"B",price:116700,mrp:188400,warranty:"6 months",rating:4.6,reviews:306},
{id:239,name:"Lenovo IdeaPad Slim 5 (1TB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:70600,mrp:108400,warranty:"6 months",rating:4.6,reviews:135},
{id:240,name:"Lenovo IdeaPad Slim 5 (2TB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:119500,mrp:206200,warranty:"6 months",rating:4.5,reviews:196},
{id:241,name:"Lenovo Yoga 7i (256GB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:109600,mrp:174600,warranty:"6 months",rating:4.9,reviews:295},
{id:242,name:"Lenovo Yoga 7i (512GB SSD)",cat:"laptop",brand:"Lenovo",grade:"B",price:25600,mrp:43400,warranty:"6 months",rating:4.9,reviews:141},
{id:243,name:"Lenovo Yoga 7i (2TB SSD)",cat:"laptop",brand:"Lenovo",grade:"A",price:86600,mrp:122400,warranty:"6 months",rating:4.6,reviews:65},
{id:244,name:"ASUS ROG Zephyrus G14 (1TB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:76700,mrp:124400,warranty:"6 months",rating:4.8,reviews:101},
{id:245,name:"ASUS ROG Strix G16 (1TB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:181000,mrp:244700,warranty:"6 months",rating:4.7,reviews:246},
{id:246,name:"ASUS ROG Strix G16 (2TB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:23600,mrp:43500,warranty:"6 months",rating:4.8,reviews:173},
{id:247,name:"ASUS ZenBook 14 OLED (512GB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:109900,mrp:156100,warranty:"6 months",rating:4.7,reviews:109},
{id:248,name:"ASUS ZenBook 14 OLED (1TB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:138700,mrp:203900,warranty:"6 months",rating:4.2,reviews:200},
{id:249,name:"ASUS ZenBook 14 OLED (2TB SSD)",cat:"laptop",brand:"ASUS",grade:"B",price:147000,mrp:226900,warranty:"6 months",rating:4.9,reviews:185},
{id:250,name:"ASUS VivoBook 15 (512GB SSD)",cat:"laptop",brand:"ASUS",grade:"B",price:64500,mrp:128300,warranty:"6 months",rating:4.5,reviews:54},
{id:251,name:"ASUS VivoBook 15 (2TB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:179700,mrp:247600,warranty:"6 months",rating:4.3,reviews:64},
{id:252,name:"ASUS TUF Gaming A15 (256GB SSD)",cat:"laptop",brand:"ASUS",grade:"B",price:72600,mrp:112300,warranty:"6 months",rating:4.7,reviews:97},
{id:253,name:"ASUS TUF Gaming A15 (1TB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:115500,mrp:222500,warranty:"6 months",rating:4.4,reviews:234},
{id:254,name:"ASUS TUF Gaming A15 (2TB SSD)",cat:"laptop",brand:"ASUS",grade:"A",price:29900,mrp:51700,warranty:"6 months",rating:4.4,reviews:274},
{id:255,name:"Acer Swift Go 14 (2TB SSD)",cat:"laptop",brand:"Acer",grade:"A",price:114500,mrp:209800,warranty:"6 months",rating:4.1,reviews:46},
{id:256,name:"Acer Aspire 7 (256GB SSD)",cat:"laptop",brand:"Acer",grade:"B",price:84400,mrp:126900,warranty:"6 months",rating:4.6,reviews:321},
{id:257,name:"Acer Aspire 7 (512GB SSD)",cat:"laptop",brand:"Acer",grade:"B",price:86400,mrp:129200,warranty:"6 months",rating:4.7,reviews:305},
{id:258,name:"Acer Aspire 7 (1TB SSD)",cat:"laptop",brand:"Acer",grade:"B",price:93500,mrp:136300,warranty:"6 months",rating:4.3,reviews:70},
{id:259,name:"Acer Aspire 7 (2TB SSD)",cat:"laptop",brand:"Acer",grade:"A",price:101700,mrp:162800,warranty:"6 months",rating:4.8,reviews:72},
{id:260,name:"Acer Predator Helios 16 (256GB SSD)",cat:"laptop",brand:"Acer",grade:"B",price:139900,mrp:216600,warranty:"6 months",rating:4.9,reviews:158},
{id:261,name:"Acer Predator Helios 16 (2TB SSD)",cat:"laptop",brand:"Acer",grade:"A",price:33100,mrp:51400,warranty:"6 months",rating:4.8,reviews:239},
{id:262,name:"MSI Stealth 16 (1TB SSD)",cat:"laptop",brand:"MSI",grade:"B",price:58000,mrp:110600,warranty:"6 months",rating:4.7,reviews:370},
{id:263,name:"MSI Katana 15 (512GB SSD)",cat:"laptop",brand:"MSI",grade:"A",price:45900,mrp:84700,warranty:"6 months",rating:4.3,reviews:264},
{id:264,name:"MSI Katana 15 (1TB SSD)",cat:"laptop",brand:"MSI",grade:"A",price:121800,mrp:182000,warranty:"6 months",rating:4.7,reviews:294},
{id:265,name:"MSI Katana 15 (2TB SSD)",cat:"laptop",brand:"MSI",grade:"A",price:33800,mrp:49200,warranty:"6 months",rating:4.9,reviews:380},
{id:266,name:"MSI Modern 14 (256GB SSD)",cat:"laptop",brand:"MSI",grade:"B",price:153500,mrp:233600,warranty:"6 months",rating:4.6,reviews:76},
{id:267,name:"MSI Modern 14 (2TB SSD)",cat:"laptop",brand:"MSI",grade:"A",price:90700,mrp:122300,warranty:"6 months",rating:4.8,reviews:294},
{id:268,name:"Apple iPad Pro 13 M4 (128GB)",cat:"tablet",brand:"Apple",grade:"A",price:43200,mrp:68700,warranty:"6 months",rating:4.8,reviews:75},
{id:269,name:"Apple iPad Pro 13 M4 (256GB)",cat:"tablet",brand:"Apple",grade:"B",price:24600,mrp:33600,warranty:"6 months",rating:4.8,reviews:127},
{id:270,name:"Apple iPad Pro 13 M4 (512GB)",cat:"tablet",brand:"Apple",grade:"A",price:25900,mrp:49200,warranty:"6 months",rating:4.3,reviews:337},
{id:271,name:"Apple iPad Pro 11 M4 (128GB)",cat:"tablet",brand:"Apple",grade:"B",price:57300,mrp:92500,warranty:"6 months",rating:4.5,reviews:98},
{id:272,name:"Apple iPad Pro 11 M4 (256GB)",cat:"tablet",brand:"Apple",grade:"A",price:23500,mrp:32200,warranty:"6 months",rating:4.6,reviews:321},
{id:273,name:"Apple iPad Pro 11 M4 (512GB)",cat:"tablet",brand:"Apple",grade:"A",price:9300,mrp:17400,warranty:"6 months",rating:4.1,reviews:35},
{id:274,name:"Apple iPad Air 13 M2 (256GB)",cat:"tablet",brand:"Apple",grade:"A",price:57000,mrp:87000,warranty:"6 months",rating:4.6,reviews:266},
{id:275,name:"Apple iPad Air 11 M2 (64GB)",cat:"tablet",brand:"Apple",grade:"B",price:53200,mrp:75300,warranty:"6 months",rating:4.7,reviews:219},
{id:276,name:"Apple iPad Air 11 M2 (128GB)",cat:"tablet",brand:"Apple",grade:"A",price:78000,mrp:102300,warranty:"6 months",rating:4.5,reviews:259},
{id:277,name:"Apple iPad Air 11 M2 (256GB)",cat:"tablet",brand:"Apple",grade:"B",price:67400,mrp:91500,warranty:"6 months",rating:4.8,reviews:175},
{id:278,name:"Apple iPad 10th Gen (256GB)",cat:"tablet",brand:"Apple",grade:"B",price:48600,mrp:79500,warranty:"6 months",rating:4.4,reviews:250},
{id:279,name:"Apple iPad 10th Gen (512GB)",cat:"tablet",brand:"Apple",grade:"B",price:32800,mrp:44500,warranty:"6 months",rating:4.1,reviews:208},
{id:280,name:"Apple iPad mini 6 (128GB)",cat:"tablet",brand:"Apple",grade:"A",price:27400,mrp:54900,warranty:"6 months",rating:4.7,reviews:109},
{id:281,name:"Apple iPad mini 6 (512GB)",cat:"tablet",brand:"Apple",grade:"A",price:46100,mrp:73200,warranty:"6 months",rating:4.3,reviews:23},
{id:282,name:"Samsung Galaxy Tab S9 Ultra (64GB)",cat:"tablet",brand:"Samsung",grade:"B",price:50300,mrp:78200,warranty:"6 months",rating:4.3,reviews:310},
{id:283,name:"Samsung Galaxy Tab S9 Ultra (128GB)",cat:"tablet",brand:"Samsung",grade:"A",price:30900,mrp:48900,warranty:"6 months",rating:4.8,reviews:346},
{id:284,name:"Samsung Galaxy Tab S9 Ultra (512GB)",cat:"tablet",brand:"Samsung",grade:"A",price:17000,mrp:26100,warranty:"6 months",rating:4.8,reviews:384},
{id:285,name:"Samsung Galaxy Tab S9 (64GB)",cat:"tablet",brand:"Samsung",grade:"B",price:46000,mrp:60000,warranty:"6 months",rating:4.1,reviews:299},
{id:286,name:"Samsung Galaxy Tab S9 (128GB)",cat:"tablet",brand:"Samsung",grade:"A",price:37700,mrp:49800,warranty:"6 months",rating:4.5,reviews:403},
{id:287,name:"Samsung Galaxy Tab S9 (256GB)",cat:"tablet",brand:"Samsung",grade:"A",price:60400,mrp:101200,warranty:"6 months",rating:4.2,reviews:61},
{id:288,name:"Samsung Galaxy Tab S9 (512GB)",cat:"tablet",brand:"Samsung",grade:"B",price:42400,mrp:85100,warranty:"6 months",rating:4.7,reviews:113},
{id:289,name:"Samsung Galaxy Tab S8 (64GB)",cat:"tablet",brand:"Samsung",grade:"B",price:59500,mrp:77500,warranty:"6 months",rating:4.1,reviews:377},
{id:290,name:"Samsung Galaxy Tab S8 (128GB)",cat:"tablet",brand:"Samsung",grade:"B",price:51500,mrp:80100,warranty:"6 months",rating:4.6,reviews:275},
{id:291,name:"Samsung Galaxy Tab S8 (256GB)",cat:"tablet",brand:"Samsung",grade:"A",price:39300,mrp:53800,warranty:"6 months",rating:4.9,reviews:390},
{id:292,name:"Samsung Galaxy Tab A9+ (64GB)",cat:"tablet",brand:"Samsung",grade:"A",price:48900,mrp:78800,warranty:"6 months",rating:4.7,reviews:165},
{id:293,name:"Samsung Galaxy Tab A9+ (128GB)",cat:"tablet",brand:"Samsung",grade:"A",price:41000,mrp:60300,warranty:"6 months",rating:4.2,reviews:225},
{id:294,name:"Samsung Galaxy Tab A9+ (256GB)",cat:"tablet",brand:"Samsung",grade:"A",price:57500,mrp:90200,warranty:"6 months",rating:4.9,reviews:412},
{id:295,name:"Samsung Galaxy Tab A8 (64GB)",cat:"tablet",brand:"Samsung",grade:"A",price:81500,mrp:106600,warranty:"6 months",rating:4.5,reviews:280},
{id:296,name:"Samsung Galaxy Tab A8 (256GB)",cat:"tablet",brand:"Samsung",grade:"B",price:16800,mrp:31400,warranty:"6 months",rating:4.3,reviews:305},
{id:297,name:"Lenovo Tab P12 Pro (64GB)",cat:"tablet",brand:"Lenovo",grade:"A",price:47900,mrp:69800,warranty:"6 months",rating:4.2,reviews:365},
{id:298,name:"Lenovo Tab P12 Pro (128GB)",cat:"tablet",brand:"Lenovo",grade:"A",price:46400,mrp:92100,warranty:"6 months",rating:4.8,reviews:388},
{id:299,name:"Lenovo Tab P11 (64GB)",cat:"tablet",brand:"Lenovo",grade:"A",price:26200,mrp:54600,warranty:"6 months",rating:4.5,reviews:204},
{id:300,name:"Lenovo Tab P11 (128GB)",cat:"tablet",brand:"Lenovo",grade:"A",price:36600,mrp:72200,warranty:"6 months",rating:4.4,reviews:193},
{id:301,name:"Lenovo Tab M10 (256GB)",cat:"tablet",brand:"Lenovo",grade:"B",price:18300,mrp:37200,warranty:"6 months",rating:4.3,reviews:164},
{id:302,name:"Lenovo Tab M10 (512GB)",cat:"tablet",brand:"Lenovo",grade:"B",price:28400,mrp:49900,warranty:"6 months",rating:4.7,reviews:262},
{id:303,name:"Xiaomi Pad 6 Pro (64GB)",cat:"tablet",brand:"Xiaomi",grade:"B",price:42700,mrp:85500,warranty:"6 months",rating:4.7,reviews:152},
{id:304,name:"Xiaomi Pad 6 Pro (128GB)",cat:"tablet",brand:"Xiaomi",grade:"A",price:62100,mrp:100700,warranty:"6 months",rating:4.8,reviews:214},
{id:305,name:"Xiaomi Pad 6 (128GB)",cat:"tablet",brand:"Xiaomi",grade:"B",price:79900,mrp:105600,warranty:"6 months",rating:4.8,reviews:347},
{id:306,name:"Xiaomi Pad 6 (256GB)",cat:"tablet",brand:"Xiaomi",grade:"B",price:28800,mrp:40000,warranty:"6 months",rating:4.5,reviews:299},
{id:307,name:"Xiaomi Redmi Pad SE (64GB)",cat:"tablet",brand:"Xiaomi",grade:"A",price:65900,mrp:109100,warranty:"6 months",rating:4.3,reviews:354},
{id:308,name:"Xiaomi Redmi Pad SE (256GB)",cat:"tablet",brand:"Xiaomi",grade:"A",price:14200,mrp:18900,warranty:"6 months",rating:4.4,reviews:253},
{id:309,name:"Xiaomi Redmi Pad SE (512GB)",cat:"tablet",brand:"Xiaomi",grade:"A",price:6200,mrp:12700,warranty:"6 months",rating:4.9,reviews:92},
{id:310,name:"OnePlus Pad (64GB)",cat:"tablet",brand:"OnePlus",grade:"B",price:43600,mrp:74600,warranty:"6 months",rating:4.7,reviews:159},
{id:311,name:"OnePlus Pad (128GB)",cat:"tablet",brand:"OnePlus",grade:"A",price:13800,mrp:23700,warranty:"6 months",rating:4.3,reviews:390},
{id:312,name:"OnePlus Pad Go (128GB)",cat:"tablet",brand:"OnePlus",grade:"A",price:8100,mrp:16800,warranty:"6 months",rating:4.4,reviews:265},
{id:313,name:"OnePlus Pad Go (256GB)",cat:"tablet",brand:"OnePlus",grade:"B",price:13100,mrp:16900,warranty:"6 months",rating:4.6,reviews:66},
{id:314,name:"Apple Watch Ultra 2 (GPS)",cat:"watch",brand:"Apple",grade:"B",price:53400,mrp:86600,warranty:"6 months",rating:4.5,reviews:80},
{id:315,name:"Apple Watch Series 9 (GPS)",cat:"watch",brand:"Apple",grade:"A",price:11800,mrp:17300,warranty:"6 months",rating:4.7,reviews:343},
{id:316,name:"Apple Watch Series 9 (GPS + Cellular)",cat:"watch",brand:"Apple",grade:"A",price:2400,mrp:4300,warranty:"6 months",rating:4.7,reviews:302},
{id:317,name:"Apple Watch Series 8 (GPS + Cellular)",cat:"watch",brand:"Apple",grade:"A",price:44000,mrp:86200,warranty:"6 months",rating:4.8,reviews:275},
{id:318,name:"Apple Watch SE (2nd Gen) (GPS)",cat:"watch",brand:"Apple",grade:"B",price:10900,mrp:15000,warranty:"6 months",rating:4.2,reviews:177},
{id:319,name:"Samsung Galaxy Watch 6 Classic (GPS)",cat:"watch",brand:"Samsung",grade:"B",price:21600,mrp:33400,warranty:"6 months",rating:4.3,reviews:180},
{id:320,name:"Samsung Galaxy Watch 6 Classic (GPS + Cellular)",cat:"watch",brand:"Samsung",grade:"A",price:2800,mrp:4000,warranty:"6 months",rating:4.4,reviews:132},
{id:321,name:"Samsung Galaxy Watch 6 (GPS)",cat:"watch",brand:"Samsung",grade:"A",price:43700,mrp:63500,warranty:"6 months",rating:4.4,reviews:269},
{id:322,name:"Garmin Venu 3 (GPS + Cellular)",cat:"watch",brand:"Garmin",grade:"A",price:15400,mrp:31200,warranty:"6 months",rating:4.5,reviews:244},
{id:323,name:"Garmin Forerunner 265 (GPS + Cellular)",cat:"watch",brand:"Garmin",grade:"B",price:37700,mrp:74500,warranty:"6 months",rating:4.7,reviews:352},
{id:324,name:"Noise ColorFit Pro 5 (GPS + Cellular)",cat:"watch",brand:"Noise",grade:"A",price:46100,mrp:71400,warranty:"6 months",rating:4.7,reviews:51},
{id:325,name:"Noise ColorFit Ultra 3 (GPS + Cellular)",cat:"watch",brand:"Noise",grade:"A",price:49500,mrp:68800,warranty:"6 months",rating:4.5,reviews:96},
{id:326,name:"Fire-Boltt Phoenix Pro (GPS)",cat:"watch",brand:"Fire-Boltt",grade:"A",price:45000,mrp:60400,warranty:"6 months",rating:4.3,reviews:310},
{id:327,name:"Fire-Boltt Phoenix Pro (GPS + Cellular)",cat:"watch",brand:"Fire-Boltt",grade:"A",price:32700,mrp:60900,warranty:"6 months",rating:4.5,reviews:274},
{id:328,name:"Fire-Boltt Talk 2 (GPS)",cat:"watch",brand:"Fire-Boltt",grade:"A",price:6200,mrp:10100,warranty:"6 months",rating:4.6,reviews:169},
{id:329,name:"Apple AirPods Pro (2nd Gen) (ANC)",cat:"earbuds",brand:"Apple",grade:"A",price:18500,mrp:25900,warranty:"6 months",rating:4.2,reviews:228},
{id:330,name:"Apple AirPods Pro (2nd Gen)",cat:"earbuds",brand:"Apple",grade:"A",price:9200,mrp:19200,warranty:"6 months",rating:4.8,reviews:47},
{id:331,name:"Apple AirPods (3rd Gen)",cat:"earbuds",brand:"Apple",grade:"B",price:10800,mrp:14900,warranty:"6 months",rating:4.2,reviews:340},
{id:332,name:"Samsung Galaxy Buds 3 Pro (ANC)",cat:"earbuds",brand:"Samsung",grade:"B",price:8400,mrp:16200,warranty:"6 months",rating:4.8,reviews:204},
{id:333,name:"Samsung Galaxy Buds 3 Pro",cat:"earbuds",brand:"Samsung",grade:"A",price:3400,mrp:5900,warranty:"6 months",rating:4.4,reviews:103},
{id:334,name:"Samsung Galaxy Buds 2 Pro",cat:"earbuds",brand:"Samsung",grade:"A",price:12400,mrp:25400,warranty:"6 months",rating:4.8,reviews:399},
{id:335,name:"Samsung Galaxy Buds FE (ANC)",cat:"earbuds",brand:"Samsung",grade:"B",price:9700,mrp:16700,warranty:"6 months",rating:4.5,reviews:284},
{id:336,name:"Samsung Galaxy Buds FE",cat:"earbuds",brand:"Samsung",grade:"A",price:6200,mrp:9600,warranty:"6 months",rating:4.2,reviews:108},
{id:337,name:"Sony WF-1000XM4 (ANC)",cat:"earbuds",brand:"Sony",grade:"B",price:11900,mrp:21600,warranty:"6 months",rating:4.8,reviews:20},
{id:338,name:"Sony WF-1000XM4",cat:"earbuds",brand:"Sony",grade:"A",price:2900,mrp:4800,warranty:"6 months",rating:4.5,reviews:356},
{id:339,name:"Sony LinkBuds S",cat:"earbuds",brand:"Sony",grade:"A",price:9500,mrp:14700,warranty:"6 months",rating:4.5,reviews:398},
{id:340,name:"OnePlus Buds Pro 2",cat:"earbuds",brand:"OnePlus",grade:"A",price:7800,mrp:11000,warranty:"6 months",rating:4.8,reviews:306},
{id:341,name:"OnePlus Buds 3 (ANC)",cat:"earbuds",brand:"OnePlus",grade:"A",price:15500,mrp:26800,warranty:"6 months",rating:4.4,reviews:166},
{id:342,name:"OnePlus Nord Buds 2",cat:"earbuds",brand:"OnePlus",grade:"B",price:7900,mrp:11300,warranty:"6 months",rating:4.5,reviews:314},
{id:343,name:"boAt Airdopes 161",cat:"earbuds",brand:"boAt",grade:"B",price:1500,mrp:3000,warranty:"6 months",rating:4.9,reviews:355},
{id:344,name:"boAt Nirvana Ion (ANC)",cat:"earbuds",brand:"boAt",grade:"A",price:6800,mrp:11900,warranty:"6 months",rating:4.4,reviews:165},
{id:345,name:"boAt Nirvana Ion",cat:"earbuds",brand:"boAt",grade:"A",price:12000,mrp:17000,warranty:"6 months",rating:4.3,reviews:374},
{id:346,name:"Nothing Ear (2) (ANC)",cat:"earbuds",brand:"Nothing",grade:"B",price:2100,mrp:3400,warranty:"6 months",rating:4.9,reviews:297},
{id:347,name:"Nothing Ear (2)",cat:"earbuds",brand:"Nothing",grade:"B",price:6700,mrp:9500,warranty:"6 months",rating:4.4,reviews:52},
{id:348,name:"Sony WH-1000XM5",cat:"headphone",brand:"Sony",grade:"A",price:3800,mrp:5400,warranty:"6 months",rating:4.6,reviews:320},
{id:349,name:"Sony WH-1000XM5 (Wired)",cat:"headphone",brand:"Sony",grade:"A",price:7700,mrp:14300,warranty:"6 months",rating:4.6,reviews:355},
{id:350,name:"Sony WH-1000XM4",cat:"headphone",brand:"Sony",grade:"B",price:8200,mrp:15700,warranty:"6 months",rating:4.4,reviews:19},
{id:351,name:"Sony WH-1000XM4 (Wired)",cat:"headphone",brand:"Sony",grade:"A",price:5400,mrp:9700,warranty:"6 months",rating:4.7,reviews:136},
{id:352,name:"Bose QuietComfort Ultra",cat:"headphone",brand:"Bose",grade:"A",price:26100,mrp:38200,warranty:"6 months",rating:4.3,reviews:250},
{id:353,name:"Bose QuietComfort Ultra (Wired)",cat:"headphone",brand:"Bose",grade:"B",price:15600,mrp:22200,warranty:"6 months",rating:4.5,reviews:266},
{id:354,name:"Bose QuietComfort 45",cat:"headphone",brand:"Bose",grade:"B",price:11600,mrp:23000,warranty:"6 months",rating:4.4,reviews:223},
{id:355,name:"Bose QuietComfort 45 (Wired)",cat:"headphone",brand:"Bose",grade:"A",price:9000,mrp:11600,warranty:"6 months",rating:4.5,reviews:311},
{id:356,name:"Bose QC SE",cat:"headphone",brand:"Bose",grade:"B",price:15600,mrp:21300,warranty:"6 months",rating:4.4,reviews:206},
{id:357,name:"Bose QC SE (Wired)",cat:"headphone",brand:"Bose",grade:"A",price:21300,mrp:34700,warranty:"6 months",rating:4.9,reviews:184},
{id:358,name:"JBL Tune 770NC",cat:"headphone",brand:"JBL",grade:"B",price:21900,mrp:34200,warranty:"6 months",rating:4.7,reviews:192},
{id:359,name:"JBL Tune 770NC (Wired)",cat:"headphone",brand:"JBL",grade:"A",price:24600,mrp:34000,warranty:"6 months",rating:4.8,reviews:340},
{id:360,name:"JBL Live 670NC (Wired)",cat:"headphone",brand:"JBL",grade:"A",price:2900,mrp:5200,warranty:"6 months",rating:4.4,reviews:334},
{id:361,name:"JBL Tune 520BT",cat:"headphone",brand:"JBL",grade:"A",price:1900,mrp:2600,warranty:"6 months",rating:4.5,reviews:42},
{id:362,name:"JBL Tune 520BT (Wired)",cat:"headphone",brand:"JBL",grade:"A",price:19600,mrp:33700,warranty:"6 months",rating:4.1,reviews:284},
{id:363,name:"Sennheiser Momentum 4",cat:"headphone",brand:"Sennheiser",grade:"A",price:1900,mrp:3100,warranty:"6 months",rating:4.3,reviews:158},
{id:364,name:"Sennheiser Momentum 4 (Wired)",cat:"headphone",brand:"Sennheiser",grade:"B",price:10200,mrp:13700,warranty:"6 months",rating:4.2,reviews:88},
{id:365,name:"Sennheiser HD 450BT",cat:"headphone",brand:"Sennheiser",grade:"A",price:25700,mrp:36500,warranty:"6 months",rating:4.4,reviews:419},
{id:366,name:"Sennheiser HD 450BT (Wired)",cat:"headphone",brand:"Sennheiser",grade:"B",price:18400,mrp:28600,warranty:"6 months",rating:4.3,reviews:368},
{id:367,name:"Marshall Major IV",cat:"headphone",brand:"Marshall",grade:"A",price:3100,mrp:4100,warranty:"6 months",rating:4.4,reviews:294},
{id:368,name:"Marshall Major IV (Wired)",cat:"headphone",brand:"Marshall",grade:"A",price:10000,mrp:13200,warranty:"6 months",rating:4.8,reviews:342},
{id:369,name:"Marshall Monitor II ANC (Wired)",cat:"headphone",brand:"Marshall",grade:"A",price:18500,mrp:36600,warranty:"6 months",rating:4.3,reviews:366},
{id:370,name:"Sony PlayStation 5 Pro (1TB)",cat:"console",brand:"Sony",grade:"A",price:7900,mrp:13700,warranty:"6 months",rating:4.3,reviews:290},
{id:371,name:"Sony PlayStation 5 Pro",cat:"console",brand:"Sony",grade:"A",price:13800,mrp:27500,warranty:"6 months",rating:4.4,reviews:118},
{id:372,name:"Sony PlayStation 5 Slim (512GB)",cat:"console",brand:"Sony",grade:"B",price:9700,mrp:14100,warranty:"6 months",rating:4.6,reviews:302},
{id:373,name:"Sony PlayStation 5 Slim",cat:"console",brand:"Sony",grade:"A",price:31600,mrp:47500,warranty:"6 months",rating:4.7,reviews:416},
{id:374,name:"Sony PlayStation 5",cat:"console",brand:"Sony",grade:"B",price:8300,mrp:11000,warranty:"6 months",rating:4.3,reviews:50},
{id:375,name:"Sony DualSense Controller (512GB)",cat:"console",brand:"Sony",grade:"A",price:27400,mrp:56000,warranty:"6 months",rating:4.4,reviews:336},
{id:376,name:"Sony DualSense Controller (1TB)",cat:"console",brand:"Sony",grade:"B",price:48600,mrp:68300,warranty:"6 months",rating:4.5,reviews:204},
{id:377,name:"Sony DualSense Controller",cat:"console",brand:"Sony",grade:"A",price:40600,mrp:53800,warranty:"6 months",rating:4.6,reviews:420},
{id:378,name:"Microsoft Xbox Series X (512GB)",cat:"console",brand:"Microsoft",grade:"A",price:10400,mrp:14800,warranty:"6 months",rating:4.4,reviews:413},
{id:379,name:"Microsoft Xbox Series S (512GB)",cat:"console",brand:"Microsoft",grade:"A",price:12500,mrp:16000,warranty:"6 months",rating:4.3,reviews:196},
{id:380,name:"Microsoft Xbox Series S",cat:"console",brand:"Microsoft",grade:"A",price:18600,mrp:28600,warranty:"6 months",rating:4.5,reviews:274},
{id:381,name:"Microsoft Xbox Controller (512GB)",cat:"console",brand:"Microsoft",grade:"A",price:10600,mrp:15700,warranty:"6 months",rating:4.2,reviews:318},
{id:382,name:"Nintendo Switch OLED (512GB)",cat:"console",brand:"Nintendo",grade:"B",price:29900,mrp:54800,warranty:"6 months",rating:4.7,reviews:298},
{id:383,name:"Nintendo Switch Lite (512GB)",cat:"console",brand:"Nintendo",grade:"A",price:39300,mrp:53900,warranty:"6 months",rating:4.3,reviews:149},
{id:384,name:"Nintendo Switch Lite (1TB)",cat:"console",brand:"Nintendo",grade:"A",price:16800,mrp:25900,warranty:"6 months",rating:4.4,reviews:259},
{id:385,name:"Nintendo Switch (512GB)",cat:"console",brand:"Nintendo",grade:"A",price:41500,mrp:69000,warranty:"6 months",rating:4.3,reviews:66},
{id:386,name:"Nintendo Switch (1TB)",cat:"console",brand:"Nintendo",grade:"A",price:38000,mrp:55900,warranty:"6 months",rating:4.6,reviews:180},
{id:387,name:"Nintendo Switch",cat:"console",brand:"Nintendo",grade:"B",price:15000,mrp:21800,warranty:"6 months",rating:4.6,reviews:367},
{id:388,name:"Valve Steam Deck OLED (512GB)",cat:"console",brand:"Valve",grade:"B",price:13400,mrp:27300,warranty:"6 months",rating:4.9,reviews:161},
{id:389,name:"Valve Steam Deck",cat:"console",brand:"Valve",grade:"B",price:37200,mrp:55500,warranty:"6 months",rating:4.8,reviews:114},
{id:390,name:"Sony Alpha a7 IV",cat:"camera",brand:"Sony",grade:"A",price:43300,mrp:75200,warranty:"6 months",rating:4.5,reviews:384},
{id:391,name:"Sony Alpha a7 IV (Kit Lens)",cat:"camera",brand:"Sony",grade:"A",price:77300,mrp:142900,warranty:"6 months",rating:4.8,reviews:47},
{id:392,name:"Sony Alpha a6700",cat:"camera",brand:"Sony",grade:"B",price:38100,mrp:64500,warranty:"6 months",rating:4.3,reviews:349},
{id:393,name:"Sony Alpha a6700 (Kit Lens)",cat:"camera",brand:"Sony",grade:"B",price:156700,mrp:234900,warranty:"6 months",rating:4.5,reviews:318},
{id:394,name:"Sony Alpha ZV-E10",cat:"camera",brand:"Sony",grade:"B",price:105600,mrp:168100,warranty:"6 months",rating:4.8,reviews:366},
{id:395,name:"Sony Alpha ZV-E10 (Kit Lens)",cat:"camera",brand:"Sony",grade:"A",price:115200,mrp:235300,warranty:"6 months",rating:4.7,reviews:286},
{id:396,name:"Canon EOS R6 Mark II",cat:"camera",brand:"Canon",grade:"A",price:31100,mrp:56700,warranty:"6 months",rating:4.6,reviews:193},
{id:397,name:"Canon EOS R6 Mark II (Kit Lens)",cat:"camera",brand:"Canon",grade:"A",price:24200,mrp:39600,warranty:"6 months",rating:4.6,reviews:343},
{id:398,name:"Canon EOS R8",cat:"camera",brand:"Canon",grade:"B",price:154100,mrp:236700,warranty:"6 months",rating:4.1,reviews:144},
{id:399,name:"Canon EOS R8 (Kit Lens)",cat:"camera",brand:"Canon",grade:"A",price:105600,mrp:174300,warranty:"6 months",rating:4.6,reviews:240},
{id:400,name:"Canon EOS R50",cat:"camera",brand:"Canon",grade:"B",price:132800,mrp:230500,warranty:"6 months",rating:4.7,reviews:89},
{id:401,name:"Canon EOS R50 (Kit Lens)",cat:"camera",brand:"Canon",grade:"A",price:115700,mrp:154600,warranty:"6 months",rating:4.4,reviews:55},
{id:402,name:"Canon EOS R100",cat:"camera",brand:"Canon",grade:"A",price:81900,mrp:119300,warranty:"6 months",rating:4.5,reviews:117},
{id:403,name:"Canon EOS R100 (Kit Lens)",cat:"camera",brand:"Canon",grade:"B",price:114700,mrp:152800,warranty:"6 months",rating:4.7,reviews:243},
{id:404,name:"Nikon Z6 III",cat:"camera",brand:"Nikon",grade:"B",price:21300,mrp:39700,warranty:"6 months",rating:4.2,reviews:187},
{id:405,name:"Nikon Z50 (Kit Lens)",cat:"camera",brand:"Nikon",grade:"A",price:118800,mrp:163300,warranty:"6 months",rating:4.2,reviews:298},
{id:406,name:"Nikon Zf",cat:"camera",brand:"Nikon",grade:"B",price:48000,mrp:88800,warranty:"6 months",rating:4.6,reviews:107},
{id:407,name:"Fujifilm X-T5",cat:"camera",brand:"Fujifilm",grade:"A",price:131800,mrp:221300,warranty:"6 months",rating:4.3,reviews:315},
{id:408,name:"Fujifilm X-T5 (Kit Lens)",cat:"camera",brand:"Fujifilm",grade:"A",price:152200,mrp:212700,warranty:"6 months",rating:4.3,reviews:372},
{id:409,name:"Fujifilm X-S20 (Kit Lens)",cat:"camera",brand:"Fujifilm",grade:"A",price:123200,mrp:237600,warranty:"6 months",rating:4.2,reviews:178},
{id:410,name:"Fujifilm X100VI",cat:"camera",brand:"Fujifilm",grade:"A",price:56000,mrp:96800,warranty:"6 months",rating:4.5,reviews:339},
{id:411,name:"Fujifilm X100VI (Kit Lens)",cat:"camera",brand:"Fujifilm",grade:"B",price:124600,mrp:188200,warranty:"6 months",rating:4.2,reviews:192},
{id:412,name:"GoPro HERO12 Black (Kit Lens)",cat:"camera",brand:"GoPro",grade:"B",price:114000,mrp:189100,warranty:"6 months",rating:4.6,reviews:172},
{id:413,name:"GoPro HERO11 Black",cat:"camera",brand:"GoPro",grade:"B",price:42600,mrp:58700,warranty:"6 months",rating:4.7,reviews:273},
{id:414,name:"GoPro HERO11 Black (Kit Lens)",cat:"camera",brand:"GoPro",grade:"A",price:38900,mrp:64100,warranty:"6 months",rating:4.4,reviews:261},
{id:415,name:"HP LaserJet M141w (Inkjet)",cat:"printer",brand:"HP",grade:"B",price:12200,mrp:16500,warranty:"6 months",rating:4.4,reviews:242},
{id:416,name:"HP LaserJet M141w (Laser)",cat:"printer",brand:"HP",grade:"B",price:4600,mrp:7300,warranty:"6 months",rating:4.3,reviews:208},
{id:417,name:"HP Smart Tank 580 (Inkjet)",cat:"printer",brand:"HP",grade:"B",price:11700,mrp:20400,warranty:"6 months",rating:4.4,reviews:239},
{id:418,name:"HP Smart Tank 580 (Laser)",cat:"printer",brand:"HP",grade:"A",price:19700,mrp:25500,warranty:"6 months",rating:4.7,reviews:161},
{id:419,name:"HP Smart Tank 580 (Ink Tank)",cat:"printer",brand:"HP",grade:"A",price:17100,mrp:24600,warranty:"6 months",rating:4.7,reviews:301},
{id:420,name:"HP DeskJet 2331 (Ink Tank)",cat:"printer",brand:"HP",grade:"A",price:19200,mrp:25800,warranty:"6 months",rating:4.7,reviews:199},
{id:421,name:"Canon PIXMA G3770 (Inkjet)",cat:"printer",brand:"Canon",grade:"A",price:13200,mrp:21500,warranty:"6 months",rating:4.9,reviews:64},
{id:422,name:"Canon PIXMA G2770 (Inkjet)",cat:"printer",brand:"Canon",grade:"A",price:15200,mrp:21700,warranty:"6 months",rating:4.8,reviews:56},
{id:423,name:"Canon PIXMA G2770 (Laser)",cat:"printer",brand:"Canon",grade:"A",price:10600,mrp:14800,warranty:"6 months",rating:4.7,reviews:364},
{id:424,name:"Canon PIXMA G2770 (Ink Tank)",cat:"printer",brand:"Canon",grade:"A",price:18000,mrp:27700,warranty:"6 months",rating:4.6,reviews:413},
{id:425,name:"Canon imageCLASS LBP2900 (Inkjet)",cat:"printer",brand:"Canon",grade:"A",price:5400,mrp:8900,warranty:"6 months",rating:4.5,reviews:317},
{id:426,name:"Canon imageCLASS LBP2900 (Laser)",cat:"printer",brand:"Canon",grade:"B",price:11500,mrp:16600,warranty:"6 months",rating:4.3,reviews:275},
{id:427,name:"Epson EcoTank L3250 (Laser)",cat:"printer",brand:"Epson",grade:"B",price:4300,mrp:8900,warranty:"6 months",rating:4.8,reviews:76},
{id:428,name:"Epson EcoTank L3210 (Inkjet)",cat:"printer",brand:"Epson",grade:"A",price:9400,mrp:17600,warranty:"6 months",rating:4.7,reviews:358},
{id:429,name:"Epson EcoTank L3210 (Laser)",cat:"printer",brand:"Epson",grade:"A",price:15300,mrp:25900,warranty:"6 months",rating:4.6,reviews:204},
{id:430,name:"Epson EcoTank L3210 (Ink Tank)",cat:"printer",brand:"Epson",grade:"A",price:12600,mrp:20200,warranty:"6 months",rating:4.3,reviews:200},
{id:431,name:"Epson L5290 (Inkjet)",cat:"printer",brand:"Epson",grade:"B",price:10700,mrp:17700,warranty:"6 months",rating:4.8,reviews:387},
{id:432,name:"Epson L5290 (Laser)",cat:"printer",brand:"Epson",grade:"B",price:16100,mrp:27800,warranty:"6 months",rating:4.4,reviews:44},
{id:433,name:"Brother HL-L2321D (Inkjet)",cat:"printer",brand:"Brother",grade:"B",price:8800,mrp:13900,warranty:"6 months",rating:4.4,reviews:157},
{id:434,name:"Brother HL-L2321D (Laser)",cat:"printer",brand:"Brother",grade:"A",price:6900,mrp:11300,warranty:"6 months",rating:4.5,reviews:187},
{id:435,name:"Brother DCP-T426W (Laser)",cat:"printer",brand:"Brother",grade:"B",price:5600,mrp:7500,warranty:"6 months",rating:4.8,reviews:237},
{id:436,name:"Brother DCP-T426W (Ink Tank)",cat:"printer",brand:"Brother",grade:"B",price:6500,mrp:13600,warranty:"6 months",rating:4.8,reviews:344},
{id:437,name:"JBL Charge 5",cat:"speaker",brand:"JBL",grade:"B",price:4700,mrp:8100,warranty:"6 months",rating:4.3,reviews:202},
{id:438,name:"JBL Flip 6",cat:"speaker",brand:"JBL",grade:"B",price:11300,mrp:17300,warranty:"6 months",rating:4.2,reviews:60},
{id:439,name:"JBL Go 4",cat:"speaker",brand:"JBL",grade:"B",price:5300,mrp:7100,warranty:"6 months",rating:4.3,reviews:360},
{id:440,name:"JBL Go 4",cat:"speaker",brand:"JBL",grade:"A",price:13100,mrp:24500,warranty:"6 months",rating:4.9,reviews:228},
{id:441,name:"JBL PartyBox 110",cat:"speaker",brand:"JBL",grade:"A",price:20400,mrp:27100,warranty:"6 months",rating:4.7,reviews:64},
{id:442,name:"Bose SoundLink Flex",cat:"speaker",brand:"Bose",grade:"B",price:7300,mrp:11000,warranty:"6 months",rating:4.8,reviews:80},
{id:443,name:"Bose SoundLink Max",cat:"speaker",brand:"Bose",grade:"A",price:1600,mrp:2600,warranty:"6 months",rating:4.2,reviews:191},
{id:444,name:"Marshall Emberton II",cat:"speaker",brand:"Marshall",grade:"B",price:24300,mrp:42400,warranty:"6 months",rating:4.8,reviews:56},
{id:445,name:"Marshall Stanmore III",cat:"speaker",brand:"Marshall",grade:"A",price:22800,mrp:40600,warranty:"6 months",rating:4.4,reviews:231},
{id:446,name:"Marshall Stanmore III",cat:"speaker",brand:"Marshall",grade:"A",price:12700,mrp:18200,warranty:"6 months",rating:4.2,reviews:295},
{id:447,name:"Marshall Willen",cat:"speaker",brand:"Marshall",grade:"A",price:11300,mrp:20700,warranty:"6 months",rating:4.7,reviews:349},
{id:448,name:"Sonos Era 100",cat:"speaker",brand:"Sonos",grade:"A",price:25600,mrp:35400,warranty:"6 months",rating:4.4,reviews:342},
{id:449,name:"Sonos Era 100",cat:"speaker",brand:"Sonos",grade:"A",price:22800,mrp:34400,warranty:"6 months",rating:4.3,reviews:338},
{id:450,name:"Sonos Era 300",cat:"speaker",brand:"Sonos",grade:"A",price:1400,mrp:2800,warranty:"6 months",rating:4.8,reviews:79},
{id:451,name:"Sonos Era 300",cat:"speaker",brand:"Sonos",grade:"A",price:19800,mrp:29600,warranty:"6 months",rating:4.6,reviews:402},
{id:452,name:"Sonos Roam 2",cat:"speaker",brand:"Sonos",grade:"A",price:1900,mrp:3100,warranty:"6 months",rating:4.1,reviews:122},
{id:453,name:"Sonos Roam 2",cat:"speaker",brand:"Sonos",grade:"A",price:17600,mrp:28100,warranty:"6 months",rating:4.6,reviews:268},
{id:454,name:"boAt Stone 1200",cat:"speaker",brand:"boAt",grade:"B",price:4400,mrp:7400,warranty:"6 months",rating:4.5,reviews:90},
{id:455,name:"boAt Stone 350",cat:"speaker",brand:"boAt",grade:"B",price:4500,mrp:7200,warranty:"6 months",rating:4.3,reviews:91},
{id:456,name:"boAt Stone 350",cat:"speaker",brand:"boAt",grade:"B",price:23800,mrp:40400,warranty:"6 months",rating:4.8,reviews:360},
{id:457,name:"Sony Bravia 65 4K (Full HD)",cat:"tv",brand:"Sony",grade:"B",price:61500,mrp:80600,warranty:"6 months",rating:4.2,reviews:234},
{id:458,name:"Sony Bravia 65 4K (QLED)",cat:"tv",brand:"Sony",grade:"A",price:22300,mrp:32400,warranty:"6 months",rating:4.7,reviews:391},
{id:459,name:"Sony Bravia 65 4K (OLED)",cat:"tv",brand:"Sony",grade:"A",price:30800,mrp:54000,warranty:"6 months",rating:4.2,reviews:189},
{id:460,name:"Sony Bravia 55 4K (4K)",cat:"tv",brand:"Sony",grade:"B",price:41300,mrp:61800,warranty:"6 months",rating:4.7,reviews:149},
{id:461,name:"Sony Bravia 55 4K (QLED)",cat:"tv",brand:"Sony",grade:"A",price:56900,mrp:105800,warranty:"6 months",rating:4.3,reviews:44},
{id:462,name:"Sony Bravia 55 4K (OLED)",cat:"tv",brand:"Sony",grade:"A",price:24100,mrp:38200,warranty:"6 months",rating:4.5,reviews:40},
{id:463,name:"Sony Bravia 75 4K (4K)",cat:"tv",brand:"Sony",grade:"A",price:41300,mrp:61700,warranty:"6 months",rating:4.3,reviews:64},
{id:464,name:"Sony Bravia 75 4K (OLED)",cat:"tv",brand:"Sony",grade:"A",price:14300,mrp:18700,warranty:"6 months",rating:4.8,reviews:137},
{id:465,name:"Sony Bravia 50 4K (4K)",cat:"tv",brand:"Sony",grade:"B",price:59700,mrp:118400,warranty:"6 months",rating:4.2,reviews:30},
{id:466,name:"Sony Bravia 50 4K (Full HD)",cat:"tv",brand:"Sony",grade:"B",price:52600,mrp:76900,warranty:"6 months",rating:4.4,reviews:380},
{id:467,name:"Sony Bravia 50 4K (QLED)",cat:"tv",brand:"Sony",grade:"A",price:112100,mrp:167800,warranty:"6 months",rating:4.5,reviews:38},
{id:468,name:"Sony Bravia 50 4K (OLED)",cat:"tv",brand:"Sony",grade:"A",price:14800,mrp:30000,warranty:"6 months",rating:4.2,reviews:250},
{id:469,name:"Samsung 55 QLED 4K (QLED)",cat:"tv",brand:"Samsung",grade:"A",price:104800,mrp:163000,warranty:"6 months",rating:4.4,reviews:161},
{id:470,name:"Samsung 55 QLED 4K (OLED)",cat:"tv",brand:"Samsung",grade:"B",price:52300,mrp:81600,warranty:"6 months",rating:4.6,reviews:264},
{id:471,name:"Samsung 65 QLED 4K (OLED)",cat:"tv",brand:"Samsung",grade:"A",price:44700,mrp:57500,warranty:"6 months",rating:4.4,reviews:131},
{id:472,name:"Samsung 50 Crystal 4K (4K)",cat:"tv",brand:"Samsung",grade:"A",price:82500,mrp:105800,warranty:"6 months",rating:4.6,reviews:389},
{id:473,name:"Samsung 50 Crystal 4K (QLED)",cat:"tv",brand:"Samsung",grade:"A",price:52600,mrp:80400,warranty:"6 months",rating:4.9,reviews:84},
{id:474,name:"Samsung 43 Crystal 4K (4K)",cat:"tv",brand:"Samsung",grade:"A",price:101200,mrp:154300,warranty:"6 months",rating:4.8,reviews:246},
{id:475,name:"Samsung 43 Crystal 4K (QLED)",cat:"tv",brand:"Samsung",grade:"A",price:111400,mrp:150500,warranty:"6 months",rating:4.8,reviews:50},
{id:476,name:"Samsung 43 Crystal 4K (OLED)",cat:"tv",brand:"Samsung",grade:"A",price:76700,mrp:132000,warranty:"6 months",rating:4.2,reviews:161},
{id:477,name:"LG 55 OLED evo C3 (4K)",cat:"tv",brand:"LG",grade:"B",price:68900,mrp:121000,warranty:"6 months",rating:4.7,reviews:174},
{id:478,name:"LG 55 OLED evo C3 (Full HD)",cat:"tv",brand:"LG",grade:"A",price:18700,mrp:37600,warranty:"6 months",rating:4.2,reviews:406},
{id:479,name:"LG 55 OLED evo C3 (QLED)",cat:"tv",brand:"LG",grade:"A",price:33400,mrp:45700,warranty:"6 months",rating:4.5,reviews:220},
{id:480,name:"LG 55 OLED evo C3 (OLED)",cat:"tv",brand:"LG",grade:"B",price:46700,mrp:72400,warranty:"6 months",rating:4.5,reviews:73},
{id:481,name:"LG 65 OLED C3 (4K)",cat:"tv",brand:"LG",grade:"B",price:20500,mrp:28600,warranty:"6 months",rating:4.8,reviews:87},
{id:482,name:"LG 65 OLED C3 (Full HD)",cat:"tv",brand:"LG",grade:"A",price:73600,mrp:111300,warranty:"6 months",rating:4.1,reviews:165},
{id:483,name:"LG 65 OLED C3 (QLED)",cat:"tv",brand:"LG",grade:"A",price:12900,mrp:26100,warranty:"6 months",rating:4.8,reviews:296},
{id:484,name:"LG 43 4K UHD (4K)",cat:"tv",brand:"LG",grade:"B",price:24100,mrp:44700,warranty:"6 months",rating:4.2,reviews:18},
{id:485,name:"LG 43 4K UHD (Full HD)",cat:"tv",brand:"LG",grade:"A",price:37700,mrp:52300,warranty:"6 months",rating:4.4,reviews:363},
{id:486,name:"LG 50 4K UHD (4K)",cat:"tv",brand:"LG",grade:"B",price:29200,mrp:37700,warranty:"6 months",rating:4.2,reviews:342},
{id:487,name:"LG 50 4K UHD (Full HD)",cat:"tv",brand:"LG",grade:"A",price:21400,mrp:42100,warranty:"6 months",rating:4.8,reviews:181},
{id:488,name:"LG 50 4K UHD (QLED)",cat:"tv",brand:"LG",grade:"B",price:22800,mrp:31300,warranty:"6 months",rating:4.6,reviews:382},
{id:489,name:"LG 50 4K UHD (OLED)",cat:"tv",brand:"LG",grade:"A",price:68000,mrp:118300,warranty:"6 months",rating:4.2,reviews:121},
{id:490,name:"Xiaomi 43 X Pro 4K (Full HD)",cat:"tv",brand:"Xiaomi",grade:"B",price:43900,mrp:57000,warranty:"6 months",rating:4.6,reviews:137},
{id:491,name:"Xiaomi 43 X Pro 4K (OLED)",cat:"tv",brand:"Xiaomi",grade:"A",price:109400,mrp:143600,warranty:"6 months",rating:4.3,reviews:82},
{id:492,name:"Xiaomi 55 X Pro 4K (4K)",cat:"tv",brand:"Xiaomi",grade:"A",price:49200,mrp:83300,warranty:"6 months",rating:4.7,reviews:418},
{id:493,name:"Xiaomi 55 X Pro 4K (Full HD)",cat:"tv",brand:"Xiaomi",grade:"B",price:71300,mrp:112100,warranty:"6 months",rating:4.7,reviews:188},
{id:494,name:"Xiaomi 55 X Pro 4K (OLED)",cat:"tv",brand:"Xiaomi",grade:"B",price:64500,mrp:88900,warranty:"6 months",rating:4.4,reviews:124},
{id:495,name:"Xiaomi 32 5A HD (4K)",cat:"tv",brand:"Xiaomi",grade:"B",price:17900,mrp:33400,warranty:"6 months",rating:4.5,reviews:195},
{id:496,name:"TCL 55 C645 QLED (4K)",cat:"tv",brand:"TCL",grade:"A",price:54500,mrp:87900,warranty:"6 months",rating:4.7,reviews:389},
{id:497,name:"TCL 55 C645 QLED (Full HD)",cat:"tv",brand:"TCL",grade:"A",price:88800,mrp:168900,warranty:"6 months",rating:4.7,reviews:193},
{id:498,name:"TCL 65 C745 QLED (4K)",cat:"tv",brand:"TCL",grade:"A",price:54600,mrp:101400,warranty:"6 months",rating:4.7,reviews:314},
{id:499,name:"TCL 65 C745 QLED (Full HD)",cat:"tv",brand:"TCL",grade:"B",price:101900,mrp:166800,warranty:"6 months",rating:4.6,reviews:108},
{id:500,name:"LG UltraGear 27 165Hz (2K)",cat:"monitor",brand:"LG",grade:"A",price:30800,mrp:40100,warranty:"6 months",rating:4.1,reviews:320},
{id:501,name:"LG UltraGear 27 165Hz (4K)",cat:"monitor",brand:"LG",grade:"A",price:30600,mrp:39300,warranty:"6 months",rating:4.8,reviews:115},
{id:502,name:"LG UltraFine 32 4K (2K)",cat:"monitor",brand:"LG",grade:"A",price:22300,mrp:29200,warranty:"6 months",rating:4.2,reviews:372},
{id:503,name:"Dell UltraSharp 27 4K (2K)",cat:"monitor",brand:"Dell",grade:"B",price:34800,mrp:46400,warranty:"6 months",rating:4.3,reviews:81},
{id:504,name:"Dell 24 IPS FHD (2K)",cat:"monitor",brand:"Dell",grade:"B",price:34600,mrp:50500,warranty:"6 months",rating:4.7,reviews:299},
{id:505,name:"Dell S2722DC (4K)",cat:"monitor",brand:"Dell",grade:"A",price:13000,mrp:19500,warranty:"6 months",rating:4.7,reviews:162},
{id:506,name:"Samsung 32 4K Smart M7 (FHD)",cat:"monitor",brand:"Samsung",grade:"A",price:26800,mrp:54000,warranty:"6 months",rating:4.4,reviews:406},
{id:507,name:"Samsung 32 4K Smart M7 (4K)",cat:"monitor",brand:"Samsung",grade:"A",price:14600,mrp:28900,warranty:"6 months",rating:4.9,reviews:125},
{id:508,name:"Samsung Odyssey G5 27 (2K)",cat:"monitor",brand:"Samsung",grade:"B",price:11700,mrp:17200,warranty:"6 months",rating:4.2,reviews:189},
{id:509,name:"Samsung ViewFinity 27 (FHD)",cat:"monitor",brand:"Samsung",grade:"A",price:31600,mrp:54500,warranty:"6 months",rating:4.7,reviews:183},
{id:510,name:"Samsung ViewFinity 27 (2K)",cat:"monitor",brand:"Samsung",grade:"B",price:15300,mrp:21700,warranty:"6 months",rating:4.2,reviews:143},
{id:511,name:"ASUS TUF Gaming 24 (2K)",cat:"monitor",brand:"ASUS",grade:"B",price:17400,mrp:35500,warranty:"6 months",rating:4.8,reviews:264},
{id:512,name:"ASUS ProArt 27 4K (FHD)",cat:"monitor",brand:"ASUS",grade:"B",price:7800,mrp:14600,warranty:"6 months",rating:4.7,reviews:307},
{id:513,name:"ASUS ROG Swift 27 (FHD)",cat:"monitor",brand:"ASUS",grade:"A",price:7100,mrp:10200,warranty:"6 months",rating:4.4,reviews:65},
{id:514,name:"ASUS ROG Swift 27 (2K)",cat:"monitor",brand:"ASUS",grade:"A",price:23900,mrp:32600,warranty:"6 months",rating:4.2,reviews:59},
{id:515,name:"ASUS ROG Swift 27 (4K)",cat:"monitor",brand:"ASUS",grade:"A",price:22500,mrp:39600,warranty:"6 months",rating:4.4,reviews:346},
{id:516,name:"BenQ PD2705U (FHD)",cat:"monitor",brand:"BenQ",grade:"B",price:14000,mrp:18300,warranty:"6 months",rating:4.4,reviews:109},
{id:517,name:"BenQ PD2705U (2K)",cat:"monitor",brand:"BenQ",grade:"A",price:30400,mrp:43400,warranty:"6 months",rating:4.3,reviews:133},
{id:518,name:"BenQ PD2705U (4K)",cat:"monitor",brand:"BenQ",grade:"B",price:28000,mrp:45500,warranty:"6 months",rating:4.5,reviews:39},
{id:519,name:"BenQ GW2785TC (FHD)",cat:"monitor",brand:"BenQ",grade:"B",price:9500,mrp:13700,warranty:"6 months",rating:4.6,reviews:319},
{id:520,name:"BenQ GW2785TC (2K)",cat:"monitor",brand:"BenQ",grade:"A",price:7000,mrp:9700,warranty:"6 months",rating:4.6,reviews:53},
{id:521,name:"BenQ GW2785TC (4K)",cat:"monitor",brand:"BenQ",grade:"A",price:15400,mrp:28200,warranty:"6 months",rating:4.5,reviews:350},
{id:522,name:"Ray-Ban Meta Wayfarer",cat:"glasses",brand:"Ray-Ban",grade:"A",price:15700,mrp:21700,warranty:"6 months",rating:4.8,reviews:201},
{id:523,name:"Ray-Ban Meta Headliner",cat:"glasses",brand:"Ray-Ban",grade:"A",price:11400,mrp:17600,warranty:"6 months",rating:4.3,reviews:149},
{id:524,name:"Amazon Echo Frames (3rd Gen)",cat:"glasses",brand:"Amazon",grade:"A",price:18400,mrp:31800,warranty:"6 months",rating:4.2,reviews:188},
{id:525,name:"DJI Mini 4 Pro (Fly More Combo)",cat:"drone",brand:"DJI",grade:"A",price:55000,mrp:89600,warranty:"6 months",rating:4.8,reviews:279},
{id:526,name:"DJI Air 3",cat:"drone",brand:"DJI",grade:"A",price:109200,mrp:210100,warranty:"6 months",rating:4.5,reviews:132},
{id:527,name:"DJI Air 3 (Fly More Combo)",cat:"drone",brand:"DJI",grade:"A",price:68000,mrp:133500,warranty:"6 months",rating:4.7,reviews:269},
{id:528,name:"DJI Mavic 3 Pro",cat:"drone",brand:"DJI",grade:"A",price:103700,mrp:179800,warranty:"6 months",rating:4.6,reviews:73},
{id:529,name:"DJI Mini 2 SE",cat:"drone",brand:"DJI",grade:"A",price:46000,mrp:85500,warranty:"6 months",rating:4.2,reviews:228},
{id:530,name:"DJI Mini 2 SE (Fly More Combo)",cat:"drone",brand:"DJI",grade:"B",price:39900,mrp:82900,warranty:"6 months",rating:4.6,reviews:316},
{id:531,name:"DJI Neo",cat:"drone",brand:"DJI",grade:"A",price:35000,mrp:52800,warranty:"6 months",rating:4.4,reviews:178},
{id:532,name:"Apple Magic Keyboard",cat:"keyboard",brand:"Apple",grade:"A",price:8500,mrp:14900,warranty:"6 months",rating:4.6,reviews:412},
{id:533,name:"Apple Magic Keyboard (Mechanical)",cat:"keyboard",brand:"Apple",grade:"B",price:3300,mrp:4500,warranty:"6 months",rating:4.6,reviews:400},
{id:534,name:"Logitech MX Keys S (Mechanical)",cat:"keyboard",brand:"Logitech",grade:"A",price:6100,mrp:11200,warranty:"6 months",rating:4.7,reviews:286},
{id:535,name:"Logitech K380",cat:"keyboard",brand:"Logitech",grade:"B",price:6800,mrp:11400,warranty:"6 months",rating:4.1,reviews:153},
{id:536,name:"Logitech K380 (Mechanical)",cat:"keyboard",brand:"Logitech",grade:"A",price:6900,mrp:12000,warranty:"6 months",rating:4.4,reviews:214},
{id:537,name:"Keychron K2 (Mechanical)",cat:"keyboard",brand:"Keychron",grade:"A",price:1600,mrp:2800,warranty:"6 months",rating:4.8,reviews:202},
{id:538,name:"Keychron K8 Pro",cat:"keyboard",brand:"Keychron",grade:"B",price:4900,mrp:7100,warranty:"6 months",rating:4.5,reviews:368},
{id:539,name:"Keychron Q1 (Mechanical)",cat:"keyboard",brand:"Keychron",grade:"B",price:10000,mrp:18000,warranty:"6 months",rating:4.7,reviews:176},
{id:540,name:"Razer BlackWidow V4",cat:"keyboard",brand:"Razer",grade:"B",price:7000,mrp:11900,warranty:"6 months",rating:4.3,reviews:120},
{id:541,name:"Razer Huntsman Mini",cat:"keyboard",brand:"Razer",grade:"B",price:9000,mrp:14400,warranty:"6 months",rating:4.4,reviews:40},
{id:542,name:"Razer Huntsman Mini (Mechanical)",cat:"keyboard",brand:"Razer",grade:"A",price:2100,mrp:3100,warranty:"6 months",rating:4.5,reviews:81},
{id:543,name:"Logitech MX Master 3S (Wired)",cat:"mouse",brand:"Logitech",grade:"A",price:1200,mrp:1700,warranty:"6 months",rating:4.8,reviews:114},
{id:544,name:"Logitech MX Anywhere 3S (Wired)",cat:"mouse",brand:"Logitech",grade:"B",price:1000,mrp:2000,warranty:"6 months",rating:4.7,reviews:152},
{id:545,name:"Logitech G502 Hero",cat:"mouse",brand:"Logitech",grade:"B",price:6300,mrp:9500,warranty:"6 months",rating:4.8,reviews:360},
{id:546,name:"Logitech G502 Hero (Wired)",cat:"mouse",brand:"Logitech",grade:"B",price:5500,mrp:9200,warranty:"6 months",rating:4.2,reviews:254},
{id:547,name:"Logitech G Pro X",cat:"mouse",brand:"Logitech",grade:"B",price:5000,mrp:6800,warranty:"6 months",rating:4.8,reviews:395},
{id:548,name:"Apple Magic Mouse",cat:"mouse",brand:"Apple",grade:"A",price:5700,mrp:7500,warranty:"6 months",rating:4.8,reviews:411},
{id:549,name:"Razer Basilisk V3 (Wired)",cat:"mouse",brand:"Razer",grade:"B",price:7400,mrp:9600,warranty:"6 months",rating:4.7,reviews:404},
{id:550,name:"TP-Link Archer AX73 (WiFi 5)",cat:"router",brand:"TP-Link",grade:"A",price:8300,mrp:13800,warranty:"6 months",rating:4.1,reviews:141},
{id:551,name:"TP-Link Archer AX55 (WiFi 6)",cat:"router",brand:"TP-Link",grade:"B",price:13400,mrp:20500,warranty:"6 months",rating:4.4,reviews:190},
{id:552,name:"TP-Link Archer AX55 (WiFi 5)",cat:"router",brand:"TP-Link",grade:"A",price:22800,mrp:33100,warranty:"6 months",rating:4.5,reviews:331},
{id:553,name:"TP-Link Deco X50 (WiFi 6)",cat:"router",brand:"TP-Link",grade:"A",price:1900,mrp:3000,warranty:"6 months",rating:4.6,reviews:203},
{id:554,name:"TP-Link Deco X50 (WiFi 5)",cat:"router",brand:"TP-Link",grade:"A",price:14500,mrp:21000,warranty:"6 months",rating:4.2,reviews:44},
{id:555,name:"ASUS RT-AX86U (WiFi 6)",cat:"router",brand:"ASUS",grade:"B",price:12400,mrp:23800,warranty:"6 months",rating:4.3,reviews:376},
{id:556,name:"ASUS RT-AX88U (WiFi 5)",cat:"router",brand:"ASUS",grade:"A",price:9300,mrp:18200,warranty:"6 months",rating:4.7,reviews:319},
{id:557,name:"ASUS ZenWiFi (WiFi 6)",cat:"router",brand:"ASUS",grade:"B",price:6600,mrp:11700,warranty:"6 months",rating:4.6,reviews:163},
{id:558,name:"ASUS ZenWiFi (WiFi 5)",cat:"router",brand:"ASUS",grade:"B",price:19200,mrp:29000,warranty:"6 months",rating:4.1,reviews:374},
{id:559,name:"Netgear Orbi RBK752 (WiFi 6)",cat:"router",brand:"Netgear",grade:"A",price:22100,mrp:37500,warranty:"6 months",rating:4.5,reviews:355},
{id:560,name:"Netgear Orbi RBK752 (WiFi 5)",cat:"router",brand:"Netgear",grade:"B",price:7200,mrp:13600,warranty:"6 months",rating:4.8,reviews:104},
{id:561,name:"Xiaomi Router AX3000 (WiFi 6)",cat:"router",brand:"Xiaomi",grade:"B",price:6100,mrp:10900,warranty:"6 months",rating:4.7,reviews:298},
{id:562,name:"Xiaomi AX6000 (WiFi 6)",cat:"router",brand:"Xiaomi",grade:"B",price:6000,mrp:8400,warranty:"6 months",rating:4.3,reviews:169},
{id:563,name:"Xiaomi AX6000 (WiFi 5)",cat:"router",brand:"Xiaomi",grade:"B",price:18900,mrp:26900,warranty:"6 months",rating:4.3,reviews:72},
{id:564,name:"Anker PowerCore 20000 PD (10000mAh)",cat:"powerbank",brand:"Anker",grade:"A",price:3000,mrp:6000,warranty:"6 months",rating:4.2,reviews:111},
{id:565,name:"Anker PowerCore 20000 PD (20000mAh)",cat:"powerbank",brand:"Anker",grade:"B",price:3800,mrp:5500,warranty:"6 months",rating:4.1,reviews:89},
{id:566,name:"Anker PowerCore 20000 PD (27000mAh)",cat:"powerbank",brand:"Anker",grade:"A",price:2600,mrp:4000,warranty:"6 months",rating:4.6,reviews:246},
{id:567,name:"Anker PowerCore 10000 (10000mAh)",cat:"powerbank",brand:"Anker",grade:"A",price:5700,mrp:7600,warranty:"6 months",rating:4.4,reviews:102},
{id:568,name:"Anker PowerCore 10000 (20000mAh)",cat:"powerbank",brand:"Anker",grade:"A",price:800,mrp:1200,warranty:"6 months",rating:4.3,reviews:408},
{id:569,name:"Anker PowerCore 10000 (27000mAh)",cat:"powerbank",brand:"Anker",grade:"A",price:2800,mrp:5200,warranty:"6 months",rating:4.7,reviews:78},
{id:570,name:"Anker Prime 27650 (10000mAh)",cat:"powerbank",brand:"Anker",grade:"B",price:2900,mrp:4500,warranty:"6 months",rating:4.5,reviews:14},
{id:571,name:"Anker Prime 27650 (20000mAh)",cat:"powerbank",brand:"Anker",grade:"A",price:4800,mrp:7200,warranty:"6 months",rating:4.1,reviews:176},
{id:572,name:"Xiaomi Power Bank 3i 20000 (10000mAh)",cat:"powerbank",brand:"Xiaomi",grade:"A",price:5200,mrp:6700,warranty:"6 months",rating:4.7,reviews:127},
{id:573,name:"Xiaomi Power Bank 3i 20000 (27000mAh)",cat:"powerbank",brand:"Xiaomi",grade:"A",price:1300,mrp:2000,warranty:"6 months",rating:4.6,reviews:97},
{id:574,name:"Xiaomi HyperSonic 10000 (10000mAh)",cat:"powerbank",brand:"Xiaomi",grade:"A",price:1800,mrp:3600,warranty:"6 months",rating:4.5,reviews:278},
{id:575,name:"Xiaomi HyperSonic 10000 (20000mAh)",cat:"powerbank",brand:"Xiaomi",grade:"B",price:2500,mrp:4800,warranty:"6 months",rating:4.9,reviews:187},
{id:576,name:"Ambrane 27000mAh (10000mAh)",cat:"powerbank",brand:"Ambrane",grade:"A",price:1300,mrp:2600,warranty:"6 months",rating:4.8,reviews:218},
{id:577,name:"Ambrane 27000mAh (20000mAh)",cat:"powerbank",brand:"Ambrane",grade:"A",price:3500,mrp:7200,warranty:"6 months",rating:4.3,reviews:23},
{id:578,name:"Ambrane 27000mAh (27000mAh)",cat:"powerbank",brand:"Ambrane",grade:"A",price:1500,mrp:2200,warranty:"6 months",rating:4.6,reviews:31},
{id:579,name:"Ambrane Stylo 20000 (10000mAh)",cat:"powerbank",brand:"Ambrane",grade:"B",price:4600,mrp:7500,warranty:"6 months",rating:4.1,reviews:36},
{id:580,name:"Meta Quest 3 (128GB)",cat:"vr",brand:"Meta",grade:"A",price:49500,mrp:76600,warranty:"6 months",rating:4.2,reviews:141},
{id:581,name:"Meta Quest 3 (256GB)",cat:"vr",brand:"Meta",grade:"A",price:27900,mrp:48900,warranty:"6 months",rating:4.6,reviews:166},
{id:582,name:"Meta Quest 3 (512GB)",cat:"vr",brand:"Meta",grade:"A",price:67900,mrp:108800,warranty:"6 months",rating:4.6,reviews:370},
{id:583,name:"Meta Quest 3S (128GB)",cat:"vr",brand:"Meta",grade:"A",price:50300,mrp:89100,warranty:"6 months",rating:4.2,reviews:70},
{id:584,name:"Meta Quest 3S (512GB)",cat:"vr",brand:"Meta",grade:"A",price:26300,mrp:48200,warranty:"6 months",rating:4.8,reviews:115},
{id:585,name:"Meta Quest 2 (128GB)",cat:"vr",brand:"Meta",grade:"B",price:44400,mrp:60700,warranty:"6 months",rating:4.5,reviews:118},
{id:586,name:"Meta Quest 2 (512GB)",cat:"vr",brand:"Meta",grade:"A",price:17400,mrp:22400,warranty:"6 months",rating:4.2,reviews:68},
{id:587,name:"Sony PlayStation VR2 (512GB)",cat:"vr",brand:"Sony",grade:"A",price:77800,mrp:124200,warranty:"6 months",rating:4.7,reviews:63},
{id:588,name:"HTC Vive XR Elite (512GB)",cat:"vr",brand:"HTC",grade:"B",price:36300,mrp:56600,warranty:"6 months",rating:4.2,reviews:101},
{id:589,name:"Amazon Kindle Paperwhite (32GB)",cat:"ereader",brand:"Amazon",grade:"B",price:11700,mrp:21000,warranty:"6 months",rating:4.2,reviews:400},
{id:590,name:"Amazon Kindle (11th Gen) (16GB)",cat:"ereader",brand:"Amazon",grade:"A",price:16800,mrp:28700,warranty:"6 months",rating:4.4,reviews:236},
{id:591,name:"Amazon Kindle Oasis (8GB)",cat:"ereader",brand:"Amazon",grade:"A",price:10300,mrp:19200,warranty:"6 months",rating:4.2,reviews:217},
{id:592,name:"Amazon Kindle Oasis (16GB)",cat:"ereader",brand:"Amazon",grade:"B",price:8400,mrp:15900,warranty:"6 months",rating:4.7,reviews:256},
{id:593,name:"Amazon Kindle Scribe (32GB)",cat:"ereader",brand:"Amazon",grade:"A",price:25400,mrp:34700,warranty:"6 months",rating:4.4,reviews:314},
{id:594,name:"Kobo Clara 2E (8GB)",cat:"ereader",brand:"Kobo",grade:"A",price:18900,mrp:29200,warranty:"6 months",rating:4.6,reviews:410},
{id:595,name:"Kobo Clara 2E (16GB)",cat:"ereader",brand:"Kobo",grade:"A",price:15200,mrp:29400,warranty:"6 months",rating:4.7,reviews:78},
{id:596,name:"Kobo Clara 2E (32GB)",cat:"ereader",brand:"Kobo",grade:"B",price:5500,mrp:10700,warranty:"6 months",rating:4.5,reviews:44},
{id:597,name:"Kobo Libra 2 (8GB)",cat:"ereader",brand:"Kobo",grade:"B",price:4200,mrp:7400,warranty:"6 months",rating:4.6,reviews:404},
{id:598,name:"Apple Mac Mini M2 (256GB)",cat:"desktop",brand:"Apple",grade:"B",price:106600,mrp:171100,warranty:"6 months",rating:4.7,reviews:60},
{id:599,name:"Apple Mac Mini M2 (512GB)",cat:"desktop",brand:"Apple",grade:"A",price:109100,mrp:161300,warranty:"6 months",rating:4.6,reviews:209},
{id:600,name:"Apple Mac Mini M2 (1TB)",cat:"desktop",brand:"Apple",grade:"A",price:149400,mrp:195700,warranty:"6 months",rating:4.6,reviews:92},
{id:601,name:"Apple Mac Mini M2 Pro (256GB)",cat:"desktop",brand:"Apple",grade:"B",price:85700,mrp:165000,warranty:"6 months",rating:4.2,reviews:263},
{id:602,name:"Apple Mac Mini M2 Pro (512GB)",cat:"desktop",brand:"Apple",grade:"B",price:82500,mrp:107900,warranty:"6 months",rating:4.3,reviews:341},
{id:603,name:"Apple Mac Mini M2 Pro (1TB)",cat:"desktop",brand:"Apple",grade:"A",price:35800,mrp:55700,warranty:"6 months",rating:4.7,reviews:241},
{id:604,name:"Apple iMac 24 M3 (256GB)",cat:"desktop",brand:"Apple",grade:"B",price:104300,mrp:152200,warranty:"6 months",rating:4.9,reviews:393},
{id:605,name:"Apple iMac 24 M3 (1TB)",cat:"desktop",brand:"Apple",grade:"B",price:27200,mrp:44400,warranty:"6 months",rating:4.1,reviews:58},
{id:606,name:"HP All-in-One 24 (512GB)",cat:"desktop",brand:"HP",grade:"B",price:83500,mrp:124400,warranty:"6 months",rating:4.1,reviews:126},
{id:607,name:"HP Pavilion Desktop (256GB)",cat:"desktop",brand:"HP",grade:"A",price:122700,mrp:192300,warranty:"6 months",rating:4.6,reviews:378},
{id:608,name:"HP Pavilion Desktop (512GB)",cat:"desktop",brand:"HP",grade:"A",price:72600,mrp:93100,warranty:"6 months",rating:4.4,reviews:336},
{id:609,name:"HP Omen 45L (256GB)",cat:"desktop",brand:"HP",grade:"A",price:75700,mrp:133000,warranty:"6 months",rating:4.1,reviews:96},
{id:610,name:"HP Omen 45L (512GB)",cat:"desktop",brand:"HP",grade:"B",price:44300,mrp:63000,warranty:"6 months",rating:4.3,reviews:73},
{id:611,name:"Dell OptiPlex Tower (256GB)",cat:"desktop",brand:"Dell",grade:"B",price:48000,mrp:85000,warranty:"6 months",rating:4.2,reviews:224},
{id:612,name:"Dell OptiPlex Tower (512GB)",cat:"desktop",brand:"Dell",grade:"A",price:36900,mrp:67300,warranty:"6 months",rating:4.5,reviews:349},
{id:613,name:"Dell OptiPlex Tower (1TB)",cat:"desktop",brand:"Dell",grade:"A",price:34500,mrp:70300,warranty:"6 months",rating:4.1,reviews:388},
{id:614,name:"Dell XPS Desktop (256GB)",cat:"desktop",brand:"Dell",grade:"B",price:119700,mrp:188400,warranty:"6 months",rating:4.5,reviews:102},
{id:615,name:"Dell XPS Desktop (1TB)",cat:"desktop",brand:"Dell",grade:"A",price:41200,mrp:62100,warranty:"6 months",rating:4.6,reviews:176},
{id:616,name:"Dell Inspiron AIO (256GB)",cat:"desktop",brand:"Dell",grade:"B",price:70400,mrp:144800,warranty:"6 months",rating:4.8,reviews:402},
{id:617,name:"Dell Inspiron AIO (512GB)",cat:"desktop",brand:"Dell",grade:"B",price:61100,mrp:124900,warranty:"6 months",rating:4.5,reviews:80},
{id:618,name:"Dell Inspiron AIO (1TB)",cat:"desktop",brand:"Dell",grade:"A",price:116900,mrp:169300,warranty:"6 months",rating:4.7,reviews:172},
{id:619,name:"Samsung T9 Portable SSD (1TB)",cat:"storage",brand:"Samsung",grade:"A",price:10900,mrp:15700,warranty:"6 months",rating:4.4,reviews:356},
{id:620,name:"Samsung T9 Portable SSD (2TB)",cat:"storage",brand:"Samsung",grade:"A",price:7600,mrp:12300,warranty:"6 months",rating:4.6,reviews:375},
{id:621,name:"Samsung T9 Portable SSD (4TB)",cat:"storage",brand:"Samsung",grade:"B",price:8400,mrp:13200,warranty:"6 months",rating:4.6,reviews:353},
{id:622,name:"WD My Passport (1TB)",cat:"storage",brand:"WD",grade:"B",price:2600,mrp:4200,warranty:"6 months",rating:4.1,reviews:86},
{id:623,name:"WD My Passport (2TB)",cat:"storage",brand:"WD",grade:"A",price:5100,mrp:7300,warranty:"6 months",rating:4.7,reviews:158},
{id:624,name:"WD Elements (1TB)",cat:"storage",brand:"WD",grade:"A",price:8300,mrp:15300,warranty:"6 months",rating:4.3,reviews:289},
{id:625,name:"WD Elements (2TB)",cat:"storage",brand:"WD",grade:"B",price:3400,mrp:5700,warranty:"6 months",rating:4.6,reviews:299},
{id:626,name:"WD Black SN850X (2TB)",cat:"storage",brand:"WD",grade:"A",price:6800,mrp:12400,warranty:"6 months",rating:4.7,reviews:159},
{id:627,name:"SanDisk Extreme Portable (1TB)",cat:"storage",brand:"SanDisk",grade:"B",price:6700,mrp:10300,warranty:"6 months",rating:4.7,reviews:362},
{id:628,name:"SanDisk Extreme Portable (2TB)",cat:"storage",brand:"SanDisk",grade:"A",price:3800,mrp:4900,warranty:"6 months",rating:4.3,reviews:329},
{id:629,name:"SanDisk Ultra Dual (2TB)",cat:"storage",brand:"SanDisk",grade:"A",price:8200,mrp:14400,warranty:"6 months",rating:4.6,reviews:398},
{id:630,name:"SanDisk Ultra Dual (4TB)",cat:"storage",brand:"SanDisk",grade:"A",price:3900,mrp:7200,warranty:"6 months",rating:4.9,reviews:162},
{id:631,name:"Seagate Backup Plus (1TB)",cat:"storage",brand:"Seagate",grade:"A",price:3500,mrp:7100,warranty:"6 months",rating:4.7,reviews:73},
{id:632,name:"Seagate Backup Plus (2TB)",cat:"storage",brand:"Seagate",grade:"B",price:5300,mrp:8600,warranty:"6 months",rating:4.2,reviews:311},
{id:633,name:"Seagate One Touch (1TB)",cat:"storage",brand:"Seagate",grade:"B",price:7800,mrp:15600,warranty:"6 months",rating:4.1,reviews:177},
{id:634,name:"Seagate One Touch (2TB)",cat:"storage",brand:"Seagate",grade:"A",price:10200,mrp:14800,warranty:"6 months",rating:4.7,reviews:293},
{id:635,name:"Seagate One Touch (4TB)",cat:"storage",brand:"Seagate",grade:"B",price:9000,mrp:12600,warranty:"6 months",rating:4.2,reviews:46},
{id:636,name:"Seagate Expansion (2TB)",cat:"storage",brand:"Seagate",grade:"A",price:8400,mrp:12800,warranty:"6 months",rating:4.4,reviews:121},
{id:637,name:"Blue Yeti (USB)",cat:"mic",brand:"Blue",grade:"B",price:6000,mrp:12200,warranty:"6 months",rating:4.6,reviews:255},
{id:638,name:"Blue Snowball (USB)",cat:"mic",brand:"Blue",grade:"B",price:13900,mrp:19600,warranty:"6 months",rating:4.6,reviews:330},
{id:639,name:"Blue Snowball (XLR)",cat:"mic",brand:"Blue",grade:"A",price:14100,mrp:27400,warranty:"6 months",rating:4.4,reviews:419},
{id:640,name:"Rode NT-USB Mini (XLR)",cat:"mic",brand:"Rode",grade:"A",price:20000,mrp:28700,warranty:"6 months",rating:4.8,reviews:406},
{id:641,name:"Rode PodMic (USB)",cat:"mic",brand:"Rode",grade:"A",price:12400,mrp:19600,warranty:"6 months",rating:4.3,reviews:345},
{id:642,name:"Rode PodMic (XLR)",cat:"mic",brand:"Rode",grade:"A",price:3800,mrp:7700,warranty:"6 months",rating:4.2,reviews:407},
{id:643,name:"Rode Wireless GO II (USB)",cat:"mic",brand:"Rode",grade:"A",price:19400,mrp:25500,warranty:"6 months",rating:4.6,reviews:408},
{id:644,name:"Rode Wireless GO II (XLR)",cat:"mic",brand:"Rode",grade:"B",price:6000,mrp:8400,warranty:"6 months",rating:4.8,reviews:391},
{id:645,name:"Shure MV7 (USB)",cat:"mic",brand:"Shure",grade:"B",price:19400,mrp:28500,warranty:"6 months",rating:4.2,reviews:39},
{id:646,name:"Shure MV7 (XLR)",cat:"mic",brand:"Shure",grade:"B",price:17700,mrp:23300,warranty:"6 months",rating:4.8,reviews:144},
{id:647,name:"Shure SM7B (USB)",cat:"mic",brand:"Shure",grade:"B",price:16900,mrp:25600,warranty:"6 months",rating:4.4,reviews:211}
];

const CAT_ICON = {phone:"📱",laptop:"💻",tablet:"📲",watch:"⌚",glasses:"🕶️",console:"🎮",earbuds:"🎧",headphone:"🎧",camera:"📷",printer:"🖨️",speaker:"🔊",tv:"📺",drone:"🚁",monitor:"🖥️",keyboard:"⌨️",mouse:"🖱️",router:"📶",powerbank:"🔋",projector:"📽️",vr:"🥽",ereader:"📖",desktop:"🖥️",storage:"💾",mic:"🎙️"};

const BASE_VALUE = {phone:70000,laptop:110000,tablet:60000,watch:42000,glasses:30000,console:50000,earbuds:20000,headphone:30000,camera:120000,printer:16000,speaker:25000,tv:90000,drone:120000,monitor:35000,keyboard:9000,mouse:6000,router:15000,powerbank:4000,projector:60000,vr:45000,ereader:12000,desktop:80000,storage:9000,mic:14000};

const COND = {Excellent:0.78,Good:0.62,Average:0.45,Damaged:0.22};
const AGE = {"< 6 months":1.0,"6–12 months":0.88,"1–2 years":0.72,"2–3 years":0.55,"3+ years":0.38};

const REPAIRS = {
 phone:[["Screen replacement",2499],["Battery replacement",1499],["Charging port",899],["Back glass",1799],["Water damage service",2999]],
 laptop:[["Screen replacement",5499],["Battery replacement",3299],["Keyboard",1799],["Hinge repair",1499],["SSD upgrade (fit)",999]],
 tablet:[["Screen replacement",3999],["Battery replacement",2199],["Charging port",999],["Speaker",899]],
 watch:[["Screen replacement",2799],["Battery replacement",1299],["Strap & buckle",599],["Crown / button",1099]],
 glasses:[["Lens replacement",1999],["Frame repair",1299],["Battery / charging",1499],["Speaker / mic",1199]],
 console:[["HDMI port",2799],["Overheating service",1499],["Controller drift",899],["Disc drive",2499]],
 earbuds:[["Charging case",1299],["Single bud replace",1599],["Battery service",899]],
 headphone:[["Driver / speaker",1299],["Headband / cushion",699],["Cable / jack",499],["Battery",999]],
 camera:[["Sensor cleaning",1499],["Shutter mechanism",3999],["LCD screen",2799],["Lens mount",2299]],
 printer:[["Print head",1999],["Roller / feed",999],["Full service",1299],["Cartridge sensor",899]],
 speaker:[["Driver replacement",1499],["Battery",999],["Aux / port",599],["Bluetooth board",1299]],
 tv:[["Panel service",6999],["Backlight strips",3499],["Power board",2499],["Main board",2999]],
 drone:[["Propeller / motor",1999],["Gimbal repair",4499],["Battery",3299],["Camera module",3999]],
 monitor:[["Panel replacement",4499],["Power board",1799],["Stand / hinge",999],["Port repair",899]],
 keyboard:[["Switch / key repair",699],["Cable / USB",499],["Battery",599]],
 mouse:[["Click / switch",499],["Sensor",699],["Battery / cable",399]],
 router:[["Port repair",699],["Power adapter",499],["Antenna",599]],
 powerbank:[["Battery cell",899],["Port repair",499],["Board",699]],
 projector:[["Lamp / LED",3999],["Fan / cooling",1499],["Focus mechanism",1999],["Port board",1299]],
 vr:[["Lens replacement",2999],["Strap / cushion",999],["Controller",1999],["Battery",1499]],
 ereader:[["Screen replacement",2999],["Battery",1499],["Charging port",899]],
 desktop:[["SSD / HDD fit",999],["RAM upgrade",799],["PSU replacement",2499],["Full service",1499]],
 storage:[["Data recovery",2999],["Enclosure / port",699],["Firmware service",1299]],
 mic:[["Capsule repair",1499],["USB / cable",599],["Stand / mount",499]],
};

// default specs per category for the detail view
const SPECS = {
 phone:["5G / 4G","Dual SIM","Fast charging"],laptop:["SSD storage","Backlit keyboard","Wi-Fi 6"],
 tablet:["Wi-Fi","Stylus support","Long battery"],watch:["GPS","Heart-rate","Water resistant"],
 glasses:["Open-ear audio","Touch controls","Built-in camera"],console:["4K gaming","SSD","HDR"],
 earbuds:["ANC","Bluetooth 5.3","Wireless charging"],headphone:["ANC","40h battery","Bluetooth"],
 camera:["Mirrorless","4K video","Interchangeable lens"],printer:["Wireless","Duplex","Mobile print"],
 speaker:["Bluetooth","Waterproof","Long battery"],tv:["4K UHD","Smart OS","HDR"],
 drone:["4K camera","GPS","Obstacle sensing"],monitor:["High refresh","IPS panel","Slim bezel"],
 keyboard:["Wireless","Backlit","Multi-device"],mouse:["Wireless","Ergonomic","Precision sensor"],
 router:["Wi-Fi 6","Dual band","Gigabit"],powerbank:["Fast charge","USB-C PD","High capacity"],
 projector:["Full HD","Bright lamp","HDMI"],vr:["Standalone","Hand tracking","High-res"],
 ereader:["E-ink","Backlight","Weeks of battery"],desktop:["Compact","Fast CPU","Expandable"],
 storage:["Portable","Fast transfer","Durable"],mic:["USB / XLR","Cardioid","Studio quality"],
};


function deviceArt(cat){
  const dark = (typeof state!=="undefined" && state.theme==="dark");
  const a = dark ? "#FF3B43" : "#EA1B25";
  const s = dark ? "#2A1416" : "#FDECEC";
  const W=(inner)=>`<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'><rect width='120' height='120' rx='16' fill='${s}'/>${inner}</svg>`;
  const A={
    phone:`<rect x='44' y='26' width='32' height='68' rx='7' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='48' y='34' width='24' height='44' rx='2' fill='${s}'/><circle cx='60' cy='86' r='3' fill='${a}'/>`,
    tablet:`<rect x='36' y='28' width='48' height='64' rx='6' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='41' y='34' width='38' height='48' rx='2' fill='${s}'/><circle cx='60' cy='87' r='2.6' fill='${a}'/>`,
    laptop:`<rect x='34' y='34' width='52' height='34' rx='3' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='38' y='38' width='44' height='26' rx='1.5' fill='${s}'/><path d='M28 70h64l5 10H23z' fill='#fff' stroke='${a}' stroke-width='2.5' stroke-linejoin='round'/>`,
    desktop:`<rect x='30' y='30' width='44' height='40' rx='4' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='35' y='35' width='34' height='30' rx='2' fill='${s}'/><rect x='78' y='34' width='14' height='52' rx='3' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='85' cy='42' r='2' fill='${a}'/><rect x='44' y='72' width='16' height='8' fill='${a}'/>`,
    monitor:`<rect x='28' y='30' width='64' height='40' rx='4' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='33' y='35' width='54' height='30' rx='2' fill='${s}'/><rect x='54' y='72' width='12' height='10' fill='${a}'/><rect x='44' y='82' width='32' height='5' rx='2' fill='${a}'/>`,
    watch:`<rect x='46' y='40' width='28' height='30' rx='7' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='50' y='45' width='20' height='20' rx='4' fill='${s}'/><path d='M52 40l3-14h10l3 14M52 70l3 14h10l3-14' fill='none' stroke='${a}' stroke-width='2.5'/>`,
    glasses:`<circle cx='44' cy='60' r='13' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='76' cy='60' r='13' fill='#fff' stroke='${a}' stroke-width='2.5'/><path d='M57 60h6M31 56l-6-4M89 56l6-4' stroke='${a}' stroke-width='2.5' fill='none'/>`,
    console:`<rect x='30' y='46' width='60' height='28' rx='14' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='44' cy='60' r='4' fill='${a}'/><path d='M40 56v8M36 60h8' stroke='${a}' stroke-width='2.2'/><circle cx='74' cy='56' r='2.6' fill='${a}'/><circle cx='80' cy='62' r='2.6' fill='${a}'/>`,
    earbuds:`<path d='M48 40c-6 0-9 6-9 14s4 18 9 18 6-8 6-14' fill='#fff' stroke='${a}' stroke-width='2.5'/><path d='M72 40c6 0 9 6 9 14s-4 18-9 18-6-8-6-14' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='46' cy='50' r='3' fill='${a}'/><circle cx='74' cy='50' r='3' fill='${a}'/>`,
    headphone:`<path d='M32 64v-6a28 28 0 0 1 56 0v6' fill='none' stroke='${a}' stroke-width='3'/><rect x='26' y='62' width='12' height='22' rx='5' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='82' y='62' width='12' height='22' rx='5' fill='#fff' stroke='${a}' stroke-width='2.5'/>`,
    camera:`<rect x='30' y='44' width='60' height='38' rx='6' fill='#fff' stroke='${a}' stroke-width='2.5'/><path d='M46 44l5-7h18l5 7' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='60' cy='63' r='11' fill='${s}' stroke='${a}' stroke-width='2.5'/><circle cx='60' cy='63' r='4' fill='${a}'/>`,
    printer:`<rect x='38' y='34' width='44' height='18' rx='2' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='30' y='52' width='60' height='24' rx='4' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='40' y='72' width='40' height='16' rx='2' fill='${s}' stroke='${a}' stroke-width='2.5'/><circle cx='80' cy='62' r='2.6' fill='${a}'/>`,
    speaker:`<rect x='44' y='30' width='32' height='60' rx='8' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='60' cy='48' r='6' fill='${s}' stroke='${a}' stroke-width='2'/><circle cx='60' cy='72' r='10' fill='${s}' stroke='${a}' stroke-width='2.2'/><circle cx='60' cy='72' r='3' fill='${a}'/>`,
    tv:`<rect x='24' y='30' width='72' height='44' rx='4' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='29' y='35' width='62' height='34' rx='2' fill='${s}'/><rect x='50' y='78' width='20' height='4' rx='2' fill='${a}'/><path d='M44 86h32' stroke='${a}' stroke-width='3' stroke-linecap='round'/>`,
    drone:`<rect x='52' y='52' width='16' height='16' rx='4' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='36' cy='42' r='9' fill='none' stroke='${a}' stroke-width='2.2'/><circle cx='84' cy='42' r='9' fill='none' stroke='${a}' stroke-width='2.2'/><circle cx='36' cy='78' r='9' fill='none' stroke='${a}' stroke-width='2.2'/><circle cx='84' cy='78' r='9' fill='none' stroke='${a}' stroke-width='2.2'/><path d='M44 50l-6-6M76 50l6-6M44 70l-6 6M76 70l6 6' stroke='${a}' stroke-width='2.2'/>`,
    keyboard:`<rect x='24' y='44' width='72' height='32' rx='5' fill='#fff' stroke='${a}' stroke-width='2.5'/><path d='M32 53h8M46 53h8M60 53h8M74 53h8M32 62h8M46 62h26M74 62h6' stroke='${a}' stroke-width='2.4' stroke-linecap='round'/>`,
    mouse:`<rect x='46' y='34' width='28' height='52' rx='14' fill='#fff' stroke='${a}' stroke-width='2.5'/><path d='M60 38v16' stroke='${a}' stroke-width='2.2'/><rect x='57' y='44' width='6' height='8' rx='3' fill='${a}'/>`,
    router:`<rect x='30' y='56' width='60' height='20' rx='5' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='42' cy='66' r='2.5' fill='${a}'/><path d='M50 56v-18M70 56v-18' stroke='${a}' stroke-width='2.4'/><path d='M46 40a6 6 0 0 1 8 0M66 40a6 6 0 0 1 8 0' fill='none' stroke='${a}' stroke-width='2.2'/>`,
    powerbank:`<rect x='42' y='28' width='36' height='64' rx='8' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='50' y='38' width='20' height='8' rx='2' fill='${s}'/><path d='M62 56l-8 12h8l-2 10 10-14h-8z' fill='${a}'/>`,
    projector:`<rect x='28' y='46' width='56' height='30' rx='6' fill='#fff' stroke='${a}' stroke-width='2.5'/><circle cx='44' cy='61' r='8' fill='${s}' stroke='${a}' stroke-width='2.2'/><circle cx='44' cy='61' r='3' fill='${a}'/><path d='M84 54l10-4v22l-10-4z' fill='${s}' stroke='${a}' stroke-width='2'/>`,
    vr:`<rect x='26' y='46' width='68' height='30' rx='12' fill='#fff' stroke='${a}' stroke-width='2.5'/><path d='M52 60a8 8 0 0 1 16 0' fill='${s}'/><path d='M26 54l-6-6M94 54l6-6' stroke='${a}' stroke-width='2.4'/>`,
    ereader:`<rect x='38' y='26' width='44' height='68' rx='6' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='44' y='34' width='32' height='44' rx='2' fill='${s}'/><path d='M48 40h24M48 48h24M48 56h18' stroke='${a}' stroke-width='2' stroke-linecap='round'/>`,
    storage:`<rect x='32' y='40' width='56' height='40' rx='6' fill='#fff' stroke='${a}' stroke-width='2.5'/><rect x='40' y='48' width='40' height='8' rx='2' fill='${s}'/><circle cx='46' cy='68' r='3' fill='${a}'/><rect x='56' y='65' width='24' height='6' rx='3' fill='${s}'/>`,
    mic:`<rect x='52' y='28' width='16' height='34' rx='8' fill='#fff' stroke='${a}' stroke-width='2.5'/><path d='M44 54a16 16 0 0 0 32 0' fill='none' stroke='${a}' stroke-width='2.5'/><path d='M60 70v12M50 86h20' stroke='${a}' stroke-width='2.5' stroke-linecap='round'/>`,
  };
  return W(A[cat]||A.phone);
}
function artBg(cat){ return "url(data:image/svg+xml,"+encodeURIComponent(deviceArt(cat)).replace(/'/g,"%27")+")"; }
/* ================= STATE ================= */
const state = {
  theme:"light", tab:"home", filter:"all", brand:"all", sort:"pop", search:"",
  cart:[], cartOpen:false, payOpen:false, active:null, acctMenu:false,
  accounts:[], user:null, listings:[], orders:[],
  reviews:{}, // { productId: [ {name, rating, text, date} ] }
  reviewDraft:{rating:0, text:""},
  coupon:null, couponInput:"", buyLimit:60,
  auth:null, // {view, step, sentCode}
  toast:"", toastT:null,
};

const inr = n => "₹"+Number(n).toLocaleString("en-IN");
const grade = g => g==="A"?"A — Superb":g==="B"?"B — Good":g;
const esc = s => String(s).replace(/[&<>"']/g,m=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[m]));
const BRANDS = [...new Set(PRODUCTS.map(p=>p.brand))].sort();

// ===== Request store (session) + Excel + multi-step wizard =====
state.requests = [];                 // all submitted Buy/Sell/Repair/Order requests
state.wiz = null;                    // active wizard: {type, step, data, product}
const REQ_FIELDS = ["Request Type","Request ID","Full Name","Phone Number","Email","Address","City","State","Country","PIN Code","Product Category","Brand","Model","Condition","IMEI/Serial Number","Notes","Status","Submission Date"];

function newReqId(type){ return type.slice(0,3).toUpperCase()+Date.now().toString().slice(-7); }

function reqToRow(r){
  return {
    "Request Type": r.type, "Request ID": r.id, "Full Name": r.name, "Phone Number": r.phone,
    "Email": r.email, "Address": r.address, "City": r.city, "State": r.state, "Country": r.country,
    "PIN Code": r.pin, "Product Category": r.category, "Brand": r.brand, "Model": r.model,
    "Condition": r.condition||"-", "IMEI/Serial Number": r.imei||"-", "Notes": r.notes||"-",
    "Status": r.status||"Pending", "Submission Date": r.date
  };
}

// Build & download a real .xlsx for one request (or an array of requests)
function downloadExcel(reqs, filename){
  const rows = (Array.isArray(reqs)?reqs:[reqs]).map(reqToRow);
  if(typeof XLSX !== "undefined"){
    const ws = XLSX.utils.json_to_sheet(rows, {header:REQ_FIELDS});
    ws["!cols"] = REQ_FIELDS.map(h=>({wch: Math.max(h.length+2, 16)}));
    const wb = XLSX.utils.book_new();
    XLSX.utils.book_append_sheet(wb, ws, "Requests");
    XLSX.writeFile(wb, filename);
  } else {
    // Fallback: CSV (opens directly in Excel) if the xlsx library didn't load
    const esc = v => `"${String(v==null?"":v).replace(/"/g,'""')}"`;
    const csv = [REQ_FIELDS.map(esc).join(","), ...rows.map(r=>REQ_FIELDS.map(h=>esc(r[h])).join(","))].join("\r\n");
    const blob = new Blob(["\ufeff"+csv], {type:"text/csv;charset=utf-8;"});
    const a=document.createElement("a"); a.href=URL.createObjectURL(blob);
    a.download = filename.replace(/\.xlsx$/i, ".csv"); document.body.appendChild(a); a.click();
    setTimeout(()=>{ URL.revokeObjectURL(a.href); a.remove(); }, 100);
  }
}

// Email the request as text (mailto can't attach the file)
function emailRequest(r){
  const subject = `New ${r.type} Request — ${r.id}`;
  const lines = REQ_FIELDS.map(f=>`${f}: ${reqToRow(r)[f]}`).join("\n");
  const body = `A new ${r.type} request was submitted on TechSwap.\n\n`+
    lines+
    `\n\n(An Excel copy was downloaded on the customer's device. Please attach it if available.)`;
  // Open Gmail compose in the browser, pre-filled to support email.
  const gmail = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(SUPPORT_EMAIL)}&su=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
  window.open(gmail, "_blank");
}

// ---- Wizard ----
function openWizard(type, product){
  state.wiz = { type, step:1, product:product||null, data:{
    name:"", phone:"", email:"", address:"", city:"", state:"", country:"India", pin:"",
    category: product?product.cat:(type==="Repair"?"phone":"phone"), brand: product?product.brand:"", model: product?product.name:"",
    condition:"Good", description:"", imei:"", pickupDate:"", notes:"",
    storage:"", accessories:"", expectedPrice:"", deviceAge:"1–2 years", physical:"No major damage", issue:""
  }};
  go("wizard");
}
const WIZ_STEPS = { Buy:3, Order:3, Sell:3, Repair:3 };
function wizSet(k,v){ state.wiz.data[k]=v; }
function wizNext(){
  if(!wizValidateStep()) return;
  const max=WIZ_STEPS[state.wiz.type]||3;
  if(state.wiz.step<max){ state.wiz.step++; render(); window.scrollTo(0,0); }
  else submitWizard();
}
function wizBack(){ if(state.wiz.step>1){ state.wiz.step--; render(); window.scrollTo(0,0);} }

function wizValidateStep(){
  const d=state.wiz.data, s=state.wiz.step;
  if(s===1){
    if(!d.name.trim()) return toastF("Enter your full name");
    if(d.phone.length<10) return toastF("Enter a valid 10-digit phone");
    if(!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(d.email)) return toastF("Enter a valid email");
  }
  if(s===2){
    if(!d.address.trim()) return toastF("Enter your address");
    if(!d.city.trim()) return toastF("Enter your city");
    if(!d.state.trim()) return toastF("Enter your state");
    if(d.pin.length<6) return toastF("Enter a 6-digit PIN code");
  }
  if(s===3){
    if(!d.brand.trim()||!d.model.trim()) return toastF("Enter brand and model");
  }
  return true;
}
function toastF(m){ toast(m); return false; }

function submitWizard(){
  const d=state.wiz.data; const type=state.wiz.type;
  const r={ id:newReqId(type), type, status:"Pending", date:new Date().toLocaleString("en-IN"),
    name:d.name.trim(), phone:d.phone, email:d.email.trim(), address:d.address.trim(),
    city:d.city.trim(), state:d.state.trim(), country:d.country.trim(), pin:d.pin,
    category:(CATS.find(c=>c.id===d.category)||{}).name||d.category, brand:d.brand.trim(), model:d.model.trim(),
    condition:d.condition, imei:d.imei.trim(),
    notes:[d.description,d.notes,d.issue,d.storage&&("Storage: "+d.storage),d.accessories&&("Accessories: "+d.accessories),d.expectedPrice&&("Expected ₹"+d.expectedPrice),d.deviceAge&&("Age: "+d.deviceAge),d.physical,d.pickupDate&&("Pickup: "+d.pickupDate),state.wiz.product&&("Product: "+state.wiz.product.name+" @ "+inr(state.wiz.product.price))].filter(Boolean).join(" | ")
  };
  state.requests.unshift(r);
  // 1) generate + download the Excel  2) open email to you
  try{ downloadExcel(r, `${type}_Request_${r.id}.xlsx`); }catch(e){ console.error(e); }
  emailRequest(r);
  state.wiz = { done:true, type, id:r.id };
  render(); window.scrollTo(0,0);
}



/* ===== Integrations ===== */
// Your Google Form (Sell & Repair requests open this pre-fillable form in a new tab).
const GOOGLE_FORM_URL = "https://docs.google.com/forms/d/e/1FAIpQLSddpO5aeSv_-k6E9vwLZ6zrAFivOJTFVebgcdjc8HhdrSD1-w/viewform?usp=header";
// Volt Wave careers application (file uploads handled by Google Forms)
const CAREERS_FORM_URL = "https://docs.google.com/forms/d/e/1FAIpQLSeULMldUdoFWGkbnB5HmqGTYB4tqF1UyW3UFibUbrlfDDQe4w/viewform?usp=publish-editor";
// COD orders are emailed here via the customer's mail app.
const SUPPORT_EMAIL = "supportorder.voltwave@gmail.com";

// ===== Order tracking / Shadowfax =====
// The Shadowfax API key must NOT go in this file (it'd be public + Shadowfax blocks browser calls).
// Instead, deploy a small backend that holds the key and talks to Shadowfax, then put its URL here.
// The tracking page calls: SHADOWFAX_ENDPOINT + "/track?orderId=XXXX" → your backend → Shadowfax.
// Leave "" to track using this session's local order records only.
const SHADOWFAX_ENDPOINT = "";
state.trackId = "";       // value typed in the tracking box
state.trackResult = null; // last lookup result

// ===== Discount codes (no expiry — always valid). type: "pct" = % off, "flat" = ₹ off =====
const COUPONS = {
  "TECH8":     { type:"pct",  value:8,    label:"8% off your order" },
  "VOLT8":     { type:"pct",  value:8,    label:"8% off your order" },
  "WELCOME8":  { type:"pct",  value:8,    label:"8% off for new shoppers" },
  "SWAP8":     { type:"pct",  value:8,    label:"8% off your order" },
  "SAVE8":     { type:"pct",  value:8,    label:"8% off your order" },
  "FIRST8":    { type:"pct",  value:8,    label:"8% off your first order" },
  "FEST8":     { type:"pct",  value:8,    label:"8% festive discount" },
  "EXTRA8":    { type:"pct",  value:8,    label:"Extra 8% off" },
};

// ===== COD auto-email to your inbox (Formspree) =====
// Get a free endpoint at https://formspree.io (sign up with supportorder.voltwave@gmail.com,
// create a form, confirm the verification email). Paste the endpoint below.
// When set, every COD order is emailed to you automatically — no mail app, no customer action.
const COD_FORMSPREE = ""; // e.g. "https://formspree.io/f/xxxxxxx"

/* ===== COD orders → Google Sheet (via a Google Form) =====
   1) Make a Google Form with fields: Order ID, Customer Name, Phone, Address, Items, Total.
   2) Responses tab → Sheets icon → creates ONE spreadsheet that collects every COD order.
   3) Form ⋮ → "Get pre-filled link", fill samples, copy the link, and read the entry.XXXX ids.
   Paste your form's /formResponse URL and the 6 entry ids below. Leave COD_FORM_ACTION "" to
   keep using email only. */
const COD_FORM_ACTION = ""; // e.g. "https://docs.google.com/forms/d/e/FORM_ID/formResponse"
// Your COD Google Form (used to OPEN the form when auto-submit IDs aren't set yet):
const COD_FORM_VIEW = "https://docs.google.com/forms/d/e/1FAIpQLSenS7nrpoODxd88haphzEhvjmbGqrAcYv20DVNQFoj2bBo9pw/viewform?usp=dialog";
const COD_FIELDS = {
  orderId:  "entry.0000000001",
  name:     "entry.0000000002",
  phone:    "entry.0000000003",
  address:  "entry.0000000004",
  items:    "entry.0000000005",
  total:    "entry.0000000006",
};
// ===== RAZORPAY =====
// Paste your PUBLIC Key ID here (rzp_test_xxx or rzp_live_xxx). This is safe in the browser.
// ⚠️ NEVER paste your Key SECRET here — keep it private. Only the Key ID goes in the HTML.
const RAZORPAY_KEY_ID = "rzp_live_T3M1FDZnq3Heee";
function genCode(){ const ch="ABCDEFGHJKLMNPQRSTUVWXYZ23456789"; let s=""; for(let i=0;i<6;i++) s+=ch[Math.floor(Math.random()*ch.length)]; return s; }

function toast(msg){ state.toast=msg; render(); clearTimeout(state.toastT); state.toastT=setTimeout(()=>{state.toast="";render();},2400); }
function requireLogin(fn){ if(state.user) return fn(); toast("Please log in first"); state.auth={view:"login",step:1,sentCode:""}; render(); }

function allBuyable(){ return [...state.listings, ...PRODUCTS]; }
function shownProducts(){
  let list = allBuyable().filter(p =>
    (state.filter==="all"||p.cat===state.filter) &&
    (state.brand==="all"||p.brand===state.brand) &&
    (!state.search || p.name.toLowerCase().includes(state.search.toLowerCase())));
  list = [...list].sort((a,b)=>
    state.sort==="low"?a.price-b.price:
    state.sort==="high"?b.price-a.price:
    state.sort==="rate"?(b.rating||0)-(a.rating||0):(b.reviews||0)-(a.reviews||0));
  return list;
}

/* ================= ACTIONS ================= */
function go(tab){ state.tab=tab; state.acctMenu=false; window.scrollTo(0,0); render(); }
function setFilter(f){ state.filter=f; state.buyLimit=60; render(); }
function addToCart(id){ const p=allBuyable().find(x=>String(x.id)===String(id)); if(!p)return; if(!state.cart.find(i=>String(i.id)===String(id))) state.cart.push({...p,qty:1}); toast("Added to cart"); }
function removeCart(id){ state.cart=state.cart.filter(i=>String(i.id)!==String(id)); render(); }
function cartSubtotal(){ return state.cart.reduce((s,i)=>s+i.price*i.qty,0); }
function cartDiscount(){
  if(!state.coupon) return 0;
  const c=COUPONS[state.coupon]; if(!c) return 0;
  const sub=cartSubtotal();
  const d = c.type==="pct" ? Math.round(sub*c.value/100) : Math.min(c.value, sub);
  return d;
}
function cartTotal(){ return Math.max(0, cartSubtotal()-cartDiscount()); }
function applyCoupon(){
  const code=(state.couponInput||"").trim().toUpperCase();
  if(!code){ toast("Enter a code"); return; }
  if(!COUPONS[code]){ toast("Invalid or expired code"); return; }
  state.coupon=code; toast(COUPONS[code].label+" applied!"); render();
}
function removeCoupon(){ state.coupon=null; state.couponInput=""; render(); }
function checkout(){ requireLogin(()=>{ if(!state.cart.length)return; state.payOpen=true; render(); }); }

// Razorpay path (demo): record order as paid.
function loadRazorpaySdk(){
  return new Promise((resolve,reject)=>{
    if(window.Razorpay) return resolve();
    const s=document.createElement("script");
    s.src="https://checkout.razorpay.com/v1/checkout.js";
    s.onload=()=>resolve(); s.onerror=()=>reject(new Error("Failed to load Razorpay"));
    document.body.appendChild(s);
  });
}

async function payRazorpay(){
  const total=cartTotal();
  const receipt="TS"+Date.now().toString().slice(-7);
  const u=state.user||{name:"Customer",phone:""};

  // ---- Key ID present → open the REAL Razorpay popup directly from the HTML ----
  if(RAZORPAY_KEY_ID){
    try{
      toast("Opening Razorpay…");
      await loadRazorpaySdk();
      const rzp=new window.Razorpay({
        key:RAZORPAY_KEY_ID, amount:Math.round(total*100), currency:"INR",
        name:"TechSwap", description:"Refurbished device purchase",
        prefill:{name:u.name, contact:u.phone||""}, theme:{color:"#EA1B25"},
        handler: (resp)=>{ recordOrder(receipt,total,"Paid · Razorpay",resp.razorpay_payment_id); },
        modal:{ ondismiss: ()=>toast("Payment cancelled") }
      });
      rzp.on("payment.failed", ()=>toast("Payment failed"));
      state.payOpen=false; render(); rzp.open();
    }catch(e){ console.error(e); toast("Couldn't open Razorpay — check your Key ID / internet"); }
    return;
  }

  // ---- No key yet → demo so you can preview the flow ----
  recordOrder(receipt,total,"Paid · Razorpay (demo)","");
  toast("Demo payment recorded — add RAZORPAY_KEY_ID for real payments");
}

/* ================= DISCOUNT-CODE OFFERS ================= */
// Paste each offer's Razorpay PAYMENT LINK below (from Razorpay dashboard → Payment Links).
// e.g. link:"https://rzp.io/l/yourlink". Leave "" to use the Key-ID popup / demo instead.
const OFFERS = [
  { id:"new8",  title:"New Shopper", off:"8% off", price:120,
    tag:"For new shoppers", desc:"Get 8% off your first purchase.",
    link:"https://rzp.io/rzp/JFY3gJFB",
    points:["Use it only one time","Only ₹120","Code sent to your email"] },
  { id:"fest6", title:"Festival Saver", off:"6% off", price:300,
    tag:"Festival special", desc:"Use this offer any festival time.",
    link:"https://rzp.io/rzp/7vSTZT1",
    points:["Use it any festival time","Only ₹300","Code sent to your email"] },
  { id:"allcodes", title:"All Offer Codes", off:"All codes", price:4200,
    tag:"Best value", desc:"Get every discount code we offer.",
    link:"https://rzp.io/rzp/NI2OgY0",
    points:["Unlimited customer support","Only ₹4200","24/7 toll-free support"] },
];
state.offerDone = null; // {offer, paymentId, ref}

async function buyOffer(offerId){
  requireLogin(async ()=>{
    const offer = OFFERS.find(o=>o.id===offerId); if(!offer) return;
    const ref = "OFR"+Date.now().toString().slice(-7);
    const u = state.user || {name:"Customer", phone:""};
    // 1) Razorpay Payment Link → open it in a new tab, then show the "email us" step.
    if(offer.link){
      window.open(offer.link, "_blank");
      offerPaid(offer, ref, "(paid via payment link)");
      return;
    }
    // 2) Key ID popup if configured
    if(RAZORPAY_KEY_ID){
      try{
        toast("Opening Razorpay…");
        await loadRazorpaySdk();
        const rzp=new window.Razorpay({
          key:RAZORPAY_KEY_ID, amount:Math.round(offer.price*100), currency:"INR",
          name:"TechSwap Offers", description:offer.title+" — "+offer.off,
          prefill:{name:u.name, contact:u.phone||""}, theme:{color:"#EA1B25"},
          handler:(resp)=>{ offerPaid(offer, ref, resp.razorpay_payment_id); },
          modal:{ ondismiss: ()=>toast("Payment cancelled") }
        });
        rzp.on("payment.failed", ()=>toast("Payment failed"));
        rzp.open();
      }catch(e){ console.error(e); toast("Couldn't open Razorpay — check Key ID / internet"); }
    } else {
      // 3) demo
      offerPaid(offer, ref, "(demo — no key set)");
    }
  });
}

function offerPaid(offer, ref, paymentId){
  state.offerDone = { offer, ref, paymentId, date:new Date().toLocaleString("en-IN"), name:(state.user||{}).name||"-", phone:(state.user||{}).phone||"-" };
  state.tab="offers"; render();
}

// Customer emails their payment details to you so you can send back the code.
function emailOfferPayment(){
  const d=state.offerDone; if(!d) return;
  const subject = `Discount Code Request — ${d.offer.title} (${d.ref})`;
  const body =
    `I have purchased a discount code. Please email me the code.\n\n`+
    `Offer: ${d.offer.title+" — "+d.offer.off}\n`+
    `Amount paid: ${inr(d.offer.price)}\n`+
    `Reference: ${d.ref}\n`+
    `Razorpay Payment ID: ${d.paymentId}\n`+
    `Name: ${d.name}\n`+
    `Phone: ${d.phone}\n`+
    `Date: ${d.date}\n\n`+
    `(I am attaching a screenshot of my payment.)`;
  // Open Gmail compose in the browser, pre-filled to support email.
  const gmail = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(SUPPORT_EMAIL)}&su=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
  window.open(gmail, "_blank");
  toast("Gmail opened — attach your screenshot and press Send");
}

function emailOrder(o, u){
  const items = o.items.map(i=>`• ${i.name} — ${inr(i.price)}`).join("\n");
  const lines = [
    `=== ORDER ===`,
    `Order ID: ${o.id}`,
    `Date: ${o.date}`,
    `Payment: ${o.method}${o.status?" ("+o.status+")":""}`,
    o.paymentId?`Payment ID: ${o.paymentId}`:``,
    ``,
    `Items:`,
    items,
    ``,
    `Total: ${inr(o.total)}`,
    ``,
    `=== CUSTOMER ===`,
    `Name: ${u.name||"-"}`,
    `Phone: ${u.phone||"-"}`,
    o.address?`Address: ${o.address}`:``,
  ].filter(l=>l!==``||true);
  const subject = encodeURIComponent(`New Order ${o.id} — TechSwap`);
  const body = encodeURIComponent("New purchase order\n\n"+lines.join("\n"));
  const a=document.createElement("a"); a.href=`mailto:${SUPPORT_EMAIL}?subject=${subject}&body=${body}`;
  document.body.appendChild(a); a.click(); a.remove();
}

function recordOrder(id,total,status,paymentId){
  const o={id,items:[...state.cart],total,date:new Date().toLocaleDateString("en-IN"),status,method:"Razorpay",paymentId:paymentId||""};
  state.orders.unshift(o);
  const u = state.user || {name:"Customer", phone:"-"};
  if(status.indexOf("demo")===-1) emailOrder(o, u);   // email real paid orders to you
  state.cart=[]; state.coupon=null; state.couponInput=""; state.cartOpen=false; state.payOpen=false;
  if(status.indexOf("demo")===-1) toast("Payment successful · order emailed to us");
  render();
}

// Cash on Delivery: submit to your Google Sheet (via Form) if configured; else open email.
function postCodToSheet(o, u){
  // Silent submit to Google Forms (no-cors). Lands as a new row in your linked sheet.
  try{
    const fd = new FormData();
    fd.append(COD_FIELDS.orderId, o.id);
    fd.append(COD_FIELDS.name, u.name);
    fd.append(COD_FIELDS.phone, u.phone || "-");
    fd.append(COD_FIELDS.address, o.address || "-");
    fd.append(COD_FIELDS.items, o.items.map(i=>`${i.name} (${inr(i.price)})`).join(", "));
    fd.append(COD_FIELDS.total, inr(o.total));
    fetch(COD_FORM_ACTION, { method:"POST", mode:"no-cors", body: fd });
    return true;
  }catch(e){ console.error(e); return false; }
}

function postCodToEmail(o, u){
  // Auto-emails the order to supportorder.voltwave@gmail.com via Formspree. No mail app opens.
  try{
    fetch(COD_FORMSPREE, {
      method:"POST",
      headers:{ "Content-Type":"application/json", "Accept":"application/json" },
      body: JSON.stringify({
        _subject: `New COD Order ${o.id} — TechSwap`,
        email: SUPPORT_EMAIL,
        OrderID: o.id,
        Customer: u.name,
        Phone: u.phone || "-",
        Address: o.address || "-",
        Items: o.items.map(i=>`${i.name} (${inr(i.price)})`).join(", "),
        Total: inr(o.total),
        Date: o.date
      })
    });
    return true;
  }catch(e){ console.error(e); return false; }
}

function payCOD(){
  const addr = window.prompt("Cash on Delivery — enter your full delivery address (with pincode):", "");
  if(addr===null) return; // cancelled
  const id="TS"+Date.now().toString().slice(-7);
  const u = state.user || {name:"Guest", phone:"-"};
  const o={id,items:[...state.cart],total:cartTotal(),date:new Date().toLocaleDateString("en-IN"),status:"COD · order placed",method:"COD",address:addr};

  // Open your COD Google Form; copy the order details so the customer can paste them in.
  const summary =
    `Order ID: ${id}\n`+
    `Customer: ${u.name}\n`+
    `Phone: ${u.phone||"-"}\n`+
    `Delivery address: ${addr||"-"}\n`+
    `Items: ${o.items.map(i=>`${i.name} (${inr(i.price)})`).join(", ")}\n`+
    `Total (pay on delivery): ${inr(o.total)}`;
  try{ if(navigator.clipboard && navigator.clipboard.writeText){ navigator.clipboard.writeText(summary).catch(()=>{}); } }catch(e){}
  window.open(COD_FORM_VIEW, "_blank");
  toast("COD order placed — form opened, details copied to paste in");

  state.orders.unshift(o); state.cart=[]; state.coupon=null; state.couponInput=""; state.cartOpen=false; state.payOpen=false; render();
}

// Sell / Repair requests: open the Google Form in a new tab (prefilled summary copied to clipboard).
function submitToForm(summary){
  requireLogin(()=>{
    try{ if(navigator.clipboard && navigator.clipboard.writeText){ navigator.clipboard.writeText(summary).catch(()=>{}); } }catch(e){}
    window.open(GOOGLE_FORM_URL, "_blank");
    toast("Opening request form — details copied to paste in");
  });
}

/* ================= RENDER HELPERS ================= */
function cardHtml(p,cta){
  const off = p.mrp>p.price?Math.round((1-p.price/p.mrp)*100):0;
  return `<div class="card">
    <div onclick="openProduct('${p.id}')" style="cursor:pointer">
      <div class="cardimg" style="background-image:${artBg(p.cat)}">${off>0?`<span class="offtag">${off}% off</span>`:""}</div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px">
        <span class="gradepill">${grade(p.grade)}</span>
        ${p.reviews>0?`<span style="font-size:12px;color:var(--sub)">★ ${p.rating}</span>`:""}
      </div>
      <div style="font-weight:700;font-size:14.5px;margin-bottom:6px;line-height:1.3">${esc(p.name)}</div>
      <div style="display:flex;align-items:baseline;gap:8px"><span class="price">${inr(p.price)}</span>${p.mrp>p.price?`<span class="mrp">${inr(p.mrp)}</span>`:""}</div>
      <div style="color:var(--sub);font-size:12px;margin-top:4px">${esc(p.warranty)} warranty</div>
    </div>
    ${cta?`<button class="cta btn" style="width:100%;justify-content:center;margin-top:12px;padding:10px" onclick="requireLogin(()=>{addToCart('${p.id}');render();})">Add to Cart</button>`:""}
  </div>`;
}

function sectionHead(t,s){ return `<div class="sectionhead" style="margin-bottom:18px"><h2>${t}</h2>${s?`<p>${s}</p>`:""}</div>`; }
/* ================= PAGES ================= */
function homePage(){
  const deals = PRODUCTS.filter(p=>p.grade==="A").slice(0,8);
  return `
  <section class="hero">
    <div class="pillrow"><span class="pill">♻️ 2.4M+ devices traded</span><span class="pill">⚡ Instant quote</span><span class="pill">🚚 Free pickup</span></div>
    <h1>Sell, buy &amp; repair tech</h1>
    <p>Best price for your old device, quality-checked refurbished gear with warranty, and fixed-price repairs — all in one place.</p>
    <div class="bigsearch">
      <span style="color:var(--sub)">🔍</span>
      <input id="heroSearch" placeholder="Search — e.g. iPhone 15, MacBook Air, PS5…" onkeydown="if(event.key==='Enter'){doSearch(this.value)}">
      <button onclick="doSearch(document.getElementById('heroSearch').value)">Search</button>
    </div>
    <div class="quickrow"><span style="color:#fff;opacity:.85;font-size:13px;font-weight:600">Popular:</span>
      ${["iPhone","Samsung","MacBook","PS5","AirPods"].map(t=>`<button class="quick btn" onclick="doSearch('${t}')">${t}</button>`).join("")}
    </div>
  </section>

  <section style="margin-top:-34px;position:relative;z-index:5"><div class="wrap" style="padding:0 20px">
    <div class="catstrip">
      ${CATS.map(c=>`<button class="catitem btn" onclick="setFilter('${c.id}');go('buy')"><span class="caticon">${CAT_ICON[c.id]||"📦"}</span><span>${c.name}</span></button>`).join("")}
    </div>
  </div></section>

  <div class="wrap" style="padding-bottom:80px">
    <section style="margin-top:44px"><div class="actions">
      <button class="action btn" style="background:var(--brand)" onclick="go('sell')"><div class="lbl">Got old tech?</div><div class="big">Sell for instant cash</div><span class="go">Get a quote →</span></button>
      <button class="action btn" style="background:var(--ink)" onclick="go('buy')"><div class="lbl" style="opacity:.8">Save up to 50%</div><div class="big">Buy refurbished</div><span class="go" style="background:var(--brand)">Shop now →</span></button>
      <button class="action btn" style="background:var(--lime);color:#06301c" onclick="go('repair')"><div class="lbl" style="opacity:.85">Cracked or slow?</div><div class="big">Repair your device</div><span class="go" style="background:rgba(0,0,0,.15)">Book repair →</span></button>
    </div></section>

    <section style="margin-top:50px">${sectionHead("Top deals","Hand-picked, fully warrantied")}<div class="grid">${deals.map(p=>cardHtml(p,false)).join("")}</div></section>

    <section class="tradein" style="margin-top:50px">
      <h2 style="margin:0 0 4px;font-size:24px">Sell in three steps</h2><p style="color:var(--sub);margin:0 0 24px">Quote to cash, usually same day.</p>
      <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:16px" class="actions">
        ${[["📱","Tell us about it","Pick model & condition for an instant price."],["🚚","Free pickup","We collect at your door, free."],["💸","Get paid","UPI, bank, or gift card — your choice."]].map((s,i)=>`<div class="step"><div class="stepnum">${i+1}</div><div style="font-size:22px">${s[0]}</div><div style="font-weight:700;margin:10px 0 4px">${s[1]}</div><div style="color:var(--sub);font-size:14px">${s[2]}</div></div>`).join("")}
      </div>
    </section>

    <section class="stats" style="margin-top:50px">
      ${[["2.4M+","Devices traded"],["32-point","Quality check"],["4.7★","Avg. rating"],["180+","Service cities"]].map(s=>`<div><div class="n">${s[0]}</div><div class="l">${s[1]}</div></div>`).join("")}
    </section>

    <section style="margin-top:50px">${sectionHead("What people say","")}<div class="grid" style="grid-template-columns:repeat(3,1fr)">
      ${[["Sold my old Pixel in 20 minutes, money hit UPI before lunch.","Aarav, Pune"],["The refurb MacBook looked brand new. Warranty gave me confidence.","Meera, Bengaluru"],["Screen repair was quick and half the price of the service centre.","Rohit, Delhi"]].map(q=>`<div class="quotecard"><div style="color:var(--lime);margin-bottom:8px">★★★★★</div><p style="margin:0 0 12px;font-size:15px;line-height:1.6">"${q[0]}"</p><div style="color:var(--sub);font-size:13px;font-weight:600">${q[1]}</div></div>`).join("")}
    </div></section>
  </div>`;
}

/* ============ Multi-step wizard page ============ */
function wizardPage(){
  const w=state.wiz;
  if(!w) { go("home"); return ""; }
  if(w.done){
    return `<section style="padding-top:48px;max-width:560px;margin:0 auto;text-align:center">
      <div style="width:84px;height:84px;border-radius:50%;background:var(--lime);display:grid;place-items:center;margin:0 auto 22px;font-size:42px">✓</div>
      <h2 style="font-size:28px;margin:0 0 8px">Request submitted!</h2>
      <p style="color:var(--sub);font-size:16px;margin:0 0 6px">Your ${w.type} request <b style="color:var(--ink)">#${w.id}</b> has been received.</p>
      <p style="color:var(--sub);font-size:14px;margin:0 0 24px">An Excel file was downloaded with your details, and your email app opened to send it to our team.</p>
      <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap">
        <button class="cta btn" onclick="state.wiz=null;go('home')">Back to home</button>
        <button class="ghost btn" onclick="state.wiz=null;go('buy')">Continue shopping</button>
      </div>
    </section>`;
  }
  const d=w.data, step=w.step, max=WIZ_STEPS[w.type]||3;
  const pct=Math.round((step/max)*100);
  const inpf=(label,key,ph,extra)=>field(label,`<input class="select" style="padding:12px 13px" placeholder="${ph||""}" value="${esc(d[key]||"")}" oninput="wizSet('${key}',this.value)" ${extra||""}>`);
  const numf=(label,key,ph,max)=>field(label,`<input class="select" style="padding:12px 13px" inputmode="numeric" placeholder="${ph||""}" value="${esc(d[key]||"")}" oninput="wizSet('${key}',this.value.replace(/[^0-9]/g,'')${max?".slice(0,"+max+")":""})">`);

  let body="";
  if(step===1){
    body=`<div style="font-weight:800;font-size:17px;margin-bottom:16px">Contact details</div>
      <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
        ${inpf("Full name","name","Your full name")}
        ${field("Phone number",`<input class="select" style="padding:12px 13px" inputmode="numeric" placeholder="10-digit" value="${esc(d.phone)}" oninput="wizSet('phone',this.value.replace(/[^0-9]/g,'').slice(0,10))">`)}
        ${inpf("Email address","email","you@email.com",'type="email"')}
        ${field("Preferred pickup date",`<input type="date" class="select" style="padding:11px 13px" value="${esc(d.pickupDate)}" onchange="wizSet('pickupDate',this.value)">`)}
      </div>`;
  } else if(step===2){
    body=`<div style="font-weight:800;font-size:17px;margin-bottom:16px">Address</div>
      ${field("Complete home address",`<textarea rows="2" class="select" style="padding:12px 13px;resize:vertical;font-family:inherit" placeholder="House / street / area" oninput="wizSet('address',this.value)">${esc(d.address)}</textarea>`)}
      <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
        ${inpf("City","city","City")}
        ${inpf("State / Province","state","State")}
        ${inpf("Country","country","Country")}
        ${numf("PIN code","pin","6-digit",6)}
      </div>`;
  } else {
    // step 3 — product/device details (varies by type)
    const catChips = `<div style="display:flex;gap:8px;flex-wrap:wrap">${CATS.map(c=>`<button class="chip btn ${d.category===c.id?"on":""}" onclick="wizSet('category','${c.id}');render()">${c.name}</button>`).join("")}</div>`;
    let extra="";
    if(w.type==="Repair"){
      extra=`${field("Device condition",`<select class="select" onchange="wizSet('condition',this.value)">${["Fully Functional Except Issue","Partially Working","Not Working"].map(k=>`<option ${d.condition===k?"selected":""}>${k}</option>`).join("")}</select>`)}
        ${field("Device age",`<select class="select" onchange="wizSet('deviceAge',this.value)">${Object.keys(AGE).map(k=>`<option ${d.deviceAge===k?"selected":""}>${k}</option>`).join("")}</select>`)}
        ${field("Physical damage",`<select class="select" onchange="wizSet('physical',this.value)">${["No major damage","Minor scratches","Cracked screen","Dents","Water damage"].map(k=>`<option ${d.physical===k?"selected":""}>${k}</option>`).join("")}</select>`)}
        ${field("Issue description",`<textarea rows="3" class="select" style="padding:12px 13px;resize:vertical;font-family:inherit" placeholder="Describe the problem in detail…" oninput="wizSet('issue',this.value)">${esc(d.issue)}</textarea>`)}`;
    } else if(w.type==="Sell"){
      extra=`${inpf("Storage variant","storage","e.g. 128GB")}
        ${field("Condition",`<select class="select" onchange="wizSet('condition',this.value)">${["Like New","Excellent","Good","Fair","Damaged"].map(k=>`<option ${d.condition===k?"selected":""}>${k}</option>`).join("")}</select>`)}
        ${inpf("Accessories available","accessories","Box, charger, bill…")}
        ${numf("Expected price (₹)","expectedPrice","Your price")}
        <p style="color:var(--sub);font-size:13px;margin:4px 0 0">📷 Keep device photos ready — attach them to the email or share at pickup.</p>`;
    } else {
      // Buy / Order
      extra=`${field("Condition (refurbished grade)",`<select class="select" onchange="wizSet('condition',this.value)">${["A — Superb","B — Good"].map(k=>`<option ${d.condition===k?"selected":""}>${k}</option>`).join("")}</select>`)}
        ${w.product?`<div class="panel" style="background:var(--chip);border:none;margin-top:6px">
          <div style="font-weight:700">${esc(w.product.name)}</div>
          <div style="display:flex;justify-content:space-between;margin-top:8px;font-size:14px"><span style="color:var(--sub)">Price</span><span>${inr(w.product.price)}</span></div>
          <div style="display:flex;justify-content:space-between;font-size:14px"><span style="color:var(--sub)">Shipping</span><span>${inr(99)}</span></div>
          <div style="display:flex;justify-content:space-between;font-weight:800;margin-top:6px;border-top:1px solid var(--line);padding-top:8px"><span>Total</span><span>${inr(w.product.price+99)}</span></div>
        </div>`:""}`;
    }
    body=`<div style="font-weight:800;font-size:17px;margin-bottom:16px">${w.type==="Repair"?"Device & issue":w.type==="Sell"?"Device details":"Product details"}</div>
      ${field("Product category",catChips)}
      <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
        ${inpf("Brand","brand","e.g. Apple")}
        ${inpf("Model","model","e.g. iPhone 13")}
        ${inpf("IMEI / Serial (if applicable)","imei","Optional")}
        ${inpf("Additional notes","notes","Anything else")}
      </div>
      ${extra}`;
  }

  return `<section style="padding-top:28px;max-width:760px;margin:0 auto">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px">
      <h2 style="margin:0;font-size:24px">${w.type} request</h2>
      <button class="linkbtn" onclick="state.wiz=null;go('home')">Cancel</button>
    </div>
    <div style="color:var(--sub);font-size:14px;margin-bottom:14px">Step ${step} of ${max}</div>
    <div style="height:8px;background:var(--chip);border-radius:99px;overflow:hidden;margin-bottom:24px"><div style="height:100%;width:${pct}%;background:linear-gradient(90deg,var(--brand),var(--brand2));transition:width .3s"></div></div>
    <div class="panel">${body}</div>
    <div style="display:flex;justify-content:space-between;margin-top:18px">
      <button class="ghost btn" onclick="wizBack()" ${step===1?'style="visibility:hidden"':""}>← Back</button>
      <button class="cta btn" onclick="wizNext()">${step<max?"Continue →":"Submit & download Excel"}</button>
    </div>
  </section>`;
}

/* ============ Admin dashboard ============ */
function adminPage(){
  const r=state.requests;
  const by=t=>r.filter(x=>x.type===t).length;
  const stat=(label,val,color)=>`<div class="panel" style="text-align:center"><div style="font-size:34px;font-weight:800;color:${color||"var(--brand)"}">${val}</div><div style="color:var(--sub);font-size:13px;margin-top:2px">${label}</div></div>`;
  return `<section style="padding-top:28px">
    ${sectionHead("Admin dashboard","Session submissions · download all as Excel")}
    <div class="grid" style="grid-template-columns:repeat(4,1fr);margin-bottom:14px">
      ${stat("Total Orders",by("Order")+by("Buy"))}
      ${stat("Repairs",by("Repair"))}
      ${stat("Sell Requests",by("Sell"))}
      ${stat("Buy Requests",by("Buy"))}
    </div>
    <div class="grid" style="grid-template-columns:repeat(3,1fr);margin-bottom:22px">
      ${stat("All Requests",r.length,"var(--ink)")}
      ${stat("Pending",r.filter(x=>x.status==="Pending").length,"#F5A623")}
      ${stat("Completed",r.filter(x=>x.status==="Completed").length,"var(--lime)")}
    </div>
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
      <h3 style="font-size:17px;margin:0">All requests</h3>
      <button class="cta btn" onclick="downloadExcel(state.requests,'TechSwap_All_Requests.xlsx')" ${r.length?"":"disabled style=\"opacity:.5\""}>⬇ Download all as Excel</button>
    </div>
    ${r.length?`<div style="overflow-x:auto"><table style="width:100%;border-collapse:collapse;font-size:13px;min-width:760px">
      <thead><tr style="text-align:left;color:var(--sub)">${["ID","Type","Name","Phone","Category","Brand/Model","Status","Date","",""].map(h=>`<th style="padding:10px 12px;border-bottom:1px solid var(--line)">${h}</th>`).join("")}</tr></thead>
      <tbody>${r.map((x,i)=>`<tr>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line);font-weight:600">${x.id}</td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)"><span class="gradepill">${x.type}</span></td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)">${esc(x.name)}</td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)">${esc(x.phone)}</td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)">${esc(x.category)}</td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)">${esc(x.brand)} ${esc(x.model)}</td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)"><span class="statuspill" style="${x.status==='Completed'?'':'color:#F5A623'}">${x.status}</span></td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line);color:var(--sub)">${x.date}</td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)"><button class="linkbtn" onclick="state.requests[${i}].status=state.requests[${i}].status==='Completed'?'Pending':'Completed';render()">${x.status==='Completed'?'↺':'✓'}</button></td>
        <td style="padding:10px 12px;border-bottom:1px solid var(--line)"><button class="linkbtn" onclick="downloadExcel(state.requests[${i}],'${x.type}_${x.id}.xlsx')">⬇</button></td>
      </tr>`).join("")}</tbody>
    </table></div>`:`<p style="color:var(--sub)">No requests yet this session. Submit a Buy/Sell/Repair/Order to see them here.</p>`}
  </section>`;
}


function buyPage(){
  const list = shownProducts();
  const shown = list.slice(0, state.buyLimit||60);
  return `<section style="padding-top:28px">
    ${sectionHead("Buy refurbished", list.length+" devices · quality-checked & warrantied")}
    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px">
      ${[["all","All"],...CATS.map(c=>[c.id,c.name])].map(([id,l])=>`<button class="chip btn ${state.filter===id?"on":""}" onclick="setFilter('${id}')">${l}</button>`).join("")}
    </div>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:22px;align-items:center">
      <input class="select" style="width:auto;min-width:180px" placeholder="🔍 Search products…" value="${esc(state.search)}" oninput="state.search=this.value;state.buyLimit=60;render()">
      <select class="select" style="width:auto" onchange="state.brand=this.value;state.buyLimit=60;render()"><option value="all">All brands</option>${BRANDS.map(b=>`<option ${state.brand===b?"selected":""}>${b}</option>`).join("")}</select>
      <select class="select" style="width:auto" onchange="state.sort=this.value;render()">
        <option value="pop" ${state.sort==="pop"?"selected":""}>Most popular</option>
        <option value="low" ${state.sort==="low"?"selected":""}>Price: low to high</option>
        <option value="high" ${state.sort==="high"?"selected":""}>Price: high to low</option>
        <option value="rate" ${state.sort==="rate"?"selected":""}>Top rated</option>
      </select>
    </div>
    ${list.length?`<div class="grid">${shown.map(p=>cardHtml(p,true)).join("")}</div>`:`<p style="color:var(--sub)">No products match these filters.</p>`}
    ${list.length>shown.length?`<div style="text-align:center;margin-top:26px"><button class="ghost btn" style="padding:12px 28px" onclick="state.buyLimit=(state.buyLimit||60)+60;render()">Load more (${list.length-shown.length} more)</button></div>`:""}
  </section>`;
}

function field(label,inner){ return `<div class="field"><label>${label}</label>${inner}</div>`; }
function field2(label,inner){ return `<div class="field"><label style="color:rgba(255,255,255,.85)">${label}</label>${inner}</div>`; }
function toggleHtml(id,on,label){ return `<button class="toggle btn" onclick="window.${id}=!window.${id};render()"><span class="knob ${on?"on":""}"><i></i></span><span style="font-size:13px;font-weight:500">${label}</span></button>`; }

// sell state on window for simplicity
window.sMode="quote"; window.sCat="phone"; window.sAge="1–2 years"; window.sCond="Good"; window.sBatt=85;
window.sScreen=true; window.sBox=true; window.sWarr=false; window.sPayout="UPI";
window.lName=""; window.lCat="phone"; window.lPrice="";
// contact / pickup details
window.cName=""; window.cPhone=""; window.cEmail=""; window.cAddr=""; window.cCity=""; window.cPin="";
// detailed sell fields
window.sBrand=""; window.sModel=""; window.sYear=""; window.sOrigPrice=""; window.sExpPrice="";
window.sFunc="Fully Working"; window.sScratch=false; window.sDent=false; window.sScreenDmg=false; window.sWater=false;
window.sAccBox=true; window.sAccCharger=true; window.sAccCable=true; window.sAccEar=false; window.sAccWarrCard=false; window.sAccBill=false;
window.sWarrExpiry=""; window.sDeclare=false;
window.sRam=""; window.sStorage=""; window.sProcessor=""; window.sImei=""; window.sStorageType="SSD"; window.sGpu=""; window.sOs="";
window.sControllers=""; window.sGames="";

function sellEstimate(){
  const cat=window.sCat;
  const CONDMULT={ "Like New":0.85, "Excellent":0.78, "Good":0.62, "Fair":0.45, "Damaged":0.22 };
  const FUNCMULT={ "Fully Working":1.0, "Minor Issues":0.85, "Major Issues":0.6, "Not Working":0.35 };
  const base=BASE_VALUE[cat]||30000;
  let v=base*(CONDMULT[window.sCond]||0.6)*(FUNCMULT[window.sFunc]||1);
  v*=0.7+(window.sBatt/100)*0.3;
  if(window.sScreenDmg) v*=0.78;
  if(window.sWater) v*=0.7;
  if(window.sScratch) v*=0.95;
  if(window.sDent) v*=0.93;
  if(window.sWarr) v*=1.06;
  if(window.sAccBox) v*=1.02; if(window.sAccBill) v*=1.02;
  if(window.sPayout.includes("Gift")) v*=1.04;
  // if the user gave an expected price, nudge toward it (within reason)
  const exp=parseInt(window.sExpPrice,10);
  if(exp&&exp>0&&exp<base) v=Math.round((v*0.8+exp*0.2));
  return Math.max(300,Math.round(v/100)*100);
}

function sellPage(){
  const hasB=["phone","laptop","tablet","watch","glasses","earbuds","headphone","speaker","drone","powerbank","vr","ereader"].includes(window.sCat);
  const hasS=["phone","laptop","tablet","watch","camera","tv","monitor","ereader","vr"].includes(window.sCat);
  const listMode = window.sMode==="list";
  const isPhone=["phone","tablet"].includes(window.sCat);
  const isComputer=["laptop","desktop"].includes(window.sCat);
  const isWatch=window.sCat==="watch";
  const isConsole=window.sCat==="console";
  const inp=(ph,key,extra)=>`<input class="select" style="padding:11px 13px" placeholder="${ph}" value="${esc(window[key]||"")}" oninput="window.${key}=this.value" ${extra||""}>`;
  const numinp=(ph,key)=>`<input class="select" style="padding:11px 13px" inputmode="numeric" placeholder="${ph}" value="${esc(window[key]||"")}" oninput="window.${key}=this.value.replace(/[^0-9]/g,'')">`;
  const quote = `
    <div class="twocol" style="display:grid;grid-template-columns:1.3fr 1fr;gap:24px;align-items:start">
      <div>
        <!-- Personal Details -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Personal details</div>
          <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
            ${field("Full name",inp("Your full name","cName"))}
            ${field("Mobile number",`<input class="select" style="padding:11px 13px" inputmode="numeric" placeholder="10-digit number" value="${esc(window.cPhone)}" oninput="window.cPhone=this.value.replace(/[^0-9]/g,'').slice(0,10)">`)}
            ${field("Email address",inp("you@email.com","cEmail",'type="email"'))}
            ${field("City",inp("City","cCity"))}
          </div>
          ${field("Pickup address",`<textarea rows="2" class="select" style="padding:11px 13px;resize:vertical;font-family:inherit" placeholder="House / street / area" oninput="window.cAddr=this.value">${esc(window.cAddr)}</textarea>`)}
          ${field("Pincode",`<input class="select" style="padding:11px 13px;max-width:160px" inputmode="numeric" placeholder="6-digit" value="${esc(window.cPin)}" oninput="window.cPin=this.value.replace(/[^0-9]/g,'').slice(0,6)">`)}
        </div>

        <!-- Device Category -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Device category</div>
          <div style="display:flex;gap:8px;flex-wrap:wrap">${CATS.map(c=>`<button class="chip btn ${window.sCat===c.id?"on":""}" onclick="window.sCat='${c.id}';render()">${c.name}</button>`).join("")}</div>
        </div>

        <!-- Device Information -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Device information</div>
          <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
            ${field("Brand",inp("e.g. Apple, Samsung","sBrand"))}
            ${field("Model name",inp("e.g. iPhone 13","sModel"))}
            ${field("Year of purchase",numinp("e.g. 2022","sYear"))}
            ${field("Original purchase price (₹)",numinp("e.g. 69900","sOrigPrice"))}
          </div>
          ${field("Current expected price (₹)",numinp("Your expected price","sExpPrice"))}
        </div>

        <!-- Condition & Function -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Condition</div>
          <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
            ${field("Device condition",`<select class="select" onchange="window.sCond=this.value;render()">${["Like New","Excellent","Good","Fair","Damaged"].map(k=>`<option ${window.sCond===k?"selected":""}>${k}</option>`).join("")}</select>`)}
            ${field("Functional status",`<select class="select" onchange="window.sFunc=this.value;render()">${["Fully Working","Minor Issues","Major Issues","Not Working"].map(k=>`<option ${window.sFunc===k?"selected":""}>${k}</option>`).join("")}</select>`)}
          </div>
          <div style="font-size:13px;font-weight:600;color:var(--sub);margin:6px 0 10px">Physical condition</div>
          <div style="display:flex;gap:16px;flex-wrap:wrap;margin-bottom:14px">
            ${toggleHtml("sScratch",window.sScratch,"Scratches")}
            ${toggleHtml("sDent",window.sDent,"Dents")}
            ${toggleHtml("sScreenDmg",window.sScreenDmg,"Screen damage")}
            ${toggleHtml("sWater",window.sWater,"Water damage")}
          </div>
          ${field("Battery health — "+window.sBatt+"%",`<input type="range" min="0" max="100" value="${window.sBatt}" style="width:100%;accent-color:var(--brand)" oninput="window.sBatt=+this.value;render()">`)}
        </div>

        <!-- Accessories -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Accessories included</div>
          <div style="display:flex;gap:16px;flex-wrap:wrap">
            ${toggleHtml("sAccBox",window.sAccBox,"Original box")}
            ${toggleHtml("sAccCharger",window.sAccCharger,"Charger")}
            ${toggleHtml("sAccCable",window.sAccCable,"Cable")}
            ${toggleHtml("sAccEar",window.sAccEar,"Earphones")}
            ${toggleHtml("sAccWarrCard",window.sAccWarrCard,"Warranty card")}
            ${toggleHtml("sAccBill",window.sAccBill,"Bill / invoice")}
          </div>
        </div>

        <!-- Warranty -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Warranty</div>
          <div style="display:flex;gap:16px;flex-wrap:wrap;align-items:center">
            ${toggleHtml("sWarr",window.sWarr,"Under warranty")}
            ${window.sWarr?`<div style="flex:1;min-width:180px">${field("Warranty expiry",`<input type="date" class="select" style="padding:10px 12px" value="${esc(window.sWarrExpiry)}" onchange="window.sWarrExpiry=this.value">`)}</div>`:""}
          </div>
        </div>

        <!-- Specifications (conditional) -->
        ${(isPhone||isComputer||isWatch||isConsole)?`<div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Specifications</div>
          <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
            ${isPhone?`${field("RAM",inp("e.g. 6GB","sRam"))}${field("Storage",inp("e.g. 128GB","sStorage"))}${field("Processor",inp("e.g. A15 Bionic","sProcessor"))}${field("IMEI number",inp("15-digit IMEI","sImei"))}`:""}
            ${isComputer?`${field("Processor",inp("e.g. Intel i5","sProcessor"))}${field("RAM",inp("e.g. 16GB","sRam"))}${field("Storage type",`<select class="select" onchange="window.sStorageType=this.value"><option ${window.sStorageType==="SSD"?"selected":""}>SSD</option><option ${window.sStorageType==="HDD"?"selected":""}>HDD</option><option ${window.sStorageType==="SSD+HDD"?"selected":""}>SSD+HDD</option></select>`)}${field("Graphics card",inp("e.g. RTX 3060","sGpu"))}${field("Operating system",inp("e.g. Windows 11","sOs"))}`:""}
            ${isWatch?`${field("Connectivity",inp("Bluetooth / Wi-Fi / LTE","sProcessor"))}${field("Battery condition",inp("e.g. Good","sStorage"))}`:""}
            ${isConsole?`${field("Storage capacity",inp("e.g. 1TB","sStorage"))}${field("Included controllers",inp("e.g. 2","sControllers"))}${field("Included games",inp("e.g. FIFA, GTA","sGames"))}`:""}
          </div>
        </div>`:""}

        <!-- Photos note + Declaration -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:8px">Device photos</div>
          <p style="color:var(--sub);font-size:13px;margin:0 0 6px">Please keep these ready — our pickup agent will verify them, and you can attach them to the confirmation email: Front, Back, Side, Screen on, Accessories, and any Damage.</p>
        </div>
        <label class="panel btn" style="display:flex;align-items:center;gap:10px;cursor:pointer;margin-bottom:4px" onclick="window.sDeclare=!window.sDeclare;render()">
          <span class="knob ${window.sDeclare?"on":""}" style="flex-shrink:0"><i></i></span>
          <span style="font-size:13px">I confirm the device belongs to me and all information provided is correct.</span>
        </label>
      </div>

      <div class="panel quote" style="position:sticky;top:90px">
        <div style="font-size:13px;opacity:.85">Estimated device value</div>
        <div style="font-size:44px;font-weight:800;margin:4px 0 2px">${inr(sellEstimate())}</div>
        <div style="font-size:13px;opacity:.85;margin-bottom:18px">via ${window.sPayout}</div>
        ${field2("Payout method",`<select class="select" style="color:var(--ink)" onchange="window.sPayout=this.value;render()">${["UPI","Bank Transfer","Amazon Pay Gift Card","Flipkart Gift Card","Wallet Balance"].map(p=>`<option ${window.sPayout===p?"selected":""}>${p}</option>`).join("")}</select>`)}
        <ol style="font-size:12.5px;line-height:1.8;padding-left:18px;margin:14px 0 18px;opacity:.92"><li>Details verified</li><li>Instant price estimate</li><li>Pickup sent to Shadowfax</li><li>Email/SMS confirmation</li><li>Payment after inspection</li></ol>
        <button class="btn" style="width:100%;justify-content:center;background:#fff;color:var(--brand);padding:14px;border:none;border-radius:11px;font-weight:700;cursor:pointer" onclick="submitSell()">Submit device details</button>
      </div>
    </div>`;
  const listForm = `
    <div class="twocol" style="display:grid;grid-template-columns:1.3fr 1fr;gap:24px;align-items:start">
      <div class="panel">
        ${field("What are you selling?",`<input class="select" style="padding:12px 14px" placeholder="e.g. Ray-Ban Meta Smart Glasses" value="${esc(window.lName)}" oninput="window.lName=this.value">`)}
        ${field("Category",`<div style="display:flex;gap:8px;flex-wrap:wrap">${CATS.map(c=>`<button class="chip btn ${window.lCat===c.id?"on":""}" onclick="window.lCat='${c.id}';render()">${c.name}</button>`).join("")}</div>`)}
        ${field("Your asking price (₹)",`<input class="select" style="padding:12px 14px" inputmode="numeric" placeholder="e.g. 16999" value="${esc(window.lPrice)}" oninput="window.lPrice=this.value.replace(/[^0-9]/g,'')">`)}
        <button class="cta btn" style="width:100%;justify-content:center;padding:14px;margin-top:4px" onclick="submitListing()">＋ List for sale</button>
        ${!state.user?`<p style="color:var(--sub);font-size:12px;text-align:center;margin-top:10px">You'll be asked to log in before listing.</p>`:""}
      </div>
      <div class="panel" style="background:var(--ink);color:#fff">
        <div style="font-size:13px;opacity:.8;margin-bottom:8px">Live preview</div>
        <div style="height:150px;border-radius:14px;background:rgba(255,255,255,.08) ${artBg(window.lCat)};background-size:60%;background-position:center;background-repeat:no-repeat"></div>
        <div style="font-weight:700;font-size:16px;margin-top:12px">${esc(window.lName)||"Your item name"}</div>
        <div style="font-size:22px;font-weight:800;margin-top:4px">${window.lPrice?inr(parseInt(window.lPrice,10)):"₹0"}</div>
        <div style="opacity:.7;font-size:13px;margin-top:4px">Listed by ${state.user?esc(state.user.name):"you"} · shows on Buy page</div>
      </div>
    </div>`;
  return `<section style="padding-top:28px">
    ${sectionHead("Sell your device","Fill in the details below for an instant estimate, then book a free pickup")}
    <div class="seg"><button class="${window.sMode==="quote"?"on":""}" onclick="window.sMode='quote';render()">Sell to us</button><button class="${listMode?"on":""}" onclick="window.sMode='list';render()">List it yourself</button></div>
    ${listMode?listForm:quote}
  </section>`;
}

function submitListing(){
  requireLogin(()=>{
    const price=parseInt(window.lPrice,10);
    if(!window.lName.trim()||!price||price<100){ toast("Enter a name and a valid price"); return; }
    state.listings.unshift({id:"u"+Date.now(),name:window.lName.trim(),cat:window.lCat,brand:"Other",price,mrp:Math.round(price*1.7),grade:"Seller listed",warranty:"As-is",rating:0,reviews:0,seller:state.user.name});
    window.lName="";window.lPrice=""; toast("Item listed for sale"); state.tab="buy"; state.filter="all"; render();
  });
}

function emailBooking(subjectLabel, lines){
  const id = subjectLabel.split(" ")[0]==="Sell" ? "SR" : "RR";
  const ref = id + Date.now().toString().slice(-7);
  const subject = `New ${subjectLabel} ${ref} — TechSwap`;
  const body = `New ${subjectLabel}\n\nReference: ${ref}\n\n` + lines.join("\n");
  const gmail = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(SUPPORT_EMAIL)}&su=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
  window.open(gmail, "_blank");
  return ref;
}

function sellContactValid(){
  if(!window.cName.trim()){ toast("Please enter your name"); return false; }
  if(window.cPhone.length<10){ toast("Please enter a 10-digit mobile number"); return false; }
  if(!window.cEmail.trim()){ toast("Please enter your email"); return false; }
  if(!window.cAddr.trim()){ toast("Please enter your pickup address"); return false; }
  if(window.cPin.length<6){ toast("Please enter a 6-digit pincode"); return false; }
  if(!window.sBrand.trim()||!window.sModel.trim()){ toast("Please enter brand and model"); return false; }
  if(!window.sDeclare){ toast("Please accept the declaration"); return false; }
  return true;
}

function submitSell(){
  requireLogin(()=>{
    if(!sellContactValid()) return;
    const cat=window.sCat;
    const acc=[window.sAccBox&&"Box",window.sAccCharger&&"Charger",window.sAccCable&&"Cable",window.sAccEar&&"Earphones",window.sAccWarrCard&&"Warranty card",window.sAccBill&&"Bill"].filter(Boolean).join(", ")||"None";
    const phys=[window.sScratch&&"Scratches",window.sDent&&"Dents",window.sScreenDmg&&"Screen damage",window.sWater&&"Water damage"].filter(Boolean).join(", ")||"None";
    let spec=[];
    if(["phone","tablet"].includes(cat)) spec=[`RAM: ${window.sRam||"-"}`,`Storage: ${window.sStorage||"-"}`,`Processor: ${window.sProcessor||"-"}`,`IMEI: ${window.sImei||"-"}`];
    else if(["laptop","desktop"].includes(cat)) spec=[`Processor: ${window.sProcessor||"-"}`,`RAM: ${window.sRam||"-"}`,`Storage: ${window.sStorageType}`,`GPU: ${window.sGpu||"-"}`,`OS: ${window.sOs||"-"}`];
    else if(cat==="watch") spec=[`Connectivity: ${window.sProcessor||"-"}`,`Battery: ${window.sStorage||"-"}`];
    else if(cat==="console") spec=[`Storage: ${window.sStorage||"-"}`,`Controllers: ${window.sControllers||"-"}`,`Games: ${window.sGames||"-"}`];
    emailBooking("Sell Pickup", [
      `=== DEVICE ===`,
      `Category: ${(CATS.find(c=>c.id===cat)||{}).name}`,
      `Brand: ${window.sBrand}`,
      `Model: ${window.sModel}`,
      `Year of purchase: ${window.sYear||"-"}`,
      `Original price: ${window.sOrigPrice?inr(parseInt(window.sOrigPrice,10)):"-"}`,
      `Expected price: ${window.sExpPrice?inr(parseInt(window.sExpPrice,10)):"-"}`,
      ``,
      `Condition: ${window.sCond}`,
      `Functional status: ${window.sFunc}`,
      `Physical issues: ${phys}`,
      `Battery health: ${window.sBatt}%`,
      `Accessories: ${acc}`,
      `Under warranty: ${window.sWarr?"Yes ("+(window.sWarrExpiry||"expiry not given")+")":"No"}`,
      ...(spec.length?["",`=== SPECS ===`,...spec]:[]),
      ``,
      `Estimated value: ${inr(sellEstimate())}`,
      `Payout method: ${window.sPayout}`,
      ``,
      `=== CUSTOMER ===`,
      `Name: ${window.cName.trim()}`,
      `Mobile: ${window.cPhone}`,
      `Email: ${window.cEmail.trim()}`,
      `Address: ${window.cAddr.trim()}, ${window.cCity.trim()} - ${window.cPin}`,
      ``,
      `(Customer to attach photos: Front, Back, Side, Screen on, Accessories, Damage)`,
    ]);
    toast("Sell request sent — your email opened to confirm");
    render();
  });
}

function submitRepair(){
  requireLogin(()=>{
    if(!window.cName.trim()){ toast("Please enter your name"); return; }
    if(window.cPhone.length<10){ toast("Please enter a 10-digit mobile number"); return; }
    if(!window.cEmail.trim()){ toast("Please enter your email"); return; }
    if(!window.cAddr.trim()){ toast("Please enter your address"); return; }
    if(window.cPin.length<6){ toast("Please enter a 6-digit pincode"); return; }
    if(!window.rBrand.trim()||!window.rModel.trim()){ toast("Please enter brand and model"); return; }
    if(!window.rDeclare){ toast("Please accept the declaration"); return; }
    const list=REPAIRS[window.rCat]||[]; const issue=list[window.rIssue];
    emailBooking("Repair Booking", [
      `=== DEVICE ===`,
      `Category: ${(CATS.find(c=>c.id===window.rCat)||{}).name}`,
      `Brand: ${window.rBrand}`,
      `Model: ${window.rModel}`,
      `Serial: ${window.rSerial||"-"}`,
      `Year of purchase: ${window.rYear||"-"}`,
      ``,
      `=== PROBLEM ===`,
      `Issue type: ${window.rProblem}`,
      `Service selected: ${issue?issue[0]:"-"}`,
      `Estimated cost: ${inr(issue?issue[1]:0)}`,
      `Description: ${window.rDesc||"-"}`,
      `Device condition: ${window.rCond}`,
      `Repaired before: ${window.rPrevRepair?"Yes - "+(window.rPrevDetails||"no details"):"No"}`,
      `Under warranty: ${window.rWarr?"Yes ("+(window.rWarrExpiry||"expiry not given")+")":"No"}`,
      `Service type: ${window.rService}`,
      `Additional notes: ${window.rNotes||"-"}`,
      ``,
      `=== CUSTOMER ===`,
      `Name: ${window.cName.trim()}`,
      `Mobile: ${window.cPhone}`,
      `Email: ${window.cEmail.trim()}`,
      `Address: ${window.cAddr.trim()}, ${window.cCity.trim()} - ${window.cPin}`,
      ``,
      `(Customer to attach photos: Front, Back, Damaged area, Error screen, Additional)`,
    ]);
    toast("Repair request sent — your email opened to confirm");
    render();
  });
}

window.rCat="phone"; window.rIssue=0;
// detailed repair fields
window.rBrand=""; window.rModel=""; window.rSerial=""; window.rYear="";
window.rProblem="Screen Damage"; window.rDesc=""; window.rCond="Fully Functional Except Reported Issue";
window.rPrevRepair=false; window.rPrevDetails=""; window.rWarr=false; window.rWarrExpiry="";
window.rService="Doorstep Pickup & Repair"; window.rNotes=""; window.rDeclare=false;
const REPAIR_PROBLEMS=["Screen Damage","Battery Issue","Charging Problem","Water Damage","Speaker Problem","Microphone Problem","Camera Issue","Software Issue","Performance Issue","Overheating","Motherboard Issue","Keyboard Issue","Touchpad Issue","Display Issue","Network/Wi-Fi Issue","Other"];
function repairPage(){
  const list=REPAIRS[window.rCat]||[]; const price=list[window.rIssue]?list[window.rIssue][1]:0;
  const catName=(CATS.find(c=>c.id===window.rCat)||{}).name||"";
  const inp=(ph,key,extra)=>`<input class="select" style="padding:11px 13px" placeholder="${ph}" value="${esc(window[key]||"")}" oninput="window.${key}=this.value" ${extra||""}>`;
  return `<section style="padding-top:28px">
    ${sectionHead("Repair request","Tell us about the problem — get a fixed-price estimate, then book")}
    <div class="twocol" style="display:grid;grid-template-columns:1.3fr 1fr;gap:24px;align-items:start">
      <div>
        <!-- Customer details -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Customer details</div>
          <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
            ${field("Full name",inp("Your full name","cName"))}
            ${field("Mobile number",`<input class="select" style="padding:11px 13px" inputmode="numeric" placeholder="10-digit number" value="${esc(window.cPhone)}" oninput="window.cPhone=this.value.replace(/[^0-9]/g,'').slice(0,10)">`)}
            ${field("Email address",inp("you@email.com","cEmail",'type="email"'))}
            ${field("City",inp("City","cCity"))}
          </div>
          ${field("Address",`<textarea rows="2" class="select" style="padding:11px 13px;resize:vertical;font-family:inherit" placeholder="House / street / area" oninput="window.cAddr=this.value">${esc(window.cAddr)}</textarea>`)}
          ${field("Pincode",`<input class="select" style="padding:11px 13px;max-width:160px" inputmode="numeric" placeholder="6-digit" value="${esc(window.cPin)}" oninput="window.cPin=this.value.replace(/[^0-9]/g,'').slice(0,6)">`)}
        </div>

        <!-- Device category -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Device category</div>
          <div style="display:flex;gap:8px;flex-wrap:wrap">${CATS.map(c=>`<button class="chip btn ${window.rCat===c.id?"on":""}" onclick="window.rCat='${c.id}';window.rIssue=0;render()">${c.name}</button>`).join("")}</div>
        </div>

        <!-- Device information -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Device information</div>
          <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:14px">
            ${field("Brand",inp("e.g. Apple","rBrand"))}
            ${field("Model name",inp("e.g. iPhone 13","rModel"))}
            ${field("Serial number (optional)",inp("Serial / IMEI","rSerial"))}
            ${field("Year of purchase",`<input class="select" style="padding:11px 13px" inputmode="numeric" placeholder="e.g. 2022" value="${esc(window.rYear)}" oninput="window.rYear=this.value.replace(/[^0-9]/g,'')">`)}
          </div>
        </div>

        <!-- Problem -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Problem details</div>
          ${field("Select the issue",`<select class="select" onchange="window.rProblem=this.value;render()">${REPAIR_PROBLEMS.map(k=>`<option ${window.rProblem===k?"selected":""}>${k}</option>`).join("")}</select>`)}
          ${field("Pick repair service (for the estimate)",`<div style="display:grid;gap:8px">${list.map((it,i)=>`<button class="repairrow btn ${window.rIssue===i?"on":""}" onclick="window.rIssue=${i};render()"><span style="display:flex;align-items:center;gap:10px"><span style="color:var(--brand)">🔧</span><span style="font-weight:600;font-size:14px">${it[0]}</span></span><span style="font-weight:700">${inr(it[1])}</span></button>`).join("")}</div>`)}
          ${field("Detailed description",`<textarea rows="3" class="select" style="padding:11px 13px;resize:vertical;font-family:inherit" placeholder="Describe the problem in detail…" oninput="window.rDesc=this.value">${esc(window.rDesc)}</textarea>`)}
        </div>

        <!-- Condition / previous / warranty -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Device condition & history</div>
          ${field("Device condition",`<select class="select" onchange="window.rCond=this.value">${["Fully Functional Except Reported Issue","Partially Working","Not Working"].map(k=>`<option ${window.rCond===k?"selected":""}>${k}</option>`).join("")}</select>`)}
          <div style="display:flex;gap:16px;flex-wrap:wrap;margin:10px 0 12px">
            ${toggleHtml("rPrevRepair",window.rPrevRepair,"Repaired before")}
            ${toggleHtml("rWarr",window.rWarr,"Under manufacturer warranty")}
          </div>
          ${window.rPrevRepair?field("Previous repair details",inp("What was repaired before?","rPrevDetails")):""}
          ${window.rWarr?field("Warranty expiry",`<input type="date" class="select" style="padding:10px 12px;max-width:220px" value="${esc(window.rWarrExpiry)}" onchange="window.rWarrExpiry=this.value">`):""}
        </div>

        <!-- Service type + photos + notes -->
        <div class="panel" style="margin-bottom:16px">
          <div style="font-weight:800;font-size:15px;margin-bottom:14px">Service type</div>
          <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:14px">${["Doorstep Pickup & Repair","Drop-off at Service Center","On-site Repair (if available)"].map(s=>`<button class="chip btn ${window.rService===s?"on":""}" onclick="window.rService='${s}';render()">${s}</button>`).join("")}</div>
          <p style="color:var(--sub);font-size:13px;margin:0 0 10px">Keep photos ready (you can attach to the email): Front, Back, Damaged area, Screen showing error, Additional.</p>
          ${field("Additional notes",`<textarea rows="2" class="select" style="padding:11px 13px;resize:vertical;font-family:inherit" placeholder="Anything else we should know" oninput="window.rNotes=this.value">${esc(window.rNotes)}</textarea>`)}
        </div>

        <label class="panel btn" style="display:flex;align-items:center;gap:10px;cursor:pointer;margin-bottom:4px" onclick="window.rDeclare=!window.rDeclare;render()">
          <span class="knob ${window.rDeclare?"on":""}" style="flex-shrink:0"><i></i></span>
          <span style="font-size:13px">I confirm that the information provided is accurate.</span>
        </label>
      </div>

      <div class="panel quote" style="position:sticky;top:90px">
        <div style="font-size:13px;opacity:.85">Estimated repair cost</div>
        <div style="font-size:44px;font-weight:800;margin:4px 0 2px">${inr(price)}</div>
        <div style="font-size:13px;opacity:.85;margin-bottom:18px">${catName} · ${list[window.rIssue]?list[window.rIssue][0]:""}</div>
        <ol style="font-size:12.5px;line-height:1.8;padding-left:18px;margin:0 0 18px;opacity:.92"><li>Issue analyzed</li><li>Cost estimate generated</li><li>Pickup sent to Shadowfax</li><li>You approve the repair</li><li>Repaired & quality tested</li><li>Returned to you</li><li>Payment after repair</li></ol>
        <button class="btn" style="width:100%;justify-content:center;background:#fff;color:var(--brand);padding:14px;border:none;border-radius:11px;font-weight:700;cursor:pointer" onclick="submitRepair()">Submit repair request</button>
      </div>
    </div>
  </section>`;
}
function repairPage_OLD(){
  const list=REPAIRS[window.rCat]||[]; const price=list[window.rIssue]?list[window.rIssue][1]:0;
  const catName=(CATS.find(c=>c.id===window.rCat)||{}).name||"";
  return `<section style="padding-top:28px">
    ${sectionHead("Repair your device","Pick your device and the problem — get a fixed-price quote")}
    <div class="twocol" style="display:grid;grid-template-columns:1.3fr 1fr;gap:24px;align-items:start">
      <div class="panel">
        <div class="field"><label>Device type</label><div style="display:flex;gap:8px;flex-wrap:wrap">${CATS.map(c=>`<button class="chip btn ${window.rCat===c.id?"on":""}" onclick="window.rCat='${c.id}';window.rIssue=0;render()">${c.name}</button>`).join("")}</div></div>
        <label style="display:block;font-size:13px;font-weight:600;margin-bottom:7px;color:var(--sub)">What needs fixing?</label>
        <div style="display:grid;gap:10px">${list.map((it,i)=>`<button class="repairrow btn ${window.rIssue===i?"on":""}" onclick="window.rIssue=${i};render()"><span style="display:flex;align-items:center;gap:10px"><span style="color:var(--brand)">🔧</span><span style="font-weight:600;font-size:14px">${it[0]}</span></span><span style="font-weight:700">${inr(it[1])}</span></button>`).join("")}</div>
        <div style="border-top:1px solid var(--line);margin:16px 0 0;padding-top:16px"><div style="font-weight:700;font-size:14px;margin-bottom:12px">Your details</div>
          <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
            ${field("Full name",`<input class="select" style="padding:12px 14px" placeholder="Your name" value="${esc(window.cName)}" oninput="window.cName=this.value">`)}
            ${field("Phone",`<input class="select" style="padding:12px 14px" inputmode="numeric" placeholder="10-digit number" value="${esc(window.cPhone)}" oninput="window.cPhone=this.value.replace(/[^0-9]/g,'').slice(0,10)">`)}
          </div>
          ${field("Pickup address",`<textarea rows="2" class="select" style="padding:12px 14px;resize:vertical;font-family:inherit" placeholder="House / street / city / pincode" oninput="window.cAddr=this.value">${esc(window.cAddr)}</textarea>`)}
        </div>
      </div>
      <div class="panel quote">
        <div style="font-size:13px;opacity:.85">Repair estimate</div>
        <div style="font-size:44px;font-weight:800;margin:4px 0 2px">${inr(price)}</div>
        <div style="font-size:13px;opacity:.85;margin-bottom:18px">${catName} · ${list[window.rIssue]?list[window.rIssue][0]:""}</div>
        <ul style="font-size:13px;line-height:2;padding-left:18px;margin:0 0 18px;opacity:.92"><li>Free pickup & drop</li><li>90-day repair warranty</li><li>Genuine parts</li></ul>
        <button class="btn" style="width:100%;justify-content:center;background:#fff;color:var(--brand);padding:14px;border:none;border-radius:11px;font-weight:700;cursor:pointer" onclick="submitRepair()">Confirm & book repair</button>
        <p style="font-size:12px;opacity:.85;text-align:center;margin:10px 0 0">Sent to our pickup partner on confirm</p>
      </div>
    </div>
  </section>`;
}

function dashboardPage(){
  if(!state.user) return `<section style="padding-top:28px"><p style="color:var(--sub)">Please log in to view your account.</p></section>`;
  const o=state.orders, l=state.listings;
  return `<section style="padding-top:28px">
    ${sectionHead("Hi, "+esc(state.user.name.split(" ")[0]),"Your orders and listings")}
    <h3 style="font-size:17px;margin:8px 0 12px">Orders</h3>
    ${o.length?`<div style="display:grid;gap:12px;margin-bottom:32px">${o.map(x=>`<div class="panel" style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px"><div><div style="font-weight:700">Order #${x.id}</div><div style="color:var(--sub);font-size:13px">${x.date} · ${x.items.length} item(s)</div></div><div style="display:flex;align-items:center;gap:14px"><span class="statuspill">${x.status}</span><span style="font-weight:800">${inr(x.total)}</span></div></div>`).join("")}</div>`:`<p style="color:var(--sub);margin-top:0">No orders yet.</p>`}
    <div style="display:flex;justify-content:space-between;align-items:center"><h3 style="font-size:17px;margin:8px 0 12px">My listings</h3><button class="ghost" onclick="go('sell')">＋ List item</button></div>
    ${l.length?`<div class="grid">${l.map(p=>`<div class="card"><div class="cardimg" style="background-image:${artBg(p.cat)}"></div><div style="font-weight:700;font-size:15px;margin-bottom:6px">${esc(p.name)}</div><div class="price">${inr(p.price)}</div><div style="color:var(--sub);font-size:12px;margin:4px 0 12px">${(CATS.find(c=>c.id===p.cat)||{}).name} · listed by you</div><button class="ghost" style="width:100%;justify-content:center;padding:9px" onclick="state.listings=state.listings.filter(x=>String(x.id)!=='${p.id}');render()">🗑 Remove</button></div>`).join("")}</div>`:`<p style="color:var(--sub)">You haven't listed anything yet.</p>`}
  </section>`;
}

function faqPage(){
  const items=[["How is my price calculated?","We combine the model's base value with age, physical condition, battery health, screen state, accessories and warranty. The Sell page estimator mirrors the live formula."],["When do I get paid?","After our agent verifies the device at pickup, payment is released instantly to your chosen method — usually within minutes for UPI."],["Are refurbished devices reliable?","Every unit passes a 32-point check and ships with a TechSwap warranty plus a 7-day replacement guarantee."],["What does a repair cost?","Repairs are fixed-price by device and issue — pick yours on the Repair page to see the exact amount before booking. All repairs include a 90-day warranty."],["Which payout methods are supported?","UPI, bank transfer, Amazon Pay gift card, Flipkart gift card, and TechSwap wallet balance."]];
  return `<section style="padding-top:28px;max-width:760px">${sectionHead("Frequently asked","")}${items.map(q=>`<details class="faq"><summary>${q[0]}</summary><p style="color:var(--sub);margin:10px 0 0;line-height:1.6">${q[1]}</p></details>`).join("")}</section>`;
}

function offersPage(){
  // success screen after payment
  if(state.offerDone){
    const d=state.offerDone;
    return `<section style="padding-top:44px;max-width:600px;margin:0 auto;text-align:center">
      <div style="width:80px;height:80px;border-radius:50%;background:var(--lime);display:grid;place-items:center;margin:0 auto 20px;font-size:40px">✓</div>
      <h1 style="font-size:28px;margin:0 0 6px">Payment received!</h1>
      <p style="color:var(--sub);margin:0 0 20px">You bought <b style="color:var(--ink)">${d.offer.title} — ${d.offer.off}</b> for ${inr(d.offer.price)}.</p>
      <div class="panel" style="text-align:left;margin-bottom:18px">
        <div style="font-weight:700;margin-bottom:12px">📋 Next steps to receive your code</div>
        <ol style="margin:0;padding-left:20px;line-height:1.9;font-size:14px">
          <li><b>Take a screenshot</b> of your Razorpay payment.</li>
          <li>Tap the button below — it opens Gmail with your payment details filled in.</li>
          <li><b>Attach the screenshot</b> and press Send.</li>
          <li>We'll email your discount code to <b>${esc(d.name!=="-"?d.name:"your inbox")}</b> shortly.</li>
        </ol>
      </div>
      <div class="panel" style="text-align:left;margin-bottom:18px;font-size:13px;color:var(--sub)">
        <div>Reference: <b style="color:var(--ink)">${d.ref}</b></div>
        <div>Razorpay Payment ID: <b style="color:var(--ink)">${esc(d.paymentId)}</b></div>
        <div>Amount: <b style="color:var(--ink)">${inr(d.offer.price)}</b></div>
      </div>
      <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap">
        <button class="cta btn" onclick="emailOfferPayment()">✉ Send via Gmail</button>
        <button class="ghost btn" onclick="state.offerDone=null;go('offers')">Back to offers</button>
      </div>
    </section>`;
  }
  return `<section style="padding-top:28px">
    ${sectionHead("Get a discount code","Buy an offer code, then email us your payment screenshot — we'll send your code to your inbox")}
    <div class="grid" style="grid-template-columns:repeat(3,1fr)">
      ${OFFERS.map(o=>`<div class="card" style="display:flex;flex-direction:column">
        <div style="display:flex;justify-content:space-between;align-items:start;margin-bottom:10px">
          <span class="gradepill">${o.tag}</span>
          <span style="font-size:11px;font-weight:700;color:var(--brand)">TECHSWAP</span>
        </div>
        <div style="font-size:30px;font-weight:800;letter-spacing:-1px;margin-bottom:2px">${o.off}</div>
        <div style="font-weight:700;font-size:15px;margin-bottom:6px">${o.title}</div>
        <p style="color:var(--sub);font-size:13.5px;line-height:1.5;margin:0 0 12px">${o.desc}</p>
        <ul style="list-style:none;padding:0;margin:0 0 16px;display:grid;gap:8px">
          ${o.points.map(pt=>`<li style="display:flex;align-items:center;gap:8px;font-size:13px"><span style="color:var(--lime);font-weight:800">✓</span>${pt}</li>`).join("")}
        </ul>
        <div style="margin-top:auto">
          <div style="font-size:24px;font-weight:800;margin-bottom:10px">${inr(o.price)}</div>
          <button class="cta btn" style="width:100%;justify-content:center;padding:12px" onclick="buyOffer('${o.id}')">Get this code →</button>
        </div>
      </div>`).join("")}
    </div>
    <div class="panel" style="margin-top:22px;font-size:13px;color:var(--sub)">
      <b style="color:var(--ink)">How it works:</b> Pick an offer → pay securely via Razorpay → take a screenshot of the payment → email it to us (one tap) → we email your discount code to your inbox. Codes are applied in the cart at checkout.
    </div>
  </section>`;
}

function aboutPage(){
  return `<section style="padding-top:28px;max-width:760px">${sectionHead("About TechSwap","")}
    <p style="color:var(--sub);font-size:16px;line-height:1.8">TechSwap is a circular-economy marketplace for used and refurbished electronics. We give devices a second life — paying sellers a fair, transparent price, offering buyers quality-checked hardware with real warranty, and fixing what's broken at honest fixed prices. Less e-waste, more value for everyone.</p>
    <div class="grid" style="grid-template-columns:repeat(3,1fr);margin-top:24px">
      ${[["🛡️","Trust first","32-point checks & buyer protection."],["🔧","We also repair","Fixed-price fixes with 90-day warranty."],["🚚","Free pickup","Doorstep collection across 180+ cities."]].map(x=>`<div class="panel"><div style="font-size:24px">${x[0]}</div><div style="font-weight:700;margin:10px 0 4px">${x[1]}</div><div style="color:var(--sub);font-size:14px">${x[2]}</div></div>`).join("")}
    </div></section>`;
}

/* ============ Volt Wave — Careers ============ */
function careersApply(){ window.open(CAREERS_FORM_URL, "_blank"); toast("Opening the Volt Wave application form…"); }

function trackLookup(){
  const id=(state.trackId||"").trim();
  if(!id){ toast("Enter your Order ID"); return; }
  // 1) try this session's local orders/requests
  const local = (state.orders||[]).find(o=>o.id.toLowerCase()===id.toLowerCase())
             || (state.requests||[]).find(r=>r.id.toLowerCase()===id.toLowerCase());
  if(local){ state.trackResult={found:true, order:local}; render(); return; }
  // 2) if a backend is configured, ask it (your backend forwards to Shadowfax)
  if(SHADOWFAX_ENDPOINT){
    toast("Checking tracking…");
    fetch(SHADOWFAX_ENDPOINT+"/track?orderId="+encodeURIComponent(id))
      .then(r=>r.json())
      .then(d=>{ state.trackResult={found:!!d && !d.error, remote:d}; render(); })
      .catch(()=>{ state.trackResult={found:false}; render(); });
    return;
  }
  state.trackResult={found:false}; render();
}

function trackStages(status){
  const stages=["Order placed","Confirmed","Picked up","In transit","Out for delivery","Delivered"];
  let idx=0;
  const s=(status||"").toLowerCase();
  if(s.includes("deliver")&&s.includes("out")) idx=4;
  else if(s.includes("deliver")) idx=5;
  else if(s.includes("transit")) idx=3;
  else if(s.includes("pick")) idx=2;
  else if(s.includes("confirm")||s.includes("paid")) idx=1;
  else idx=0;
  return stages.map((st,i)=>`<div style="display:flex;align-items:center;gap:12px;padding:8px 0">
    <div style="width:24px;height:24px;border-radius:50%;flex-shrink:0;display:grid;place-items:center;font-size:13px;${i<=idx?"background:var(--lime);color:#fff":"background:var(--line);color:var(--sub)"}">${i<=idx?"✓":i+1}</div>
    <div style="font-size:14px;font-weight:${i===idx?"700":"500"};color:${i<=idx?"var(--ink)":"var(--sub)"}">${st}</div>
  </div>`).join("");
}

function trackPage(){
  const res=state.trackResult;
  return `<section style="padding-top:28px;max-width:640px;margin:0 auto">
    ${sectionHead("Track my order","Enter your Order ID to see status and details")}
    <div class="panel" style="display:flex;gap:10px;flex-wrap:wrap;margin-bottom:20px">
      <input class="select" style="flex:1;min-width:200px;padding:13px 14px" placeholder="e.g. TS1234567 or ORD-1234567" value="${esc(state.trackId)}" oninput="state.trackId=this.value" onkeydown="if(event.key==='Enter')trackLookup()">
      <button class="cta btn" style="padding:13px 26px" onclick="trackLookup()">Track</button>
    </div>
    ${res===null?`<p style="color:var(--sub);text-align:center">Your Order ID was shown on the confirmation screen and your email.</p>`:
      res.found?(()=>{
        const o=res.order;
        if(o){
          const itemsTxt = o.items?o.items.map(i=>`${esc(i.name)} — ${inr(i.price)}`).join("<br>"):esc((o.brand||"")+" "+(o.model||""));
          return `<div class="panel" style="margin-bottom:16px">
            <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;margin-bottom:8px">
              <div style="font-weight:800;font-size:18px">Order ${esc(o.id)}</div>
              <span class="statuspill" style="${(o.status||'').toLowerCase().includes('deliver')?'':'color:#F5A623'}">${esc(o.status||"Pending")}</span>
            </div>
            <div style="color:var(--sub);font-size:13px;margin-bottom:14px">${esc(o.date||"")}${o.method?" · "+esc(o.method):""}${o.type?" · "+esc(o.type)+" request":""}</div>
            <div style="border-top:1px solid var(--line);padding-top:14px;margin-bottom:14px"><div style="font-weight:700;font-size:13px;margin-bottom:6px">Items</div><div style="font-size:14px;line-height:1.7">${itemsTxt}</div></div>
            ${o.total?`<div style="display:flex;justify-content:space-between;font-weight:800;font-size:16px;border-top:1px solid var(--line);padding-top:12px"><span>Total</span><span>${inr(o.total)}</span></div>`:""}
            ${o.address?`<div style="color:var(--sub);font-size:13px;margin-top:10px">Deliver to: ${esc(o.address)}</div>`:""}
          </div>
          <div class="panel"><div style="font-weight:700;font-size:15px;margin-bottom:8px">Status timeline</div>${trackStages(o.status)}</div>`;
        }
        // remote (Shadowfax via backend)
        const d=res.remote||{};
        return `<div class="panel"><div style="font-weight:800;font-size:18px;margin-bottom:6px">Order ${esc(state.trackId)}</div><pre style="white-space:pre-wrap;font-size:13px;color:var(--ink)">${esc(JSON.stringify(d,null,2))}</pre></div>`;
      })():
      `<div class="panel" style="text-align:center;color:var(--sub);padding:30px">
        <div style="font-size:34px;margin-bottom:8px">🔍</div>
        No order found with that ID${SHADOWFAX_ENDPOINT?".":" in this session."}<br>
        <span style="font-size:13px">Check the ID from your confirmation email${SHADOWFAX_ENDPOINT?"":", or connect live tracking via the backend"}.</span>
      </div>`}
  </section>`;
}

function careersPage(){
  const SKILLS = ["Software Development","Artificial Intelligence","Robotics","Mechanical Engineering","Electrical Engineering","Electronics","Aerospace Engineering","Automotive Engineering","Product Design","UI/UX Design","Cybersecurity","Data Science","Marketing","Sales","Operations","Project Management","Customer Support"];
  const ROLES = ["AI Engineer","Software Developer","Mobile App Developer","Web Developer","Robotics Engineer","Electronics Engineer","Mechanical Engineer","Automotive Engineer","Electric Vehicle Engineer","Aerospace Engineer","Product Designer","Marketing Specialist","Business Development","Research Scientist","Intern"];
  const sec = (n,title,inner)=>`<div class="vw-sec"><div class="vw-secnum">${n}</div><h3 class="vw-h3">${title}</h3>${inner}</div>`;
  const fields = arr => `<div class="vw-fields">${arr.map(f=>`<div class="vw-field"><span class="vw-dot"></span>${f}</div>`).join("")}</div>`;
  const tags = arr => `<div class="vw-tags">${arr.map(t=>`<span class="vw-tag">${t}</span>`).join("")}</div>`;

  return `<section style="padding-top:28px">
    <!-- futuristic hero -->
    <div class="vw-hero">
      <div class="vw-grid-bg"></div>
      <div style="position:relative;z-index:2">
        <div class="vw-badge">⚡ VOLT WAVE · GLOBAL INNOVATION TEAM</div>
        <h1 class="vw-title">Build the future with us</h1>
        <p class="vw-lead">We are building the future through innovation, technology, engineering, artificial intelligence, robotics, electric mobility, aerospace systems, and advanced consumer electronics. Our mission is to create world-class products that improve lives and shape the future of humanity.</p>
        <p class="vw-lead" style="opacity:.8">We are looking for talented, creative, hardworking, and passionate individuals from around the world to join our growing team.</p>
        <div style="display:flex;gap:12px;flex-wrap:wrap;margin-top:8px">
          <button class="vw-cta" onclick="careersApply()">Apply now →</button>
          <button class="ghost" onclick="document.getElementById('vw-form').scrollIntoView({behavior:'smooth'})">View the application</button>
        </div>
        <div class="vw-chips">${["Smartphones","Laptops","AI Systems","Robotics","Electric Vehicles","Flying Vehicles","Smart Devices","Software","Aerospace"].map(c=>`<span class="vw-chip">${c}</span>`).join("")}</div>
      </div>
    </div>

    <div id="vw-form" style="margin-top:36px">
      ${sectionHead("Career Application Form","Read the sections below, then hit Apply to submit with your documents")}

      ${sec(1,"Personal Information", fields(["Full Legal Name","Preferred Name","Date of Birth","Gender","Nationality","Current Country","Current City","Email Address","Mobile Number","Alternate Contact Number","LinkedIn Profile (optional)","Portfolio Website (optional)"]))}

      ${sec(2,"Address Information", fields(["Full Residential Address","City","State / Province","Postal Code","Country"]))}

      ${sec(3,"Identity Verification", fields(["Government Issued ID Type","ID Number","Passport Number (if available)","Identity Verification Document (PDF upload)"]))}

      ${sec(4,"Education", fields(["Highest Qualification","School / College / University Name","Graduation Year","Relevant Courses","Certifications"]))}

      ${sec(5,"Skills — select all that apply", tags(SKILLS))}

      ${sec(6,"Work Experience", fields(["Years of Experience","Previous Company","Previous Position","Key Achievements","Resume Upload (PDF)"]))}

      ${sec(7,"Position Applying For", tags(ROLES))}

      ${sec(8,"Portfolio & Documents", `<p class="vw-note">Upload (max 5 files, each under 10 GB) on the application form:</p>${fields(["Resume / CV (PDF)","Portfolio (PDF)","Professional Photograph","Relevant Certificates","Project Documentation"])}`)}

      ${sec(9,"Innovation Challenge", `<p class="vw-note">Tell us, in your own words:</p>${fields(["A product you would build for the future","How you would improve technology for billions of people","Why you want to join Volt Wave","What makes you different from other applicants"])}`)}

      ${sec(10,"Final Declaration", `<p class="vw-note" style="font-style:italic">"I confirm that all information provided is accurate and complete to the best of my knowledge."</p>${fields(["Applicant Name","Date","Digital Signature"])}`)}

      <div class="vw-apply">
        <div>
          <div style="font-weight:800;font-size:18px">Ready to shape the future?</div>
          <div style="color:var(--sub);font-size:14px;margin-top:2px">Your application and documents are submitted securely via our official form.</div>
        </div>
        <button class="vw-cta" onclick="careersApply()">Start application →</button>
      </div>

      <div class="vw-close">
        <p style="margin:0;font-size:15px;line-height:1.7">Thank you for applying to <b>Volt Wave</b>. Together, we will build the future of technology, innovation, electric mobility, artificial intelligence, robotics, smart devices, aerospace systems, and groundbreaking products that can change the world.</p>
      </div>
    </div>
  </section>`;
}
function doSearch(q){ state.search=q; state.tab="buy"; state.filter="all"; window.scrollTo(0,0); render(); }

/* ============ product modal ============ */
function openProduct(id){ state.active=allBuyable().find(p=>String(p.id)===String(id)); render(); }
function closeProduct(){ state.active=null; render(); }
function productModal(p){
  const off=p.mrp>p.price?Math.round((1-p.price/p.mrp)*100):0;
  const specs=(SPECS[p.cat]||[]).map(s=>`<li>${s}</li>`).join("");
  return `<div class="overlay" onclick="closeProduct()"><div class="modal" onclick="event.stopPropagation()">
    <button class="icon-btn" style="position:absolute;top:14px;right:14px;z-index:2" onclick="closeProduct()">✕</button>
    <div class="twocol" style="display:grid;grid-template-columns:1fr 1fr;gap:24px">
      <div style="height:240px;border-radius:16px;background:var(--chip) ${artBg(p.cat)};background-size:60%;background-position:center;background-repeat:no-repeat"></div>
      <div>
        <h2 style="margin:0 0 6px;font-size:22px">${esc(p.name)}</h2>
        <div style="display:flex;gap:8px;align-items:center;margin-bottom:14px;flex-wrap:wrap"><span class="gradepill">${grade(p.grade)}</span>${p.reviews>0?`<span style="color:var(--sub);font-size:13px">★ ${p.rating} · ${p.reviews} reviews</span>`:""}</div>
        <div style="display:flex;align-items:baseline;gap:10px;margin-bottom:16px;flex-wrap:wrap"><span style="font-size:28px;font-weight:800">${inr(p.price)}</span>${p.mrp>p.price?`<span class="mrp">${inr(p.mrp)}</span>`:""}${off>0?`<span style="color:var(--brand);font-weight:700">${off}% off</span>`:""}</div>
        <ul style="color:var(--sub);font-size:14px;line-height:1.9;padding-left:18px;margin:0 0 18px">${specs}<li>${esc(p.warranty)} TechSwap warranty</li><li>7-day replacement guarantee</li>${p.brand&&p.brand!=="Other"?`<li>Brand: ${esc(p.brand)}</li>`:""}</ul>
        <button class="cta btn" style="width:100%;justify-content:center;padding:14px" onclick="requireLogin(()=>{addToCart('${p.id}');closeProduct();})">Add to Cart · ${inr(p.price)}</button>
        <button class="ghost btn" style="width:100%;justify-content:center;padding:13px;margin-top:10px" onclick="closeProduct();openWizard('Order', allBuyable().find(x=>String(x.id)==='${p.id}'))">⚡ Buy Now (with details)</button>
      </div>
    </div>
    ${reviewsBlock(p)}
  </div></div>`;
}

/* ============ reviews ============ */
function getReviews(pid){ return state.reviews[String(pid)] || []; }
function avgReview(pid){ const r=getReviews(pid); if(!r.length) return 0; return (r.reduce((s,x)=>s+x.rating,0)/r.length); }
function setDraftRating(n){ state.reviewDraft.rating=n; render(); }
function submitReview(pid){
  requireLogin(()=>{
    const d=state.reviewDraft;
    if(!d.rating){ toast("Please pick a star rating"); return; }
    if(!d.text.trim()){ toast("Please write a few words"); return; }
    const list = state.reviews[String(pid)] || [];
    list.unshift({ name: state.user.name, rating: d.rating, text: d.text.trim(), date: new Date().toLocaleDateString("en-IN") });
    state.reviews[String(pid)] = list;
    state.reviewDraft = {rating:0, text:""};
    toast("Thanks for your review!");
    render();
  });
}
function stars(n,size){ let s=""; for(let i=1;i<=5;i++) s+=`<span style="color:${i<=n?"#F5A623":"var(--line)"};font-size:${size||14}px">★</span>`; return s; }

function reviewsBlock(p){
  const list=getReviews(p.id);
  const avg=avgReview(p.id);
  const d=state.reviewDraft;
  const baseLine = p.reviews>0 ? `Seed rating ★ ${p.rating} · ${p.reviews} verified buyers` : "No seed ratings yet";
  return `<div style="border-top:1px solid var(--line);margin-top:24px;padding-top:20px">
    <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px;margin-bottom:14px">
      <h3 style="margin:0;font-size:18px;font-weight:800">Ratings & Reviews</h3>
      <div style="font-size:13px;color:var(--sub)">${list.length?`${stars(Math.round(avg))} <b style="color:var(--ink)">${avg.toFixed(1)}</b> · ${list.length} review${list.length>1?"s":""}`:baseLine}</div>
    </div>

    <!-- write a review -->
    <div class="panel" style="margin-bottom:16px">
      <div style="font-weight:700;font-size:14px;margin-bottom:8px">Write a review</div>
      <div style="margin-bottom:10px">${[1,2,3,4,5].map(i=>`<button class="btn" onclick="setDraftRating(${i})" style="background:none;border:none;cursor:pointer;font-size:26px;line-height:1;color:${i<=d.rating?"#F5A623":"var(--line)"}">★</button>`).join("")}</div>
      <textarea id="revText" rows="3" placeholder="Share your experience with this product…" oninput="state.reviewDraft.text=this.value" style="width:100%;border:1.5px solid var(--line);border-radius:10px;background:var(--panel);color:var(--ink);font-size:14px;padding:12px;resize:vertical;font-family:inherit">${esc(d.text)}</textarea>
      <button class="cta btn" style="margin-top:10px;justify-content:center;padding:11px 20px" onclick="submitReview('${p.id}')">Post review</button>
      ${!state.user?`<span style="font-size:12px;color:var(--sub);margin-left:10px">You'll be asked to log in.</span>`:""}
    </div>

    <!-- list -->
    ${list.length?list.map(r=>`<div style="border-bottom:1px solid var(--line);padding:12px 0">
        <div style="display:flex;justify-content:space-between;align-items:center"><div style="display:flex;align-items:center;gap:8px"><span class="avatar" style="width:26px;height:26px;font-size:12px">${esc(r.name[0].toUpperCase())}</span><b style="font-size:14px">${esc(r.name)}</b></div><span style="font-size:12px;color:var(--sub)">${r.date}</span></div>
        <div style="margin:6px 0 4px">${stars(r.rating)}</div>
        <div style="font-size:14px;color:var(--ink);line-height:1.5">${esc(r.text)}</div>
      </div>`).join(""):`<p style="color:var(--sub);font-size:14px;margin:0">Be the first to review this product.</p>`}
  </div>`;
}

/* ============ cart drawer ============ */
function payModal(){
  return `<div class="overlay" onclick="state.payOpen=false;render()"><div class="authcard" onclick="event.stopPropagation()">
    <button class="icon-btn" style="position:absolute;top:14px;right:14px" onclick="state.payOpen=false;render()">✕</button>
    <h2 style="font-size:22px;font-weight:800;margin:6px 0 2px">Choose payment</h2>
    <p style="color:var(--sub);font-size:14px;margin:0 0 18px">Total payable <b style="color:var(--ink)">${inr(cartTotal())}</b></p>
    <button class="btn" style="width:100%;display:flex;align-items:center;gap:12px;text-align:left;background:var(--brand);color:#fff;border:none;border-radius:12px;padding:16px;cursor:pointer;margin-bottom:12px" onclick="payRazorpay()">
      <span style="font-size:22px">💳</span><span><span style="font-weight:700;display:block">Pay online with Razorpay</span><span style="font-size:12px;opacity:.85">UPI, cards, netbanking, wallets</span></span>
    </button>
    <button class="btn" style="width:100%;display:flex;align-items:center;gap:12px;text-align:left;background:var(--panel);color:var(--ink);border:1.5px solid var(--line);border-radius:12px;padding:16px;cursor:pointer" onclick="payCOD()">
      <span style="font-size:22px">🚚</span><span><span style="font-weight:700;display:block">Cash on Delivery</span><span style="font-size:12px;color:var(--sub)">Order emailed to our team to confirm</span></span>
    </button>
  </div></div>`;
}

function cartDrawer(){
  return `<div class="overlay" onclick="state.cartOpen=false;render()"><aside class="drawer" onclick="event.stopPropagation()">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px"><h3 style="margin:0">Your Cart</h3><button class="icon-btn" onclick="state.cartOpen=false;render()">✕</button></div>
    ${state.cart.length?`
      ${state.cart.map(i=>`<div class="cartrow"><div style="width:46px;height:46px;border-radius:8px;background:var(--chip) ${artBg(i.cat)};background-size:70%;background-position:center;background-repeat:no-repeat;flex-shrink:0"></div><div style="flex:1"><div style="font-weight:600;font-size:14px">${esc(i.name)}</div><div style="color:var(--sub);font-size:13px">${inr(i.price)}</div></div><button class="icon-btn" onclick="removeCart('${i.id}')">🗑</button></div>`).join("")}
      <div style="border-top:1px solid var(--line);margin-top:12px;padding-top:14px">
        ${state.coupon?`
          <div style="display:flex;justify-content:space-between;align-items:center;background:var(--chip);border:1px dashed var(--brand);border-radius:10px;padding:10px 12px;margin-bottom:12px">
            <div style="font-size:13px"><b style="color:var(--brand)">${state.coupon}</b> · ${COUPONS[state.coupon].label}</div>
            <button class="btn" style="background:none;border:none;cursor:pointer;color:var(--sub);font-size:13px;font-weight:700" onclick="removeCoupon()">Remove</button>
          </div>`:`
          <div style="display:flex;gap:8px;margin-bottom:12px">
            <input id="couponInput" placeholder="Discount code" value="${esc(state.couponInput)}" oninput="state.couponInput=this.value" onkeydown="if(event.key==='Enter')applyCoupon()" style="flex:1;border:1.5px solid var(--line);border-radius:10px;background:var(--panel);color:var(--ink);font-size:14px;padding:11px 12px;text-transform:uppercase">
            <button class="btn" style="background:var(--ink);color:#fff;border:none;border-radius:10px;padding:0 18px;font-weight:700;cursor:pointer" onclick="applyCoupon()">Apply</button>
          </div>
          <div style="font-size:12px;color:var(--sub);margin-bottom:12px">Try code <b style="color:var(--brand)">TECH8</b> for 8% off</div>`}
        <div style="display:flex;justify-content:space-between;font-size:14px;color:var(--sub);margin-bottom:6px"><span>Subtotal</span><span>${inr(cartSubtotal())}</span></div>
        ${state.coupon?`<div style="display:flex;justify-content:space-between;font-size:14px;color:var(--lime);font-weight:600;margin-bottom:6px"><span>Discount (${state.coupon})</span><span>− ${inr(cartDiscount())}</span></div>`:""}
        <div style="display:flex;justify-content:space-between;font-weight:700;font-size:18px;margin:8px 0 14px"><span>Total</span><span>${inr(cartTotal())}</span></div>
        <button class="cta btn" style="width:100%;justify-content:center;padding:14px" onclick="checkout()">Checkout · ${inr(cartTotal())}</button>
        <p style="color:var(--sub);font-size:12px;text-align:center;margin-top:10px">Razorpay (UPI, cards) or Cash on Delivery</p>
      </div>`:`<p style="color:var(--sub)">Cart's empty. Find a deal on the Buy page.</p>`}
  </aside></div>`;
}

/* ============ auth modal ============ */
window.aName="";window.aPhone="";window.aPass="";window.aCode="";window.aNew="";window.aErr="";
function findAcct(ph){ return state.accounts.find(a=>a.phone===ph); }
function authModal(){
  const v=state.auth.view, step=state.auth.step;
  const row=(ic,inner)=>`<div class="authrow"><span class="ic">${ic}</span>${inner}</div>`;
  let body="";
  if(v==="login"){
    body=`<h2 style="font-size:24px;font-weight:800;margin:10px 0 2px">Log in</h2><p style="color:var(--sub);font-size:14px;margin:0 0 18px">Welcome back. Enter your details to continue.</p>
      ${row("📞",`<input inputmode="numeric" placeholder="Phone number" value="${esc(window.aPhone)}" oninput="window.aPhone=this.value.replace(/[^0-9]/g,'').slice(0,10)">`)}
      ${row("🔒",`<input type="password" placeholder="Password" value="${esc(window.aPass)}" oninput="window.aPass=this.value">`)}
      ${window.aErr?`<p class="autherr">${window.aErr}</p>`:""}
      <button class="authbtn btn" onclick="doLogin()">Log in</button>
      <div class="authlinks"><button class="linkbtn" onclick="authView('forgot')">Forgot password?</button><button class="linkbtn" onclick="authView('signup')">Create account</button></div>`;
  } else if(v==="signup"){
    body=`<h2 style="font-size:24px;font-weight:800;margin:10px 0 2px">Create account</h2><p style="color:var(--sub);font-size:14px;margin:0 0 18px">You need an account before you can log in.</p>
      ${row("👤",`<input placeholder="Full name" value="${esc(window.aName)}" oninput="window.aName=this.value">`)}
      ${row("📞",`<input inputmode="numeric" placeholder="Phone number" value="${esc(window.aPhone)}" oninput="window.aPhone=this.value.replace(/[^0-9]/g,'').slice(0,10)">`)}
      ${row("🔒",`<input type="password" placeholder="Create a password" value="${esc(window.aPass)}" oninput="window.aPass=this.value">`)}
      ${window.aErr?`<p class="autherr">${window.aErr}</p>`:""}
      <button class="authbtn btn" onclick="doSignup()">Create account & log in</button>
      <div class="authlinks"><span style="color:var(--sub);font-size:13px">Already have one?</span><button class="linkbtn" onclick="authView('login')">Log in</button></div>`;
  } else {
    if(step===1){
      body=`<h2 style="font-size:24px;font-weight:800;margin:10px 0 2px">Reset password</h2><p style="color:var(--sub);font-size:14px;margin:0 0 18px">Enter your phone number. We'll send a 6-character code to it.</p>
        ${row("📞",`<input inputmode="numeric" placeholder="Phone number" value="${esc(window.aPhone)}" oninput="window.aPhone=this.value.replace(/[^0-9]/g,'').slice(0,10)">`)}
        ${window.aErr?`<p class="autherr">${window.aErr}</p>`:""}
        <button class="authbtn btn" onclick="sendCode()">Send code</button>
        <div class="authlinks"><button class="linkbtn" onclick="authView('login')">Back to login</button></div>`;
    } else {
      body=`<h2 style="font-size:24px;font-weight:800;margin:10px 0 2px">Reset password</h2><p style="color:var(--sub);font-size:14px;margin:0 0 14px">We sent a 6-character code (letters + numbers) to ${esc(window.aPhone)}. Enter it and set a new password.</p>
        <div class="codenote">Demo SMS — your code: <b style="letter-spacing:2px">${state.auth.sentCode}</b></div>
        ${row("🛡️",`<input placeholder="6-character code" maxlength="6" style="letter-spacing:4px;font-weight:700" value="${esc(window.aCode)}" oninput="window.aCode=this.value.toUpperCase().replace(/[^A-Z0-9]/g,'').slice(0,6)">`)}
        ${row("🔒",`<input type="password" placeholder="New password" value="${esc(window.aNew)}" oninput="window.aNew=this.value">`)}
        ${window.aErr?`<p class="autherr">${window.aErr}</p>`:""}
        <button class="authbtn btn" onclick="resetPass()">Change password</button>
        <div class="authlinks"><button class="linkbtn" onclick="authView('login')">Back to login</button></div>`;
    }
  }
  return `<div class="overlay" onclick="closeAuth()"><div class="authcard" onclick="event.stopPropagation()">
    <button class="icon-btn" style="position:absolute;top:14px;right:14px" onclick="closeAuth()">✕</button>
    <div class="logo" style="font-size:22px;margin-bottom:4px">⚡ Tech<span style="color:var(--brand)">Swap</span></div>
    ${body}
  </div></div>`;
}
function authView(v){ state.auth.view=v; state.auth.step=1; window.aErr=""; render(); }
function closeAuth(){ state.auth=null; window.aErr=""; render(); }
function doSignup(){ window.aErr=""; if(!window.aName.trim()||window.aPhone.length<10||window.aPass.length<4){window.aErr="Name, a 10-digit phone, and a 4+ char password are required.";render();return;} if(findAcct(window.aPhone)){window.aErr="An account with this phone already exists. Try logging in.";render();return;} const a={name:window.aName.trim(),phone:window.aPhone,password:window.aPass}; state.accounts.push(a); loginAs(a); }
function doLogin(){ window.aErr=""; const a=findAcct(window.aPhone); if(!a){window.aErr="No account found. Please create one first.";render();return;} if(a.password!==window.aPass){window.aErr="Incorrect password.";render();return;} loginAs(a); }
function loginAs(a){ state.user=a; state.auth=null; window.aName="";window.aPass="";window.aErr=""; toast("Welcome, "+a.name.split(" ")[0]+"!"); }
function sendCode(){ window.aErr=""; if(!findAcct(window.aPhone)){window.aErr="No account with this phone number.";render();return;} const code=genCode(); state.auth.sentCode=code; state.auth.step=2; toast("Demo: your code is "+code); }
function resetPass(){ window.aErr=""; if(window.aCode.toUpperCase()!==state.auth.sentCode){window.aErr="That code doesn't match. Check and try again.";render();return;} if(window.aNew.length<4){window.aErr="New password must be at least 4 characters.";render();return;} const a=findAcct(window.aPhone); if(a)a.password=window.aNew; toast("Password changed. Please log in."); state.auth={view:"login",step:1,sentCode:""}; window.aCode="";window.aNew="";window.aPass=""; render(); }

/* ============ shell ============ */
function navHtml(){
  const links=[["buy","Buy"],["sell","Sell"],["repair","Repair"],["offers","Offers"],["careers","Careers"],["faq","FAQ"],["about","About"]];
  const navClick = (id)=> (id==="sell"||id==="repair") ? `openWizard('${id==="sell"?"Sell":"Repair"}')` : `go('${id}')`;
  return `<header class="nav"><div class="nav-inner">
    <div style="display:flex;align-items:center;gap:26px">
      <button class="logo" onclick="go('home')">⚡ Tech<span style="color:var(--brand)">Swap</span></button>
      <nav style="display:flex;gap:4px" class="hide-sm">${links.map(l=>`<button class="navlink ${state.tab===l[0]?"active":""}" onclick="${navClick(l[0])}">${l[1]}</button>`).join("")}</nav>
    </div>
    <div style="display:flex;align-items:center;gap:10px">
      <button class="icon-btn" onclick="toggleTheme()">${state.theme==="light"?"🌙":"☀️"}</button>
      <button class="icon-btn" onclick="state.cartOpen=true;render()">🛒${state.cart.length?`<span class="badge">${state.cart.length}</span>`:""}</button>
      ${state.user?`<div style="position:relative"><button class="acct-btn" onclick="state.acctMenu=!state.acctMenu;render()"><span class="avatar">${state.user.name[0].toUpperCase()}</span><span class="hide-sm" style="font-weight:600;font-size:14px">${esc(state.user.name.split(" ")[0])}</span></button></div>`:`<button class="cta btn" onclick="state.auth={view:'login',step:1,sentCode:''};render()">👤 Login</button>`}
    </div>
  </div>${state.acctMenu&&state.user?`<div class="menu"><div style="padding:10px 14px;border-bottom:1px solid var(--line)"><div style="font-weight:700;font-size:14px">${esc(state.user.name)}</div><div style="color:var(--sub);font-size:12px">${esc(state.user.phone)}</div></div><button onclick="go('dashboard')">🏷 My account</button><button onclick="go('admin')">📊 Admin dashboard</button><button onclick="state.user=null;state.acctMenu=false;toast('Logged out')">↩ Log out</button></div>`:""}</header>`;
}
function footerHtml(){
  const cols=[["Explore",["Buy","Sell","Repair"]],["Company",["About","Careers","FAQ"]],["Legal",["Privacy","Terms","Warranty"]]];
  return `<footer><div class="wrap footgrid">
    <div><div class="logo" style="font-size:20px;margin-bottom:10px">⚡ Tech<span style="color:var(--brand)">Swap</span></div><p style="color:var(--sub);font-size:14px;line-height:1.6;max-width:260px">Sell, buy & repair refurbished electronics — India's trusted device exchange.</p></div>
    ${cols.map(([h,ls])=>`<div><div style="font-weight:700;margin-bottom:10px;font-size:14px">${h}</div>${ls.map(l=>`<button class="footlink" onclick="go('${["Buy","Sell","Repair","About","FAQ","Careers"].includes(l)?l.toLowerCase():"home"}')">${l}</button>`).join("")}</div>`).join("")}
  </div><div style="border-top:1px solid var(--line);margin-top:28px;padding-top:18px;text-align:center;color:var(--sub);font-size:13px">© 2026 TechSwap. Demo prototype.</div></footer>`;
}
function toggleTheme(){ state.theme=state.theme==="light"?"dark":"light"; document.documentElement.setAttribute("data-theme",state.theme); render(); }

function pageHtml(){
  switch(state.tab){
    case "buy": return `<div class="wrap" style="padding-bottom:80px">${buyPage()}</div>`;
    case "sell": return `<div class="wrap" style="padding-bottom:80px">${sellPage()}</div>`;
    case "repair": return `<div class="wrap" style="padding-bottom:80px">${repairPage()}</div>`;
    case "dashboard": return `<div class="wrap" style="padding-bottom:80px">${dashboardPage()}</div>`;
    case "faq": return `<div class="wrap" style="padding-bottom:80px">${faqPage()}</div>`;
    case "about": return `<div class="wrap" style="padding-bottom:80px">${aboutPage()}</div>`;
    case "careers": return `<div class="wrap" style="padding-bottom:80px">${careersPage()}</div>`;
    case "offers": return `<div class="wrap" style="padding-bottom:80px">${offersPage()}</div>`;
    case "wizard": return `<div class="wrap" style="padding-bottom:80px">${wizardPage()}</div>`;
    case "admin": return `<div class="wrap" style="padding-bottom:80px">${adminPage()}</div>`;
    default: return homePage();
  }
}

function render(){
  const focusId=document.activeElement&&document.activeElement.id;
  const selStart=document.activeElement&&document.activeElement.selectionStart;
  document.getElementById("app").innerHTML =
    navHtml()+`<main>${pageHtml()}</main>`+footerHtml()+
    (state.active?productModal(state.active):"")+
    (state.cartOpen?cartDrawer():"")+
    (state.payOpen?payModal():"")+
    (state.auth?authModal():"")+
    (state.toast?`<div class="toast">${esc(state.toast)}</div>`:"");
  // restore focus for live-typing inputs
  if(focusId){ const el=document.getElementById(focusId); if(el){ el.focus(); try{el.setSelectionRange(selStart,selStart);}catch(e){} } }
}

document.documentElement.setAttribute("data-theme","light");
render();
</script></body></html>
