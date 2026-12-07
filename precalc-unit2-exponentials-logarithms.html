<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sopaan · Exponentials &amp; Logarithms</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,700&family=Source+Sans+3:wght@400;600;700&family=IBM+Plex+Mono:wght@500;600&display=swap">
<style>
  html,body{margin:0;} img{max-width:100%;} [hidden]{display:none !important;}
  :root{
    --navy:#16264A; --navy-2:#1F3B6B; --gold:#C79A3E; --gold-soft:#F3E7C9;
    --paper:#FBF9F4; --paper-2:#F1EAD8; --card:#FFFFFF;
    --ink:#211E1A; --ink-soft:#655D4C; --rule:#E4DCC8;
    --success:#2E8B57; --success-soft:#E1F2E7;
    --danger:#BF4B45; --danger-soft:#FAE3E1;
    --locked:#C7BEA9;
    --focus:#1F3B6B;
    --accent-text:#1F3B6B; --retry-text:#8A661F;
    color-scheme:light;
  }
  @media (prefers-color-scheme: dark){
    :root:not([data-theme="light"]){
      --navy:#0E1830; --navy-2:#16264A; --gold:#E0B75B; --gold-soft:#3A2F16;
      --paper:#141210; --paper-2:#1C1914; --card:#1C1914;
      --ink:#EDE7DA; --ink-soft:#B2A996; --rule:#3A342A;
      --success:#7BC79A; --success-soft:#1B2E22;
      --danger:#E38884; --danger-soft:#331D1B;
      --locked:#4A4436;
      --focus:#E0B75B;
      --accent-text:#E0B75B; --retry-text:#E0B75B;
      color-scheme:dark;
    }
  }
  :root[data-theme="dark"]{
    --navy:#0E1830; --navy-2:#16264A; --gold:#E0B75B; --gold-soft:#3A2F16;
    --paper:#141210; --paper-2:#1C1914; --card:#1C1914;
    --ink:#EDE7DA; --ink-soft:#B2A996; --rule:#3A342A;
    --success:#7BC79A; --success-soft:#1B2E22;
    --danger:#E38884; --danger-soft:#331D1B;
    --locked:#4A4436;
    --focus:#E0B75B;
    --accent-text:#E0B75B; --retry-text:#E0B75B;
    color-scheme:dark;
  }

  *{box-sizing:border-box;}
  body{background:var(--paper); color:var(--ink); font-family:'Source Sans 3',-apple-system,'Segoe UI',sans-serif; padding-inline:0; padding-block:0;}
  h1,h2,h3{font-family:'Fraunces',Georgia,serif; text-wrap:balance; margin:0;}
  .num{font-family:'IBM Plex Mono',ui-monospace,monospace; font-variant-numeric:tabular-nums;}

  header.brand{
    background:linear-gradient(155deg,var(--navy) 0%, var(--navy-2) 100%);
    color:#F4EFDF; padding-block:calc(20px + env(safe-area-inset-top,0px)) 18px; padding-inline:20px;
  }
  .brand-row{display:flex; align-items:center; gap:12px; max-width:900px; margin:0 auto;}
  .crest{
    width:42px; height:42px; border-radius:10px; background:var(--gold); color:var(--navy);
    display:flex; align-items:center; justify-content:center; font-family:'Fraunces',serif; font-weight:700; font-size:18px; flex-shrink:0;
  }
  .brand-name{font-size:12px; letter-spacing:.08em; text-transform:uppercase; color:var(--gold); font-weight:700;}
  .series-name{font-size:19px; font-weight:700; font-family:'Fraunces',serif;}
  .chapter-eyebrow{max-width:900px; margin:14px auto 0; font-size:12px; letter-spacing:.06em; text-transform:uppercase; color:#AEB9D6;}
  .chapter-title{font-size:28px; max-width:900px; margin:2px auto 0;}
  .chapter-sub{font-size:14.5px; color:var(--gold); font-weight:700; max-width:900px; margin:3px auto 0;}

  .chapter-progress{max-width:900px; margin:14px auto 0; display:flex; align-items:center; gap:10px;}
  .cp-track{flex:1; height:6px; border-radius:99px; background:rgba(255,255,255,.18); overflow:hidden;}
  .cp-fill{height:100%; background:var(--gold); border-radius:99px; transition:width .3s ease;}
  .cp-label{font-size:11.5px; color:#CFD7EA; white-space:nowrap;}

  .tabbar{position:sticky; top:env(safe-area-inset-top,0px); z-index:15; background:var(--paper); border-bottom:1px solid var(--rule); overflow-x:auto; white-space:nowrap;}
  .tabbar-inner{max-width:900px; margin:0 auto; display:flex; padding-inline:16px;}
  .tab-btn{font-family:inherit; font-size:14px; font-weight:600; color:var(--ink-soft); background:none; border:none; padding:13px 16px; cursor:pointer; position:relative; flex-shrink:0;}
  .tab-btn.active{color:var(--accent-text);}
  .tab-btn.active::after{content:''; position:absolute; left:12px; right:12px; bottom:0; height:3px; background:var(--gold); border-radius:3px 3px 0 0;}
  .tab-count{font-size:11px; color:var(--ink-soft); margin-left:5px;}

  .slide-progress{max-width:900px; margin:0 auto; padding:10px 16px 0; display:flex; align-items:center; gap:10px;}
  .sp-track{flex:1; height:5px; border-radius:99px; background:var(--rule); overflow:hidden;}
  .sp-fill{height:100%; background:var(--accent-text); border-radius:99px; transition:width .3s ease;}
  .sp-label{font-size:12px; color:var(--ink-soft); white-space:nowrap; font-weight:600;}

  .wrap{max-width:900px; margin:0 auto; padding:16px 16px calc(110px + env(safe-area-inset-bottom,0px));}

  .qcard{background:var(--card); border:1px solid var(--rule); border-radius:14px; padding:18px;}
  .qhead{display:flex; align-items:flex-start; gap:10px; margin-bottom:10px;}
  .qnum{width:32px; height:32px; border-radius:8px; background:var(--gold-soft); color:var(--accent-text); display:flex; align-items:center; justify-content:center; font-weight:700; font-family:'Fraunces',serif; flex-shrink:0; font-size:14px;}
  .qtext{font-size:16px; line-height:1.55; flex:1;}
  .qtag{font-size:10.5px; color:var(--gold); background:var(--gold-soft); padding:2px 7px; border-radius:99px; font-weight:700; margin-left:6px; white-space:nowrap;}
  .marks-pill{font-size:11px; font-weight:700; color:var(--ink-soft); border:1px solid var(--rule); padding:3px 9px; border-radius:99px; margin-left:auto; flex-shrink:0; white-space:nowrap;}
  .step-badge{font-size:11px; font-weight:700; color:var(--accent-text); background:var(--paper-2); border:1px solid var(--rule); padding:3px 9px; border-radius:99px; display:inline-block; margin-bottom:12px;}

  .options{display:flex; flex-direction:column; gap:8px; margin-top:10px;}
  .opt{display:flex; align-items:center; gap:10px; padding:11px 12px; border:1.5px solid var(--rule); border-radius:10px; cursor:pointer; font-size:15px; background:var(--paper);}
  .opt input{accent-color:var(--navy-2);}
  .opt.is-correct{border-color:var(--success); background:var(--success-soft);}
  .opt.is-wrong{border-color:var(--danger); background:var(--danger-soft);}
  .opt.locked{cursor:not-allowed;}

  .subpart-label{font-weight:700; font-size:12.5px; color:var(--accent-text); text-transform:uppercase; letter-spacing:.03em; margin:14px 0 6px;}
  .or-divider{text-align:center; font-size:11px; font-weight:700; letter-spacing:.08em; color:var(--ink-soft); margin:8px 0;}

  .steps{display:flex; flex-direction:column; gap:10px;}
  .step-line{font-size:14.5px; line-height:1.9; background:var(--paper); border:1px dashed var(--rule); border-radius:10px; padding:9px 12px;}
  .step-line.resolved{opacity:.9;}
  .blank-input{font-family:'IBM Plex Mono',monospace; font-size:14px; border:1.5px solid var(--rule); border-radius:6px; padding:3px 8px; width:120px; background:var(--card); color:var(--ink); margin:0 2px;}
  .blank-input:focus{outline:none; border-color:var(--focus); box-shadow:0 0 0 3px var(--gold-soft);}
  .blank-input.is-correct{border-color:var(--success); background:var(--success-soft);}
  .blank-input.is-wrong{border-color:var(--danger); background:var(--danger-soft);}
  .blank-input[disabled]{opacity:.85;}
  .reveal-note{font-size:12px; color:var(--danger); padding-left:2px; margin-top:-2px;}

  .feedback{font-size:13.5px; padding:10px 12px; border-radius:9px; margin-top:14px; display:none;}
  .feedback.show{display:block;}
  .feedback.ok{background:var(--success-soft); color:var(--success);}
  .feedback.retry{background:var(--gold-soft); color:var(--retry-text);}
  .feedback.reveal{background:var(--danger-soft); color:var(--danger);}
  .feedback.err{background:var(--danger-soft); color:var(--danger);}
  .attempts-dots{display:inline-flex; gap:4px; margin-left:2px;}
  .attempts-dots span{width:6px; height:6px; border-radius:50%; background:var(--ink-soft); opacity:.3; display:inline-block;}
  .attempts-dots span.used{opacity:1; background:var(--danger);}

  .ar-box{background:var(--paper-2); border-radius:10px; padding:10px 12px; margin-bottom:12px; font-size:13px; color:var(--ink-soft);}

  .navbar{
    position:fixed; left:0; right:0; bottom:0; z-index:30; background:var(--paper);
    border-top:1px solid var(--rule); padding:10px 16px calc(10px + env(safe-area-inset-bottom,0px));
  }
  .navbar-inner{max-width:900px; margin:0 auto; display:flex; gap:8px; flex-wrap:wrap; align-items:center;}
  .btn{font-family:inherit; font-size:13.5px; font-weight:700; padding:10px 14px; border-radius:9px; border:1.5px solid var(--rule); background:var(--card); color:var(--ink); cursor:pointer;}
  .btn:hover{border-color:var(--navy-2);}
  .btn:disabled{opacity:.4; cursor:not-allowed;}
  .btn-primary{background:var(--navy-2); color:#fff; border-color:var(--navy-2);}
  .navbar .spacer{flex:1;}

  .fab{position:fixed; right:16px; bottom:calc(74px + env(safe-area-inset-bottom,0px)); background:var(--gold); color:var(--navy); border:none; border-radius:999px; padding:11px 16px; font-family:inherit; font-weight:700; font-size:13px; display:flex; align-items:center; gap:7px; cursor:pointer; box-shadow:0 6px 16px rgba(0,0,0,.18); z-index:35;}
  .fab-badge{background:rgba(255,255,255,.55); border-radius:99px; padding:1px 7px; font-size:11px;}

  .overlay{position:fixed; inset:0; background:rgba(20,18,14,.45); z-index:50; display:none; align-items:flex-end; justify-content:center;}
  .overlay.show{display:flex;}
  .palette{background:var(--card); width:min(480px,100%); max-height:78vh; overflow-y:auto; border-radius:18px 18px 0 0; padding:18px 18px calc(18px + env(safe-area-inset-bottom,0px)); border:1px solid var(--rule); border-bottom:none;}
  @media (min-width:640px){ .overlay{align-items:center;} .palette{border-radius:18px; border-bottom:1px solid var(--rule); max-height:74vh;} }
  .palette-head{display:flex; align-items:center; justify-content:space-between; margin-bottom:6px;}
  .palette-head h2{font-size:16px;}
  .palette-close{background:none; border:none; font-size:20px; color:var(--ink-soft); cursor:pointer; padding:4px;}
  .palette-legend{display:flex; gap:12px; flex-wrap:wrap; font-size:11px; color:var(--ink-soft); margin:10px 0 14px;}
  .palette-legend span{display:inline-flex; align-items:center; gap:5px;}
  .dot{width:9px; height:9px; border-radius:50%; display:inline-block;}
  .dot.correct{background:var(--success);} .dot.revealed{background:var(--danger);}
  .dot.skipped{background:var(--gold);} .dot.locked{background:var(--locked);}
  .dot.current{background:var(--navy-2);}
  .chip-grid{display:grid; grid-template-columns:repeat(auto-fill,minmax(48px,1fr)); gap:8px;}
  .chip{border:1.5px solid var(--rule); border-radius:9px; padding:8px 4px; text-align:center; font-family:'IBM Plex Mono',monospace; font-size:12.5px; font-weight:600; cursor:pointer; background:var(--paper); color:var(--ink);}
  .chip[data-status="correct"]{border-color:var(--success); background:var(--success-soft); color:var(--success);}
  .chip[data-status="revealed"]{border-color:var(--danger); background:var(--danger-soft); color:var(--danger);}
  .chip[data-status="skipped"]{border-color:var(--gold); background:var(--gold-soft); color:var(--retry-text);}
  .chip[data-status="locked"]{border-color:var(--rule); color:var(--locked); cursor:not-allowed; background:var(--paper-2);}
  .chip[data-status="current"]{outline:2px solid var(--navy-2); outline-offset:1px;}

  .toast{position:fixed; left:50%; bottom:calc(140px + env(safe-area-inset-bottom,0px)); transform:translateX(-50%); background:var(--ink); color:var(--paper); padding:9px 16px; border-radius:99px; font-size:13px; opacity:0; pointer-events:none; transition:opacity .25s ease; z-index:60;}
  .toast.show{opacity:1;}

  .done-card{text-align:center; padding:36px 20px;}
  .done-card .big{font-size:38px; margin-bottom:6px;}
  .score-pills{display:flex; gap:10px; justify-content:center; flex-wrap:wrap; margin:16px 0;}
  .score-pill{padding:8px 16px; border-radius:99px; font-size:13px; font-weight:700;}

  footer.brandfoot{max-width:900px; margin:14px auto 0; padding:0 16px calc(110px + env(safe-area-inset-bottom,0px)); text-align:center; font-size:12px; color:var(--ink-soft);}

  .mode-pill{font-family:inherit; font-size:12.5px; font-weight:700; color:var(--navy); background:var(--gold); border:none; border-radius:99px; padding:6px 14px; cursor:pointer; margin-top:12px; display:inline-flex; align-items:center; gap:6px;}
  .mode-pick{display:flex; flex-direction:column; gap:14px; padding:8px 0 24px;}
  .mode-card{background:var(--card); border:1.5px solid var(--rule); border-radius:16px; padding:22px; cursor:pointer; text-align:left;}
  .mode-card:hover{border-color:var(--navy-2);}
  .mode-card .mode-icon{font-size:26px; margin-bottom:8px;}
  .mode-card h3{font-size:18px; margin-bottom:6px;}
  .mode-card p{font-size:13.5px; color:var(--ink-soft); line-height:1.5; margin:0;}
  .quiz-hint{font-size:12.5px; color:var(--ink-soft); background:var(--paper-2); border-radius:9px; padding:8px 12px; margin-bottom:14px;}
  .review-row{border:1px solid var(--rule); border-radius:10px; padding:11px 13px; margin-bottom:10px;}
  .review-tag{font-size:11.5px; font-weight:700; margin-bottom:4px; display:block;}
  .review-tag.ok{color:var(--success);} .review-tag.bad{color:var(--danger);} .review-tag.na{color:var(--ink-soft);}
  .review-q{font-size:13.5px; margin-bottom:6px; color:var(--ink-soft);}
  .review-ans{font-size:13px; margin-bottom:2px;}

  .who-row{max-width:900px; margin:12px auto 0; display:flex; flex-wrap:wrap; gap:8px; align-items:center;}
  .who-row .mode-pill{margin-top:0;}
  .who{display:inline-flex; flex-wrap:wrap; align-items:center; gap:6px; font-size:12.5px; color:#CFD7EA;}
  .who b{color:#F4EFDF;}
  .who button{font-family:inherit; font-size:12px; font-weight:700; color:#F4EFDF; background:rgba(255,255,255,.12); border:1px solid rgba(255,255,255,.22); border-radius:99px; padding:5px 11px; cursor:pointer;}
  .who button:hover{background:rgba(255,255,255,.2);}
  .login-card{max-width:460px; margin:8px auto 0; background:var(--card); border:1px solid var(--rule); border-radius:16px; padding:22px;}
  .login-card h2{font-size:21px; margin-bottom:4px;}
  .login-card p.lead{font-size:13.5px; color:var(--ink-soft); margin:0 0 16px; line-height:1.5;}
  .fld{display:flex; flex-direction:column; gap:5px; margin-bottom:12px;}
  .fld label{font-size:12px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; color:var(--ink-soft);}
  .fld input{font-family:inherit; font-size:15px; padding:10px 12px; border:1.5px solid var(--rule); border-radius:9px; background:var(--paper); color:var(--ink);}
  .fld input:focus{outline:none; border-color:var(--focus); box-shadow:0 0 0 3px var(--gold-soft);}
  .fld-row{display:grid; grid-template-columns:1fr 1fr; gap:10px;}
  .login-err{font-size:13px; color:var(--danger); background:var(--danger-soft); border-radius:8px; padding:8px 10px; margin-bottom:12px;}
  .login-note{font-size:12px; color:var(--ink-soft); margin-top:12px; line-height:1.5;}
  .known{margin:0 0 16px; display:flex; flex-direction:column; gap:6px;}
  .known-label{font-size:12px; font-weight:700; letter-spacing:.04em; text-transform:uppercase; color:var(--ink-soft);}
  .known-btn{display:flex; justify-content:space-between; align-items:center; gap:10px; text-align:left; font-family:inherit; font-size:14.5px; padding:10px 12px; border:1.5px solid var(--rule); border-radius:10px; background:var(--paper); color:var(--ink); cursor:pointer;}
  .known-btn:hover{border-color:var(--navy-2);}
  .known-btn small{font-size:12px; color:var(--ink-soft);}
  .rec-card{background:var(--card); border:1px solid var(--rule); border-radius:14px; padding:18px; margin-bottom:14px;}
  .rec-card h2{font-size:19px; margin-bottom:10px;}
  .rec-card h3{font-size:15px; margin:4px 0 8px;}
  .rec-table-wrap{overflow-x:auto;}
  .rec-table{width:100%; border-collapse:collapse; font-size:13.5px; font-variant-numeric:tabular-nums;}
  .rec-table th{text-align:left; font-size:11.5px; text-transform:uppercase; letter-spacing:.04em; color:var(--ink-soft); padding:6px 8px; border-bottom:1px solid var(--rule); white-space:nowrap;}
  .rec-table td{padding:8px; border-bottom:1px solid var(--rule); white-space:nowrap;}
  .rec-bar{display:inline-block; width:70px; height:6px; border-radius:99px; background:var(--rule); overflow:hidden; vertical-align:middle; margin-right:6px;}
  .rec-bar i{display:block; height:100%; background:var(--success);}
  .rec-empty{font-size:13.5px; color:var(--ink-soft);}
  .sec-sub{max-width:900px; margin:0 auto; padding:10px 16px 0; font-size:12.5px; font-weight:700; color:var(--accent-text); letter-spacing:.02em;}
  .opt{flex-wrap:wrap;}
  .opt-l{font-family:'IBM Plex Mono',monospace; font-size:13px; font-weight:600; color:var(--ink-soft);}
  .opt-t{flex:1; min-width:0;}
  .opt.is-chosen:not(.is-correct):not(.is-wrong){border-color:var(--navy-2); background:var(--gold-soft);}
  .opt-tag{font-size:11px; font-weight:700; padding:2px 8px; border-radius:99px; background:var(--card); border:1px solid currentColor; white-space:nowrap;}
  .opt.is-correct .opt-tag{color:var(--success);} .opt.is-wrong .opt-tag{color:var(--danger);} .opt.is-chosen:not(.is-correct):not(.is-wrong) .opt-tag{color:var(--accent-text);}
  .chosen{font-size:13.5px; margin-top:10px; padding:8px 12px; border-radius:9px;}
  .chosen.ok{background:var(--success-soft); color:var(--success);} .chosen.bad{background:var(--danger-soft); color:var(--danger);}
  .chosen + .chosen{margin-top:6px;}
  .solution{margin-top:14px; border:1px solid var(--rule); border-left:4px solid var(--gold); background:var(--paper-2); border-radius:10px; padding:12px 14px;}
  .sol-h{font-family:'Fraunces',Georgia,serif; font-weight:700; font-size:14px; color:var(--accent-text); margin-bottom:6px;}
  .sol-line{font-size:14.5px; line-height:1.7;}
  .rev-sol summary{cursor:pointer; font-size:12.5px; font-weight:700; color:var(--accent-text); margin-top:6px;}
  .rev-sol .solution{margin-top:8px;}
  .chapter-credit{max-width:900px; margin:4px auto 0; font-size:12px; color:#CFD7EA;}
  footer.brandfoot a{color:inherit;}
  .blank-input.wide{width:260px; max-width:100%; font-family:'Source Sans 3',sans-serif;}
  .blank-input.expr{width:170px; max-width:100%;}
  /*fix-layout*/ .cp-fill,.sp-fill{width:0;} .fld{min-width:0;} .fld input{width:100%; min-width:0; box-sizing:border-box;}
  .fig{margin:6px 0 10px; display:flex; justify-content:center;}
  .figsvg{width:100%; max-width:340px; height:auto; overflow:visible;}
  .figsvg .ln,.figsvg .arm{stroke:var(--ink); stroke-width:1.6; fill:none;}
  .figsvg .arm{stroke:var(--accent-text); stroke-width:2;}
  .figsvg .pt{fill:var(--ink);}
  .figsvg .lb{fill:var(--ink); font:600 13px 'Source Sans 3',sans-serif;}
  .figsvg .al{fill:var(--accent-text); font:700 12px 'Source Sans 3',sans-serif;}
  .figsvg .wg{fill:var(--gold-soft); stroke:var(--gold); stroke-width:1.2;}
  .figsvg .wg2{fill:rgba(199,154,62,.35); stroke:var(--gold); stroke-width:1.2;}
  .figsvg .ra{fill:none; stroke:var(--ink); stroke-width:1.2;}
  .figsvg .ahd{fill:var(--ink);}
  .figsvg .pr{fill:var(--paper-2); stroke:var(--ink-soft); stroke-width:1.2;}
  .figsvg .tk{stroke:var(--ink-soft); stroke-width:.8;}
  .figsvg .po{fill:var(--ink); font:600 8.5px 'IBM Plex Mono',monospace;}
  .figsvg .pi{fill:var(--danger); font:600 7.5px 'IBM Plex Mono',monospace;}
  .figsvg .sh{fill:var(--gold-soft); stroke:var(--ink); stroke-width:1.5; stroke-linejoin:round;}
  .figsvg .sh2{fill:rgba(199,154,62,.38); stroke:var(--ink); stroke-width:1.5; stroke-linejoin:round;}
  .figsvg .sh3{fill:rgba(199,154,62,.22); stroke:var(--ink); stroke-width:1.5; stroke-linejoin:round;}
  .figsvg .none{fill:none;}
  .figsvg .hid{stroke-dasharray:5 4; fill:none;}
  .figsvg .tick{stroke:var(--ink); stroke-width:1.4; fill:none;}
  .figsvg .shd{fill:var(--accent-text); fill-opacity:.55;}
  .figsvg .cell{fill:var(--card); stroke:var(--ink); stroke-width:1.1;}
  .figsvg .dr{fill:var(--danger);} .figsvg .dw{fill:var(--card); stroke:var(--ink); stroke-width:1.2;}
  .figsvg .dotfill{fill:var(--danger);}
  .tt{border-collapse:collapse; font-size:13.5px; margin:4px auto; font-variant-numeric:tabular-nums;} .tt th,.tt td{border:1px solid var(--rule); padding:4px 9px; text-align:left;} .tt th{background:var(--paper-2); font-weight:700;} .ttw{overflow-x:auto; max-width:100%;}
  .fq{display:inline-flex; flex-direction:column; vertical-align:middle; text-align:center; font-size:.82em; line-height:1.12; margin:0 2px;}
  .fq>span:first-child{border-bottom:1.5px solid currentColor; padding:0 2px;}
  .fq>span:last-child{padding:0 2px;}
  .mx{white-space:nowrap;}
  .blank-input.fr{width:110px;}
  @media (prefers-reduced-motion:reduce){ *{transition:none !important;} }
.datline{display:block;margin-top:8px;padding:8px 10px;border-radius:8px;background:var(--paper-2);font:500 14px/1.7 'IBM Plex Mono',monospace;word-spacing:2px;overflow-wrap:anywhere;}

  .theory{display:flex;flex-direction:column;gap:16px;padding-bottom:40px;}
  .hub{display:grid;grid-template-columns:1fr;gap:12px;}
  @media (min-width:640px){ .hub{grid-template-columns:repeat(3,1fr);} }
  .hub-card{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:16px;display:flex;flex-direction:column;gap:8px;}
  .hub-card h3{font-family:'Fraunces',serif;font-size:18px;margin:0;color:var(--accent-text);}
  .hub-card p{margin:0;font-size:14px;color:var(--ink-soft);line-height:1.5;}
  .hub-btns{display:flex;flex-wrap:wrap;gap:8px;margin-top:auto;}
  .hub-btn{min-height:40px;border:1.5px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:10px;padding:8px 12px;font:600 14px 'Source Sans 3',sans-serif;cursor:pointer;text-align:left;}
  .hub-btn:hover{border-color:var(--gold);}
  .hub-btn.primary{background:var(--navy);color:#F4EFDF;border-color:var(--navy);}
  .note{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:18px;scroll-margin-top:120px;}
  .note h2{font-family:'Fraunces',serif;font-size:22px;margin:0 0 4px;color:var(--ink);}
  .note .lt{font-size:13.5px;color:var(--ink-soft);margin:0 0 12px;}
  .note .lt b{color:var(--accent-text);}
  .note h4{font:700 15px 'Source Sans 3',sans-serif;margin:16px 0 6px;color:var(--accent-text);}
  .note p,.note li{font-size:15.5px;line-height:1.6;}
  .note ul{padding-left:20px;margin:6px 0;}
  .keybox{background:var(--gold-soft);border-left:4px solid var(--gold);border-radius:8px;padding:10px 12px;margin:10px 0;font-size:15px;line-height:1.6;}
  .keybox b{color:var(--ink);}
  .ex{background:var(--paper-2);border-radius:10px;padding:12px;margin:10px 0;}
  .ex .exh{font-family:'Fraunces',serif;font-weight:700;color:var(--accent-text);margin-bottom:4px;}
  .ex .exl{font-size:15px;line-height:1.7;}
  .ttab{width:100%;border-collapse:collapse;font-size:14.5px;margin:8px 0;}
  .ttab th,.ttab td{border:1px solid var(--rule);padding:7px 8px;text-align:left;vertical-align:top;}
  .ttab th{background:var(--paper-2);}
  .tscroll{overflow-x:auto;}
  .mono{font-family:'IBM Plex Mono',monospace;font-size:.92em;}
  @media (max-width:480px){ .ttab{font-size:13.5px;} .ttab th,.ttab td{padding:6px;} }
  .note .figsvg{max-width:100%;height:auto;display:block;margin:8px auto;}


  .rep-top{display:flex;flex-wrap:wrap;gap:18px;align-items:center;justify-content:center;margin-top:8px;}
  .rep-legend{flex:1;min-width:220px;display:flex;flex-direction:column;gap:8px;}
  .rep-cap{font:700 13px 'Source Sans 3',sans-serif;color:var(--ink-soft);text-transform:uppercase;letter-spacing:.05em;}
  .rep-li{display:flex;align-items:center;gap:6px;font-size:15px;}
  .rep-n{margin-left:auto;white-space:nowrap;padding-left:8px;font-family:'IBM Plex Mono',monospace;font-weight:600;}
  .sw{display:inline-block;width:12px;height:12px;border-radius:3px;flex:none;}
  .rep-grid{display:grid;grid-template-columns:1fr;gap:12px;}
  @media (min-width:640px){ .rep-grid{grid-template-columns:1fr 1fr;} }
  .rep-card{background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:14px;display:flex;flex-direction:column;gap:10px;}
  .rep-h{display:flex;align-items:center;gap:8px;font:700 16px 'Source Sans 3',sans-serif;}
  .crit{display:inline-grid;place-items:center;width:28px;height:28px;border-radius:50%;color:var(--card);font:700 15px Fraunces,serif;flex:none;}
  .rep-row{display:flex;gap:14px;align-items:center;}
  .rep-stats{display:flex;flex-direction:column;gap:5px;font-size:14.5px;}
  .rep-stats div{display:flex;align-items:center;gap:6px;}
  .rep-lvl{margin-top:4px;color:var(--accent-text);} .rep-lvl span{color:var(--ink-soft);font-size:13px;}
  .rep-note{font-size:13px;color:var(--ink-soft);}


  .skip-chips{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:12px 0;}
  .skip-chips .chip{min-width:48px;min-height:40px;cursor:pointer;border:1.5px solid var(--gold);background:var(--gold-soft);color:var(--retry-text);border-radius:10px;font:600 14px 'IBM Plex Mono',monospace;}
  .skip-btns{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;margin-top:12px;}


  .kb-toggle{border:none;background:transparent;font-size:15px;cursor:pointer;padding:0 2px;vertical-align:middle;opacity:.7;}
  .vkb{position:fixed;left:0;right:0;bottom:0;z-index:80;background:var(--paper-2);border-top:1px solid var(--rule);box-shadow:0 -6px 20px rgba(0,0,0,.12);padding:6px 6px 8px;display:none;}
  .vkb.show{display:block;}
  .vkb-top{display:flex;justify-content:space-between;align-items:center;max-width:640px;margin:0 auto 4px;font:600 12px 'Source Sans 3',sans-serif;color:var(--ink-soft);}
  .vkb-link{border:none;background:none;color:var(--accent-text);font:600 12px 'Source Sans 3',sans-serif;cursor:pointer;text-decoration:underline;}
  .vkb-row{display:flex;gap:5px;max-width:640px;margin:0 auto 5px;}
  .vkb-k{flex:1;min-height:42px;border:1px solid var(--rule);border-radius:8px;background:var(--card);color:var(--ink);font:600 17px 'IBM Plex Mono',monospace;cursor:pointer;padding:0;}
  .vkb-k.fn{font:600 13px 'Source Sans 3',sans-serif;background:var(--gold-soft);}
  .vkb-k.done{background:var(--navy);color:#F4EFDF;border-color:var(--navy);}
  .vkb-k:active{transform:scale(.96);}
  body.kb-open .wrap{padding-bottom:360px;}
  body.kb-open .fab{display:none;}
  .tool-bar{display:flex;gap:8px;flex-wrap:wrap;margin:-4px 0 10px;}
  .tool-btn{min-height:36px;border:1.5px solid var(--gold);background:var(--gold-soft);color:var(--ink);border-radius:18px;padding:4px 12px;font:600 13.5px 'Source Sans 3',sans-serif;cursor:pointer;}
  .tool-panel{position:fixed;z-index:85;background:var(--card);border:1px solid var(--rule);border-radius:14px;box-shadow:0 10px 30px rgba(0,0,0,.25);display:none;}
  .tool-panel.show{display:block;}
  .tp-head{display:flex;align-items:center;gap:8px;padding:8px 10px;border-bottom:1px solid var(--rule);font:600 14px 'Source Sans 3',sans-serif;}
  .tp-note{font-size:12px;color:var(--ink-soft);font-weight:500;}
  .tp-x{margin-left:auto;border:1px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:8px;min-height:32px;padding:2px 10px;cursor:pointer;font:600 13px 'Source Sans 3',sans-serif;}
  .tp-x + .tp-x{margin-left:0;}
  .calc{right:12px;bottom:84px;width:min(330px,calc(100vw - 24px));}
  body.calc-open .wrap{padding-bottom:440px;}
  body.calc-open .fab{display:none;}
  @media (max-width:640px){ .calc{left:6px;right:6px;width:auto;} .calc-keys button{min-height:36px;} }
  .calc-disp{padding:8px 12px;text-align:right;background:var(--paper-2);}
  .calc-expr{font:500 13px 'IBM Plex Mono',monospace;color:var(--ink-soft);min-height:18px;word-break:break-all;}
  .calc-res{font:600 24px 'IBM Plex Mono',monospace;color:var(--ink);word-break:break-all;}
  .calc-keys{display:grid;grid-template-columns:repeat(6,1fr);gap:5px;padding:8px;}
  .calc-keys button{min-height:40px;border:1px solid var(--rule);border-radius:8px;background:var(--card);color:var(--ink);font:600 14px 'IBM Plex Mono',monospace;cursor:pointer;padding:0;}
  .calc-keys button.fn{background:var(--gold-soft);font-family:'Source Sans 3',sans-serif;font-size:13px;}
  .calc-keys button.eq{grid-column:span 2;background:var(--navy);color:#F4EFDF;border-color:var(--navy);}
  .desmos{left:50%;top:50%;transform:translate(-50%,-50%);width:min(760px,calc(100vw - 16px));height:min(560px,calc(100vh - 90px));flex-direction:column;}
  .desmos.show{display:flex;}
  #desmosBox{flex:1;min-height:0;border-radius:0 0 14px 14px;overflow:hidden;}
  .desmos-msg{padding:24px;text-align:center;color:var(--ink-soft);}
  .chip[data-status="skipped"]{cursor:pointer;}
  .chip[data-status="answered"]{border-color:var(--accent-text);color:var(--accent-text);}


  button.crest-home{border:none;padding:0;position:relative;cursor:pointer;transition:transform .15s ease;}
  button.crest-home:hover,button.crest-home:focus-visible{transform:scale(1.06);outline:2px solid var(--gold);outline-offset:2px;}
  .crest-h{position:absolute;right:-7px;bottom:-7px;width:18px;height:18px;border-radius:50%;background:#F4EFDF;color:var(--navy);font:700 12px/18px 'Source Sans 3',sans-serif;text-align:center;box-shadow:0 1px 3px rgba(0,0,0,.3);}
  .brand .brand-row{position:relative;}
  .bmasw{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);display:flex;flex-shrink:0;white-space:nowrap;align-items:center;gap:6px;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.25);border-radius:99px;padding:5px 14px;color:#F4EFDF;}
  .bmasw-ic{font-size:16px;} .bmasw-t{font:600 20px 'IBM Plex Mono',monospace;letter-spacing:.02em;min-width:62px;text-align:center;}
  .bmasw-b{border:none;background:rgba(255,255,255,.18);color:#F4EFDF;border-radius:50%;width:30px;height:30px;cursor:pointer;font-size:13px;}
  .bmasw.off{display:none;}
  @media (max-width:560px){ .bmasw{position:static;transform:none;margin-left:auto;padding:4px 5px 4px 8px;gap:4px;} .bmasw-ic{display:none;} .bmasw-t{font-size:16px;min-width:48px;} .bmasw-b{width:26px;height:26px;} .brand .series-name{font-size:15px;} .brand .brand-name{font-size:10.5px;} .brand .brand-row>div:not(.bmasw){min-width:0;} }
  .bmasw-done{font:600 15px 'IBM Plex Mono',monospace;color:var(--accent-text);margin:4px 0 8px;}
  .sp-fab{position:fixed;left:14px;bottom:84px;z-index:60;border:1.5px solid var(--navy-2);background:var(--card);color:var(--ink);border-radius:99px;padding:9px 14px;font:700 14px 'Source Sans 3',sans-serif;box-shadow:0 4px 14px rgba(0,0,0,.15);cursor:pointer;}
  .sp-fab.on{background:var(--navy);color:#F4EFDF;}
  body.kb-open .sp-fab{display:none;}
  .sp-canvas{position:absolute;z-index:55;display:none;touch-action:none;cursor:crosshair;}
  .sp-canvas.passive{pointer-events:none;cursor:default;}
  .sp-bar{position:fixed;top:8px;left:8px;right:8px;margin:0 auto;width:max-content;z-index:90;display:none;align-items:center;gap:6px;background:var(--card);border:1px solid var(--rule);border-radius:14px;padding:6px 8px;box-shadow:0 6px 20px rgba(0,0,0,.2);max-width:calc(100vw - 16px);flex-wrap:wrap;justify-content:center;}
  .sp-lbl{font:700 13px 'Source Sans 3',sans-serif;color:var(--ink-soft);margin-right:2px;}
  .sp-pen,.sp-tool{width:38px;height:38px;border-radius:10px;border:1.5px solid var(--rule);background:var(--paper);cursor:pointer;display:inline-flex;align-items:center;justify-content:center;font-size:17px;padding:0;color:var(--ink);}
  .sp-pen i{width:20px;height:20px;border-radius:50%;display:block;}
  .sp-pen.on,.sp-tool.on{border-color:var(--navy-2);box-shadow:0 0 0 3px var(--gold-soft);}
  @media (max-width:560px){ .sp-lbl{display:none;} .sp-pen,.sp-tool{width:34px;height:34px;} .sp-fab span{display:none;} }

  /* larger reading sizes */
  .chapter-eyebrow{font-size:13.5px;}
  .chapter-title{font-size:36px;line-height:1.15;}
  .chapter-sub{font-size:16.5px;}
  .tab-btn{font-size:15.5px;}
  .sec-sub{font-size:15px;}
  .qtext{font-size:19px;line-height:1.55;}
  .qnum{width:36px;height:36px;font-size:16px;}
  .opt{font-size:17.5px;padding:12px 14px;}
  .step-line{font-size:17.5px;line-height:2;}
  .blank-input{font-size:16px;}
  .sol-line{font-size:16.5px;}
  .feedback{font-size:15px;}
  .note h2{font-size:28px;}
  .note h4{font-size:19px;}
  .note p,.note li{font-size:17.5px;line-height:1.65;}
  .note .lt{font-size:15.5px;}
  .ex .exh{font-size:18px;} .ex .exl{font-size:16.5px;}
  .keybox{font-size:16.5px;}
  .ttab{font-size:15.5px;}
  .hub-card h3{font-size:21px;} .hub-card p{font-size:15.5px;} .hub-btn{font-size:15px;}
  @media (max-width:480px){ .chapter-title{font-size:30px;} .qtext{font-size:18px;} .opt,.step-line{font-size:16.5px;} .note h2{font-size:24px;} .note p,.note li{font-size:16.5px;} }

  /* v4 celebration */
  .v4conf{position:fixed;inset:0;width:100vw;height:100vh;pointer-events:none;z-index:9999;}
  .v4ban{background:linear-gradient(135deg,var(--gold-soft),var(--card));border:2px solid var(--gold);border-radius:18px;padding:18px 14px 16px;margin:-4px 0 18px;text-align:center;animation:v4pop .55s cubic-bezier(.2,1.6,.4,1);}
  @keyframes v4pop{0%{transform:scale(.6);opacity:0}100%{transform:scale(1);opacity:1}}
  .v4trophy{font-size:54px;line-height:1;animation:v4bob 1.4s ease-in-out infinite;}
  @keyframes v4bob{0%,100%{transform:translateY(0) rotate(-6deg)}50%{transform:translateY(-6px) rotate(6deg)}}
  .v4h{font-size:28px;font-weight:800;color:var(--accent-text);margin-top:6px;}
  .v4m{font-size:19px;color:var(--ink);margin-top:4px;}
  .v4pills{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin-top:12px;}
  .v4p{font-size:16px;font-weight:700;border-radius:999px;padding:6px 12px;}
  .v4p.g{background:var(--success-soft);color:var(--success);} .v4p.o{background:var(--gold-soft);color:var(--retry-text);}
  .v4p.r{background:var(--danger-soft);color:var(--danger);} .v4p.s{background:var(--rule);color:var(--ink);}
  .v4next{margin-top:14px;} .v4go{font-size:18px !important;padding:13px 20px !important;}
  .v4rec td.v4g{color:var(--success);font-weight:700;} .v4rec td.v4o{color:var(--retry-text);font-weight:700;} .v4rec td.v4r{color:var(--danger);font-weight:700;}
  .v4rec tr.v4tot td{font-weight:800;border-top:2px solid var(--rule);}
  .v4rec th{font-size:12.5px;padding:6px 3px !important;white-space:nowrap;} .v4rec td{font-size:15px;padding:7px 3px !important;text-align:center;}
  .v4rec td:first-child,.v4rec th:first-child{text-align:left;white-space:normal;min-width:92px;max-width:150px;font-size:14.5px;}
  @media(max-width:460px){ .v4left{display:none;} }
  .v4leg{font-size:14.5px;color:var(--ink-soft);margin:2px 0 8px;line-height:1.5;}
  body.v4done .fab-q,body.v4done #qFab{display:none;}
  .v4sum{font-size:16px;margin-top:10px;}
  /* v4 larger reading sizes */
  body{font-size:18px;}
  .chapter-title{font-size:38px !important;line-height:1.15;}
  .chapter-sub{font-size:17px !important;}
  .tab-btn{font-size:16.5px !important;}
  .sec-sub{font-size:16.5px !important;}
  .qtext{font-size:21px !important;line-height:1.6 !important;}
  .qnum{width:38px !important;height:38px !important;font-size:17px !important;}
  .opt{font-size:19.5px !important;padding:13px 15px !important;}
  .step-line{font-size:19.5px !important;line-height:2.1 !important;}
  .blank-input{font-size:18px !important;min-height:40px;}
  .sol-line{font-size:18px !important;line-height:1.6;}
  .feedback{font-size:16.5px !important;}
  .note h2{font-size:29px !important;}
  .note h3{font-size:22px !important;}
  .note h4{font-size:20px !important;}
  .note p,.note li,.note td,.note th{font-size:18.5px !important;line-height:1.7 !important;}
  .ex .exh{font-size:19px !important;} .ex .exl{font-size:18px !important;}
  .keybox{font-size:18px !important;}
  .hub-card p{font-size:17.5px !important;} .hub-btn{font-size:16.5px !important;}
  .review-q,.review-ans{font-size:17.5px !important;}
  .rec-table td{font-size:16px;}
  .vkb-k{font-size:19px !important;}
  .fq{font-size:0.95em;}

  /* v5 plotters */
  .plotw{background:var(--card);border:1px solid var(--rule);border-radius:12px;padding:10px;margin:6px 0 4px;}
  .plotw svg{display:block;margin:0 auto;cursor:crosshair;}
  .plw-msg{font-size:15px;color:var(--ink-soft);margin:6px 2px;}
  .plw-tools{display:flex;gap:8px;flex-wrap:wrap;margin-top:6px;}
  .plw-tools button,.plw-row button{font:600 14px 'Source Sans 3',sans-serif;border:1px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:8px;padding:7px 10px;cursor:pointer;min-height:36px;}
  .plw-row{display:flex;align-items:center;gap:6px;flex-wrap:wrap;padding:6px;border-radius:8px;margin-top:6px;border:1px solid transparent;}
  .plw-row.sel{border-color:var(--gold);background:var(--gold-soft);}
  .plw-sw{width:14px;height:14px;border-radius:4px;display:inline-block;}
  .plw-eq{font:600 16px 'IBM Plex Mono',monospace;margin-right:4px;}
  .plw-sum{font-size:16px;margin-top:8px;} .plw-key{font-size:15px;margin-top:6px;color:var(--ink);}

  /* v6 accuracy meter */
  .accm{max-width:900px;margin:6px auto 0;padding:6px 16px;display:flex;align-items:center;gap:10px;}
  .accg{width:64px;height:38px;flex:0 0 auto;}
  .acct{display:flex;flex-direction:column;line-height:1.25;font-size:14.5px;color:var(--ink-soft);}
  .acct b{font-size:16px;color:var(--ink);} .accp{font:700 18px 'IBM Plex Mono',monospace;margin-left:4px;}
  .accp.g{color:var(--success);} .accp.o{color:var(--retry-text);} .accp.r{color:var(--danger);}
  /* v6 observations */
  .v6obs{text-align:left;background:var(--card);border:1px solid var(--rule);border-left:5px solid var(--accent-text);border-radius:14px;padding:14px 16px;margin:0 0 16px;}
  .v6h{font:700 21px 'Fraunces',Georgia,serif;color:var(--accent-text);margin-bottom:6px;}
  .v6lvl{font-size:17px;font-weight:700;padding:8px 10px;border-radius:10px;margin-bottom:8px;}
  .v6lvl.g{background:var(--success-soft);color:var(--success);} .v6lvl.o{background:var(--gold-soft);color:var(--retry-text);} .v6lvl.r{background:var(--danger-soft);color:var(--danger);}
  .v6sub{font-weight:800;font-size:15px;text-transform:uppercase;letter-spacing:.04em;color:var(--ink-soft);margin:10px 0 4px;}
  .v6ul{margin:0;padding-left:20px;} .v6ul li{font-size:17px;line-height:1.55;margin:3px 0;} .v6p{font-size:17px;margin:2px 0;}
  .v6q{font:700 14px 'IBM Plex Mono',monospace;border:1px solid var(--danger);color:var(--danger);background:var(--danger-soft);border-radius:8px;padding:3px 8px;cursor:pointer;margin:2px 2px;}
  .v6btns{display:flex;flex-direction:column;gap:6px;} .v6btns button{text-align:left;font:600 16px 'Source Sans 3',sans-serif;border:1px solid var(--rule);background:var(--paper-2);color:var(--ink);border-radius:10px;padding:9px 12px;cursor:pointer;}
  /* v6 whiteboard */
  .wb-fab{position:fixed;left:14px;bottom:calc(140px + env(safe-area-inset-bottom,0px));z-index:40;border:1px solid var(--rule);background:var(--card);color:var(--ink);border-radius:999px;padding:9px 14px;font:700 15px 'Source Sans 3',sans-serif;box-shadow:0 2px 8px rgba(0,0,0,.15);cursor:pointer;}
  @media(max-width:520px){ .wb-fab span{display:none;} .wb-fab{padding:9px 11px;} }
  .wbov{position:fixed;inset:0;z-index:9000;background:#f3f4f6;display:none;flex-direction:column;}
  .wbov.show{display:flex;} body.wb-open{overflow:hidden;}
  .wbbar{display:flex;flex-wrap:nowrap;overflow-x:auto;-webkit-overflow-scrolling:touch;align-items:center;gap:4px;padding:6px 8px;background:#fff;border-bottom:1px solid #e5e7eb;box-shadow:0 1px 4px rgba(0,0,0,.06);}
  .wbbar button{flex:0 0 auto;min-width:38px;height:38px;border:1px solid #e5e7eb;background:#fff;border-radius:9px;font:600 17px sans-serif;color:#111;cursor:pointer;}
  .wbbar button.on{border-color:#2563eb;background:#dbeafe;} .wbc{min-width:26px!important;width:26px;height:26px!important;border-radius:50%!important;border:2px solid #d1d5db!important;}
  .wbc.on{outline:3px solid #2563eb;outline-offset:1px;} .wbsep{flex:0 0 auto;width:1px;height:26px;background:#e5e7eb;margin:0 3px;}
  .wbsz{width:90px;flex:0 0 auto;} .wbpg{font:600 14px sans-serif;color:#374151;min-width:44px;text-align:center;} .wbx{padding:0 10px;font-size:15px!important;}
  .wbcv{flex:1;width:100%;min-width:0;min-height:0;touch-action:none;cursor:crosshair;display:block;background:#fff;}
  .wbbody{flex:1;display:flex;flex-direction:column;min-height:0;}
  .wbq{background:var(--paper);color:var(--ink);border-bottom:3px solid var(--gold);max-height:40vh;overflow:auto;padding:8px 12px 10px;flex:0 0 auto;}
  .wbqh{display:flex;align-items:center;justify-content:space-between;gap:8px;font-size:15px;color:var(--accent-text);margin-bottom:6px;position:sticky;top:-8px;background:var(--paper);padding:4px 0;z-index:1;}
  .wbqt{font:600 14px 'Source Sans 3',sans-serif;border:1px solid var(--rule);background:var(--card);color:var(--ink);border-radius:8px;padding:5px 10px;cursor:pointer;}
  .wbq.min{max-height:none;} .wbq.min .wbqc{display:none;}
  .wbqc .qcard{margin:0;box-shadow:none;} .wbqc .qtext{font-size:19px !important;} .wbqc input{pointer-events:none;}
  @media(min-width:860px){ .wbbody{flex-direction:row;} .wbq{width:40%;max-width:520px;max-height:none;border-bottom:0;border-right:3px solid var(--gold);} .wbq.min{width:auto;} }
  .wbin{position:fixed;z-index:9001;font:20px 'Source Sans 3',sans-serif;border:1px dashed #2563eb;background:rgba(255,255,255,.9);padding:2px 6px;min-width:140px;}

  .scatw{background:var(--card);border:1px solid var(--rule);border-radius:12px;padding:8px;margin:6px 0 4px;}
  .scatw svg{display:block;margin:0 auto;cursor:crosshair;}
  .scw-sum{font-size:15.5px;margin-top:6px;}

  .gp-hidden{position:absolute !important;width:2px !important;height:2px !important;padding:0 !important;border:0 !important;opacity:0 !important;overflow:hidden;}
  .gp-box{margin:8px 0 4px;padding:10px;border:1px solid var(--rule);border-radius:12px;background:var(--card);}
  .gp-help{font-size:15px;color:var(--ink-soft);margin-bottom:6px;line-height:1.4;}
  .gp-svg{display:block;margin:0 auto;width:100%;max-width:380px;user-select:none;-webkit-user-select:none;cursor:crosshair;}
  .gp-tools{display:flex;flex-wrap:wrap;gap:6px;align-items:center;margin-top:8px;}
  .gp-tools.gp-n{display:block;line-height:2.6;}
  .gp-b{font:600 15px 'Source Sans 3',sans-serif;border:1.5px solid var(--rule);background:var(--paper);color:var(--ink);border-radius:999px;padding:6px 12px;cursor:pointer;margin:0 3px 0 0;}
  .gp-b.on{border-color:var(--accent-text);background:var(--gold-soft);color:var(--accent-text);}
  .gp-lab{font-weight:700;margin-right:6px;}
  .gp-in{font:16px 'IBM Plex Mono',monospace;width:90px;border:1.5px solid var(--rule);border-radius:6px;padding:4px 6px;margin-right:6px;background:var(--card);color:var(--ink);}
  .gp-stat{font-size:15px;margin-top:6px;color:var(--accent-text);font-weight:600;}
  .ineq-grapher{border:2px solid var(--gold);border-radius:14px;padding:12px;margin:14px 0;background:var(--card);}
  .gr-head{font:700 19px 'Fraunces',serif;color:var(--accent-text);margin-bottom:6px;}
  .gr-row{display:flex;gap:8px;} .gr-in{flex:1;min-width:0;font:16px 'IBM Plex Mono',monospace;border:1.5px solid var(--rule);border-radius:8px;padding:8px;background:var(--paper);color:var(--ink);}
  .gr-hint{font-size:14.5px;color:var(--ink-soft);margin:6px 0;}
  .gr-cv{width:100%;max-width:420px;display:block;margin:6px auto;border:1px solid var(--rule);border-radius:8px;}
  .gr-msg{font-size:15px;color:var(--accent-text);font-weight:600;}

  header.brand{background:linear-gradient(180deg,rgba(20,20,20,.55),rgba(20,20,20,.78)),url('data:image/jpeg;base64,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') center/cover no-repeat, #2b2b2b !important;}
  .crest,button.crest-home{width:58px !important;height:54px !important;background:transparent !important;border-radius:12px !important;}
  .crest img{width:58px;height:53px;display:block;filter:drop-shadow(0 1px 2px rgba(0,0,0,.5));}
  button.crest-home .crest-h{right:-4px;bottom:-4px;}
  .brand-name{color:#F4EFDF !important;font-family:'Fraunces',Georgia,serif;font-size:13px !important;letter-spacing:.06em;}
  .series-name{color:#E8D9A8;}
  .chapter-eyebrow{color:#D9D4C7 !important;}
  .chapter-sub{color:#F1D58A !important;}

  .gnav{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:4px 0 14px;}
  .gnav a{display:inline-flex;align-items:center;gap:6px;padding:9px 14px;border-radius:999px;border:1.5px solid var(--gold);background:var(--gold-soft);color:var(--accent-text);font-weight:700;font-size:15.5px;text-decoration:none;}
  .gnav a.home{background:var(--navy);color:#fff;border-color:var(--navy);}

  :root{--tc:#6D28D9;--tc2:#A78BFA;--tcs:rgba(109,40,217,.10);}
  body{background:radial-gradient(circle at 12% 8%,rgba(236,72,153,.07),transparent 40%),radial-gradient(circle at 90% 30%,rgba(14,165,233,.08),transparent 42%),radial-gradient(circle at 30% 95%,rgba(16,185,129,.07),transparent 40%),var(--paper);}
  .tab-btn{border-radius:999px !important;border:2px solid var(--tcb,var(--rule)) !important;margin:4px 3px !important;transition:transform .15s,box-shadow .15s;}
  .tab-btn:hover{transform:translateY(-1px);}
  .tab-btn.active{background:var(--tcb,var(--navy)) !important;color:#fff !important;box-shadow:0 4px 12px -4px var(--tcb,#000);}
  .tab-btn.active .tab-count{background:rgba(255,255,255,.25) !important;color:#fff !important;}
  .tab-btn .tab-count{background:var(--tcbs,var(--gold-soft)) !important;}
  .qcard{border-top:6px solid var(--tc) !important;box-shadow:0 10px 28px -16px var(--tc),0 1px 0 var(--rule) !important;border-radius:20px !important;}
  .qnum,.q-num,.qno{background:linear-gradient(135deg,var(--tc),var(--tc2)) !important;color:#fff !important;}
  .btn-primary{background:linear-gradient(135deg,var(--tc),var(--tc2)) !important;border-color:var(--tc) !important;color:#fff !important;}
  .btn-primary:disabled{opacity:.45;}
  #spFill,.sp-fill{background:linear-gradient(90deg,var(--tc),var(--tc2)) !important;}
  #secSub{color:var(--tc) !important;font-weight:700;}
  .opt:hover,.option:hover,label.opt:hover{border-color:var(--tc) !important;background:var(--tcs) !important;}
  .opt.sel,.option.sel,.opt.selected,.option.selected,label.opt:has(input:checked){border-color:var(--tc) !important;background:var(--tcs) !important;box-shadow:0 0 0 2px var(--tc) inset;}
  .theory section.note{border-left:7px solid var(--nc,var(--tc));border-radius:18px;}
  .theory section.note h2{color:var(--nc,var(--accent-text));}
  .theory .hub-card{background:linear-gradient(135deg,rgba(124,58,237,.10),rgba(14,165,233,.10));border-radius:20px;}
  .lo-chip{display:inline-block;padding:3px 10px;border-radius:999px;color:#fff;font-weight:800;font-size:14px;margin-right:6px;}
  /* timer */
  .tm-bar{position:sticky;top:0;z-index:30;display:flex;align-items:center;gap:10px;background:var(--card);border:2px solid var(--tc);border-radius:14px;padding:8px 12px;margin:0 0 12px;box-shadow:0 6px 16px -10px var(--tc);}
  .tm-ic{font-size:22px}.tm-t{font:800 24px/1 'Fraunces',Georgia,serif;color:var(--tc);min-width:78px}
  .tm-track{flex:1;height:10px;border-radius:99px;background:var(--rule);overflow:hidden}.tm-fill{height:100%;background:linear-gradient(90deg,var(--tc),var(--tc2));transition:width 1s linear}
  .tm-bar.low{border-color:#DC2626;animation:tmPulse 1s infinite}.tm-bar.low .tm-t{color:#DC2626}.tm-bar.low .tm-fill{background:#DC2626}
  @keyframes tmPulse{50%{box-shadow:0 0 0 4px rgba(220,38,38,.25)}}
  @media (prefers-reduced-motion:reduce){.tm-bar.low{animation:none}}
  .tm-start{text-align:center;padding:26px 18px !important}
  .tm-start .big{font-size:54px}.tm-start h2{margin:6px 0;color:var(--tc)}
  .tm-facts{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:14px 0}
  .tm-facts span{background:var(--tcs);border:1.5px solid var(--tc);color:var(--ink);border-radius:999px;padding:6px 12px;font-weight:700;font-size:16px}
  .tm-note{font-size:15.5px;color:var(--ink-soft);margin:8px 0 14px}
  .tm-used{margin:6px auto 0;display:inline-block;background:var(--tcs);border-radius:999px;padding:6px 14px;font-weight:700}
  .tm-learn{background:var(--tcs);border:1.5px dashed var(--tc);border-radius:14px;padding:10px 14px;margin:0 0 12px;font-size:16px;display:flex;flex-wrap:wrap;gap:8px;align-items:center}
  /* widgets */
  .xw{background:var(--card);border:2px solid var(--nc,var(--tc));border-radius:18px;padding:14px;margin:12px 0;box-shadow:0 8px 20px -14px var(--nc,var(--tc));}
  .xw-h{font:800 18px 'Fraunces',Georgia,serif;color:var(--nc,var(--tc));margin-bottom:8px}
  .xw-row{display:flex;flex-wrap:wrap;gap:10px 16px;align-items:center;margin:6px 0}
  .xw label{font-weight:700;font-size:16px;display:flex;align-items:center;gap:8px}
  .xw input[type=range]{width:150px;accent-color:var(--nc,var(--tc))}
  .xw-big{font:800 30px/1.2 'Fraunces',Georgia,serif;margin:8px 0;word-break:break-word}
  .xw-out{font-size:18px;line-height:1.6;word-break:break-word}
  .xw-b{display:inline-flex;align-items:center;justify-content:center;min-width:44px;min-height:44px;padding:0 14px;border-radius:12px;border:2px solid var(--nc,var(--tc));background:var(--card);color:var(--ink);font-weight:800;font-size:17px;cursor:pointer}
  .xw-b:hover{background:var(--tcs)}
  .chip{display:inline-flex;align-items:center;justify-content:center;width:34px;height:34px;border-radius:10px;color:#fff;font-weight:800;margin:3px;font-size:16px;transition:all .3s}
  .chip.c1{background:#7C3AED}.chip.c2{background:#0EA5E9}.chip.c3{background:#10B981}.chip.c4{background:#F59E0B}.chip.x{opacity:.25;text-decoration:line-through;transform:scale(.85)}
  .grp{display:inline-flex;flex-wrap:wrap;border:2px dashed var(--rule);border-radius:12px;padding:2px;margin:3px}
  .tenrow{display:flex;flex-wrap:wrap;gap:4px;margin-top:8px}.tenrow span{min-width:26px;text-align:center;padding:4px 2px;border-radius:8px;background:var(--paper-2,var(--gold-soft));font-weight:700}
  .tenrow span.on{background:var(--nc,var(--tc));color:#fff}
  .sci-ok{display:inline-block;margin-top:6px;padding:5px 12px;border-radius:999px;font-weight:800}
  .sci-ok.y{background:#DCFCE7;color:#166534}.sci-ok.n{background:#FEF3C7;color:#92400E}
  .vid{margin:12px 0}
  .vid-btn{position:relative;display:block;width:100%;max-width:560px;margin:0 auto;aspect-ratio:16/9;border:0;border-radius:16px;overflow:hidden;cursor:pointer;background:#111 center/cover no-repeat;box-shadow:0 10px 24px -12px #000}
  .vid-btn::after{content:'▶';position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);width:68px;height:68px;border-radius:50%;background:rgba(220,38,38,.92);color:#fff;font-size:30px;line-height:68px;text-align:center;padding-left:5px;box-sizing:border-box}
  .vid-cap{max-width:560px;margin:6px auto 0;font-size:15px;color:var(--ink-soft);display:flex;flex-wrap:wrap;gap:4px 10px;justify-content:space-between}
  .vid-cap b{color:var(--ink)} .vid-cap a{color:var(--accent-text);font-weight:700}
  .vid iframe{display:block;width:100%;max-width:560px;margin:0 auto;aspect-ratio:16/9;border:0;border-radius:16px}
  .vid-tag{display:inline-block;background:#DC2626;color:#fff;border-radius:999px;padding:2px 10px;font-weight:800;font-size:13px;margin-bottom:6px}
  .flips{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px;margin:10px 0}
  .flipc{perspective:800px;cursor:pointer;min-height:110px}
  .flipc>div{border-radius:14px;padding:12px;min-height:110px;display:flex;align-items:center;justify-content:center;text-align:center;font-weight:700;font-size:17px;backface-visibility:hidden;transition:transform .5s;box-sizing:border-box}
  .flipc{position:relative}.flipc .ff{background:linear-gradient(135deg,var(--nc,var(--tc)),#0EA5E9);color:#fff}
  .flipc .fb{position:absolute;inset:0;background:var(--card);border:2px solid var(--nc,var(--tc));transform:rotateY(180deg)}
  .flipc.on .ff{transform:rotateY(180deg)}.flipc.on .fb{transform:rotateY(360deg)}
  .flip-hint{font-size:14px;color:var(--ink-soft)}
</style>
</head>
<body>
<header class="brand">
  <div class="brand-row">
    <div class="crest"><img src="data:image/png;base64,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" alt="Brain and Mind"></div>
    <div>
      <div class="brand-name">Brain &amp; Mind Academy</div>
      <div class="series-name">Sopaan <span style="font-weight:400;font-size:14px;color:#CFD7EA;">Practice Series</span></div>
    </div>
  </div>
  <div class="chapter-eyebrow">Honors Precalculus · Unit 2</div>
  <div class="chapter-title">Exponentials &amp; Logarithms</div>
  <div class="chapter-sub">Log properties · Solving equations · Graphs &amp; transformations · Growth, decay &amp; interest · Logistic models</div><div class="chapter-credit">Built from the Unit 2 test review, graphing worksheet, 12-8 applications worksheet and word-problem practice</div>
  <div class="chapter-progress">
    <div class="cp-track"><div class="cp-fill" id="cpFill"></div></div>
    <div class="cp-label" id="cpLabel">0% complete</div>
  </div>
  <div class="who-row"><button class="mode-pill" id="modePill" hidden>Choose a mode</button><span class="who" id="whoBar" hidden></span></div>
</header>

<nav class="tabbar"><div class="tabbar-inner" id="tabbar"></div></nav>
<div class="sec-sub" id="secSub"></div><div class="slide-progress"><div class="sp-track"><div class="sp-fill" id="spFill"></div></div><div class="sp-label" id="spLabel">Question 1 of 49</div></div>
<div class="wrap" id="wrap"></div>
<footer class="brandfoot">Brain &amp; Mind Academy · Sopaan Practice Series · Honors Precalculus<br>Source questions are from the class worksheets, used for practice. Notes, extra questions and all solutions are by Brain &amp; Mind Academy.</footer>

<div class="navbar"><div class="navbar-inner" id="navbarInner"></div></div>
<button class="fab" id="paletteFab"><span>Questions</span><span class="fab-badge" id="fabBadge">0/49</span></button>

<div class="overlay" id="overlay">
  <div class="palette" role="dialog" aria-label="Question palette">
    <div class="palette-head"><h2 id="paletteTitle">Question palette</h2><button class="palette-close" id="paletteClose">&times;</button></div>
    <div class="palette-legend">
      <span><i class="dot current"></i>Current</span><span><i class="dot correct"></i>Correct</span>
      <span><i class="dot revealed"></i>Revealed</span><span><i class="dot skipped"></i>Skipped</span>
      <span><i class="dot locked"></i>Locked</span>
    </div>
    <div class="chip-grid" id="paletteBody"></div>
  </div>
</div>
<div class="toast" id="toast"></div>

<script>
(function(){
"use strict";

/* ================= audio ================= */
var audioCtx=null;
function ensureAudio(){ if(!audioCtx){ try{ audioCtx=new (window.AudioContext||window.webkitAudioContext)(); }catch(e){} } return audioCtx; }
function playTone(freqs,dur,type){
  var ctx=ensureAudio(); if(!ctx) return;
  try{
    var t0=ctx.currentTime;
    freqs.forEach(function(f,i){
      var o=ctx.createOscillator(), g=ctx.createGain();
      o.type=type||'sine'; o.frequency.value=f;
      var start=t0+i*dur;
      g.gain.setValueAtTime(0.0001,start);
      g.gain.exponentialRampToValueAtTime(0.16,start+0.02);
      g.gain.exponentialRampToValueAtTime(0.0001,start+dur);
      o.connect(g); g.connect(ctx.destination);
      o.start(start); o.stop(start+dur+0.02);
    });
  }catch(e){}
}
function playSuccess(){ playTone([523.25,659.25,783.99],0.11,'sine'); }
function playWrong(){ playTone([220,185],0.14,'square'); }
function playReveal(){ playTone([300,220],0.16,'triangle'); }

/* ================= helpers ================= */
function norm(s){
  return String(s===undefined||s===null?'':s).trim().toLowerCase().replace(/\s+/g,'')
    .replace(/[×∗*·]/g,'x').replace(/÷/g,'/').replace(/–|—|−/g,'-')
    .replace(/[²]/g,'^2').replace(/[³]/g,'^3').replace(/[⁴]/g,'^4').replace(/[⁵]/g,'^5')
    .replace(/[⁶]/g,'^6').replace(/[⁷]/g,'^7').replace(/[⁸]/g,'^8').replace(/[⁹]/g,'^9')
    .replace(/\^/g,'');
}
function parseNum(s){
  if(s===undefined||s===null) return null;
  var t=String(s).trim().replace(/,/g,'').replace(/[−–—]/g,'-').replace(/\s+/g,''); if(t==='') return null;
  var neg=false; if(t[0]==='-'){neg=true;t=t.slice(1);}
  var m=t.match(/^(\d+)\/(\d+)$/);
  if(m){ var v=parseInt(m[1],10)/parseInt(m[2],10); return neg?-v:v; }
  if(/^\d+(\.\d+)?$/.test(t)){ var v2=parseFloat(t); return neg?-v2:v2; }
  return null;
}
/* ---- expression checker: compares answers like (P-2w)/2 and P/2-w at random values ---- */
function exprPrep(s){
  return String(s).toLowerCase().replace(/\s+/g,'').replace(/^[a-z]\(x\)=/i,'').replace(/^[a-z]=/i,'').replace(/[×∗·]/g,'*').replace(/÷/g,'/').replace(/[−–—]/g,'-')
    .replace(/²/g,'^2').replace(/³/g,'^3').replace(/⁴/g,'^4').replace(/⁵/g,'^5').replace(/⁶/g,'^6').replace(/⁷/g,'^7').replace(/⁸/g,'^8').replace(/⁹/g,'^9').replace(/π/g,'#').replace(/pi/gi,'#').replace(/½/g,'(1/2)');
}
function exprCompile(src){
  var s=exprPrep(src), i=0, toks=[], absDepth=0;
  while(i<s.length){
    var ch=s[i];
    if(/[0-9.]/.test(ch)){ var j=i; while(j<s.length && /[0-9.]/.test(s[j])) j++; toks.push({k:'n',v:parseFloat(s.slice(i,j))}); i=j; continue; }
    if(/[a-zA-Z#]/.test(ch)){ toks.push({k:'v',v:ch}); i++; continue; }
    if(ch==='|'){ var pv=toks[toks.length-1]; var opn=(absDepth===0)||!pv||('+-*/^(['.indexOf(pv.k)>=0); if(opn){ absDepth++; toks.push({k:'['}); } else { absDepth--; toks.push({k:']'}); } i++; continue; }
    if('+-*/^()'.indexOf(ch)>=0){ toks.push({k:ch}); i++; continue; }
    return null;
  }
  var out=[];
  for(var t=0;t<toks.length;t++){
    var a=toks[t], b=out[out.length-1];
    if(b && (b.k==='n'||b.k==='v'||b.k===')'||b.k===']') && (a.k==='n'||a.k==='v'||a.k==='('||a.k==='[')) out.push({k:'&'});
    out.push(a);
  }
  var p=0;
  function peek(){ return out[p]; }
  function parseE(){ var n=parseT(); while(peek() && (peek().k==='+'||peek().k==='-')){ var o=out[p++].k, r=parseT(); n=(function(l,r,o){return function(e){ return o==='+'?l(e)+r(e):l(e)-r(e); };})(n,r,o); } return n; }
  function parseI(){ var n=parseU(); while(peek() && peek().k==='&'){ p++; var r=parseP(); n=(function(l,r){return function(e){ return l(e)*r(e); };})(n,r); } return n; }
  function parseT(){ var n=parseI(); while(peek() && (peek().k==='*'||peek().k==='/')){ var o=out[p++].k, r=parseI(); n=(function(l,r,o){return function(e){ return o==='*'?l(e)*r(e):l(e)/r(e); };})(n,r,o); } return n; }
  function parseU(){ if(peek() && peek().k==='-'){ p++; var u=parseU(); return function(e){ return -u(e); }; } if(peek() && peek().k==='+'){ p++; return parseU(); } return parseP(); }
  function parseP(){ var b=parseA(); if(peek() && peek().k==='^'){ p++; var x=parseU(); return function(e){ return Math.pow(b(e),x(e)); }; } return b; }
  function parseA(){
    var t=out[p++]; if(!t) throw 0;
    if(t.k==='n') return function(){ return t.v; };
    if(t.k==='v') return t.v==='#' ? function(){ return Math.PI; } : function(e){ return e[t.v]; };
    if(t.k==='('){ var n=parseE(); if(!peek()||peek().k!==')') throw 0; p++; return n; }
    if(t.k==='['){ var m=parseE(); if(!peek()||peek().k!==']') throw 0; p++; return function(e){ return Math.abs(m(e)); }; }
    throw 0;
  }
  try{ var f=parseE(); if(p!==out.length) return null; return f; }catch(e){ return null; }
}
function exprEqual(input,answer){
  var f=exprCompile(input), g=exprCompile(answer); if(!f||!g) return false;
  var hits=0;
  for(var trial=0;trial<8;trial++){
    var env={}; 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('').forEach(function(c){ env[c]=1.3+Math.random()*4.1; });
    var x=f(env), y=g(env);
    if(!isFinite(x)||!isFinite(y)) continue;
    if(Math.abs(x-y)>1e-7*Math.max(1,Math.abs(x),Math.abs(y))) return false;
    hits++;
  }
  return hits>=3;
}
function wordsNorm(s){ return String(s||'').toLowerCase().replace(/\band\b/g,' ').replace(/[^a-z]/g,''); }
function listNorm(s){ return (String(s||'').replace(/[−–—]/g,'-').replace(/(\d) (?=\d{3}\b)/g,'$1').match(/-?\d+(\.\d+)?/g)||[]).join(','); }
function powNorm(s){ return String(s||'').toLowerCase().replace(/\s+/g,'').replace(/[×∗*·.]/g,'x').replace(/[⁰¹²³⁴⁵⁶⁷⁸⁹]+/g,function(m){ return '^'+m.split('').map(function(c){ return '⁰¹²³⁴⁵⁶⁷⁸⁹'.indexOf(c); }).join(''); }).replace(/\^1(?!\d)/g,''); }
function fr(s){ return String(s).replace(/\{(\d+) (\d+)\/(\d+)\}/g,'<span class="mx">$1<span class="fq"><span>$2</span><span>$3</span></span></span>').replace(/\{(\d+)\/(\d+)\}/g,'<span class="fq"><span>$1</span><span>$2</span></span>'); }
function gcdI(a,b){ a=Math.abs(a); b=Math.abs(b); while(b){ var t=a%b; a=b; b=t; } return a; }
function fracParse(s){ s=String(s===undefined||s===null?'':s).trim().replace(/[\u2044\u2215\u00f7]/g,'/').replace(/\s+/g,' ').replace(/\s*\/\s*/g,'/'); var m;
  if((m=s.match(/^(-?\d+)$/))) return {v:+m[1],form:'int',n:+m[1],d:1};
  if((m=s.match(/^(-?\d+)\/(\d+)$/))){ if(+m[2]===0) return null; return {v:m[1]/m[2],form:'frac',n:+m[1],d:+m[2]}; }
  if((m=s.match(/^(-?)(\d+)(?: |\+)(\d+)\/(\d+)$/))){ if(+m[4]===0) return null; var sg=m[1]?-1:1; return {v:sg*(+m[2]+m[3]/m[4]),form:'mixed',w:sg*m[2],n:+m[3],d:+m[4]}; }
  if((m=s.match(/^-?\d*\.\d+$/))) return {v:parseFloat(s),form:'dec'};
  return null; }
function fracOK(mode,input,answer){
  if(mode==='flist'){ var A=String(input).split(/[,;]/).map(function(x){return x.trim();}).filter(Boolean), K=String(answer).split(/[,;]/).map(function(x){return x.trim();});
    if(A.length!==K.length) return false; return A.every(function(x,i){ var a=fracParse(x), k=fracParse(K[i]); return a&&k&&Math.abs(a.v-k.v)<1e-9; }); }
  var a=fracParse(input), k=fracParse(answer); if(!a||!k) return false;
  var same=Math.abs(a.v-k.v)<1e-9; if(!same) return false;
  if(mode==='fv') return true;
  if(mode==='dec') return a.form==='dec'||a.form==='int';
  if(mode==='fe') return (a.form==='frac'&&k.form==='frac'&&a.n===k.n&&a.d===k.d)||(a.form==='int'&&k.form==='int');
  if(mode==='fi') return a.form==='frac'||(a.form==='int'&&k.form==='int');
  if(mode==='fl') return a.form==='int'||(a.form==='frac'&&gcdI(a.n,a.d)===1)||(a.form==='mixed'&&a.n<a.d&&gcdI(a.n,a.d)===1);
  if(mode==='fm') return a.form==='int'||(a.form==='mixed'&&a.n>0&&a.n<a.d&&gcdI(a.n,a.d)===1);
  return false; }
function answerMatches(input,answer,accept,expr){
  if(expr==='dec'||expr==='fv'||expr==='fe'||expr==='fl'||expr==='fm'||expr==='fi'||expr==='flist'){ if(input===undefined||input===null||String(input).trim()==='') return false; return fracOK(expr,input,answer); }
  if(input===undefined||input===null||String(input).trim()==='') return false;
  if(expr==='words'){ return [answer].concat(accept||[]).some(function(a){ if(/\d/.test(a)) return norm(a)===norm(input); var w=wordsNorm(a); return w!=='' && w===wordsNorm(input); }); }
  if(expr==='list'){ return [answer].concat(accept||[]).some(function(a){ return listNorm(a)===listNorm(input); }); }
  if(expr==='pow'){ return [answer].concat(accept||[]).some(function(a){ return powNorm(a)===powNorm(input); }); }
  if(expr==='time'){ var tn=function(x){ var t=String(x).toLowerCase().replace(/[\s.]/g,'').replace(/[:h]/g,''); if(/^\d{3}(am|pm)?$/.test(t)) t='0'+t; return t; }; return [answer].concat(accept||[]).some(function(a){ return tn(a)===tn(input); }); }
  if(expr==='glist'){ var gn=function(x){ return String(x).toUpperCase().split(/[\s,;]+/).filter(Boolean).sort().join(','); }; return [answer].concat(accept||[]).some(function(a){ return gn(a)===gn(input); }); }
  if(expr==='coord'){ var cn=function(x){ return String(x).replace(/[\u2212\u2013\u2014]/g,'-').replace(/[\s()\[\]]/g,''); }; return [answer].concat(accept||[]).some(function(a){ return cn(a)===cn(input); }); }
  if(expr==='dlist'){ var dn=function(x){ return (String(x).replace(/[−–—]/g,'-').match(/-?\d*\.?\d+/g)||[]).map(Number).join(','); }; return [answer].concat(accept||[]).some(function(a){ return dn(a)===dn(input); }); }
  if(expr==='set'){ var sn=function(x){ return (String(x).match(/-?\d+/g)||[]).map(Number).sort(function(a,b){return a-b;}).join(','); }; return [answer].concat(accept||[]).some(function(a){ return sn(a)===sn(input); }); }
  if(expr==='primes'){ var pn=function(x){ var t=powNorm(x).replace(/[^0-9x^]/g,''); var out=[]; t.split('x').forEach(function(tok){ if(!tok) return; var m=tok.split('^'); var b=+m[0], e=m[1]?+m[1]:1; for(var i=0;i<e;i++) out.push(b); }); return out.sort(function(a,b){return a-b;}).join(','); }; return [answer].concat(accept||[]).some(function(a){ return pn(a)===pn(input); }); }
  if(expr==='angle'){ var an=function(x){ return String(x).toUpperCase().replace(/[^A-Z]/g,''); }; var k=an(answer), v=an(input); return v===k || v===k.split('').reverse().join(''); }
  if(expr==='trans'){ var tv=function(x){ var s=String(x).toLowerCase().replace(/[−–—]/g,'-').replace(/\b(units?|squares?|and|then|steps?|to|the|a)\b/g,' ').replace(/[,;.]/g,' '); var re=/(\d+)\s*(right|left|up|down|r|l|u|d)\b/g, m, dx=0, dy=0, n=0; while((m=re.exec(s))){ var v=+m[1], d=m[2][0]; if(d==='r')dx+=v; else if(d==='l')dx-=v; else if(d==='u')dy+=v; else dy-=v; n++; } if(!n||s.replace(re,'').replace(/\s+/g,'')!=='') return null; return dx+','+dy; }; var ti=tv(input); return ti!==null && [answer].concat(accept||[]).some(function(a){ return tv(a)===ti; }); }
  if(expr==='rot'){ var rv=function(x){ var s=String(x).toLowerCase().replace(/quarter[\s-]*turn/g,'90').replace(/half[\s-]*turn/g,'180').replace(/three[\s-]*quarter[\s-]*turn/g,'270'); var m=s.match(/\b(90|180|270)\b/); if(!m) return null; var a=+m[1]; if(a===180) return '180'; var dir=/anti|counter|acw|ccw/.test(s)?-1:(/clockwise|\bcw\b/.test(s)?1:0); if(!dir) return null; return String(((a*dir)%360+360)%360); }; var ri=rv(input); return ri!==null && ri===rv(answer); }
  if(expr==='expanded'){ var f=function(x){ return String(x).replace(/\s+/g,'').replace(/,/g,''); }; return [answer].concat(accept||[]).some(function(a){ return f(a)===f(input); }); }
  if(expr===true && input!==undefined && input!==null && String(input).trim()!==''){
    if(exprEqual(input,answer)) return true;
    var alt=String(input).replace(/\/\s*(\d+(?:\.\d+)?)\s*([a-zA-Z(])/g,'/$1*$2'); if(alt!==String(input) && exprEqual(alt,answer)) return true;
    return (accept||[]).some(function(a){ return exprEqual(input,a); });
  }
  if(input===undefined||input===null||String(input).trim()==='') return false;
  var n1=parseNum(input), n2=parseNum(answer);
  if(n1!==null && n2!==null){ if(Math.abs(n1-n2)<1e-3) return true; return (accept||[]).some(function(a){ var n3=parseNum(a); return n3!==null && Math.abs(n1-n3)<1e-3; }); }
  var cands=[answer].concat(accept||[]); var ni=norm(input);
  for(var i=0;i<cands.length;i++){ if(norm(cands[i])===ni) return true; }
  return false;
}
function esc(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;'); }

/* ================= DATA ================= */
var AR_OPTIONS = ["Both A and R are true, and R is the correct explanation of A","Both A and R are true, but R is NOT the correct explanation of A","A is true but R is false","A is false but R is true"];
var THEORY = "<div class=\"hub\"><div class=\"hub-card\"><h3>📖 Notes</h3><p>Start with the introduction, then read one note per learning objective. Each note has the theory, a key box of formulas, worked examples (with graphs where they help), common mistakes, flash cards and a short concept video.</p><div class=\"hub-btns\"><button class=\"hub-btn\" data-jump=\"nintro\">Introduction</button><button class=\"hub-btn\" data-jump=\"n1\">2.1 · Evaluating logs &amp; properties</button><button class=\"hub-btn\" data-jump=\"n2\">2.2 · Solving exponential &amp; log equations</button><button class=\"hub-btn\" data-jump=\"n3\">2.3 · Graphs of exponential &amp; log functions</button><button class=\"hub-btn\" data-jump=\"n4\">2.4 · Growth, decay &amp; interest</button><button class=\"hub-btn\" data-jump=\"n5\">2.5 · Logistic models</button><button class=\"hub-btn\" data-jump=\"nsum\">Summary checklist</button></div></div><div class=\"hub-card\"><h3>🎯 Practice</h3><p>One tab per learning objective. Each tab has every question from the class worksheets (tagged with its source), then extra practice from easy to challenge. Long problems are broken into steps.</p><div class=\"hub-btns\"><button class=\"hub-btn\" data-go=\"s1\">2.1 · Evaluating logs &amp; properties</button><button class=\"hub-btn\" data-go=\"s2\">2.2 · Solving exponential &amp; log equations</button><button class=\"hub-btn\" data-go=\"s3\">2.3 · Graphs of exponential &amp; log functions</button><button class=\"hub-btn\" data-go=\"s4\">2.4 · Growth, decay &amp; interest</button><button class=\"hub-btn\" data-go=\"s5\">2.5 · Logistic models</button></div></div><div class=\"hub-card\"><h3>📝 Assessments</h3><p>Four timed tests (15 minutes, 8 new questions each). Take them in Quiz mode, then open your report.</p><div class=\"hub-btns\"><button class=\"hub-btn\" data-go=\"s6\">A · Knowing &amp; understanding</button><button class=\"hub-btn\" data-go=\"s7\">B · Solving equations</button><button class=\"hub-btn\" data-go=\"s8\">C · Graphs &amp; transformations</button><button class=\"hub-btn\" data-go=\"s9\">D · Applications</button><button class=\"hub-btn primary\" data-go=\"report\">📊 Report</button></div></div></div><section class=\"note\" id=\"nintro\"><h2>Unit 2 · Exponentials &amp; logarithms: introduction</h2><p>An <b>exponential function</b> multiplies by the same factor every time x goes up by 1: y = ab<sup>x</sup>. A <b>logarithm</b> undoes it: log<sub>b</sub> x asks <i>\"what power of b gives x?\"</i>. Because each undoes the other, logs are the tool for getting a variable out of an exponent. That is what lets us answer questions such as <i>\"when will $500 grow to $1000?\"</i> or <i>\"when will there be 72 gnomes in the attic?\"</i>.</p><p>This unit has five parts: <b>evaluating logs and the log laws</b>, <b>solving equations</b>, <b>graphs and transformations</b>, <b>growth, decay and interest</b>, and <b>logistic models</b>, which grow like an exponential at first and then level off at a limit.</p><h4>Topic map</h4><div class=\"tscroll\"><table class=\"ttab\"><tr><th>Learning objective</th><th>What you learn</th><th>Source worksheet questions</th></tr><tr><td><b>2.1</b> Evaluating logs &amp; properties</td><td>definition of log<sub>b</sub>, ln and log, change of base, product / quotient / power rules, condense and expand</td><td>Test Review Q1–8</td></tr><tr><td><b>2.2</b> Solving exponential &amp; log equations</td><td>one-to-one property, exponential form, condensing, taking logs of both sides, extraneous roots</td><td>Test Review Q11–17</td></tr><tr><td><b>2.3</b> Graphs of exponential &amp; log functions</td><td>parent graphs, transformations, domain, range, asymptotes, intercepts, end behaviour, boundedness</td><td>Test Review Q9, Q10, Q22–25 · Graphing Worksheet (all five functions)</td></tr><tr><td><b>2.4</b> Growth, decay &amp; interest</td><td>ab<sup>t</sup>, compound and continuous interest, y = ne<sup>kt</sup>, half-life, depreciation, inflation</td><td>12-8 Worksheet Q1–8 · Unit 2 Word Problems Q1</td></tr><tr><td><b>2.5</b> Logistic models</td><td>carrying capacity, initial value, evaluating and solving P(t) = c/(1 + ae<sup>−bt</sup>)</td><td>Unit 2 Word Problems Q2–3</td></tr></table></div><h4>Typing answers</h4><ul><li><b>Numbers:</b> <span class=\"mono\">-2</span>, <span class=\"mono\">1/2</span> or <span class=\"mono\">0.5</span>.</li><li><b>Exact answers</b> (marked <i>exact</i>): use e, ln( ), log( ) (base 10), sqrt( ) and ^, always with brackets: <span class=\"mono\">ln(200)</span>, <span class=\"mono\">1+e^2</span>, <span class=\"mono\">(1+sqrt(21))/2</span>, <span class=\"mono\">ln(40)/ln(5)</span>. Any equivalent form is accepted. For a log in another base, use change of base: log<sub>3</sub>x is <span class=\"mono\">ln(x)/ln(3)</span>.</li><li><b>Rounded answers:</b> give 3 decimal places, as the worksheets ask (for example <span class=\"mono\">11.725</span>). Keep full calculator values until the last step. Money: to the cent.</li><li><b>Intervals:</b> type <span class=\"mono\">(-2, inf)</span>, <span class=\"mono\">(-2,∞)</span> or <span class=\"mono\">x>-2</span>. For a range like (3, ∞) you may also type <span class=\"mono\">y>3</span>. For ℝ type <span class=\"mono\">all real numbers</span>.</li><li><b>End behaviour:</b> type <span class=\"mono\">inf</span> or <span class=\"mono\">∞</span>, <span class=\"mono\">-inf</span> or <span class=\"mono\">−∞</span>, or the number the function approaches.</li><li><b>Condense and expand</b> questions are multiple choice, or ask only for the numbers (coefficients and exponents).</li></ul></section><section class=\"note\" id=\"n1\" data-lo=\"2.1\"><h2><span class=\"lo-chip\" data-lo=\"2.1\">2.1</span>Evaluating logs &amp; properties</h2><p class=\"lt\"><b>Learning target:</b> I can evaluate logarithms exactly from the definition, use change of base, ln and log, and condense or expand expressions with the product, quotient and power rules.</p><p class=\"lt\"><b>Source questions:</b> Test Review Q1–8</p><h4>Learning objectives</h4><ul style=\"list-style:none;padding-left:2px\"><li>✔ Rewrite between log form and exponential form.</li><li>✔ Evaluate logs exactly, including roots, fractions, ln and log.</li><li>✔ Use change of base with a calculator.</li><li>✔ Condense and expand with the product, quotient and power rules.</li></ul><p>A <b>logarithm is an exponent</b>. For a base b &gt; 0, b ≠ 1, and x &gt; 0:</p><div class=\"keybox\"><b>Definition</b>&nbsp; log<sub>b</sub> x = y &nbsp;⇔&nbsp; b<sup>y</sup> = x<br><b>Common log</b> log x means log<sub>10</sub> x &nbsp;·&nbsp; <b>Natural log</b> ln x means log<sub>e</sub> x, with e ≈ 2.71828<br><b>Special values</b> log<sub>b</sub> 1 = 0 &nbsp;·&nbsp; log<sub>b</sub> b = 1 &nbsp;·&nbsp; log<sub>b</sub> b<sup>x</sup> = x &nbsp;·&nbsp; b<sup>log<sub>b</sub> x</sup> = x &nbsp;·&nbsp; ln e<sup>x</sup> = x &nbsp;·&nbsp; e<sup>ln x</sup> = x<br><b>Product</b> log<sub>b</sub>(MN) = log<sub>b</sub> M + log<sub>b</sub> N<br><b>Quotient</b> log<sub>b</sub>(M/N) = log<sub>b</sub> M − log<sub>b</sub> N<br><b>Power</b> log<sub>b</sub>(M<sup>p</sup>) = p·log<sub>b</sub> M<br><b>Change of base</b> log<sub>b</sub> x = ln x / ln b = log x / log b</div><h4>Evaluating without a calculator</h4><p>Write the input as a power of the base. Roots are fractional powers (ⁿ√x = x<sup>1/n</sup>) and reciprocals are negative powers (1/x = x<sup>−1</sup>). Then log<sub>b</sub> b<sup>p</sup> = p.</p><h4>Why the laws work</h4><p>Logs turn multiplication into addition because exponents add when powers are multiplied: if M = b<sup>m</sup> and N = b<sup>n</sup>, then MN = b<sup>m+n</sup>, so log<sub>b</sub>(MN) = m + n. The quotient and power rules come from b<sup>m</sup> / b<sup>n</sup> = b<sup>m−n</sup> and (b<sup>m</sup>)<sup>p</sup> = b<sup>mp</sup> in the same way.</p><p><b>Condensing</b> (many logs → one log): first move every coefficient up as a power, then combine: + goes to the numerator, − goes to the denominator. <b>Expanding</b> is the reverse.</p><div class=\"ex\"><div class=\"exh\">Worked example 1 · Evaluate exactly</div><div class=\"exl\">log<sub>2</sub>(1/16): 1/16 = 2<sup>−4</sup>, so log<sub>2</sub>(1/16) = <b>−4</b>.<br>log<sub>5</sub> ∛25: ∛25 = (5<sup>2</sup>)<sup>1/3</sup> = 5<sup>2/3</sup>, so the value is <b>2/3</b>.<br>3 ln e<sup>2</sup> + log 1000 = 3 · 2 + 3 = <b>9</b>.<br>log<sub>7</sub> 20 (calculator): ln 20 / ln 7 ≈ <b>1.540</b>.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 2 · Condense</div><div class=\"exl\">3 log<sub>2</sub> x + log<sub>2</sub> 5 − 2 log<sub>2</sub> y<br>Powers first: log<sub>2</sub> x<sup>3</sup> + log<sub>2</sub> 5 − log<sub>2</sub> y<sup>2</sup><br>Combine: <b>log<sub>2</sub>(5x<sup>3</sup> / y<sup>2</sup>)</b>.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 3 · Expand</div><div class=\"exl\">ln(4a<sup>2</sup>√b / c<sup>3</sup>) = ln 4 + ln a<sup>2</sup> + ln b<sup>1/2</sup> − ln c<sup>3</sup><br>= <b>ln 4 + 2 ln a + ½ ln b − 3 ln c</b>.<br>Check one term: the √b becomes ½ ln b because √b = b<sup>1/2</sup>.</div></div><div class=\"keybox\"><b>⚠️ Common mistakes</b><ul style=\"margin:4px 0 0;padding-left:20px\"><li>Writing log(M + N) = log M + log N. There is no rule for the log of a sum.</li><li>Writing log M / log N = log(M/N). The quotient rule is about the log of a quotient, not a quotient of logs.</li><li>Moving a coefficient the wrong way: 2 log<sub>4</sub> 3 is log<sub>4</sub> 9, not log<sub>4</sub> 6.</li><li>Forgetting the brackets when a subtraction covers several terms: − (log<sub>5</sub> 6 + 2 log<sub>5</sub> n) sends <b>both</b> 6 and n<sup>2</sup> to the denominator.</li><li>Thinking ln means log base 10. ln is base e; log with no base is base 10.</li></ul></div><h4>Flash cards</h4><div class=\"flip-hint\">Tap a card to flip it.</div><div class=\"flips\"><div class=\"flipc\"><div class=\"ff\"><span>log<sub>2</sub> 32 = 5</span></div><div class=\"fb\"><span>2<sup>5</sup> = 32</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>log<sub>3</sub>(1/9) = ?</span></div><div class=\"fb\"><span>−2, since 3<sup>−2</sup> = 1/9</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>ln e<sup>7</sup></span></div><div class=\"fb\"><span>7</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>log 0.001</span></div><div class=\"fb\"><span>−3</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>log<sub>b</sub>(MN)</span></div><div class=\"fb\"><span>log<sub>b</sub> M + log<sub>b</sub> N</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>log<sub>b</sub>(M/N)</span></div><div class=\"fb\"><span>log<sub>b</sub> M − log<sub>b</sub> N</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>log<sub>b</sub>(M<sup>p</sup>)</span></div><div class=\"fb\"><span>p · log<sub>b</sub> M</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>log<sub>b</sub> x (change of base)</span></div><div class=\"fb\"><span>ln x / ln b</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>log<sub>b</sub> 1</span></div><div class=\"fb\"><span>0</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>e<sup>ln 5</sup></span></div><div class=\"fb\"><span>5</span></div></div></div><h4>Concept video</h4><div class=\"vid\" data-id=\"LRbi_pMX1DM\" data-t=\"Logarithms Explained Rules &amp; Properties, Condense, Expand, Graphing &amp; Solving Equations Introduction\" data-c=\"The Organic Chemistry Tutor\"></div><div class=\"hub-btns\" style=\"margin-top:12px\"><button class=\"hub-btn primary\" data-go=\"s1\">Practise 2.1 →</button></div></section><section class=\"note\" id=\"n2\" data-lo=\"2.2\"><h2><span class=\"lo-chip\" data-lo=\"2.2\">2.2</span>Solving exponential &amp; log equations</h2><p class=\"lt\"><b>Learning target:</b> I can solve exponential and logarithmic equations by matching bases, rewriting in exponential form, condensing, or taking logs of both sides, and I reject extraneous roots.</p><p class=\"lt\"><b>Source questions:</b> Test Review Q11–17</p><h4>Learning objectives</h4><ul style=\"list-style:none;padding-left:2px\"><li>✔ Solve with the one-to-one property.</li><li>✔ Solve by rewriting a log equation in exponential form.</li><li>✔ Condense first, then solve, and reject extraneous roots.</li><li>✔ Solve exponential equations by taking logs of both sides, exactly and to 3 decimal places.</li></ul><p>Every exponential or log equation is solved by turning it into an equation you already know how to solve. Pick the method from the shape of the equation.</p><div class=\"keybox\"><b>Methods</b><br><b>1. Same base (one-to-one):</b> b<sup>u</sup> = b<sup>v</sup> ⇒ u = v &nbsp;·&nbsp; log<sub>b</sub> u = log<sub>b</sub> v ⇒ u = v<br><b>2. One log = a number:</b> rewrite in exponential form: log<sub>b</sub> u = c ⇒ u = b<sup>c</sup><br><b>3. Several logs:</b> condense to one log on each side, then use 1 or 2<br><b>4. Variable in an exponent, bases do not match:</b> isolate the power, then take ln of both sides: b<sup>x</sup> = k ⇒ x = ln k / ln b<br><b>5. Quadratic form:</b> e<sup>2x</sup> = (e<sup>x</sup>)<sup>2</sup>, 4<sup>x</sup> = (2<sup>x</sup>)<sup>2</sup>: substitute u = e<sup>x</sup> or u = 2<sup>x</sup><br><b>Always check:</b> every log argument must be <b>positive</b> (and a base must be positive and ≠ 1). Reject <b>extraneous roots</b>.</div><h4>Why roots can be extraneous</h4><p>Condensing log(x + 3) + log(x − 3) into log((x + 3)(x − 3)) allows values where both brackets are negative: the product is positive, but the original logs are undefined. So the algebra can produce a root that does not work in the original equation. Always substitute back into the <b>original</b> equation.</p><div class=\"ex\"><div class=\"exh\">Worked example 1 · Condense, then exponential form</div><div class=\"exl\">log<sub>3</sub>(x − 2) + log<sub>3</sub> x = 1<br>Condense: log<sub>3</sub>(x(x − 2)) = 1, so x(x − 2) = 3<sup>1</sup> = 3.<br>x<sup>2</sup> − 2x − 3 = 0 gives (x − 3)(x + 1) = 0, so x = 3 or x = −1.<br>Check: x = −1 makes log<sub>3</sub>(−3) undefined, so it is extraneous. <b>x = 3</b>.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 2 · Take logs of both sides</div><div class=\"exl\">5 · 2<sup>x</sup> = 60<br>Isolate the power: 2<sup>x</sup> = 12.<br>Take ln: x ln 2 = ln 12, so <b>x = ln 12 / ln 2</b> ≈ 3.585.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 3 · Unknown base</div><div class=\"exl\">log<sub>x</sub> 125 = 3<br>Exponential form: x<sup>3</sup> = 125, so <b>x = 5</b>. A base must be positive and not 1, and 5 is fine.</div></div><div class=\"keybox\"><b>⚠️ Common mistakes</b><ul style=\"margin:4px 0 0;padding-left:20px\"><li>Cancelling \"log\" from log<sub>b</sub> u + log<sub>b</sub> v = log<sub>b</sub> w to get u + v = w. Condense first: uv = w.</li><li>Keeping a root that makes a log argument zero or negative.</li><li>Taking logs before isolating the power: in 5 · 2<sup>x</sup> = 60 divide by 5 first.</li><li>Writing ln(2<sup>x</sup>) = ln 2<sup>x</sup> without bringing x down: ln(2<sup>x</sup>) = x ln 2.</li><li>Forgetting that e<sup>x</sup> &gt; 0: in a quadratic in e<sup>x</sup>, a negative value of e<sup>x</sup> gives no solution.</li></ul></div><h4>Flash cards</h4><div class=\"flip-hint\">Tap a card to flip it.</div><div class=\"flips\"><div class=\"flipc\"><div class=\"ff\"><span>log<sub>b</sub> u = c</span></div><div class=\"fb\"><span>u = b<sup>c</sup></span></div></div><div class=\"flipc\"><div class=\"ff\"><span>b<sup>u</sup> = b<sup>v</sup></span></div><div class=\"fb\"><span>u = v (one-to-one)</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>b<sup>x</sup> = k</span></div><div class=\"fb\"><span>x = ln k / ln b</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>ln u = ln v</span></div><div class=\"fb\"><span>u = v (with u, v &gt; 0)</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>e<sup>2x</sup> − 5e<sup>x</sup> + 6 = 0</span></div><div class=\"fb\"><span>u = e<sup>x</sup>: u = 2 or 3, x = ln 2 or ln 3</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Extraneous root?</span></div><div class=\"fb\"><span>a value that makes a log argument ≤ 0 in the original equation</span></div></div></div><h4>Concept video</h4><div class=\"vid\" data-id=\"fnhFneOz6n8\" data-t=\"Solving Logarithmic Equations\" data-c=\"The Organic Chemistry Tutor\"></div><div class=\"hub-btns\" style=\"margin-top:12px\"><button class=\"hub-btn primary\" data-go=\"s2\">Practise 2.2 →</button></div></section><section class=\"note\" id=\"n3\" data-lo=\"2.3\"><h2><span class=\"lo-chip\" data-lo=\"2.3\">2.3</span>Graphs of exponential &amp; log functions</h2><p class=\"lt\"><b>Learning target:</b> I can graph transformed exponential and log functions and state the domain, range, asymptote, intercepts, points, increasing/decreasing, boundedness, end behaviour and transformations.</p><p class=\"lt\"><b>Source questions:</b> Test Review Q9, Q10, Q22–25 · Graphing Worksheet</p><h4>Learning objectives</h4><ul style=\"list-style:none;padding-left:2px\"><li>✔ Graph exponential and log functions from their parents.</li><li>✔ Describe transformations (shifts, stretches, reflections).</li><li>✔ State domain, range, asymptotes, intercepts and two points.</li><li>✔ Describe increasing/decreasing, boundedness and end behaviour.</li></ul><p>The parent functions y = b<sup>x</sup> and y = log<sub>b</sub> x are <b>inverses</b>: each graph is the reflection of the other in the line y = x. So the domain of one is the range of the other, and a horizontal asymptote of b<sup>x</sup> becomes a vertical asymptote of log<sub>b</sub> x.</p><div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 230\" role=\"img\" aria-label=\"The graphs of y = 2 to the x and y = log base 2 of x are mirror images in the dashed line y = x\"><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"26.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"58.0\" y1=\"210.0\" x2=\"58.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"90.0\" y1=\"210.0\" x2=\"90.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"122.0\" y1=\"210.0\" x2=\"122.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"154.0\" y1=\"210.0\" x2=\"154.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"186.0\" y1=\"210.0\" x2=\"186.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"218.0\" y1=\"210.0\" x2=\"218.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"250.0\" y1=\"210.0\" x2=\"250.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"282.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"282.0\" y2=\"210.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"185.5\" x2=\"282.0\" y2=\"185.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"161.0\" x2=\"282.0\" y2=\"161.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"136.5\" x2=\"282.0\" y2=\"136.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"112.0\" x2=\"282.0\" y2=\"112.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"87.5\" x2=\"282.0\" y2=\"87.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"63.0\" x2=\"282.0\" y2=\"63.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"38.5\" x2=\"282.0\" y2=\"38.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"14.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"ln\" x1=\"26.0\" y1=\"136.5\" x2=\"282.0\" y2=\"136.5\"/><text class=\"lb\" x=\"278.0\" y=\"130.5\" text-anchor=\"end\">x</text><line class=\"ln\" x1=\"122.0\" y1=\"210.0\" x2=\"122.0\" y2=\"14.0\"/><text class=\"lb\" x=\"128.0\" y=\"24.0\" text-anchor=\"start\">y</text><text class=\"lb\" x=\"186.0\" y=\"150.5\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"250.0\" y=\"150.5\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"117.0\" y=\"91.5\" text-anchor=\"end\">2</text><text class=\"lb\" x=\"117.0\" y=\"42.5\" text-anchor=\"end\">4</text><line class=\"ln hid\" x1=\"26.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><polyline class=\"arm\" points=\"26.0,133.4 26.2,133.4 26.4,133.4 26.6,133.4 26.9,133.4 27.1,133.4 27.3,133.4 27.5,133.3 27.7,133.3 27.9,133.3 28.1,133.3 28.3,133.3 28.6,133.3 28.8,133.2 29.0,133.2 29.2,133.2 29.4,133.2 29.6,133.2 29.8,133.2 30.1,133.2 30.3,133.1 30.5,133.1 30.7,133.1 30.9,133.1 31.1,133.1 31.3,133.1 31.5,133.0 31.8,133.0 32.0,133.0 32.2,133.0 32.4,133.0 32.6,133.0 32.8,132.9 33.0,132.9 33.3,132.9 33.5,132.9 33.7,132.9 33.9,132.9 34.1,132.8 34.3,132.8 34.5,132.8 34.7,132.8 35.0,132.8 35.2,132.8 35.4,132.7 35.6,132.7 35.8,132.7 36.0,132.7 36.2,132.7 36.5,132.7 36.7,132.6 36.9,132.6 37.1,132.6 37.3,132.6 37.5,132.6 37.7,132.6 37.9,132.5 38.2,132.5 38.4,132.5 38.6,132.5 38.8,132.5 39.0,132.4 39.2,132.4 39.4,132.4 39.7,132.4 39.9,132.4 40.1,132.3 40.3,132.3 40.5,132.3 40.7,132.3 40.9,132.3 41.1,132.2 41.4,132.2 41.6,132.2 41.8,132.2 42.0,132.2 42.2,132.1 42.4,132.1 42.6,132.1 42.9,132.1 43.1,132.1 43.3,132.0 43.5,132.0 43.7,132.0 43.9,132.0 44.1,132.0 44.3,131.9 44.6,131.9 44.8,131.9 45.0,131.9 45.2,131.9 45.4,131.8 45.6,131.8 45.8,131.8 46.1,131.8 46.3,131.7 46.5,131.7 46.7,131.7 46.9,131.7 47.1,131.7 47.3,131.6 47.5,131.6 47.8,131.6 48.0,131.6 48.2,131.5 48.4,131.5 48.6,131.5 48.8,131.5 49.0,131.5 49.3,131.4 49.5,131.4 49.7,131.4 49.9,131.4 50.1,131.3 50.3,131.3 50.5,131.3 50.7,131.3 51.0,131.2 51.2,131.2 51.4,131.2 51.6,131.2 51.8,131.1 52.0,131.1 52.2,131.1 52.5,131.1 52.7,131.0 52.9,131.0 53.1,131.0 53.3,131.0 53.5,130.9 53.7,130.9 53.9,130.9 54.2,130.9 54.4,130.8 54.6,130.8 54.8,130.8 55.0,130.8 55.2,130.7 55.4,130.7 55.7,130.7 55.9,130.7 56.1,130.6 56.3,130.6 56.5,130.6 56.7,130.5 56.9,130.5 57.1,130.5 57.4,130.5 57.6,130.4 57.8,130.4 58.0,130.4 58.2,130.3 58.4,130.3 58.6,130.3 58.9,130.3 59.1,130.2 59.3,130.2 59.5,130.2 59.7,130.1 59.9,130.1 60.1,130.1 60.3,130.1 60.6,130.0 60.8,130.0 61.0,130.0 61.2,129.9 61.4,129.9 61.6,129.9 61.8,129.8 62.1,129.8 62.3,129.8 62.5,129.8 62.7,129.7 62.9,129.7 63.1,129.7 63.3,129.6 63.5,129.6 63.8,129.6 64.0,129.5 64.2,129.5 64.4,129.5 64.6,129.4 64.8,129.4 65.0,129.4 65.3,129.3 65.5,129.3 65.7,129.3 65.9,129.2 66.1,129.2 66.3,129.2 66.5,129.1 66.7,129.1 67.0,129.1 67.2,129.0 67.4,129.0 67.6,129.0 67.8,128.9 68.0,128.9 68.2,128.9 68.5,128.8 68.7,128.8 68.9,128.7 69.1,128.7 69.3,128.7 69.5,128.6 69.7,128.6 69.9,128.6 70.2,128.5 70.4,128.5 70.6,128.5 70.8,128.4 71.0,128.4 71.2,128.3 71.4,128.3 71.7,128.3 71.9,128.2 72.1,128.2 72.3,128.2 72.5,128.1 72.7,128.1 72.9,128.0 73.1,128.0 73.4,128.0 73.6,127.9 73.8,127.9 74.0,127.8 74.2,127.8 74.4,127.8 74.6,127.7 74.9,127.7 75.1,127.6 75.3,127.6 75.5,127.6 75.7,127.5 75.9,127.5 76.1,127.4 76.3,127.4 76.6,127.3 76.8,127.3 77.0,127.3 77.2,127.2 77.4,127.2 77.6,127.1 77.8,127.1 78.1,127.0 78.3,127.0 78.5,127.0 78.7,126.9 78.9,126.9 79.1,126.8 79.3,126.8 79.5,126.7 79.8,126.7 80.0,126.6 80.2,126.6 80.4,126.5 80.6,126.5 80.8,126.5 81.0,126.4 81.3,126.4 81.5,126.3 81.7,126.3 81.9,126.2 82.1,126.2 82.3,126.1 82.5,126.1 82.7,126.0 83.0,126.0 83.2,125.9 83.4,125.9 83.6,125.8 83.8,125.8 84.0,125.7 84.2,125.7 84.5,125.6 84.7,125.6 84.9,125.5 85.1,125.5 85.3,125.4 85.5,125.4 85.7,125.3 85.9,125.3 86.2,125.2 86.4,125.2 86.6,125.1 86.8,125.1 87.0,125.0 87.2,125.0 87.4,124.9 87.7,124.9 87.9,124.8 88.1,124.7 88.3,124.7 88.5,124.6 88.7,124.6 88.9,124.5 89.1,124.5 89.4,124.4 89.6,124.4 89.8,124.3 90.0,124.2 90.2,124.2 90.4,124.1 90.6,124.1 90.9,124.0 91.1,124.0 91.3,123.9 91.5,123.8 91.7,123.8 91.9,123.7 92.1,123.7 92.3,123.6 92.6,123.6 92.8,123.5 93.0,123.4 93.2,123.4 93.4,123.3 93.6,123.2 93.8,123.2 94.1,123.1 94.3,123.1 94.5,123.0 94.7,122.9 94.9,122.9 95.1,122.8 95.3,122.7 95.5,122.7 95.8,122.6 96.0,122.6 96.2,122.5 96.4,122.4 96.6,122.4 96.8,122.3 97.0,122.2 97.3,122.2 97.5,122.1 97.7,122.0 97.9,122.0 98.1,121.9 98.3,121.8 98.5,121.8 98.7,121.7 99.0,121.6 99.2,121.6 99.4,121.5 99.6,121.4 99.8,121.3 100.0,121.3 100.2,121.2 100.5,121.1 100.7,121.1 100.9,121.0 101.1,120.9 101.3,120.9 101.5,120.8 101.7,120.7 101.9,120.6 102.2,120.6 102.4,120.5 102.6,120.4 102.8,120.3 103.0,120.3 103.2,120.2 103.4,120.1 103.7,120.0 103.9,120.0 104.1,119.9 104.3,119.8 104.5,119.7 104.7,119.6 104.9,119.6 105.1,119.5 105.4,119.4 105.6,119.3 105.8,119.3 106.0,119.2 106.2,119.1 106.4,119.0 106.6,118.9 106.9,118.9 107.1,118.8 107.3,118.7 107.5,118.6 107.7,118.5 107.9,118.4 108.1,118.4 108.3,118.3 108.6,118.2 108.8,118.1 109.0,118.0 109.2,117.9 109.4,117.8 109.6,117.8 109.8,117.7 110.1,117.6 110.3,117.5 110.5,117.4 110.7,117.3 110.9,117.2 111.1,117.1 111.3,117.1 111.5,117.0 111.8,116.9 112.0,116.8 112.2,116.7 112.4,116.6 112.6,116.5 112.8,116.4 113.0,116.3 113.3,116.2 113.5,116.1 113.7,116.0 113.9,115.9 114.1,115.9 114.3,115.8 114.5,115.7 114.7,115.6 115.0,115.5 115.2,115.4 115.4,115.3 115.6,115.2 115.8,115.1 116.0,115.0 116.2,114.9 116.5,114.8 116.7,114.7 116.9,114.6 117.1,114.5 117.3,114.4 117.5,114.3 117.7,114.2 117.9,114.1 118.2,114.0 118.4,113.9 118.6,113.7 118.8,113.6 119.0,113.5 119.2,113.4 119.4,113.3 119.7,113.2 119.9,113.1 120.1,113.0 120.3,112.9 120.5,112.8 120.7,112.7 120.9,112.6 121.1,112.4 121.4,112.3 121.6,112.2 121.8,112.1 122.0,112.0 122.2,111.9 122.4,111.8 122.6,111.7 122.9,111.5 123.1,111.4 123.3,111.3 123.5,111.2 123.7,111.1 123.9,111.0 124.1,110.8 124.3,110.7 124.6,110.6 124.8,110.5 125.0,110.4 125.2,110.2 125.4,110.1 125.6,110.0 125.8,109.9 126.1,109.8 126.3,109.6 126.5,109.5 126.7,109.4 126.9,109.3 127.1,109.1 127.3,109.0 127.5,108.9 127.8,108.7 128.0,108.6 128.2,108.5 128.4,108.4 128.6,108.2 128.8,108.1 129.0,108.0 129.3,107.8 129.5,107.7 129.7,107.6 129.9,107.4 130.1,107.3 130.3,107.2 130.5,107.0 130.7,106.9 131.0,106.8 131.2,106.6 131.4,106.5 131.6,106.3 131.8,106.2 132.0,106.1 132.2,105.9 132.5,105.8 132.7,105.6 132.9,105.5 133.1,105.3 133.3,105.2 133.5,105.1 133.7,104.9 133.9,104.8 134.2,104.6 134.4,104.5 134.6,104.3 134.8,104.2 135.0,104.0 135.2,103.9 135.4,103.7 135.7,103.6 135.9,103.4 136.1,103.3 136.3,103.1 136.5,103.0 136.7,102.8 136.9,102.6 137.1,102.5 137.4,102.3 137.6,102.2 137.8,102.0 138.0,101.9 138.2,101.7 138.4,101.5 138.6,101.4 138.9,101.2 139.1,101.0 139.3,100.9 139.5,100.7 139.7,100.5 139.9,100.4 140.1,100.2 140.3,100.0 140.6,99.9 140.8,99.7 141.0,99.5 141.2,99.4 141.4,99.2 141.6,99.0 141.8,98.8 142.1,98.7 142.3,98.5 142.5,98.3 142.7,98.1 142.9,98.0 143.1,97.8 143.3,97.6 143.5,97.4 143.8,97.2 144.0,97.1 144.2,96.9 144.4,96.7 144.6,96.5 144.8,96.3 145.0,96.1 145.3,96.0 145.5,95.8 145.7,95.6 145.9,95.4 146.1,95.2 146.3,95.0 146.5,94.8 146.7,94.6 147.0,94.4 147.2,94.2 147.4,94.0 147.6,93.8 147.8,93.6 148.0,93.4 148.2,93.2 148.5,93.0 148.7,92.8 148.9,92.6 149.1,92.4 149.3,92.2 149.5,92.0 149.7,91.8 149.9,91.6 150.2,91.4 150.4,91.2 150.6,91.0 150.8,90.8 151.0,90.6 151.2,90.4 151.4,90.1 151.7,89.9 151.9,89.7 152.1,89.5 152.3,89.3 152.5,89.1 152.7,88.8 152.9,88.6 153.1,88.4 153.4,88.2 153.6,88.0 153.8,87.7 154.0,87.5 154.2,87.3 154.4,87.0 154.6,86.8 154.9,86.6 155.1,86.4 155.3,86.1 155.5,85.9 155.7,85.7 155.9,85.4 156.1,85.2 156.3,84.9 156.6,84.7 156.8,84.5 157.0,84.2 157.2,84.0 157.4,83.7 157.6,83.5 157.8,83.2 158.1,83.0 158.3,82.8 158.5,82.5 158.7,82.3 158.9,82.0 159.1,81.8 159.3,81.5 159.5,81.2 159.8,81.0 160.0,80.7 160.2,80.5 160.4,80.2 160.6,80.0 160.8,79.7 161.0,79.4 161.3,79.2 161.5,78.9 161.7,78.6 161.9,78.4 162.1,78.1 162.3,77.8 162.5,77.6 162.7,77.3 163.0,77.0 163.2,76.7 163.4,76.5 163.6,76.2 163.8,75.9 164.0,75.6 164.2,75.3 164.5,75.0 164.7,74.8 164.9,74.5 165.1,74.2 165.3,73.9 165.5,73.6 165.7,73.3 165.9,73.0 166.2,72.7 166.4,72.4 166.6,72.1 166.8,71.8 167.0,71.5 167.2,71.2 167.4,70.9 167.7,70.6 167.9,70.3 168.1,70.0 168.3,69.7 168.5,69.4 168.7,69.1 168.9,68.8 169.1,68.5 169.4,68.2 169.6,67.8 169.8,67.5 170.0,67.2 170.2,66.9 170.4,66.6 170.6,66.2 170.9,65.9 171.1,65.6 171.3,65.3 171.5,64.9 171.7,64.6 171.9,64.3 172.1,63.9 172.3,63.6 172.6,63.3 172.8,62.9 173.0,62.6 173.2,62.2 173.4,61.9 173.6,61.5 173.8,61.2 174.1,60.8 174.3,60.5 174.5,60.1 174.7,59.8 174.9,59.4 175.1,59.1 175.3,58.7 175.5,58.4 175.8,58.0 176.0,57.6 176.2,57.3 176.4,56.9 176.6,56.5 176.8,56.2 177.0,55.8 177.3,55.4 177.5,55.0 177.7,54.7 177.9,54.3 178.1,53.9 178.3,53.5 178.5,53.1 178.7,52.7 179.0,52.4 179.2,52.0 179.4,51.6 179.6,51.2 179.8,50.8 180.0,50.4 180.2,50.0 180.5,49.6 180.7,49.2 180.9,48.8 181.1,48.4 181.3,48.0 181.5,47.6 181.7,47.2 181.9,46.7 182.2,46.3 182.4,45.9 182.6,45.5 182.8,45.1 183.0,44.6 183.2,44.2 183.4,43.8 183.7,43.4 183.9,42.9 184.1,42.5 184.3,42.1 184.5,41.6 184.7,41.2 184.9,40.7 185.1,40.3 185.4,39.8 185.6,39.4 185.8,39.0 186.0,38.5 186.2,38.0 186.4,37.6 186.6,37.1 186.9,36.7 187.1,36.2 187.3,35.7 187.5,35.3 187.7,34.8 187.9,34.3 188.1,33.9 188.3,33.4 188.6,32.9 188.8,32.4 189.0,32.0 189.2,31.5 189.4,31.0 189.6,30.5 189.8,30.0 190.1,29.5 190.3,29.0 190.5,28.5 190.7,28.0 190.9,27.5 191.1,27.0 191.3,26.5 191.5,26.0 191.8,25.5 192.0,25.0 192.2,24.4 192.4,23.9 192.6,23.4 192.8,22.9 193.0,22.4 193.3,21.8 193.5,21.3 193.7,20.8 193.9,20.2 194.1,19.7 194.3,19.1 194.5,18.6 194.7,18.1 195.0,17.5 195.2,17.0 195.4,16.4 195.6,15.8 195.8,15.3 196.0,14.7 196.2,14.2 196.5,14.0 196.7,14.0 196.9,14.0 197.1,14.0 197.3,14.0 197.5,14.0 197.7,14.0 197.9,14.0 198.2,14.0 198.4,14.0 198.6,14.0 198.8,14.0 199.0,14.0 199.2,14.0 199.4,14.0 199.7,14.0 199.9,14.0 200.1,14.0 200.3,14.0 200.5,14.0\"/><text class=\"al\" x=\"70.8\" y=\"120.4\" text-anchor=\"middle\">y = 2ˣ</text><polyline class=\"arm\" points=\"125.0,210.0 125.2,210.0 125.4,210.0 125.6,210.0 125.8,210.0 126.1,209.5 126.3,207.7 126.5,206.0 126.7,204.3 126.9,202.8 127.1,201.3 127.3,199.8 127.5,198.4 127.8,197.1 128.0,195.8 128.2,194.6 128.4,193.4 128.6,192.2 128.8,191.1 129.0,190.0 129.3,189.0 129.5,187.9 129.7,186.9 129.9,186.0 130.1,185.0 130.3,184.1 130.5,183.2 130.7,182.3 131.0,181.5 131.2,180.7 131.4,179.8 131.6,179.1 131.8,178.3 132.0,177.5 132.2,176.8 132.5,176.0 132.7,175.3 132.9,174.6 133.1,173.9 133.3,173.3 133.5,172.6 133.7,172.0 133.9,171.3 134.2,170.7 134.4,170.1 134.6,169.5 134.8,168.9 135.0,168.3 135.2,167.7 135.4,167.2 135.7,166.6 135.9,166.1 136.1,165.5 136.3,165.0 136.5,164.5 136.7,163.9 136.9,163.4 137.1,162.9 137.4,162.4 137.6,162.0 137.8,161.5 138.0,161.0 138.2,160.5 138.4,160.1 138.6,159.6 138.9,159.2 139.1,158.7 139.3,158.3 139.5,157.8 139.7,157.4 139.9,157.0 140.1,156.6 140.3,156.2 140.6,155.8 140.8,155.3 141.0,155.0 141.2,154.6 141.4,154.2 141.6,153.8 141.8,153.4 142.1,153.0 142.3,152.6 142.5,152.3 142.7,151.9 142.9,151.5 143.1,151.2 143.3,150.8 143.5,150.5 143.8,150.1 144.0,149.8 144.2,149.4 144.4,149.1 144.6,148.8 144.8,148.4 145.0,148.1 145.3,147.8 145.5,147.5 145.7,147.1 145.9,146.8 146.1,146.5 146.3,146.2 146.5,145.9 146.7,145.6 147.0,145.3 147.2,145.0 147.4,144.7 147.6,144.4 147.8,144.1 148.0,143.8 148.2,143.5 148.5,143.2 148.7,142.9 148.9,142.7 149.1,142.4 149.3,142.1 149.5,141.8 149.7,141.6 149.9,141.3 150.2,141.0 150.4,140.8 150.6,140.5 150.8,140.2 151.0,140.0 151.2,139.7 151.4,139.4 151.7,139.2 151.9,138.9 152.1,138.7 152.3,138.4 152.5,138.2 152.7,137.9 152.9,137.7 153.1,137.5 153.4,137.2 153.6,137.0 153.8,136.7 154.0,136.5 154.2,136.3 154.4,136.0 154.6,135.8 154.9,135.6 155.1,135.3 155.3,135.1 155.5,134.9 155.7,134.7 155.9,134.4 156.1,134.2 156.3,134.0 156.6,133.8 156.8,133.6 157.0,133.3 157.2,133.1 157.4,132.9 157.6,132.7 157.8,132.5 158.1,132.3 158.3,132.1 158.5,131.9 158.7,131.7 158.9,131.5 159.1,131.3 159.3,131.1 159.5,130.8 159.8,130.6 160.0,130.5 160.2,130.3 160.4,130.1 160.6,129.9 160.8,129.7 161.0,129.5 161.3,129.3 161.5,129.1 161.7,128.9 161.9,128.7 162.1,128.5 162.3,128.3 162.5,128.1 162.7,128.0 163.0,127.8 163.2,127.6 163.4,127.4 163.6,127.2 163.8,127.0 164.0,126.9 164.2,126.7 164.5,126.5 164.7,126.3 164.9,126.2 165.1,126.0 165.3,125.8 165.5,125.6 165.7,125.5 165.9,125.3 166.2,125.1 166.4,124.9 166.6,124.8 166.8,124.6 167.0,124.4 167.2,124.3 167.4,124.1 167.7,123.9 167.9,123.8 168.1,123.6 168.3,123.4 168.5,123.3 168.7,123.1 168.9,123.0 169.1,122.8 169.4,122.6 169.6,122.5 169.8,122.3 170.0,122.2 170.2,122.0 170.4,121.9 170.6,121.7 170.9,121.5 171.1,121.4 171.3,121.2 171.5,121.1 171.7,120.9 171.9,120.8 172.1,120.6 172.3,120.5 172.6,120.3 172.8,120.2 173.0,120.0 173.2,119.9 173.4,119.7 173.6,119.6 173.8,119.4 174.1,119.3 174.3,119.2 174.5,119.0 174.7,118.9 174.9,118.7 175.1,118.6 175.3,118.4 175.5,118.3 175.8,118.2 176.0,118.0 176.2,117.9 176.4,117.7 176.6,117.6 176.8,117.5 177.0,117.3 177.3,117.2 177.5,117.1 177.7,116.9 177.9,116.8 178.1,116.7 178.3,116.5 178.5,116.4 178.7,116.3 179.0,116.1 179.2,116.0 179.4,115.9 179.6,115.7 179.8,115.6 180.0,115.5 180.2,115.3 180.5,115.2 180.7,115.1 180.9,114.9 181.1,114.8 181.3,114.7 181.5,114.6 181.7,114.4 181.9,114.3 182.2,114.2 182.4,114.1 182.6,113.9 182.8,113.8 183.0,113.7 183.2,113.6 183.4,113.4 183.7,113.3 183.9,113.2 184.1,113.1 184.3,113.0 184.5,112.8 184.7,112.7 184.9,112.6 185.1,112.5 185.4,112.4 185.6,112.2 185.8,112.1 186.0,112.0 186.2,111.9 186.4,111.8 186.6,111.6 186.9,111.5 187.1,111.4 187.3,111.3 187.5,111.2 187.7,111.1 187.9,111.0 188.1,110.8 188.3,110.7 188.6,110.6 188.8,110.5 189.0,110.4 189.2,110.3 189.4,110.2 189.6,110.1 189.8,109.9 190.1,109.8 190.3,109.7 190.5,109.6 190.7,109.5 190.9,109.4 191.1,109.3 191.3,109.2 191.5,109.1 191.8,109.0 192.0,108.8 192.2,108.7 192.4,108.6 192.6,108.5 192.8,108.4 193.0,108.3 193.3,108.2 193.5,108.1 193.7,108.0 193.9,107.9 194.1,107.8 194.3,107.7 194.5,107.6 194.7,107.5 195.0,107.4 195.2,107.3 195.4,107.2 195.6,107.1 195.8,107.0 196.0,106.9 196.2,106.8 196.5,106.7 196.7,106.6 196.9,106.5 197.1,106.3 197.3,106.2 197.5,106.1 197.7,106.1 197.9,106.0 198.2,105.9 198.4,105.8 198.6,105.7 198.8,105.6 199.0,105.5 199.2,105.4 199.4,105.3 199.7,105.2 199.9,105.1 200.1,105.0 200.3,104.9 200.5,104.8 200.7,104.7 200.9,104.6 201.1,104.5 201.4,104.4 201.6,104.3 201.8,104.2 202.0,104.1 202.2,104.0 202.4,103.9 202.6,103.8 202.9,103.7 203.1,103.6 203.3,103.6 203.5,103.5 203.7,103.4 203.9,103.3 204.1,103.2 204.3,103.1 204.6,103.0 204.8,102.9 205.0,102.8 205.2,102.7 205.4,102.6 205.6,102.5 205.8,102.5 206.1,102.4 206.3,102.3 206.5,102.2 206.7,102.1 206.9,102.0 207.1,101.9 207.3,101.8 207.5,101.7 207.8,101.7 208.0,101.6 208.2,101.5 208.4,101.4 208.6,101.3 208.8,101.2 209.0,101.1 209.3,101.0 209.5,101.0 209.7,100.9 209.9,100.8 210.1,100.7 210.3,100.6 210.5,100.5 210.7,100.4 211.0,100.4 211.2,100.3 211.4,100.2 211.6,100.1 211.8,100.0 212.0,99.9 212.2,99.9 212.5,99.8 212.7,99.7 212.9,99.6 213.1,99.5 213.3,99.4 213.5,99.4 213.7,99.3 213.9,99.2 214.2,99.1 214.4,99.0 214.6,98.9 214.8,98.9 215.0,98.8 215.2,98.7 215.4,98.6 215.7,98.5 215.9,98.5 216.1,98.4 216.3,98.3 216.5,98.2 216.7,98.1 216.9,98.1 217.1,98.0 217.4,97.9 217.6,97.8 217.8,97.7 218.0,97.7 218.2,97.6 218.4,97.5 218.6,97.4 218.9,97.4 219.1,97.3 219.3,97.2 219.5,97.1 219.7,97.0 219.9,97.0 220.1,96.9 220.3,96.8 220.6,96.7 220.8,96.7 221.0,96.6 221.2,96.5 221.4,96.4 221.6,96.4 221.8,96.3 222.1,96.2 222.3,96.1 222.5,96.1 222.7,96.0 222.9,95.9 223.1,95.8 223.3,95.8 223.5,95.7 223.8,95.6 224.0,95.5 224.2,95.5 224.4,95.4 224.6,95.3 224.8,95.2 225.0,95.2 225.3,95.1 225.5,95.0 225.7,94.9 225.9,94.9 226.1,94.8 226.3,94.7 226.5,94.7 226.7,94.6 227.0,94.5 227.2,94.4 227.4,94.4 227.6,94.3 227.8,94.2 228.0,94.2 228.2,94.1 228.5,94.0 228.7,93.9 228.9,93.9 229.1,93.8 229.3,93.7 229.5,93.7 229.7,93.6 229.9,93.5 230.2,93.5 230.4,93.4 230.6,93.3 230.8,93.2 231.0,93.2 231.2,93.1 231.4,93.0 231.7,93.0 231.9,92.9 232.1,92.8 232.3,92.8 232.5,92.7 232.7,92.6 232.9,92.6 233.1,92.5 233.4,92.4 233.6,92.4 233.8,92.3 234.0,92.2 234.2,92.2 234.4,92.1 234.6,92.0 234.9,92.0 235.1,91.9 235.3,91.8 235.5,91.8 235.7,91.7 235.9,91.6 236.1,91.6 236.3,91.5 236.6,91.4 236.8,91.4 237.0,91.3 237.2,91.2 237.4,91.2 237.6,91.1 237.8,91.0 238.1,91.0 238.3,90.9 238.5,90.8 238.7,90.8 238.9,90.7 239.1,90.6 239.3,90.6 239.5,90.5 239.8,90.4 240.0,90.4 240.2,90.3 240.4,90.3 240.6,90.2 240.8,90.1 241.0,90.1 241.3,90.0 241.5,89.9 241.7,89.9 241.9,89.8 242.1,89.7 242.3,89.7 242.5,89.6 242.7,89.6 243.0,89.5 243.2,89.4 243.4,89.4 243.6,89.3 243.8,89.3 244.0,89.2 244.2,89.1 244.5,89.1 244.7,89.0 244.9,88.9 245.1,88.9 245.3,88.8 245.5,88.8 245.7,88.7 245.9,88.6 246.2,88.6 246.4,88.5 246.6,88.5 246.8,88.4 247.0,88.3 247.2,88.3 247.4,88.2 247.7,88.2 247.9,88.1 248.1,88.0 248.3,88.0 248.5,87.9 248.7,87.9 248.9,87.8 249.1,87.7 249.4,87.7 249.6,87.6 249.8,87.6 250.0,87.5 250.2,87.4 250.4,87.4 250.6,87.3 250.9,87.3 251.1,87.2 251.3,87.1 251.5,87.1 251.7,87.0 251.9,87.0 252.1,86.9 252.3,86.9 252.6,86.8 252.8,86.7 253.0,86.7 253.2,86.6 253.4,86.6 253.6,86.5 253.8,86.5 254.1,86.4 254.3,86.3 254.5,86.3 254.7,86.2 254.9,86.2 255.1,86.1 255.3,86.1 255.5,86.0 255.8,85.9 256.0,85.9 256.2,85.8 256.4,85.8 256.6,85.7 256.8,85.7 257.0,85.6 257.3,85.6 257.5,85.5 257.7,85.4 257.9,85.4 258.1,85.3 258.3,85.3 258.5,85.2 258.7,85.2 259.0,85.1 259.2,85.1 259.4,85.0 259.6,84.9 259.8,84.9 260.0,84.8 260.2,84.8 260.5,84.7 260.7,84.7 260.9,84.6 261.1,84.6 261.3,84.5 261.5,84.5 261.7,84.4 261.9,84.3 262.2,84.3 262.4,84.2 262.6,84.2 262.8,84.1 263.0,84.1 263.2,84.0 263.4,84.0 263.7,83.9 263.9,83.9 264.1,83.8 264.3,83.8 264.5,83.7 264.7,83.7 264.9,83.6 265.1,83.5 265.4,83.5 265.6,83.4 265.8,83.4 266.0,83.3 266.2,83.3 266.4,83.2 266.6,83.2 266.9,83.1 267.1,83.1 267.3,83.0 267.5,83.0 267.7,82.9 267.9,82.9 268.1,82.8 268.3,82.8 268.6,82.7 268.8,82.7 269.0,82.6 269.2,82.6 269.4,82.5 269.6,82.5 269.8,82.4 270.1,82.4 270.3,82.3 270.5,82.3 270.7,82.2 270.9,82.2 271.1,82.1 271.3,82.1 271.5,82.0 271.8,82.0 272.0,81.9 272.2,81.8 272.4,81.8 272.6,81.7 272.8,81.7 273.0,81.6 273.3,81.6 273.5,81.6 273.7,81.5 273.9,81.5 274.1,81.4 274.3,81.4 274.5,81.3 274.7,81.3 275.0,81.2 275.2,81.2 275.4,81.1 275.6,81.1 275.8,81.0 276.0,81.0 276.2,80.9 276.5,80.9 276.7,80.8 276.9,80.8 277.1,80.7 277.3,80.7 277.5,80.6 277.7,80.6 277.9,80.5 278.2,80.5 278.4,80.4 278.6,80.4 278.8,80.3 279.0,80.3 279.2,80.2 279.4,80.2 279.7,80.1 279.9,80.1 280.1,80.0 280.3,80.0 280.5,79.9 280.7,79.9 280.9,79.8 281.1,79.8 281.4,79.8 281.6,79.7 281.8,79.7 282.0,79.6\"/><text class=\"al\" x=\"259.6\" y=\"100.9\" text-anchor=\"middle\">y = log₂x</text><circle class=\"pt\" cx=\"122.0\" cy=\"112.0\" r=\"3.2\"/><text class=\"lb\" x=\"115.0\" y=\"105.0\" text-anchor=\"end\">(0, 1)</text><circle class=\"pt\" cx=\"154.0\" cy=\"136.5\" r=\"3.2\"/><text class=\"lb\" x=\"161.0\" y=\"129.5\" text-anchor=\"start\">(1, 0)</text><circle class=\"pt\" cx=\"154.0\" cy=\"87.5\" r=\"3.2\"/><circle class=\"pt\" cx=\"186.0\" cy=\"112.0\" r=\"3.2\"/></svg></div><div class=\"tscroll\"><table class=\"ttab\"><tr><th>Property</th><th>y = b<sup>x</sup> (b &gt; 1)</th><th>y = log<sub>b</sub> x (b &gt; 1)</th></tr><tr><td>Domain</td><td>all real numbers</td><td>(0, ∞)</td></tr><tr><td>Range</td><td>(0, ∞)</td><td>all real numbers</td></tr><tr><td>Asymptote</td><td>y = 0 (horizontal)</td><td>x = 0 (vertical)</td></tr><tr><td>Key points</td><td>(0, 1), (1, b)</td><td>(1, 0), (b, 1)</td></tr><tr><td>Direction</td><td>increasing (decreasing if 0 &lt; b &lt; 1)</td><td>increasing (decreasing if 0 &lt; b &lt; 1)</td></tr><tr><td>Boundedness</td><td>bounded below by 0</td><td>unbounded</td></tr><tr><td>End behaviour</td><td>x → −∞: y → 0; x → ∞: y → ∞</td><td>x → 0<sup>+</sup>: y → −∞; x → ∞: y → ∞</td></tr></table></div><div class=\"keybox\"><b>Transformations</b> of a parent f: &nbsp;y = a·f(±(x − h)) + k<br><b>h</b>: shift right h (left if h &lt; 0) — moves a vertical asymptote to x = h<br><b>k</b>: shift up k (down if k &lt; 0) — moves a horizontal asymptote to y = k<br><b>|a|</b>: vertical stretch (|a| &gt; 1) or shrink (0 &lt; |a| &lt; 1); <b>a &lt; 0</b>: reflect in the x-axis<br><b>−x inside</b>: reflect in the y-axis. For f(2 − x) = f(−(x − 2)): reflect in the y-axis, then shift right 2<br><b>Growth or decay</b>: y = ab<sup>x</sup> with a &gt; 0 grows if b &gt; 1 and decays if 0 &lt; b &lt; 1; e ≈ 2.718 &gt; 1, so e<sup>x</sup> is growth and e<sup>−x</sup> is decay</div><h4>A routine for any graph</h4><p>1. Find the asymptote: for a log, set the inside = 0 (vertical); for an exponential, the vertical shift k (horizontal). 2. Domain: log ⇒ inside &gt; 0; exponential ⇒ all real numbers. 3. Range: log ⇒ all real numbers; exponential ⇒ above (or below, if reflected) the asymptote. 4. Two easy points: for a log make the inside 1 and b; for an exponential make the exponent 0 and 1. 5. Intercepts: x = 0 for y; y = 0 for x. 6. Direction, boundedness and end behaviour follow from the picture.</p><div class=\"ex\"><div class=\"exh\">Worked example 1 · g(x) = 3<sup>x − 2</sup> − 1</div><div class=\"exl\"><div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 230\" role=\"img\" aria-label=\"Graph of y = 3 to the x minus 2, minus 1: rising from the dashed asymptote y = −1 through (2, 0) and (3, 2)\"><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"26.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"58.0\" y1=\"210.0\" x2=\"58.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"90.0\" y1=\"210.0\" x2=\"90.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"122.0\" y1=\"210.0\" x2=\"122.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"154.0\" y1=\"210.0\" x2=\"154.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"186.0\" y1=\"210.0\" x2=\"186.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"218.0\" y1=\"210.0\" x2=\"218.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"250.0\" y1=\"210.0\" x2=\"250.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"282.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"282.0\" y2=\"210.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"185.5\" x2=\"282.0\" y2=\"185.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"161.0\" x2=\"282.0\" y2=\"161.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"136.5\" x2=\"282.0\" y2=\"136.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"112.0\" x2=\"282.0\" y2=\"112.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"87.5\" x2=\"282.0\" y2=\"87.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"63.0\" x2=\"282.0\" y2=\"63.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"38.5\" x2=\"282.0\" y2=\"38.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"14.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"ln\" x1=\"26.0\" y1=\"161.0\" x2=\"282.0\" y2=\"161.0\"/><text class=\"lb\" x=\"278.0\" y=\"155.0\" text-anchor=\"end\">x</text><line class=\"ln\" x1=\"122.0\" y1=\"210.0\" x2=\"122.0\" y2=\"14.0\"/><text class=\"lb\" x=\"128.0\" y=\"24.0\" text-anchor=\"start\">y</text><text class=\"lb\" x=\"250.0\" y=\"175.0\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"117.0\" y=\"116.0\" text-anchor=\"end\">2</text><text class=\"lb\" x=\"117.0\" y=\"67.0\" text-anchor=\"end\">4</text><line class=\"ln hid\" x1=\"26.0\" y1=\"185.5\" x2=\"282.0\" y2=\"185.5\"/><text class=\"al\" x=\"29.0\" y=\"180.5\" text-anchor=\"start\">y = −1</text><polyline class=\"arm\" points=\"26.0,185.4 26.2,185.4 26.4,185.4 26.6,185.4 26.9,185.4 27.1,185.4 27.3,185.4 27.5,185.4 27.7,185.4 27.9,185.4 28.1,185.4 28.3,185.4 28.6,185.4 28.8,185.4 29.0,185.4 29.2,185.4 29.4,185.4 29.6,185.4 29.8,185.4 30.1,185.4 30.3,185.4 30.5,185.4 30.7,185.4 30.9,185.4 31.1,185.4 31.3,185.4 31.5,185.4 31.8,185.4 32.0,185.4 32.2,185.4 32.4,185.4 32.6,185.4 32.8,185.4 33.0,185.4 33.3,185.4 33.5,185.4 33.7,185.4 33.9,185.4 34.1,185.4 34.3,185.4 34.5,185.4 34.7,185.4 35.0,185.4 35.2,185.4 35.4,185.4 35.6,185.4 35.8,185.4 36.0,185.4 36.2,185.4 36.5,185.4 36.7,185.4 36.9,185.4 37.1,185.4 37.3,185.4 37.5,185.4 37.7,185.3 37.9,185.3 38.2,185.3 38.4,185.3 38.6,185.3 38.8,185.3 39.0,185.3 39.2,185.3 39.4,185.3 39.7,185.3 39.9,185.3 40.1,185.3 40.3,185.3 40.5,185.3 40.7,185.3 40.9,185.3 41.1,185.3 41.4,185.3 41.6,185.3 41.8,185.3 42.0,185.3 42.2,185.3 42.4,185.3 42.6,185.3 42.9,185.3 43.1,185.3 43.3,185.3 43.5,185.3 43.7,185.3 43.9,185.3 44.1,185.3 44.3,185.3 44.6,185.3 44.8,185.3 45.0,185.3 45.2,185.3 45.4,185.3 45.6,185.3 45.8,185.3 46.1,185.3 46.3,185.3 46.5,185.3 46.7,185.3 46.9,185.3 47.1,185.3 47.3,185.3 47.5,185.3 47.8,185.3 48.0,185.3 48.2,185.3 48.4,185.3 48.6,185.3 48.8,185.3 49.0,185.3 49.3,185.3 49.5,185.3 49.7,185.3 49.9,185.3 50.1,185.3 50.3,185.3 50.5,185.3 50.7,185.3 51.0,185.3 51.2,185.3 51.4,185.3 51.6,185.3 51.8,185.3 52.0,185.3 52.2,185.3 52.5,185.2 52.7,185.2 52.9,185.2 53.1,185.2 53.3,185.2 53.5,185.2 53.7,185.2 53.9,185.2 54.2,185.2 54.4,185.2 54.6,185.2 54.8,185.2 55.0,185.2 55.2,185.2 55.4,185.2 55.7,185.2 55.9,185.2 56.1,185.2 56.3,185.2 56.5,185.2 56.7,185.2 56.9,185.2 57.1,185.2 57.4,185.2 57.6,185.2 57.8,185.2 58.0,185.2 58.2,185.2 58.4,185.2 58.6,185.2 58.9,185.2 59.1,185.2 59.3,185.2 59.5,185.2 59.7,185.2 59.9,185.2 60.1,185.2 60.3,185.2 60.6,185.2 60.8,185.2 61.0,185.2 61.2,185.2 61.4,185.2 61.6,185.2 61.8,185.2 62.1,185.2 62.3,185.1 62.5,185.1 62.7,185.1 62.9,185.1 63.1,185.1 63.3,185.1 63.5,185.1 63.8,185.1 64.0,185.1 64.2,185.1 64.4,185.1 64.6,185.1 64.8,185.1 65.0,185.1 65.3,185.1 65.5,185.1 65.7,185.1 65.9,185.1 66.1,185.1 66.3,185.1 66.5,185.1 66.7,185.1 67.0,185.1 67.2,185.1 67.4,185.1 67.6,185.1 67.8,185.1 68.0,185.1 68.2,185.1 68.5,185.1 68.7,185.1 68.9,185.1 69.1,185.1 69.3,185.1 69.5,185.1 69.7,185.0 69.9,185.0 70.2,185.0 70.4,185.0 70.6,185.0 70.8,185.0 71.0,185.0 71.2,185.0 71.4,185.0 71.7,185.0 71.9,185.0 72.1,185.0 72.3,185.0 72.5,185.0 72.7,185.0 72.9,185.0 73.1,185.0 73.4,185.0 73.6,185.0 73.8,185.0 74.0,185.0 74.2,185.0 74.4,185.0 74.6,185.0 74.9,185.0 75.1,185.0 75.3,185.0 75.5,184.9 75.7,184.9 75.9,184.9 76.1,184.9 76.3,184.9 76.6,184.9 76.8,184.9 77.0,184.9 77.2,184.9 77.4,184.9 77.6,184.9 77.8,184.9 78.1,184.9 78.3,184.9 78.5,184.9 78.7,184.9 78.9,184.9 79.1,184.9 79.3,184.9 79.5,184.9 79.8,184.9 80.0,184.9 80.2,184.9 80.4,184.8 80.6,184.8 80.8,184.8 81.0,184.8 81.3,184.8 81.5,184.8 81.7,184.8 81.9,184.8 82.1,184.8 82.3,184.8 82.5,184.8 82.7,184.8 83.0,184.8 83.2,184.8 83.4,184.8 83.6,184.8 83.8,184.8 84.0,184.8 84.2,184.8 84.5,184.7 84.7,184.7 84.9,184.7 85.1,184.7 85.3,184.7 85.5,184.7 85.7,184.7 85.9,184.7 86.2,184.7 86.4,184.7 86.6,184.7 86.8,184.7 87.0,184.7 87.2,184.7 87.4,184.7 87.7,184.7 87.9,184.7 88.1,184.7 88.3,184.6 88.5,184.6 88.7,184.6 88.9,184.6 89.1,184.6 89.4,184.6 89.6,184.6 89.8,184.6 90.0,184.6 90.2,184.6 90.4,184.6 90.6,184.6 90.9,184.6 91.1,184.6 91.3,184.6 91.5,184.5 91.7,184.5 91.9,184.5 92.1,184.5 92.3,184.5 92.6,184.5 92.8,184.5 93.0,184.5 93.2,184.5 93.4,184.5 93.6,184.5 93.8,184.5 94.1,184.5 94.3,184.4 94.5,184.4 94.7,184.4 94.9,184.4 95.1,184.4 95.3,184.4 95.5,184.4 95.8,184.4 96.0,184.4 96.2,184.4 96.4,184.4 96.6,184.4 96.8,184.4 97.0,184.3 97.3,184.3 97.5,184.3 97.7,184.3 97.9,184.3 98.1,184.3 98.3,184.3 98.5,184.3 98.7,184.3 99.0,184.3 99.2,184.3 99.4,184.2 99.6,184.2 99.8,184.2 100.0,184.2 100.2,184.2 100.5,184.2 100.7,184.2 100.9,184.2 101.1,184.2 101.3,184.2 101.5,184.2 101.7,184.1 101.9,184.1 102.2,184.1 102.4,184.1 102.6,184.1 102.8,184.1 103.0,184.1 103.2,184.1 103.4,184.1 103.7,184.0 103.9,184.0 104.1,184.0 104.3,184.0 104.5,184.0 104.7,184.0 104.9,184.0 105.1,184.0 105.4,184.0 105.6,184.0 105.8,183.9 106.0,183.9 106.2,183.9 106.4,183.9 106.6,183.9 106.9,183.9 107.1,183.9 107.3,183.9 107.5,183.8 107.7,183.8 107.9,183.8 108.1,183.8 108.3,183.8 108.6,183.8 108.8,183.8 109.0,183.8 109.2,183.7 109.4,183.7 109.6,183.7 109.8,183.7 110.1,183.7 110.3,183.7 110.5,183.7 110.7,183.7 110.9,183.6 111.1,183.6 111.3,183.6 111.5,183.6 111.8,183.6 112.0,183.6 112.2,183.6 112.4,183.5 112.6,183.5 112.8,183.5 113.0,183.5 113.3,183.5 113.5,183.5 113.7,183.5 113.9,183.4 114.1,183.4 114.3,183.4 114.5,183.4 114.7,183.4 115.0,183.4 115.2,183.3 115.4,183.3 115.6,183.3 115.8,183.3 116.0,183.3 116.2,183.3 116.5,183.2 116.7,183.2 116.9,183.2 117.1,183.2 117.3,183.2 117.5,183.2 117.7,183.1 117.9,183.1 118.2,183.1 118.4,183.1 118.6,183.1 118.8,183.1 119.0,183.0 119.2,183.0 119.4,183.0 119.7,183.0 119.9,183.0 120.1,183.0 120.3,182.9 120.5,182.9 120.7,182.9 120.9,182.9 121.1,182.9 121.4,182.8 121.6,182.8 121.8,182.8 122.0,182.8 122.2,182.8 122.4,182.7 122.6,182.7 122.9,182.7 123.1,182.7 123.3,182.7 123.5,182.6 123.7,182.6 123.9,182.6 124.1,182.6 124.3,182.5 124.6,182.5 124.8,182.5 125.0,182.5 125.2,182.5 125.4,182.4 125.6,182.4 125.8,182.4 126.1,182.4 126.3,182.3 126.5,182.3 126.7,182.3 126.9,182.3 127.1,182.3 127.3,182.2 127.5,182.2 127.8,182.2 128.0,182.2 128.2,182.1 128.4,182.1 128.6,182.1 128.8,182.1 129.0,182.0 129.3,182.0 129.5,182.0 129.7,182.0 129.9,181.9 130.1,181.9 130.3,181.9 130.5,181.9 130.7,181.8 131.0,181.8 131.2,181.8 131.4,181.7 131.6,181.7 131.8,181.7 132.0,181.7 132.2,181.6 132.5,181.6 132.7,181.6 132.9,181.5 133.1,181.5 133.3,181.5 133.5,181.5 133.7,181.4 133.9,181.4 134.2,181.4 134.4,181.3 134.6,181.3 134.8,181.3 135.0,181.2 135.2,181.2 135.4,181.2 135.7,181.1 135.9,181.1 136.1,181.1 136.3,181.1 136.5,181.0 136.7,181.0 136.9,181.0 137.1,180.9 137.4,180.9 137.6,180.9 137.8,180.8 138.0,180.8 138.2,180.8 138.4,180.7 138.6,180.7 138.9,180.6 139.1,180.6 139.3,180.6 139.5,180.5 139.7,180.5 139.9,180.5 140.1,180.4 140.3,180.4 140.6,180.4 140.8,180.3 141.0,180.3 141.2,180.2 141.4,180.2 141.6,180.2 141.8,180.1 142.1,180.1 142.3,180.0 142.5,180.0 142.7,180.0 142.9,179.9 143.1,179.9 143.3,179.8 143.5,179.8 143.8,179.8 144.0,179.7 144.2,179.7 144.4,179.6 144.6,179.6 144.8,179.5 145.0,179.5 145.3,179.5 145.5,179.4 145.7,179.4 145.9,179.3 146.1,179.3 146.3,179.2 146.5,179.2 146.7,179.1 147.0,179.1 147.2,179.0 147.4,179.0 147.6,178.9 147.8,178.9 148.0,178.8 148.2,178.8 148.5,178.7 148.7,178.7 148.9,178.6 149.1,178.6 149.3,178.5 149.5,178.5 149.7,178.4 149.9,178.4 150.2,178.3 150.4,178.3 150.6,178.2 150.8,178.2 151.0,178.1 151.2,178.1 151.4,178.0 151.7,178.0 151.9,177.9 152.1,177.9 152.3,177.8 152.5,177.7 152.7,177.7 152.9,177.6 153.1,177.6 153.4,177.5 153.6,177.5 153.8,177.4 154.0,177.3 154.2,177.3 154.4,177.2 154.6,177.2 154.9,177.1 155.1,177.0 155.3,177.0 155.5,176.9 155.7,176.8 155.9,176.8 156.1,176.7 156.3,176.6 156.6,176.6 156.8,176.5 157.0,176.5 157.2,176.4 157.4,176.3 157.6,176.3 157.8,176.2 158.1,176.1 158.3,176.0 158.5,176.0 158.7,175.9 158.9,175.8 159.1,175.8 159.3,175.7 159.5,175.6 159.8,175.5 160.0,175.5 160.2,175.4 160.4,175.3 160.6,175.3 160.8,175.2 161.0,175.1 161.3,175.0 161.5,174.9 161.7,174.9 161.9,174.8 162.1,174.7 162.3,174.6 162.5,174.6 162.7,174.5 163.0,174.4 163.2,174.3 163.4,174.2 163.6,174.1 163.8,174.1 164.0,174.0 164.2,173.9 164.5,173.8 164.7,173.7 164.9,173.6 165.1,173.5 165.3,173.5 165.5,173.4 165.7,173.3 165.9,173.2 166.2,173.1 166.4,173.0 166.6,172.9 166.8,172.8 167.0,172.7 167.2,172.6 167.4,172.5 167.7,172.4 167.9,172.4 168.1,172.3 168.3,172.2 168.5,172.1 168.7,172.0 168.9,171.9 169.1,171.8 169.4,171.7 169.6,171.6 169.8,171.5 170.0,171.4 170.2,171.3 170.4,171.1 170.6,171.0 170.9,170.9 171.1,170.8 171.3,170.7 171.5,170.6 171.7,170.5 171.9,170.4 172.1,170.3 172.3,170.2 172.6,170.1 172.8,169.9 173.0,169.8 173.2,169.7 173.4,169.6 173.6,169.5 173.8,169.4 174.1,169.2 174.3,169.1 174.5,169.0 174.7,168.9 174.9,168.8 175.1,168.6 175.3,168.5 175.5,168.4 175.8,168.3 176.0,168.1 176.2,168.0 176.4,167.9 176.6,167.7 176.8,167.6 177.0,167.5 177.3,167.4 177.5,167.2 177.7,167.1 177.9,167.0 178.1,166.8 178.3,166.7 178.5,166.5 178.7,166.4 179.0,166.3 179.2,166.1 179.4,166.0 179.6,165.8 179.8,165.7 180.0,165.5 180.2,165.4 180.5,165.2 180.7,165.1 180.9,164.9 181.1,164.8 181.3,164.6 181.5,164.5 181.7,164.3 181.9,164.2 182.2,164.0 182.4,163.9 182.6,163.7 182.8,163.5 183.0,163.4 183.2,163.2 183.4,163.1 183.7,162.9 183.9,162.7 184.1,162.6 184.3,162.4 184.5,162.2 184.7,162.1 184.9,161.9 185.1,161.7 185.4,161.5 185.6,161.4 185.8,161.2 186.0,161.0 186.2,160.8 186.4,160.6 186.6,160.5 186.9,160.3 187.1,160.1 187.3,159.9 187.5,159.7 187.7,159.5 187.9,159.3 188.1,159.1 188.3,158.9 188.6,158.7 188.8,158.6 189.0,158.4 189.2,158.2 189.4,158.0 189.6,157.8 189.8,157.5 190.1,157.3 190.3,157.1 190.5,156.9 190.7,156.7 190.9,156.5 191.1,156.3 191.3,156.1 191.5,155.9 191.8,155.6 192.0,155.4 192.2,155.2 192.4,155.0 192.6,154.8 192.8,154.5 193.0,154.3 193.3,154.1 193.5,153.8 193.7,153.6 193.9,153.4 194.1,153.1 194.3,152.9 194.5,152.7 194.7,152.4 195.0,152.2 195.2,151.9 195.4,151.7 195.6,151.4 195.8,151.2 196.0,150.9 196.2,150.7 196.5,150.4 196.7,150.2 196.9,149.9 197.1,149.6 197.3,149.4 197.5,149.1 197.7,148.8 197.9,148.6 198.2,148.3 198.4,148.0 198.6,147.8 198.8,147.5 199.0,147.2 199.2,146.9 199.4,146.6 199.7,146.3 199.9,146.1 200.1,145.8 200.3,145.5 200.5,145.2 200.7,144.9 200.9,144.6 201.1,144.3 201.4,144.0 201.6,143.7 201.8,143.4 202.0,143.1 202.2,142.8 202.4,142.4 202.6,142.1 202.9,141.8 203.1,141.5 203.3,141.2 203.5,140.8 203.7,140.5 203.9,140.2 204.1,139.8 204.3,139.5 204.6,139.2 204.8,138.8 205.0,138.5 205.2,138.1 205.4,137.8 205.6,137.4 205.8,137.1 206.1,136.7 206.3,136.4 206.5,136.0 206.7,135.6 206.9,135.3 207.1,134.9 207.3,134.5 207.5,134.2 207.8,133.8 208.0,133.4 208.2,133.0 208.4,132.6 208.6,132.2 208.8,131.9 209.0,131.5 209.3,131.1 209.5,130.7 209.7,130.3 209.9,129.9 210.1,129.4 210.3,129.0 210.5,128.6 210.7,128.2 211.0,127.8 211.2,127.4 211.4,126.9 211.6,126.5 211.8,126.1 212.0,125.6 212.2,125.2 212.5,124.7 212.7,124.3 212.9,123.8 213.1,123.4 213.3,122.9 213.5,122.5 213.7,122.0 213.9,121.5 214.2,121.1 214.4,120.6 214.6,120.1 214.8,119.6 215.0,119.2 215.2,118.7 215.4,118.2 215.7,117.7 215.9,117.2 216.1,116.7 216.3,116.2 216.5,115.7 216.7,115.2 216.9,114.6 217.1,114.1 217.4,113.6 217.6,113.1 217.8,112.5 218.0,112.0 218.2,111.5 218.4,110.9 218.6,110.4 218.9,109.8 219.1,109.3 219.3,108.7 219.5,108.1 219.7,107.6 219.9,107.0 220.1,106.4 220.3,105.8 220.6,105.2 220.8,104.7 221.0,104.1 221.2,103.5 221.4,102.9 221.6,102.3 221.8,101.6 222.1,101.0 222.3,100.4 222.5,99.8 222.7,99.1 222.9,98.5 223.1,97.9 223.3,97.2 223.5,96.6 223.8,95.9 224.0,95.3 224.2,94.6 224.4,93.9 224.6,93.3 224.8,92.6 225.0,91.9 225.3,91.2 225.5,90.5 225.7,89.8 225.9,89.1 226.1,88.4 226.3,87.7 226.5,87.0 226.7,86.3 227.0,85.5 227.2,84.8 227.4,84.1 227.6,83.3 227.8,82.6 228.0,81.8 228.2,81.0 228.5,80.3 228.7,79.5 228.9,78.7 229.1,77.9 229.3,77.1 229.5,76.3 229.7,75.5 229.9,74.7 230.2,73.9 230.4,73.1 230.6,72.3 230.8,71.4 231.0,70.6 231.2,69.8 231.4,68.9 231.7,68.0 231.9,67.2 232.1,66.3 232.3,65.4 232.5,64.6 232.7,63.7 232.9,62.8 233.1,61.9 233.4,61.0 233.6,60.0 233.8,59.1 234.0,58.2 234.2,57.3 234.4,56.3 234.6,55.4 234.9,54.4 235.1,53.4 235.3,52.5 235.5,51.5 235.7,50.5 235.9,49.5 236.1,48.5 236.3,47.5 236.6,46.5 236.8,45.5 237.0,44.4 237.2,43.4 237.4,42.4 237.6,41.3 237.8,40.3 238.1,39.2 238.3,38.1 238.5,37.0 238.7,35.9 238.9,34.8 239.1,33.7 239.3,32.6 239.5,31.5 239.8,30.4 240.0,29.2 240.2,28.1 240.4,26.9 240.6,25.7 240.8,24.6 241.0,23.4 241.3,22.2 241.5,21.0 241.7,19.8 241.9,18.6 242.1,17.3 242.3,16.1 242.5,14.9 242.7,14.0 243.0,14.0 243.2,14.0 243.4,14.0 243.6,14.0 243.8,14.0 244.0,14.0 244.2,14.0 244.5,14.0 244.7,14.0\"/><text class=\"al\" x=\"253.2\" y=\"-46.6\" text-anchor=\"middle\">y = 3ˣ⁻² − 1</text><circle class=\"pt\" cx=\"186.0\" cy=\"161.0\" r=\"3.2\"/><text class=\"lb\" x=\"179.0\" y=\"154.0\" text-anchor=\"end\">(2, 0)</text><circle class=\"pt\" cx=\"218.0\" cy=\"112.0\" r=\"3.2\"/><text class=\"lb\" x=\"211.0\" y=\"105.0\" text-anchor=\"end\">(3, 2)</text><circle class=\"pt\" cx=\"122.0\" cy=\"182.8\" r=\"3.2\"/></svg></div><br>Asymptote y = −1; domain all real numbers; range (−1, ∞).<br>Points: exponent 0 at x = 2 gives (2, 0); exponent 1 at x = 3 gives (3, 2).<br>y-intercept: g(0) = 3<sup>−2</sup> − 1 = −8/9. x-intercept: (2, 0). Increasing; bounded below by −1.<br>End behaviour: x → −∞, g → −1; x → ∞, g → ∞. Transformations: right 2, down 1.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 2 · h(x) = −2 ln(x + 3) + 1</div><div class=\"exl\"><div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 230\" role=\"img\" aria-label=\"Graph of y = −2 ln(x + 3) + 1: falling from the top near the dashed asymptote x = −3, through (−2, 1)\"><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"26.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"54.4\" y1=\"210.0\" x2=\"54.4\" y2=\"14.0\"/><line class=\"tk\" x1=\"82.9\" y1=\"210.0\" x2=\"82.9\" y2=\"14.0\"/><line class=\"tk\" x1=\"111.3\" y1=\"210.0\" x2=\"111.3\" y2=\"14.0\"/><line class=\"tk\" x1=\"139.8\" y1=\"210.0\" x2=\"139.8\" y2=\"14.0\"/><line class=\"tk\" x1=\"168.2\" y1=\"210.0\" x2=\"168.2\" y2=\"14.0\"/><line class=\"tk\" x1=\"196.7\" y1=\"210.0\" x2=\"196.7\" y2=\"14.0\"/><line class=\"tk\" x1=\"225.1\" y1=\"210.0\" x2=\"225.1\" y2=\"14.0\"/><line class=\"tk\" x1=\"253.6\" y1=\"210.0\" x2=\"253.6\" y2=\"14.0\"/><line class=\"tk\" x1=\"282.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"282.0\" y2=\"210.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"188.2\" x2=\"282.0\" y2=\"188.2\"/><line class=\"tk\" x1=\"26.0\" y1=\"166.4\" x2=\"282.0\" y2=\"166.4\"/><line class=\"tk\" x1=\"26.0\" y1=\"144.7\" x2=\"282.0\" y2=\"144.7\"/><line class=\"tk\" x1=\"26.0\" y1=\"122.9\" x2=\"282.0\" y2=\"122.9\"/><line class=\"tk\" x1=\"26.0\" y1=\"101.1\" x2=\"282.0\" y2=\"101.1\"/><line class=\"tk\" x1=\"26.0\" y1=\"79.3\" x2=\"282.0\" y2=\"79.3\"/><line class=\"tk\" x1=\"26.0\" y1=\"57.6\" x2=\"282.0\" y2=\"57.6\"/><line class=\"tk\" x1=\"26.0\" y1=\"35.8\" x2=\"282.0\" y2=\"35.8\"/><line class=\"tk\" x1=\"26.0\" y1=\"14.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"ln\" x1=\"26.0\" y1=\"122.9\" x2=\"282.0\" y2=\"122.9\"/><text class=\"lb\" x=\"278.0\" y=\"116.9\" text-anchor=\"end\">x</text><line class=\"ln\" x1=\"139.8\" y1=\"210.0\" x2=\"139.8\" y2=\"14.0\"/><text class=\"lb\" x=\"145.8\" y=\"24.0\" text-anchor=\"start\">y</text><text class=\"lb\" x=\"253.6\" y=\"136.9\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"134.8\" y=\"83.3\" text-anchor=\"end\">2</text><text class=\"lb\" x=\"134.8\" y=\"39.8\" text-anchor=\"end\">4</text><line class=\"ln hid\" x1=\"54.4\" y1=\"210.0\" x2=\"54.4\" y2=\"14.0\"/><text class=\"al\" x=\"58.4\" y=\"38.0\" text-anchor=\"start\">x = −3</text><polyline class=\"arm\" points=\"57.6,14.0 57.8,14.0 58.0,14.0 58.2,14.0 58.4,15.5 58.6,17.7 58.9,19.9 59.1,22.0 59.3,23.9 59.5,25.8 59.7,27.6 59.9,29.3 60.1,31.0 60.3,32.6 60.6,34.2 60.8,35.7 61.0,37.1 61.2,38.5 61.4,39.9 61.6,41.2 61.8,42.4 62.1,43.7 62.3,44.9 62.5,46.1 62.7,47.2 62.9,48.3 63.1,49.4 63.3,50.4 63.5,51.5 63.8,52.5 64.0,53.5 64.2,54.4 64.4,55.4 64.6,56.3 64.8,57.2 65.0,58.1 65.3,59.0 65.5,59.8 65.7,60.7 65.9,61.5 66.1,62.3 66.3,63.1 66.5,63.8 66.7,64.6 67.0,65.4 67.2,66.1 67.4,66.8 67.6,67.5 67.8,68.2 68.0,68.9 68.2,69.6 68.5,70.3 68.7,70.9 68.9,71.6 69.1,72.2 69.3,72.8 69.5,73.5 69.7,74.1 69.9,74.7 70.2,75.3 70.4,75.9 70.6,76.4 70.8,77.0 71.0,77.6 71.2,78.1 71.4,78.7 71.7,79.2 71.9,79.8 72.1,80.3 72.3,80.8 72.5,81.3 72.7,81.8 72.9,82.3 73.1,82.8 73.4,83.3 73.6,83.8 73.8,84.3 74.0,84.8 74.2,85.3 74.4,85.7 74.6,86.2 74.9,86.7 75.1,87.1 75.3,87.6 75.5,88.0 75.7,88.4 75.9,88.9 76.1,89.3 76.3,89.7 76.6,90.1 76.8,90.6 77.0,91.0 77.2,91.4 77.4,91.8 77.6,92.2 77.8,92.6 78.1,93.0 78.3,93.4 78.5,93.8 78.7,94.2 78.9,94.5 79.1,94.9 79.3,95.3 79.5,95.7 79.8,96.0 80.0,96.4 80.2,96.8 80.4,97.1 80.6,97.5 80.8,97.8 81.0,98.2 81.3,98.5 81.5,98.9 81.7,99.2 81.9,99.6 82.1,99.9 82.3,100.2 82.5,100.6 82.7,100.9 83.0,101.2 83.2,101.5 83.4,101.9 83.6,102.2 83.8,102.5 84.0,102.8 84.2,103.1 84.5,103.4 84.7,103.8 84.9,104.1 85.1,104.4 85.3,104.7 85.5,105.0 85.7,105.3 85.9,105.6 86.2,105.9 86.4,106.1 86.6,106.4 86.8,106.7 87.0,107.0 87.2,107.3 87.4,107.6 87.7,107.9 87.9,108.1 88.1,108.4 88.3,108.7 88.5,109.0 88.7,109.2 88.9,109.5 89.1,109.8 89.4,110.0 89.6,110.3 89.8,110.6 90.0,110.8 90.2,111.1 90.4,111.3 90.6,111.6 90.9,111.9 91.1,112.1 91.3,112.4 91.5,112.6 91.7,112.9 91.9,113.1 92.1,113.4 92.3,113.6 92.6,113.9 92.8,114.1 93.0,114.3 93.2,114.6 93.4,114.8 93.6,115.1 93.8,115.3 94.1,115.5 94.3,115.8 94.5,116.0 94.7,116.2 94.9,116.5 95.1,116.7 95.3,116.9 95.5,117.1 95.8,117.4 96.0,117.6 96.2,117.8 96.4,118.0 96.6,118.3 96.8,118.5 97.0,118.7 97.3,118.9 97.5,119.1 97.7,119.3 97.9,119.6 98.1,119.8 98.3,120.0 98.5,120.2 98.7,120.4 99.0,120.6 99.2,120.8 99.4,121.0 99.6,121.2 99.8,121.4 100.0,121.7 100.2,121.9 100.5,122.1 100.7,122.3 100.9,122.5 101.1,122.7 101.3,122.9 101.5,123.1 101.7,123.3 101.9,123.4 102.2,123.6 102.4,123.8 102.6,124.0 102.8,124.2 103.0,124.4 103.2,124.6 103.4,124.8 103.7,125.0 103.9,125.2 104.1,125.4 104.3,125.5 104.5,125.7 104.7,125.9 104.9,126.1 105.1,126.3 105.4,126.5 105.6,126.7 105.8,126.8 106.0,127.0 106.2,127.2 106.4,127.4 106.6,127.6 106.9,127.7 107.1,127.9 107.3,128.1 107.5,128.3 107.7,128.4 107.9,128.6 108.1,128.8 108.3,129.0 108.6,129.1 108.8,129.3 109.0,129.5 109.2,129.6 109.4,129.8 109.6,130.0 109.8,130.1 110.1,130.3 110.3,130.5 110.5,130.6 110.7,130.8 110.9,131.0 111.1,131.1 111.3,131.3 111.5,131.5 111.8,131.6 112.0,131.8 112.2,132.0 112.4,132.1 112.6,132.3 112.8,132.4 113.0,132.6 113.3,132.7 113.5,132.9 113.7,133.1 113.9,133.2 114.1,133.4 114.3,133.5 114.5,133.7 114.7,133.8 115.0,134.0 115.2,134.1 115.4,134.3 115.6,134.5 115.8,134.6 116.0,134.8 116.2,134.9 116.5,135.1 116.7,135.2 116.9,135.4 117.1,135.5 117.3,135.7 117.5,135.8 117.7,135.9 117.9,136.1 118.2,136.2 118.4,136.4 118.6,136.5 118.8,136.7 119.0,136.8 119.2,137.0 119.4,137.1 119.7,137.2 119.9,137.4 120.1,137.5 120.3,137.7 120.5,137.8 120.7,138.0 120.9,138.1 121.1,138.2 121.4,138.4 121.6,138.5 121.8,138.6 122.0,138.8 122.2,138.9 122.4,139.1 122.6,139.2 122.9,139.3 123.1,139.5 123.3,139.6 123.5,139.7 123.7,139.9 123.9,140.0 124.1,140.1 124.3,140.3 124.6,140.4 124.8,140.5 125.0,140.7 125.2,140.8 125.4,140.9 125.6,141.1 125.8,141.2 126.1,141.3 126.3,141.5 126.5,141.6 126.7,141.7 126.9,141.8 127.1,142.0 127.3,142.1 127.5,142.2 127.8,142.4 128.0,142.5 128.2,142.6 128.4,142.7 128.6,142.9 128.8,143.0 129.0,143.1 129.3,143.2 129.5,143.4 129.7,143.5 129.9,143.6 130.1,143.7 130.3,143.8 130.5,144.0 130.7,144.1 131.0,144.2 131.2,144.3 131.4,144.5 131.6,144.6 131.8,144.7 132.0,144.8 132.2,144.9 132.5,145.1 132.7,145.2 132.9,145.3 133.1,145.4 133.3,145.5 133.5,145.6 133.7,145.8 133.9,145.9 134.2,146.0 134.4,146.1 134.6,146.2 134.8,146.3 135.0,146.5 135.2,146.6 135.4,146.7 135.7,146.8 135.9,146.9 136.1,147.0 136.3,147.1 136.5,147.3 136.7,147.4 136.9,147.5 137.1,147.6 137.4,147.7 137.6,147.8 137.8,147.9 138.0,148.0 138.2,148.2 138.4,148.3 138.6,148.4 138.9,148.5 139.1,148.6 139.3,148.7 139.5,148.8 139.7,148.9 139.9,149.0 140.1,149.1 140.3,149.3 140.6,149.4 140.8,149.5 141.0,149.6 141.2,149.7 141.4,149.8 141.6,149.9 141.8,150.0 142.1,150.1 142.3,150.2 142.5,150.3 142.7,150.4 142.9,150.5 143.1,150.6 143.3,150.7 143.5,150.8 143.8,150.9 144.0,151.1 144.2,151.2 144.4,151.3 144.6,151.4 144.8,151.5 145.0,151.6 145.3,151.7 145.5,151.8 145.7,151.9 145.9,152.0 146.1,152.1 146.3,152.2 146.5,152.3 146.7,152.4 147.0,152.5 147.2,152.6 147.4,152.7 147.6,152.8 147.8,152.9 148.0,153.0 148.2,153.1 148.5,153.2 148.7,153.3 148.9,153.4 149.1,153.5 149.3,153.6 149.5,153.7 149.7,153.8 149.9,153.9 150.2,154.0 150.4,154.1 150.6,154.2 150.8,154.3 151.0,154.3 151.2,154.4 151.4,154.5 151.7,154.6 151.9,154.7 152.1,154.8 152.3,154.9 152.5,155.0 152.7,155.1 152.9,155.2 153.1,155.3 153.4,155.4 153.6,155.5 153.8,155.6 154.0,155.7 154.2,155.8 154.4,155.9 154.6,156.0 154.9,156.0 155.1,156.1 155.3,156.2 155.5,156.3 155.7,156.4 155.9,156.5 156.1,156.6 156.3,156.7 156.6,156.8 156.8,156.9 157.0,157.0 157.2,157.1 157.4,157.1 157.6,157.2 157.8,157.3 158.1,157.4 158.3,157.5 158.5,157.6 158.7,157.7 158.9,157.8 159.1,157.9 159.3,157.9 159.5,158.0 159.8,158.1 160.0,158.2 160.2,158.3 160.4,158.4 160.6,158.5 160.8,158.6 161.0,158.7 161.3,158.7 161.5,158.8 161.7,158.9 161.9,159.0 162.1,159.1 162.3,159.2 162.5,159.3 162.7,159.3 163.0,159.4 163.2,159.5 163.4,159.6 163.6,159.7 163.8,159.8 164.0,159.9 164.2,159.9 164.5,160.0 164.7,160.1 164.9,160.2 165.1,160.3 165.3,160.4 165.5,160.4 165.7,160.5 165.9,160.6 166.2,160.7 166.4,160.8 166.6,160.9 166.8,160.9 167.0,161.0 167.2,161.1 167.4,161.2 167.7,161.3 167.9,161.4 168.1,161.4 168.3,161.5 168.5,161.6 168.7,161.7 168.9,161.8 169.1,161.8 169.4,161.9 169.6,162.0 169.8,162.1 170.0,162.2 170.2,162.2 170.4,162.3 170.6,162.4 170.9,162.5 171.1,162.6 171.3,162.6 171.5,162.7 171.7,162.8 171.9,162.9 172.1,163.0 172.3,163.0 172.6,163.1 172.8,163.2 173.0,163.3 173.2,163.4 173.4,163.4 173.6,163.5 173.8,163.6 174.1,163.7 174.3,163.7 174.5,163.8 174.7,163.9 174.9,164.0 175.1,164.1 175.3,164.1 175.5,164.2 175.8,164.3 176.0,164.4 176.2,164.4 176.4,164.5 176.6,164.6 176.8,164.7 177.0,164.7 177.3,164.8 177.5,164.9 177.7,165.0 177.9,165.0 178.1,165.1 178.3,165.2 178.5,165.3 178.7,165.3 179.0,165.4 179.2,165.5 179.4,165.6 179.6,165.6 179.8,165.7 180.0,165.8 180.2,165.9 180.5,165.9 180.7,166.0 180.9,166.1 181.1,166.2 181.3,166.2 181.5,166.3 181.7,166.4 181.9,166.5 182.2,166.5 182.4,166.6 182.6,166.7 182.8,166.7 183.0,166.8 183.2,166.9 183.4,167.0 183.7,167.0 183.9,167.1 184.1,167.2 184.3,167.2 184.5,167.3 184.7,167.4 184.9,167.5 185.1,167.5 185.4,167.6 185.6,167.7 185.8,167.7 186.0,167.8 186.2,167.9 186.4,168.0 186.6,168.0 186.9,168.1 187.1,168.2 187.3,168.2 187.5,168.3 187.7,168.4 187.9,168.4 188.1,168.5 188.3,168.6 188.6,168.7 188.8,168.7 189.0,168.8 189.2,168.9 189.4,168.9 189.6,169.0 189.8,169.1 190.1,169.1 190.3,169.2 190.5,169.3 190.7,169.3 190.9,169.4 191.1,169.5 191.3,169.5 191.5,169.6 191.8,169.7 192.0,169.7 192.2,169.8 192.4,169.9 192.6,170.0 192.8,170.0 193.0,170.1 193.3,170.2 193.5,170.2 193.7,170.3 193.9,170.4 194.1,170.4 194.3,170.5 194.5,170.6 194.7,170.6 195.0,170.7 195.2,170.8 195.4,170.8 195.6,170.9 195.8,170.9 196.0,171.0 196.2,171.1 196.5,171.1 196.7,171.2 196.9,171.3 197.1,171.3 197.3,171.4 197.5,171.5 197.7,171.5 197.9,171.6 198.2,171.7 198.4,171.7 198.6,171.8 198.8,171.9 199.0,171.9 199.2,172.0 199.4,172.1 199.7,172.1 199.9,172.2 200.1,172.2 200.3,172.3 200.5,172.4 200.7,172.4 200.9,172.5 201.1,172.6 201.4,172.6 201.6,172.7 201.8,172.8 202.0,172.8 202.2,172.9 202.4,172.9 202.6,173.0 202.9,173.1 203.1,173.1 203.3,173.2 203.5,173.3 203.7,173.3 203.9,173.4 204.1,173.4 204.3,173.5 204.6,173.6 204.8,173.6 205.0,173.7 205.2,173.7 205.4,173.8 205.6,173.9 205.8,173.9 206.1,174.0 206.3,174.1 206.5,174.1 206.7,174.2 206.9,174.2 207.1,174.3 207.3,174.4 207.5,174.4 207.8,174.5 208.0,174.5 208.2,174.6 208.4,174.7 208.6,174.7 208.8,174.8 209.0,174.8 209.3,174.9 209.5,175.0 209.7,175.0 209.9,175.1 210.1,175.1 210.3,175.2 210.5,175.3 210.7,175.3 211.0,175.4 211.2,175.4 211.4,175.5 211.6,175.6 211.8,175.6 212.0,175.7 212.2,175.7 212.5,175.8 212.7,175.9 212.9,175.9 213.1,176.0 213.3,176.0 213.5,176.1 213.7,176.1 213.9,176.2 214.2,176.3 214.4,176.3 214.6,176.4 214.8,176.4 215.0,176.5 215.2,176.6 215.4,176.6 215.7,176.7 215.9,176.7 216.1,176.8 216.3,176.8 216.5,176.9 216.7,177.0 216.9,177.0 217.1,177.1 217.4,177.1 217.6,177.2 217.8,177.2 218.0,177.3 218.2,177.4 218.4,177.4 218.6,177.5 218.9,177.5 219.1,177.6 219.3,177.6 219.5,177.7 219.7,177.8 219.9,177.8 220.1,177.9 220.3,177.9 220.6,178.0 220.8,178.0 221.0,178.1 221.2,178.1 221.4,178.2 221.6,178.3 221.8,178.3 222.1,178.4 222.3,178.4 222.5,178.5 222.7,178.5 222.9,178.6 223.1,178.6 223.3,178.7 223.5,178.8 223.8,178.8 224.0,178.9 224.2,178.9 224.4,179.0 224.6,179.0 224.8,179.1 225.0,179.1 225.3,179.2 225.5,179.2 225.7,179.3 225.9,179.4 226.1,179.4 226.3,179.5 226.5,179.5 226.7,179.6 227.0,179.6 227.2,179.7 227.4,179.7 227.6,179.8 227.8,179.8 228.0,179.9 228.2,179.9 228.5,180.0 228.7,180.1 228.9,180.1 229.1,180.2 229.3,180.2 229.5,180.3 229.7,180.3 229.9,180.4 230.2,180.4 230.4,180.5 230.6,180.5 230.8,180.6 231.0,180.6 231.2,180.7 231.4,180.7 231.7,180.8 231.9,180.8 232.1,180.9 232.3,180.9 232.5,181.0 232.7,181.1 232.9,181.1 233.1,181.2 233.4,181.2 233.6,181.3 233.8,181.3 234.0,181.4 234.2,181.4 234.4,181.5 234.6,181.5 234.9,181.6 235.1,181.6 235.3,181.7 235.5,181.7 235.7,181.8 235.9,181.8 236.1,181.9 236.3,181.9 236.6,182.0 236.8,182.0 237.0,182.1 237.2,182.1 237.4,182.2 237.6,182.2 237.8,182.3 238.1,182.3 238.3,182.4 238.5,182.4 238.7,182.5 238.9,182.5 239.1,182.6 239.3,182.6 239.5,182.7 239.8,182.7 240.0,182.8 240.2,182.8 240.4,182.9 240.6,182.9 240.8,183.0 241.0,183.0 241.3,183.1 241.5,183.1 241.7,183.2 241.9,183.2 242.1,183.3 242.3,183.3 242.5,183.4 242.7,183.4 243.0,183.5 243.2,183.5 243.4,183.6 243.6,183.6 243.8,183.7 244.0,183.7 244.2,183.8 244.5,183.8 244.7,183.9 244.9,183.9 245.1,184.0 245.3,184.0 245.5,184.1 245.7,184.1 245.9,184.2 246.2,184.2 246.4,184.3 246.6,184.3 246.8,184.4 247.0,184.4 247.2,184.5 247.4,184.5 247.7,184.6 247.9,184.6 248.1,184.7 248.3,184.7 248.5,184.7 248.7,184.8 248.9,184.8 249.1,184.9 249.4,184.9 249.6,185.0 249.8,185.0 250.0,185.1 250.2,185.1 250.4,185.2 250.6,185.2 250.9,185.3 251.1,185.3 251.3,185.4 251.5,185.4 251.7,185.5 251.9,185.5 252.1,185.6 252.3,185.6 252.6,185.6 252.8,185.7 253.0,185.7 253.2,185.8 253.4,185.8 253.6,185.9 253.8,185.9 254.1,186.0 254.3,186.0 254.5,186.1 254.7,186.1 254.9,186.2 255.1,186.2 255.3,186.3 255.5,186.3 255.8,186.3 256.0,186.4 256.2,186.4 256.4,186.5 256.6,186.5 256.8,186.6 257.0,186.6 257.3,186.7 257.5,186.7 257.7,186.8 257.9,186.8 258.1,186.9 258.3,186.9 258.5,186.9 258.7,187.0 259.0,187.0 259.2,187.1 259.4,187.1 259.6,187.2 259.8,187.2 260.0,187.3 260.2,187.3 260.5,187.3 260.7,187.4 260.9,187.4 261.1,187.5 261.3,187.5 261.5,187.6 261.7,187.6 261.9,187.7 262.2,187.7 262.4,187.8 262.6,187.8 262.8,187.8 263.0,187.9 263.2,187.9 263.4,188.0 263.7,188.0 263.9,188.1 264.1,188.1 264.3,188.2 264.5,188.2 264.7,188.2 264.9,188.3 265.1,188.3 265.4,188.4 265.6,188.4 265.8,188.5 266.0,188.5 266.2,188.6 266.4,188.6 266.6,188.6 266.9,188.7 267.1,188.7 267.3,188.8 267.5,188.8 267.7,188.9 267.9,188.9 268.1,188.9 268.3,189.0 268.6,189.0 268.8,189.1 269.0,189.1 269.2,189.2 269.4,189.2 269.6,189.2 269.8,189.3 270.1,189.3 270.3,189.4 270.5,189.4 270.7,189.5 270.9,189.5 271.1,189.5 271.3,189.6 271.5,189.6 271.8,189.7 272.0,189.7 272.2,189.8 272.4,189.8 272.6,189.8 272.8,189.9 273.0,189.9 273.3,190.0 273.5,190.0 273.7,190.1 273.9,190.1 274.1,190.1 274.3,190.2 274.5,190.2 274.7,190.3 275.0,190.3 275.2,190.4 275.4,190.4 275.6,190.4 275.8,190.5 276.0,190.5 276.2,190.6 276.5,190.6 276.7,190.6 276.9,190.7 277.1,190.7 277.3,190.8 277.5,190.8 277.7,190.9 277.9,190.9 278.2,190.9 278.4,191.0 278.6,191.0 278.8,191.1 279.0,191.1 279.2,191.1 279.4,191.2 279.7,191.2 279.9,191.3 280.1,191.3 280.3,191.4 280.5,191.4 280.7,191.4 280.9,191.5 281.1,191.5 281.4,191.6 281.6,191.6 281.8,191.6 282.0,191.7\"/><text class=\"al\" x=\"213.7\" y=\"164.1\" text-anchor=\"middle\">y = −2ln(x + 3) + 1</text><circle class=\"pt\" cx=\"82.9\" cy=\"101.1\" r=\"3.2\"/><text class=\"lb\" x=\"89.9\" y=\"94.1\" text-anchor=\"start\">(−2, 1)</text><circle class=\"pt\" cx=\"131.8\" cy=\"144.7\" r=\"3.2\"/><text class=\"lb\" x=\"138.8\" y=\"137.7\" text-anchor=\"start\">(e − 3, −1)</text></svg></div><br>Inside x + 3 &gt; 0: domain (−3, ∞), vertical asymptote x = −3, range all real numbers.<br>Points: inside 1 at x = −2 gives (−2, 1); inside e at x = e − 3 gives (e − 3, −1).<br>Decreasing (a = −2 &lt; 0 flips it); unbounded.<br>End behaviour: x → −3<sup>+</sup>, h → ∞; x → ∞, h → −∞. Transformations: left 3, vertical stretch by 2, reflect in the x-axis, up 1.<br>y-intercept: h(0) = 1 − 2 ln 3 ≈ −1.197.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 3 · Growth or decay?</div><div class=\"exl\">y = 5(0.8)<sup>x</sup>: b = 0.8 &lt; 1, decay. &nbsp;y = 0.3(1.04)<sup>x</sup>: growth. &nbsp;y = 2e<sup>−x</sup> = 2(1/e)<sup>x</sup>: decay, since 1/e &lt; 1.</div></div><div class=\"keybox\"><b>⚠️ Common mistakes</b><ul style=\"margin:4px 0 0;padding-left:20px\"><li>Shifting the wrong way: x − 2 inside moves the graph <b>right</b> 2.</li><li>Giving a log function a horizontal asymptote, or an exponential a vertical one.</li><li>Writing the domain of ln(x − 1) as x ≥ 1. The inside must be strictly positive: x &gt; 1.</li><li>Forgetting that a vertical shift moves the horizontal asymptote (and the range) of an exponential.</li><li>Reading growth/decay from a instead of b in y = ab<sup>x</sup>.</li></ul></div><h4>Flash cards</h4><div class=\"flip-hint\">Tap a card to flip it.</div><div class=\"flips\"><div class=\"flipc\"><div class=\"ff\"><span>Asymptote of ln(x − 1) − 2</span></div><div class=\"fb\"><span>x = 1</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Asymptote of e<sup>x</sup> + 3</span></div><div class=\"fb\"><span>y = 3</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Domain of log<sub>6</sub>(x + 3)</span></div><div class=\"fb\"><span>(−3, ∞)</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Range of (1/3)<sup>x − 4</sup> + 3</span></div><div class=\"fb\"><span>(3, ∞)</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>y = 3<sup>x − 1</sup> + 4 vs 3<sup>x</sup></span></div><div class=\"fb\"><span>right 1, up 4</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Is e<sup>x</sup> growth or decay?</span></div><div class=\"fb\"><span>growth: e ≈ 2.718 &gt; 1</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Range of any log<sub>b</sub>(x − h) + k</span></div><div class=\"fb\"><span>all real numbers</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Bounded below?</span></div><div class=\"fb\"><span>an exponential with a &gt; 0: yes, by its asymptote</span></div></div></div><h4>Concept video</h4><div class=\"vid\" data-id=\"KoMiHOz28Yk\" data-t=\"How to Graph Logarithms (Logs) Using Transformations\" data-c=\"Mario's Math Tutoring\"></div><div class=\"hub-btns\" style=\"margin-top:12px\"><button class=\"hub-btn primary\" data-go=\"s3\">Practise 2.3 →</button></div></section><section class=\"note\" id=\"n4\" data-lo=\"2.4\"><h2><span class=\"lo-chip\" data-lo=\"2.4\">2.4</span>Growth, decay &amp; interest</h2><p class=\"lt\"><b>Learning target:</b> I can use y = ab<sup>t</sup>, A = P(1 + r/n)<sup>nt</sup>, A = Pe<sup>rt</sup> and y = ne<sup>kt</sup>, find k, rates, half-lives and doubling times, and solve for time with logs.</p><p class=\"lt\"><b>Source questions:</b> 12-8 Worksheet Q1–8 · Unit 2 Word Problems Q1</p><h4>Learning objectives</h4><ul style=\"list-style:none;padding-left:2px\"><li>✔ Choose the right model: percentage per period, compound, continuous, or y = ne^(kt).</li><li>✔ Find a rate or a constant k from two values.</li><li>✔ Use half-life and doubling time.</li><li>✔ Solve for time with logs and round to 3 d.p.</li></ul><p>When a quantity changes by the <b>same percentage</b> each period, it is exponential. Use the form that matches the wording, then solve for the unknown, using logs when it is in the exponent.</p><div class=\"keybox\"><b>Percentage per period</b> y = a(1 + r)<sup>t</sup> (growth) &nbsp;·&nbsp; y = a(1 − r)<sup>t</sup> (decay, e.g. depreciation \"at a fixed rate\")<br><b>Compound interest</b> A = P(1 + r/n)<sup>nt</sup> (n compoundings per year: 2 semiannually, 4 quarterly, 12 monthly)<br><b>Continuous interest</b> A = Pe<sup>rt</sup><br><b>Growth formula</b> y = ne<sup>kt</sup>: k &gt; 0 growth, k &lt; 0 decay; from two values, k = ln(later/earlier) / time<br><b>Doubling time</b> (continuous) t = ln 2 / k &nbsp;·&nbsp; <b>Half-life</b> h: k = −ln 2 / h, so y = n(1/2)<sup>t/h</sup></div><div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 230\" role=\"img\" aria-label=\"A growth curve rising and a decay curve falling toward zero\"><line class=\"tk\" x1=\"49.3\" y1=\"210.0\" x2=\"49.3\" y2=\"14.0\"/><line class=\"tk\" x1=\"95.8\" y1=\"210.0\" x2=\"95.8\" y2=\"14.0\"/><line class=\"tk\" x1=\"142.4\" y1=\"210.0\" x2=\"142.4\" y2=\"14.0\"/><line class=\"tk\" x1=\"188.9\" y1=\"210.0\" x2=\"188.9\" y2=\"14.0\"/><line class=\"tk\" x1=\"235.5\" y1=\"210.0\" x2=\"235.5\" y2=\"14.0\"/><line class=\"tk\" x1=\"282.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"193.7\" x2=\"282.0\" y2=\"193.7\"/><line class=\"tk\" x1=\"26.0\" y1=\"161.0\" x2=\"282.0\" y2=\"161.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"128.3\" x2=\"282.0\" y2=\"128.3\"/><line class=\"tk\" x1=\"26.0\" y1=\"95.7\" x2=\"282.0\" y2=\"95.7\"/><line class=\"tk\" x1=\"26.0\" y1=\"63.0\" x2=\"282.0\" y2=\"63.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"30.3\" x2=\"282.0\" y2=\"30.3\"/><line class=\"ln\" x1=\"26.0\" y1=\"193.7\" x2=\"282.0\" y2=\"193.7\"/><text class=\"lb\" x=\"278.0\" y=\"187.7\" text-anchor=\"end\">x</text><line class=\"ln\" x1=\"49.3\" y1=\"210.0\" x2=\"49.3\" y2=\"14.0\"/><text class=\"lb\" x=\"55.3\" y=\"24.0\" text-anchor=\"start\">y</text><text class=\"lb\" x=\"142.4\" y=\"207.7\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"235.5\" y=\"207.7\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"44.3\" y=\"132.3\" text-anchor=\"end\">2</text><text class=\"lb\" x=\"44.3\" y=\"67.0\" text-anchor=\"end\">4</text><polyline class=\"arm\" points=\"26.0,148.0 26.2,147.9 26.4,147.9 26.6,147.9 26.9,147.8 27.1,147.8 27.3,147.8 27.5,147.8 27.7,147.7 27.9,147.7 28.1,147.7 28.3,147.7 28.6,147.6 28.8,147.6 29.0,147.6 29.2,147.5 29.4,147.5 29.6,147.5 29.8,147.5 30.1,147.4 30.3,147.4 30.5,147.4 30.7,147.4 30.9,147.3 31.1,147.3 31.3,147.3 31.5,147.2 31.8,147.2 32.0,147.2 32.2,147.2 32.4,147.1 32.6,147.1 32.8,147.1 33.0,147.0 33.3,147.0 33.5,147.0 33.7,147.0 33.9,146.9 34.1,146.9 34.3,146.9 34.5,146.8 34.7,146.8 35.0,146.8 35.2,146.7 35.4,146.7 35.6,146.7 35.8,146.7 36.0,146.6 36.2,146.6 36.5,146.6 36.7,146.5 36.9,146.5 37.1,146.5 37.3,146.5 37.5,146.4 37.7,146.4 37.9,146.4 38.2,146.3 38.4,146.3 38.6,146.3 38.8,146.2 39.0,146.2 39.2,146.2 39.4,146.1 39.7,146.1 39.9,146.1 40.1,146.1 40.3,146.0 40.5,146.0 40.7,146.0 40.9,145.9 41.1,145.9 41.4,145.9 41.6,145.8 41.8,145.8 42.0,145.8 42.2,145.7 42.4,145.7 42.6,145.7 42.9,145.6 43.1,145.6 43.3,145.6 43.5,145.6 43.7,145.5 43.9,145.5 44.1,145.5 44.3,145.4 44.6,145.4 44.8,145.4 45.0,145.3 45.2,145.3 45.4,145.3 45.6,145.2 45.8,145.2 46.1,145.2 46.3,145.1 46.5,145.1 46.7,145.1 46.9,145.0 47.1,145.0 47.3,145.0 47.5,144.9 47.8,144.9 48.0,144.9 48.2,144.8 48.4,144.8 48.6,144.8 48.8,144.7 49.0,144.7 49.3,144.7 49.5,144.6 49.7,144.6 49.9,144.6 50.1,144.5 50.3,144.5 50.5,144.5 50.7,144.4 51.0,144.4 51.2,144.4 51.4,144.3 51.6,144.3 51.8,144.3 52.0,144.2 52.2,144.2 52.5,144.2 52.7,144.1 52.9,144.1 53.1,144.1 53.3,144.0 53.5,144.0 53.7,143.9 53.9,143.9 54.2,143.9 54.4,143.8 54.6,143.8 54.8,143.8 55.0,143.7 55.2,143.7 55.4,143.7 55.7,143.6 55.9,143.6 56.1,143.6 56.3,143.5 56.5,143.5 56.7,143.4 56.9,143.4 57.1,143.4 57.4,143.3 57.6,143.3 57.8,143.3 58.0,143.2 58.2,143.2 58.4,143.2 58.6,143.1 58.9,143.1 59.1,143.0 59.3,143.0 59.5,143.0 59.7,142.9 59.9,142.9 60.1,142.9 60.3,142.8 60.6,142.8 60.8,142.7 61.0,142.7 61.2,142.7 61.4,142.6 61.6,142.6 61.8,142.6 62.1,142.5 62.3,142.5 62.5,142.4 62.7,142.4 62.9,142.4 63.1,142.3 63.3,142.3 63.5,142.2 63.8,142.2 64.0,142.2 64.2,142.1 64.4,142.1 64.6,142.1 64.8,142.0 65.0,142.0 65.3,141.9 65.5,141.9 65.7,141.9 65.9,141.8 66.1,141.8 66.3,141.7 66.5,141.7 66.7,141.7 67.0,141.6 67.2,141.6 67.4,141.5 67.6,141.5 67.8,141.5 68.0,141.4 68.2,141.4 68.5,141.3 68.7,141.3 68.9,141.3 69.1,141.2 69.3,141.2 69.5,141.1 69.7,141.1 69.9,141.1 70.2,141.0 70.4,141.0 70.6,140.9 70.8,140.9 71.0,140.8 71.2,140.8 71.4,140.8 71.7,140.7 71.9,140.7 72.1,140.6 72.3,140.6 72.5,140.6 72.7,140.5 72.9,140.5 73.1,140.4 73.4,140.4 73.6,140.3 73.8,140.3 74.0,140.3 74.2,140.2 74.4,140.2 74.6,140.1 74.9,140.1 75.1,140.0 75.3,140.0 75.5,140.0 75.7,139.9 75.9,139.9 76.1,139.8 76.3,139.8 76.6,139.7 76.8,139.7 77.0,139.6 77.2,139.6 77.4,139.6 77.6,139.5 77.8,139.5 78.1,139.4 78.3,139.4 78.5,139.3 78.7,139.3 78.9,139.2 79.1,139.2 79.3,139.2 79.5,139.1 79.8,139.1 80.0,139.0 80.2,139.0 80.4,138.9 80.6,138.9 80.8,138.8 81.0,138.8 81.3,138.7 81.5,138.7 81.7,138.7 81.9,138.6 82.1,138.6 82.3,138.5 82.5,138.5 82.7,138.4 83.0,138.4 83.2,138.3 83.4,138.3 83.6,138.2 83.8,138.2 84.0,138.1 84.2,138.1 84.5,138.0 84.7,138.0 84.9,138.0 85.1,137.9 85.3,137.9 85.5,137.8 85.7,137.8 85.9,137.7 86.2,137.7 86.4,137.6 86.6,137.6 86.8,137.5 87.0,137.5 87.2,137.4 87.4,137.4 87.7,137.3 87.9,137.3 88.1,137.2 88.3,137.2 88.5,137.1 88.7,137.1 88.9,137.0 89.1,137.0 89.4,136.9 89.6,136.9 89.8,136.8 90.0,136.8 90.2,136.7 90.4,136.7 90.6,136.6 90.9,136.6 91.1,136.5 91.3,136.5 91.5,136.4 91.7,136.4 91.9,136.3 92.1,136.3 92.3,136.2 92.6,136.2 92.8,136.1 93.0,136.1 93.2,136.0 93.4,136.0 93.6,135.9 93.8,135.9 94.1,135.8 94.3,135.8 94.5,135.7 94.7,135.7 94.9,135.6 95.1,135.6 95.3,135.5 95.5,135.5 95.8,135.4 96.0,135.3 96.2,135.3 96.4,135.2 96.6,135.2 96.8,135.1 97.0,135.1 97.3,135.0 97.5,135.0 97.7,134.9 97.9,134.9 98.1,134.8 98.3,134.8 98.5,134.7 98.7,134.6 99.0,134.6 99.2,134.5 99.4,134.5 99.6,134.4 99.8,134.4 100.0,134.3 100.2,134.3 100.5,134.2 100.7,134.2 100.9,134.1 101.1,134.0 101.3,134.0 101.5,133.9 101.7,133.9 101.9,133.8 102.2,133.8 102.4,133.7 102.6,133.7 102.8,133.6 103.0,133.5 103.2,133.5 103.4,133.4 103.7,133.4 103.9,133.3 104.1,133.3 104.3,133.2 104.5,133.1 104.7,133.1 104.9,133.0 105.1,133.0 105.4,132.9 105.6,132.9 105.8,132.8 106.0,132.7 106.2,132.7 106.4,132.6 106.6,132.6 106.9,132.5 107.1,132.4 107.3,132.4 107.5,132.3 107.7,132.3 107.9,132.2 108.1,132.1 108.3,132.1 108.6,132.0 108.8,132.0 109.0,131.9 109.2,131.8 109.4,131.8 109.6,131.7 109.8,131.7 110.1,131.6 110.3,131.5 110.5,131.5 110.7,131.4 110.9,131.4 111.1,131.3 111.3,131.2 111.5,131.2 111.8,131.1 112.0,131.1 112.2,131.0 112.4,130.9 112.6,130.9 112.8,130.8 113.0,130.7 113.3,130.7 113.5,130.6 113.7,130.6 113.9,130.5 114.1,130.4 114.3,130.4 114.5,130.3 114.7,130.2 115.0,130.2 115.2,130.1 115.4,130.0 115.6,130.0 115.8,129.9 116.0,129.9 116.2,129.8 116.5,129.7 116.7,129.7 116.9,129.6 117.1,129.5 117.3,129.5 117.5,129.4 117.7,129.3 117.9,129.3 118.2,129.2 118.4,129.1 118.6,129.1 118.8,129.0 119.0,128.9 119.2,128.9 119.4,128.8 119.7,128.7 119.9,128.7 120.1,128.6 120.3,128.5 120.5,128.5 120.7,128.4 120.9,128.3 121.1,128.3 121.4,128.2 121.6,128.1 121.8,128.1 122.0,128.0 122.2,127.9 122.4,127.9 122.6,127.8 122.9,127.7 123.1,127.7 123.3,127.6 123.5,127.5 123.7,127.5 123.9,127.4 124.1,127.3 124.3,127.2 124.6,127.2 124.8,127.1 125.0,127.0 125.2,127.0 125.4,126.9 125.6,126.8 125.8,126.8 126.1,126.7 126.3,126.6 126.5,126.5 126.7,126.5 126.9,126.4 127.1,126.3 127.3,126.3 127.5,126.2 127.8,126.1 128.0,126.0 128.2,126.0 128.4,125.9 128.6,125.8 128.8,125.8 129.0,125.7 129.3,125.6 129.5,125.5 129.7,125.5 129.9,125.4 130.1,125.3 130.3,125.2 130.5,125.2 130.7,125.1 131.0,125.0 131.2,124.9 131.4,124.9 131.6,124.8 131.8,124.7 132.0,124.6 132.2,124.6 132.5,124.5 132.7,124.4 132.9,124.3 133.1,124.3 133.3,124.2 133.5,124.1 133.7,124.0 133.9,124.0 134.2,123.9 134.4,123.8 134.6,123.7 134.8,123.7 135.0,123.6 135.2,123.5 135.4,123.4 135.7,123.3 135.9,123.3 136.1,123.2 136.3,123.1 136.5,123.0 136.7,123.0 136.9,122.9 137.1,122.8 137.4,122.7 137.6,122.6 137.8,122.6 138.0,122.5 138.2,122.4 138.4,122.3 138.6,122.2 138.9,122.2 139.1,122.1 139.3,122.0 139.5,121.9 139.7,121.8 139.9,121.8 140.1,121.7 140.3,121.6 140.6,121.5 140.8,121.4 141.0,121.4 141.2,121.3 141.4,121.2 141.6,121.1 141.8,121.0 142.1,120.9 142.3,120.9 142.5,120.8 142.7,120.7 142.9,120.6 143.1,120.5 143.3,120.4 143.5,120.4 143.8,120.3 144.0,120.2 144.2,120.1 144.4,120.0 144.6,119.9 144.8,119.9 145.0,119.8 145.3,119.7 145.5,119.6 145.7,119.5 145.9,119.4 146.1,119.3 146.3,119.3 146.5,119.2 146.7,119.1 147.0,119.0 147.2,118.9 147.4,118.8 147.6,118.7 147.8,118.7 148.0,118.6 148.2,118.5 148.5,118.4 148.7,118.3 148.9,118.2 149.1,118.1 149.3,118.0 149.5,117.9 149.7,117.9 149.9,117.8 150.2,117.7 150.4,117.6 150.6,117.5 150.8,117.4 151.0,117.3 151.2,117.2 151.4,117.1 151.7,117.1 151.9,117.0 152.1,116.9 152.3,116.8 152.5,116.7 152.7,116.6 152.9,116.5 153.1,116.4 153.4,116.3 153.6,116.2 153.8,116.1 154.0,116.0 154.2,116.0 154.4,115.9 154.6,115.8 154.9,115.7 155.1,115.6 155.3,115.5 155.5,115.4 155.7,115.3 155.9,115.2 156.1,115.1 156.3,115.0 156.6,114.9 156.8,114.8 157.0,114.7 157.2,114.6 157.4,114.5 157.6,114.4 157.8,114.3 158.1,114.2 158.3,114.1 158.5,114.1 158.7,114.0 158.9,113.9 159.1,113.8 159.3,113.7 159.5,113.6 159.8,113.5 160.0,113.4 160.2,113.3 160.4,113.2 160.6,113.1 160.8,113.0 161.0,112.9 161.3,112.8 161.5,112.7 161.7,112.6 161.9,112.5 162.1,112.4 162.3,112.3 162.5,112.2 162.7,112.1 163.0,112.0 163.2,111.9 163.4,111.8 163.6,111.7 163.8,111.6 164.0,111.5 164.2,111.4 164.5,111.3 164.7,111.2 164.9,111.1 165.1,111.0 165.3,110.8 165.5,110.7 165.7,110.6 165.9,110.5 166.2,110.4 166.4,110.3 166.6,110.2 166.8,110.1 167.0,110.0 167.2,109.9 167.4,109.8 167.7,109.7 167.9,109.6 168.1,109.5 168.3,109.4 168.5,109.3 168.7,109.2 168.9,109.1 169.1,109.0 169.4,108.8 169.6,108.7 169.8,108.6 170.0,108.5 170.2,108.4 170.4,108.3 170.6,108.2 170.9,108.1 171.1,108.0 171.3,107.9 171.5,107.8 171.7,107.6 171.9,107.5 172.1,107.4 172.3,107.3 172.6,107.2 172.8,107.1 173.0,107.0 173.2,106.9 173.4,106.8 173.6,106.6 173.8,106.5 174.1,106.4 174.3,106.3 174.5,106.2 174.7,106.1 174.9,106.0 175.1,105.9 175.3,105.7 175.5,105.6 175.8,105.5 176.0,105.4 176.2,105.3 176.4,105.2 176.6,105.1 176.8,104.9 177.0,104.8 177.3,104.7 177.5,104.6 177.7,104.5 177.9,104.4 178.1,104.2 178.3,104.1 178.5,104.0 178.7,103.9 179.0,103.8 179.2,103.7 179.4,103.5 179.6,103.4 179.8,103.3 180.0,103.2 180.2,103.1 180.5,102.9 180.7,102.8 180.9,102.7 181.1,102.6 181.3,102.5 181.5,102.3 181.7,102.2 181.9,102.1 182.2,102.0 182.4,101.9 182.6,101.7 182.8,101.6 183.0,101.5 183.2,101.4 183.4,101.2 183.7,101.1 183.9,101.0 184.1,100.9 184.3,100.7 184.5,100.6 184.7,100.5 184.9,100.4 185.1,100.2 185.4,100.1 185.6,100.0 185.8,99.9 186.0,99.7 186.2,99.6 186.4,99.5 186.6,99.4 186.9,99.2 187.1,99.1 187.3,99.0 187.5,98.9 187.7,98.7 187.9,98.6 188.1,98.5 188.3,98.3 188.6,98.2 188.8,98.1 189.0,97.9 189.2,97.8 189.4,97.7 189.6,97.6 189.8,97.4 190.1,97.3 190.3,97.2 190.5,97.0 190.7,96.9 190.9,96.8 191.1,96.6 191.3,96.5 191.5,96.4 191.8,96.2 192.0,96.1 192.2,96.0 192.4,95.8 192.6,95.7 192.8,95.6 193.0,95.4 193.3,95.3 193.5,95.2 193.7,95.0 193.9,94.9 194.1,94.7 194.3,94.6 194.5,94.5 194.7,94.3 195.0,94.2 195.2,94.1 195.4,93.9 195.6,93.8 195.8,93.6 196.0,93.5 196.2,93.4 196.5,93.2 196.7,93.1 196.9,92.9 197.1,92.8 197.3,92.7 197.5,92.5 197.7,92.4 197.9,92.2 198.2,92.1 198.4,92.0 198.6,91.8 198.8,91.7 199.0,91.5 199.2,91.4 199.4,91.2 199.7,91.1 199.9,91.0 200.1,90.8 200.3,90.7 200.5,90.5 200.7,90.4 200.9,90.2 201.1,90.1 201.4,89.9 201.6,89.8 201.8,89.6 202.0,89.5 202.2,89.3 202.4,89.2 202.6,89.1 202.9,88.9 203.1,88.8 203.3,88.6 203.5,88.5 203.7,88.3 203.9,88.2 204.1,88.0 204.3,87.9 204.6,87.7 204.8,87.6 205.0,87.4 205.2,87.2 205.4,87.1 205.6,86.9 205.8,86.8 206.1,86.6 206.3,86.5 206.5,86.3 206.7,86.2 206.9,86.0 207.1,85.9 207.3,85.7 207.5,85.6 207.8,85.4 208.0,85.2 208.2,85.1 208.4,84.9 208.6,84.8 208.8,84.6 209.0,84.5 209.3,84.3 209.5,84.1 209.7,84.0 209.9,83.8 210.1,83.7 210.3,83.5 210.5,83.3 210.7,83.2 211.0,83.0 211.2,82.9 211.4,82.7 211.6,82.5 211.8,82.4 212.0,82.2 212.2,82.1 212.5,81.9 212.7,81.7 212.9,81.6 213.1,81.4 213.3,81.2 213.5,81.1 213.7,80.9 213.9,80.7 214.2,80.6 214.4,80.4 214.6,80.2 214.8,80.1 215.0,79.9 215.2,79.7 215.4,79.6 215.7,79.4 215.9,79.2 216.1,79.1 216.3,78.9 216.5,78.7 216.7,78.6 216.9,78.4 217.1,78.2 217.4,78.0 217.6,77.9 217.8,77.7 218.0,77.5 218.2,77.4 218.4,77.2 218.6,77.0 218.9,76.8 219.1,76.7 219.3,76.5 219.5,76.3 219.7,76.1 219.9,76.0 220.1,75.8 220.3,75.6 220.6,75.4 220.8,75.3 221.0,75.1 221.2,74.9 221.4,74.7 221.6,74.6 221.8,74.4 222.1,74.2 222.3,74.0 222.5,73.8 222.7,73.7 222.9,73.5 223.1,73.3 223.3,73.1 223.5,72.9 223.8,72.8 224.0,72.6 224.2,72.4 224.4,72.2 224.6,72.0 224.8,71.8 225.0,71.7 225.3,71.5 225.5,71.3 225.7,71.1 225.9,70.9 226.1,70.7 226.3,70.5 226.5,70.4 226.7,70.2 227.0,70.0 227.2,69.8 227.4,69.6 227.6,69.4 227.8,69.2 228.0,69.0 228.2,68.8 228.5,68.7 228.7,68.5 228.9,68.3 229.1,68.1 229.3,67.9 229.5,67.7 229.7,67.5 229.9,67.3 230.2,67.1 230.4,66.9 230.6,66.7 230.8,66.5 231.0,66.3 231.2,66.1 231.4,66.0 231.7,65.8 231.9,65.6 232.1,65.4 232.3,65.2 232.5,65.0 232.7,64.8 232.9,64.6 233.1,64.4 233.4,64.2 233.6,64.0 233.8,63.8 234.0,63.6 234.2,63.4 234.4,63.2 234.6,63.0 234.9,62.8 235.1,62.6 235.3,62.4 235.5,62.2 235.7,61.9 235.9,61.7 236.1,61.5 236.3,61.3 236.6,61.1 236.8,60.9 237.0,60.7 237.2,60.5 237.4,60.3 237.6,60.1 237.8,59.9 238.1,59.7 238.3,59.5 238.5,59.3 238.7,59.0 238.9,58.8 239.1,58.6 239.3,58.4 239.5,58.2 239.8,58.0 240.0,57.8 240.2,57.6 240.4,57.3 240.6,57.1 240.8,56.9 241.0,56.7 241.3,56.5 241.5,56.3 241.7,56.1 241.9,55.8 242.1,55.6 242.3,55.4 242.5,55.2 242.7,55.0 243.0,54.8 243.2,54.5 243.4,54.3 243.6,54.1 243.8,53.9 244.0,53.7 244.2,53.4 244.5,53.2 244.7,53.0 244.9,52.8 245.1,52.5 245.3,52.3 245.5,52.1 245.7,51.9 245.9,51.6 246.2,51.4 246.4,51.2 246.6,51.0 246.8,50.7 247.0,50.5 247.2,50.3 247.4,50.0 247.7,49.8 247.9,49.6 248.1,49.4 248.3,49.1 248.5,48.9 248.7,48.7 248.9,48.4 249.1,48.2 249.4,48.0 249.6,47.7 249.8,47.5 250.0,47.3 250.2,47.0 250.4,46.8 250.6,46.6 250.9,46.3 251.1,46.1 251.3,45.9 251.5,45.6 251.7,45.4 251.9,45.1 252.1,44.9 252.3,44.7 252.6,44.4 252.8,44.2 253.0,43.9 253.2,43.7 253.4,43.5 253.6,43.2 253.8,43.0 254.1,42.7 254.3,42.5 254.5,42.2 254.7,42.0 254.9,41.7 255.1,41.5 255.3,41.3 255.5,41.0 255.8,40.8 256.0,40.5 256.2,40.3 256.4,40.0 256.6,39.8 256.8,39.5 257.0,39.3 257.3,39.0 257.5,38.8 257.7,38.5 257.9,38.3 258.1,38.0 258.3,37.7 258.5,37.5 258.7,37.2 259.0,37.0 259.2,36.7 259.4,36.5 259.6,36.2 259.8,36.0 260.0,35.7 260.2,35.4 260.5,35.2 260.7,34.9 260.9,34.7 261.1,34.4 261.3,34.1 261.5,33.9 261.7,33.6 261.9,33.3 262.2,33.1 262.4,32.8 262.6,32.6 262.8,32.3 263.0,32.0 263.2,31.8 263.4,31.5 263.7,31.2 263.9,31.0 264.1,30.7 264.3,30.4 264.5,30.1 264.7,29.9 264.9,29.6 265.1,29.3 265.4,29.1 265.6,28.8 265.8,28.5 266.0,28.2 266.2,28.0 266.4,27.7 266.6,27.4 266.9,27.1 267.1,26.9 267.3,26.6 267.5,26.3 267.7,26.0 267.9,25.8 268.1,25.5 268.3,25.2 268.6,24.9 268.8,24.6 269.0,24.4 269.2,24.1 269.4,23.8 269.6,23.5 269.8,23.2 270.1,22.9 270.3,22.7 270.5,22.4 270.7,22.1 270.9,21.8 271.1,21.5 271.3,21.2 271.5,20.9 271.8,20.6 272.0,20.4 272.2,20.1 272.4,19.8 272.6,19.5 272.8,19.2 273.0,18.9 273.3,18.6 273.5,18.3 273.7,18.0 273.9,17.7 274.1,17.4 274.3,17.1 274.5,16.8 274.7,16.5 275.0,16.2 275.2,15.9 275.4,15.6 275.6,15.3 275.8,15.0 276.0,14.7 276.2,14.4 276.5,14.1 276.7,14.0 276.9,14.0 277.1,14.0 277.3,14.0 277.5,14.0 277.7,14.0 277.9,14.0 278.2,14.0 278.4,14.0 278.6,14.0 278.8,14.0 279.0,14.0 279.2,14.0 279.4,14.0 279.7,14.0 279.9,14.0 280.1,14.0 280.3,14.0 280.5,14.0 280.7,14.0 280.9,14.0 281.1,14.0 281.4,14.0 281.6,14.0 281.8,14.0 282.0,14.0\"/><text class=\"al\" x=\"170.3\" y=\"98.4\" text-anchor=\"middle\">growth: k > 0</text><polyline class=\"arm\" points=\"26.0,17.3 26.2,17.8 26.4,18.3 26.6,18.7 26.9,19.2 27.1,19.7 27.3,20.2 27.5,20.6 27.7,21.1 27.9,21.6 28.1,22.1 28.3,22.5 28.6,23.0 28.8,23.5 29.0,23.9 29.2,24.4 29.4,24.9 29.6,25.3 29.8,25.8 30.1,26.3 30.3,26.7 30.5,27.2 30.7,27.6 30.9,28.1 31.1,28.6 31.3,29.0 31.5,29.5 31.8,29.9 32.0,30.4 32.2,30.8 32.4,31.3 32.6,31.7 32.8,32.1 33.0,32.6 33.3,33.0 33.5,33.5 33.7,33.9 33.9,34.3 34.1,34.8 34.3,35.2 34.5,35.7 34.7,36.1 35.0,36.5 35.2,37.0 35.4,37.4 35.6,37.8 35.8,38.2 36.0,38.7 36.2,39.1 36.5,39.5 36.7,39.9 36.9,40.4 37.1,40.8 37.3,41.2 37.5,41.6 37.7,42.0 37.9,42.5 38.2,42.9 38.4,43.3 38.6,43.7 38.8,44.1 39.0,44.5 39.2,44.9 39.4,45.3 39.7,45.7 39.9,46.2 40.1,46.6 40.3,47.0 40.5,47.4 40.7,47.8 40.9,48.2 41.1,48.6 41.4,49.0 41.6,49.4 41.8,49.8 42.0,50.2 42.2,50.6 42.4,50.9 42.6,51.3 42.9,51.7 43.1,52.1 43.3,52.5 43.5,52.9 43.7,53.3 43.9,53.7 44.1,54.1 44.3,54.4 44.6,54.8 44.8,55.2 45.0,55.6 45.2,56.0 45.4,56.3 45.6,56.7 45.8,57.1 46.1,57.5 46.3,57.8 46.5,58.2 46.7,58.6 46.9,59.0 47.1,59.3 47.3,59.7 47.5,60.1 47.8,60.4 48.0,60.8 48.2,61.2 48.4,61.5 48.6,61.9 48.8,62.2 49.0,62.6 49.3,63.0 49.5,63.3 49.7,63.7 49.9,64.0 50.1,64.4 50.3,64.8 50.5,65.1 50.7,65.5 51.0,65.8 51.2,66.2 51.4,66.5 51.6,66.9 51.8,67.2 52.0,67.6 52.2,67.9 52.5,68.2 52.7,68.6 52.9,68.9 53.1,69.3 53.3,69.6 53.5,70.0 53.7,70.3 53.9,70.6 54.2,71.0 54.4,71.3 54.6,71.7 54.8,72.0 55.0,72.3 55.2,72.7 55.4,73.0 55.7,73.3 55.9,73.6 56.1,74.0 56.3,74.3 56.5,74.6 56.7,75.0 56.9,75.3 57.1,75.6 57.4,75.9 57.6,76.3 57.8,76.6 58.0,76.9 58.2,77.2 58.4,77.5 58.6,77.9 58.9,78.2 59.1,78.5 59.3,78.8 59.5,79.1 59.7,79.4 59.9,79.8 60.1,80.1 60.3,80.4 60.6,80.7 60.8,81.0 61.0,81.3 61.2,81.6 61.4,81.9 61.6,82.2 61.8,82.5 62.1,82.8 62.3,83.2 62.5,83.5 62.7,83.8 62.9,84.1 63.1,84.4 63.3,84.7 63.5,85.0 63.8,85.3 64.0,85.6 64.2,85.9 64.4,86.1 64.6,86.4 64.8,86.7 65.0,87.0 65.3,87.3 65.5,87.6 65.7,87.9 65.9,88.2 66.1,88.5 66.3,88.8 66.5,89.1 66.7,89.4 67.0,89.6 67.2,89.9 67.4,90.2 67.6,90.5 67.8,90.8 68.0,91.1 68.2,91.3 68.5,91.6 68.7,91.9 68.9,92.2 69.1,92.5 69.3,92.7 69.5,93.0 69.7,93.3 69.9,93.6 70.2,93.8 70.4,94.1 70.6,94.4 70.8,94.7 71.0,94.9 71.2,95.2 71.4,95.5 71.7,95.7 71.9,96.0 72.1,96.3 72.3,96.6 72.5,96.8 72.7,97.1 72.9,97.3 73.1,97.6 73.4,97.9 73.6,98.1 73.8,98.4 74.0,98.7 74.2,98.9 74.4,99.2 74.6,99.4 74.9,99.7 75.1,100.0 75.3,100.2 75.5,100.5 75.7,100.7 75.9,101.0 76.1,101.2 76.3,101.5 76.6,101.7 76.8,102.0 77.0,102.3 77.2,102.5 77.4,102.8 77.6,103.0 77.8,103.3 78.1,103.5 78.3,103.7 78.5,104.0 78.7,104.2 78.9,104.5 79.1,104.7 79.3,105.0 79.5,105.2 79.8,105.5 80.0,105.7 80.2,105.9 80.4,106.2 80.6,106.4 80.8,106.7 81.0,106.9 81.3,107.1 81.5,107.4 81.7,107.6 81.9,107.9 82.1,108.1 82.3,108.3 82.5,108.6 82.7,108.8 83.0,109.0 83.2,109.3 83.4,109.5 83.6,109.7 83.8,110.0 84.0,110.2 84.2,110.4 84.5,110.6 84.7,110.9 84.9,111.1 85.1,111.3 85.3,111.5 85.5,111.8 85.7,112.0 85.9,112.2 86.2,112.4 86.4,112.7 86.6,112.9 86.8,113.1 87.0,113.3 87.2,113.6 87.4,113.8 87.7,114.0 87.9,114.2 88.1,114.4 88.3,114.7 88.5,114.9 88.7,115.1 88.9,115.3 89.1,115.5 89.4,115.7 89.6,115.9 89.8,116.2 90.0,116.4 90.2,116.6 90.4,116.8 90.6,117.0 90.9,117.2 91.1,117.4 91.3,117.6 91.5,117.8 91.7,118.1 91.9,118.3 92.1,118.5 92.3,118.7 92.6,118.9 92.8,119.1 93.0,119.3 93.2,119.5 93.4,119.7 93.6,119.9 93.8,120.1 94.1,120.3 94.3,120.5 94.5,120.7 94.7,120.9 94.9,121.1 95.1,121.3 95.3,121.5 95.5,121.7 95.8,121.9 96.0,122.1 96.2,122.3 96.4,122.5 96.6,122.7 96.8,122.9 97.0,123.1 97.3,123.3 97.5,123.5 97.7,123.7 97.9,123.8 98.1,124.0 98.3,124.2 98.5,124.4 98.7,124.6 99.0,124.8 99.2,125.0 99.4,125.2 99.6,125.4 99.8,125.6 100.0,125.7 100.2,125.9 100.5,126.1 100.7,126.3 100.9,126.5 101.1,126.7 101.3,126.9 101.5,127.0 101.7,127.2 101.9,127.4 102.2,127.6 102.4,127.8 102.6,127.9 102.8,128.1 103.0,128.3 103.2,128.5 103.4,128.7 103.7,128.8 103.9,129.0 104.1,129.2 104.3,129.4 104.5,129.6 104.7,129.7 104.9,129.9 105.1,130.1 105.4,130.3 105.6,130.4 105.8,130.6 106.0,130.8 106.2,130.9 106.4,131.1 106.6,131.3 106.9,131.5 107.1,131.6 107.3,131.8 107.5,132.0 107.7,132.1 107.9,132.3 108.1,132.5 108.3,132.6 108.6,132.8 108.8,133.0 109.0,133.2 109.2,133.3 109.4,133.5 109.6,133.6 109.8,133.8 110.1,134.0 110.3,134.1 110.5,134.3 110.7,134.5 110.9,134.6 111.1,134.8 111.3,135.0 111.5,135.1 111.8,135.3 112.0,135.4 112.2,135.6 112.4,135.8 112.6,135.9 112.8,136.1 113.0,136.2 113.3,136.4 113.5,136.5 113.7,136.7 113.9,136.9 114.1,137.0 114.3,137.2 114.5,137.3 114.7,137.5 115.0,137.6 115.2,137.8 115.4,137.9 115.6,138.1 115.8,138.2 116.0,138.4 116.2,138.6 116.5,138.7 116.7,138.9 116.9,139.0 117.1,139.2 117.3,139.3 117.5,139.5 117.7,139.6 117.9,139.8 118.2,139.9 118.4,140.0 118.6,140.2 118.8,140.3 119.0,140.5 119.2,140.6 119.4,140.8 119.7,140.9 119.9,141.1 120.1,141.2 120.3,141.4 120.5,141.5 120.7,141.6 120.9,141.8 121.1,141.9 121.4,142.1 121.6,142.2 121.8,142.4 122.0,142.5 122.2,142.6 122.4,142.8 122.6,142.9 122.9,143.1 123.1,143.2 123.3,143.3 123.5,143.5 123.7,143.6 123.9,143.7 124.1,143.9 124.3,144.0 124.6,144.2 124.8,144.3 125.0,144.4 125.2,144.6 125.4,144.7 125.6,144.8 125.8,145.0 126.1,145.1 126.3,145.2 126.5,145.4 126.7,145.5 126.9,145.6 127.1,145.8 127.3,145.9 127.5,146.0 127.8,146.2 128.0,146.3 128.2,146.4 128.4,146.5 128.6,146.7 128.8,146.8 129.0,146.9 129.3,147.1 129.5,147.2 129.7,147.3 129.9,147.4 130.1,147.6 130.3,147.7 130.5,147.8 130.7,148.0 131.0,148.1 131.2,148.2 131.4,148.3 131.6,148.5 131.8,148.6 132.0,148.7 132.2,148.8 132.5,148.9 132.7,149.1 132.9,149.2 133.1,149.3 133.3,149.4 133.5,149.6 133.7,149.7 133.9,149.8 134.2,149.9 134.4,150.0 134.6,150.2 134.8,150.3 135.0,150.4 135.2,150.5 135.4,150.6 135.7,150.8 135.9,150.9 136.1,151.0 136.3,151.1 136.5,151.2 136.7,151.3 136.9,151.5 137.1,151.6 137.4,151.7 137.6,151.8 137.8,151.9 138.0,152.0 138.2,152.1 138.4,152.3 138.6,152.4 138.9,152.5 139.1,152.6 139.3,152.7 139.5,152.8 139.7,152.9 139.9,153.1 140.1,153.2 140.3,153.3 140.6,153.4 140.8,153.5 141.0,153.6 141.2,153.7 141.4,153.8 141.6,153.9 141.8,154.0 142.1,154.2 142.3,154.3 142.5,154.4 142.7,154.5 142.9,154.6 143.1,154.7 143.3,154.8 143.5,154.9 143.8,155.0 144.0,155.1 144.2,155.2 144.4,155.3 144.6,155.4 144.8,155.5 145.0,155.6 145.3,155.7 145.5,155.9 145.7,156.0 145.9,156.1 146.1,156.2 146.3,156.3 146.5,156.4 146.7,156.5 147.0,156.6 147.2,156.7 147.4,156.8 147.6,156.9 147.8,157.0 148.0,157.1 148.2,157.2 148.5,157.3 148.7,157.4 148.9,157.5 149.1,157.6 149.3,157.7 149.5,157.8 149.7,157.9 149.9,158.0 150.2,158.1 150.4,158.2 150.6,158.3 150.8,158.4 151.0,158.5 151.2,158.6 151.4,158.7 151.7,158.8 151.9,158.8 152.1,158.9 152.3,159.0 152.5,159.1 152.7,159.2 152.9,159.3 153.1,159.4 153.4,159.5 153.6,159.6 153.8,159.7 154.0,159.8 154.2,159.9 154.4,160.0 154.6,160.1 154.9,160.2 155.1,160.3 155.3,160.3 155.5,160.4 155.7,160.5 155.9,160.6 156.1,160.7 156.3,160.8 156.6,160.9 156.8,161.0 157.0,161.1 157.2,161.2 157.4,161.3 157.6,161.3 157.8,161.4 158.1,161.5 158.3,161.6 158.5,161.7 158.7,161.8 158.9,161.9 159.1,162.0 159.3,162.0 159.5,162.1 159.8,162.2 160.0,162.3 160.2,162.4 160.4,162.5 160.6,162.6 160.8,162.6 161.0,162.7 161.3,162.8 161.5,162.9 161.7,163.0 161.9,163.1 162.1,163.2 162.3,163.2 162.5,163.3 162.7,163.4 163.0,163.5 163.2,163.6 163.4,163.7 163.6,163.7 163.8,163.8 164.0,163.9 164.2,164.0 164.5,164.1 164.7,164.1 164.9,164.2 165.1,164.3 165.3,164.4 165.5,164.5 165.7,164.5 165.9,164.6 166.2,164.7 166.4,164.8 166.6,164.9 166.8,164.9 167.0,165.0 167.2,165.1 167.4,165.2 167.7,165.3 167.9,165.3 168.1,165.4 168.3,165.5 168.5,165.6 168.7,165.6 168.9,165.7 169.1,165.8 169.4,165.9 169.6,166.0 169.8,166.0 170.0,166.1 170.2,166.2 170.4,166.3 170.6,166.3 170.9,166.4 171.1,166.5 171.3,166.6 171.5,166.6 171.7,166.7 171.9,166.8 172.1,166.9 172.3,166.9 172.6,167.0 172.8,167.1 173.0,167.1 173.2,167.2 173.4,167.3 173.6,167.4 173.8,167.4 174.1,167.5 174.3,167.6 174.5,167.7 174.7,167.7 174.9,167.8 175.1,167.9 175.3,167.9 175.5,168.0 175.8,168.1 176.0,168.1 176.2,168.2 176.4,168.3 176.6,168.4 176.8,168.4 177.0,168.5 177.3,168.6 177.5,168.6 177.7,168.7 177.9,168.8 178.1,168.8 178.3,168.9 178.5,169.0 178.7,169.0 179.0,169.1 179.2,169.2 179.4,169.2 179.6,169.3 179.8,169.4 180.0,169.4 180.2,169.5 180.5,169.6 180.7,169.6 180.9,169.7 181.1,169.8 181.3,169.8 181.5,169.9 181.7,170.0 181.9,170.0 182.2,170.1 182.4,170.2 182.6,170.2 182.8,170.3 183.0,170.4 183.2,170.4 183.4,170.5 183.7,170.6 183.9,170.6 184.1,170.7 184.3,170.7 184.5,170.8 184.7,170.9 184.9,170.9 185.1,171.0 185.4,171.1 185.6,171.1 185.8,171.2 186.0,171.2 186.2,171.3 186.4,171.4 186.6,171.4 186.9,171.5 187.1,171.5 187.3,171.6 187.5,171.7 187.7,171.7 187.9,171.8 188.1,171.9 188.3,171.9 188.6,172.0 188.8,172.0 189.0,172.1 189.2,172.1 189.4,172.2 189.6,172.3 189.8,172.3 190.1,172.4 190.3,172.4 190.5,172.5 190.7,172.6 190.9,172.6 191.1,172.7 191.3,172.7 191.5,172.8 191.8,172.8 192.0,172.9 192.2,173.0 192.4,173.0 192.6,173.1 192.8,173.1 193.0,173.2 193.3,173.2 193.5,173.3 193.7,173.4 193.9,173.4 194.1,173.5 194.3,173.5 194.5,173.6 194.7,173.6 195.0,173.7 195.2,173.7 195.4,173.8 195.6,173.9 195.8,173.9 196.0,174.0 196.2,174.0 196.5,174.1 196.7,174.1 196.9,174.2 197.1,174.2 197.3,174.3 197.5,174.3 197.7,174.4 197.9,174.4 198.2,174.5 198.4,174.5 198.6,174.6 198.8,174.7 199.0,174.7 199.2,174.8 199.4,174.8 199.7,174.9 199.9,174.9 200.1,175.0 200.3,175.0 200.5,175.1 200.7,175.1 200.9,175.2 201.1,175.2 201.4,175.3 201.6,175.3 201.8,175.4 202.0,175.4 202.2,175.5 202.4,175.5 202.6,175.6 202.9,175.6 203.1,175.7 203.3,175.7 203.5,175.8 203.7,175.8 203.9,175.9 204.1,175.9 204.3,176.0 204.6,176.0 204.8,176.1 205.0,176.1 205.2,176.2 205.4,176.2 205.6,176.3 205.8,176.3 206.1,176.4 206.3,176.4 206.5,176.4 206.7,176.5 206.9,176.5 207.1,176.6 207.3,176.6 207.5,176.7 207.8,176.7 208.0,176.8 208.2,176.8 208.4,176.9 208.6,176.9 208.8,177.0 209.0,177.0 209.3,177.1 209.5,177.1 209.7,177.1 209.9,177.2 210.1,177.2 210.3,177.3 210.5,177.3 210.7,177.4 211.0,177.4 211.2,177.5 211.4,177.5 211.6,177.5 211.8,177.6 212.0,177.6 212.2,177.7 212.5,177.7 212.7,177.8 212.9,177.8 213.1,177.9 213.3,177.9 213.5,177.9 213.7,178.0 213.9,178.0 214.2,178.1 214.4,178.1 214.6,178.2 214.8,178.2 215.0,178.2 215.2,178.3 215.4,178.3 215.7,178.4 215.9,178.4 216.1,178.4 216.3,178.5 216.5,178.5 216.7,178.6 216.9,178.6 217.1,178.7 217.4,178.7 217.6,178.7 217.8,178.8 218.0,178.8 218.2,178.9 218.4,178.9 218.6,178.9 218.9,179.0 219.1,179.0 219.3,179.1 219.5,179.1 219.7,179.1 219.9,179.2 220.1,179.2 220.3,179.3 220.6,179.3 220.8,179.3 221.0,179.4 221.2,179.4 221.4,179.5 221.6,179.5 221.8,179.5 222.1,179.6 222.3,179.6 222.5,179.7 222.7,179.7 222.9,179.7 223.1,179.8 223.3,179.8 223.5,179.8 223.8,179.9 224.0,179.9 224.2,180.0 224.4,180.0 224.6,180.0 224.8,180.1 225.0,180.1 225.3,180.1 225.5,180.2 225.7,180.2 225.9,180.3 226.1,180.3 226.3,180.3 226.5,180.4 226.7,180.4 227.0,180.4 227.2,180.5 227.4,180.5 227.6,180.5 227.8,180.6 228.0,180.6 228.2,180.7 228.5,180.7 228.7,180.7 228.9,180.8 229.1,180.8 229.3,180.8 229.5,180.9 229.7,180.9 229.9,180.9 230.2,181.0 230.4,181.0 230.6,181.0 230.8,181.1 231.0,181.1 231.2,181.1 231.4,181.2 231.7,181.2 231.9,181.3 232.1,181.3 232.3,181.3 232.5,181.4 232.7,181.4 232.9,181.4 233.1,181.5 233.4,181.5 233.6,181.5 233.8,181.6 234.0,181.6 234.2,181.6 234.4,181.7 234.6,181.7 234.9,181.7 235.1,181.8 235.3,181.8 235.5,181.8 235.7,181.9 235.9,181.9 236.1,181.9 236.3,181.9 236.6,182.0 236.8,182.0 237.0,182.0 237.2,182.1 237.4,182.1 237.6,182.1 237.8,182.2 238.1,182.2 238.3,182.2 238.5,182.3 238.7,182.3 238.9,182.3 239.1,182.4 239.3,182.4 239.5,182.4 239.8,182.5 240.0,182.5 240.2,182.5 240.4,182.5 240.6,182.6 240.8,182.6 241.0,182.6 241.3,182.7 241.5,182.7 241.7,182.7 241.9,182.8 242.1,182.8 242.3,182.8 242.5,182.8 242.7,182.9 243.0,182.9 243.2,182.9 243.4,183.0 243.6,183.0 243.8,183.0 244.0,183.1 244.2,183.1 244.5,183.1 244.7,183.1 244.9,183.2 245.1,183.2 245.3,183.2 245.5,183.3 245.7,183.3 245.9,183.3 246.2,183.3 246.4,183.4 246.6,183.4 246.8,183.4 247.0,183.5 247.2,183.5 247.4,183.5 247.7,183.5 247.9,183.6 248.1,183.6 248.3,183.6 248.5,183.6 248.7,183.7 248.9,183.7 249.1,183.7 249.4,183.8 249.6,183.8 249.8,183.8 250.0,183.8 250.2,183.9 250.4,183.9 250.6,183.9 250.9,183.9 251.1,184.0 251.3,184.0 251.5,184.0 251.7,184.1 251.9,184.1 252.1,184.1 252.3,184.1 252.6,184.2 252.8,184.2 253.0,184.2 253.2,184.2 253.4,184.3 253.6,184.3 253.8,184.3 254.1,184.3 254.3,184.4 254.5,184.4 254.7,184.4 254.9,184.4 255.1,184.5 255.3,184.5 255.5,184.5 255.8,184.5 256.0,184.6 256.2,184.6 256.4,184.6 256.6,184.6 256.8,184.7 257.0,184.7 257.3,184.7 257.5,184.7 257.7,184.8 257.9,184.8 258.1,184.8 258.3,184.8 258.5,184.9 258.7,184.9 259.0,184.9 259.2,184.9 259.4,185.0 259.6,185.0 259.8,185.0 260.0,185.0 260.2,185.1 260.5,185.1 260.7,185.1 260.9,185.1 261.1,185.1 261.3,185.2 261.5,185.2 261.7,185.2 261.9,185.2 262.2,185.3 262.4,185.3 262.6,185.3 262.8,185.3 263.0,185.4 263.2,185.4 263.4,185.4 263.7,185.4 263.9,185.4 264.1,185.5 264.3,185.5 264.5,185.5 264.7,185.5 264.9,185.6 265.1,185.6 265.4,185.6 265.6,185.6 265.8,185.6 266.0,185.7 266.2,185.7 266.4,185.7 266.6,185.7 266.9,185.8 267.1,185.8 267.3,185.8 267.5,185.8 267.7,185.8 267.9,185.9 268.1,185.9 268.3,185.9 268.6,185.9 268.8,186.0 269.0,186.0 269.2,186.0 269.4,186.0 269.6,186.0 269.8,186.1 270.1,186.1 270.3,186.1 270.5,186.1 270.7,186.1 270.9,186.2 271.1,186.2 271.3,186.2 271.5,186.2 271.8,186.2 272.0,186.3 272.2,186.3 272.4,186.3 272.6,186.3 272.8,186.3 273.0,186.4 273.3,186.4 273.5,186.4 273.7,186.4 273.9,186.4 274.1,186.5 274.3,186.5 274.5,186.5 274.7,186.5 275.0,186.5 275.2,186.6 275.4,186.6 275.6,186.6 275.8,186.6 276.0,186.6 276.2,186.7 276.5,186.7 276.7,186.7 276.9,186.7 277.1,186.7 277.3,186.8 277.5,186.8 277.7,186.8 277.9,186.8 278.2,186.8 278.4,186.8 278.6,186.9 278.8,186.9 279.0,186.9 279.2,186.9 279.4,186.9 279.7,187.0 279.9,187.0 280.1,187.0 280.3,187.0 280.5,187.0 280.7,187.1 280.9,187.1 281.1,187.1 281.4,187.1 281.6,187.1 281.8,187.1 282.0,187.2\"/><text class=\"al\" x=\"161.0\" y=\"178.7\" text-anchor=\"middle\">decay: k &lt; 0</text></svg></div><h4>Solving for time</h4><p>Divide by the starting amount first, so the power is alone: 500(1.03)<sup>2t</sup> = 1000 ⇒ (1.03)<sup>2t</sup> = 2. Then take ln of both sides and bring the exponent down: 2t ln 1.03 = ln 2.</p><div class=\"ex\"><div class=\"exh\">Worked example 1 · Compound interest</div><div class=\"exl\">$800 at 5% compounded quarterly. When is it worth $1200?<br>800(1 + 0.05/4)<sup>4t</sup> = 1200 ⇒ (1.0125)<sup>4t</sup> = 1.5<br>4t ln 1.0125 = ln 1.5 ⇒ t = ln 1.5 / (4 ln 1.0125) ≈ <b>8.160 years</b>.<br>Interest is paid each quarter, so the balance first passes $1200 at the next payment, after 8¼ years.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 2 · Half-life</div><div class=\"exl\">Carbon-14 has a half-life of 5730 years. What fraction is left after 2000 years?<br>k = −ln 2 / 5730 ≈ −0.000121.<br>Fraction left = e<sup>2000k</sup> = (1/2)<sup>2000/5730</sup> ≈ <b>0.785</b>, about 78.5%.</div></div><div class=\"ex\"><div class=\"exh\">Worked example 3 · Depreciation</div><div class=\"exl\">A $30 000 car loses 15% of its value each year. When is it worth half?<br>30 000(0.85)<sup>t</sup> = 15 000 ⇒ 0.85<sup>t</sup> = 0.5<br>t = ln 0.5 / ln 0.85 ≈ <b>4.265 years</b>. (The starting value cancels: halving takes the same time for any car losing 15% a year.)</div></div><div class=\"keybox\"><b>⚠️ Common mistakes</b><ul style=\"margin:4px 0 0;padding-left:20px\"><li>Using 6 instead of 0.06 for 6%.</li><li>Using r/n but forgetting nt in the exponent (or the other way round).</li><li>Writing 12% depreciation as 0.12<sup>t</sup> instead of (1 − 0.12)<sup>t</sup> = 0.88<sup>t</sup>.</li><li>Taking logs before dividing by the starting amount.</li><li>Rounding k early: keep the calculator value and round only the final answer to 3 d.p.</li></ul></div><h4>Flash cards</h4><div class=\"flip-hint\">Tap a card to flip it.</div><div class=\"flips\"><div class=\"flipc\"><div class=\"ff\"><span>Semiannually: n = ?</span></div><div class=\"fb\"><span>2</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Compounded continuously</span></div><div class=\"fb\"><span>A = Pe<sup>rt</sup></span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Lose 12% a year</span></div><div class=\"fb\"><span>multiply by 0.88 each year</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Doubling time at continuous rate k</span></div><div class=\"fb\"><span>ln 2 / k</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Half-life h ⇒ k</span></div><div class=\"fb\"><span>k = −ln 2 / h</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>k from 30 → 195 in 5 h</span></div><div class=\"fb\"><span>k = ln(6.5)/5</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Triple in t years (continuous)</span></div><div class=\"fb\"><span>r = ln 3 / t</span></div></div></div><h4>Concept video</h4><div class=\"vid\" data-id=\"dFsBfi9W7sQ\" data-t=\"Compounding Continuously Pert Formula\" data-c=\"Mario's Math Tutoring\"></div><div class=\"hub-btns\" style=\"margin-top:12px\"><button class=\"hub-btn primary\" data-go=\"s4\">Practise 2.4 →</button></div></section><section class=\"note\" id=\"n5\" data-lo=\"2.5\"><h2><span class=\"lo-chip\" data-lo=\"2.5\">2.5</span>Logistic models</h2><p class=\"lt\"><b>Learning target:</b> I can read the limit (carrying capacity) and initial value of P(t) = c/(1 + ae<sup>−bt</sup>), evaluate the model, and solve for the time to reach a value.</p><p class=\"lt\"><b>Source questions:</b> Unit 2 Word Problems Q2–3</p><h4>Learning objectives</h4><ul style=\"list-style:none;padding-left:2px\"><li>✔ Read the limit and the initial value of a logistic model.</li><li>✔ Evaluate the model at a given time, to 3 d.p.</li><li>✔ Solve for the time at which P reaches a value.</li><li>✔ Describe the S-shape: asymptote, fastest growth at c/2, boundedness.</li></ul><p>Exponential growth cannot go on for ever: food, space or customers run out. A <b>logistic model</b> starts like an exponential and then levels off at a <b>limit</b>, the <b>carrying capacity</b>.</p><div class=\"keybox\"><b>Logistic model</b> P(t) = c / (1 + ae<sup>−bt</sup>), with a, b, c &gt; 0<br><b>Limit (carrying capacity)</b> As t → ∞, e<sup>−bt</sup> → 0, so P → <b>c</b>. The line P = c is a horizontal asymptote.<br><b>Initial value</b> P(0) = c / (1 + a) &nbsp;·&nbsp; <b>Fastest growth</b> at P = c/2, when t = ln a / b<br><b>Solving P(t) = N</b> 1 + ae<sup>−bt</sup> = c/N ⇒ e<sup>−bt</sup> = (c/N − 1)/a ⇒ t = −ln((c/N − 1)/a) / b</div><div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 230\" role=\"img\" aria-label=\"S-shaped logistic curve rising from a small starting value toward the dashed line P = c, steepest at P = c over 2\"><line class=\"tk\" x1=\"41.1\" y1=\"210.0\" x2=\"41.1\" y2=\"14.0\"/><line class=\"tk\" x1=\"71.2\" y1=\"210.0\" x2=\"71.2\" y2=\"14.0\"/><line class=\"tk\" x1=\"101.3\" y1=\"210.0\" x2=\"101.3\" y2=\"14.0\"/><line class=\"tk\" x1=\"131.4\" y1=\"210.0\" x2=\"131.4\" y2=\"14.0\"/><line class=\"tk\" x1=\"161.5\" y1=\"210.0\" x2=\"161.5\" y2=\"14.0\"/><line class=\"tk\" x1=\"191.6\" y1=\"210.0\" x2=\"191.6\" y2=\"14.0\"/><line class=\"tk\" x1=\"221.8\" y1=\"210.0\" x2=\"221.8\" y2=\"14.0\"/><line class=\"tk\" x1=\"251.9\" y1=\"210.0\" x2=\"251.9\" y2=\"14.0\"/><line class=\"tk\" x1=\"282.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"194.9\" x2=\"282.0\" y2=\"194.9\"/><line class=\"tk\" x1=\"26.0\" y1=\"164.8\" x2=\"282.0\" y2=\"164.8\"/><line class=\"tk\" x1=\"26.0\" y1=\"134.6\" x2=\"282.0\" y2=\"134.6\"/><line class=\"tk\" x1=\"26.0\" y1=\"104.5\" x2=\"282.0\" y2=\"104.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"74.3\" x2=\"282.0\" y2=\"74.3\"/><line class=\"tk\" x1=\"26.0\" y1=\"44.2\" x2=\"282.0\" y2=\"44.2\"/><line class=\"tk\" x1=\"26.0\" y1=\"14.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"ln\" x1=\"26.0\" y1=\"194.9\" x2=\"282.0\" y2=\"194.9\"/><text class=\"lb\" x=\"278.0\" y=\"188.9\" text-anchor=\"end\">x</text><line class=\"ln\" x1=\"41.1\" y1=\"210.0\" x2=\"41.1\" y2=\"14.0\"/><text class=\"lb\" x=\"47.1\" y=\"24.0\" text-anchor=\"start\">y</text><text class=\"lb\" x=\"161.5\" y=\"208.9\" text-anchor=\"middle\">4</text><line class=\"ln hid\" x1=\"26.0\" y1=\"44.2\" x2=\"282.0\" y2=\"44.2\"/><text class=\"al\" x=\"29.0\" y=\"39.2\" text-anchor=\"start\">P = c</text><line class=\"ln hid\" x1=\"26.0\" y1=\"119.5\" x2=\"282.0\" y2=\"119.5\"/><text class=\"al\" x=\"29.0\" y=\"114.5\" text-anchor=\"start\">c/2</text><polyline class=\"arm\" points=\"26.0,190.0 26.2,190.0 26.4,190.0 26.6,189.9 26.9,189.9 27.1,189.9 27.3,189.8 27.5,189.8 27.7,189.8 27.9,189.7 28.1,189.7 28.3,189.7 28.6,189.7 28.8,189.6 29.0,189.6 29.2,189.6 29.4,189.5 29.6,189.5 29.8,189.5 30.1,189.4 30.3,189.4 30.5,189.4 30.7,189.3 30.9,189.3 31.1,189.2 31.3,189.2 31.5,189.2 31.8,189.1 32.0,189.1 32.2,189.1 32.4,189.0 32.6,189.0 32.8,189.0 33.0,188.9 33.3,188.9 33.5,188.9 33.7,188.8 33.9,188.8 34.1,188.7 34.3,188.7 34.5,188.7 34.7,188.6 35.0,188.6 35.2,188.5 35.4,188.5 35.6,188.5 35.8,188.4 36.0,188.4 36.2,188.4 36.5,188.3 36.7,188.3 36.9,188.2 37.1,188.2 37.3,188.1 37.5,188.1 37.7,188.1 37.9,188.0 38.2,188.0 38.4,187.9 38.6,187.9 38.8,187.9 39.0,187.8 39.2,187.8 39.4,187.7 39.7,187.7 39.9,187.6 40.1,187.6 40.3,187.5 40.5,187.5 40.7,187.5 40.9,187.4 41.1,187.4 41.4,187.3 41.6,187.3 41.8,187.2 42.0,187.2 42.2,187.1 42.4,187.1 42.6,187.0 42.9,187.0 43.1,186.9 43.3,186.9 43.5,186.8 43.7,186.8 43.9,186.7 44.1,186.7 44.3,186.6 44.6,186.6 44.8,186.5 45.0,186.5 45.2,186.4 45.4,186.4 45.6,186.3 45.8,186.3 46.1,186.2 46.3,186.2 46.5,186.1 46.7,186.1 46.9,186.0 47.1,186.0 47.3,185.9 47.5,185.9 47.8,185.8 48.0,185.8 48.2,185.7 48.4,185.6 48.6,185.6 48.8,185.5 49.0,185.5 49.3,185.4 49.5,185.4 49.7,185.3 49.9,185.3 50.1,185.2 50.3,185.1 50.5,185.1 50.7,185.0 51.0,185.0 51.2,184.9 51.4,184.8 51.6,184.8 51.8,184.7 52.0,184.7 52.2,184.6 52.5,184.5 52.7,184.5 52.9,184.4 53.1,184.4 53.3,184.3 53.5,184.2 53.7,184.2 53.9,184.1 54.2,184.0 54.4,184.0 54.6,183.9 54.8,183.8 55.0,183.8 55.2,183.7 55.4,183.6 55.7,183.6 55.9,183.5 56.1,183.4 56.3,183.4 56.5,183.3 56.7,183.2 56.9,183.2 57.1,183.1 57.4,183.0 57.6,183.0 57.8,182.9 58.0,182.8 58.2,182.7 58.4,182.7 58.6,182.6 58.9,182.5 59.1,182.5 59.3,182.4 59.5,182.3 59.7,182.2 59.9,182.2 60.1,182.1 60.3,182.0 60.6,181.9 60.8,181.9 61.0,181.8 61.2,181.7 61.4,181.6 61.6,181.6 61.8,181.5 62.1,181.4 62.3,181.3 62.5,181.2 62.7,181.2 62.9,181.1 63.1,181.0 63.3,180.9 63.5,180.8 63.8,180.8 64.0,180.7 64.2,180.6 64.4,180.5 64.6,180.4 64.8,180.3 65.0,180.3 65.3,180.2 65.5,180.1 65.7,180.0 65.9,179.9 66.1,179.8 66.3,179.7 66.5,179.7 66.7,179.6 67.0,179.5 67.2,179.4 67.4,179.3 67.6,179.2 67.8,179.1 68.0,179.0 68.2,178.9 68.5,178.8 68.7,178.8 68.9,178.7 69.1,178.6 69.3,178.5 69.5,178.4 69.7,178.3 69.9,178.2 70.2,178.1 70.4,178.0 70.6,177.9 70.8,177.8 71.0,177.7 71.2,177.6 71.4,177.5 71.7,177.4 71.9,177.3 72.1,177.2 72.3,177.1 72.5,177.0 72.7,176.9 72.9,176.8 73.1,176.7 73.4,176.6 73.6,176.5 73.8,176.4 74.0,176.3 74.2,176.2 74.4,176.1 74.6,176.0 74.9,175.9 75.1,175.8 75.3,175.7 75.5,175.6 75.7,175.5 75.9,175.4 76.1,175.2 76.3,175.1 76.6,175.0 76.8,174.9 77.0,174.8 77.2,174.7 77.4,174.6 77.6,174.5 77.8,174.4 78.1,174.2 78.3,174.1 78.5,174.0 78.7,173.9 78.9,173.8 79.1,173.7 79.3,173.5 79.5,173.4 79.8,173.3 80.0,173.2 80.2,173.1 80.4,173.0 80.6,172.8 80.8,172.7 81.0,172.6 81.3,172.5 81.5,172.4 81.7,172.2 81.9,172.1 82.1,172.0 82.3,171.9 82.5,171.7 82.7,171.6 83.0,171.5 83.2,171.4 83.4,171.2 83.6,171.1 83.8,171.0 84.0,170.8 84.2,170.7 84.5,170.6 84.7,170.5 84.9,170.3 85.1,170.2 85.3,170.1 85.5,169.9 85.7,169.8 85.9,169.7 86.2,169.5 86.4,169.4 86.6,169.3 86.8,169.1 87.0,169.0 87.2,168.8 87.4,168.7 87.7,168.6 87.9,168.4 88.1,168.3 88.3,168.2 88.5,168.0 88.7,167.9 88.9,167.7 89.1,167.6 89.4,167.4 89.6,167.3 89.8,167.2 90.0,167.0 90.2,166.9 90.4,166.7 90.6,166.6 90.9,166.4 91.1,166.3 91.3,166.1 91.5,166.0 91.7,165.8 91.9,165.7 92.1,165.5 92.3,165.4 92.6,165.2 92.8,165.1 93.0,164.9 93.2,164.8 93.4,164.6 93.6,164.5 93.8,164.3 94.1,164.1 94.3,164.0 94.5,163.8 94.7,163.7 94.9,163.5 95.1,163.4 95.3,163.2 95.5,163.0 95.8,162.9 96.0,162.7 96.2,162.6 96.4,162.4 96.6,162.2 96.8,162.1 97.0,161.9 97.3,161.7 97.5,161.6 97.7,161.4 97.9,161.2 98.1,161.1 98.3,160.9 98.5,160.7 98.7,160.6 99.0,160.4 99.2,160.2 99.4,160.1 99.6,159.9 99.8,159.7 100.0,159.5 100.2,159.4 100.5,159.2 100.7,159.0 100.9,158.9 101.1,158.7 101.3,158.5 101.5,158.3 101.7,158.1 101.9,158.0 102.2,157.8 102.4,157.6 102.6,157.4 102.8,157.3 103.0,157.1 103.2,156.9 103.4,156.7 103.7,156.5 103.9,156.3 104.1,156.2 104.3,156.0 104.5,155.8 104.7,155.6 104.9,155.4 105.1,155.2 105.4,155.1 105.6,154.9 105.8,154.7 106.0,154.5 106.2,154.3 106.4,154.1 106.6,153.9 106.9,153.7 107.1,153.5 107.3,153.3 107.5,153.2 107.7,153.0 107.9,152.8 108.1,152.6 108.3,152.4 108.6,152.2 108.8,152.0 109.0,151.8 109.2,151.6 109.4,151.4 109.6,151.2 109.8,151.0 110.1,150.8 110.3,150.6 110.5,150.4 110.7,150.2 110.9,150.0 111.1,149.8 111.3,149.6 111.5,149.4 111.8,149.2 112.0,149.0 112.2,148.8 112.4,148.6 112.6,148.4 112.8,148.2 113.0,148.0 113.3,147.8 113.5,147.6 113.7,147.3 113.9,147.1 114.1,146.9 114.3,146.7 114.5,146.5 114.7,146.3 115.0,146.1 115.2,145.9 115.4,145.7 115.6,145.5 115.8,145.2 116.0,145.0 116.2,144.8 116.5,144.6 116.7,144.4 116.9,144.2 117.1,144.0 117.3,143.8 117.5,143.5 117.7,143.3 117.9,143.1 118.2,142.9 118.4,142.7 118.6,142.5 118.8,142.2 119.0,142.0 119.2,141.8 119.4,141.6 119.7,141.4 119.9,141.1 120.1,140.9 120.3,140.7 120.5,140.5 120.7,140.2 120.9,140.0 121.1,139.8 121.4,139.6 121.6,139.4 121.8,139.1 122.0,138.9 122.2,138.7 122.4,138.5 122.6,138.2 122.9,138.0 123.1,137.8 123.3,137.6 123.5,137.3 123.7,137.1 123.9,136.9 124.1,136.6 124.3,136.4 124.6,136.2 124.8,136.0 125.0,135.7 125.2,135.5 125.4,135.3 125.6,135.0 125.8,134.8 126.1,134.6 126.3,134.4 126.5,134.1 126.7,133.9 126.9,133.7 127.1,133.4 127.3,133.2 127.5,133.0 127.8,132.7 128.0,132.5 128.2,132.3 128.4,132.0 128.6,131.8 128.8,131.6 129.0,131.3 129.3,131.1 129.5,130.9 129.7,130.6 129.9,130.4 130.1,130.2 130.3,129.9 130.5,129.7 130.7,129.4 131.0,129.2 131.2,129.0 131.4,128.7 131.6,128.5 131.8,128.3 132.0,128.0 132.2,127.8 132.5,127.5 132.7,127.3 132.9,127.1 133.1,126.8 133.3,126.6 133.5,126.4 133.7,126.1 133.9,125.9 134.2,125.6 134.4,125.4 134.6,125.2 134.8,124.9 135.0,124.7 135.2,124.4 135.4,124.2 135.7,124.0 135.9,123.7 136.1,123.5 136.3,123.3 136.5,123.0 136.7,122.8 136.9,122.5 137.1,122.3 137.4,122.1 137.6,121.8 137.8,121.6 138.0,121.3 138.2,121.1 138.4,120.9 138.6,120.6 138.9,120.4 139.1,120.1 139.3,119.9 139.5,119.6 139.7,119.4 139.9,119.2 140.1,118.9 140.3,118.7 140.6,118.4 140.8,118.2 141.0,118.0 141.2,117.7 141.4,117.5 141.6,117.2 141.8,117.0 142.1,116.8 142.3,116.5 142.5,116.3 142.7,116.0 142.9,115.8 143.1,115.6 143.3,115.3 143.5,115.1 143.8,114.8 144.0,114.6 144.2,114.4 144.4,114.1 144.6,113.9 144.8,113.7 145.0,113.4 145.3,113.2 145.5,112.9 145.7,112.7 145.9,112.5 146.1,112.2 146.3,112.0 146.5,111.7 146.7,111.5 147.0,111.3 147.2,111.0 147.4,110.8 147.6,110.6 147.8,110.3 148.0,110.1 148.2,109.9 148.5,109.6 148.7,109.4 148.9,109.1 149.1,108.9 149.3,108.7 149.5,108.4 149.7,108.2 149.9,108.0 150.2,107.7 150.4,107.5 150.6,107.3 150.8,107.0 151.0,106.8 151.2,106.6 151.4,106.3 151.7,106.1 151.9,105.9 152.1,105.6 152.3,105.4 152.5,105.2 152.7,104.9 152.9,104.7 153.1,104.5 153.4,104.2 153.6,104.0 153.8,103.8 154.0,103.6 154.2,103.3 154.4,103.1 154.6,102.9 154.9,102.6 155.1,102.4 155.3,102.2 155.5,102.0 155.7,101.7 155.9,101.5 156.1,101.3 156.3,101.1 156.6,100.8 156.8,100.6 157.0,100.4 157.2,100.2 157.4,99.9 157.6,99.7 157.8,99.5 158.1,99.3 158.3,99.0 158.5,98.8 158.7,98.6 158.9,98.4 159.1,98.1 159.3,97.9 159.5,97.7 159.8,97.5 160.0,97.3 160.2,97.0 160.4,96.8 160.6,96.6 160.8,96.4 161.0,96.2 161.3,96.0 161.5,95.7 161.7,95.5 161.9,95.3 162.1,95.1 162.3,94.9 162.5,94.7 162.7,94.5 163.0,94.2 163.2,94.0 163.4,93.8 163.6,93.6 163.8,93.4 164.0,93.2 164.2,93.0 164.5,92.8 164.7,92.5 164.9,92.3 165.1,92.1 165.3,91.9 165.5,91.7 165.7,91.5 165.9,91.3 166.2,91.1 166.4,90.9 166.6,90.7 166.8,90.5 167.0,90.3 167.2,90.1 167.4,89.9 167.7,89.7 167.9,89.5 168.1,89.3 168.3,89.1 168.5,88.9 168.7,88.7 168.9,88.5 169.1,88.3 169.4,88.1 169.6,87.9 169.8,87.7 170.0,87.5 170.2,87.3 170.4,87.1 170.6,86.9 170.9,86.7 171.1,86.5 171.3,86.3 171.5,86.1 171.7,85.9 171.9,85.7 172.1,85.5 172.3,85.3 172.6,85.1 172.8,85.0 173.0,84.8 173.2,84.6 173.4,84.4 173.6,84.2 173.8,84.0 174.1,83.8 174.3,83.6 174.5,83.5 174.7,83.3 174.9,83.1 175.1,82.9 175.3,82.7 175.5,82.5 175.8,82.4 176.0,82.2 176.2,82.0 176.4,81.8 176.6,81.6 176.8,81.4 177.0,81.3 177.3,81.1 177.5,80.9 177.7,80.7 177.9,80.6 178.1,80.4 178.3,80.2 178.5,80.0 178.7,79.9 179.0,79.7 179.2,79.5 179.4,79.3 179.6,79.2 179.8,79.0 180.0,78.8 180.2,78.7 180.5,78.5 180.7,78.3 180.9,78.2 181.1,78.0 181.3,77.8 181.5,77.7 181.7,77.5 181.9,77.3 182.2,77.2 182.4,77.0 182.6,76.8 182.8,76.7 183.0,76.5 183.2,76.3 183.4,76.2 183.7,76.0 183.9,75.9 184.1,75.7 184.3,75.5 184.5,75.4 184.7,75.2 184.9,75.1 185.1,74.9 185.4,74.8 185.6,74.6 185.8,74.4 186.0,74.3 186.2,74.1 186.4,74.0 186.6,73.8 186.9,73.7 187.1,73.5 187.3,73.4 187.5,73.2 187.7,73.1 187.9,72.9 188.1,72.8 188.3,72.6 188.6,72.5 188.8,72.3 189.0,72.2 189.2,72.1 189.4,71.9 189.6,71.8 189.8,71.6 190.1,71.5 190.3,71.3 190.5,71.2 190.7,71.1 190.9,70.9 191.1,70.8 191.3,70.6 191.5,70.5 191.8,70.4 192.0,70.2 192.2,70.1 192.4,69.9 192.6,69.8 192.8,69.7 193.0,69.5 193.3,69.4 193.5,69.3 193.7,69.1 193.9,69.0 194.1,68.9 194.3,68.7 194.5,68.6 194.7,68.5 195.0,68.4 195.2,68.2 195.4,68.1 195.6,68.0 195.8,67.8 196.0,67.7 196.2,67.6 196.5,67.5 196.7,67.3 196.9,67.2 197.1,67.1 197.3,67.0 197.5,66.8 197.7,66.7 197.9,66.6 198.2,66.5 198.4,66.4 198.6,66.2 198.8,66.1 199.0,66.0 199.2,65.9 199.4,65.8 199.7,65.6 199.9,65.5 200.1,65.4 200.3,65.3 200.5,65.2 200.7,65.1 200.9,64.9 201.1,64.8 201.4,64.7 201.6,64.6 201.8,64.5 202.0,64.4 202.2,64.3 202.4,64.2 202.6,64.0 202.9,63.9 203.1,63.8 203.3,63.7 203.5,63.6 203.7,63.5 203.9,63.4 204.1,63.3 204.3,63.2 204.6,63.1 204.8,63.0 205.0,62.9 205.2,62.8 205.4,62.7 205.6,62.6 205.8,62.5 206.1,62.3 206.3,62.2 206.5,62.1 206.7,62.0 206.9,61.9 207.1,61.8 207.3,61.7 207.5,61.6 207.8,61.5 208.0,61.4 208.2,61.4 208.4,61.3 208.6,61.2 208.8,61.1 209.0,61.0 209.3,60.9 209.5,60.8 209.7,60.7 209.9,60.6 210.1,60.5 210.3,60.4 210.5,60.3 210.7,60.2 211.0,60.1 211.2,60.0 211.4,59.9 211.6,59.9 211.8,59.8 212.0,59.7 212.2,59.6 212.5,59.5 212.7,59.4 212.9,59.3 213.1,59.2 213.3,59.2 213.5,59.1 213.7,59.0 213.9,58.9 214.2,58.8 214.4,58.7 214.6,58.6 214.8,58.6 215.0,58.5 215.2,58.4 215.4,58.3 215.7,58.2 215.9,58.2 216.1,58.1 216.3,58.0 216.5,57.9 216.7,57.8 216.9,57.8 217.1,57.7 217.4,57.6 217.6,57.5 217.8,57.4 218.0,57.4 218.2,57.3 218.4,57.2 218.6,57.1 218.9,57.1 219.1,57.0 219.3,56.9 219.5,56.8 219.7,56.8 219.9,56.7 220.1,56.6 220.3,56.5 220.6,56.5 220.8,56.4 221.0,56.3 221.2,56.3 221.4,56.2 221.6,56.1 221.8,56.0 222.1,56.0 222.3,55.9 222.5,55.8 222.7,55.8 222.9,55.7 223.1,55.6 223.3,55.6 223.5,55.5 223.8,55.4 224.0,55.4 224.2,55.3 224.4,55.2 224.6,55.2 224.8,55.1 225.0,55.0 225.3,55.0 225.5,54.9 225.7,54.8 225.9,54.8 226.1,54.7 226.3,54.7 226.5,54.6 226.7,54.5 227.0,54.5 227.2,54.4 227.4,54.4 227.6,54.3 227.8,54.2 228.0,54.2 228.2,54.1 228.5,54.1 228.7,54.0 228.9,53.9 229.1,53.9 229.3,53.8 229.5,53.8 229.7,53.7 229.9,53.6 230.2,53.6 230.4,53.5 230.6,53.5 230.8,53.4 231.0,53.4 231.2,53.3 231.4,53.3 231.7,53.2 231.9,53.1 232.1,53.1 232.3,53.0 232.5,53.0 232.7,52.9 232.9,52.9 233.1,52.8 233.4,52.8 233.6,52.7 233.8,52.7 234.0,52.6 234.2,52.6 234.4,52.5 234.6,52.5 234.9,52.4 235.1,52.4 235.3,52.3 235.5,52.3 235.7,52.2 235.9,52.2 236.1,52.1 236.3,52.1 236.6,52.0 236.8,52.0 237.0,51.9 237.2,51.9 237.4,51.8 237.6,51.8 237.8,51.8 238.1,51.7 238.3,51.7 238.5,51.6 238.7,51.6 238.9,51.5 239.1,51.5 239.3,51.4 239.5,51.4 239.8,51.3 240.0,51.3 240.2,51.3 240.4,51.2 240.6,51.2 240.8,51.1 241.0,51.1 241.3,51.1 241.5,51.0 241.7,51.0 241.9,50.9 242.1,50.9 242.3,50.8 242.5,50.8 242.7,50.8 243.0,50.7 243.2,50.7 243.4,50.6 243.6,50.6 243.8,50.6 244.0,50.5 244.2,50.5 244.5,50.4 244.7,50.4 244.9,50.4 245.1,50.3 245.3,50.3 245.5,50.3 245.7,50.2 245.9,50.2 246.2,50.1 246.4,50.1 246.6,50.1 246.8,50.0 247.0,50.0 247.2,50.0 247.4,49.9 247.7,49.9 247.9,49.9 248.1,49.8 248.3,49.8 248.5,49.8 248.7,49.7 248.9,49.7 249.1,49.7 249.4,49.6 249.6,49.6 249.8,49.6 250.0,49.5 250.2,49.5 250.4,49.5 250.6,49.4 250.9,49.4 251.1,49.4 251.3,49.3 251.5,49.3 251.7,49.3 251.9,49.2 252.1,49.2 252.3,49.2 252.6,49.1 252.8,49.1 253.0,49.1 253.2,49.0 253.4,49.0 253.6,49.0 253.8,49.0 254.1,48.9 254.3,48.9 254.5,48.9 254.7,48.8 254.9,48.8 255.1,48.8 255.3,48.8 255.5,48.7 255.8,48.7 256.0,48.7 256.2,48.6 256.4,48.6 256.6,48.6 256.8,48.6 257.0,48.5 257.3,48.5 257.5,48.5 257.7,48.5 257.9,48.4 258.1,48.4 258.3,48.4 258.5,48.3 258.7,48.3 259.0,48.3 259.2,48.3 259.4,48.2 259.6,48.2 259.8,48.2 260.0,48.2 260.2,48.1 260.5,48.1 260.7,48.1 260.9,48.1 261.1,48.0 261.3,48.0 261.5,48.0 261.7,48.0 261.9,47.9 262.2,47.9 262.4,47.9 262.6,47.9 262.8,47.9 263.0,47.8 263.2,47.8 263.4,47.8 263.7,47.8 263.9,47.7 264.1,47.7 264.3,47.7 264.5,47.7 264.7,47.7 264.9,47.6 265.1,47.6 265.4,47.6 265.6,47.6 265.8,47.5 266.0,47.5 266.2,47.5 266.4,47.5 266.6,47.5 266.9,47.4 267.1,47.4 267.3,47.4 267.5,47.4 267.7,47.4 267.9,47.3 268.1,47.3 268.3,47.3 268.6,47.3 268.8,47.3 269.0,47.2 269.2,47.2 269.4,47.2 269.6,47.2 269.8,47.2 270.1,47.1 270.3,47.1 270.5,47.1 270.7,47.1 270.9,47.1 271.1,47.1 271.3,47.0 271.5,47.0 271.8,47.0 272.0,47.0 272.2,47.0 272.4,47.0 272.6,46.9 272.8,46.9 273.0,46.9 273.3,46.9 273.5,46.9 273.7,46.8 273.9,46.8 274.1,46.8 274.3,46.8 274.5,46.8 274.7,46.8 275.0,46.7 275.2,46.7 275.4,46.7 275.6,46.7 275.8,46.7 276.0,46.7 276.2,46.7 276.5,46.6 276.7,46.6 276.9,46.6 277.1,46.6 277.3,46.6 277.5,46.6 277.7,46.5 277.9,46.5 278.2,46.5 278.4,46.5 278.6,46.5 278.8,46.5 279.0,46.5 279.2,46.4 279.4,46.4 279.7,46.4 279.9,46.4 280.1,46.4 280.3,46.4 280.5,46.4 280.7,46.3 280.9,46.3 281.1,46.3 281.4,46.3 281.6,46.3 281.8,46.3 282.0,46.3\"/><circle class=\"pt\" cx=\"41.1\" cy=\"187.4\" r=\"3.2\"/><text class=\"lb\" x=\"48.1\" y=\"180.4\" text-anchor=\"start\">P(0)</text><circle class=\"pt\" cx=\"139.6\" cy=\"119.5\" r=\"3.2\"/><text class=\"lb\" x=\"132.6\" y=\"112.5\" text-anchor=\"end\">steepest</text></svg></div><p>The graph is an S-curve: concave up while P &lt; c/2 (growth speeding up) and concave down after (growth slowing). The model is bounded: 0 &lt; P &lt; c.</p><div class=\"ex\"><div class=\"exh\">Worked example 1 · Reading and using a model</div><div class=\"exl\">P(t) = 600 / (1 + 29e<sup>−0.4t</sup>), t in months.<br>Limit: <b>600</b>. Initial value: 600/(1 + 29) = <b>20</b>.<br>P(5) = 600 / (1 + 29e<sup>−2</sup>) ≈ <b>121.834</b>.<br>P = 300 when 29e<sup>−0.4t</sup> = 1: t = ln 29 / 0.4 ≈ <b>8.418 months</b> (the fastest-growth moment).</div></div><div class=\"ex\"><div class=\"exh\">Worked example 2 · Building a model</div><div class=\"exl\">A lake can support 400 fish. 25 are released, and after 2 years there are 70.<br>c = 400 and 400/(1 + a) = 25 gives a = 15.<br>400/(1 + 15e<sup>−2b</sup>) = 70 ⇒ 15e<sup>−2b</sup> = 400/70 − 1 ≈ 4.714 ⇒ b = −ln(4.714/15)/2 ≈ <b>0.579</b>.</div></div><div class=\"keybox\"><b>⚠️ Common mistakes</b><ul style=\"margin:4px 0 0;padding-left:20px\"><li>Giving a as the limit: the limit is the numerator c.</li><li>Computing P(0) as c/a instead of c/(1 + a).</li><li>Dropping the minus sign in e<sup>−bt</sup>.</li><li>Solving P(t) = N by multiplying out wrongly: first invert, 1 + ae<sup>−bt</sup> = c/N.</li><li>Asking for a time beyond the limit: P(t) = c (or more) has no solution.</li></ul></div><h4>Flash cards</h4><div class=\"flip-hint\">Tap a card to flip it.</div><div class=\"flips\"><div class=\"flipc\"><div class=\"ff\"><span>Limit of 84 / (1 + 11e<sup>−0.07t</sup>)</span></div><div class=\"fb\"><span>84</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Initial value of 84 / (1 + 11e<sup>−0.07t</sup>)</span></div><div class=\"fb\"><span>84/12 = 7</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>P(0) for c/(1 + ae<sup>−bt</sup>)</span></div><div class=\"fb\"><span>c/(1 + a)</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Fastest growth at P = ?</span></div><div class=\"fb\"><span>c/2</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>t at fastest growth</span></div><div class=\"fb\"><span>ln a / b</span></div></div><div class=\"flipc\"><div class=\"ff\"><span>Logistic vs exponential</span></div><div class=\"fb\"><span>logistic levels off at c; exponential grows without bound</span></div></div></div><h4>Concept video</h4><div class=\"vid\" data-id=\"JgMvB22XQs0\" data-t=\"Logistic Growth Function and Differential Equations\" data-c=\"The Organic Chemistry Tutor\"></div><div class=\"hub-btns\" style=\"margin-top:12px\"><button class=\"hub-btn primary\" data-go=\"s5\">Practise 2.5 →</button></div></section><section class=\"note\" id=\"nsum\"><h2>Summary checklist</h2><ul style=\"list-style:none;padding-left:2px\"><li>✔ <b>2.1</b> I can evaluate logarithms exactly from the definition, use change of base, ln and log, and condense or expand expressions with the product, quotient and power rules.</li><li>✔ <b>2.2</b> I can solve exponential and logarithmic equations by matching bases, rewriting in exponential form, condensing, or taking logs of both sides, and I reject extraneous roots.</li><li>✔ <b>2.3</b> I can graph transformed exponential and log functions and state the domain, range, asymptote, intercepts, points, increasing/decreasing, boundedness, end behaviour and transformations.</li><li>✔ <b>2.4</b> I can use y = ab<sup>t</sup>, A = P(1 + r/n)<sup>nt</sup>, A = Pe<sup>rt</sup> and y = ne<sup>kt</sup>, find k, rates, half-lives and doubling times, and solve for time with logs.</li><li>✔ <b>2.5</b> I can read the limit (carrying capacity) and initial value of P(t) = c/(1 + ae<sup>−bt</sup>), evaluate the model, and solve for the time to reach a value.</li><li>✔ I check every answer in the original equation and reject extraneous roots.</li><li>✔ I round only at the end, to 3 decimal places.</li></ul><div class=\"hub-btns\" style=\"margin-top:10px\"><button class=\"hub-btn\" data-go=\"s6\">Assessment A</button><button class=\"hub-btn\" data-go=\"s7\">Assessment B</button><button class=\"hub-btn\" data-go=\"s8\">Assessment C</button><button class=\"hub-btn\" data-go=\"s9\">Assessment D</button><button class=\"hub-btn primary\" data-go=\"report\">📊 Report</button></div></section>";
var REPORT = [["s6", "A", "Knowing & understanding"], ["s7", "B", "Solving equations"], ["s8", "C", "Graphs & transformations"], ["s9", "D", "Applications"]];
var SECTIONS = [{"id": "s1", "label": "2.1 · Evaluating logs & properties", "sub": "Log definition, change of base, log laws · Test Review Q1–8 + extra practice", "slides": [{"kind": "blank", "p": "Evaluate exactly: log₃(1/9).", "tag": "Test Review · Q1", "marks": "", "flat": [{"t": "1/9 = 3<sup>__B1__</sup>", "a": {"B1": "-2"}}, {"t": "So log<sub>3</sub>(1/9) = __B1__", "a": {"B1": "-2"}}], "sol": "9 = 3², so 1/9 = 3⁻².\nlog₃ 3⁻² = −2. Check: 3⁻² = 1/9 ✓.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>3</sub> <span class=\"fq\"><span>1</span><span>9</span></span></div>"}, {"kind": "mcq", "text": "Evaluate exactly: log₂ 8.", "opts": ["16", "4", "3", "1/3"], "correct": 2, "tag": "Test Review · Q2", "sol": "Ask: 2 to what power is 8? 2³ = 8, so log₂ 8 = 3. 4 = 8 ÷ 2 divides instead, 1/3 inverts the question, and 16 = 2 × 8 multiplies.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>2</sub> 8</div>"}, {"kind": "blank", "p": "Evaluate exactly: log₃ of the fifth root of 243.", "tag": "Test Review · Q3", "marks": "", "flat": [{"t": "243 = 3<sup>__B1__</sup>", "a": {"B1": "5"}}, {"t": "⁵√243 = 3<sup>5/5</sup> = 3<sup>__B1__</sup>", "a": {"B1": "1"}}, {"t": "log<sub>3</sub> ⁵√243 = __B1__", "a": {"B1": "1"}}], "sol": "3⁵ = 243.\nA fifth root is the power 1/5: (3⁵) to the power 1/5 = 3¹ = 3.\nlog₃ 3 = 1.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>3</sub> <sup style=\"margin-right:-4px\">5</sup>√243</div>"}, {"kind": "mcq", "text": "Evaluate exactly: 412e⁰.", "opts": ["412e", "412", "0", "1"], "correct": 1, "tag": "Test Review · Q4", "sol": "Any non-zero number to the power 0 is 1, so e⁰ = 1 and 412e⁰ = 412 × 1 = 412.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">412e<sup>0</sup></div>"}, {"kind": "blank", "p": "Evaluate exactly: 2 ln 5 + ½ ln 64. Write the answer as a single natural log.", "tag": "Test Review · Q5", "marks": "", "flat": [{"t": "2 ln 5 = ln __B1__", "a": {"B1": "25"}}, {"t": "½ ln 64 = ln __B1__", "a": {"B1": "8"}}, {"t": "2 ln 5 + ½ ln 64 = ln(__B1__)", "a": {"B1": "200"}}], "sol": "Power rule: 2 ln 5 = ln 5² = ln 25.\n½ ln 64 = ln 64 to the power 1/2 = ln √64 = ln 8.\nProduct rule: ln 25 + ln 8 = ln(25 × 8) = ln 200 (≈ 5.298).", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">2 ln 5 + <span class=\"fq\"><span>1</span><span>2</span></span> ln 64</div>"}, {"kind": "mcq", "text": "Evaluate exactly: log₃ 27 − log₂ 2.", "opts": ["2", "log 25", "3", "25/2"], "correct": 0, "tag": "Test Review · Q6", "sol": "log₃ 27 = 3 because 3³ = 27, and log₂ 2 = 1. So 3 − 1 = 2. The quotient rule does not apply: the two logs have different bases.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>3</sub> 27 − log<sub>2</sub> 2</div>"}, {"kind": "mcq", "text": "Condense to a single logarithm: 2log₄ 3 + log₄ x − log₄ 6 + 5log₄ y.", "opts": ["log₄(54xy⁵)", "log₄(15xy/2)", "log₄(xy⁵)", "log₄(3xy⁵/2)"], "correct": 3, "tag": "Test Review · Q7(a)", "sol": "Powers first: 2log₄ 3 = log₄ 9 and 5log₄ y = log₄ y⁵. Then + goes up and − goes down: log₄(9xy⁵/6) = log₄(3xy⁵/2). Writing 2log₄ 3 as log₄ 6 gives log₄(xy⁵); multiplying the coefficients 5 and 2 instead of using powers gives 15xy/2; multiplying by 6 instead of dividing gives 54xy⁵.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">2log<sub>4</sub> 3 + log<sub>4</sub> x − log<sub>4</sub> 6 + 5log<sub>4</sub> y</div>"}, {"kind": "blank", "p": "Condense to a single logarithm: 2log₅ 3 + 4log₅ y + log₅ w − (log₅ 6 + 2log₅ n).", "tag": "Test Review · Q7(b)", "marks": "", "flat": [{"t": "2log<sub>5</sub> 3 + 4log<sub>5</sub> y + log<sub>5</sub> w = log<sub>5</sub>(__B1__ · y<sup>__B2__</sup> · w)", "a": {"B1": "9", "B2": "4"}}, {"t": "log<sub>5</sub> 6 + 2log<sub>5</sub> n = log<sub>5</sub>(__B1__ · n<sup>__B2__</sup>)", "a": {"B1": "6", "B2": "2"}}, {"t": "The whole expression = log<sub>5</sub>( 9wy<sup>4</sup> / (6n<sup>2</sup>) ) = log<sub>5</sub>( 3wy<sup>4</sup> / (__B1__ n<sup>2</sup>) )", "a": {"B1": "2"}}], "sol": "Power rule: 2log₅ 3 = log₅ 9 and 4log₅ y = log₅ y⁴; product rule: log₅(9y⁴w).\nThe bracket is one quantity: log₅ 6 + log₅ n² = log₅(6n²).\nSubtracting the bracket divides by all of it: log₅(9wy⁴/(6n²)) = log₅(3wy⁴/(2n²)).", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">2log<sub>5</sub> 3 + 4log<sub>5</sub> y + log<sub>5</sub> w − (log<sub>5</sub> 6 + 2log<sub>5</sub> n)</div>"}, {"kind": "mcq", "text": "Condense to a single logarithm: 2ln 5 + 3ln f − ln 3 + 4ln g.", "opts": ["ln(25f³g⁴/3)", "ln(10f³g⁴/3)", "ln(25f³g⁴) / ln 3", "ln(75f³g⁴)"], "correct": 0, "tag": "Test Review · Q7(c)", "sol": "2ln 5 = ln 25, 3ln f = ln f³ and 4ln g = ln g⁴. The terms with + go in the numerator and − ln 3 puts 3 in the denominator: ln(25f³g⁴/3). 10 comes from 2 × 5 instead of 5²; 75 multiplies by 3 instead of dividing; and a quotient of logs is not the log of a quotient.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">2ln 5 + 3ln f − ln 3 + 4ln g</div>"}, {"kind": "blank", "p": "Expand: ln( 9x³y⁵ / (4w⁵z⁷) ).", "tag": "Test Review · Q8(a)", "marks": "", "flat": [{"t": "ln(9x<sup>3</sup>y<sup>5</sup>) = ln 9 + __B1__ ln x + __B2__ ln y", "a": {"B1": "3", "B2": "5"}}, {"t": "ln(4w<sup>5</sup>z<sup>7</sup>) = ln 4 + __B1__ ln w + __B2__ ln z", "a": {"B1": "5", "B2": "7"}}, {"t": "ln 9 can be written as __B1__ ln 3, so the expansion is 2 ln 3 + 3 ln x + 5 ln y − ln 4 − 5 ln w − 7 ln z", "a": {"B1": "2"}}], "sol": "Product and power rules on the numerator: ln 9 + 3 ln x + 5 ln y.\nSame for the denominator: ln 4 + 5 ln w + 7 ln z, and the quotient rule subtracts all of it.\n9 = 3², so ln 9 = 2 ln 3 (both forms are correct): ln 9 + 3 ln x + 5 ln y − ln 4 − 5 ln w − 7 ln z.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">ln <span class=\"fq\"><span>9x<sup>3</sup>y<sup>5</sup></span><span>4w<sup>5</sup>z<sup>7</sup></span></span></div>"}, {"kind": "mcq", "text": "Expand: log₂( 5d³h / (3j²) ).", "opts": ["log₂ 15 + 3log₂ d + log₂ h − 2log₂ j", "3log₂(5d) + log₂ h − 2log₂(3j)", "log₂ 5 + 3log₂ d + log₂ h − log₂ 3 + 2log₂ j", "log₂ 5 + 3log₂ d + log₂ h − log₂ 3 − 2log₂ j"], "correct": 3, "tag": "Test Review · Q8(b)", "sol": "Numerator: log₂ 5 + log₂ d³ + log₂ h = log₂ 5 + 3log₂ d + log₂ h. Denominator: log₂ 3 + 2log₂ j, and the whole denominator is subtracted, so both terms get a minus sign. The exponent 3 belongs to d only (not 5d), and 5 is divided by 3, not multiplied.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>2</sub> <span class=\"fq\"><span>5d<sup>3</sup>h</span><span>3j<sup>2</sup></span></span></div>"}, {"kind": "blank", "p": "Expand: ln( 6v⁴n⁵ / k⁷ ).", "tag": "Test Review · Q8(c)", "marks": "", "flat": [{"t": "ln 6 + __B1__ ln v + __B2__ ln n − __B3__ ln k", "a": {"B1": "4", "B2": "5", "B3": "7"}}, {"t": "ln 6 can be split further: ln 6 = ln 2 + ln __B1__", "a": {"B1": "3"}}], "sol": "Product, power and quotient rules: ln 6 + 4 ln v + 5 ln n − 7 ln k.\n6 = 2 × 3, so ln 6 = ln 2 + ln 3 (optional: ln 6 + 4 ln v + 5 ln n − 7 ln k is a full answer).", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">ln <span class=\"fq\"><span>6v<sup>4</sup>n<sup>5</sup></span><span>k<sup>7</sup></span></span></div>"}, {"kind": "mcq", "text": "Which is the logarithmic form of 2⁵ = 32?", "opts": ["log₃₂ 2 = 5", "log₅ 32 = 2", "log₂ 32 = 5", "log₂ 5 = 32"], "correct": 2, "tag": "Extra practice", "sol": "The base of the power is the base of the log, and the log equals the exponent: 2⁵ = 32 ⇔ log₂ 32 = 5."}, {"kind": "blank", "p": "Evaluate exactly, without a calculator.", "tag": "Extra practice", "marks": "", "flat": [{"t": "log<sub>5</sub> 125 = __B1__", "a": {"B1": "3"}}, {"t": "log 0.01 = __B1__", "a": {"B1": "-2"}}, {"t": "ln e<sup>4</sup> = __B1__", "a": {"B1": "4"}}], "sol": "5³ = 125.\n0.01 = 10⁻², and log means base 10.\nln and e undo each other: ln e⁴ = 4."}, {"kind": "mcq", "text": "Which expression equals log₇ 20?", "opts": ["ln 7 / ln 20", "ln(20/7)", "ln 20 / ln 7", "20/7"], "correct": 2, "tag": "Extra practice", "sol": "Change of base: log₇ 20 = ln 20 / ln 7 ≈ 1.540. ln 7/ln 20 is upside down, and ln(20/7) is a different number."}, {"kind": "blank", "p": "Use change of base and a calculator. Round to 3 decimal places.", "tag": "Extra practice", "marks": "", "flat": [{"t": "log<sub>7</sub> 20 ≈ __B1__", "a": {"B1": "1.540"}, "expr": "approx"}, {"t": "log<sub>3</sub> 0.5 ≈ __B1__", "a": {"B1": "-0.631"}, "expr": "approx"}, {"t": "Exact form of log<sub>3</sub> 0.5 using ln: __B1__", "a": {"B1": "ln(0.5)/ln(3)"}, "expr": "calc"}], "sol": "ln 20 / ln 7 = 2.9957/1.9459 ≈ 1.540.\nln 0.5 / ln 3 ≈ −0.631 (negative because 0.5 < 1).\nlog₃ 0.5 = ln 0.5 / ln 3 (or −ln 2 / ln 3)."}, {"kind": "blank", "p": "Given log base b  2 ≈ 0.356 and log base b  3 ≈ 0.565, use the log laws (no calculator).", "tag": "Extra practice", "marks": "", "flat": [{"t": "log<sub>b</sub> 6 ≈ __B1__", "a": {"B1": "0.921"}}, {"t": "log<sub>b</sub> 1.5 ≈ __B1__", "a": {"B1": "0.209"}}, {"t": "log<sub>b</sub> 8 ≈ __B1__", "a": {"B1": "1.068"}}], "sol": "log base b  6 = log base b  2 + log base b  3 = 0.356 + 0.565 = 0.921.\n1.5 = 3/2: log base b  3 − log base b  2 = 0.209.\n8 = 2³: 3 log base b  2 = 1.068."}, {"kind": "mcq", "text": "Which statement is true for all positive x and y?", "opts": ["ln(x/y) = ln x / ln y", "ln(xy) = ln x + ln y", "ln(x + y) = ln x + ln y", "(ln x)² = 2 ln x"], "correct": 1, "tag": "Extra practice", "sol": "The product rule turns the log of a product into a sum. There is no rule for ln(x + y); the quotient rule gives ln x − ln y; and 2 ln x = ln(x²), not (ln x)²."}, {"kind": "blank", "p": "Evaluate exactly (the answers are fractions).", "tag": "Extra practice", "marks": "", "flat": [{"t": "log<sub>4</sub> 8 = __B1__", "a": {"B1": "3/2"}}, {"t": "log<sub>9</sub> (1/27) = __B1__", "a": {"B1": "-3/2"}}], "sol": "Write both as powers of 2: 4 = 2² and 8 = 2³. 4ˣ = 8 ⇒ 2²ˣ = 2³ ⇒ x = 3/2.\nPowers of 3: 9ˣ = 3⁻³ ⇒ 3²ˣ = 3⁻³ ⇒ x = −3/2."}, {"kind": "blank", "p": "Challenge: simplify each expression to a number.", "tag": "Extra practice", "marks": "", "flat": [{"t": "3<sup>2log<sub>3</sub> 5</sup> = __B1__", "a": {"B1": "25"}}, {"t": "e<sup>ln 7 − ln 2</sup> = __B1__", "a": {"B1": "3.5"}}, {"t": "log<sub>2</sub>(log<sub>3</sub> 81) = __B1__", "a": {"B1": "2"}}], "sol": "2log₃ 5 = log₃ 25, and 3 to the power (log₃ 25) = 25.\nln 7 − ln 2 = ln 3.5, and e to the power (ln 3.5) = 3.5.\nlog₃ 81 = 4 (3⁴ = 81), then log₂ 4 = 2."}, {"kind": "mcq", "text": "Challenge: condense 3log x − ½log y + log 4.", "opts": ["log(4x³ − √y)", "log(4x³/√y)", "log(4x³√y)", "log(12x/√y)"], "correct": 1, "tag": "Extra practice", "sol": "3log x = log x³ and ½log y = log y to the power 1/2 = log √y. The minus sign divides: log(4x³/√y). The coefficient 3 is a power, not a factor of 12."}]}, {"id": "s2", "label": "2.2 · Solving exponential & log equations", "sub": "One-to-one, exponential form, extraneous roots · Test Review Q11–17 + extra practice", "slides": [{"kind": "blank", "p": "Solve for x: log₁/₄ x = −3.", "tag": "Test Review · Q11", "marks": "", "flat": [{"t": "Exponential form: x = (1/4)<sup>__B1__</sup>", "a": {"B1": "-3"}}, {"t": "x = __B1__", "a": {"B1": "64"}}], "sol": "log base b  x = c means x = bᶜ, with b = 1/4 and c = −3.\n(1/4)⁻³ = 4³ = 64. Check: (1/4)⁻³ = 64 ✓, and 64 > 0.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>1/4</sub> x = −3</div>"}, {"kind": "blank", "p": "Solve for x: 4logₓ 9 = 2.", "tag": "Test Review · Q12", "marks": "", "flat": [{"t": "Divide by 4: log<sub>x</sub> 9 = __B1__", "a": {"B1": "1/2"}}, {"t": "Exponential form x<sup>1/2</sup> = 9, so x = __B1__", "a": {"B1": "81"}}], "sol": "4logₓ 9 = 2 ⇒ logₓ 9 = 2/4 = 1/2.\nx to the power 1/2 = √x = 9 ⇒ x = 81. Check: log₈₁ 9 = 1/2 because √81 = 9 ✓; the base 81 is positive and not 1.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">4log<sub>x</sub> 9 = 2</div>"}, {"kind": "mcq", "text": "Solve for x: log base w of x − log base w of (x − 5) = log base w of 6.", "opts": ["x = 6", "x = 1", "x = 30", "no solution"], "correct": 0, "tag": "Test Review · Q13", "sol": "Quotient rule: log base w (x/(x − 5)) = log base w  6, so x/(x − 5) = 6. Then x = 6x − 30, 5x = 30, x = 6. Check: x − 5 = 1 > 0 and x = 6 > 0 ✓. Subtracting the insides (x − (x − 5) = 6) is not a log rule, and x = 1 would make log base w (x − 5) undefined.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>w</sub> x − log<sub>w</sub>(x − 5) = log<sub>w</sub> 6</div>"}, {"kind": "blank", "p": "Solve for x: 2ln 3 + ln x = ln 108 − ln 2.", "tag": "Test Review · Q14", "marks": "", "flat": [{"t": "Left side: 2ln 3 + ln x = ln(__B1__x)", "a": {"B1": "9"}}, {"t": "Right side: ln 108 − ln 2 = ln __B1__", "a": {"B1": "54"}}, {"t": "x = __B1__", "a": {"B1": "6"}}], "sol": "2ln 3 = ln 9, then the product rule gives ln(9x).\nQuotient rule: ln(108/2) = ln 54.\nOne-to-one: 9x = 54, so x = 6. Check: 2ln 3 + ln 6 = ln 54 ✓.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">2ln 3 + ln x = ln 108 − ln 2</div>"}, {"kind": "blank", "p": "Solve for x: logₐ 5 − logₐ x = logₐ(x − 1). Check for extraneous roots.", "tag": "Test Review · Q15", "marks": "", "flat": [{"t": "5/x = x − 1, so x<sup>2</sup> − x − __B1__ = 0", "a": {"B1": "5"}}, {"t": "Quadratic formula: x = (1 ± √__B1__)/2", "a": {"B1": "21"}}, {"t": "The only valid solution: x = __B1__ (exact)", "a": {"B1": "(1+sqrt(21))/2"}, "expr": "calc"}], "sol": "Quotient rule: logₐ(5/x) = logₐ(x − 1) ⇒ 5/x = x − 1 ⇒ 5 = x² − x ⇒ x² − x − 5 = 0.\nx = (1 ± √(1 + 20))/2 = (1 ± √21)/2.\n(1 − √21)/2 ≈ −1.791 makes logₐ x undefined, so it is extraneous. x = (1 + √21)/2 ≈ 2.791 (then x > 0 and x − 1 > 0 ✓).", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>a</sub> 5 − log<sub>a</sub> x = log<sub>a</sub>(x − 1)</div>"}, {"kind": "mcq", "text": "Solve for x: log₄(x + 3) + log₄(x − 3) = 2.", "opts": ["x = 5", "x = −5", "x = 5 or x = −5", "x = √17"], "correct": 0, "tag": "Test Review · Q16", "sol": "Product rule: log₄((x + 3)(x − 3)) = 2, so x² − 9 = 4² = 16 and x² = 25, x = ±5. x = −5 makes both log arguments negative, so it is extraneous: x = 5 only. √17 comes from using 4 × 2 = 8 instead of 4² = 16.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>4</sub>(x + 3) + log<sub>4</sub>(x − 3) = 2</div>"}, {"kind": "blank", "p": "Solve for x: log₂ 4ˣ = x + 3.", "tag": "Test Review · Q17", "marks": "", "flat": [{"t": "Power rule: log<sub>2</sub> 4<sup>x</sup> = x · log<sub>2</sub> 4 = __B1__x", "a": {"B1": "2"}}, {"t": "2x = x + 3, so x = __B1__", "a": {"B1": "3"}}], "sol": "log₂ 4 = 2, so log₂ 4ˣ = 2x.\nx = 3. Check: log₂ 4³ = log₂ 64 = 6 and 3 + 3 = 6 ✓.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">log<sub>2</sub> 4<sup>x</sup> = x + 3</div>"}, {"kind": "mcq", "text": "Solve: 3²ˣ⁻¹ = 3⁵.", "opts": ["x = 2", "x = 5", "x = 3", "x = 5/2"], "correct": 2, "tag": "Extra practice", "sol": "Same base, so the exponents are equal: 2x − 1 = 5, 2x = 6, x = 3."}, {"kind": "blank", "p": "Solve: 2ˣ⁺¹ = 8ˣ.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Write 8 as a power of 2: 8<sup>x</sup> = 2<sup>__B1__x</sup>", "a": {"B1": "3"}}, {"t": "x + 1 = 3x, so x = __B1__", "a": {"B1": "1/2"}}], "sol": "8 = 2³, so 8ˣ = (2³)ˣ = 2³ˣ.\nx + 1 = 3x ⇒ 1 = 2x ⇒ x = 1/2. Check: 2¹·⁵ = 8⁰·⁵ = √8 ✓."}, {"kind": "mcq", "text": "Solve exactly: e²ˣ = 7.", "opts": ["x = e⁷/2", "x = ln(7/2)", "x = ln(7)/2", "x = 7/(2e)"], "correct": 2, "tag": "Extra practice", "sol": "Take ln of both sides: 2x = ln 7, so x = ln(7)/2 ≈ 0.973."}, {"kind": "blank", "p": "Solve 5ˣ = 40.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Exact answer: x = __B1__", "a": {"B1": "ln(40)/ln(5)"}, "expr": "calc"}, {"t": "x ≈ __B1__ (3 d.p.)", "a": {"B1": "2.292"}, "expr": "approx"}], "sol": "Take ln: x ln 5 = ln 40, so x = ln 40 / ln 5 (= log₅ 40).\nln 40 / ln 5 ≈ 3.6889/1.6094 ≈ 2.292. Check: 5²·²⁹² ≈ 40 ✓."}, {"kind": "blank", "p": "Solve: 3 · 2ˣ⁻¹ + 4 = 52.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Isolate the power: 2<sup>x − 1</sup> = __B1__", "a": {"B1": "16"}}, {"t": "x = __B1__", "a": {"B1": "5"}}], "sol": "Subtract 4: 3 · 2ˣ⁻¹ = 48; divide by 3: 2ˣ⁻¹ = 16.\n16 = 2⁴, so x − 1 = 4 and x = 5."}, {"kind": "mcq", "text": "Solve: ln x + ln(x − 2) = ln 15.", "opts": ["x = −3", "x = 5 or x = −3", "x = 17/2", "x = 5"], "correct": 3, "tag": "Extra practice", "sol": "Condense: ln(x(x − 2)) = ln 15, so x² − 2x − 15 = 0 and (x − 5)(x + 3) = 0. x = −3 makes ln x undefined: x = 5 only. 17/2 comes from adding the insides (x + x − 2 = 15), which is not a log rule."}, {"kind": "blank", "p": "Solve: log(x + 21) + log x = 2.", "tag": "Extra practice", "marks": "", "flat": [{"t": "x(x + 21) = 10<sup>2</sup>, so x<sup>2</sup> + 21x − __B1__ = 0", "a": {"B1": "100"}}, {"t": "The valid solution is x = __B1__", "a": {"B1": "4"}}], "sol": "Condense and rewrite: log(x(x + 21)) = 2 ⇒ x² + 21x = 100.\n(x + 25)(x − 4) = 0. x = −25 makes log x undefined, so x = 4. Check: log 25 + log 4 = log 100 = 2 ✓."}, {"kind": "blank", "p": "Challenge: solve e²ˣ − 5eˣ + 6 = 0.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Let u = e<sup>x</sup>: u<sup>2</sup> − 5u + 6 = 0, so u = 2 or u = __B1__", "a": {"B1": "3"}}, {"t": "The smaller solution: x = __B1__ (exact)", "a": {"B1": "ln(2)"}, "expr": "calc"}, {"t": "The larger solution: x = __B1__ (exact)", "a": {"B1": "ln(3)"}, "expr": "calc"}], "sol": "(u − 2)(u − 3) = 0.\neˣ = 2 ⇒ x = ln 2 ≈ 0.693.\neˣ = 3 ⇒ x = ln 3 ≈ 1.099. Both are valid, since 2 and 3 are positive."}, {"kind": "mcq", "text": "Challenge: solve 4ˣ − 2ˣ⁺¹ − 8 = 0.", "opts": ["x = 2 or x = −1", "x = 3", "x = 4", "x = 2"], "correct": 3, "tag": "Extra practice", "sol": "Let u = 2ˣ, so 4ˣ = u² and 2ˣ⁺¹ = 2u: u² − 2u − 8 = 0, (u − 4)(u + 2) = 0. 2ˣ = 4 gives x = 2; 2ˣ = −2 is impossible because 2ˣ > 0. x = 4 is the value of u, not x."}]}, {"id": "s3", "label": "2.3 · Graphs of exponential & log functions", "sub": "Properties and transformations · Test Review Q9, Q10, Q22–25 · Graphing Worksheet + extra practice", "slides": [{"kind": "mcq", "text": "How do you tell growth or decay for (a) y = abˣ and (b) y = eˣ?", "opts": ["(a) growth if a > 1, decay if 0 < a < 1; (b) growth, because e > 1", "(a) growth if b > 1, decay if 0 < b < 1; (b) decay, because e is less than 1", "(a) growth if b > 0, decay if b < 0; (b) growth", "(a) growth if b > 1, decay if 0 < b < 1 (with a > 0); (b) growth, because e ≈ 2.718 > 1"], "correct": 3, "tag": "Test Review · Q9(a, b)", "sol": "The base b is the factor applied each time x goes up by 1, so b decides: b > 1 multiplies up (growth), 0 < b < 1 multiplies down (decay); a is only the starting value. For y = eˣ the base is e ≈ 2.718 > 1, so it is growth. A base of an exponential must be positive, so 'b < 0' is not possible."}, {"kind": "blank", "p": "How does the graph of the second function compare to the graph of the first? Give the shifts.", "tag": "Test Review · Q10(a, b, c)", "marks": "", "flat": [{"t": "(a) f(x) = 3<sup>x</sup> → f(x) = 3<sup>x − 1</sup> + 4: shift __B1__ unit right and __B2__ units up", "a": {"B1": "1", "B2": "4"}}, {"t": "(b) f(x) = (1/4)<sup>x</sup> → f(x) = (1/4)<sup>x</sup> − 5: shift __B1__ units down", "a": {"B1": "5"}}, {"t": "(c) f(x) = log<sub>4</sub> x → f(x) = log<sub>4</sub>(x − 1) + 2: shift __B1__ unit right and __B2__ units up", "a": {"B1": "1", "B2": "2"}}], "sol": "x − 1 in the exponent moves the graph right 1; + 4 moves it up 4 (the asymptote moves to y = 4).\n− 5 outside moves it down 5 (asymptote y = −5); there is no horizontal shift.\nx − 1 inside the log moves it right 1 (asymptote x = 1); + 2 moves it up 2."}, {"kind": "blank", "p": "Graph f(x) = eˣ + 3 and find its properties.", "tag": "Test Review · Q22", "marks": "", "flat": [{"t": "Domain: __B1__ <span style=\"font-size:14px\">(type <i>all real numbers</i> or an interval)</span>", "a": {"B1": "all real numbers"}, "expr": "words", "accept": ["all reals", "all real", "real numbers", "reals", "r", "all real number", "any real number", "every real number", "(-inf,inf)", "(-infinity,infinity)", "all real values", "all x", "all y"]}, {"t": "Range: __B1__", "a": {"B1": "(3, ∞)"}, "expr": "words", "accept": ["(3,∞)", "(3,inf)", "(3,infinity)", "(3,oo)", "(3,+∞)", "(3,+inf)", "(3,+infinity)", "y>3", "3<y", "{y|y>3}", "f(x)>3", "3<f(x)", "{f(x)|f(x)>3}"]}, {"t": "Asymptote: y = __B1__", "a": {"B1": "3"}}, {"t": "y-intercept: (0, __B1__)", "a": {"B1": "4"}}, {"t": "x-intercept: __B1__ (a number, or none)", "a": {"B1": "none"}, "expr": "words", "accept": ["no", "none exist", "no intercept", "no x-intercept", "no y-intercept", "does not exist", "dne", "there is none", "nothing", "no solution"]}, {"t": "A second point: (1, __B1__) (exact)", "a": {"B1": "e+3"}, "expr": "calc"}], "sol": "eˣ is defined for all x: all real numbers.\neˣ > 0, so f(x) > 3: (3, ∞).\nAs x → −∞, eˣ → 0: horizontal asymptote y = 3.\nf(0) = e⁰ + 3 = 4.\nf(x) = 0 would need eˣ = −3, impossible: no x-intercept.\nf(1) = e + 3 ≈ 5.718. Sketch: the graph of eˣ moved up 3, rising from the line y = 3 through (0, 4) and (1, e + 3).", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">f(x) = e<sup>x</sup> + 3</div>"}, {"kind": "mcq", "text": "For f(x) = (1/3)ˣ⁻⁴ + 3, which list of properties is correct?", "opts": ["Domain all real numbers; range y > 3; asymptote y = 3; y-intercept (0, 3 + 1/81); points (4, 4) and (5, 6)", "Domain all real numbers; range y > 3; asymptote y = 3; y-intercept (0, 84); points (4, 4) and (3, 6)", "Domain all real numbers; range y > 0; asymptote y = 0; y-intercept (0, 81); points (4, 1) and (3, 3)", "Domain x > 4; range all real numbers; asymptote x = 4; no y-intercept; points (5, 3) and (7, 4)"], "correct": 1, "tag": "Test Review · Q23", "sol": "An exponential has domain all real numbers; (1/3)ˣ⁻⁴ > 0 so f > 3, with asymptote y = 3. f(0) = (1/3)⁻⁴ + 3 = 3⁴ + 3 = 84. Easy points: x = 4 gives (1/3)⁰ + 3 = 4 and x = 3 gives (1/3)⁻¹ + 3 = 6. There is no x-intercept, since f > 3. The base 1/3 < 1, so the graph falls from left to right toward y = 3. (1/3)⁻⁴ is 81, not 1/81.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">f(x) = (<span class=\"fq\"><span>1</span><span>3</span></span>)<sup>x − 4</sup> + 3</div>"}, {"kind": "blank", "p": "Graph f(x) = ln(x − 1) − 2 and find its properties.", "tag": "Test Review · Q24", "marks": "", "flat": [{"t": "Domain: __B1__", "a": {"B1": "(1, ∞)"}, "expr": "words", "accept": ["(1,∞)", "(1,inf)", "(1,infinity)", "(1,oo)", "(1,+∞)", "(1,+inf)", "(1,+infinity)", "x>1", "1<x", "{x|x>1}"]}, {"t": "Range: __B1__ <span style=\"font-size:14px\">(type <i>all real numbers</i> or an interval)</span>", "a": {"B1": "all real numbers"}, "expr": "words", "accept": ["all reals", "all real", "real numbers", "reals", "r", "all real number", "any real number", "every real number", "(-inf,inf)", "(-infinity,infinity)", "all real values", "all x", "all y"]}, {"t": "Asymptote: x = __B1__", "a": {"B1": "1"}}, {"t": "x-intercept: (__B1__, 0) (exact)", "a": {"B1": "1+e^2"}, "expr": "calc"}, {"t": "y-intercept: __B1__ (a number, or none)", "a": {"B1": "none"}, "expr": "words", "accept": ["no", "none exist", "no intercept", "no x-intercept", "no y-intercept", "does not exist", "dne", "there is none", "nothing", "no solution"]}, {"t": "Two points: (2, __B1__) and (1 + e, __B2__)", "a": {"B1": "-2", "B2": "-1"}}], "sol": "x − 1 > 0 ⇒ (1, ∞).\nA log takes every real value: all real numbers.\nx − 1 = 0 at x = 1: vertical asymptote x = 1.\nln(x − 1) = 2 ⇒ x − 1 = e² ⇒ x = 1 + e² ≈ 8.389.\nx = 0 is not in the domain: no y-intercept.\nln 1 − 2 = −2 and ln e − 2 = −1. Sketch: ln x moved right 1 and down 2.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">f(x) = ln(x − 1) − 2</div>"}, {"kind": "mcq", "text": "For f(x) = log₆(x + 3), which list of properties is correct?", "opts": ["Domain x > −3; range all real numbers; asymptote x = −3; x-intercept (−2, 0); y-intercept (0, log₆3 ≈ 0.613); points (−2, 0) and (3, 1)", "Domain all real numbers; range y > −3; asymptote y = −3; x-intercept (−2, 0); y-intercept (0, 1); points (0, 1) and (1, 6)", "Domain x > −3; range all real numbers; asymptote x = −3; x-intercept (1, 0); y-intercept (0, log₆3 ≈ 0.613); points (1, 0) and (6, 1)", "Domain x > 3; range all real numbers; asymptote x = 3; x-intercept (4, 0); no y-intercept; points (4, 0) and (9, 1)"], "correct": 0, "tag": "Test Review · Q25", "sol": "x + 3 > 0 gives x > −3, with the vertical asymptote x = −3 and range all real numbers. x-intercept: x + 3 = 1, x = −2. y-intercept: f(0) = log₆3 ≈ 0.613 (exact: log₆3 = ln 3/ln 6). Points: inside 1 at x = −2 gives (−2, 0), inside 6 at x = 3 gives (3, 1). (1, 0) is the parent's intercept, not shifted.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">f(x) = log<sub>6</sub>(x + 3)</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = 2log₃(x + 2) − 1. Domain, range, asymptote and direction.", "tag": "Graphing WS · y = 2log₃(x + 2) − 1 · Domain, range, asymptote, increasing/decreasing", "marks": "", "flat": [{"t": "Domain: __B1__", "a": {"B1": "(−2, ∞)"}, "expr": "words", "accept": ["(-2,∞)", "(-2,inf)", "(-2,infinity)", "(-2,oo)", "(-2,+∞)", "(-2,+inf)", "(-2,+infinity)", "x>-2", "-2<x", "{x|x>-2}"]}, {"t": "Range: __B1__ <span style=\"font-size:14px\">(type <i>all real numbers</i> or an interval)</span>", "a": {"B1": "all real numbers"}, "expr": "words", "accept": ["all reals", "all real", "real numbers", "reals", "r", "all real number", "any real number", "every real number", "(-inf,inf)", "(-infinity,infinity)", "all real values", "all x", "all y"]}, {"t": "Vertical asymptote: x = __B1__", "a": {"B1": "-2"}}, {"t": "On its whole domain the function is __B1__ (increasing / decreasing)", "a": {"B1": "increasing"}, "expr": "words", "accept": ["always increasing", "inc"]}], "sol": "The inside of the log must be positive: x + 2 > 0, so x > −2: (−2, ∞).\nEvery log function (with no restriction) takes every real value: range all real numbers.\nThe inside is 0 at x = −2, so the vertical asymptote is x = −2.\nBase 3 > 1 and the stretch factor 2 is positive, so it increases on (−2, ∞). Decreasing: nowhere.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = 2log<sub>3</sub>(x + 2) − 1</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = 2log₃(x + 2) − 1. Two points, y-intercept, boundedness and end behaviour.", "tag": "Graphing WS · y = 2log₃(x + 2) − 1 · Points, y-intercept, boundedness, end behaviour", "marks": "", "flat": [{"t": "Point 1: (−1, __B1__) · Point 2: (7, __B2__)", "a": {"B1": "-1", "B2": "3"}}, {"t": "y-intercept: (0, __B1__) (3 d.p.)", "a": {"B1": "0.262"}, "expr": "approx"}, {"t": "Boundedness: __B1__ (bounded above / bounded below / bounded / unbounded)", "a": {"B1": "unbounded"}, "expr": "words", "accept": ["not bounded", "neither", "unbounded above and below", "neither bounded above nor below"]}, {"t": "Left end: as x → −2<sup>+</sup>, y → __B1__", "a": {"B1": "−∞"}, "expr": "coord", "accept": ["-inf", "-Inf", "-INF", "-infinity", "-Infinity", "-oo", "negativeinfinity", "Negativeinfinity", "NegativeInfinity"]}, {"t": "Right end: as x → ∞, y → __B1__", "a": {"B1": "∞"}, "expr": "coord", "accept": ["inf", "Inf", "INF", "infinity", "Infinity", "+∞", "+inf", "+infinity", "+Infinity", "oo", "positiveinfinity", "Positiveinfinity", "PositiveInfinity"]}], "sol": "x = −1 makes the inside 1: 2log₃ 1 − 1 = −1. x = 7 makes it 9: 2 · 2 − 1 = 3.\ny = 2log₃ 2 − 1 = 2(ln 2/ln 3) − 1 ≈ 0.262.\nThe range is all real numbers, so there is no upper or lower bound: unbounded.\nNear the asymptote the log falls without bound: y → −∞.\nThe log keeps growing (slowly): y → ∞.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = 2log<sub>3</sub>(x + 2) − 1</div>"}, {"kind": "mcq", "text": "Graphing Worksheet: list the transformations from the parent function to y = 2log₃(x + 2) − 1.", "opts": ["Shift left 2, vertical shrink by a factor of ½, shift down 1", "Shift right 2, vertical stretch by a factor of 2, shift down 1", "Shift left 2, vertical stretch by a factor of 2, shift up 1", "Shift left 2, vertical stretch by a factor of 2, shift down 1"], "correct": 3, "tag": "Graphing WS · y = 2log₃(x + 2) − 1 · Transformations", "sol": "Compare with y = a·log₃(x − h) + k: x + 2 = x − (−2) is a shift left 2; a = 2 is a vertical stretch by 2; k = −1 is a shift down 1. The parent is y = log₃ x.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = 2log<sub>3</sub>(x + 2) − 1</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = ln(x + 4) + 2. Domain, range, asymptote and direction.", "tag": "Graphing WS · y = ln(x + 4) + 2 · Domain, range, asymptote, increasing/decreasing", "marks": "", "flat": [{"t": "Domain: __B1__", "a": {"B1": "(−4, ∞)"}, "expr": "words", "accept": ["(-4,∞)", "(-4,inf)", "(-4,infinity)", "(-4,oo)", "(-4,+∞)", "(-4,+inf)", "(-4,+infinity)", "x>-4", "-4<x", "{x|x>-4}"]}, {"t": "Range: __B1__ <span style=\"font-size:14px\">(type <i>all real numbers</i> or an interval)</span>", "a": {"B1": "all real numbers"}, "expr": "words", "accept": ["all reals", "all real", "real numbers", "reals", "r", "all real number", "any real number", "every real number", "(-inf,inf)", "(-infinity,infinity)", "all real values", "all x", "all y"]}, {"t": "Vertical asymptote: x = __B1__", "a": {"B1": "-4"}}, {"t": "On its whole domain the function is __B1__ (increasing / decreasing)", "a": {"B1": "increasing"}, "expr": "words", "accept": ["always increasing", "inc"]}], "sol": "x + 4 > 0 ⇒ x > −4: (−4, ∞).\nRange: all real numbers.\nx + 4 = 0 at x = −4.\nBase e > 1, no reflection: increasing on (−4, ∞); decreasing nowhere.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = ln(x + 4) + 2</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = ln(x + 4) + 2. Two points, y-intercept, boundedness and end behaviour.", "tag": "Graphing WS · y = ln(x + 4) + 2 · Points, y-intercept, boundedness, end behaviour", "marks": "", "flat": [{"t": "Point 1: (−3, __B1__) · Point 2: (e − 4, __B2__)", "a": {"B1": "2", "B2": "3"}}, {"t": "y-intercept: (0, __B1__) (3 d.p.)", "a": {"B1": "3.386"}, "expr": "approx"}, {"t": "Boundedness: __B1__ (bounded above / bounded below / bounded / unbounded)", "a": {"B1": "unbounded"}, "expr": "words", "accept": ["not bounded", "neither", "unbounded above and below", "neither bounded above nor below"]}, {"t": "Left end: as x → −4<sup>+</sup>, y → __B1__", "a": {"B1": "−∞"}, "expr": "coord", "accept": ["-inf", "-Inf", "-INF", "-infinity", "-Infinity", "-oo", "negativeinfinity", "Negativeinfinity", "NegativeInfinity"]}, {"t": "Right end: as x → ∞, y → __B1__", "a": {"B1": "∞"}, "expr": "coord", "accept": ["inf", "Inf", "INF", "infinity", "Infinity", "+∞", "+inf", "+infinity", "+Infinity", "oo", "positiveinfinity", "Positiveinfinity", "PositiveInfinity"]}], "sol": "x = −3: ln 1 + 2 = 2. x = e − 4: ln e + 2 = 3.\ny = ln 4 + 2 ≈ 3.386 (exact: ln 4 + 2).\nThe range is all real numbers: unbounded.\ny → −∞ as x approaches the asymptote from the right.\ny → ∞.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = ln(x + 4) + 2</div>"}, {"kind": "mcq", "text": "Graphing Worksheet: list the transformations from the parent function to y = ln(x + 4) + 2.", "opts": ["Shift right 4, shift up 2", "Shift left 4, shift down 2", "Shift left 4, shift up 2", "Shift left 2, shift up 4"], "correct": 2, "tag": "Graphing WS · y = ln(x + 4) + 2 · Transformations", "sol": "Parent y = ln x. x + 4 inside moves the graph left 4 (the asymptote moves from x = 0 to x = −4); + 2 outside moves it up 2. No stretch or reflection.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = ln(x + 4) + 2</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = f(x) = 2e²⁻ˣ − 6. Domain, range, asymptote and direction.", "tag": "Graphing WS · f(x) = 2e²⁻ˣ − 6 · Domain, range, asymptote, increasing/decreasing", "marks": "", "flat": [{"t": "Domain: __B1__ <span style=\"font-size:14px\">(type <i>all real numbers</i> or an interval)</span>", "a": {"B1": "all real numbers"}, "expr": "words", "accept": ["all reals", "all real", "real numbers", "reals", "r", "all real number", "any real number", "every real number", "(-inf,inf)", "(-infinity,infinity)", "all real values", "all x", "all y"]}, {"t": "Range: __B1__", "a": {"B1": "(−6, ∞)"}, "expr": "words", "accept": ["(-6,∞)", "(-6,inf)", "(-6,infinity)", "(-6,oo)", "(-6,+∞)", "(-6,+inf)", "(-6,+infinity)", "y>-6", "-6<y", "{y|y>-6}", "f(x)>-6", "-6<f(x)", "{f(x)|f(x)>-6}"]}, {"t": "Horizontal asymptote: y = __B1__", "a": {"B1": "-6"}}, {"t": "On its whole domain the function is __B1__ (increasing / decreasing)", "a": {"B1": "decreasing"}, "expr": "words", "accept": ["always decreasing", "dec"]}], "sol": "An exponential is defined for every x: all real numbers.\n2e²⁻ˣ > 0, so f(x) > −6: (−6, ∞).\nAs x → ∞, e²⁻ˣ → 0 and f → −6: y = −6.\ne²⁻ˣ = e² · (1/e)ˣ has base 1/e < 1, so f decreases on (−∞, ∞); increasing nowhere.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">f(x) = 2e<sup>2 − x</sup> − 6</div>"}, {"kind": "blank", "p": "Graphing Worksheet: f(x) = 2e²⁻ˣ − 6. Two points, y-intercept, boundedness and end behaviour.", "tag": "Graphing WS · f(x) = 2e²⁻ˣ − 6 · Points, y-intercept, boundedness, end behaviour", "marks": "", "flat": [{"t": "Point 1: (2, __B1__) · Point 2: (2 − ln 3, __B2__)", "a": {"B1": "-4", "B2": "0"}}, {"t": "y-intercept: (0, __B1__) (3 d.p.)", "a": {"B1": "8.778"}, "expr": "approx"}, {"t": "Boundedness: __B1__ (bounded above / bounded below / bounded / unbounded)", "a": {"B1": "bounded below"}, "expr": "words", "accept": ["bounded below by -6", "below", "bounded below only", "bounded below at -6", "bounded below y=-6", "lower bound -6", "bounded below, not above"]}, {"t": "Left end: as x → −∞, f(x) → __B1__", "a": {"B1": "∞"}, "expr": "coord", "accept": ["inf", "Inf", "INF", "infinity", "Infinity", "+∞", "+inf", "+infinity", "+Infinity", "oo", "positiveinfinity", "Positiveinfinity", "PositiveInfinity"]}, {"t": "Right end: as x → ∞, f(x) → __B1__", "a": {"B1": "−6"}, "expr": "coord", "accept": ["-6"]}], "sol": "x = 2: 2e⁰ − 6 = −4. x = 2 − ln 3: 2e to the power (ln 3) − 6 = 6 − 6 = 0 (this is the x-intercept, ≈ (0.901, 0)).\nf(0) = 2e² − 6 ≈ 8.778.\nf(x) > −6 for every x but grows without bound to the left: bounded below (by −6), not above.\nx → −∞ makes 2 − x → ∞, so f → ∞.\ne²⁻ˣ → 0, so f → −6.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">f(x) = 2e<sup>2 − x</sup> − 6</div>"}, {"kind": "mcq", "text": "Graphing Worksheet: list the transformations from the parent function to f(x) = 2e²⁻ˣ − 6.", "opts": ["Shift right 2, vertical stretch by 2, shift down 6 (no reflection)", "Reflect in the y-axis, then shift right 2, vertical stretch by 2, shift up 6", "Reflect in the x-axis, then shift right 2, vertical stretch by 2, shift down 6", "Reflect in the y-axis, then shift right 2, vertical stretch by 2, shift down 6"], "correct": 3, "tag": "Graphing WS · f(x) = 2e²⁻ˣ − 6 · Transformations", "sol": "Write 2 − x = −(x − 2), so f(x) = 2e⁻⁽ˣ⁻²⁾ − 6. From y = eˣ: reflect in the y-axis (e⁻ˣ), then shift right 2, stretch vertically by 2, and shift down 6. (Shifting left 2 first and then reflecting in the y-axis gives the same graph.)", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">f(x) = 2e<sup>2 − x</sup> − 6</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = −log₅(1 − x). Domain, range, asymptote and direction.", "tag": "Graphing WS · y = −log₅(1 − x) · Domain, range, asymptote, increasing/decreasing", "marks": "", "flat": [{"t": "Domain: __B1__", "a": {"B1": "(−∞, 1)"}, "expr": "words", "accept": ["(-∞,1)", "(-inf,1)", "(-infinity,1)", "(-oo,1)", "x<1", "1>x", "{x|x<1}"]}, {"t": "Range: __B1__ <span style=\"font-size:14px\">(type <i>all real numbers</i> or an interval)</span>", "a": {"B1": "all real numbers"}, "expr": "words", "accept": ["all reals", "all real", "real numbers", "reals", "r", "all real number", "any real number", "every real number", "(-inf,inf)", "(-infinity,infinity)", "all real values", "all x", "all y"]}, {"t": "Vertical asymptote: x = __B1__", "a": {"B1": "1"}}, {"t": "On its whole domain the function is __B1__ (increasing / decreasing)", "a": {"B1": "increasing"}, "expr": "words", "accept": ["always increasing", "inc"]}], "sol": "1 − x > 0 ⇒ x < 1: (−∞, 1).\nRange: all real numbers.\n1 − x = 0 at x = 1.\nAs x increases, 1 − x decreases, so log₅(1 − x) decreases, and the minus sign turns that into an increase: increasing on (−∞, 1); decreasing nowhere.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = −log<sub>5</sub>(1 − x)</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = −log₅(1 − x). Two points, y-intercept, boundedness and end behaviour.", "tag": "Graphing WS · y = −log₅(1 − x) · Points, y-intercept, boundedness, end behaviour", "marks": "", "flat": [{"t": "Point 1: (−4, __B1__) · Point 2: (0.8, __B2__)", "a": {"B1": "-1", "B2": "1"}}, {"t": "y-intercept: (0, __B1__)", "a": {"B1": "0"}}, {"t": "Boundedness: __B1__ (bounded above / bounded below / bounded / unbounded)", "a": {"B1": "unbounded"}, "expr": "words", "accept": ["not bounded", "neither", "unbounded above and below", "neither bounded above nor below"]}, {"t": "Left end: as x → −∞, y → __B1__", "a": {"B1": "−∞"}, "expr": "coord", "accept": ["-inf", "-Inf", "-INF", "-infinity", "-Infinity", "-oo", "negativeinfinity", "Negativeinfinity", "NegativeInfinity"]}, {"t": "Right end: as x → 1<sup>−</sup>, y → __B1__", "a": {"B1": "∞"}, "expr": "coord", "accept": ["inf", "Inf", "INF", "infinity", "Infinity", "+∞", "+inf", "+infinity", "+Infinity", "oo", "positiveinfinity", "Positiveinfinity", "PositiveInfinity"]}], "sol": "x = −4: −log₅ 5 = −1. x = 0.8: −log₅ 0.2 = −(−1) = 1.\nx = 0: −log₅ 1 = 0, so the graph passes through the origin (also the x-intercept).\nRange all real numbers: unbounded.\n1 − x → ∞, so log₅(1 − x) → ∞ and y → −∞.\n1 − x → 0⁺, so log₅(1 − x) → −∞ and y → ∞.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = −log<sub>5</sub>(1 − x)</div>"}, {"kind": "mcq", "text": "Graphing Worksheet: list the transformations from the parent function to y = −log₅(1 − x).", "opts": ["Reflect in the y-axis, shift right 5, reflect in the x-axis", "Reflect in the y-axis and shift right 1 only", "Reflect in the y-axis, shift right 1, reflect in the x-axis", "Shift right 1 and reflect in the x-axis only"], "correct": 2, "tag": "Graphing WS · y = −log₅(1 − x) · Transformations", "sol": "1 − x = −(x − 1), so y = −log₅(−(x − 1)). From y = log₅ x: reflect in the y-axis (log₅(−x)), shift right 1 (asymptote x = 1), then the outside minus reflects in the x-axis. The base 5 is not a shift.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = −log<sub>5</sub>(1 − x)</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = 4log(x − 1) + 2. Domain, range, asymptote and direction.", "tag": "Graphing WS · y = 4log(x − 1) + 2 · Domain, range, asymptote, increasing/decreasing", "marks": "", "flat": [{"t": "Domain: __B1__", "a": {"B1": "(1, ∞)"}, "expr": "words", "accept": ["(1,∞)", "(1,inf)", "(1,infinity)", "(1,oo)", "(1,+∞)", "(1,+inf)", "(1,+infinity)", "x>1", "1<x", "{x|x>1}"]}, {"t": "Range: __B1__ <span style=\"font-size:14px\">(type <i>all real numbers</i> or an interval)</span>", "a": {"B1": "all real numbers"}, "expr": "words", "accept": ["all reals", "all real", "real numbers", "reals", "r", "all real number", "any real number", "every real number", "(-inf,inf)", "(-infinity,infinity)", "all real values", "all x", "all y"]}, {"t": "Vertical asymptote: x = __B1__", "a": {"B1": "1"}}, {"t": "On its whole domain the function is __B1__ (increasing / decreasing)", "a": {"B1": "increasing"}, "expr": "words", "accept": ["always increasing", "inc"]}], "sol": "x − 1 > 0 ⇒ (1, ∞).\nRange: all real numbers.\nx − 1 = 0 at x = 1.\nlog is base 10 > 1 and 4 > 0: increasing on (1, ∞); decreasing nowhere.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = 4log(x − 1) + 2</div>"}, {"kind": "blank", "p": "Graphing Worksheet: y = 4log(x − 1) + 2. Two points, y-intercept, boundedness and end behaviour.", "tag": "Graphing WS · y = 4log(x − 1) + 2 · Points, y-intercept, boundedness, end behaviour", "marks": "", "flat": [{"t": "Point 1: (2, __B1__) · Point 2: (11, __B2__)", "a": {"B1": "2", "B2": "6"}}, {"t": "y-intercept: __B1__ (a number, or none)", "a": {"B1": "none"}, "expr": "words", "accept": ["no", "none exist", "no intercept", "no x-intercept", "no y-intercept", "does not exist", "dne", "there is none", "nothing", "no solution"]}, {"t": "Boundedness: __B1__ (bounded above / bounded below / bounded / unbounded)", "a": {"B1": "unbounded"}, "expr": "words", "accept": ["not bounded", "neither", "unbounded above and below", "neither bounded above nor below"]}, {"t": "Left end: as x → 1<sup>+</sup>, y → __B1__", "a": {"B1": "−∞"}, "expr": "coord", "accept": ["-inf", "-Inf", "-INF", "-infinity", "-Infinity", "-oo", "negativeinfinity", "Negativeinfinity", "NegativeInfinity"]}, {"t": "Right end: as x → ∞, y → __B1__", "a": {"B1": "∞"}, "expr": "coord", "accept": ["inf", "Inf", "INF", "infinity", "Infinity", "+∞", "+inf", "+infinity", "+Infinity", "oo", "positiveinfinity", "Positiveinfinity", "PositiveInfinity"]}], "sol": "x = 2: 4log 1 + 2 = 2. x = 11: 4log 10 + 2 = 6.\nx = 0 is not in the domain (0 − 1 < 0), so there is no y-intercept.\nUnbounded.\ny → −∞ near x = 1.\ny → ∞.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = 4log(x − 1) + 2</div>"}, {"kind": "mcq", "text": "Graphing Worksheet: list the transformations from the parent function to y = 4log(x − 1) + 2.", "opts": ["Shift right 1, vertical stretch by a factor of 4, shift up 2", "Shift left 1, vertical stretch by a factor of 4, shift up 2", "Shift right 1, vertical shrink by a factor of ¼, shift up 2", "Shift right 1, vertical stretch by a factor of 4, shift down 2"], "correct": 0, "tag": "Graphing WS · y = 4log(x − 1) + 2 · Transformations", "sol": "Parent y = log x (base 10). x − 1: right 1; a = 4: vertical stretch by 4; + 2: up 2.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">y = 4log(x − 1) + 2</div>"}, {"kind": "mcq", "text": "Which function shows exponential decay?", "opts": ["y = 0.5(1.2)ˣ", "y = 4ˣ", "y = 3(0.8)ˣ", "y = 2e⁰·¹ˣ"], "correct": 2, "tag": "Extra practice", "sol": "Decay needs a base between 0 and 1: 0.8. The bases 1.2, e⁰·¹ ≈ 1.105 and 4 are all greater than 1 (growth); the coefficient 0.5 does not matter."}, {"kind": "blank", "p": "g(x) = log₂(x − 3) + 1.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Domain: __B1__", "a": {"B1": "(3, ∞)"}, "expr": "words", "accept": ["(3,∞)", "(3,inf)", "(3,infinity)", "(3,oo)", "(3,+∞)", "(3,+inf)", "(3,+infinity)", "x>3", "3<x", "{x|x>3}"]}, {"t": "Vertical asymptote: x = __B1__", "a": {"B1": "3"}}, {"t": "x-intercept: (__B1__, 0)", "a": {"B1": "3.5"}}], "sol": "x − 3 > 0 ⇒ (3, ∞).\nx − 3 = 0 at x = 3.\nlog₂(x − 3) = −1 ⇒ x − 3 = 2⁻¹ = 0.5 ⇒ x = 3.5."}, {"kind": "mcq", "text": "Which equation matches the graph? (The dashed line is the asymptote.)", "opts": ["y = 2ˣ⁺¹ − 3", "y = −2ˣ⁺¹ − 3", "y = 2ˣ⁺¹ + 3", "y = 2ˣ⁻¹ − 3"], "correct": 0, "tag": "Extra practice", "sol": "The asymptote is y = −3, so k = −3. The graph passes through (−1, −2): 2⁻¹⁺¹ − 3 = 1 − 3 = −2 ✓, and through (0, −1) and (1, 1). 2ˣ⁻¹ − 3 gives −2.5 at x = 0, not −1.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 230\" role=\"img\" aria-label=\"An increasing exponential curve with a dashed horizontal asymptote; it passes through two marked lattice points\"><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"26.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"58.0\" y1=\"210.0\" x2=\"58.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"90.0\" y1=\"210.0\" x2=\"90.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"122.0\" y1=\"210.0\" x2=\"122.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"154.0\" y1=\"210.0\" x2=\"154.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"186.0\" y1=\"210.0\" x2=\"186.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"218.0\" y1=\"210.0\" x2=\"218.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"250.0\" y1=\"210.0\" x2=\"250.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"282.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"282.0\" y2=\"210.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"185.5\" x2=\"282.0\" y2=\"185.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"161.0\" x2=\"282.0\" y2=\"161.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"136.5\" x2=\"282.0\" y2=\"136.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"112.0\" x2=\"282.0\" y2=\"112.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"87.5\" x2=\"282.0\" y2=\"87.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"63.0\" x2=\"282.0\" y2=\"63.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"38.5\" x2=\"282.0\" y2=\"38.5\"/><line class=\"tk\" x1=\"26.0\" y1=\"14.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"ln\" x1=\"26.0\" y1=\"112.0\" x2=\"282.0\" y2=\"112.0\"/><text class=\"lb\" x=\"278.0\" y=\"106.0\" text-anchor=\"end\">x</text><line class=\"ln\" x1=\"186.0\" y1=\"210.0\" x2=\"186.0\" y2=\"14.0\"/><text class=\"lb\" x=\"192.0\" y=\"24.0\" text-anchor=\"start\">y</text><text class=\"lb\" x=\"58.0\" y=\"126.0\" text-anchor=\"middle\">−4</text><text class=\"lb\" x=\"250.0\" y=\"126.0\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"181.0\" y=\"165.0\" text-anchor=\"end\">−2</text><text class=\"lb\" x=\"181.0\" y=\"67.0\" text-anchor=\"end\">2</text><line class=\"ln hid\" x1=\"26.0\" y1=\"185.5\" x2=\"282.0\" y2=\"185.5\"/><polyline class=\"arm\" points=\"26.0,184.0 26.2,184.0 26.4,184.0 26.6,183.9 26.9,183.9 27.1,183.9 27.3,183.9 27.5,183.9 27.7,183.9 27.9,183.9 28.1,183.9 28.3,183.9 28.6,183.9 28.8,183.9 29.0,183.9 29.2,183.9 29.4,183.9 29.6,183.8 29.8,183.8 30.1,183.8 30.3,183.8 30.5,183.8 30.7,183.8 30.9,183.8 31.1,183.8 31.3,183.8 31.5,183.8 31.8,183.8 32.0,183.8 32.2,183.7 32.4,183.7 32.6,183.7 32.8,183.7 33.0,183.7 33.3,183.7 33.5,183.7 33.7,183.7 33.9,183.7 34.1,183.7 34.3,183.7 34.5,183.7 34.7,183.6 35.0,183.6 35.2,183.6 35.4,183.6 35.6,183.6 35.8,183.6 36.0,183.6 36.2,183.6 36.5,183.6 36.7,183.6 36.9,183.6 37.1,183.6 37.3,183.5 37.5,183.5 37.7,183.5 37.9,183.5 38.2,183.5 38.4,183.5 38.6,183.5 38.8,183.5 39.0,183.5 39.2,183.5 39.4,183.5 39.7,183.4 39.9,183.4 40.1,183.4 40.3,183.4 40.5,183.4 40.7,183.4 40.9,183.4 41.1,183.4 41.4,183.4 41.6,183.4 41.8,183.3 42.0,183.3 42.2,183.3 42.4,183.3 42.6,183.3 42.9,183.3 43.1,183.3 43.3,183.3 43.5,183.3 43.7,183.3 43.9,183.2 44.1,183.2 44.3,183.2 44.6,183.2 44.8,183.2 45.0,183.2 45.2,183.2 45.4,183.2 45.6,183.2 45.8,183.1 46.1,183.1 46.3,183.1 46.5,183.1 46.7,183.1 46.9,183.1 47.1,183.1 47.3,183.1 47.5,183.1 47.8,183.0 48.0,183.0 48.2,183.0 48.4,183.0 48.6,183.0 48.8,183.0 49.0,183.0 49.3,183.0 49.5,183.0 49.7,182.9 49.9,182.9 50.1,182.9 50.3,182.9 50.5,182.9 50.7,182.9 51.0,182.9 51.2,182.9 51.4,182.8 51.6,182.8 51.8,182.8 52.0,182.8 52.2,182.8 52.5,182.8 52.7,182.8 52.9,182.8 53.1,182.7 53.3,182.7 53.5,182.7 53.7,182.7 53.9,182.7 54.2,182.7 54.4,182.7 54.6,182.7 54.8,182.6 55.0,182.6 55.2,182.6 55.4,182.6 55.7,182.6 55.9,182.6 56.1,182.6 56.3,182.5 56.5,182.5 56.7,182.5 56.9,182.5 57.1,182.5 57.4,182.5 57.6,182.5 57.8,182.5 58.0,182.4 58.2,182.4 58.4,182.4 58.6,182.4 58.9,182.4 59.1,182.4 59.3,182.4 59.5,182.3 59.7,182.3 59.9,182.3 60.1,182.3 60.3,182.3 60.6,182.3 60.8,182.2 61.0,182.2 61.2,182.2 61.4,182.2 61.6,182.2 61.8,182.2 62.1,182.2 62.3,182.1 62.5,182.1 62.7,182.1 62.9,182.1 63.1,182.1 63.3,182.1 63.5,182.0 63.8,182.0 64.0,182.0 64.2,182.0 64.4,182.0 64.6,182.0 64.8,181.9 65.0,181.9 65.3,181.9 65.5,181.9 65.7,181.9 65.9,181.9 66.1,181.8 66.3,181.8 66.5,181.8 66.7,181.8 67.0,181.8 67.2,181.8 67.4,181.7 67.6,181.7 67.8,181.7 68.0,181.7 68.2,181.7 68.5,181.7 68.7,181.6 68.9,181.6 69.1,181.6 69.3,181.6 69.5,181.6 69.7,181.6 69.9,181.5 70.2,181.5 70.4,181.5 70.6,181.5 70.8,181.5 71.0,181.4 71.2,181.4 71.4,181.4 71.7,181.4 71.9,181.4 72.1,181.3 72.3,181.3 72.5,181.3 72.7,181.3 72.9,181.3 73.1,181.2 73.4,181.2 73.6,181.2 73.8,181.2 74.0,181.2 74.2,181.1 74.4,181.1 74.6,181.1 74.9,181.1 75.1,181.1 75.3,181.0 75.5,181.0 75.7,181.0 75.9,181.0 76.1,181.0 76.3,180.9 76.6,180.9 76.8,180.9 77.0,180.9 77.2,180.9 77.4,180.8 77.6,180.8 77.8,180.8 78.1,180.8 78.3,180.7 78.5,180.7 78.7,180.7 78.9,180.7 79.1,180.7 79.3,180.6 79.5,180.6 79.8,180.6 80.0,180.6 80.2,180.5 80.4,180.5 80.6,180.5 80.8,180.5 81.0,180.5 81.3,180.4 81.5,180.4 81.7,180.4 81.9,180.4 82.1,180.3 82.3,180.3 82.5,180.3 82.7,180.3 83.0,180.2 83.2,180.2 83.4,180.2 83.6,180.2 83.8,180.1 84.0,180.1 84.2,180.1 84.5,180.1 84.7,180.0 84.9,180.0 85.1,180.0 85.3,180.0 85.5,179.9 85.7,179.9 85.9,179.9 86.2,179.9 86.4,179.8 86.6,179.8 86.8,179.8 87.0,179.8 87.2,179.7 87.4,179.7 87.7,179.7 87.9,179.7 88.1,179.6 88.3,179.6 88.5,179.6 88.7,179.5 88.9,179.5 89.1,179.5 89.4,179.5 89.6,179.4 89.8,179.4 90.0,179.4 90.2,179.3 90.4,179.3 90.6,179.3 90.9,179.3 91.1,179.2 91.3,179.2 91.5,179.2 91.7,179.1 91.9,179.1 92.1,179.1 92.3,179.1 92.6,179.0 92.8,179.0 93.0,179.0 93.2,178.9 93.4,178.9 93.6,178.9 93.8,178.8 94.1,178.8 94.3,178.8 94.5,178.8 94.7,178.7 94.9,178.7 95.1,178.7 95.3,178.6 95.5,178.6 95.8,178.6 96.0,178.5 96.2,178.5 96.4,178.5 96.6,178.4 96.8,178.4 97.0,178.4 97.3,178.3 97.5,178.3 97.7,178.3 97.9,178.2 98.1,178.2 98.3,178.2 98.5,178.1 98.7,178.1 99.0,178.1 99.2,178.0 99.4,178.0 99.6,178.0 99.8,177.9 100.0,177.9 100.2,177.9 100.5,177.8 100.7,177.8 100.9,177.7 101.1,177.7 101.3,177.7 101.5,177.6 101.7,177.6 101.9,177.6 102.2,177.5 102.4,177.5 102.6,177.5 102.8,177.4 103.0,177.4 103.2,177.3 103.4,177.3 103.7,177.3 103.9,177.2 104.1,177.2 104.3,177.2 104.5,177.1 104.7,177.1 104.9,177.0 105.1,177.0 105.4,177.0 105.6,176.9 105.8,176.9 106.0,176.8 106.2,176.8 106.4,176.8 106.6,176.7 106.9,176.7 107.1,176.6 107.3,176.6 107.5,176.6 107.7,176.5 107.9,176.5 108.1,176.4 108.3,176.4 108.6,176.3 108.8,176.3 109.0,176.3 109.2,176.2 109.4,176.2 109.6,176.1 109.8,176.1 110.1,176.0 110.3,176.0 110.5,176.0 110.7,175.9 110.9,175.9 111.1,175.8 111.3,175.8 111.5,175.7 111.8,175.7 112.0,175.6 112.2,175.6 112.4,175.5 112.6,175.5 112.8,175.5 113.0,175.4 113.3,175.4 113.5,175.3 113.7,175.3 113.9,175.2 114.1,175.2 114.3,175.1 114.5,175.1 114.7,175.0 115.0,175.0 115.2,174.9 115.4,174.9 115.6,174.8 115.8,174.8 116.0,174.7 116.2,174.7 116.5,174.6 116.7,174.6 116.9,174.5 117.1,174.5 117.3,174.4 117.5,174.4 117.7,174.3 117.9,174.3 118.2,174.2 118.4,174.2 118.6,174.1 118.8,174.1 119.0,174.0 119.2,174.0 119.4,173.9 119.7,173.9 119.9,173.8 120.1,173.7 120.3,173.7 120.5,173.6 120.7,173.6 120.9,173.5 121.1,173.5 121.4,173.4 121.6,173.4 121.8,173.3 122.0,173.2 122.2,173.2 122.4,173.1 122.6,173.1 122.9,173.0 123.1,173.0 123.3,172.9 123.5,172.8 123.7,172.8 123.9,172.7 124.1,172.7 124.3,172.6 124.6,172.6 124.8,172.5 125.0,172.4 125.2,172.4 125.4,172.3 125.6,172.2 125.8,172.2 126.1,172.1 126.3,172.1 126.5,172.0 126.7,171.9 126.9,171.9 127.1,171.8 127.3,171.7 127.5,171.7 127.8,171.6 128.0,171.6 128.2,171.5 128.4,171.4 128.6,171.4 128.8,171.3 129.0,171.2 129.3,171.2 129.5,171.1 129.7,171.0 129.9,171.0 130.1,170.9 130.3,170.8 130.5,170.8 130.7,170.7 131.0,170.6 131.2,170.6 131.4,170.5 131.6,170.4 131.8,170.3 132.0,170.3 132.2,170.2 132.5,170.1 132.7,170.1 132.9,170.0 133.1,169.9 133.3,169.9 133.5,169.8 133.7,169.7 133.9,169.6 134.2,169.6 134.4,169.5 134.6,169.4 134.8,169.3 135.0,169.3 135.2,169.2 135.4,169.1 135.7,169.0 135.9,169.0 136.1,168.9 136.3,168.8 136.5,168.7 136.7,168.6 136.9,168.6 137.1,168.5 137.4,168.4 137.6,168.3 137.8,168.3 138.0,168.2 138.2,168.1 138.4,168.0 138.6,167.9 138.9,167.9 139.1,167.8 139.3,167.7 139.5,167.6 139.7,167.5 139.9,167.4 140.1,167.4 140.3,167.3 140.6,167.2 140.8,167.1 141.0,167.0 141.2,166.9 141.4,166.8 141.6,166.8 141.8,166.7 142.1,166.6 142.3,166.5 142.5,166.4 142.7,166.3 142.9,166.2 143.1,166.1 143.3,166.1 143.5,166.0 143.8,165.9 144.0,165.8 144.2,165.7 144.4,165.6 144.6,165.5 144.8,165.4 145.0,165.3 145.3,165.2 145.5,165.1 145.7,165.0 145.9,164.9 146.1,164.9 146.3,164.8 146.5,164.7 146.7,164.6 147.0,164.5 147.2,164.4 147.4,164.3 147.6,164.2 147.8,164.1 148.0,164.0 148.2,163.9 148.5,163.8 148.7,163.7 148.9,163.6 149.1,163.5 149.3,163.4 149.5,163.3 149.7,163.2 149.9,163.1 150.2,163.0 150.4,162.9 150.6,162.7 150.8,162.6 151.0,162.5 151.2,162.4 151.4,162.3 151.7,162.2 151.9,162.1 152.1,162.0 152.3,161.9 152.5,161.8 152.7,161.7 152.9,161.6 153.1,161.4 153.4,161.3 153.6,161.2 153.8,161.1 154.0,161.0 154.2,160.9 154.4,160.8 154.6,160.7 154.9,160.5 155.1,160.4 155.3,160.3 155.5,160.2 155.7,160.1 155.9,160.0 156.1,159.8 156.3,159.7 156.6,159.6 156.8,159.5 157.0,159.4 157.2,159.2 157.4,159.1 157.6,159.0 157.8,158.9 158.1,158.8 158.3,158.6 158.5,158.5 158.7,158.4 158.9,158.3 159.1,158.1 159.3,158.0 159.5,157.9 159.8,157.7 160.0,157.6 160.2,157.5 160.4,157.4 160.6,157.2 160.8,157.1 161.0,157.0 161.3,156.8 161.5,156.7 161.7,156.6 161.9,156.4 162.1,156.3 162.3,156.2 162.5,156.0 162.7,155.9 163.0,155.8 163.2,155.6 163.4,155.5 163.6,155.3 163.8,155.2 164.0,155.1 164.2,154.9 164.5,154.8 164.7,154.6 164.9,154.5 165.1,154.3 165.3,154.2 165.5,154.1 165.7,153.9 165.9,153.8 166.2,153.6 166.4,153.5 166.6,153.3 166.8,153.2 167.0,153.0 167.2,152.9 167.4,152.7 167.7,152.6 167.9,152.4 168.1,152.3 168.3,152.1 168.5,152.0 168.7,151.8 168.9,151.6 169.1,151.5 169.4,151.3 169.6,151.2 169.8,151.0 170.0,150.9 170.2,150.7 170.4,150.5 170.6,150.4 170.9,150.2 171.1,150.0 171.3,149.9 171.5,149.7 171.7,149.5 171.9,149.4 172.1,149.2 172.3,149.0 172.6,148.9 172.8,148.7 173.0,148.5 173.2,148.4 173.4,148.2 173.6,148.0 173.8,147.8 174.1,147.7 174.3,147.5 174.5,147.3 174.7,147.1 174.9,147.0 175.1,146.8 175.3,146.6 175.5,146.4 175.8,146.2 176.0,146.1 176.2,145.9 176.4,145.7 176.6,145.5 176.8,145.3 177.0,145.1 177.3,145.0 177.5,144.8 177.7,144.6 177.9,144.4 178.1,144.2 178.3,144.0 178.5,143.8 178.7,143.6 179.0,143.4 179.2,143.2 179.4,143.0 179.6,142.8 179.8,142.6 180.0,142.4 180.2,142.2 180.5,142.0 180.7,141.8 180.9,141.6 181.1,141.4 181.3,141.2 181.5,141.0 181.7,140.8 181.9,140.6 182.2,140.4 182.4,140.2 182.6,140.0 182.8,139.8 183.0,139.6 183.2,139.4 183.4,139.1 183.7,138.9 183.9,138.7 184.1,138.5 184.3,138.3 184.5,138.1 184.7,137.8 184.9,137.6 185.1,137.4 185.4,137.2 185.6,137.0 185.8,136.7 186.0,136.5 186.2,136.3 186.4,136.0 186.6,135.8 186.9,135.6 187.1,135.4 187.3,135.1 187.5,134.9 187.7,134.7 187.9,134.4 188.1,134.2 188.3,133.9 188.6,133.7 188.8,133.5 189.0,133.2 189.2,133.0 189.4,132.7 189.6,132.5 189.8,132.2 190.1,132.0 190.3,131.8 190.5,131.5 190.7,131.3 190.9,131.0 191.1,130.8 191.3,130.5 191.5,130.2 191.8,130.0 192.0,129.7 192.2,129.5 192.4,129.2 192.6,129.0 192.8,128.7 193.0,128.4 193.3,128.2 193.5,127.9 193.7,127.6 193.9,127.4 194.1,127.1 194.3,126.8 194.5,126.6 194.7,126.3 195.0,126.0 195.2,125.7 195.4,125.5 195.6,125.2 195.8,124.9 196.0,124.6 196.2,124.3 196.5,124.0 196.7,123.8 196.9,123.5 197.1,123.2 197.3,122.9 197.5,122.6 197.7,122.3 197.9,122.0 198.2,121.7 198.4,121.4 198.6,121.1 198.8,120.8 199.0,120.5 199.2,120.2 199.4,119.9 199.7,119.6 199.9,119.3 200.1,119.0 200.3,118.7 200.5,118.4 200.7,118.1 200.9,117.8 201.1,117.5 201.4,117.2 201.6,116.8 201.8,116.5 202.0,116.2 202.2,115.9 202.4,115.6 202.6,115.2 202.9,114.9 203.1,114.6 203.3,114.3 203.5,113.9 203.7,113.6 203.9,113.3 204.1,112.9 204.3,112.6 204.6,112.3 204.8,111.9 205.0,111.6 205.2,111.2 205.4,110.9 205.6,110.5 205.8,110.2 206.1,109.8 206.3,109.5 206.5,109.1 206.7,108.8 206.9,108.4 207.1,108.1 207.3,107.7 207.5,107.4 207.8,107.0 208.0,106.6 208.2,106.3 208.4,105.9 208.6,105.5 208.8,105.2 209.0,104.8 209.3,104.4 209.5,104.0 209.7,103.7 209.9,103.3 210.1,102.9 210.3,102.5 210.5,102.1 210.7,101.7 211.0,101.4 211.2,101.0 211.4,100.6 211.6,100.2 211.8,99.8 212.0,99.4 212.2,99.0 212.5,98.6 212.7,98.2 212.9,97.8 213.1,97.4 213.3,97.0 213.5,96.6 213.7,96.2 213.9,95.7 214.2,95.3 214.4,94.9 214.6,94.5 214.8,94.1 215.0,93.6 215.2,93.2 215.4,92.8 215.7,92.4 215.9,91.9 216.1,91.5 216.3,91.1 216.5,90.6 216.7,90.2 216.9,89.7 217.1,89.3 217.4,88.8 217.6,88.4 217.8,88.0 218.0,87.5 218.2,87.0 218.4,86.6 218.6,86.1 218.9,85.7 219.1,85.2 219.3,84.7 219.5,84.3 219.7,83.8 219.9,83.3 220.1,82.9 220.3,82.4 220.6,81.9 220.8,81.4 221.0,81.0 221.2,80.5 221.4,80.0 221.6,79.5 221.8,79.0 222.1,78.5 222.3,78.0 222.5,77.5 222.7,77.0 222.9,76.5 223.1,76.0 223.3,75.5 223.5,75.0 223.8,74.5 224.0,74.0 224.2,73.4 224.4,72.9 224.6,72.4 224.8,71.9 225.0,71.4 225.3,70.8 225.5,70.3 225.7,69.8 225.9,69.2 226.1,68.7 226.3,68.1 226.5,67.6 226.7,67.1 227.0,66.5 227.2,66.0 227.4,65.4 227.6,64.8 227.8,64.3 228.0,63.7 228.2,63.2 228.5,62.6 228.7,62.0 228.9,61.5 229.1,60.9 229.3,60.3 229.5,59.7 229.7,59.1 229.9,58.6 230.2,58.0 230.4,57.4 230.6,56.8 230.8,56.2 231.0,55.6 231.2,55.0 231.4,54.4 231.7,53.8 231.9,53.2 232.1,52.6 232.3,51.9 232.5,51.3 232.7,50.7 232.9,50.1 233.1,49.4 233.4,48.8 233.6,48.2 233.8,47.5 234.0,46.9 234.2,46.3 234.4,45.6 234.6,45.0 234.9,44.3 235.1,43.7 235.3,43.0 235.5,42.4 235.7,41.7 235.9,41.0 236.1,40.4 236.3,39.7 236.6,39.0 236.8,38.3 237.0,37.6 237.2,37.0 237.4,36.3 237.6,35.6 237.8,34.9 238.1,34.2 238.3,33.5 238.5,32.8 238.7,32.1 238.9,31.4 239.1,30.7 239.3,29.9 239.5,29.2 239.8,28.5 240.0,27.8 240.2,27.0 240.4,26.3 240.6,25.6 240.8,24.8 241.0,24.1 241.3,23.3 241.5,22.6 241.7,21.8 241.9,21.1 242.1,20.3 242.3,19.5 242.5,18.8 242.7,18.0 243.0,17.2 243.2,16.4 243.4,15.7 243.6,14.9 243.8,14.1 244.0,14.0 244.2,14.0 244.5,14.0 244.7,14.0 244.9,14.0 245.1,14.0 245.3,14.0 245.5,14.0 245.7,14.0 245.9,14.0 246.2,14.0 246.4,14.0 246.6,14.0 246.8,14.0 247.0,14.0\"/><circle class=\"pt\" cx=\"154.0\" cy=\"161.0\" r=\"3.2\"/><circle class=\"pt\" cx=\"186.0\" cy=\"136.5\" r=\"3.2\"/><circle class=\"pt\" cx=\"218.0\" cy=\"87.5\" r=\"3.2\"/></svg></div>"}, {"kind": "blank", "p": "f(x) = eˣ⁻² + 1. Find the inverse function.", "tag": "Extra practice", "marks": "", "flat": [{"t": "f⁻¹(x) = __B1__", "a": {"B1": "ln(x-1)+2"}, "expr": "calc"}, {"t": "Domain of f⁻¹: __B1__", "a": {"B1": "(1, ∞)"}, "expr": "words", "accept": ["(1,∞)", "(1,inf)", "(1,infinity)", "(1,oo)", "(1,+∞)", "(1,+inf)", "(1,+infinity)", "x>1", "1<x", "{x|x>1}"]}], "sol": "Swap x and y: x = eʸ⁻² + 1 ⇒ eʸ⁻² = x − 1 ⇒ y − 2 = ln(x − 1) ⇒ f⁻¹(x) = ln(x − 1) + 2.\nThe domain of f⁻¹ is the range of f: eˣ⁻² + 1 > 1, so (1, ∞)."}, {"kind": "mcq", "text": "Which transformations take y = log x to y = −3log(x + 5)?", "opts": ["Shift right 5, vertical stretch by 3, reflect in the x-axis", "Shift left 5, vertical stretch by 3, reflect in the x-axis", "Shift left 5, vertical shrink by ⅓, reflect in the x-axis", "Shift left 5, vertical stretch by 3, reflect in the y-axis"], "correct": 1, "tag": "Extra practice", "sol": "x + 5 inside: left 5. a = −3: stretch by 3 and reflect in the x-axis (the minus is outside the log)."}, {"kind": "blank", "p": "Challenge: an exponential y = a·bˣ passes through (1, 6) and (3, 54). Find a and b (b > 0).", "tag": "Extra practice", "marks": "", "flat": [{"t": "Divide the equations: b<sup>2</sup> = 54/6, so b = __B1__", "a": {"B1": "3"}}, {"t": "a = __B1__", "a": {"B1": "2"}}], "sol": "ab³ / (ab) = b² = 9, so b = 3 (b must be positive).\nab = 6 ⇒ a = 2. Check: 2 · 3³ = 54 ✓."}]}, {"id": "s4", "label": "2.4 · Growth, decay & interest", "sub": "Interest, y = neᵏᵗ, half-life, depreciation · 12-8 Q1–8 · Unit 2 WP Q1 + extra practice", "slides": [{"kind": "blank", "p": "Suppose $500 is invested at 6% annual interest compounded twice a year. When will the investment be worth $1000?", "tag": "12-8 · Q1", "marks": "", "flat": [{"t": "Each half-year the balance is multiplied by 1 + 0.06/2 = __B1__", "a": {"B1": "1.03"}}, {"t": "500(1.03)<sup>2t</sup> = 1000, so (1.03)<sup>2t</sup> = __B1__", "a": {"B1": "2"}}, {"t": "t ≈ __B1__ years (3 d.p.)", "a": {"B1": "11.725"}, "expr": "approx"}], "sol": "A = P(1 + r/n)ⁿᵗ with r = 0.06 and n = 2: 1 + 0.03 = 1.03.\nDivide both sides by 500.\n2t ln 1.03 = ln 2 ⇒ t = ln 2 / (2 ln 1.03) ≈ 11.725 years. Interest is paid every half-year, so the balance first reaches $1000 at the 24th payment, after 12 years."}, {"kind": "blank", "p": "Suppose $500 is invested at 6% annual interest compounded continuously. When will the investment be worth $1000?", "tag": "12-8 · Q2", "marks": "", "flat": [{"t": "500e<sup>0.06t</sup> = 1000, so e<sup>0.06t</sup> = __B1__", "a": {"B1": "2"}}, {"t": "t = __B1__ years (exact)", "a": {"B1": "ln(2)/0.06"}, "expr": "calc"}, {"t": "t ≈ __B1__ years (3 d.p.)", "a": {"B1": "11.552"}, "expr": "approx"}], "sol": "A = Peʳᵗ; divide by 500.\n0.06t = ln 2 ⇒ t = ln 2 / 0.06.\n≈ 11.552 years, a little sooner than with semiannual compounding."}, {"kind": "mcq", "text": "An organism of a certain type can grow from 30 to 195 organisms in 5 hours. Find k for the growth formula y = neᵏᵗ.", "opts": ["k = 6.5/5 = 1.3", "k = ln(6.5)/5 ≈ 0.374", "k = ln(165)/5 ≈ 1.021", "k = 5 ln 6.5 ≈ 9.359"], "correct": 1, "tag": "12-8 · Q3", "sol": "195 = 30e⁵ᵏ ⇒ e⁵ᵏ = 6.5 ⇒ 5k = ln 6.5 ⇒ k = ln(6.5)/5 ≈ 0.374 per hour. Using the increase 165 instead of the ratio 6.5, or forgetting the ln, are the usual slips."}, {"kind": "blank", "p": "For a certain strain of bacteria, k is 0.825 when t is measured in days. How long will it take 20 bacteria to increase to 2000?", "tag": "12-8 · Q4", "marks": "", "flat": [{"t": "20e<sup>0.825t</sup> = 2000, so e<sup>0.825t</sup> = __B1__", "a": {"B1": "100"}}, {"t": "t ≈ __B1__ days (3 d.p.)", "a": {"B1": "5.582"}, "expr": "approx"}], "sol": "y = neᵏᵗ with n = 20 and k = 0.825; divide by 20.\n0.825t = ln 100 ⇒ t = ln 100 / 0.825 ≈ 5.582 days."}, {"kind": "mcq", "text": "An investment service promises to triple your money in 12 years. Assuming continuous compounding of interest, what rate of interest is needed?", "opts": ["r = 3 to the power 1/12 − 1 ≈ 9.587%", "r = 3/12 = 25%", "r = 12/ln 3 ≈ 1092.3%", "r = ln(3)/12 ≈ 9.155%"], "correct": 3, "tag": "12-8 · Q5", "sol": "Pe¹²ʳ = 3P ⇒ e¹²ʳ = 3 ⇒ r = ln(3)/12 ≈ 0.09155, about 9.155% per year. 3 to the power 1/12 − 1 is the rate for annual (not continuous) compounding."}, {"kind": "blank", "p": "A substance decomposes radioactively. Its half-life is 32 years. Find the constant k in the decay formula y = neᵏᵗ.", "tag": "12-8 · Q6", "marks": "", "flat": [{"t": "e<sup>32k</sup> = ½, so k = __B1__ (exact)", "a": {"B1": "-ln(2)/32"}, "expr": "calc"}, {"t": "k ≈ __B1__ (4 decimal places)", "a": {"B1": "-0.0217"}, "expr": "approx", "accept": ["-0.022", "-0.02166"]}], "sol": "After one half-life, y = n/2: ne³²ᵏ = n/2 ⇒ 32k = ln ½ = −ln 2 ⇒ k = −ln 2/32.\nk ≈ −0.0217 per year (negative: decay)."}, {"kind": "mcq", "text": "A piece of machinery valued at $250,000 depreciates at 12% per year by the fixed rate method. After how many years will the value have depreciated to $100,000?", "opts": ["t = ln 0.4 / (−0.12) ≈ 7.636 years", "t = ln 0.4 / ln 0.88 ≈ 7.168 years", "t = 5 years", "t = ln 2.5 ≈ 0.916 years"], "correct": 1, "tag": "12-8 · Q7", "sol": "Fixed rate: it keeps 88% of its value each year, so V = 250 000(0.88)ᵗ. 0.88ᵗ = 0.4 ⇒ t = ln 0.4 / ln 0.88 ≈ 7.168 years. 5 years assumes a fixed dollar loss of 12% of the original value each year (linear), and −0.12 as k treats it as continuous decay."}, {"kind": "blank", "p": "Dave bought a new car 8 years ago for $5400. To buy a new car comparably equipped now would cost $12,500. Assuming a steady rate of increase, what was the yearly rate of inflation in car prices over the 8-year period?", "tag": "12-8 · Q8", "marks": "", "flat": [{"t": "5400(1 + r)<sup>8</sup> = 12500, so (1 + r)<sup>8</sup> = 12500/5400 ≈ __B1__ (3 d.p.)", "a": {"B1": "2.315"}}, {"t": "1 + r = (12500/5400)<sup>1/8</sup> ≈ __B1__ (4 d.p.)", "a": {"B1": "1.1106"}, "expr": "approx"}, {"t": "r ≈ __B1__ % (3 d.p.)", "a": {"B1": "11.062"}, "expr": "approx"}], "sol": "Divide by 5400: 12500/5400 ≈ 2.3148.\nTake the 8th root (or use logs: ln(1 + r) = ln(2.3148)/8).\nr ≈ 0.11062, about 11.062% per year. (A continuous model y = 5400e⁸ᵏ gives k = ln(2.3148)/8 ≈ 0.105 = 10.5%; the yearly percentage is 11.062%.)"}, {"kind": "blank", "p": "The population of gnomes in my garden grows exponentially. The initial population of gnomes was 7. After 3 years, the population was 12. (a) Find the growth rate of the gnome population. Round to 3 decimal places.", "tag": "Unit 2 WP · Q1(a)", "marks": "", "flat": [{"t": "P = 7e<sup>kt</sup> and P(3) = 12, so e<sup>3k</sup> = 12/7 ≈ __B1__ (3 d.p.)", "a": {"B1": "1.714"}}, {"t": "k ≈ __B1__ per year (3 d.p.)", "a": {"B1": "0.180"}, "expr": "approx"}], "sol": "7e³ᵏ = 12 ⇒ e³ᵏ = 12/7 ≈ 1.714.\nk = ln(12/7)/3 ≈ 0.180, a continuous growth rate of about 18.0% per year. (With P = 7(1 + r)ᵗ instead, r = (12/7) to the power 1/3 − 1 ≈ 19.7% per year.)"}, {"kind": "mcq", "text": "Gnomes: P = 7eᵏᵗ with P(3) = 12. (b) How many gnomes are there after 10 years? (3 d.p.)", "opts": ["≈ 40.000", "≈ 23.667", "≈ 1534.370", "≈ 42.206"], "correct": 3, "tag": "Unit 2 WP · Q1(b)", "sol": "P(10) = 7e¹⁰ᵏ = 7(12/7) to the power 10/3 ≈ 42.206, so about 42 gnomes. 23.667 adds the same 5/3 gnome every year (linear, not exponential); 1534.370 uses (12/7)¹⁰, forgetting that the factor 12/7 is for 3 years; 40 just scales 12 by 10/3."}, {"kind": "blank", "p": "Gnomes: P = 7eᵏᵗ with P(3) = 12. (c) When will there be 100 gnomes in my garden? (3 d.p.)", "tag": "Unit 2 WP · Q1(c)", "marks": "", "flat": [{"t": "7e<sup>kt</sup> = 100, so e<sup>kt</sup> = 100/7 ≈ __B1__ (3 d.p.)", "a": {"B1": "14.286"}}, {"t": "t = ln(100/7)/k ≈ __B1__ years", "a": {"B1": "14.801"}, "expr": "approx"}], "sol": "Divide by 7.\nt = ln(100/7) / (ln(12/7)/3) = 3 ln(100/7)/ln(12/7) ≈ 14.801 years."}, {"kind": "mcq", "text": "A = 2000(0.93)ᵗ, t in years. What does the model describe?", "opts": ["A decrease of $70 per year", "An increase of 7% per year", "A decrease of 7% per year", "A decrease of 93% per year"], "correct": 2, "tag": "Extra practice", "sol": "The base 0.93 = 1 − 0.07: each year the amount keeps 93%, so it loses 7% of its current value."}, {"kind": "blank", "p": "$2000 is invested at 5% compounded monthly.", "tag": "Extra practice", "marks": "", "flat": [{"t": "n = __B1__", "a": {"B1": "12"}}, {"t": "Value after 10 years ≈ $__B1__ (to the cent)", "a": {"B1": "3294.02"}, "expr": "approx"}], "sol": "Monthly: 12 compoundings per year.\nA = 2000(1 + 0.05/12)¹²⁰ ≈ $3294.02."}, {"kind": "mcq", "text": "Which grows more in one year: 8% compounded continuously or 8.2% compounded once a year?", "opts": ["8% continuously (multiplier ≈ 1.0833)", "They are equal", "It depends on the amount invested", "8.2% yearly (multiplier 1.082)"], "correct": 0, "tag": "Extra practice", "sol": "Continuous: e⁰·⁰⁸ ≈ 1.0833. Yearly: 1.082. The continuous account earns slightly more, whatever the deposit."}, {"kind": "blank", "p": "Iodine-131 has a half-life of 8 days. A hospital has 50 mg.", "tag": "Extra practice", "marks": "", "flat": [{"t": "k = __B1__ (exact)", "a": {"B1": "-ln(2)/8"}, "expr": "calc"}, {"t": "Amount left after 20 days ≈ __B1__ mg (3 d.p.)", "a": {"B1": "8.839"}, "expr": "approx"}], "sol": "k = −ln 2/8.\n50(1/2) to the power 20/8 = 50(1/2)²·⁵ ≈ 8.839 mg."}, {"kind": "blank", "p": "Money is invested at 4.5% compounded continuously.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Doubling time (exact): __B1__ years", "a": {"B1": "ln(2)/0.045"}, "expr": "calc"}, {"t": "≈ __B1__ years (3 d.p.)", "a": {"B1": "15.403"}, "expr": "approx"}], "sol": "e⁰·⁰⁴⁵ᵗ = 2 ⇒ t = ln 2/0.045.\n≈ 15.403 years."}, {"kind": "mcq", "text": "A town grows from 12 000 to 15 000 people in 4 years. Assuming y = neᵏᵗ, what is k?", "opts": ["k = ln(1.25)/4 ≈ 0.0558", "k = 1.25/4 = 0.3125", "k = ln(3000)/4 ≈ 2.002", "k = 0.25/4 = 0.0625"], "correct": 0, "tag": "Extra practice", "sol": "15 000 = 12 000e⁴ᵏ ⇒ e⁴ᵏ = 1.25 ⇒ k = ln(1.25)/4 ≈ 0.0558 per year."}, {"kind": "blank", "p": "Challenge: a car loses 15% of its value each year. After 3 years it is worth $9000.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Each year it keeps __B1__ of its value (decimal)", "a": {"B1": "0.85"}}, {"t": "Its original price ≈ $__B1__ (to the cent)", "a": {"B1": "14655.00"}, "expr": "approx"}], "sol": "100% − 15% = 85% = 0.85.\nP(0.85)³ = 9000 ⇒ P = 9000/0.85³ ≈ $14 655.00."}, {"kind": "blank", "p": "Challenge: Account A starts with $1000 at 6% compounded quarterly. Account B starts with $1200 at 4% compounded continuously. When are they equal?", "tag": "Extra practice", "marks": "", "flat": [{"t": "A: 1000(__B1__)<sup>4t</sup>", "a": {"B1": "1.015"}}, {"t": "1000(1.015)<sup>4t</sup> = 1200e<sup>0.04t</sup> when t ≈ __B1__ years (3 d.p.)", "a": {"B1": "9.324"}, "expr": "approx"}], "sol": "0.06/4 = 0.015 per quarter.\nTake ln: ln 1000 + 4t ln 1.015 = ln 1200 + 0.04t ⇒ t = ln 1.2/(4 ln 1.015 − 0.04) ≈ 9.324 years."}]}, {"id": "s5", "label": "2.5 · Logistic models", "sub": "Limit, initial value, solving P(t) · Unit 2 WP Q2–3 + extra practice", "slides": [{"kind": "mcq", "text": "The population of cats in my gnome garden grows according to the logistic model shown, with t in weeks. (a) How many cats can my garden support? (Is there a limit?)", "opts": ["Yes: 84 cats", "Yes: 7 cats", "Yes: 11 cats", "No: the population grows without limit"], "correct": 0, "tag": "Unit 2 WP · Q2(a)", "sol": "As t → ∞, e⁻⁰·⁰⁷ᵗ → 0, so P(t) → 84/(1 + 0) = 84. The garden supports at most 84 cats (the carrying capacity). 7 is the starting population, not the limit.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">P(t) = <span class=\"fq\"><span>84</span><span>1 + 11e<sup>−0.07t</sup></span></span></div>"}, {"kind": "blank", "p": "Cats: P(t) = 84/(1 + 11e⁻⁰·⁰⁷ᵗ), t in weeks. (b) What was the initial population of cats?", "tag": "Unit 2 WP · Q2(b)", "marks": "", "flat": [{"t": "At t = 0, e<sup>0</sup> = 1, so P(0) = 84/(1 + __B1__)", "a": {"B1": "11"}}, {"t": "P(0) = __B1__ cats", "a": {"B1": "7"}}], "sol": "e⁰ = 1, so the denominator is 1 + 11.\n84/12 = 7 cats.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">P(t) = <span class=\"fq\"><span>84</span><span>1 + 11e<sup>−0.07t</sup></span></span></div>"}, {"kind": "blank", "p": "Cats: P(t) = 84/(1 + 11e⁻⁰·⁰⁷ᵗ), t in weeks. (c) How many cats are present after 5 weeks? Round to 3 decimal places.", "tag": "Unit 2 WP · Q2(c)", "marks": "", "flat": [{"t": "e<sup>−0.35</sup> ≈ __B1__ (4 d.p.)", "a": {"B1": "0.7047"}, "expr": "approx"}, {"t": "P(5) ≈ __B1__ cats (3 d.p.)", "a": {"B1": "9.598"}, "expr": "approx"}], "sol": "−0.07 × 5 = −0.35 and e⁻⁰·³⁵ ≈ 0.7047.\n84/(1 + 11 × 0.70469) ≈ 84/8.7516 ≈ 9.598, so about 10 cats.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">P(t) = <span class=\"fq\"><span>84</span><span>1 + 11e<sup>−0.07t</sup></span></span></div>"}, {"kind": "mcq", "text": "The population of gnomes in my attic grows according to the logistic model shown, with t in days. (a) How many gnomes can my attic support?", "opts": ["110", "3.887", "138", "27.3"], "correct": 0, "tag": "Unit 2 WP · Q3(a)", "sol": "The limit is the numerator: as t → ∞, 27.3e⁻⁰·¹⁴ᵗ → 0 and P → 110. 3.887 is the starting population, and 27.3 is the constant a.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">P(t) = <span class=\"fq\"><span>110</span><span>1 + 27.3e<sup>−0.14t</sup></span></span></div>"}, {"kind": "blank", "p": "Attic gnomes: P(t) = 110/(1 + 27.3e⁻⁰·¹⁴ᵗ), t in days. (b) What is the initial population of gnomes in my attic? (3 d.p.)", "tag": "Unit 2 WP · Q3(b)", "marks": "", "flat": [{"t": "P(0) = 110/__B1__", "a": {"B1": "28.3"}}, {"t": "P(0) ≈ __B1__ gnomes (3 d.p.)", "a": {"B1": "3.887"}, "expr": "approx"}], "sol": "e⁰ = 1: 1 + 27.3 = 28.3.\n110/28.3 ≈ 3.887 (about 4 gnomes).", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">P(t) = <span class=\"fq\"><span>110</span><span>1 + 27.3e<sup>−0.14t</sup></span></span></div>"}, {"kind": "blank", "p": "Attic gnomes: P(t) = 110/(1 + 27.3e⁻⁰·¹⁴ᵗ), t in days. (c) How many gnomes are present after a fortnight? (3 d.p.)", "tag": "Unit 2 WP · Q3(c)", "marks": "", "flat": [{"t": "A fortnight is t = __B1__ days", "a": {"B1": "14"}}, {"t": "P(14) ≈ __B1__ gnomes (3 d.p.)", "a": {"B1": "22.702"}, "expr": "approx"}], "sol": "A fortnight is two weeks = 14 days.\n−0.14 × 14 = −1.96; 110/(1 + 27.3e⁻¹·⁹⁶) ≈ 110/4.8454 ≈ 22.702, about 23 gnomes.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">P(t) = <span class=\"fq\"><span>110</span><span>1 + 27.3e<sup>−0.14t</sup></span></span></div>"}, {"kind": "blank", "p": "Attic gnomes: P(t) = 110/(1 + 27.3e⁻⁰·¹⁴ᵗ), t in days. (d) When will there be 72 gnomes in my attic? (3 d.p.)", "tag": "Unit 2 WP · Q3(d)", "marks": "", "flat": [{"t": "Invert: 1 + 27.3e<sup>−0.14t</sup> = 110/72 ≈ __B1__ (4 d.p.)", "a": {"B1": "1.5278"}, "expr": "approx"}, {"t": "e<sup>−0.14t</sup> = 0.5278/27.3 ≈ __B1__ (4 d.p.)", "a": {"B1": "0.0193"}, "expr": "approx"}, {"t": "t ≈ __B1__ days (3 d.p.)", "a": {"B1": "28.185"}, "expr": "approx"}], "sol": "110/72 = 1.52778.\nSubtract 1 and divide by 27.3: 0.52778/27.3 ≈ 0.019333.\n−0.14t = ln 0.019333 ⇒ t = −ln(0.019333)/0.14 ≈ 28.185 days.", "fig": "<div style=\"font:600 21px/1.7 'Fraunces',Georgia,serif;text-align:center;padding:6px 16px;border:2px dashed var(--tc);border-radius:14px;background:var(--tcs)\">P(t) = <span class=\"fq\"><span>110</span><span>1 + 27.3e<sup>−0.14t</sup></span></span></div>"}, {"kind": "mcq", "text": "For P(t) = 500/(1 + 24e⁻⁰·³ᵗ), what is P(0)?", "opts": ["24", "500", "480", "20"], "correct": 3, "tag": "Extra practice", "sol": "P(0) = 500/(1 + 24) = 500/25 = 20. 500 is the limit, not the starting value."}, {"kind": "blank", "p": "A deer population follows P(t) = 1200/(1 + 39e⁻⁰·⁵ᵗ), t in years.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Carrying capacity: __B1__", "a": {"B1": "1200"}}, {"t": "Initial population: __B1__", "a": {"B1": "30"}}, {"t": "P(4) ≈ __B1__ (3 d.p.)", "a": {"B1": "191.141"}, "expr": "approx"}], "sol": "The limit is the numerator.\n1200/40 = 30.\n1200/(1 + 39e⁻²) ≈ 191.141."}, {"kind": "mcq", "text": "For P(t) = 1200/(1 + 39e⁻⁰·⁵ᵗ), when is the population growing fastest?", "opts": ["When P = 1200", "At t = 0", "When P = 30", "When P = 600, at t = ln(39)/0.5 ≈ 7.327 years"], "correct": 3, "tag": "Extra practice", "sol": "A logistic curve grows fastest at half the limit, P = c/2 = 600. 39e⁻⁰·⁵ᵗ = 1 gives t = ln 39/0.5 ≈ 7.327."}, {"kind": "blank", "p": "P(t) = 250/(1 + 9e⁻⁰·⁴ᵗ). When does P reach half its limit?", "tag": "Extra practice", "marks": "", "flat": [{"t": "P = 125 when 9e<sup>−0.4t</sup> = __B1__", "a": {"B1": "1"}}, {"t": "t ≈ __B1__ (3 d.p.)", "a": {"B1": "5.493"}, "expr": "approx"}], "sol": "250/(1 + 9e⁻⁰·⁴ᵗ) = 125 ⇒ 1 + 9e⁻⁰·⁴ᵗ = 2.\ne⁻⁰·⁴ᵗ = 1/9 ⇒ t = ln 9/0.4 ≈ 5.493."}, {"kind": "blank", "p": "A rumour spreads through a school of 2000 students: N(t) = 2000/(1 + 199e⁻⁰·⁸ᵗ), t in days.", "tag": "Extra practice", "marks": "", "flat": [{"t": "Students who knew at the start: __B1__", "a": {"B1": "10"}}, {"t": "Students who know after 5 days ≈ __B1__ (3 d.p.)", "a": {"B1": "430.588"}, "expr": "approx"}, {"t": "Half the school knows after t ≈ __B1__ days", "a": {"B1": "6.617"}, "expr": "approx"}], "sol": "2000/200 = 10.\n2000/(1 + 199e⁻⁴) ≈ 430.588.\n199e⁻⁰·⁸ᵗ = 1 ⇒ t = ln 199/0.8 ≈ 6.617."}, {"kind": "mcq", "text": "Which situation is best modelled by a logistic function rather than an exponential one?", "opts": ["A radioactive sample decaying", "Fish stocked in a pond with limited food", "Bacteria in the first hour of an experiment with plenty of food", "Money in an account with continuous interest"], "correct": 1, "tag": "Extra practice", "sol": "A logistic model levels off at a limit set by limited resources: the pond can only support so many fish. Interest and radioactive decay have no such limit, and early bacterial growth is still exponential."}, {"kind": "blank", "p": "Challenge: a reserve can support 300 animals. 20 are released, and after 2 years there are 40. Use P(t) = 300/(1 + ae⁻ᵇᵗ).", "tag": "Extra practice", "marks": "", "flat": [{"t": "300/(1 + a) = 20, so a = __B1__", "a": {"B1": "14"}}, {"t": "300/(1 + 14e<sup>−2b</sup>) = 40 gives b ≈ __B1__ (3 d.p.)", "a": {"B1": "0.384"}, "expr": "approx"}], "sol": "1 + a = 15.\n1 + 14e⁻²ᵇ = 7.5 ⇒ e⁻²ᵇ = 6.5/14 ⇒ b = ln(14/6.5)/2 ≈ 0.384."}, {"kind": "mcq", "text": "Two models have the same c and a, but model B has a larger b. What is different about B?", "opts": ["B approaches the limit sooner", "B has a higher limit", "B starts with a larger population", "B never reaches half the limit"], "correct": 0, "tag": "Extra practice", "sol": "c sets the limit and c/(1 + a) the start, so both match. A larger b makes e⁻ᵇᵗ shrink faster, so B rises sooner; it reaches c/2 at t = ln a/b, an earlier time."}, {"kind": "blank", "p": "Challenge: the cats again, P(t) = 84/(1 + 11e⁻⁰·⁰⁷ᵗ), t in weeks.", "tag": "Extra practice", "marks": "", "flat": [{"t": "There are 42 cats (half the limit) after t ≈ __B1__ weeks", "a": {"B1": "34.256"}, "expr": "approx"}, {"t": "There are 80 cats after t ≈ __B1__ weeks", "a": {"B1": "77.052"}, "expr": "approx"}], "sol": "11e⁻⁰·⁰⁷ᵗ = 1 ⇒ t = ln 11/0.07 ≈ 34.256.\n1 + 11e⁻⁰·⁰⁷ᵗ = 84/80 = 1.05 ⇒ e⁻⁰·⁰⁷ᵗ = 0.05/11 ⇒ t = ln 220/0.07 ≈ 77.052."}]}, {"id": "s6", "label": "A · Knowing & understanding", "sub": "Timed test · 15 minutes · 8 new questions: definitions, log laws, change of base", "slides": [{"kind": "mcq", "text": "Evaluate log₆ 36.", "opts": ["6", "1/2", "2", "30"], "correct": 2, "tag": "", "sol": "6² = 36, so log₆ 36 = 2."}, {"kind": "blank", "p": "Evaluate exactly.", "tag": "", "marks": "", "flat": [{"t": "log<sub>2</sub>(1/32) = __B1__", "a": {"B1": "-5"}}, {"t": "ln √e = __B1__", "a": {"B1": "1/2"}}], "sol": "1/32 = 2⁻⁵.\n√e = e to the power 1/2, so ln √e = 1/2."}, {"kind": "mcq", "text": "Which expression equals log(x³/y)?", "opts": ["3(log x − log y)", "3log x / log y", "log 3x − log y", "3log x − log y"], "correct": 3, "tag": "", "sol": "Quotient rule then power rule: log x³ − log y = 3log x − log y. The 3 belongs to x only."}, {"kind": "blank", "p": "Condense 2ln x + ln 5 − ln y into ln( a·xᵐ / y ).", "tag": "", "marks": "", "flat": [{"t": "ln( __B1__ x<sup>__B2__</sup> / y )", "a": {"B1": "5", "B2": "2"}}], "sol": "2ln x = ln x²; add ln 5 and subtract ln y: ln(5x²/y)."}, {"kind": "mcq", "text": "What is the domain of y = log₃(2x − 6)?", "opts": ["x > 6", "x ≥ 3", "x > 3", "all real numbers"], "correct": 2, "tag": "", "sol": "The inside must be positive: 2x − 6 > 0 ⇒ x > 3. x = 3 makes the inside 0, which is not allowed."}, {"kind": "blank", "p": "log₄ 50 by change of base.", "tag": "", "marks": "", "flat": [{"t": "Exact: __B1__", "a": {"B1": "ln(50)/ln(4)"}, "expr": "calc"}, {"t": "≈ __B1__ (3 d.p.)", "a": {"B1": "2.822"}, "expr": "approx"}], "sol": "log₄ 50 = ln 50 / ln 4.\n≈ 3.9120/1.3863 ≈ 2.822."}, {"kind": "mcq", "text": "Simplify e to the power (ln 9).", "opts": ["e⁹", "ln 9", "1", "9"], "correct": 3, "tag": "", "sol": "eˣ and ln x are inverse functions, so e to the power (ln 9) = 9."}, {"kind": "blank", "p": "Expand log₃( 27x⁴ / √y ) = a + b·log₃ x − c·log₃ y.", "tag": "", "marks": "", "flat": [{"t": "a = __B1__, b = __B2__, c = __B3__", "a": {"B1": "3", "B2": "4", "B3": "1/2"}}], "sol": "log₃ 27 + 4log₃ x − ½log₃ y: a = 3 (3³ = 27), b = 4, c = ½."}]}, {"id": "s7", "label": "B · Solving equations", "sub": "Timed test · 15 minutes · 8 new questions: exponential and log equations", "slides": [{"kind": "blank", "p": "Solve log₅ x = 3.", "tag": "", "marks": "", "flat": [{"t": "x = __B1__", "a": {"B1": "125"}}], "sol": "Exponential form: x = 5³ = 125."}, {"kind": "mcq", "text": "Solve 9ˣ = 27.", "opts": ["x = 3/2", "x = 2/3", "x = 3", "x = 18"], "correct": 0, "tag": "", "sol": "Base 3: 3²ˣ = 3³ ⇒ 2x = 3 ⇒ x = 3/2."}, {"kind": "blank", "p": "Solve 4eˣ − 3 = 17.", "tag": "", "marks": "", "flat": [{"t": "e<sup>x</sup> = __B1__", "a": {"B1": "5"}}, {"t": "x = __B1__ (exact)", "a": {"B1": "ln(5)"}, "expr": "calc"}], "sol": "Add 3 and divide by 4: eˣ = 5.\nx = ln 5 ≈ 1.609."}, {"kind": "mcq", "text": "Solve log₂(x + 1) + log₂(x − 1) = 3.", "opts": ["x = 3", "x = 3 or x = −3", "x = −3", "x = 2"], "correct": 0, "tag": "", "sol": "log₂(x² − 1) = 3 ⇒ x² − 1 = 8 ⇒ x = ±3. x = −3 makes both arguments negative, so x = 3 only."}, {"kind": "blank", "p": "Solve 6ˣ⁻² = 50. (3 d.p.)", "tag": "", "marks": "", "flat": [{"t": "x ≈ __B1__", "a": {"B1": "4.183"}, "expr": "approx"}], "sol": "x − 2 = ln 50/ln 6 ≈ 2.183, so x ≈ 4.183."}, {"kind": "mcq", "text": "Solve ln(x + 3) − ln x = ln 4.", "opts": ["x = 4", "x = −1", "x = 1", "x = 3/4"], "correct": 2, "tag": "", "sol": "ln((x + 3)/x) = ln 4 ⇒ x + 3 = 4x ⇒ x = 1. Check: ln 4 − ln 1 = ln 4 ✓."}, {"kind": "blank", "p": "Solve 2log x = log 36.", "tag": "", "marks": "", "flat": [{"t": "x<sup>2</sup> = __B1__", "a": {"B1": "36"}}, {"t": "The valid solution is x = __B1__", "a": {"B1": "6"}}], "sol": "Power rule: log x² = log 36.\nx = ±6, but log x needs x > 0: x = 6."}, {"kind": "mcq", "text": "Solve e²ˣ − 4eˣ − 5 = 0.", "opts": ["x = ln 5 or x = 0", "x = ln 4", "x = 5", "x = ln 5"], "correct": 3, "tag": "", "sol": "u = eˣ: u² − 4u − 5 = 0, (u − 5)(u + 1) = 0. eˣ = −1 is impossible, so eˣ = 5 and x = ln 5."}]}, {"id": "s8", "label": "C · Graphs & transformations", "sub": "Timed test · 15 minutes · 8 new questions: graphs, asymptotes, transformations, inverses", "slides": [{"kind": "mcq", "text": "What is the asymptote of y = 3ˣ⁺² − 7?", "opts": ["x = −2", "y = −2", "y = −7", "y = 7"], "correct": 2, "tag": "", "sol": "An exponential has a horizontal asymptote at the vertical shift: y = −7. The + 2 is a horizontal shift and does not move it."}, {"kind": "blank", "p": "f(x) = log₄(x + 6) − 1.", "tag": "", "marks": "", "flat": [{"t": "Domain: __B1__", "a": {"B1": "(−6, ∞)"}, "expr": "words", "accept": ["(-6,∞)", "(-6,inf)", "(-6,infinity)", "(-6,oo)", "(-6,+∞)", "(-6,+inf)", "(-6,+infinity)", "x>-6", "-6<x", "{x|x>-6}"]}, {"t": "Vertical asymptote: x = __B1__", "a": {"B1": "-6"}}, {"t": "x-intercept: (__B1__, 0)", "a": {"B1": "-2"}}], "sol": "x + 6 > 0 ⇒ (−6, ∞).\nx + 6 = 0 at x = −6.\nlog₄(x + 6) = 1 ⇒ x + 6 = 4 ⇒ x = −2."}, {"kind": "mcq", "text": "What is the range of y = −2eˣ + 5?", "opts": ["(−∞, −2)", "all real numbers", "(5, ∞)", "(−∞, 5)"], "correct": 3, "tag": "", "sol": "eˣ > 0, so −2eˣ < 0 and y < 5. The reflection in the x-axis puts the graph below its asymptote y = 5."}, {"kind": "blank", "p": "g(x) = (1/2)ˣ⁻³ + 1.", "tag": "", "marks": "", "flat": [{"t": "Horizontal asymptote: y = __B1__", "a": {"B1": "1"}}, {"t": "y-intercept: (0, __B1__)", "a": {"B1": "9"}}, {"t": "g is __B1__ (increasing / decreasing)", "a": {"B1": "decreasing"}, "expr": "words", "accept": ["always decreasing", "dec"]}], "sol": "The vertical shift is + 1.\n(1/2)⁻³ + 1 = 8 + 1 = 9.\nThe base 1/2 < 1: decreasing."}, {"kind": "mcq", "text": "Which equation could match the graph? (The dashed line is the asymptote.)", "opts": ["y = ln(x + 2) − 1", "y = ln(x − 2) − 1", "y = ln(x + 2) + 1", "y = −ln(x + 2) − 1"], "correct": 0, "tag": "", "sol": "The asymptote is x = −2, so the inside is x + 2. The curve rises and passes through (−1, −1): ln 1 − 1 = −1 ✓. The reflected version would fall.", "fig": "<div style=\"width:100%;max-width:340px;margin:0 auto\"><svg class=\"figsvg\" viewBox=\"0 0 300 230\" role=\"img\" aria-label=\"An increasing logarithmic curve with a dashed vertical asymptote; it passes through a marked point\"><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"26.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"58.0\" y1=\"210.0\" x2=\"58.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"90.0\" y1=\"210.0\" x2=\"90.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"122.0\" y1=\"210.0\" x2=\"122.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"154.0\" y1=\"210.0\" x2=\"154.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"186.0\" y1=\"210.0\" x2=\"186.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"218.0\" y1=\"210.0\" x2=\"218.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"250.0\" y1=\"210.0\" x2=\"250.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"282.0\" y1=\"210.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"210.0\" x2=\"282.0\" y2=\"210.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"182.0\" x2=\"282.0\" y2=\"182.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"154.0\" x2=\"282.0\" y2=\"154.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"126.0\" x2=\"282.0\" y2=\"126.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"98.0\" x2=\"282.0\" y2=\"98.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"70.0\" x2=\"282.0\" y2=\"70.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"42.0\" x2=\"282.0\" y2=\"42.0\"/><line class=\"tk\" x1=\"26.0\" y1=\"14.0\" x2=\"282.0\" y2=\"14.0\"/><line class=\"ln\" x1=\"26.0\" y1=\"98.0\" x2=\"282.0\" y2=\"98.0\"/><text class=\"lb\" x=\"278.0\" y=\"92.0\" text-anchor=\"end\">x</text><line class=\"ln\" x1=\"122.0\" y1=\"210.0\" x2=\"122.0\" y2=\"14.0\"/><text class=\"lb\" x=\"128.0\" y=\"24.0\" text-anchor=\"start\">y</text><text class=\"lb\" x=\"58.0\" y=\"112.0\" text-anchor=\"middle\">−2</text><text class=\"lb\" x=\"186.0\" y=\"112.0\" text-anchor=\"middle\">2</text><text class=\"lb\" x=\"250.0\" y=\"112.0\" text-anchor=\"middle\">4</text><text class=\"lb\" x=\"117.0\" y=\"158.0\" text-anchor=\"end\">−2</text><text class=\"lb\" x=\"117.0\" y=\"46.0\" text-anchor=\"end\">2</text><line class=\"ln hid\" x1=\"58.0\" y1=\"210.0\" x2=\"58.0\" y2=\"14.0\"/><polyline class=\"arm\" points=\"59.1,210.0 59.3,210.0 59.5,210.0 59.7,208.1 59.9,204.8 60.1,201.8 60.3,199.2 60.6,196.7 60.8,194.5 61.0,192.4 61.2,190.5 61.4,188.7 61.6,187.0 61.8,185.4 62.1,183.9 62.3,182.4 62.5,181.1 62.7,179.7 62.9,178.5 63.1,177.3 63.3,176.2 63.5,175.1 63.8,174.0 64.0,173.0 64.2,172.0 64.4,171.1 64.6,170.1 64.8,169.3 65.0,168.4 65.3,167.6 65.5,166.7 65.7,166.0 65.9,165.2 66.1,164.4 66.3,163.7 66.5,163.0 66.7,162.3 67.0,161.6 67.2,161.0 67.4,160.3 67.6,159.7 67.8,159.1 68.0,158.5 68.2,157.9 68.5,157.3 68.7,156.8 68.9,156.2 69.1,155.7 69.3,155.1 69.5,154.6 69.7,154.1 69.9,153.6 70.2,153.1 70.4,152.6 70.6,152.1 70.8,151.7 71.0,151.2 71.2,150.7 71.4,150.3 71.7,149.8 71.9,149.4 72.1,149.0 72.3,148.6 72.5,148.2 72.7,147.7 72.9,147.3 73.1,146.9 73.4,146.6 73.6,146.2 73.8,145.8 74.0,145.4 74.2,145.0 74.4,144.7 74.6,144.3 74.9,144.0 75.1,143.6 75.3,143.3 75.5,142.9 75.7,142.6 75.9,142.2 76.1,141.9 76.3,141.6 76.6,141.3 76.8,140.9 77.0,140.6 77.2,140.3 77.4,140.0 77.6,139.7 77.8,139.4 78.1,139.1 78.3,138.8 78.5,138.5 78.7,138.2 78.9,137.9 79.1,137.6 79.3,137.4 79.5,137.1 79.8,136.8 80.0,136.5 80.2,136.3 80.4,136.0 80.6,135.7 80.8,135.5 81.0,135.2 81.3,134.9 81.5,134.7 81.7,134.4 81.9,134.2 82.1,133.9 82.3,133.7 82.5,133.4 82.7,133.2 83.0,133.0 83.2,132.7 83.4,132.5 83.6,132.2 83.8,132.0 84.0,131.8 84.2,131.6 84.5,131.3 84.7,131.1 84.9,130.9 85.1,130.7 85.3,130.4 85.5,130.2 85.7,130.0 85.9,129.8 86.2,129.6 86.4,129.4 86.6,129.2 86.8,129.0 87.0,128.7 87.2,128.5 87.4,128.3 87.7,128.1 87.9,127.9 88.1,127.7 88.3,127.5 88.5,127.3 88.7,127.1 88.9,126.9 89.1,126.8 89.4,126.6 89.6,126.4 89.8,126.2 90.0,126.0 90.2,125.8 90.4,125.6 90.6,125.4 90.9,125.3 91.1,125.1 91.3,124.9 91.5,124.7 91.7,124.5 91.9,124.4 92.1,124.2 92.3,124.0 92.6,123.8 92.8,123.7 93.0,123.5 93.2,123.3 93.4,123.2 93.6,123.0 93.8,122.8 94.1,122.7 94.3,122.5 94.5,122.3 94.7,122.2 94.9,122.0 95.1,121.8 95.3,121.7 95.5,121.5 95.8,121.4 96.0,121.2 96.2,121.1 96.4,120.9 96.6,120.7 96.8,120.6 97.0,120.4 97.3,120.3 97.5,120.1 97.7,120.0 97.9,119.8 98.1,119.7 98.3,119.5 98.5,119.4 98.7,119.2 99.0,119.1 99.2,118.9 99.4,118.8 99.6,118.7 99.8,118.5 100.0,118.4 100.2,118.2 100.5,118.1 100.7,117.9 100.9,117.8 101.1,117.7 101.3,117.5 101.5,117.4 101.7,117.3 101.9,117.1 102.2,117.0 102.4,116.8 102.6,116.7 102.8,116.6 103.0,116.4 103.2,116.3 103.4,116.2 103.7,116.1 103.9,115.9 104.1,115.8 104.3,115.7 104.5,115.5 104.7,115.4 104.9,115.3 105.1,115.1 105.4,115.0 105.6,114.9 105.8,114.8 106.0,114.6 106.2,114.5 106.4,114.4 106.6,114.3 106.9,114.2 107.1,114.0 107.3,113.9 107.5,113.8 107.7,113.7 107.9,113.5 108.1,113.4 108.3,113.3 108.6,113.2 108.8,113.1 109.0,113.0 109.2,112.8 109.4,112.7 109.6,112.6 109.8,112.5 110.1,112.4 110.3,112.3 110.5,112.1 110.7,112.0 110.9,111.9 111.1,111.8 111.3,111.7 111.5,111.6 111.8,111.5 112.0,111.4 112.2,111.3 112.4,111.1 112.6,111.0 112.8,110.9 113.0,110.8 113.3,110.7 113.5,110.6 113.7,110.5 113.9,110.4 114.1,110.3 114.3,110.2 114.5,110.1 114.7,110.0 115.0,109.9 115.2,109.8 115.4,109.6 115.6,109.5 115.8,109.4 116.0,109.3 116.2,109.2 116.5,109.1 116.7,109.0 116.9,108.9 117.1,108.8 117.3,108.7 117.5,108.6 117.7,108.5 117.9,108.4 118.2,108.3 118.4,108.2 118.6,108.1 118.8,108.0 119.0,107.9 119.2,107.8 119.4,107.7 119.7,107.6 119.9,107.5 120.1,107.4 120.3,107.3 120.5,107.3 120.7,107.2 120.9,107.1 121.1,107.0 121.4,106.9 121.6,106.8 121.8,106.7 122.0,106.6 122.2,106.5 122.4,106.4 122.6,106.3 122.9,106.2 123.1,106.1 123.3,106.0 123.5,105.9 123.7,105.9 123.9,105.8 124.1,105.7 124.3,105.6 124.6,105.5 124.8,105.4 125.0,105.3 125.2,105.2 125.4,105.1 125.6,105.0 125.8,105.0 126.1,104.9 126.3,104.8 126.5,104.7 126.7,104.6 126.9,104.5 127.1,104.4 127.3,104.4 127.5,104.3 127.8,104.2 128.0,104.1 128.2,104.0 128.4,103.9 128.6,103.8 128.8,103.8 129.0,103.7 129.3,103.6 129.5,103.5 129.7,103.4 129.9,103.3 130.1,103.3 130.3,103.2 130.5,103.1 130.7,103.0 131.0,102.9 131.2,102.8 131.4,102.8 131.6,102.7 131.8,102.6 132.0,102.5 132.2,102.4 132.5,102.4 132.7,102.3 132.9,102.2 133.1,102.1 133.3,102.0 133.5,102.0 133.7,101.9 133.9,101.8 134.2,101.7 134.4,101.6 134.6,101.6 134.8,101.5 135.0,101.4 135.2,101.3 135.4,101.3 135.7,101.2 135.9,101.1 136.1,101.0 136.3,100.9 136.5,100.9 136.7,100.8 136.9,100.7 137.1,100.6 137.4,100.6 137.6,100.5 137.8,100.4 138.0,100.3 138.2,100.3 138.4,100.2 138.6,100.1 138.9,100.0 139.1,100.0 139.3,99.9 139.5,99.8 139.7,99.8 139.9,99.7 140.1,99.6 140.3,99.5 140.6,99.5 140.8,99.4 141.0,99.3 141.2,99.2 141.4,99.2 141.6,99.1 141.8,99.0 142.1,99.0 142.3,98.9 142.5,98.8 142.7,98.7 142.9,98.7 143.1,98.6 143.3,98.5 143.5,98.5 143.8,98.4 144.0,98.3 144.2,98.3 144.4,98.2 144.6,98.1 144.8,98.1 145.0,98.0 145.3,97.9 145.5,97.8 145.7,97.8 145.9,97.7 146.1,97.6 146.3,97.6 146.5,97.5 146.7,97.4 147.0,97.4 147.2,97.3 147.4,97.2 147.6,97.2 147.8,97.1 148.0,97.0 148.2,97.0 148.5,96.9 148.7,96.8 148.9,96.8 149.1,96.7 149.3,96.6 149.5,96.6 149.7,96.5 149.9,96.4 150.2,96.4 150.4,96.3 150.6,96.3 150.8,96.2 151.0,96.1 151.2,96.1 151.4,96.0 151.7,95.9 151.9,95.9 152.1,95.8 152.3,95.7 152.5,95.7 152.7,95.6 152.9,95.6 153.1,95.5 153.4,95.4 153.6,95.4 153.8,95.3 154.0,95.2 154.2,95.2 154.4,95.1 154.6,95.1 154.9,95.0 155.1,94.9 155.3,94.9 155.5,94.8 155.7,94.7 155.9,94.7 156.1,94.6 156.3,94.6 156.6,94.5 156.8,94.4 157.0,94.4 157.2,94.3 157.4,94.3 157.6,94.2 157.8,94.1 158.1,94.1 158.3,94.0 158.5,94.0 158.7,93.9 158.9,93.8 159.1,93.8 159.3,93.7 159.5,93.7 159.8,93.6 160.0,93.5 160.2,93.5 160.4,93.4 160.6,93.4 160.8,93.3 161.0,93.3 161.3,93.2 161.5,93.1 161.7,93.1 161.9,93.0 162.1,93.0 162.3,92.9 162.5,92.9 162.7,92.8 163.0,92.7 163.2,92.7 163.4,92.6 163.6,92.6 163.8,92.5 164.0,92.5 164.2,92.4 164.5,92.3 164.7,92.3 164.9,92.2 165.1,92.2 165.3,92.1 165.5,92.1 165.7,92.0 165.9,92.0 166.2,91.9 166.4,91.8 166.6,91.8 166.8,91.7 167.0,91.7 167.2,91.6 167.4,91.6 167.7,91.5 167.9,91.5 168.1,91.4 168.3,91.4 168.5,91.3 168.7,91.2 168.9,91.2 169.1,91.1 169.4,91.1 169.6,91.0 169.8,91.0 170.0,90.9 170.2,90.9 170.4,90.8 170.6,90.8 170.9,90.7 171.1,90.7 171.3,90.6 171.5,90.6 171.7,90.5 171.9,90.4 172.1,90.4 172.3,90.3 172.6,90.3 172.8,90.2 173.0,90.2 173.2,90.1 173.4,90.1 173.6,90.0 173.8,90.0 174.1,89.9 174.3,89.9 174.5,89.8 174.7,89.8 174.9,89.7 175.1,89.7 175.3,89.6 175.5,89.6 175.8,89.5 176.0,89.5 176.2,89.4 176.4,89.4 176.6,89.3 176.8,89.3 177.0,89.2 177.3,89.2 177.5,89.1 177.7,89.1 177.9,89.0 178.1,89.0 178.3,88.9 178.5,88.9 178.7,88.8 179.0,88.8 179.2,88.7 179.4,88.7 179.6,88.6 179.8,88.6 180.0,88.5 180.2,88.5 180.5,88.4 180.7,88.4 180.9,88.3 181.1,88.3 181.3,88.2 181.5,88.2 181.7,88.1 181.9,88.1 182.2,88.0 182.4,88.0 182.6,87.9 182.8,87.9 183.0,87.8 183.2,87.8 183.4,87.7 183.7,87.7 183.9,87.7 184.1,87.6 184.3,87.6 184.5,87.5 184.7,87.5 184.9,87.4 185.1,87.4 185.4,87.3 185.6,87.3 185.8,87.2 186.0,87.2 186.2,87.1 186.4,87.1 186.6,87.0 186.9,87.0 187.1,87.0 187.3,86.9 187.5,86.9 187.7,86.8 187.9,86.8 188.1,86.7 188.3,86.7 188.6,86.6 188.8,86.6 189.0,86.5 189.2,86.5 189.4,86.4 189.6,86.4 189.8,86.4 190.1,86.3 190.3,86.3 190.5,86.2 190.7,86.2 190.9,86.1 191.1,86.1 191.3,86.0 191.5,86.0 191.8,86.0 192.0,85.9 192.2,85.9 192.4,85.8 192.6,85.8 192.8,85.7 193.0,85.7 193.3,85.6 193.5,85.6 193.7,85.6 193.9,85.5 194.1,85.5 194.3,85.4 194.5,85.4 194.7,85.3 195.0,85.3 195.2,85.2 195.4,85.2 195.6,85.2 195.8,85.1 196.0,85.1 196.2,85.0 196.5,85.0 196.7,84.9 196.9,84.9 197.1,84.9 197.3,84.8 197.5,84.8 197.7,84.7 197.9,84.7 198.2,84.6 198.4,84.6 198.6,84.6 198.8,84.5 199.0,84.5 199.2,84.4 199.4,84.4 199.7,84.3 199.9,84.3 200.1,84.3 200.3,84.2 200.5,84.2 200.7,84.1 200.9,84.1 201.1,84.1 201.4,84.0 201.6,84.0 201.8,83.9 202.0,83.9 202.2,83.8 202.4,83.8 202.6,83.8 202.9,83.7 203.1,83.7 203.3,83.6 203.5,83.6 203.7,83.6 203.9,83.5 204.1,83.5 204.3,83.4 204.6,83.4 204.8,83.4 205.0,83.3 205.2,83.3 205.4,83.2 205.6,83.2 205.8,83.1 206.1,83.1 206.3,83.1 206.5,83.0 206.7,83.0 206.9,82.9 207.1,82.9 207.3,82.9 207.5,82.8 207.8,82.8 208.0,82.7 208.2,82.7 208.4,82.7 208.6,82.6 208.8,82.6 209.0,82.5 209.3,82.5 209.5,82.5 209.7,82.4 209.9,82.4 210.1,82.4 210.3,82.3 210.5,82.3 210.7,82.2 211.0,82.2 211.2,82.2 211.4,82.1 211.6,82.1 211.8,82.0 212.0,82.0 212.2,82.0 212.5,81.9 212.7,81.9 212.9,81.8 213.1,81.8 213.3,81.8 213.5,81.7 213.7,81.7 213.9,81.7 214.2,81.6 214.4,81.6 214.6,81.5 214.8,81.5 215.0,81.5 215.2,81.4 215.4,81.4 215.7,81.3 215.9,81.3 216.1,81.3 216.3,81.2 216.5,81.2 216.7,81.2 216.9,81.1 217.1,81.1 217.4,81.0 217.6,81.0 217.8,81.0 218.0,80.9 218.2,80.9 218.4,80.9 218.6,80.8 218.9,80.8 219.1,80.7 219.3,80.7 219.5,80.7 219.7,80.6 219.9,80.6 220.1,80.6 220.3,80.5 220.6,80.5 220.8,80.5 221.0,80.4 221.2,80.4 221.4,80.3 221.6,80.3 221.8,80.3 222.1,80.2 222.3,80.2 222.5,80.2 222.7,80.1 222.9,80.1 223.1,80.1 223.3,80.0 223.5,80.0 223.8,79.9 224.0,79.9 224.2,79.9 224.4,79.8 224.6,79.8 224.8,79.8 225.0,79.7 225.3,79.7 225.5,79.7 225.7,79.6 225.9,79.6 226.1,79.6 226.3,79.5 226.5,79.5 226.7,79.4 227.0,79.4 227.2,79.4 227.4,79.3 227.6,79.3 227.8,79.3 228.0,79.2 228.2,79.2 228.5,79.2 228.7,79.1 228.9,79.1 229.1,79.1 229.3,79.0 229.5,79.0 229.7,79.0 229.9,78.9 230.2,78.9 230.4,78.9 230.6,78.8 230.8,78.8 231.0,78.7 231.2,78.7 231.4,78.7 231.7,78.6 231.9,78.6 232.1,78.6 232.3,78.5 232.5,78.5 232.7,78.5 232.9,78.4 233.1,78.4 233.4,78.4 233.6,78.3 233.8,78.3 234.0,78.3 234.2,78.2 234.4,78.2 234.6,78.2 234.9,78.1 235.1,78.1 235.3,78.1 235.5,78.0 235.7,78.0 235.9,78.0 236.1,77.9 236.3,77.9 236.6,77.9 236.8,77.8 237.0,77.8 237.2,77.8 237.4,77.7 237.6,77.7 237.8,77.7 238.1,77.6 238.3,77.6 238.5,77.6 238.7,77.5 238.9,77.5 239.1,77.5 239.3,77.4 239.5,77.4 239.8,77.4 240.0,77.3 240.2,77.3 240.4,77.3 240.6,77.2 240.8,77.2 241.0,77.2 241.3,77.1 241.5,77.1 241.7,77.1 241.9,77.0 242.1,77.0 242.3,77.0 242.5,76.9 242.7,76.9 243.0,76.9 243.2,76.8 243.4,76.8 243.6,76.8 243.8,76.7 244.0,76.7 244.2,76.7 244.5,76.7 244.7,76.6 244.9,76.6 245.1,76.6 245.3,76.5 245.5,76.5 245.7,76.5 245.9,76.4 246.2,76.4 246.4,76.4 246.6,76.3 246.8,76.3 247.0,76.3 247.2,76.2 247.4,76.2 247.7,76.2 247.9,76.1 248.1,76.1 248.3,76.1 248.5,76.0 248.7,76.0 248.9,76.0 249.1,76.0 249.4,75.9 249.6,75.9 249.8,75.9 250.0,75.8 250.2,75.8 250.4,75.8 250.6,75.7 250.9,75.7 251.1,75.7 251.3,75.6 251.5,75.6 251.7,75.6 251.9,75.6 252.1,75.5 252.3,75.5 252.6,75.5 252.8,75.4 253.0,75.4 253.2,75.4 253.4,75.3 253.6,75.3 253.8,75.3 254.1,75.2 254.3,75.2 254.5,75.2 254.7,75.2 254.9,75.1 255.1,75.1 255.3,75.1 255.5,75.0 255.8,75.0 256.0,75.0 256.2,74.9 256.4,74.9 256.6,74.9 256.8,74.9 257.0,74.8 257.3,74.8 257.5,74.8 257.7,74.7 257.9,74.7 258.1,74.7 258.3,74.6 258.5,74.6 258.7,74.6 259.0,74.6 259.2,74.5 259.4,74.5 259.6,74.5 259.8,74.4 260.0,74.4 260.2,74.4 260.5,74.3 260.7,74.3 260.9,74.3 261.1,74.3 261.3,74.2 261.5,74.2 261.7,74.2 261.9,74.1 262.2,74.1 262.4,74.1 262.6,74.1 262.8,74.0 263.0,74.0 263.2,74.0 263.4,73.9 263.7,73.9 263.9,73.9 264.1,73.8 264.3,73.8 264.5,73.8 264.7,73.8 264.9,73.7 265.1,73.7 265.4,73.7 265.6,73.6 265.8,73.6 266.0,73.6 266.2,73.6 266.4,73.5 266.6,73.5 266.9,73.5 267.1,73.4 267.3,73.4 267.5,73.4 267.7,73.4 267.9,73.3 268.1,73.3 268.3,73.3 268.6,73.2 268.8,73.2 269.0,73.2 269.2,73.2 269.4,73.1 269.6,73.1 269.8,73.1 270.1,73.0 270.3,73.0 270.5,73.0 270.7,73.0 270.9,72.9 271.1,72.9 271.3,72.9 271.5,72.9 271.8,72.8 272.0,72.8 272.2,72.8 272.4,72.7 272.6,72.7 272.8,72.7 273.0,72.7 273.3,72.6 273.5,72.6 273.7,72.6 273.9,72.5 274.1,72.5 274.3,72.5 274.5,72.5 274.7,72.4 275.0,72.4 275.2,72.4 275.4,72.4 275.6,72.3 275.8,72.3 276.0,72.3 276.2,72.2 276.5,72.2 276.7,72.2 276.9,72.2 277.1,72.1 277.3,72.1 277.5,72.1 277.7,72.1 277.9,72.0 278.2,72.0 278.4,72.0 278.6,71.9 278.8,71.9 279.0,71.9 279.2,71.9 279.4,71.8 279.7,71.8 279.9,71.8 280.1,71.8 280.3,71.7 280.5,71.7 280.7,71.7 280.9,71.6 281.1,71.6 281.4,71.6 281.6,71.6 281.8,71.5 282.0,71.5\"/><circle class=\"pt\" cx=\"90.0\" cy=\"126.0\" r=\"3.2\"/></svg></div>"}, {"kind": "blank", "p": "Describe y = −log₂(x − 3) + 4 as transformations of y = log₂ x.", "tag": "", "marks": "", "flat": [{"t": "Shift __B1__ units right and __B2__ units up", "a": {"B1": "3", "B2": "4"}}, {"t": "Reflect in the __B1__", "a": {"B1": "x-axis"}, "expr": "words", "accept": ["x axis", "x", "the x-axis", "the x axis", "horizontal axis"]}], "sol": "x − 3 inside: right 3; + 4 outside: up 4.\nThe minus sign is outside the log, so it reflects in the x-axis."}, {"kind": "mcq", "text": "As x → ∞, f(x) = 2⁻ˣ + 3 approaches what value?", "opts": ["−∞", "3", "∞", "0"], "correct": 1, "tag": "", "sol": "2⁻ˣ = (1/2)ˣ → 0 as x → ∞, so f(x) → 3, its horizontal asymptote."}, {"kind": "blank", "p": "f(x) = 2 · 3ˣ. Find its inverse.", "tag": "", "marks": "", "flat": [{"t": "f⁻¹(x) = __B1__", "a": {"B1": "ln(x/2)/ln(3)"}, "expr": "calc"}, {"t": "Domain of f⁻¹: __B1__", "a": {"B1": "(0, ∞)"}, "expr": "words", "accept": ["(0,∞)", "(0,inf)", "(0,infinity)", "(0,oo)", "(0,+∞)", "(0,+inf)", "(0,+infinity)", "x>0", "0<x", "{x|x>0}"]}], "sol": "x = 2 · 3ʸ ⇒ 3ʸ = x/2 ⇒ y = log₃(x/2) = ln(x/2)/ln 3.\nThe range of f is (0, ∞), so the domain of f⁻¹ is (0, ∞)."}]}, {"id": "s9", "label": "D · Applications", "sub": "Timed test · 15 minutes · 8 new questions: interest, growth, decay, logistic models", "slides": [{"kind": "blank", "p": "$3000 is invested at 4.8% compounded quarterly.", "tag": "", "marks": "", "flat": [{"t": "Rate per quarter: __B1__ (decimal)", "a": {"B1": "0.012"}}, {"t": "Value after 6 years ≈ $__B1__ (to the cent)", "a": {"B1": "3994.42"}, "expr": "approx"}], "sol": "0.048/4 = 0.012.\n3000(1.012)²⁴ ≈ $3994.42."}, {"kind": "mcq", "text": "How long does money take to double at 5.5% compounded continuously?", "opts": ["≈ 18.182 years", "≈ 12.946 years", "≈ 12.603 years", "≈ 13.091 years"], "correct": 2, "tag": "", "sol": "e⁰·⁰⁵⁵ᵗ = 2 ⇒ t = ln 2/0.055 ≈ 12.603 years. 12.946 = ln 2/ln 1.055 is the answer for yearly compounding, 18.182 = 1/0.055 forgets the ln 2, and 13.091 = 72/5.5 is only the rule-of-72 estimate."}, {"kind": "blank", "p": "A culture grows from 400 to 1000 bacteria in 3 hours, y = neᵏᵗ. (3 d.p.)", "tag": "", "marks": "", "flat": [{"t": "k ≈ __B1__ per hour", "a": {"B1": "0.305"}, "expr": "approx"}, {"t": "It reaches 10 000 after t ≈ __B1__ hours", "a": {"B1": "10.539"}, "expr": "approx"}], "sol": "e³ᵏ = 2.5 ⇒ k = ln 2.5/3 ≈ 0.305.\neᵏᵗ = 25 ⇒ t = ln 25/k = 3 ln 25/ln 2.5 ≈ 10.539."}, {"kind": "mcq", "text": "A substance has a half-life of 12 years. What fraction is left after 30 years?", "opts": ["≈ 0.250", "≈ 0.083", "≈ 0.177", "≈ 0.400"], "correct": 2, "tag": "", "sol": "30/12 = 2.5 half-lives: (1/2)²·⁵ ≈ 0.177. 0.25 is only two half-lives."}, {"kind": "blank", "p": "A population follows P(t) = 900/(1 + 44e⁻⁰·⁶ᵗ). (3 d.p.)", "tag": "", "marks": "", "flat": [{"t": "P(0) = __B1__", "a": {"B1": "20"}}, {"t": "P reaches 450 at t ≈ __B1__", "a": {"B1": "6.307"}, "expr": "approx"}], "sol": "900/45 = 20.\n44e⁻⁰·⁶ᵗ = 1 ⇒ t = ln 44/0.6 ≈ 6.307."}, {"kind": "mcq", "text": "A $24 000 car loses 18% of its value each year. What is it worth after 5 years?", "opts": ["≈ $2400.00", "≈ $1.94", "≈ $9758.80", "≈ $8897.76"], "correct": 3, "tag": "", "sol": "24 000(0.82)⁵ ≈ $8897.76. A straight-line loss of 18% of $24 000 each year would leave $2400."}, {"kind": "blank", "p": "What continuous rate turns $5000 into $8000 in 7 years?", "tag": "", "marks": "", "flat": [{"t": "r = __B1__ (exact)", "a": {"B1": "ln(1.6)/7"}, "expr": "calc"}, {"t": "r ≈ __B1__ % (3 d.p.)", "a": {"B1": "6.714"}, "expr": "approx"}], "sol": "5000e⁷ʳ = 8000 ⇒ e⁷ʳ = 1.6 ⇒ r = ln 1.6/7.\n≈ 0.06714, about 6.714%."}, {"kind": "mcq", "text": "A flu model for a school of 1200 is N(t) = 1200/(1 + 599e⁻⁰·⁹ᵗ). How many students were infected at the start?", "opts": ["2", "1200", "600", "599"], "correct": 0, "tag": "", "sol": "N(0) = 1200/(1 + 599) = 1200/600 = 2."}]}];
/* ================= build slide lists ================= */
var SLIDES = {}; SECTIONS.forEach(function(sec){ SLIDES[sec.id]=sec.slides; });
var TAB_DEFS = SECTIONS.map(function(sec){ return {id:sec.id, label:sec.label, sub:sec.sub}; });

/* ================= state ================= */
function blankItem(slide){
  if(slide.kind==='mcq'||slide.kind==='ar'){
    return {status:'unanswered', attempts:0, choice:undefined};
  }
  return {status:'unanswered', curStep:0, stepStates: slide.flat.map(function(){ return {status:'unanswered', attempts:0, inputs:{}}; })};
}
function defaultState(){
  var s={tabs:{}};
  TAB_DEFS.forEach(function(td){
    s.tabs[td.id] = { idx:0, maxReached:0, items: SLIDES[td.id].map(function(sl){ return blankItem(sl); }) };
  });
  return s;
}
var appState = {mode:null, learning:null, quiz:null};
var state = null;      // alias for appState[appState.mode]
var MODE = null;
var activeTab=TAB_DEFS[0].id;

function setMode(m){
  appState.mode = m;
  if(!appState[m]) appState[m] = defaultState();
  state = appState[m];
  MODE = m;
}
/* ================= student accounts (saved on this device) ================= */
var SHEET_KEY='sopaan-precalc-u2';
var ACC_KEY='sopaan-students-v1';
var storageOK=true;
var MEM={};
function lsGet(k){ var r=null; try{ r=localStorage.getItem(k); }catch(e){ storageOK=false; }
  if(r===null||r===undefined) r=MEM[k]||null; try{ return r?JSON.parse(r):null; }catch(e){ return null; } }
function lsSet(k,v){ var j=JSON.stringify(v); MEM[k]=j; try{ localStorage.setItem(k,j); return true; }catch(e){ storageOK=false; return false; } }
try{ localStorage.setItem('sopaan-probe','1'); localStorage.removeItem('sopaan-probe'); }catch(e){ storageOK=false; }
function hashPin(pin,salt){ var h=2166136261, str=salt+'|'+pin; for(var i=0;i<str.length;i++){ h^=str.charCodeAt(i); h=Math.imul(h,16777619)>>>0; } return h.toString(36); }
function accKey(name,roll){ return (name.trim().toLowerCase().replace(/\s+/g,' ')+'#'+roll.trim().toLowerCase()); }
function accounts(){ return lsGet(ACC_KEY)||{students:{}}; }
var student=null; // {key,name,roll}
var records=[];   // finished-tab history for this student on this sheet
function progKey(){ return SHEET_KEY+'::'+student.key; }

function loadState(){
  appState = {mode:null, learning:null, quiz:null}; records=[]; activeTab=TAB_DEFS[0].id;
  var saved=lsGet(progKey());
  if(!saved) return;
  try{
    ['learning','quiz'].forEach(function(m){
      if(saved[m] && saved[m].tabs){
        var fresh = defaultState();
        TAB_DEFS.forEach(function(td){
          if(saved[m].tabs[td.id] && saved[m].tabs[td.id].items && saved[m].tabs[td.id].items.length===SLIDES[td.id].length){
            fresh.tabs[td.id] = saved[m].tabs[td.id];
          }
        });
        appState[m] = fresh;
      }
    });
    if(saved.mode==='learning' || saved.mode==='quiz') appState.mode = saved.mode;
    if(saved.activeTab && TAB_DEFS.some(function(t){ return t.id===saved.activeTab; })) activeTab = saved.activeTab;
    if(Array.isArray(saved.records)) records = saved.records;
  }catch(e){}
}
function saveState(){
  if(!student) return;
  lsSet(progKey(), {mode:appState.mode, learning:appState.learning, quiz:appState.quiz, activeTab:activeTab, records:records, updated:Date.now()});
  var acc=accounts(); if(acc.students[student.key]){ acc.students[student.key].last=Date.now(); lsSet(ACC_KEY,acc); }
}
function addRecord(mode, tabId, correct, revealed, skipped, total){
  records.unshift({at:Date.now(), mode:mode, tab:tabId, correct:correct, revealed:revealed, skipped:skipped, total:total});
  if(records.length>60) records.length=60;
  saveState();
}
function fmtDate(ms){ try{ return new Date(ms).toLocaleString(undefined,{day:'numeric',month:'short',hour:'2-digit',minute:'2-digit'}); }catch(e){ return ''; } }

function renderWho(){
  var el=document.getElementById('whoBar');
  if(!student){ el.hidden=true; el.innerHTML=''; return; }
  el.hidden=false;
  el.innerHTML='Signed in as <b>'+esc(student.name)+'</b> · Roll '+esc(student.roll)+
    ' <button id="btnRecord">My record</button> <button id="btnSignOut">Sign out</button>';
  document.getElementById('btnRecord').addEventListener('click', renderRecord);
  document.getElementById('btnSignOut').addEventListener('click', signOut);
}
function signOut(){
  saveState(); student=null; state=null; MODE=null;
  var acc=accounts(); delete acc.current; lsSet(ACC_KEY,acc);
  document.getElementById('modePill').hidden=true;
  renderWho(); renderLogin();
}
function signIn(key){
  var acc=accounts(); var st=acc.students[key]; if(!st) return;
  student={key:key, name:st.name, roll:st.roll};
  acc.current=key; st.last=Date.now(); lsSet(ACC_KEY,acc);
  loadState(); renderWho();
  if(appState.mode==='learning' || appState.mode==='quiz'){
    setMode(appState.mode); document.getElementById('modePill').hidden=false; updateModePill();
    showChrome(true); buildTabbar(); renderSlide();
    showToast('Welcome back, '+st.name.split(' ')[0]+'. Picking up where you left off.');
  } else {
    renderModePicker();
  }
}
function renderLogin(msg){
  showChrome(false);
  var acc=accounts(); var keys=Object.keys(acc.students).sort(function(a,b){ return (acc.students[b].last||0)-(acc.students[a].last||0); });
  var h='<div class="login-card"><h2>Student sign-in</h2>'+
    '<p class="lead">Sign in to save your answers, see your record and continue where you left off next time.</p>';
  if(!storageOK) h+='<div class="login-err">This browser is blocking saved data (for example, a private window). You can still practise, but progress will not be kept after you close the page.</div>';
  if(msg) h+='<div class="login-err">'+esc(msg)+'</div>';
  if(keys.length){
    h+='<div class="known"><span class="known-label">Continue as</span>';
    keys.slice(0,6).forEach(function(k){ var st=acc.students[k];
      h+='<button class="known-btn" data-k="'+esc(k)+'"><span>'+esc(st.name)+' <small>· Roll '+esc(st.roll)+'</small></span><small>'+(st.last?'Last active '+fmtDate(st.last):'')+'</small></button>'; });
    h+='</div>';
  }
  h+='<form id="loginForm" novalidate>'+
    '<div class="fld"><label for="lgName">Full name</label><input id="lgName" autocomplete="name" required></div>'+
    '<div class="fld-row"><div class="fld"><label for="lgRoll">Roll no.</label><input id="lgRoll" required></div>'+
    '<div class="fld"><label for="lgPin">4-digit PIN</label><input id="lgPin" type="password" inputmode="numeric" maxlength="4" autocomplete="off" required></div></div>'+
    '<button class="btn btn-primary" type="submit" style="width:100%;">Sign in</button>'+
    '<p class="login-note">New here? Enter your name, roll no. and a PIN you will remember, and your profile is created. Progress is saved on this device, so use the same device and browser to continue.</p>'+
    '</form></div>';
  var wrap=document.getElementById('wrap'); wrap.innerHTML=h;
  wrap.querySelectorAll('.known-btn').forEach(function(b){
    b.addEventListener('click', function(){
      var st=accounts().students[b.dataset.k];
      document.getElementById('lgName').value=st.name; document.getElementById('lgRoll').value=st.roll;
      document.getElementById('lgPin').focus();
    });
  });
  document.getElementById('loginForm').addEventListener('submit', function(e){
    e.preventDefault();
    var name=document.getElementById('lgName').value.trim(), roll=document.getElementById('lgRoll').value.trim(), pin=document.getElementById('lgPin').value.trim();
    if(!name||!roll){ renderLoginErr('Enter your name and roll no.'); return; }
    if(!/^\d{4}$/.test(pin)){ renderLoginErr('Your PIN must be exactly 4 digits.'); return; }
    var k=accKey(name,roll); var acc=accounts();
    if(acc.students[k]){
      if(acc.students[k].pin!==hashPin(pin,k)){ renderLoginErr('That PIN does not match this name and roll no. Try again.'); return; }
    } else {
      acc.students[k]={name:name.replace(/\s+/g,' '), roll:roll, pin:hashPin(pin,k), created:Date.now()};
      lsSet(ACC_KEY,acc);
    }
    signIn(k);
  });
}
function renderLoginErr(m){
  var n=document.getElementById('lgName').value, r=document.getElementById('lgRoll').value;
  renderLogin(m); document.getElementById('lgName').value=n; document.getElementById('lgRoll').value=r; document.getElementById('lgPin').focus();
}
function tabSummary(m){
  var st=appState[m]; if(!st) return null;
  return TAB_DEFS.map(function(td){
    var items=st.tabs[td.id].items, n=items.length;
    var c=items.filter(function(i){return i.status==='correct';}).length;
    var done=items.filter(function(i){return i.status!=='unanswered';}).length;
    return {label:td.label, n:n, done:done, correct:c};
  });
}
function renderRecord(){
  showChrome(false);
  var tabLabel=function(id){ var t=TAB_DEFS.find(function(x){return x.id===id;}); return t?t.label:id; };
  var h='<div class="rec-card"><h2>'+esc(student.name)+'’s record</h2><p class="rec-empty" style="margin:0 0 12px;">Roll '+esc(student.roll)+' · Right Triangles and Trigonometry</p>';
  ['learning','quiz'].forEach(function(m){
    var sum=tabSummary(m);
    h+='<h3>'+(m==='learning'?'📘 Learning Sheet':'📝 Quiz Mode')+'</h3>';
    if(!sum){ h+='<p class="rec-empty">Not started yet.</p>'; return; }
    h+='<div class="rec-table-wrap"><table class="rec-table"><thead><tr><th>Section</th><th>Progress</th><th>Correct first time</th></tr></thead><tbody>';
    sum.forEach(function(r){ var pct=Math.round(r.done/r.n*100);
      h+='<tr><td>'+r.label+'</td><td><span class="rec-bar"><i style="width:'+pct+'%"></i></span>'+r.done+' / '+r.n+'</td><td>'+(m==='quiz'?'—':r.correct+' / '+r.n)+'</td></tr>'; });
    h+='</tbody></table></div>';
  });
  h+='</div><div class="rec-card"><h3>Finished sections</h3>';
  if(!records.length){ h+='<p class="rec-empty">No sections finished yet. Each time you finish a tab, your score is recorded here.</p>'; }
  else {
    h+='<div class="rec-table-wrap"><table class="rec-table"><thead><tr><th>When</th><th>Mode</th><th>Section</th><th>Score</th></tr></thead><tbody>';
    records.forEach(function(r){ h+='<tr><td>'+fmtDate(r.at)+'</td><td>'+(r.mode==='quiz'?'Quiz':'Learning')+'</td><td>'+tabLabel(r.tab)+'</td><td>'+r.correct+' / '+r.total+(r.mode==='learning'?' <span class="rec-empty">('+r.revealed+' revealed, '+r.skipped+' skipped)</span>':'')+'</td></tr>'; });
    h+='</tbody></table></div>';
  }
  h+='</div><button class="btn btn-primary" id="btnBack">'+(MODE?'Back to practice':'Choose a mode')+'</button>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('btnBack').addEventListener('click', function(){
    if(MODE){ showChrome(true); buildTabbar(); renderSlide(); } else renderModePicker();
  });
  window.scrollTo({top:0});
}

/* ================= tab bar ================= */
function buildTabbar(){
  var el=document.getElementById('tabbar');
  el.innerHTML = '<button class="tab-btn'+(activeTab==='theory'?' active':'')+'" data-tab="theory">Theory<span class="tab-count">notes</span></button>' + TAB_DEFS.map(function(t){
    return '<button class="tab-btn'+(t.id===activeTab?' active':'')+'" data-tab="'+t.id+'">'+t.label+'<span class="tab-count">'+SLIDES[t.id].length+'</span></button>';
  }).join('') + '<button class="tab-btn'+(activeTab==='report'?' active':'')+'" data-tab="report">📊 Report<span class="tab-count">pie</span></button>';
  el.querySelectorAll('.tab-btn').forEach(function(btn){
    btn.addEventListener('click', function(){ activeTab=btn.dataset.tab; buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); });
  });
}

/* ================= rendering ================= */
function canProceed(item){ return item.status==='correct'||item.status==='revealed'||item.status==='skipped'; }

function renderSlide(){
  if(!state.tabs[activeTab]){ activeTab=TAB_DEFS[0].id; }
  var ts = state.tabs[activeTab];
  var slides = SLIDES[activeTab];
  if(ts.idx>=slides.length||ts.idx<0) ts.idx=0;
  var idx = ts.idx;
  var slide = slides[idx];
  var item = ts.items[idx];

  var tdef=TAB_DEFS.find(function(t){return t.id===activeTab;});
  document.getElementById('spLabel').textContent = tdef.label+' · Question '+(idx+1)+' of '+slides.length;
  document.getElementById('secSub').textContent = tdef.label+' — '+tdef.sub;
  document.getElementById('spFill').style.width = Math.round(((idx)/(Math.max(slides.length-1,1)))*100)+'%';

  var h='<div class="qcard">';
  if(slide.kind==='mcq' || slide.kind==='ar'){
    h += renderChoiceBody(slide, item, idx);
  } else {
    h += renderBlankBody(slide, item, idx);
  }
  h += '<div class="feedback" id="feedbackBox"></div>';
  if(MODE==='learning' && (item.status==='correct'||item.status==='revealed')) h += solutionHTML(slide);
  h += '</div>';

  document.getElementById('wrap').innerHTML = h;
  wireSlideEvents(slide, item, idx);
  restoreFeedback(item);
  renderNavbar(item);
  updateFab();
  saveState();
}

function solutionHTML(slide){
  if(!slide.sol) return '';
  return '<div class="solution"><div class="sol-h">Solution</div>'+slide.sol.split('\n').map(function(l){ return '<div class="sol-line">'+fr(esc(l))+'</div>'; }).join('')+'</div>';
}
var LETTERS=['a','b','c','d','e','f'];
function chosenHTML(slide,item){
  var opts = slide.kind==='mcq' ? slide.opts : AR_OPTIONS;
  if(item.choice===undefined) return '';
  var ok=item.choice===slide.correct;
  var h='<div class="chosen '+(ok?'ok':'bad')+'"><b>Your answer:</b> ('+LETTERS[item.choice]+') '+fr(esc(opts[item.choice]))+(ok?' ✓':' ✗')+'</div>';
  if(!ok) h+='<div class="chosen ok"><b>Correct answer:</b> ('+LETTERS[slide.correct]+') '+fr(esc(opts[slide.correct]))+'</div>';
  return h;
}
function renderChoiceBody(slide, item, idx){
  var h='<div class="qhead"><div class="qnum">'+(idx+1)+'</div>';
  if(slide.kind==='mcq'){
    h += '<div class="qtext">'+fr(esc(slide.text))+(slide.tag?'<span class="qtag">'+esc(slide.tag)+'</span>':'')+'</div>';
  } else {
    h += '<div class="qtext"><span class="qtag" style="margin-left:0;margin-right:6px;">A / R</span>Assertion (A): '+fr(esc(slide.a))+'<br>Reason (R): '+fr(esc(slide.r))+(slide.tag?'<span class="qtag">'+esc(slide.tag)+'</span>':'')+'</div>';
  }
  h += '</div>';
  if(slide.fig) h += '<div class="fig">'+slide.fig+'</div>';
  var opts = slide.kind==='mcq' ? slide.opts : AR_OPTIONS;
  if(MODE==='quiz') h += '<div class="quiz-hint">Quiz mode — pick an option. The correct answer is revealed once you finish this tab.</div>';
  var locked = MODE==='learning' && (item.status==='correct' || item.status==='revealed');
  h += '<div class="options">';
  opts.forEach(function(opt,i){
    var cls='opt';
    if(locked){
      if(i===slide.correct) cls+=' is-correct';
      else if(item.choice===i) cls+=' is-wrong';
      cls+=' locked';
    }
    if(item.choice===i) cls+=' is-chosen';
    h += '<label class="'+cls+'"><input type="radio" name="choice" value="'+i+'" '+(item.choice===i?'checked':'')+' '+(locked?'disabled':'')+'> <span class="opt-l">('+LETTERS[i]+')</span> <span class="opt-t">'+fr(esc(opt))+'</span>'+(item.choice===i?'<span class="opt-tag">'+(locked?(i===slide.correct?'Your answer ✓':'Your answer ✗'):'Selected')+'</span>':'')+'</label>';
  });
  h += '</div>';
  if(locked) h += chosenHTML(slide,item);
  return h;
}

function renderBlankBody(slide, item, idx){
  var h='<div class="qhead"><div class="qnum">'+(idx+1)+'</div><div class="qtext">';
  if(slide.kind==='case'){ h += '<b>'+esc(slide.title)+'.</b> '+esc(slide.body); }
  else { var pp=fr(esc(slide.p)).split('\n'); h += pp[0]+pp.slice(1).map(function(x){return '<span class="datline">'+x+'</span>';}).join(''); }
  h += (slide.tag?'<span class="qtag">'+esc(slide.tag)+'</span>':'')+'</div>';
  if(slide.marks) h += '<div class="marks-pill">'+slide.marks+'</div>';
  h += '</div>';
  if(slide.fig) h += '<div class="fig">'+slide.fig+'</div>';

  var total = slide.flat.length;
  var hasExpr = slide.flat.some(function(s){ return s.expr===true; });
  var hasFrac = slide.flat.some(function(s){ return ['fv','fe','fl','fm','fi','flist'].indexOf(s.expr)>=0; });
  var blankCount=0; slide.flat.forEach(function(s){ blankCount+=Object.keys(s.a).length; });

  if(MODE==='quiz'){
    h += '<div class="step-badge">'+blankCount+' blank'+(blankCount===1?'':'s')+' in this question</div>';
    h += '<div class="quiz-hint">Quiz mode — fill in what you can. Correct answers are revealed once you finish this tab.</div>';
    if(hasFrac) h += '<div class="quiz-hint">Type fractions like <b>3/4</b> and mixed numbers like <b>2 3/4</b> (whole number, space, fraction).</div>';
    if(hasExpr) h += '<div class="quiz-hint">Type exact answers like <b>ln(200)</b>, <b>(1+sqrt(21))/2</b>, <b>1+e^2</b> or <b>ln(40)/ln(5)</b>; decimals like <b>11.725</b>. Use ^ for powers and brackets after ln( ) and log( ). Any equivalent form is accepted.</div>';
    h += '<div class="steps">';
    for(var qi=0; qi<total; qi++){
      var qstep = slide.flat[qi];
      var qss = item.stepStates[qi];
      if(qstep.partLabel) h += '<div class="subpart-label">'+esc(qstep.partLabel)+'</div>';
      if(qstep.orDivider) h += '<div class="or-divider">OR</div>';
      var qline = fr(qstep.t);
      Object.keys(qstep.a).forEach(function(bkey){
        var val = qss.inputs[bkey]||'';
        var inp='<input class="blank-input'+(['fv','fe','fl','fm','fi','dec'].indexOf(qstep.expr)>=0?' fr':(qstep.expr==='flist'||qstep.expr==='dlist'||qstep.expr==='glist')?' wide':qstep.expr===true?' expr':(qstep.expr==='words'||qstep.expr==='list'||qstep.expr==='expanded'||qstep.expr==='set'||qstep.expr==='primes'||qstep.expr==='trans'||qstep.expr==='rot'?' wide':''))+'" data-step="'+qi+'" data-bkey="'+bkey+'" value="'+esc(val)+'">';
        qline = qline.replace('__'+bkey+'__', inp);
      });
      if(qstep.fig) h += '<div class="fig">'+qstep.fig+'</div>';
      h += '<div class="step-line">'+qline+'</div>';
    }
    h += '</div>';
    return h;
  }

  if(hasFrac) h += '<div class="quiz-hint">Type fractions like <b>3/4</b> and mixed numbers like <b>2 3/4</b> (whole number, space, fraction).</div>';
  if(hasExpr) h += '<div class="quiz-hint">Type exact answers like <b>ln(200)</b>, <b>(1+sqrt(21))/2</b>, <b>1+e^2</b> or <b>ln(40)/ln(5)</b>; decimals like <b>11.725</b>. Use ^ for powers and brackets after ln( ) and log( ). Any equivalent form is accepted.</div>';
  var locked = item.status==='correct' || item.status==='revealed';
  var upto = locked ? total-1 : item.curStep;
  h += '<div class="step-badge">Step '+(Math.min(item.curStep,total-1)+1)+' of '+total+'</div>';
  h += '<div class="steps">';
  for(var i=0;i<=upto;i++){
    var step = slide.flat[i];
    var ss = item.stepStates[i];
    if(step.partLabel) h += '<div class="subpart-label">'+esc(step.partLabel)+'</div>';
    if(step.orDivider) h += '<div class="or-divider">OR</div>';
    var resolved = ss.status==='correct' || ss.status==='revealed';
    var line = fr(step.t);
    Object.keys(step.a).forEach(function(bkey){
      var fs = ss.inputs['fs_'+bkey];
      var cls = fs==='correct'?'is-correct':(fs==='wrong'?'is-wrong':'');
      var val = ss.inputs[bkey]||'';
      var dis = resolved ? 'disabled':'';
      var inp='<input class="blank-input '+cls+(['fv','fe','fl','fm','fi','dec'].indexOf(step.expr)>=0?' fr':(step.expr==='flist'||step.expr==='dlist'||step.expr==='glist')?' wide':step.expr===true?' expr':(step.expr==='words'||step.expr==='list'||step.expr==='expanded'||step.expr==='set'||step.expr==='primes'||step.expr==='trans'||step.expr==='rot'?' wide':''))+'" data-step="'+i+'" data-bkey="'+bkey+'" value="'+esc(val)+'" '+dis+'>';
      line = line.replace('__'+bkey+'__', inp);
    });
    if(step.fig) h += '<div class="fig">'+step.fig+'</div>';
    h += '<div class="step-line'+(resolved?' resolved':'')+'">'+line+'</div>';
    if(ss.status==='revealed'){
      var reveals=[];
      Object.keys(step.a).forEach(function(bkey){ reveals.push(bkey+' = '+esc(step.a[bkey])); });
      h += '<div class="reveal-note">correct: '+reveals.join(', ')+'</div>';
    }
  }
  h += '</div>';
  return h;
}

var __flash=null;
function restoreFeedback(item){
  var fb=document.getElementById('feedbackBox'); if(!fb) return;
  if(__flash){ fb.className='feedback show '+__flash.c; fb.innerHTML=__flash.h; __flash=null; return; }
  if(MODE==='quiz'){ fb.className='feedback'; fb.innerHTML=''; return; }
  if(item.status==='correct'){ fb.className='feedback show ok'; fb.innerHTML='<b>All done — correct!</b>'; }
  else if(item.status==='revealed'){ fb.className='feedback show reveal'; fb.innerHTML='<b>Answer revealed above.</b> Move on whenever you’re ready.'; }
  else if(item.status==='skipped'){ fb.className='feedback show retry'; fb.innerHTML='Skipped — you can answer it now and press <b>Check</b>, or come back later from the Question Palette.'; }
  else { fb.className='feedback'; fb.innerHTML=''; }
}

function slideIsAnswered(slide,item){
  if(slide.kind==='mcq'||slide.kind==='ar') return item.choice!==undefined;
  return item.stepStates.some(function(ss){ return Object.keys(ss.inputs).some(function(k){ return k.indexOf('fs_')!==0 && ss.inputs[k] && String(ss.inputs[k]).trim()!==''; }); });
}
function renderNavbar(item){
  var ts = state.tabs[activeTab];
  var slides = SLIDES[activeTab];
  var slide = slides[ts.idx];
  var isLast = ts.idx === slides.length-1;
  var h='';
  h += '<button class="btn" id="btnPrev" '+(ts.idx===0?'disabled':'')+'>&larr; Previous</button>';

  if(MODE==='quiz'){
    h += '<button class="btn" id="btnSkip">Skip</button>';
    h += '<span class="spacer"></span>';
    h += '<button class="btn btn-primary" id="btnNext">'+(isLast?'Finish':'Next →')+'</button>';
  } else {
    h += '<button class="btn" id="btnSkip" '+(item.status!=='unanswered'?'disabled':'')+'>Skip</button>';
    h += '<span class="spacer"></span>';
    h += '<button class="btn btn-primary" id="btnCheck" '+((item.status!=='unanswered'&&item.status!=='skipped')?'disabled':'')+'>Check</button>';
    h += '<button class="btn btn-primary" id="btnNext" '+(canProceed(item)?'':'disabled')+'>'+(isLast?'Finish':'Next →')+'</button>';
  }
  document.getElementById('navbarInner').innerHTML = h;

  document.getElementById('btnPrev').addEventListener('click', function(){ if(ts.idx>0){ ts.idx--; renderSlide(); } });

  if(MODE==='quiz'){
    document.getElementById('btnSkip').addEventListener('click', function(){
      item.status='skipped';
      advanceQuiz(ts, slides);
    });
    document.getElementById('btnNext').addEventListener('click', function(){
      item.status = slideIsAnswered(slide,item) ? 'answered' : 'unanswered';
      advanceQuiz(ts, slides);
    });
  } else {
    document.getElementById('btnSkip').addEventListener('click', function(){
      if(item.status==='unanswered'){ item.status='skipped'; renderSlide(); }
    });
    document.getElementById('btnNext').addEventListener('click', function(){
      if(!canProceed(item)) return;
      if(ts.idx < slides.length-1){ ts.idx++; ts.maxReached=Math.max(ts.maxReached, ts.idx); renderSlide(); }
      else { renderFinished(); }
    });
    document.getElementById('btnCheck').addEventListener('click', function(){ handleCheck(); });
  }
}
function advanceQuiz(ts, slides){
  if(ts.idx < slides.length-1){ ts.idx++; ts.maxReached=Math.max(ts.maxReached, ts.idx); renderSlide(); }
  else { renderFinished(); }
}

function wireSlideEvents(slide, item, idx){
  document.querySelectorAll('input[type="radio"][name="choice"]').forEach(function(r){
    r.addEventListener('change', function(){ item.choice=parseInt(r.value,10); saveState();
      document.querySelectorAll('.opt').forEach(function(l){ l.classList.remove('is-chosen'); var t=l.querySelector('.opt-tag'); if(t) t.remove(); });
      var lab=r.closest('.opt'); lab.classList.add('is-chosen'); var tg=document.createElement('span'); tg.className='opt-tag'; tg.textContent='Selected'; lab.appendChild(tg); });
  });
  document.querySelectorAll('.blank-input').forEach(function(inp){
    inp.addEventListener('input', function(){
      var si=parseInt(inp.dataset.step,10), bk=inp.dataset.bkey;
      item.stepStates[si].inputs[bk]=inp.value;
      saveState();
    });
  });
}

function handleCheck(){
  var ts = state.tabs[activeTab];
  var slide = SLIDES[activeTab][ts.idx];
  var item = ts.items[ts.idx];
  if(item.status==='skipped') item.status='unanswered';
  var fb = document.getElementById('feedbackBox');

  if(slide.kind==='mcq' || slide.kind==='ar'){
    if(item.choice===undefined){ fb.className='feedback show err'; fb.innerHTML='Please choose an option first.'; return; }
    var ok = item.choice===slide.correct;
    if(ok){
      item.status='correct'; playSuccess();
      fb.className='feedback show ok'; fb.innerHTML='<b>Correct!</b>';
    } else {
      item.attempts=(item.attempts||0)+1;
      if(item.attempts>=2){ item.status='revealed'; playReveal(); }
      else { playWrong(); fb.className='feedback show retry'; fb.innerHTML='<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'; __flash={c:'retry',h:'<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'}; }
    }
    renderSlide();
    return;
  }

  // blank / case
  var step = slide.flat[item.curStep];
  var ss = item.stepStates[item.curStep];
  var blanks = Object.keys(step.a);
  var missing = blanks.some(function(k){ return !ss.inputs[k] || String(ss.inputs[k]).trim()===''; });
  if(missing){ fb.className='feedback show err'; fb.innerHTML='Fill in every blank in this step before checking.'; return; }

  var allGood=true;
  blanks.forEach(function(k){
    var good=answerMatches(ss.inputs[k], step.a[k], step.accept, step.expr);
    ss.inputs['fs_'+k]=good?'correct':'wrong';
    if(!good) allGood=false;
  });

  if(allGood){
    ss.status='correct'; playSuccess();
    advanceStepOrFinish(item, slide);
  } else {
    ss.attempts=(ss.attempts||0)+1;
    if(ss.attempts>=2){
      ss.status='revealed'; playReveal();
      advanceStepOrFinish(item, slide);
    } else {
      playWrong();
      fb.className='feedback show retry';
      fb.innerHTML='<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'; __flash={c:'retry',h:'<b>Not quite — try again</b> (attempt 1 of 2) <span class="attempts-dots"><span class="used"></span><span></span></span>'};
      renderSlide();
      return;
    }
  }
  renderSlide();
}

function advanceStepOrFinish(item, slide){
  var total = slide.flat.length;
  var hasExpr = slide.flat.some(function(s){ return s.expr===true; });
  var hasFrac = slide.flat.some(function(s){ return ['fv','fe','fl','fm','fi','flist'].indexOf(s.expr)>=0; });
  if(item.curStep < total-1){
    item.curStep++;
  } else {
    var anyRevealed = item.stepStates.some(function(ss){ return ss.status==='revealed'; });
    item.status = anyRevealed ? 'revealed' : 'correct';
  }
}

/* ================= palette ================= */
var overlay=document.getElementById('overlay');
function statusOf(tabId,i){
  var ts=state.tabs[tabId];
  if(i>ts.maxReached) return 'locked';
  if(i===ts.idx) return 'current';
  return ts.items[i].status==='unanswered' ? 'locked' : ts.items[i].status;
}
function buildPalette(){
  var slides=SLIDES[activeTab];
  document.getElementById('paletteTitle').textContent = TAB_DEFS.find(function(t){return t.id===activeTab;}).label+' · Question palette';
  var body=document.getElementById('paletteBody');
  var html='';
  for(var i=0;i<slides.length;i++){
    html += '<div class="chip" data-status="'+statusOf(activeTab,i)+'" data-idx="'+i+'">'+(i+1)+'</div>';
  }
  body.innerHTML = html;
  body.querySelectorAll('.chip').forEach(function(chip){
    chip.addEventListener('click', function(){
      var i=parseInt(chip.dataset.idx,10);
      var ts=state.tabs[activeTab];
      if(i>ts.maxReached){ showToast('Finish the earlier questions to unlock this one.'); return; }
      ts.idx=i; closePalette(); renderSlide();
    });
  });
}
function openPalette(){ buildPalette(); overlay.classList.add('show'); }
function closePalette(){ overlay.classList.remove('show'); }
var toastTimer;
function showToast(msg){
  var t=document.getElementById('toast'); t.textContent=msg; t.classList.add('show');
  clearTimeout(toastTimer); toastTimer=setTimeout(function(){ t.classList.remove('show'); },2200);
}
document.getElementById('paletteFab').addEventListener('click', openPalette);
document.getElementById('paletteClose').addEventListener('click', closePalette);
overlay.addEventListener('click', function(e){ if(e.target===overlay) closePalette(); });

function updateFab(){
  var slides=SLIDES[activeTab];
  var done=state.tabs[activeTab].items.filter(function(it){ return it.status==='correct'||it.status==='revealed'||it.status==='skipped'; }).length;
  document.getElementById('fabBadge').textContent = done+'/'+slides.length;
}

/* ================= overall progress + finish ================= */
function updateChapterProgress(){
  var total=0, done=0;
  TAB_DEFS.forEach(function(td){
    state.tabs[td.id].items.forEach(function(it){
      total++;
      if(it.status==='correct'||it.status==='revealed'||it.status==='skipped') done++;
    });
  });
  var pct = total>0 ? Math.round((done/total)*100) : 0;
  document.getElementById('cpFill').style.width=pct+'%';
  document.getElementById('cpLabel').textContent=pct+'% complete';
}
function isSlideCorrect(tabId,i){
  var slide=SLIDES[tabId][i], item=state.tabs[tabId].items[i];
  if(slide.kind==='mcq'||slide.kind==='ar') return item.choice===slide.correct;
  return slide.flat.every(function(step,si){
    var ss=item.stepStates[si];
    return Object.keys(step.a).every(function(k){ return answerMatches(ss.inputs[k], step.a[k], step.accept, step.expr); });
  });
}
function isSlideAttempted(tabId,i){
  var slide=SLIDES[tabId][i], item=state.tabs[tabId].items[i];
  if(slide.kind==='mcq'||slide.kind==='ar') return item.choice!==undefined;
  return slide.flat.some(function(step,si){
    var ss=item.stepStates[si];
    return Object.keys(step.a).some(function(k){ return ss.inputs[k] && String(ss.inputs[k]).trim()!==''; });
  });
}
function slideLabel(slide){
  var t = slide.kind==='case' ? slide.title : (slide.kind==='ar' ? slide.a : (slide.p||slide.text||''));
  t = String(t);
  return t.length>90 ? t.slice(0,90)+'…' : t;
}
function slideAnswerText(slide, item, correctSide){
  if(slide.kind==='mcq'||slide.kind==='ar'){
    var opts = slide.kind==='mcq' ? slide.opts : AR_OPTIONS;
    if(correctSide) return '('+LETTERS[slide.correct]+') '+opts[slide.correct];
    return item.choice!==undefined ? '('+LETTERS[item.choice]+') '+opts[item.choice] : '— not attempted —';
  }
  return slide.flat.map(function(step,si){
    var ss=item.stepStates[si];
    return Object.keys(step.a).map(function(k){
      return correctSide ? step.a[k] : (ss.inputs[k] || '—');
    }).join(', ');
  }).join('  |  ');
}

function renderFinished(){
  if(MODE==='quiz'){ renderQuizResults(); return; }
  var ts=state.tabs[activeTab];
  var correct=ts.items.filter(function(i){return i.status==='correct';}).length;
  var revealed=ts.items.filter(function(i){return i.status==='revealed';}).length;
  var skipped=ts.items.filter(function(i){return i.status==='skipped';}).length;
  var h='<div class="qcard done-card"><div class="big">✨</div><h2>Tab complete</h2>';
  h+='<p style="color:var(--ink-soft);font-size:14px;">You worked through all '+ts.items.length+' questions in this tab.</p>';
  if(!ts.recorded){ ts.recorded=true; addRecord('learning', activeTab, correct, revealed, skipped, ts.items.length); }
  h+='<div class="score-pills">'+
     '<span class="score-pill" style="background:var(--success-soft);color:var(--success);">'+correct+' correct</span>'+
     '<span class="score-pill" style="background:var(--danger-soft);color:var(--danger);">'+revealed+' revealed</span>'+
     '<span class="score-pill" style="background:var(--gold-soft);color:var(--retry-text);">'+skipped+' skipped</span></div>'+
     '<button class="btn btn-primary" id="btnReview">Review from question 1</button></div>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('btnReview').addEventListener('click', function(){ ts.idx=0; ts.recorded=false; renderSlide(); });
  updateChapterProgress(); saveState();
}

function renderQuizResults(){
  var ts=state.tabs[activeTab];
  var slides=SLIDES[activeTab];
  var correctCount=0, attemptedCount=0;
  var rowsHtml = slides.map(function(slide,i){
    var item=ts.items[i];
    var ok=isSlideCorrect(activeTab,i);
    var att=isSlideAttempted(activeTab,i);
    if(ok) correctCount++;
    if(att) attemptedCount++;
    var tagCls = ok?'ok':(att?'bad':'na');
    var tagText = ok?'Correct':(att?'Incorrect':'Not attempted');
    var row='<div class="review-row">';
    row+='<span class="review-tag '+tagCls+'">Q'+(i+1)+' · '+tagText+'</span>';
    row+='<div class="review-q">'+fr(esc(slideLabel(slide)))+'</div>';
    row+='<div class="review-ans"><b>Your answer:</b> '+fr(esc(slideAnswerText(slide,item,false)))+'</div>';
    if(!ok) row+='<div class="review-ans" style="color:var(--success);"><b>Correct answer:</b> '+fr(esc(slideAnswerText(slide,item,true)))+'</div>';
    if(slide.sol) row+='<details class="rev-sol"><summary>Show solution</summary>'+solutionHTML(slide)+'</details>';
    row+='</div>';
    return row;
  }).join('');

  addRecord('quiz', activeTab, correctCount, 0, 0, slides.length);
  var h='<div class="qcard done-card" style="text-align:left;">';
  h+='<div style="text-align:center;"><div class="big">🏁</div><h2>Quiz complete</h2>';
  h+='<p style="color:var(--ink-soft);font-size:14px;">'+correctCount+' / '+slides.length+' correct · '+attemptedCount+' attempted</p></div>';
  h+='<div style="margin-top:16px;">'+rowsHtml+'</div>';
  h+='<div style="text-align:center;margin-top:6px;"><button class="btn btn-primary" id="btnReview">Review from question 1</button></div>';
  h+='</div>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('btnReview').addEventListener('click', function(){ ts.idx=0; renderSlide(); });
  playSuccess();
  updateChapterProgress(); saveState();
}

/* ================= mode picker ================= */
function updateModePill(){
  var btn=document.getElementById('modePill');
  if(!btn) return;
  btn.textContent = MODE==='quiz' ? '📝 Quiz Mode · switch' : '📘 Learning Sheet · switch';
}
function showChrome(show){
  document.querySelector('.tabbar').style.display = show?'':'none';
  document.querySelector('.slide-progress').style.display = show?'':'none';
  document.querySelector('.navbar').style.display = show?'':'none';
  document.getElementById('paletteFab').style.display = show?'':'none';
}
function renderModePicker(){
  showChrome(false);
  var wrap=document.getElementById('wrap');
  wrap.innerHTML =
    '<div class="mode-pick">'+
      '<div class="mode-card" data-pick="learning"><div class="mode-icon">📘</div><h3>Learning Sheet</h3>'+
      '<p>Work through each question step by step with instant feedback — two tries, then the correct value is revealed right there so you can keep moving.</p></div>'+
      '<div class="mode-card" data-pick="quiz"><div class="mode-icon">📝</div><h3>Quiz Mode</h3>'+
      '<p>Attempt every question with no hints along the way. Your score and the full answer key are shown together once you finish the tab — just like the real exam.</p></div>'+
    '</div>';
  wrap.querySelectorAll('[data-pick]').forEach(function(card){
    card.addEventListener('click', function(){
      setMode(card.dataset.pick); activeTab='theory';
      document.getElementById('modePill').hidden=false;
      updateModePill();
      showChrome(true);
      buildTabbar();
      renderSlide();
    });
  });
}
document.getElementById('modePill').addEventListener('click', function(){
  if(!appState.mode){ return; }
  setMode(appState.mode==='quiz' ? 'learning' : 'quiz');
  updateModePill();
  showChrome(true);
  buildTabbar();
  renderSlide();
});

/* ================= boot ================= */
var _origRenderSlide = renderSlide;
renderSlide = function(){ _origRenderSlide(); updateChapterProgress(); updateModePill(); };


/* ================= theory tab ================= */
function renderTheory(){
  var wrap=document.getElementById('wrap');
  wrap.innerHTML='<div class="theory">'+fr(THEORY)+'</div>';
  document.querySelector('.slide-progress').style.display='none';
  document.querySelector('.navbar').style.display='none';
  document.getElementById('paletteFab').style.display='none';
  document.getElementById('secSub').textContent='Theory — notes, key ideas and worked examples';
  wrap.querySelectorAll('[data-go]').forEach(function(b){ b.addEventListener('click',function(){ activeTab=b.dataset.go; buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }); });
  wrap.querySelectorAll('[data-jump]').forEach(function(b){ b.addEventListener('click',function(){ var t=document.getElementById(b.dataset.jump); if(t) t.scrollIntoView({behavior:'smooth',block:'start'}); }); });
}
var _rsTheory = renderSlide;
renderSlide = function(){
  if(activeTab==='theory'){ renderTheory(); buildTabbar(); updateChapterProgress(); updateModePill(); saveState(); return; }
  document.querySelector('.slide-progress').style.display='';
  document.querySelector('.navbar').style.display='';
  document.getElementById('paletteFab').style.display='';
  _rsTheory();
};


/* ================= MYP criterion report ================= */
var CRIT_COL={A:'var(--accent-text)',B:'var(--gold)',C:'#8A6FC4',D:'#2F9AA0'};
function critStats(){
  return REPORT.map(function(r){
    var tabId=r[0], slides=SLIDES[tabId], ts=state&&state.tabs[tabId];
    var c=0,w=0,n=0;
    slides.forEach(function(sl,i){
      if(!ts||!ts.items[i]){ n++; return; }
      var it=ts.items[i];
      if(MODE==='learning'){
        if(it.status==='correct') c++; else if(it.status==='revealed') w++; else n++;
      } else {
        if(isSlideCorrect(tabId,i)) c++; else if(isSlideAttempted(tabId,i)) w++; else n++;
      }
    });
    var tot=slides.length, pct=tot?Math.round(c/tot*100):0;
    var lvl=Math.round(c/Math.max(tot,1)*8);
    return {tab:tabId,letter:r[1],name:r[2],c:c,w:w,n:n,tot:tot,pct:pct,lvl:lvl};
  });
}
function arcPath(cx,cy,r,a0,a1){
  if(a1-a0>=Math.PI*2-1e-6){ return 'M'+(cx-r)+','+cy+' a'+r+','+r+' 0 1,0 '+(2*r)+',0 a'+r+','+r+' 0 1,0 '+(-2*r)+',0 Z'; }
  var x0=cx+r*Math.sin(a0), y0=cy-r*Math.cos(a0), x1=cx+r*Math.sin(a1), y1=cy-r*Math.cos(a1);
  return 'M'+cx+','+cy+' L'+x0.toFixed(2)+','+y0.toFixed(2)+' A'+r+','+r+' 0 '+((a1-a0)>Math.PI?1:0)+',1 '+x1.toFixed(2)+','+y1.toFixed(2)+' Z';
}
function pieSVG(parts,size,hole,center,sub){
  var tot=parts.reduce(function(s,p){return s+p.v;},0), cx=size/2, cy=size/2, r=size/2-4, a=0, h='';
  if(!tot){ h+='<circle cx="'+cx+'" cy="'+cy+'" r="'+r+'" style="fill:var(--paper-2);stroke:var(--rule)"/>'; }
  parts.forEach(function(p){ if(!p.v) return; var b=a+p.v/tot*Math.PI*2; h+='<path d="'+arcPath(cx,cy,r,a,b)+'" style="fill:'+p.col+';stroke:var(--card);stroke-width:2"><title>'+esc(p.label)+': '+p.v+'</title></path>'; a=b; });
  if(hole) h+='<circle cx="'+cx+'" cy="'+cy+'" r="'+(r*hole)+'" style="fill:var(--card)"/>';
  if(center) h+='<text x="'+cx+'" y="'+(cy-(sub?4:0))+'" text-anchor="middle" dominant-baseline="middle" style="fill:var(--ink);font:700 '+(size>150?22:15)+'px Fraunces,serif">'+center+'</text>';
  if(sub) h+='<text x="'+cx+'" y="'+(cy+16)+'" text-anchor="middle" style="fill:var(--ink-soft);font:600 11px \'Source Sans 3\',sans-serif">'+sub+'</text>';
  return '<svg viewBox="0 0 '+size+' '+size+'" width="'+size+'" height="'+size+'" role="img">'+h+'</svg>';
}
function band(l){ return l===0?'0':(l<=2?'1–2':(l<=4?'3–4':(l<=6?'5–6':'7–8'))); }
function renderReport(){
  var st=critStats(), totC=0, totQ=0;
  st.forEach(function(s){ totC+=s.c; totQ+=s.tot; });
  var h='<div class="theory">';
  h+='<section class="note"><h2>Chapter test report</h2><p class="lt">'+(MODE==='quiz'?'<b>Quiz mode</b> results: answers are marked when you finish each test tab.':'<b>Learning mode</b> results: a question counts as correct only if you got it without the answer being revealed. Switch to Quiz mode for an exam-style score.')+'</p>';
  h+='<div class="rep-top"><div class="rep-pie">'+pieSVG(st.map(function(s){return {v:s.c,col:CRIT_COL[s.letter],label:'Criterion '+s.letter};}),200,0.55,totC+'/'+totQ,'correct')+'</div>';
  h+='<div class="rep-legend"><div class="rep-cap">Marks earned, by criterion</div>'+st.map(function(s){ return '<div class="rep-li"><span class="sw" style="background:'+CRIT_COL[s.letter]+'"></span><b>'+s.letter+'</b>&nbsp;'+esc(s.name)+'<span class="rep-n">'+s.c+' / '+s.tot+'</span></div>'; }).join('')+'</div></div></section>';
  h+='<div class="rep-grid">'+st.map(function(s){
    return '<div class="rep-card"><div class="rep-h"><span class="crit" style="background:'+CRIT_COL[s.letter]+'">'+s.letter+'</span>'+esc(s.name)+'</div>'+
      '<div class="rep-row">'+pieSVG([{v:s.c,col:'var(--success)',label:'Correct'},{v:s.w,col:'var(--danger)',label:'Incorrect'},{v:s.n,col:'var(--locked)',label:'Not attempted'}],120,0.5,s.pct+'%')+
      '<div class="rep-stats"><div><span class="sw" style="background:var(--success)"></span>Correct <b>'+s.c+'</b></div><div><span class="sw" style="background:var(--danger)"></span>Incorrect <b>'+s.w+'</b></div><div><span class="sw" style="background:var(--locked)"></span>Not attempted <b>'+s.n+'</b></div>'+
      '<div class="rep-lvl">Indicative level <b>'+s.lvl+'</b> / 8 <span>(band '+band(s.lvl)+')</span></div></div></div>'+
      '<button class="hub-btn" data-go="'+s.tab+'">Open Test '+s.letter+' →</button></div>';
  }).join('')+'</div>';
  h+='<p class="rep-note">Indicative level = fraction of questions correct × 8, rounded. It is a practice guide only; your teacher awards the real MYP criterion levels.</p></div>';
  var wrap=document.getElementById('wrap'); wrap.innerHTML=h;
  document.querySelector('.slide-progress').style.display='none';
  document.querySelector('.navbar').style.display='none';
  document.getElementById('paletteFab').style.display='none';
  document.getElementById('secSub').textContent='Report — chapter test results by MYP criterion';
  wrap.querySelectorAll('[data-go]').forEach(function(b){ b.addEventListener('click',function(){ activeTab=b.dataset.go; buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }); });
}
var _rsReport = renderSlide;
renderSlide = function(){
  if(activeTab==='report'){ renderReport(); buildTabbar(); updateChapterProgress(); updateModePill(); saveState(); return; }
  _rsReport();
};


/* ================= skipped-question return ================= */
function firstSkippedIdx(ts){
  for(var i=0;i<ts.items.length;i++){
    var it=ts.items[i];
    if(MODE==='quiz'){ if(!isSlideAttempted(activeTab,i)) return i; }
    else if(it.status==='skipped'||it.status==='unanswered') return i;
  }
  return -1;
}
function skippedList(ts){
  var out=[]; for(var i=0;i<ts.items.length;i++){ var it=ts.items[i];
    if(MODE==='quiz' ? !isSlideAttempted(activeTab,i) : (it.status==='skipped'||it.status==='unanswered')) out.push(i); }
  return out;
}
function renderSkipGate(ts){
  var list=skippedList(ts);
  var h='<div class="qcard done-card skip-gate"><div class="big">⏭️</div><h2>You skipped '+list.length+' question'+(list.length>1?'s':'')+'</h2>'+
    '<p style="color:var(--ink-soft);font-size:14px;">Answer them now, or submit the tab as it is. Answers are marked only when you submit.</p>'+
    '<div class="skip-chips">'+list.map(function(i){ return '<button class="chip skip-go" data-i="'+i+'">Q'+(i+1)+'</button>'; }).join('')+'</div>'+
    '<div class="skip-btns"><button class="btn btn-primary" id="btnGoSkipped">Answer skipped questions</button><button class="btn" id="btnSubmitAnyway">Submit anyway</button></div></div>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('navbarInner').innerHTML='';
  var go=function(i){ ts.idx=i; ts.maxReached=Math.max(ts.maxReached,i); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); };
  document.getElementById('btnGoSkipped').addEventListener('click',function(){ go(list[0]); });
  document.querySelectorAll('.skip-go').forEach(function(b){ b.addEventListener('click',function(){ go(parseInt(b.dataset.i,10)); }); });
  document.getElementById('btnSubmitAnyway').addEventListener('click',function(){ ts.submitOK=true; renderFinished(); ts.submitOK=false; });
  saveState();
}
var _rfSkip = renderFinished;
renderFinished = function(){
  var ts=state.tabs[activeTab];
  if(MODE==='quiz' && !ts.submitOK && skippedList(ts).length){ renderSkipGate(ts); return; }
  _rfSkip();
  if(MODE==='learning'){
    var list=skippedList(ts);
    if(list.length){
      var card=document.querySelector('.done-card');
      if(card){ var d=document.createElement('div'); d.className='skip-btns';
        d.innerHTML='<button class="btn btn-primary" id="btnGoSkipped">Attempt skipped questions ('+list.length+')</button>';
        card.appendChild(d);
        document.getElementById('btnGoSkipped').addEventListener('click',function(){ ts.idx=list[0]; ts.recorded=false; renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }); }
    }
  }
};


/* ================= approx answers (physics: within 1%) ================= */
var _amTools = answerMatches;
answerMatches = function(input,answer,accept,expr){
  if(expr==='approx'){
    var n1=parseNum(input); if(n1===null) return false;
    return [answer].concat(accept||[]).some(function(a){ var n2=parseNum(a); if(n2===null) return false; return Math.abs(n1-n2) <= Math.max(0.011*Math.abs(n2), 1e-9); });
  }
  return _amTools(input,answer,accept,expr);
};

/* ================= palette: every question already reached can be opened ================= */
statusOf = function(tabId,i){
  var ts=state.tabs[tabId];
  if(i>ts.maxReached) return 'locked';
  if(i===ts.idx) return 'current';
  var s=ts.items[i].status;
  if(s==='unanswered') return 'skipped';
  return s;
};

/* ================= on-screen keyboard ================= */
var KB={on:true, page:'num', target:null};
try{ var kbp=localStorage.getItem('sopaan-kb-pref'); if(kbp==='off') KB.on=false; }catch(e){}
function kbSave(){ try{ localStorage.setItem('sopaan-kb-pref', KB.on?'on':'off'); }catch(e){} }
var KEYS_NUM=[['7','8','9','(',')'],['4','5','6','−','/'],['1','2','3','.',','],['0',':','%','°','⌫'],['abc','←','→','Clear','Done']];
var KEYS_FRAC=[['7','8','9','/'],['4','5','6','−'],['1','2','3','space'],['0',',','⌫','Clear'],['abc','←','→','Done']];
var KEYS_ALG=[['7','8','9','x','y','n'],['4','5','6','+','−','a'],['1','2','3','×','÷','b'],['0','.','(',')','^','²'],['/','π','|','t','⌫','Clear'],['abc','←','→','Done']];
function kbLayoutFor(inp){ try{ var ts=state.tabs[activeTab], sl=SLIDES[activeTab][ts.idx], stp=sl.flat[parseInt(inp.dataset.step,10)]; var m=stp.expr, key=String(stp.a[inp.dataset.bkey]||'');
  if(m==='words'||m==='glist'||m==='angle') return 'abc'; if(m===true||m==='pow'||m==='primes') return 'alg';
  if(['fv','fe','fl','fm','fi','flist'].indexOf(m)>=0) return 'frac'; if(m==='dec'||m==='approx'||m==='dlist'||m==='set'||m==='coord'||m==='list'||m==='time') return 'num';
  if(/^[\-−]?\d+ \d+\/\d+$/.test(key)||/^[\-−]?\d+\/\d+$/.test(key)) return 'frac'; if(/[a-df-z]/i.test(key.replace(/pi/gi,''))) return /\d/.test(key)?'alg':'abc'; return 'num'; }catch(e){ return 'num'; } }
var KEYS_CALC=[['7','8','9','x','(',')'],['4','5','6','+','−','^'],['1','2','3','×','/','²'],['0','.','e','eˣ','√','ln'],['sin','cos','tan','t','⌫','Clear'],['sec','csc','cot','π','θ','∛'],['abc','←','→','Done']];
var KEYS_ABC=[['q','w','e','r','t','y','u','i','o','p'],['a','s','d','f','g','h','j','k','l','-'],['z','x','c','v','b','n','m',',',':','/'],['123','space','←','→','⌫','Done']];
function kbBuild(){
  var el=document.getElementById('vkb'); if(!el){ el=document.createElement('div'); el.id='vkb'; el.className='vkb'; document.body.appendChild(el);
    el.addEventListener('pointerdown',function(e){ var b=e.target.closest('button[data-k]'); e.preventDefault(); if(b) kbPress(b.dataset.k); });
    el.addEventListener('mousedown',function(e){ e.preventDefault(); }); }
  var rows={num:KEYS_NUM,frac:KEYS_FRAC,alg:KEYS_ALG,abc:KEYS_ABC,calc:KEYS_CALC}[KB.page]||KEYS_NUM;
  el.innerHTML='<div class="vkb-top"><span>⌨️ Keyboard</span><button data-k="device" class="vkb-link">Use device keyboard</button></div>'+
    rows.map(function(r){ return '<div class="vkb-row">'+r.map(function(k){
      var cls='vkb-k'+(/^(abc|123|Done|Clear|⌫|←|→|space)$/.test(k)?' fn':'')+(k==='Done'?' done':'');
      return '<button type="button" class="'+cls+'" data-k="'+k+'">'+(k==='space'?'space':k)+'</button>'; }).join('')+'</div>'; }).join('');
  return el;
}
function kbShow(inp){ KB.target=inp; KB.home=kbLayoutFor(inp); KB.page=KB.home; if(!KB.on) return; var cp=document.getElementById('calcPanel'); if(cp&&cp.classList.contains('show')) return; var el=kbBuild(); var nb=document.querySelector('.navbar'); el.style.bottom=(nb?nb.getBoundingClientRect().height:0)+'px'; el.classList.add('show'); document.body.classList.add('kb-open'); setTimeout(function(){ var r=inp.getBoundingClientRect(), top=el.getBoundingClientRect().top; if(r.bottom>top-12) window.scrollBy({top:r.bottom-top+60,behavior:'smooth'}); else if(r.top<60) window.scrollBy({top:r.top-80,behavior:'smooth'}); },30); }
function kbHide(){ var el=document.getElementById('vkb'); if(el) el.classList.remove('show'); document.body.classList.remove('kb-open'); }
function kbInsert(s){
  var t=KB.target; if(!t||t.disabled) return;
  var a=t.selectionStart==null?t.value.length:t.selectionStart, b=t.selectionEnd==null?a:t.selectionEnd;
  t.value=t.value.slice(0,a)+s+t.value.slice(b); var p=a+s.length; try{ t.setSelectionRange(p,p); }catch(e){}
  t.dispatchEvent(new Event('input',{bubbles:true}));
}
function kbPress(k){
  var t=KB.target; if(k==='device'){ KB.on=false; kbSave(); kbHide(); document.querySelectorAll('.blank-input').forEach(function(i){ i.removeAttribute('inputmode'); }); if(t){ t.blur(); setTimeout(function(){ t.focus(); },50); } showToast('Device keyboard on. Tap ⌨️ on any blank to bring the on-screen keyboard back.'); return; }
  if(k==='Done'){ kbHide(); if(t) t.blur(); return; }
  if(k==='abc'||k==='123'){ KB.page=(k==='abc')?'abc':(KB.home&&KB.home!=='abc'?KB.home:'num'); kbBuild(); return; }
  if(!t) return;
  if(k==='⌫'){ var a=t.selectionStart, b=t.selectionEnd; if(a===b&&a>0){ t.value=t.value.slice(0,a-1)+t.value.slice(b); try{t.setSelectionRange(a-1,a-1);}catch(e){} } else { t.value=t.value.slice(0,a)+t.value.slice(b); try{t.setSelectionRange(a,a);}catch(e){} } t.dispatchEvent(new Event('input',{bubbles:true})); return; }
  if(k==='Clear'){ t.value=''; t.dispatchEvent(new Event('input',{bubbles:true})); return; }
  if(k==='←'||k==='→'){ var p=(t.selectionStart||0)+(k==='←'?-1:1); p=Math.max(0,Math.min(t.value.length,p)); try{t.setSelectionRange(p,p);}catch(e){} return; }
  var map={'−':'-','space':' '}; kbInsert(map[k]!==undefined?map[k]:k);
}
function kbWire(){
  document.querySelectorAll('.blank-input').forEach(function(inp){
    if(inp.dataset.kb) return; inp.dataset.kb='1';
    if(KB.on) inp.setAttribute('inputmode','none');
    inp.addEventListener('focus',function(){ kbShow(inp); });
    var btn=document.createElement('button'); btn.type='button'; btn.className='kb-toggle'; btn.title='On-screen keyboard'; btn.textContent='⌨️'; btn.tabIndex=-1;
    btn.addEventListener('mousedown',function(e){ e.preventDefault(); });
    btn.addEventListener('click',function(){ KB.on=true; kbSave(); document.querySelectorAll('.blank-input').forEach(function(i){ i.setAttribute('inputmode','none'); }); inp.focus(); kbShow(inp); });
    if(!inp.disabled) inp.insertAdjacentElement('afterend',btn);
  });
}
document.addEventListener('focusout',function(e){ setTimeout(function(){ var a=document.activeElement; if(!a||!a.classList||!a.classList.contains('blank-input')){ if(!document.querySelector('#vkb:hover')) kbHide(); } },120); });

/* ================= calculator ================= */
var CALC={expr:'', ans:0};
function calcEval(src){
  var s=String(src).replace(/×/g,'*').replace(/÷/g,'/').replace(/−/g,'-').replace(/π/g,'(PI)').replace(/Ans/g,'('+CALC.ans+')').replace(/\^/g,'**').replace(/√\(/g,'sqrt(').replace(/²/g,'**2').replace(/E/g,'*10**');
  s=s.replace(/(^|[(*\/+\-,])-/g,'$1(-1)*');
  if(/[^0-9+\-*/().,a-z A-Z]/.test(s)) throw 0;
  var ok=s.replace(/sin|cos|tan|asin|acos|atan|sqrt|log|ln|PI|abs/g,''); if(/[a-zA-Z]/.test(ok)) throw 0;
  var f=new Function('sin','cos','tan','asin','acos','atan','sqrt','log','ln','PI','abs','return ('+s+');');
  var d=Math.PI/180;
  var v=f(function(x){return Math.sin(x*d);},function(x){return Math.cos(x*d);},function(x){return Math.tan(x*d);},
    function(x){return Math.asin(x)/d;},function(x){return Math.acos(x)/d;},function(x){return Math.atan(x)/d;},Math.sqrt,Math.log10,Math.log,Math.PI,Math.abs);
  if(typeof v!=='number'||!isFinite(v)) throw 0; return v;
}
function fmtNum(v){ if(Math.abs(v)>=1e10||(Math.abs(v)<1e-6&&v!==0)) return v.toExponential(6).replace(/\.?0+e/,'e'); return String(parseFloat(v.toPrecision(10))); }
var CKEYS=[['sin(','cos(','tan(','√(','^','²'],['asin(','acos(','atan(','(',')','π'],['7','8','9','÷','⌫','AC'],['4','5','6','×','E','Ans'],['1','2','3','−','(−)','Insert'],['0','.','=','+']];
function openCalc(){
  var p=document.getElementById('calcPanel');
  if(!p){ p=document.createElement('div'); p.id='calcPanel'; p.className='tool-panel calc';
    p.innerHTML='<div class="tp-head"><b>🧮 Calculator</b><span class="tp-note">degrees · tap a blank, then Insert</span><button class="tp-x" data-c="close">✕</button></div>'+
      '<div class="calc-disp"><div class="calc-expr" id="calcExpr"></div><div class="calc-res" id="calcRes">0</div></div>'+
      '<div class="calc-keys">'+CKEYS.map(function(r){ return r.map(function(k){ return '<button type="button" data-c="'+k+'" class="'+(k==='='?'eq':(/^(AC|⌫|Insert)$/.test(k)?'fn':''))+'">'+({'sin(':'sin','cos(':'cos','tan(':'tan','asin(':'sin⁻¹','acos(':'cos⁻¹','atan(':'tan⁻¹','√(':'√'}[k]||k)+'</button>'; }).join(''); }).join('')+'</div>';
    document.body.appendChild(p);
    p.addEventListener('mousedown',function(e){ if(e.target.closest('button')) e.preventDefault(); });
    p.addEventListener('click',function(e){ var b=e.target.closest('button[data-c]'); if(!b) return; calcKey(b.dataset.c); });
  }
  kbHide(); var nb=document.querySelector('.navbar'); p.style.bottom=((nb?nb.getBoundingClientRect().height:0)+8)+'px'; p.classList.add('show'); document.body.classList.add('calc-open'); calcShow();
}
function calcShow(res){ document.getElementById('calcExpr').textContent=CALC.expr||' '; if(res!==undefined) document.getElementById('calcRes').textContent=res; }
function calcKey(k){
  if(k==='close'){ document.getElementById('calcPanel').classList.remove('show'); document.body.classList.remove('calc-open'); return; }
  if(k==='AC'){ CALC.expr=''; calcShow('0'); return; }
  if(k==='⌫'){ CALC.expr=CALC.expr.replace(/(asin\(|acos\(|atan\(|sin\(|cos\(|tan\(|√\(|Ans|.)$/,''); calcShow(); return; }
  if(k==='='){ try{ var v=calcEval(CALC.expr); CALC.ans=v; calcShow(fmtNum(v)); }catch(e){ calcShow('Error'); } return; }
  if(k==='(−)'){ CALC.expr+='−'; calcShow(); return; }
  if(k==='Insert'){ var r=document.getElementById('calcRes').textContent; if(KB.target && !KB.target.disabled && r!=='Error'){ KB.target.value=r; KB.target.dispatchEvent(new Event('input',{bubbles:true})); showToast('Inserted '+r+' into the blank.'); } else showToast('Tap a blank first, then press Insert.'); return; }
  CALC.expr+=k; calcShow();
}

/* ================= Desmos ================= */
var DESMOS_KEY='dcb31709b452b1cf9dc26972add0fda6', desmosCalc=null, desmosLoading=false;
function openDesmos(exprs){
  var p=document.getElementById('desmosPanel');
  if(!p){ p=document.createElement('div'); p.id='desmosPanel'; p.className='tool-panel desmos';
    p.innerHTML='<div class="tp-head"><b>📈 Desmos graphing calculator</b><button class="tp-x" id="desmosReset">Reset graph</button><button class="tp-x" id="desmosClose">✕</button></div><div id="desmosBox"><div class="desmos-msg">Loading Desmos…</div></div>';
    document.body.appendChild(p);
    document.getElementById('desmosClose').addEventListener('click',function(){ p.classList.remove('show'); });
    document.getElementById('desmosReset').addEventListener('click',function(){ if(desmosCalc) desmosSet(p._exprs||[]); });
  }
  p._exprs=exprs||[]; p.classList.add('show');
  if(window.Desmos){ desmosInit(); desmosSet(p._exprs); return; }
  if(desmosLoading) return; desmosLoading=true;
  var sc=document.createElement('script'); sc.src='https://www.desmos.com/api/v1.9/calculator.js?apiKey='+DESMOS_KEY;
  sc.onload=function(){ desmosInit(); desmosSet(p._exprs); };
  sc.onerror=function(){ desmosLoading=false; document.getElementById('desmosBox').innerHTML='<div class="desmos-msg">Desmos needs an internet connection. <a href="https://www.desmos.com/calculator" target="_blank" rel="noopener">Open Desmos in a new tab</a>.</div>'; };
  document.head.appendChild(sc);
}
function desmosInit(){ if(desmosCalc) return; var box=document.getElementById('desmosBox'); box.innerHTML=''; desmosCalc=Desmos.GraphingCalculator(box,{expressionsCollapsed:false,settingsMenu:false,border:false,degreeMode:true}); }
function desmosSet(exprs){ if(!desmosCalc) return; desmosCalc.setBlank(); (exprs||[]).forEach(function(e,i){ if(typeof e==='string') desmosCalc.setExpression({id:'e'+i,latex:e}); else desmosCalc.setExpression(Object.assign({id:'e'+i},e)); }); }

/* ================= toolbar on each question ================= */
var _rsTools = renderSlide;
renderSlide = function(){
  _rsTools();
  kbHide();
  if(activeTab==='theory'||activeTab==='report') return;
  var ts=state.tabs[activeTab]; if(!ts) return;
  var slide=SLIDES[activeTab][ts.idx], card=document.querySelector('#wrap .qcard');
  if(card && slide && slide.tools && slide.tools.length && !card.querySelector('.tool-bar')){
    var bar=document.createElement('div'); bar.className='tool-bar';
    bar.innerHTML=(slide.tools.indexOf('calc')>=0?'<button type="button" class="tool-btn" data-t="calc">🧮 Calculator</button>':'')+
                  (slide.tools.indexOf('desmos')>=0?'<button type="button" class="tool-btn" data-t="desmos">📈 Desmos graph</button>':'');
    card.insertBefore(bar, card.firstChild);
    bar.addEventListener('click',function(e){ var b=e.target.closest('[data-t]'); if(!b) return; if(b.dataset.t==='calc') openCalc(); else openDesmos(slide.desmos||[]); });
  }
  kbWire();
};



/* ================= signed fractions in text: {−3/4}, {3/−4}, {−2 1/3}, {p/q} ================= */
fr = function(s){ return String(s).replace(/&lt;(\/?)(b|sup|sub|i)>/g,'<$1$2>')
  .replace(/\{([−-]?\d+) (\d+)\/(\d+)\}/g,'<span class="mx">$1<span class="fq"><span>$2</span><span>$3</span></span></span>')
  .replace(/\{([−-]?[A-Za-z0-9]+)\/([−-]?[A-Za-z0-9]+)\}/g,'<span class="fq"><span>$1</span><span>$2</span></span>'); };
/* ================= BMA badge → main page of this sheet (theory hub) ================= */
(function(){
  var c=document.querySelector('.brand .crest'); if(!c) return;
  var a=document.createElement('button'); a.type='button'; a.className='crest crest-home'; a.title='Back to the main page (theory notes)'; a.setAttribute('aria-label','Main page');
  a.innerHTML='<img src="data:image/png;base64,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" alt="Brain and Mind"><span class="crest-h">⌂</span>'; c.parentNode.replaceChild(a,c);
  a.addEventListener('click',function(){
    if(!student||!MODE){ window.scrollTo({top:0,behavior:'smooth'}); return; }
    if(typeof kbHide==='function') kbHide(); if(typeof SP!=='undefined'&&SP.on) spToggle(false);
    var cp=document.getElementById('calcPanel'); if(cp) cp.classList.remove('show'); document.body.classList.remove('calc-open');
    activeTab = (typeof THEORY!=='undefined') ? 'theory' : TAB_DEFS[0].id;
    buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'});
  });
})();

/* ================= session clock: starts at sign-in and keeps running ================= */
var CLK={t0:null};
(function(){
  var row=document.querySelector('.brand .brand-row'); if(!row) return;
  var d=document.createElement('div'); d.className='bmasw off'; d.id='swBox'; d.title='Time since you signed in';
  d.innerHTML='<span class="bmasw-ic">⏱</span><span class="bmasw-t" id="swT">00:00</span>';
  row.appendChild(d); setInterval(swTick,1000);
})();
function swFmt(s){ s=Math.floor(s||0); var h=Math.floor(s/3600), m=Math.floor(s%3600/60), x=s%60; return (h?h+':'+String(m).padStart(2,'0'):String(m).padStart(2,'0'))+':'+String(x).padStart(2,'0'); }
function swTick(){
  var box=document.getElementById('swBox'); if(!box) return;
  if(student && !CLK.t0) CLK.t0=Date.now();
  if(!student) CLK.t0=null;
  box.classList.toggle('off',!CLK.t0);
  document.getElementById('swT').textContent = CLK.t0 ? swFmt((Date.now()-CLK.t0)/1000) : '00:00';
}
function swTab(){ try{ if(!state||!state.tabs||activeTab==='theory'||activeTab==='report') return null; return state.tabs[activeTab]||null; }catch(e){ return null; } }
var _rsSW = renderSlide;
renderSlide = function(){ _rsSW(); swTick(); };
var _rfSW = renderFinished;
renderFinished = function(){ _rfSW(); var done=document.querySelector('#wrap .done-card'); if(CLK.t0 && done && !done.querySelector('.bmasw-done')){ var p=document.createElement('p'); p.className='bmasw-done'; p.textContent='⏱ Time since sign-in: '+swFmt((Date.now()-CLK.t0)/1000); var h2=done.querySelector('h2'); if(h2) h2.insertAdjacentElement('afterend',p); else done.appendChild(p); } };

/* ================= scratchpad (Khan-style, 4 pens) ================= */
var SP={on:false, draw:true, color:'ink', size:3, erase:false, store:{}, key:null, cv:null, ctx:null, down:false, last:null};
var SP_COL={ink:null, blue:'#2563EB', red:'#DC2626', green:'#16A34A'};
function spInk(){ return getComputedStyle(document.documentElement).getPropertyValue('--ink').trim()||'#211E1A'; }
function spKey(){ var ts=swTab(); return ts ? (MODE+'|'+activeTab+'|'+ts.idx) : null; }
function spBuild(){
  if(SP.cv) return;
  var cv=document.createElement('canvas'); cv.id='spCanvas'; cv.className='sp-canvas'; document.body.appendChild(cv);
  var bar=document.createElement('div'); bar.id='spBar'; bar.className='sp-bar';
  bar.innerHTML='<span class="sp-lbl">✏️ Scratchpad</span>'+
    ['ink','blue','red','green'].map(function(c){ return '<button type="button" class="sp-pen" data-c="'+c+'" title="'+(c==='ink'?'black':c)+' pen"><i style="background:'+(c==='ink'?'var(--ink)':SP_COL[c])+'"></i></button>'; }).join('')+
    '<button type="button" class="sp-tool" data-t="erase" title="Eraser">🧽</button><button type="button" class="sp-tool" data-t="size" title="Pen size">●</button><button type="button" class="sp-tool" data-t="scroll" title="Pause drawing to scroll or answer">✋</button>'+
    '<button type="button" class="sp-tool" data-t="clear" title="Clear page">🗑</button><button type="button" class="sp-tool" data-t="close" title="Close scratchpad">✕</button>';
  document.body.appendChild(bar);
  bar.addEventListener('click',function(e){ var b=e.target.closest('button'); if(!b) return;
    if(b.dataset.c){ SP.color=b.dataset.c; SP.erase=false; SP.draw=true; }
    else if(b.dataset.t==='erase'){ SP.erase=true; SP.draw=true; }
    else if(b.dataset.t==='size'){ SP.size = SP.size===3?6:(SP.size===6?1.5:3); b.textContent = SP.size===6?'⬤':(SP.size===1.5?'·':'●'); }
    else if(b.dataset.t==='scroll'){ SP.draw=!SP.draw; }
    else if(b.dataset.t==='clear'){ spClear(); }
    else if(b.dataset.t==='close'){ spToggle(false); return; }
    spUI(); });
  SP.cv=cv; SP.ctx=cv.getContext('2d');
  cv.addEventListener('pointerdown',function(e){ if(!SP.draw) return; e.preventDefault(); cv.setPointerCapture(e.pointerId); SP.down=true; SP.last=spPt(e); spDot(SP.last); });
  cv.addEventListener('pointermove',function(e){ if(!SP.down) return; e.preventDefault(); var p=spPt(e); spLine(SP.last,p); SP.last=p; });
  var up=function(){ if(SP.down){ SP.down=false; spSave(); } };
  cv.addEventListener('pointerup',up); cv.addEventListener('pointercancel',up); cv.addEventListener('pointerleave',up);
  window.addEventListener('resize',function(){ if(SP.on) spFit(true); });
}
function spPt(e){ var r=SP.cv.getBoundingClientRect(); return {x:e.clientX-r.left, y:e.clientY-r.top}; }
function spStyle(){ var c=SP.ctx; c.lineCap='round'; c.lineJoin='round'; c.globalCompositeOperation=SP.erase?'destination-out':'source-over'; c.strokeStyle=c.fillStyle=(SP.color==='ink'?spInk():SP_COL[SP.color]); c.lineWidth=SP.erase?22:SP.size; }
function spDot(p){ spStyle(); var c=SP.ctx; c.beginPath(); c.arc(p.x,p.y,(SP.erase?11:SP.size/2),0,Math.PI*2); c.fill(); }
function spLine(a,b){ spStyle(); var c=SP.ctx; c.beginPath(); c.moveTo(a.x,a.y); c.lineTo(b.x,b.y); c.stroke(); }
function spSave(){ if(SP.key&&SP.cv){ try{ SP.store[SP.key]=SP.cv.toDataURL(); }catch(e){} } }
function spClear(){ if(!SP.ctx) return; SP.ctx.save(); SP.ctx.setTransform(1,0,0,1,0,0); SP.ctx.clearRect(0,0,SP.cv.width,SP.cv.height); SP.ctx.restore(); if(SP.key) delete SP.store[SP.key]; }
function spFit(keep){
  var wrap=document.getElementById('wrap'); if(!wrap||!SP.cv) return;
  var r=wrap.getBoundingClientRect(), top=r.top+window.scrollY, h=Math.max(wrap.scrollHeight, window.innerHeight-r.top)+40, w=document.documentElement.clientWidth;
  var old=keep&&SP.key?SP.store[SP.key]:null, dpr=window.devicePixelRatio||1;
  SP.cv.style.top=top+'px'; SP.cv.style.left='0px'; SP.cv.style.width=w+'px'; SP.cv.style.height=h+'px';
  SP.cv.width=Math.round(w*dpr); SP.cv.height=Math.round(h*dpr); SP.ctx.setTransform(dpr,0,0,dpr,0,0);
  if(old){ var im=new Image(); im.onload=function(){ SP.ctx.save(); SP.ctx.setTransform(1,0,0,1,0,0); SP.ctx.drawImage(im,0,0); SP.ctx.restore(); }; im.src=old; }
}
function spLoad(){ spSave(); SP.key=spKey(); spFit(false); var d=SP.key&&SP.store[SP.key]; if(d){ var im=new Image(); im.onload=function(){ SP.ctx.save(); SP.ctx.setTransform(1,0,0,1,0,0); SP.ctx.drawImage(im,0,0); SP.ctx.restore(); }; im.src=d; } }
function spUI(){
  var bar=document.getElementById('spBar'); if(!bar) return;
  bar.querySelectorAll('.sp-pen').forEach(function(b){ b.classList.toggle('on', !SP.erase && SP.draw && b.dataset.c===SP.color); });
  bar.querySelector('[data-t=erase]').classList.toggle('on', SP.erase && SP.draw);
  bar.querySelector('[data-t=scroll]').classList.toggle('on', !SP.draw);
  SP.cv.classList.toggle('passive', !SP.draw);
  var fb=document.getElementById('spFab'); if(fb) fb.classList.toggle('on',SP.on);
}
function spToggle(on){
  spBuild(); SP.on=(on===undefined)?!SP.on:on;
  document.body.classList.toggle('sp-open',SP.on); SP.cv.style.display=SP.on?'block':'none'; document.getElementById('spBar').style.display=SP.on?'flex':'none';
  if(SP.on){ SP.draw=true; SP.erase=false; spLoad(); if(typeof kbHide==='function') kbHide(); } else { spSave(); }
  spUI();
}
(function(){ var f=document.createElement('button'); f.type='button'; f.id='spFab'; f.className='sp-fab'; f.innerHTML='✏️ <span>Scratchpad</span>'; f.title='Open a scratchpad to write your working'; f.addEventListener('click',function(){ spToggle(); }); document.body.appendChild(f); })();
var _rsSP = renderSlide;
renderSlide = function(){ _rsSP(); var fab=document.getElementById('spFab'); var q=!!swTab(); if(fab) fab.style.display=q?'':'none'; if(!q && SP.on) spToggle(false); if(SP.on) setTimeout(spLoad,30); };


/* ================= v4: attempt classification ================= */
function v4Class(item){
  if(!item) return 'un';
  if(item.status==='skipped') return 'sk';
  if(item.status==='unanswered') return 'un';
  if(item.stepStates){ // step question
    if(item.status!=='correct' && item.status!=='revealed') return 'un';
    if(item.status==='revealed' || item.stepStates.some(function(s){return s.status==='revealed';})) return 'w';
    return item.stepStates.some(function(s){return (s.attempts||0)>0;}) ? 'c2' : 'c1';
  }
  if(item.status==='revealed') return 'w';
  if(item.status==='correct') return (item.attempts||0)>0 ? 'c2' : 'c1';
  if(item.status==='wrong'||item.status==='incorrect') return 'w';
  return 'un';
}
function v4Counts(items){ var c={n:items.length,c1:0,c2:0,w:0,sk:0,un:0}; items.forEach(function(it){ c[v4Class(it)]++; }); return c; }

/* ================= v4: My record with attempt columns ================= */
renderRecord = function(){
  showChrome(false);
  var tabLabel=function(id){ var t=TAB_DEFS.find(function(x){return x.id===id;}); return t?t.label:id; };
  var title=(document.querySelector('.chapter-title')||{}).textContent||'';
  var h='<div class="rec-card"><h2>'+esc(student.name)+'’s record</h2><p class="rec-empty" style="margin:0 0 12px;">Roll '+esc(student.roll)+(title?' · '+esc(title):'')+'</p>';
  var st=appState.learning;
  h+='<h3>📘 Learning Sheet — attempts</h3><p class="v4leg"><b>1st ✓</b> correct on the first attempt · <b>2nd ✓</b> correct on the second attempt · <b>Wrong</b> still wrong after two attempts (answer revealed) · <b>Skip</b> skipped<span class="v4left"> · <b>Left</b> not done yet</span></p>';
  if(!st){ h+='<p class="rec-empty">Not started yet.</p>'; }
  else {
    var T={n:0,c1:0,c2:0,w:0,sk:0,un:0};
    h+='<div class="rec-table-wrap"><table class="rec-table v4rec"><thead><tr><th>Sheet</th><th>Qs</th><th>1st ✓</th><th>2nd ✓</th><th>Wrong</th><th>Skip</th><th class="v4left">Left</th></tr></thead><tbody>';
    TAB_DEFS.forEach(function(td){ var tt=st.tabs[td.id]; if(!tt||!tt.items||!tt.items.length) return; var c=v4Counts(tt.items);
      ['n','c1','c2','w','sk','un'].forEach(function(k){ T[k]+=c[k]; });
      h+='<tr><td>'+td.label+'</td><td>'+c.n+'</td><td class="v4g">'+c.c1+'</td><td class="v4o">'+c.c2+'</td><td class="v4r">'+c.w+'</td><td>'+c.sk+'</td><td class="v4left">'+c.un+'</td></tr>'; });
    h+='<tr class="v4tot"><td>Total</td><td>'+T.n+'</td><td class="v4g">'+T.c1+'</td><td class="v4o">'+T.c2+'</td><td class="v4r">'+T.w+'</td><td>'+T.sk+'</td><td class="v4left">'+T.un+'</td></tr>';
    h+='</tbody></table></div>';
    var doneN=T.c1+T.c2+T.w; if(doneN){ h+='<p class="v4sum">Of '+doneN+' questions answered: <b>'+Math.round(T.c1/doneN*100)+'%</b> right first time, <b>'+Math.round(T.c2/doneN*100)+'%</b> right on the second try, <b>'+Math.round(T.w/doneN*100)+'%</b> still wrong after two tries.</p>'; }
  }
  var q=appState.quiz;
  h+='<h3>📝 Quiz Mode</h3>';
  if(!q){ h+='<p class="rec-empty">Not started yet.</p>'; }
  else {
    h+='<div class="rec-table-wrap"><table class="rec-table v4rec"><thead><tr><th>Sheet</th><th>Qs</th><th>Status</th><th>Correct</th><th>Wrong</th></tr></thead><tbody>';
    TAB_DEFS.forEach(function(td){ var tt=q.tabs[td.id]; if(!tt||!tt.items||!tt.items.length) return; var n=tt.items.length, cor=0, att=0;
      tt.items.forEach(function(it){ if(it.status!=='unanswered'||it.choice!==undefined) att++; });
      var rec=records.filter(function(r){ return r.mode==='quiz'&&r.tab===td.id; })[0];
      if(rec){ cor=rec.correct; att=Math.max(att,rec.total); }
      h+='<tr><td>'+td.label+'</td><td>'+n+'</td><td>'+(rec?'Finished':att+' / '+n)+'</td><td class="v4g">'+(rec?cor:'—')+'</td><td class="v4r">'+(rec?(rec.total-cor):'—')+'</td></tr>'; });
    h+='</tbody></table></div>';
  }
  h+='</div><div class="rec-card"><h3>Finished sheets (latest first)</h3>';
  if(!records.length){ h+='<p class="rec-empty">No sheets finished yet. Each time you finish a sheet, your score is recorded here.</p>'; }
  else {
    h+='<div class="rec-table-wrap"><table class="rec-table v4rec"><thead><tr><th>When</th><th>Mode</th><th>Sheet</th><th>Score</th><th>1st ✓</th><th>2nd ✓</th><th>Wrong</th></tr></thead><tbody>';
    records.forEach(function(r){ h+='<tr><td>'+fmtDate(r.at)+'</td><td>'+(r.mode==='quiz'?'Quiz':'Learning')+'</td><td>'+tabLabel(r.tab)+'</td><td>'+r.correct+' / '+r.total+'</td><td>'+(r.c1!=null?r.c1:'—')+'</td><td>'+(r.c2!=null?r.c2:'—')+'</td><td>'+(r.w!=null?r.w:(r.mode==='quiz'?r.total-r.correct:'—'))+'</td></tr>'; });
    h+='</tbody></table></div>';
  }
  h+='</div><button class="btn btn-primary" id="btnBack">'+(MODE?'Back to practice':'Choose a mode')+'</button>';
  document.getElementById('wrap').innerHTML=h;
  document.getElementById('btnBack').addEventListener('click', function(){ if(MODE){ showChrome(true); buildTabbar(); renderSlide(); } else renderModePicker(); });
  window.scrollTo({top:0});
};
var _v4add = addRecord;
addRecord = function(mode, tabId, correct, revealed, skipped, total){
  _v4add(mode, tabId, correct, revealed, skipped, total);
  try{ if(mode==='learning'&&records[0]){ var c=v4Counts(state.tabs[tabId].items); records[0].c1=c.c1; records[0].c2=c.c2; records[0].w=c.w; saveState(); } }catch(e){}
};

/* ================= v4: celebration ================= */
function v4Cracker(){
  var ctx=ensureAudio(); if(!ctx) return; try{ if(ctx.state==='suspended') ctx.resume(); }catch(e){}
  var now=ctx.currentTime;
  function pop(t, vol, dur, hp){
    var len=Math.floor(ctx.sampleRate*dur), buf=ctx.createBuffer(1,len,ctx.sampleRate), d=buf.getChannelData(0);
    for(var i=0;i<len;i++){ d[i]=(Math.random()*2-1)*Math.pow(1-i/len,3); }
    var src=ctx.createBufferSource(); src.buffer=buf;
    var f=ctx.createBiquadFilter(); f.type='highpass'; f.frequency.value=hp;
    var g=ctx.createGain(); g.gain.setValueAtTime(vol,t); g.gain.exponentialRampToValueAtTime(0.001,t+dur);
    src.connect(f); f.connect(g); g.connect(ctx.destination); src.start(t); src.stop(t+dur+0.02);
  }
  pop(now,0.9,0.35,300);                                   // big bang
  for(var k=0;k<14;k++){ pop(now+0.35+Math.random()*1.3, 0.25+Math.random()*0.35, 0.05+Math.random()*0.08, 1500+Math.random()*2500); } // crackles
  [523.25,659.25,783.99,1046.5].forEach(function(fq,i){ var o=ctx.createOscillator(), g=ctx.createGain(); o.type='triangle'; o.frequency.value=fq;
    var t=now+0.15+i*0.12; g.gain.setValueAtTime(0.0001,t); g.gain.exponentialRampToValueAtTime(0.18,t+0.03); g.gain.exponentialRampToValueAtTime(0.001,t+0.5);
    o.connect(g); g.connect(ctx.destination); o.start(t); o.stop(t+0.55); });
}
function v4Confetti(){
  var cv=document.createElement('canvas'); cv.className='v4conf'; document.body.appendChild(cv);
  var W=cv.width=window.innerWidth*(window.devicePixelRatio||1), H=cv.height=window.innerHeight*(window.devicePixelRatio||1), s=(window.devicePixelRatio||1);
  var ctx=cv.getContext('2d'), cols=['#e8b13a','#d9534f','#2e86de','#27ae60','#9b59b6','#f39c12','#1abc9c','#ff6b9a'], P=[];
  function burst(x,y,n){ for(var i=0;i<n;i++){ var a=Math.random()*Math.PI*2, v=(4+Math.random()*9)*s;
    P.push({x:x,y:y,vx:Math.cos(a)*v,vy:Math.sin(a)*v-6*s,w:(6+Math.random()*7)*s,h:(4+Math.random()*5)*s,r:Math.random()*6,vr:(Math.random()-.5)*.4,c:cols[i%cols.length],life:0,flyer:Math.random()<.25}); } }
  burst(W*0.2,H*0.35,90); burst(W*0.8,H*0.35,90); setTimeout(function(){ burst(W*0.5,H*0.25,120); },380); setTimeout(function(){ burst(W*0.35,H*0.3,70); burst(W*0.65,H*0.3,70); },800);
  var t0=performance.now();
  (function frame(t){
    ctx.clearRect(0,0,W,H);
    P.forEach(function(p){ p.vy+=0.22*s; p.vx*=0.985; p.vy*=0.985; p.x+=p.vx; p.y+=p.vy; p.r+=p.vr; p.life++;
      ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.r); ctx.fillStyle=p.c;
      if(p.flyer){ ctx.fillRect(-p.w*1.4,-1.5*s,p.w*2.8,3*s); } else { ctx.fillRect(-p.w/2,-p.h/2,p.w,p.h*Math.abs(Math.cos(p.life/6))); }
      ctx.restore(); });
    if(t-t0<4200) requestAnimationFrame(frame); else cv.remove();
  })(t0);
}
function v4NextTab(){
  var i=TAB_DEFS.findIndex(function(t){return t.id===activeTab;});
  for(var j=i+1;j<TAB_DEFS.length;j++){ var id=TAB_DEFS[j].id; if(id!=='theory' && SLIDES[id] && SLIDES[id].length) return TAB_DEFS[j]; }
  return null;
}
function v4Celebrate(){
  var done=document.querySelector('#wrap .done-card'); if(!done || done.dataset.v4 || done.classList.contains('skip-gate')) return; done.dataset.v4='1';
  var ts=state.tabs[activeTab], c=v4Counts(ts.items), n=ts.items.length;
  var first=(student&&student.name)?String(student.name).split(' ')[0]:'';
  var pct=MODE==='quiz'?null:Math.round((c.c1+c.c2)/Math.max(n,1)*100);
  var msg = pct===null ? 'You finished this sheet!' : (pct>=90?'Outstanding work!':pct>=75?'Excellent effort!':pct>=50?'Well done — keep going!':'Great persistence — every try makes you stronger!');
  var banner=document.createElement('div'); banner.className='v4ban';
  banner.innerHTML='<div class="v4trophy">🏆</div><div class="v4h">Congratulations'+(first?', '+esc(first):'')+'!</div><div class="v4m">'+msg+'</div>'+
    (MODE==='quiz'?'':'<div class="v4pills"><span class="v4p g">✅ '+c.c1+' first attempt</span><span class="v4p o">🔁 '+c.c2+' second attempt</span><span class="v4p r">❌ '+c.w+' finally wrong</span>'+(c.sk?'<span class="v4p s">⏭ '+c.sk+' skipped</span>':'')+'</div>');
  done.insertBefore(banner, done.firstChild);
  var nx=v4NextTab(), wrapB=document.createElement('div'); wrapB.className='v4next';
  if(nx){ wrapB.innerHTML='<button class="btn btn-primary v4go" id="v4Next">Next sheet: '+nx.label+' →</button>'; }
  else if(SLIDES.report!==undefined || TAB_DEFS.some(function(t){return t.id==='report';})){ wrapB.innerHTML='<button class="btn btn-primary v4go" id="v4Next">📊 View my report →</button>'; }
  else { wrapB.innerHTML='<button class="btn btn-primary v4go" id="v4Next">⌂ Back to the home page</button>'; }
  banner.appendChild(wrapB);
  document.getElementById('v4Next').addEventListener('click',function(){
    var t=nx?nx.id:(TAB_DEFS.some(function(x){return x.id==='report';})?'report':(TAB_DEFS[0]&&TAB_DEFS[0].id));
    activeTab=t; showChrome(true); buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); });
  setTimeout(function(){ var r=banner.getBoundingClientRect(); window.scrollBy({top:r.top-110,behavior:'smooth'}); },60);
  v4Confetti(); v4Cracker();
}
var _v4rf = renderFinished;
renderFinished = function(){ _v4rf.apply(this,arguments); try{ v4Celebrate(); }catch(e){ console.log('v4',e); } };


/* ================= v5: inequality plotters ================= */
var PLT={};
function pFrac(s){ s=String(s).trim().replace(/−/g,'-'); if(/^[-+]?∞$|^[-+]?inf$/i.test(s)) return s.charAt(0)==='-'?-Infinity:Infinity;
  var m=s.match(/^([-+]?\d*\.?\d+)\s*\/\s*(\d*\.?\d+)$/); if(m) return parseFloat(m[1])/parseFloat(m[2]); var v=parseFloat(s); return isNaN(v)?null:v; }
function fmtN(v){ if(v===Infinity) return '∞'; if(v===-Infinity) return '−∞'; var r=Math.round(v*1000)/1000; var s=String(r); for(var d=2;d<=12;d++){ var n=Math.round(v*d); if(Math.abs(n/d-v)<1e-9 && Math.abs(n)%d!==0){ s=n+'/'+d; break; } } return s.replace('-','−'); }
/* ---- intervals ---- */
function ivParse(s){ s=String(s||'').trim(); if(!s) return null; if(/^(∅|\{\s*\}|none|empty)$/i.test(s)) return [];
  if(/^(ℝ|R|all real( numbers)?)$/i.test(s)) return [{a:-Infinity,ai:false,b:Infinity,bi:false}];
  var parts=s.split(/\s*(?:∪|U|u|or)\s*/), out=[];
  for(var i=0;i<parts.length;i++){ var m=parts[i].match(/^([\[(])\s*([^,]+?)\s*,\s*([^\])]+?)\s*([\])])$/); if(!m) return null;
    var a=pFrac(m[2]), b=pFrac(m[3]); if(a===null||b===null) return null; out.push({a:a,ai:m[1]==='['&&isFinite(a),b:b,bi:m[4]===']'&&isFinite(b)}); }
  return ivNorm(out); }
function ivNorm(L){ L=L.filter(function(t){ return t.a<t.b||(t.a===t.b&&t.ai&&t.bi); }).sort(function(p,q){ return p.a-q.a||((q.ai?1:0)-(p.ai?1:0)); });
  var o=[]; L.forEach(function(t){ var l=o[o.length-1];
    if(l && (t.a<l.b || (Math.abs(t.a-l.b)<1e-9 && (l.bi||t.ai)))){ if(t.b>l.b||(Math.abs(t.b-l.b)<1e-9&&t.bi)){ l.b=t.b; l.bi=t.bi; } }
    else o.push({a:t.a,ai:t.ai,b:t.b,bi:t.bi}); }); return o; }
function ivEq(x,y){ var A=ivParse(x),B=ivParse(y); if(!A||!B||A.length!==B.length) return false;
  for(var i=0;i<A.length;i++){ var p=A[i],q=B[i]; if(Math.abs(p.a-q.a)>1e-6&&!(p.a===q.a)) return false; if(Math.abs(p.b-q.b)>1e-6&&!(p.b===q.b)) return false; if(p.ai!==q.ai||p.bi!==q.bi) return false; } return true; }
function ivFmt(L){ if(!L.length) return '∅'; return L.map(function(t){ return (t.ai?'[':'(')+fmtN(t.a)+', '+fmtN(t.b)+(t.bi?']':')'); }).join(' ∪ '); }
/* ---- half-planes ---- */
function linParse(side){ side=String(side).replace(/\s+/g,'').replace(/−/g,'-').replace(/\*/g,''); if(!side) side='0';
  if(!/^[-+]/.test(side)) side='+'+side; var re=/([-+])(\(?\d*\.?\d*(?:\/\d*\.?\d+)?\)?)([xy]?)/g, m, r={x:0,y:0,c:0}, used=0;
  while((m=re.exec(side))!==null){ if(m[0]==='') { re.lastIndex++; continue; } used+=m[0].length; var co=m[2].replace(/[()]/g,''); var v=co===''?1:pFrac(co); if(v===null) return null; if(m[1]==='-') v=-v; if(m[3]) r[m[3]]+=v; else { if(co==='') return null; r.c+=v; } }
  if(used!==side.length) return null; return r; }
function hpParse(s){ s=String(s).replace(/<=/g,'≤').replace(/>=/g,'≥'); var m=s.match(/^(.*?)(≤|≥|<|>)(.*)$/); if(!m) return null;
  var L=linParse(m[1]), R=linParse(m[3]); if(!L||!R) return null; var a=L.x-R.x, b=L.y-R.y, c=R.c-L.c, op=m[2];
  if(Math.abs(a)<1e-12&&Math.abs(b)<1e-12) return null; var n=Math.sqrt(a*a+b*b), sg=(Math.abs(a)>1e-12? (a>0?1:-1):(b>0?1:-1));
  a=a/n*sg; b=b/n*sg; c=c/n*sg; if(sg<0) op={'≤':'≥','≥':'≤','<':'>','>':'<'}[op]; return {a:a,b:b,c:c,op:op}; }
function hpList(s){ s=String(s||'').trim(); if(!s) return null; var parts=s.split(/\s*(?:;|,|\band\b)\s*/).filter(Boolean), o=[]; for(var i=0;i<parts.length;i++){ var h=hpParse(parts[i]); if(!h) return null; o.push(h);} return o; }
function hpEq(x,y){ var A=hpList(x),B=hpList(y); if(!A||!B||A.length!==B.length) return false; var used=B.map(function(){return false;});
  return A.every(function(p){ for(var j=0;j<B.length;j++){ var q=B[j]; if(!used[j]&&p.op===q.op&&Math.abs(p.a-q.a)<1e-6&&Math.abs(p.b-q.b)<1e-6&&Math.abs(p.c-q.c)<1e-6){ used[j]=true; return true; } } return false; }); }
function gcd(a,b){ a=Math.abs(a);b=Math.abs(b); while(b){ var t=a%b;a=b;b=t;} return a; }
function hpFmtInt(a,b,c,op){ var g=gcd(gcd(a,b),c)||1; a/=g;b/=g;c/=g; if(a<0||(a===0&&b<0)){ a=-a;b=-b;c=-c; op=({'≤':'≥','≥':'≤','<':'>','>':'<'}[op]||op); }
  function term(k,v,first){ if(!k) return ''; var s=(k<0?(first?'−':' − '):(first?'':' + ')); var m=Math.abs(k); return s+(m===1?'':m)+v; }
  var lhs=term(a,'x',true); lhs+=term(b,'y',lhs===''); return lhs+' '+op+' '+String(c).replace('-','−'); }
/* ---- answer checking ---- */
(function(){ var _am=answerMatches; answerMatches=function(input,answer,accept,expr){
  if(expr==='plot1'||expr==='plot2'){ if(input===undefined||input===null||String(input).trim()==='') return false; var f=expr==='plot1'?ivEq:hpEq;
    return [answer].concat(accept||[]).some(function(a){ return f(input,a); }); }
  return _am.apply(this,arguments); }; })();
/* ---- SVG helpers ---- */
function sv(tag,attrs){ return '<'+tag+' '+Object.keys(attrs).map(function(k){return k+'="'+attrs[k]+'"';}).join(' ')+'/>'; }
/* ---- number-line widget ---- */
function nlEncode(st){ var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}), n=P.length, R=[];
  for(var i=0;i<=n;i++){ R.push({a:i===0?-Infinity:P[i-1].v, b:i===n?Infinity:P[i].v, on:!!st.sh[i]}); }
  var L=[]; R.forEach(function(r,i){ if(r.on) L.push({a:r.a,ai:i>0&&P[i-1].closed,b:r.b,bi:i<n&&P[i].closed}); });
  P.forEach(function(p,i){ if(p.closed && !st.sh[i] && !st.sh[i+1]) L.push({a:p.v,ai:true,b:p.v,bi:true}); });
  var out=[]; L.forEach(function(t){ out.push(t); }); return ivFmt(ivNorm(out)); }
function nlDraw(w){ var st=w._st, lo=st.lo, hi=st.hi, W=340, H=78, x0=22, x1=W-22, y=40, X=function(v){ return x0+(v-lo)/(hi-lo)*(x1-x0); };
  var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}), n=P.length, h='';
  var col='var(--accent-text)';
  for(var i=0;i<=n;i++){ if(!st.sh[i]) continue; var a=i===0?x0-14:X(P[i-1].v), b=i===n?x1+14:X(P[i].v);
    h+=sv('line',{x1:a,y1:y,x2:b,y2:y,style:'stroke:'+col+';stroke-width:7;stroke-linecap:round;opacity:.85'});
    if(i===0) h+='<polygon points="'+(x0-18)+','+y+' '+(x0-6)+','+(y-8)+' '+(x0-6)+','+(y+8)+'" style="fill:'+col+'"/>';
    if(i===n) h+='<polygon points="'+(x1+18)+','+y+' '+(x1+6)+','+(y-8)+' '+(x1+6)+','+(y+8)+'" style="fill:'+col+'"/>'; }
  h=sv('line',{x1:x0-16,y1:y,x2:x1+16,y2:y,style:'stroke:var(--ink);stroke-width:1.6'})+h;
  var every=Math.max(1,Math.ceil((hi-lo)/14));
  for(var v=Math.ceil(lo/st.step)*st.step; v<=hi+1e-9; v+=st.step){ var big=Math.abs(v-Math.round(v))<1e-9; var xx=X(v);
    h+=sv('line',{x1:xx,y1:y-(big?8:4),x2:xx,y2:y+(big?8:4),style:'stroke:var(--ink);stroke-width:'+(big?1.4:1)});
    if(big && Math.round(v)%every===0) h+='<text x="'+xx+'" y="'+(y+24)+'" text-anchor="middle" style="font:13px sans-serif;fill:var(--ink)">'+String(Math.round(v)).replace('-','−')+'</text>'; }
  P.forEach(function(p){ h+=sv('circle',{cx:X(p.v),cy:y,r:7,style:'stroke:'+col+';stroke-width:2.5;fill:'+(p.closed?col:'var(--card)')}); });
  if(st.key){ var K=ivParse(st.key)||[]; K.forEach(function(t){ var a=isFinite(t.a)?X(t.a):x0-14, b=isFinite(t.b)?X(t.b):x1+14;
      h+=sv('line',{x1:a,y1:y-17,x2:b,y2:y-17,style:'stroke:var(--success);stroke-width:5;stroke-linecap:round'});
      if(isFinite(t.a)) h+=sv('circle',{cx:a,cy:y-17,r:5,style:'stroke:var(--success);stroke-width:2;fill:'+(t.ai?'var(--success)':'var(--card)')});
      if(isFinite(t.b)) h+=sv('circle',{cx:b,cy:y-17,r:5,style:'stroke:var(--success);stroke-width:2;fill:'+(t.bi?'var(--success)':'var(--card)')}); }); }
  w.querySelector('.plw-svg').innerHTML='<svg viewBox="0 0 '+W+' '+H+'" style="width:100%;max-width:520px;touch-action:manipulation">'+h+'</svg>';
  w._X=X; w._x0=x0; w._x1=x1; w._W=W; }
function nlTap(w,ev){ var st=w._st; if(st.ro) return; var svg=w.querySelector('svg'), r=svg.getBoundingClientRect(), px=(ev.clientX-r.left)*w._W/r.width;
  var v=st.lo+(px-w._x0)/(w._x1-w._x0)*(st.hi-st.lo), sv_=Math.round(v/st.step)*st.step;
  var near=Math.abs(sv_-v)<st.step*0.28 && sv_>=st.lo-1e-9 && sv_<=st.hi+1e-9;
  if(near){ var idx=-1; st.pts.forEach(function(p,i){ if(Math.abs(p.v-sv_)<1e-9) idx=i; });
    if(idx<0){ st.pts.push({v:Math.round(sv_*1e6)/1e6,closed:true}); st.sh={}; } else if(st.pts[idx].closed){ st.pts[idx].closed=false; } else { st.pts.splice(idx,1); st.sh={}; } }
  else { var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}), i=0; while(i<P.length && P[i].v<v) i++; st.sh[i]=!st.sh[i]; }
  plwSave(w); }
/* ---- grid widget ---- */
function clipPoly(poly,a,b,c,ge){ var out=[], f=function(p){ var s=a*p[0]+b*p[1]-c; return ge? s>=-1e-9 : s<=1e-9; };
  for(var i=0;i<poly.length;i++){ var P=poly[i], Q=poly[(i+1)%poly.length], fp=f(P), fq=f(Q);
    if(fp) out.push(P); if(fp!==fq){ var sp=a*P[0]+b*P[1]-c, sq=a*Q[0]+b*Q[1]-c, t=sp/(sp-sq); out.push([P[0]+t*(Q[0]-P[0]),P[1]+t*(Q[1]-P[1])]); } } return out; }
function grLines(st){ return st.lines.map(function(L){ var a=L.p2[1]-L.p1[1], b=L.p1[0]-L.p2[0], c=a*L.p1[0]+b*L.p1[1]; return {a:a,b:b,c:c,L:L}; }); }
function grEncode(st){ var o=[]; var bad=false; grLines(st).forEach(function(q){ if(!q.L.side){ bad=true; return; } var s=q.a*q.L.side[0]+q.b*q.L.side[1]-q.c; if(Math.abs(s)<1e-9){ bad=true; return; }
    var op=s<0?(q.L.solid?'≤':'<'):(q.L.solid?'≥':'>'); o.push(hpFmtInt(q.a,q.b,q.c,op)); }); return (bad||!o.length)?'':o.join('; '); }
function grDraw(w){ var st=w._st, lo=st.lo, hi=st.hi, W=340, pad=18, S=(W-2*pad)/(hi-lo), X=function(x){return pad+(x-lo)*S;}, Y=function(y){return W-pad-(y-lo)*S;}, h='';
  var box=[[lo,lo],[hi,lo],[hi,hi],[lo,hi]], every=Math.max(1,Math.ceil((hi-lo)/12));
  for(var g=lo; g<=hi; g++){ var ax=(g===0); h+=sv('line',{x1:X(g),y1:Y(lo),x2:X(g),y2:Y(hi),style:'stroke:'+(ax?'var(--ink)':'var(--rule)')+';stroke-width:'+(ax?1.6:1)});
    h+=sv('line',{x1:X(lo),y1:Y(g),x2:X(hi),y2:Y(g),style:'stroke:'+(ax?'var(--ink)':'var(--rule)')+';stroke-width:'+(ax?1.6:1)});
    if(g!==0 && g%every===0 && lo<=0 && hi>=0){ h+='<text x="'+X(g)+'" y="'+(Y(0)+13)+'" text-anchor="middle" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(g).replace('-','−')+'</text>';
      h+='<text x="'+(X(0)-4)+'" y="'+(Y(g)+3)+'" text-anchor="end" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(g).replace('-','−')+'</text>'; } }
  if(lo<=0&&hi>=0){ h+='<text x="'+(X(hi)-2)+'" y="'+(Y(0)-5)+'" text-anchor="end" style="font:italic 13px serif;fill:var(--ink)">x</text><text x="'+(X(0)+6)+'" y="'+(Y(hi)+12)+'" style="font:italic 13px serif;fill:var(--ink)">y</text>'; }
  var Ls=grLines(st), inter=box.slice(), anySide=false, cols=['#2e86de','#e67e22','#8e44ad','#16a085','#c0392b'];
  Ls.forEach(function(q,i){ if(!q.L.side) return; anySide=true; var s=q.a*q.L.side[0]+q.b*q.L.side[1]-q.c, ge=s>0; var pl=clipPoly(box,q.a,q.b,q.c,ge); inter=clipPoly(inter,q.a,q.b,q.c,ge);
    if(pl.length>2) h+='<polygon points="'+pl.map(function(p){return X(p[0])+','+Y(p[1]);}).join(' ')+'" style="fill:'+cols[i%5]+';opacity:.13"/>'; });
  if(anySide && Ls.length>1 && inter.length>2) h+='<polygon points="'+inter.map(function(p){return X(p[0])+','+Y(p[1]);}).join(' ')+'" style="fill:var(--accent-text);opacity:.28"/>';
  if(st.key){ var K=hpList(st.key)||[], kin=box.slice(); K.forEach(function(k){ var ge=(k.op==='≥'||k.op==='>'); kin=clipPoly(kin,k.a,k.b,k.c,ge); });
    if(kin.length>2) h+='<polygon points="'+kin.map(function(p){return X(p[0])+','+Y(p[1]);}).join(' ')+'" style="fill:none;stroke:var(--success);stroke-width:3;stroke-dasharray:2 3"/>'; }
  Ls.forEach(function(q,i){ var seg=clipLine(q.a,q.b,q.c,lo,hi); if(!seg) return;
    h+=sv('line',{x1:X(seg[0][0]),y1:Y(seg[0][1]),x2:X(seg[1][0]),y2:Y(seg[1][1]),style:'stroke:'+cols[i%5]+';stroke-width:'+(i===st.sel?3.4:2.6)+(q.L.solid?'':';stroke-dasharray:8 6')});
    [q.L.p1,q.L.p2].forEach(function(p){ h+=sv('circle',{cx:X(p[0]),cy:Y(p[1]),r:4.5,style:'fill:'+cols[i%5]}); });
    if(q.L.side) h+='<text x="'+X(q.L.side[0])+'" y="'+(Y(q.L.side[1])+5)+'" text-anchor="middle" style="font:bold 15px sans-serif;fill:'+cols[i%5]+'">✓</text>'; });
  if(st.pend) h+=sv('circle',{cx:X(st.pend[0]),cy:Y(st.pend[1]),r:6,style:'fill:none;stroke:var(--danger);stroke-width:2.5'});
  w.querySelector('.plw-svg').innerHTML='<svg viewBox="0 0 '+W+' '+W+'" style="width:100%;max-width:460px;touch-action:manipulation">'+h+'</svg>';
  w._inv=function(px,py){ return [lo+(px-pad)/S, lo+(W-pad-py)/S]; }; w._W=W;
  var list=w.querySelector('.plw-list'); list.innerHTML=st.lines.map(function(L,i){ var q=Ls[i]; var eq=hpFmtInt(q.a,q.b,q.c,'=').replace(' = ',' = ');
    return '<div class="plw-row'+(i===st.sel?' sel':'')+'" data-i="'+i+'"><span class="plw-sw" style="background:'+cols[i%5]+'"></span><span class="plw-eq">'+eq+'</span>'+
      (st.ro?'':'<button type="button" data-a="style">'+(L.solid?'━ solid (≤, ≥)':'┅ dashed (<, >)')+'</button><button type="button" data-a="side">'+(L.side?'🎨 change side':'🎨 shade a side')+'</button><button type="button" data-a="del" aria-label="Delete line">✕</button>')+'</div>'; }).join('');
  var msg=w.querySelector('.plw-msg'); msg.textContent= st.ro?'':(st.pend?'Tap a second grid point on the line.':(st.mode==='side'?'Tap a point in the region you want to keep (not on the line).':(st.lines.length?'Tap two grid points to draw another boundary line, or adjust a line below.':'Tap two grid points to draw the boundary line.'))); }
function clipLine(a,b,c,lo,hi){ var P=[]; if(Math.abs(b)>1e-12){ [lo,hi].forEach(function(x){ var y=(c-a*x)/b; if(y>=lo-1e-9&&y<=hi+1e-9) P.push([x,y]); }); }
  if(Math.abs(a)>1e-12){ [lo,hi].forEach(function(y){ var x=(c-b*y)/a; if(x>=lo-1e-9&&x<=hi+1e-9) P.push([x,y]); }); }
  if(P.length<2) return null; var best=[P[0],P[1]], d=0; for(var i=0;i<P.length;i++) for(var j=i+1;j<P.length;j++){ var dd=Math.hypot(P[i][0]-P[j][0],P[i][1]-P[j][1]); if(dd>d){ d=dd; best=[P[i],P[j]]; } } return best; }
function grTap(w,ev){ var st=w._st; if(st.ro) return; var svg=w.querySelector('svg'), r=svg.getBoundingClientRect(); var p=w._inv((ev.clientX-r.left)*w._W/r.width,(ev.clientY-r.top)*w._W/r.width);
  if(st.mode==='side' && st.sel>=0 && st.lines[st.sel]){ var L=st.lines[st.sel]; var a=L.p2[1]-L.p1[1], b=L.p1[0]-L.p2[0], c=a*L.p1[0]+b*L.p1[1]; if(Math.abs(a*p[0]+b*p[1]-c)/Math.hypot(a,b)<0.15){ return; } L.side=[Math.round(p[0]*100)/100,Math.round(p[1]*100)/100]; st.mode='draw'; plwSave(w); return; }
  var g=[Math.round(p[0]),Math.round(p[1])]; if(g[0]<st.lo||g[0]>st.hi||g[1]<st.lo||g[1]>st.hi) return;
  if(!st.pend){ st.pend=g; grDraw(w); return; } if(g[0]===st.pend[0]&&g[1]===st.pend[1]){ st.pend=null; grDraw(w); return; }
  st.lines.push({p1:st.pend,p2:g,solid:true,side:null}); st.pend=null; st.sel=st.lines.length-1; st.mode='side'; plwSave(w); }
/* ---- wiring ---- */
function plwSave(w){ var st=w._st, enc; if(st.kind==='1d'){ enc=nlEncode(st); nlDraw(w); } else { enc=grEncode(st); grDraw(w); }
  var inp=w._inp; if(inp && !inp.disabled){ inp.value=enc; inp.dispatchEvent(new Event('input',{bubbles:true})); }
  try{ PLT[w._key]=JSON.stringify({pts:st.pts,sh:st.sh,lines:st.lines}); }catch(e){}
  var sm=w.querySelector('.plw-sum'); if(sm) sm.innerHTML= enc? 'Your graph shows: <b>'+esc(enc)+'</b>' : (st.kind==='2d'&&st.lines.length?'Shade a side for every line to finish.':''); }
function plwInit(){ document.querySelectorAll('.plotw').forEach(function(w){ if(w._st) return;
  var figd=w.closest('.fig'), line=figd&&figd.nextElementSibling, inp=line&&line.querySelector('.blank-input'); w._inp=inp||null;
  if(inp){ inp.setAttribute('tabindex','-1'); inp.setAttribute('inputmode','none'); inp.style.cssText='position:absolute;opacity:0;width:1px;height:1px;padding:0;border:0;pointer-events:none;'; }
  var kind=w.dataset.kind, st={kind:kind,lo:parseFloat(w.dataset.lo),hi:parseFloat(w.dataset.hi),step:parseFloat(w.dataset.step||'1'),pts:[],sh:{},lines:[],pend:null,sel:-1,mode:'draw',ro:!!(inp&&inp.disabled),key:null};
  w._st=st; w._key=MODE+'|'+activeTab+'|'+state.tabs[activeTab].idx+'|'+(inp?inp.dataset.step:'')+'|'+(w.dataset.id||'');
  var saved=PLT[w._key]; if(saved){ try{ var o=JSON.parse(saved); st.pts=o.pts||[]; st.sh=o.sh||{}; st.lines=o.lines||[]; }catch(e){} }
  else if(inp && inp.value){ if(kind==='1d'){ (ivParse(inp.value)||[]).forEach(function(t){ /* rebuild from value */ var i0=st.pts.length;
        if(isFinite(t.a)) st.pts.push({v:t.a,closed:t.ai}); if(isFinite(t.b)&&t.b!==t.a) st.pts.push({v:t.b,closed:t.bi}); });
      var P=st.pts.slice().sort(function(p,q){return p.v-q.v;}); st.pts=P; var L=ivParse(inp.value)||[]; for(var i=0;i<=P.length;i++){ var m=(i===0?(P.length?P[0].v-1:0):(i===P.length?P[i-1].v+1:(P[i-1].v+P[i].v)/2)); st.sh[i]=L.some(function(t){ return m>t.a&&m<t.b; }); } } }
  if(st.ro && inp && w.dataset.key){ var ok=(kind==='1d'?ivEq:hpEq)(inp.value,w.dataset.key); if(!ok) st.key=w.dataset.key; }
  if(MODE==='quiz') st.key=null;
  w.innerHTML='<div class="plw-svg"></div>'+(kind==='2d'?'<div class="plw-list"></div><div class="plw-msg"></div>':'<div class="plw-msg">'+(st.ro?'':'Tap a number to place an endpoint (tap again: ● closed → ○ open → remove). Tap a part of the line to shade it.')+'</div>')+
    (st.ro?'':'<div class="plw-tools"><button type="button" data-a="undo">↩ Undo</button><button type="button" data-a="clear">🗑 Clear</button></div>')+'<div class="plw-sum"></div>'+(st.key?'<div class="plw-key">Correct graph shown in <b style="color:var(--success)">green</b>: '+esc(w.dataset.key)+'</div>':'');
  w._hist=[];
  w.addEventListener('click',function(ev){ var b=ev.target.closest('button[data-a]'); if(!b) return; ev.preventDefault(); var a=b.dataset.a;
    if(a==='clear'){ st.pts=[]; st.sh={}; st.lines=[]; st.pend=null; st.sel=-1; st.mode='draw'; plwSave(w); return; }
    if(a==='undo'){ if(kind==='1d'){ st.pts.pop(); st.sh={}; } else { if(st.pend) st.pend=null; else st.lines.pop(); st.sel=st.lines.length-1; st.mode='draw'; } plwSave(w); return; }
    var row=b.closest('.plw-row'); if(!row) return; var i=parseInt(row.dataset.i,10); st.sel=i;
    if(a==='style'){ st.lines[i].solid=!st.lines[i].solid; plwSave(w); }
    if(a==='side'){ st.mode='side'; grDraw(w); }
    if(a==='del'){ st.lines.splice(i,1); st.sel=st.lines.length-1; st.mode='draw'; plwSave(w); } });
  w.querySelector('.plw-svg').addEventListener('click',function(ev){ if(kind==='1d') nlTap(w,ev); else grTap(w,ev); });
  if(kind==='1d') nlDraw(w); else grDraw(w); plwSave0(w); }); }
function plwSave0(w){ var st=w._st, enc=st.kind==='1d'?nlEncode(st):grEncode(st); var sm=w.querySelector('.plw-sum'); if(sm&&enc&&(st.pts.length||st.lines.length)) sm.innerHTML='Your graph shows: <b>'+esc(enc)+'</b>'; }
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); try{ if(document.querySelector('#wrap .plotw')){ plwInit();
  var sl=SLIDES[activeTab][state.tabs[activeTab].idx]; if(sl&&sl.flat&&sl.flat.every(function(s){ return !s.expr||s.expr==='plot1'||s.expr==='plot2'; })) document.querySelectorAll('#wrap .quiz-hint').forEach(function(q){ if(/Type expressions/.test(q.textContent)) q.remove(); }); } }catch(e){ console.log('plot',e); } }; })();


/* ================= v6: helpers ================= */
function v6Correct(tab,i){ var it=state.tabs[tab].items[i]; if(MODE==='quiz'){ try{ return isSlideCorrect(tab,i); }catch(e){ return false; } } var c=v4Class(it); return c==='c1'||c==='c2'; }
function v6Stats(tab){ var ts=state.tabs[tab]; if(!ts||!ts.items) return null; var sl=SLIDES[tab]||[], o={n:ts.items.length,ans:0,ok:0,c1:0,c2:0,w:0,sk:0,wrong:[],byKind:{mcq:[0,0],step:[0,0],plot:[0,0]},stepFail:{first:0,mid:0,last:0}};
  ts.items.forEach(function(it,i){ var s=sl[i]||{}, kind=s.kind==='mcq'||s.kind==='ar'?'mcq':((s.flat||[]).some(function(f){return f.expr==='plot1'||f.expr==='plot2';})?'plot':'step');
    if(MODE==='quiz'){ var att=false; try{ att=isSlideAttempted(tab,i); }catch(e){} if(!att) return; o.ans++; var ok=v6Correct(tab,i); if(ok) o.ok++; else o.wrong.push(i); o.byKind[kind][0]++; if(ok) o.byKind[kind][1]++; return; }
    var c=v4Class(it); if(c==='un') return; if(c==='sk'){ o.sk++; return; } o.ans++; o.byKind[kind][0]++;
    if(c==='c1'){ o.c1++; o.ok++; o.byKind[kind][1]++; } else if(c==='c2'){ o.c2++; o.ok++; o.byKind[kind][1]++; } else { o.w++; o.wrong.push(i); }
    if(it.stepStates&&it.stepStates.length>1){ var L=it.stepStates.length; it.stepStates.forEach(function(ss,k){ if(ss.status==='revealed'||(ss.attempts||0)>0){ if(k===0) o.stepFail.first++; else if(k===L-1) o.stepFail.last++; else o.stepFail.mid++; } }); } });
  o.acc=o.ans?Math.round(o.ok/o.ans*100):null; o.first=o.ans?Math.round(o.c1/o.ans*100):null; return o; }
function v6Qtabs(){ return TAB_DEFS.filter(function(t){ return SLIDES[t.id]&&SLIDES[t.id].length; }); }

/* ================= v6: accuracy meter ================= */
(function(){ var sp=document.querySelector('.slide-progress'); if(!sp) return; var m=document.createElement('div'); m.id='accMeter'; m.className='accm'; sp.parentNode.insertBefore(m, sp.nextSibling); })();
function v6Gauge(p){ var r=26, cx=32, cy=32, a=Math.PI*(1-(p||0)/100), x=cx+r*Math.cos(a), y=cy-r*Math.sin(a), col=p===null?'var(--rule)':(p>=75?'var(--success)':p>=50?'var(--gold)':'var(--danger)');
  return '<svg viewBox="0 0 64 38" class="accg"><path d="M6 32 A26 26 0 0 1 58 32" style="fill:none;stroke:var(--rule);stroke-width:7;stroke-linecap:round"/>'+(p?'<path d="M6 32 A26 26 0 0 1 '+x.toFixed(1)+' '+y.toFixed(1)+'" style="fill:none;stroke:'+col+';stroke-width:7;stroke-linecap:round"/>':'')+
    '<line x1="32" y1="32" x2="'+(cx+20*Math.cos(a)).toFixed(1)+'" y2="'+(cy-20*Math.sin(a)).toFixed(1)+'" style="stroke:var(--ink);stroke-width:2.5;stroke-linecap:round"/><circle cx="32" cy="32" r="3.5" style="fill:var(--ink)"/></svg>'; }
function v6Meter(){ var m=document.getElementById('accMeter'); if(!m) return; var tab=activeTab, sl=SLIDES[tab];
  if(!MODE||!sl||!sl.length||!state.tabs[tab]){ m.style.display='none'; return; } m.style.display='';
  var o=v6Stats(tab); var all={ans:0,ok:0}; v6Qtabs().forEach(function(t){ var s=v6Stats(t.id); if(s){ all.ans+=s.ans; all.ok+=s.ok; } });
  var chap=all.ans?Math.round(all.ok/all.ans*100):null;
  if(MODE==='quiz'){ m.innerHTML=v6Gauge(null)+'<div class="acct"><b>🎯 Accuracy</b><span>Quiz mode: answered '+o.ans+' of '+o.n+' — your accuracy appears when you finish this sheet.</span></div>'; return; }
  var p=o.acc, lab=p===null?'—':p+'%', col=p===null?'':(p>=75?'g':p>=50?'o':'r');
  m.innerHTML=v6Gauge(p)+'<div class="acct"><b>🎯 Accuracy <span class="accp '+col+'">'+lab+'</span></b><span>'+(o.ans?o.ok+' of '+o.ans+' right · '+o.c1+' on the first try':'Answer a question to start the meter')+(chap!==null?' · Chapter '+chap+'%':'')+'</span></div>'; }
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); try{ v6Meter(); }catch(e){} }; })();
(function(){ var _sc=showChrome; showChrome=function(show){ _sc(show); var m=document.getElementById('accMeter'); if(m&&!show) m.style.display='none'; }; })();

/* ================= v6: observations on the finished card ================= */
function v6NoteFor(tab){ var b=null, sec=null; try{ var tmp=document.createElement('div'); tmp.innerHTML=(typeof THEORY!=='undefined'?THEORY:''); b=tmp.querySelector('section [data-go="'+tab+'"]'); }catch(e){}
  if(b) sec=b.closest('section'); return sec&&sec.id?sec.id:null; }
function v6Observe(){ var done=document.querySelector('#wrap .done-card'); if(!done||done.dataset.v6||done.classList.contains('skip-gate')) return; done.dataset.v6='1';
  var tab=activeTab, o=v6Stats(tab); if(!o||!o.ans) return; var first=(student&&student.name)?String(student.name).split(' ')[0]:'You';
  var tdef=TAB_DEFS.find(function(t){return t.id===tab;})||{label:''}, acc=o.acc, lvl, lvlc;
  if(acc>=90){ lvl='Excellent understanding — this topic is mastered'; lvlc='g'; } else if(acc>=75){ lvl='Strong understanding — just a few points to polish'; lvlc='g'; } else if(acc>=50){ lvl='Developing understanding — the basics are in place'; lvlc='o'; } else { lvl='Building understanding — a little more practice will make it click'; lvlc='r'; }
  var pos=[], grow=[], rev=[];
  // positive diagnostic remarks
  if(MODE!=='quiz' && o.first>=70) pos.push('Your first-try accuracy of <b>'+o.first+'%</b> shows you understood the method before checking.');
  if(MODE!=='quiz' && o.c2>0) pos.push('You corrected <b>'+o.c2+'</b> answer'+(o.c2>1?'s':'')+' on the second try — spotting and fixing your own mistakes is a great habit.');
  var K={mcq:'multiple-choice reasoning',step:'step-by-step working',plot:'plotting graphs'}, best=null, worst=null;
  Object.keys(o.byKind).forEach(function(k){ var v=o.byKind[k]; if(v[0]<2) return; var r=v[1]/v[0]; if(!best||r>best.r) best={k:k,r:r}; if(!worst||r<worst.r) worst={k:k,r:r}; });
  if(best && best.r>=0.6) pos.push('A real strength: <b>'+K[best.k]+'</b> ('+Math.round(best.r*100)+'% correct).');
  if(o.sk===0 && o.ans===o.n) pos.push('You attempted every question in the sheet — excellent persistence.');
  if(acc>=90) pos.push('You are ready to move on to the next sheet with confidence.');
  if(!pos.length) pos.push('You finished the whole sheet, '+esc(first)+' — finishing is the first step to mastering it. Every question you worked through added to your understanding.');
  // growth areas
  if(worst && best && worst.k!==best.k && worst.r<0.6) grow.push('Practise more <b>'+K[worst.k]+'</b> ('+Math.round(worst.r*100)+'% correct so far).');
  var sf=o.stepFail, tot=sf.first+sf.mid+sf.last; if(MODE!=='quiz' && tot>=2){ var mx=Math.max(sf.first,sf.mid,sf.last);
    if(mx===sf.first) grow.push('Most slips happened in the <b>first step</b> — re-read the question and set up the method carefully before calculating.');
    else if(mx===sf.last) grow.push('Most slips happened in the <b>final step</b> — the method was right; check the last simplification or rounding.');
    else grow.push('Most slips happened in the <b>middle steps</b> — write each line of working fully and check signs and arithmetic.'); }
  if(o.wrong.length) grow.push('Have another look at '+(o.wrong.length>1?'these questions':'this question')+': '+o.wrong.slice(0,10).map(function(i){ return '<button type="button" class="v6q" data-q="'+i+'">Q'+(i+1)+'</button>'; }).join(' ')+(o.wrong.length>10?' …':''));
  if(o.sk) grow.push('Come back to the <b>'+o.sk+'</b> skipped question'+(o.sk>1?'s':'')+' when you are ready.');
  // review suggestions
  var nid=v6NoteFor(tab); if(acc<75 && nid) rev.push('<button type="button" class="v6r" data-n="'+nid+'">📖 Re-read the notes for '+esc(tdef.label)+'</button>');
  var tabs=v6Qtabs(), ci=tabs.findIndex(function(t){return t.id===tab;}), weakPrev=[];
  for(var j=0;j<ci;j++){ var t=tabs[j]; if(/^Assessment|Test|Report/i.test(t.label)) continue; var s=v6Stats(t.id); if(s&&s.ans&&s.acc<60) weakPrev.push({t:t,a:s.acc}); else if(acc<60 && j===ci-1 && (!s||!s.ans)) weakPrev.push({t:t,a:null}); }
  weakPrev.slice(-3).forEach(function(w){ rev.push('<button type="button" class="v6t" data-t="'+w.t.id+'">🔁 Review '+esc(w.t.label)+(w.a!==null?' (you scored '+w.a+'%)':' (not attempted yet)')+'</button>'); });
  var revTxt = rev.length? '<div class="v6sub">Suggested review</div><div class="v6btns">'+rev.join('')+'</div>' : '<div class="v6sub">Suggested review</div><p class="v6p">'+(acc>=75?'No earlier topics need review — you are ready for the next sheet.':'Re-try the questions above, then move on.')+'</p>';
  var box=document.createElement('div'); box.className='v6obs';
  box.innerHTML='<div class="v6h">📝 Teacher’s observations</div><div class="v6lvl '+lvlc+'">'+lvl+' · <b>'+acc+'%</b> accuracy</div>'+
    '<div class="v6sub">What went well</div><ul class="v6ul">'+pos.map(function(x){return '<li>'+x+'</li>';}).join('')+'</ul>'+
    (grow.length?'<div class="v6sub">Next steps</div><ul class="v6ul">'+grow.map(function(x){return '<li>'+x+'</li>';}).join('')+'</ul>':'')+revTxt;
  var ban=done.querySelector('.v4ban'); if(ban&&ban.nextSibling) done.insertBefore(box, ban.nextSibling); else done.appendChild(box);
  box.addEventListener('click',function(ev){ var b=ev.target.closest('button'); if(!b) return;
    if(b.dataset.q!==undefined){ var ts=state.tabs[tab]; ts.idx=parseInt(b.dataset.q,10); ts.recorded=false; showChrome(true); buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }
    else if(b.dataset.t){ activeTab=b.dataset.t; showChrome(true); buildTabbar(); renderSlide(); window.scrollTo({top:0,behavior:'smooth'}); }
    else if(b.dataset.n){ var th=TAB_DEFS.find(function(t){return t.id==='theory';}); if(th){ activeTab='theory'; showChrome(true); buildTabbar(); renderSlide(); setTimeout(function(){ var el=document.getElementById(b.dataset.n); if(el) el.scrollIntoView({behavior:'smooth',block:'start'}); },80); } } });
  try{ if(records[0]&&records[0].tab===tab){ records[0].obs=lvl.split(' — ')[0]; saveState(); } }catch(e){}
}
(function(){ var _rf=renderFinished; renderFinished=function(){ _rf.apply(this,arguments); try{ v6Observe(); }catch(e){ console.log('v6',e); } }; })();

/* ================= v6: whiteboard ================= */
var WB={on:false,pages:[[]],pg:0,tool:'pen',color:'#1f2937',size:4,bg:'grid',redo:[],cur:null,cv:null,ctx:null,w0:0};
var WB_COLS=['#1f2937','#2563eb','#dc2626','#16a34a','#ea580c','#9333ea','#db2777','#ffffff'];
function wbKey(){ try{ return 'sopaan-wb::'+document.title+'::'+(student?student.name+'#'+student.roll:'')+'::'+MODE+'|'+activeTab+'|'+((state.tabs[activeTab]||{}).idx||0); }catch(e){ return 'sopaan-wb'; } }
function wbLoad(){ WB.pages=[[]]; WB.pg=0; WB.redo=[]; WB.w0=0; try{ var s=localStorage.getItem(wbKey()); if(s){ var o=JSON.parse(s); if(o&&o.pages){ WB.pages=o.pages; WB.pg=Math.min(o.pg||0,WB.pages.length-1); WB.bg=o.bg||'grid'; WB.w0=o.w0||0; } } }catch(e){} }
function wbStore(){ try{ localStorage.setItem(wbKey(), JSON.stringify({pages:WB.pages,pg:WB.pg,bg:WB.bg,w0:WB.w0})); }catch(e){} }
function wbBuild(){ if(document.getElementById('wbOv')) return; var d=document.createElement('div'); d.id='wbOv'; d.className='wbov';
  var tools=[['pen','✏️','Pen'],['hl','🖍️','Highlighter'],['er','🧽','Eraser'],['line','／','Line'],['arrow','➚','Arrow'],['rect','▭','Rectangle'],['ell','◯','Circle'],['text','T','Text']];
  d.innerHTML='<div class="wbbar"><button type="button" data-a="close" class="wbx" title="Close">✕ Close</button><span class="wbsep"></span>'+tools.map(function(t){ return '<button type="button" class="wbt" data-tool="'+t[0]+'" title="'+t[2]+'">'+t[1]+'</button>'; }).join('')+
    '<span class="wbsep"></span>'+WB_COLS.map(function(c){ return '<button type="button" class="wbc" data-col="'+c+'" style="background:'+c+'" title="Colour"></button>'; }).join('')+
    '<span class="wbsep"></span><input type="range" min="1" max="24" value="4" class="wbsz" title="Size"><span class="wbsep"></span>'+
    '<button type="button" data-a="undo" title="Undo">↶</button><button type="button" data-a="redo" title="Redo">↷</button><button type="button" data-a="bg" title="Background">▦</button><button type="button" data-a="clear" title="Clear page">🗑</button>'+
    '<span class="wbsep"></span><button type="button" data-a="prev" title="Previous page">◀</button><span class="wbpg"></span><button type="button" data-a="next" title="Next / new page">▶</button>'+
    '<span class="wbsep"></span><button type="button" data-a="save" title="Save as picture">💾</button></div><div class="wbbody"><div class="wbq"><div class="wbqh"><b>📌 Question</b><button type="button" class="wbqt">Hide question</button></div><div class="wbqc"></div></div><canvas class="wbcv"></canvas></div>';
  document.body.appendChild(d); d.querySelector('.wbqt').addEventListener('click',function(){ var q=d.querySelector('.wbq'); q.classList.toggle('min'); this.textContent=q.classList.contains('min')?'Show question':'Hide question'; setTimeout(function(){ wbSize(); wbDraw(); },20); });
  WB.cv=d.querySelector('canvas.wbcv'); WB.ctx=WB.cv.getContext('2d');
  d.querySelector('.wbbar').addEventListener('click',function(ev){ var b=ev.target.closest('button'); if(!b) return;
    if(b.dataset.tool){ WB.tool=b.dataset.tool; wbUI(); return; } if(b.dataset.col){ WB.color=b.dataset.col; wbUI(); return; }
    var a=b.dataset.a, P=WB.pages[WB.pg];
    if(a==='undo'&&P.length){ WB.redo.push(P.pop()); } else if(a==='redo'&&WB.redo.length){ P.push(WB.redo.pop()); } else if(a==='clear'&&P.length){ WB.pages[WB.pg]=[]; WB.redo=[]; }
    else if(a==='bg'){ WB.bg={grid:'lines',lines:'plain',plain:'grid'}[WB.bg]; } else if(a==='prev'&&WB.pg>0){ WB.pg--; WB.redo=[]; } else if(a==='next'){ WB.pg++; if(WB.pg>=WB.pages.length) WB.pages.push([]); WB.redo=[]; }
    else if(a==='save'){ try{ var l=document.createElement('a'); l.download='whiteboard-page-'+(WB.pg+1)+'.png'; l.href=wbExport(); l.click(); }catch(e){} }
    else if(a==='close'){ wbToggle(false); return; }
    wbStore(); wbDraw(); wbUI(); });
  d.querySelector('.wbsz').addEventListener('input',function(){ WB.size=parseInt(this.value,10); });
  var cv=WB.cv; cv.addEventListener('pointerdown',wbDown); cv.addEventListener('pointermove',wbMove); cv.addEventListener('pointerup',wbUp); cv.addEventListener('pointercancel',wbUp);
  window.addEventListener('resize',function(){ if(WB.on){ wbSize(); wbDraw(); } }); }
function wbUI(){ var d=document.getElementById('wbOv'); if(!d) return; d.querySelectorAll('.wbt').forEach(function(b){ b.classList.toggle('on',b.dataset.tool===WB.tool); }); d.querySelectorAll('.wbc').forEach(function(b){ b.classList.toggle('on',b.dataset.col===WB.color); }); d.querySelector('.wbpg').textContent=(WB.pg+1)+' / '+WB.pages.length; }
function wbSize(){ var cv=WB.cv, r=cv.getBoundingClientRect(), dpr=window.devicePixelRatio||1; cv.width=Math.round(r.width*dpr); cv.height=Math.round(r.height*dpr); WB.ctx.setTransform(dpr,0,0,dpr,0,0); if(!WB.w0) WB.w0=r.width; WB.sc=r.width/WB.w0; }
function wbP(e){ var r=WB.cv.getBoundingClientRect(); return [(e.clientX-r.left)/WB.sc,(e.clientY-r.top)/WB.sc]; }
function wbDown(e){ e.preventDefault(); var p=wbP(e);
  if(WB.tool==='text'){ wbText(p); return; } WB.cv.setPointerCapture(e.pointerId);
  WB.cur={t:WB.tool,c:WB.color,s:WB.tool==='hl'?Math.max(12,WB.size*3):(WB.tool==='er'?Math.max(18,WB.size*4):WB.size),pts:[p],a:p,b:p}; }
function wbMove(e){ if(!WB.cur) return; var p=wbP(e); if(WB.cur.t==='pen'||WB.cur.t==='hl'||WB.cur.t==='er') WB.cur.pts.push(p); else WB.cur.b=p; wbDraw(); }
function wbUp(){ if(!WB.cur) return; WB.pages[WB.pg].push(WB.cur); WB.cur=null; WB.redo=[]; wbStore(); wbDraw(); }
function wbText(p){ var d=document.getElementById('wbOv'), r=WB.cv.getBoundingClientRect(); var inp=document.createElement('input'); inp.className='wbin'; inp.placeholder='Type, then Enter';
  inp.style.left=(r.left+p[0]*WB.sc)+'px'; inp.style.top=(r.top+p[1]*WB.sc-14)+'px'; inp.style.color=WB.color; d.appendChild(inp); inp.focus(); setTimeout(function(){ inp.focus(); },60);
  var fin=function(){ if(inp._d) return; inp._d=1; var v=inp.value.trim(); inp.remove(); if(v){ WB.pages[WB.pg].push({t:'text',c:WB.color,s:Math.max(24,WB.size*5),a:p,str:v}); WB.redo=[]; wbStore(); wbDraw(); } };
  inp.addEventListener('keydown',function(ev){ if(ev.key==='Enter') fin(); if(ev.key==='Escape'){ inp.value=''; fin(); } }); setTimeout(function(){ inp.addEventListener('blur',fin); },300); }
function wbShape(c,o){ var k=WB.sc; c.save(); c.lineCap='round'; c.lineJoin='round'; c.strokeStyle=c.fillStyle=o.c; c.lineWidth=o.s*k; c.globalAlpha=o.t==='hl'?0.35:1; c.globalCompositeOperation=o.t==='er'?'destination-out':'source-over';
  if(o.t==='pen'||o.t==='hl'||o.t==='er'){ c.beginPath(); o.pts.forEach(function(p,i){ if(i) c.lineTo(p[0]*k,p[1]*k); else c.moveTo(p[0]*k,p[1]*k); }); if(o.pts.length===1) c.lineTo(o.pts[0][0]*k+0.1,o.pts[0][1]*k); c.stroke(); }
  else if(o.t==='line'||o.t==='arrow'){ c.beginPath(); c.moveTo(o.a[0]*k,o.a[1]*k); c.lineTo(o.b[0]*k,o.b[1]*k); c.stroke(); if(o.t==='arrow'){ var an=Math.atan2(o.b[1]-o.a[1],o.b[0]-o.a[0]), h=(10+o.s*2)*k; c.beginPath(); c.moveTo(o.b[0]*k,o.b[1]*k); c.lineTo(o.b[0]*k-h*Math.cos(an-0.45),o.b[1]*k-h*Math.sin(an-0.45)); c.lineTo(o.b[0]*k-h*Math.cos(an+0.45),o.b[1]*k-h*Math.sin(an+0.45)); c.closePath(); c.fill(); } }
  else if(o.t==='rect'){ c.strokeRect(o.a[0]*k,o.a[1]*k,(o.b[0]-o.a[0])*k,(o.b[1]-o.a[1])*k); }
  else if(o.t==='ell'){ c.beginPath(); c.ellipse((o.a[0]+o.b[0])/2*k,(o.a[1]+o.b[1])/2*k,Math.abs(o.b[0]-o.a[0])/2*k,Math.abs(o.b[1]-o.a[1])/2*k,0,0,Math.PI*2); c.stroke(); }
  else if(o.t==='text'){ c.font=(o.s*k)+'px "Source Sans 3",sans-serif'; c.textBaseline='middle'; c.fillText(o.str,o.a[0]*k,o.a[1]*k); }
  c.restore(); }
function wbBg(c,W,H,bg){ c.fillStyle='#ffffff'; c.fillRect(0,0,W,H); if(bg==='plain') return; c.strokeStyle=bg==='grid'?'#e5e7eb':'#dbeafe'; c.lineWidth=1; var g=28*WB.sc; c.beginPath(); for(var y=g;y<H;y+=g){ c.moveTo(0,y); c.lineTo(W,y); } if(bg==='grid') for(var x=g;x<W;x+=g){ c.moveTo(x,0); c.lineTo(x,H); } c.stroke(); }
function wbDraw(){ var c=WB.ctx, r=WB.cv.getBoundingClientRect(), W=r.width, H=r.height; c.clearRect(0,0,W,H);
  var ink=document.createElement('canvas'), dpr=window.devicePixelRatio||1; ink.width=WB.cv.width; ink.height=WB.cv.height; var ic=ink.getContext('2d'); ic.setTransform(dpr,0,0,dpr,0,0);
  WB.pages[WB.pg].concat(WB.cur?[WB.cur]:[]).forEach(function(o){ wbShape(ic,o); });
  wbBg(c,W,H,WB.bg); c.save(); c.setTransform(1,0,0,1,0,0); c.drawImage(ink,0,0); c.restore(); }
function wbExport(){ return WB.cv.toDataURL('image/png'); }
function wbFillQ(){ var d=document.getElementById('wbOv'); if(!d) return; var box=d.querySelector('.wbq'), c=d.querySelector('.wbqc'), q=document.querySelector('#wrap .qcard');
  if(!q){ box.style.display='none'; return; } box.style.display='';
  var cl=q.cloneNode(true); cl.removeAttribute('id'); cl.querySelectorAll('[id]').forEach(function(e){ e.removeAttribute('id'); });
  cl.querySelectorAll('input,button,select,textarea').forEach(function(e){ e.setAttribute('tabindex','-1'); e.disabled=true; });
  cl.querySelectorAll('.feedback,.step-badge,.quiz-hint,.plw-tools,.plw-msg').forEach(function(e){ e.remove(); });
  cl.querySelectorAll('canvas').forEach(function(e){ e.remove(); });
  c.innerHTML=''; c.appendChild(cl); var tdef=(TAB_DEFS.find(function(t){return t.id===activeTab;})||{}).label||''; var h=d.querySelector('.wbqh b'); if(h) h.textContent='📌 '+tdef+' · Question '+(((state.tabs[activeTab]||{}).idx||0)+1); }
function wbToggle(on){ WB.on=(on===undefined)?!WB.on:on; wbBuild(); var d=document.getElementById('wbOv'); d.classList.toggle('show',WB.on); document.body.classList.toggle('wb-open',WB.on);
  if(WB.on){ wbLoad(); wbFillQ(); setTimeout(function(){ wbSize(); wbDraw(); wbUI(); },30); } }
(function(){ var f=document.createElement('button'); f.type='button'; f.id='wbFab'; f.className='wb-fab'; f.innerHTML='🧑‍🏫 <span>Whiteboard</span>'; f.title='Open the whiteboard'; f.addEventListener('click',function(){ wbToggle(true); }); document.body.appendChild(f); })();
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); var f=document.getElementById('wbFab'); if(f) f.style.display=MODE?'':'none'; }; })();


/* ================= v7: scatter-graph plotter ================= */
var SCT={};
function scPts(s){ s=String(s||'').trim(); if(!s) return []; return s.split(/\s*;\s*/).filter(Boolean).map(function(p){ var a=p.replace(/[()]/g,'').split(/\s*,\s*/); return [parseFloat(a[0]),parseFloat(a[1])]; }).filter(function(p){ return isFinite(p[0])&&isFinite(p[1]); }); }
function scEqPts(inp,key,tolx,toly){ var A=scPts(inp),B=scPts(key); if(!A.length||A.length!==B.length) return false; var used=B.map(function(){return false;});
  return A.every(function(p){ for(var j=0;j<B.length;j++){ if(!used[j]&&Math.abs(p[0]-B[j][0])<=tolx+1e-9&&Math.abs(p[1]-B[j][1])<=toly+1e-9){ used[j]=true; return true; } } return false; }); }
function scLine(s){ var m=String(s||'').match(/^line:\(([^,]+),([^)]+)\)-\(([^,]+),([^)]+)\)/); if(!m) return null; var x1=+m[1],y1=+m[2],x2=+m[3],y2=+m[4]; if(Math.abs(x2-x1)<1e-9) return null; var k=(y2-y1)/(x2-x1); return {m:k,c:y1-k*x1}; }
(function(){ var _am=answerMatches; answerMatches=function(input,answer,accept,expr){
  if(expr==='spts'||expr==='slbf'){ if(input===undefined||input===null||String(input).trim()==='') return false;
    var meta=String((accept&&accept[0])||''); var mm=meta.match(/tol:([\d.]+),([\d.]+)/), tx=mm?+mm[1]:0.5, ty=mm?+mm[2]:0.5;
    if(expr==='spts') return scEqPts(input,answer,tx,ty);
    if(String(input).trim()===String(answer).trim()) return true;
    var L=scLine(input), k=String(answer).split(','), m=+k[0], c=+k[1], tol=+k[2], xa=+k[3], xb=+k[4]; if(!L) return false;
    return [xa,xb].every(function(x){ return Math.abs((L.m*x+L.c)-(m*x+c))<=tol; }); }
  return _am.apply(this,arguments); }; })();
function scDraw(w){ var st=w._st, W=360, H=300, L=52, R=14, T=14, B=44, X=function(x){ return L+(x-st.xlo)/(st.xhi-st.xlo)*(W-L-R); }, Y=function(y){ return H-B-(y-st.ylo)/(st.yhi-st.ylo)*(H-T-B); }, h='';
  function line(x1,y1,x2,y2,sty){ return '<line x1="'+x1.toFixed(1)+'" y1="'+y1.toFixed(1)+'" x2="'+x2.toFixed(1)+'" y2="'+y2.toFixed(1)+'" style="'+sty+'"/>'; }
  var fmt=function(v){ var a=Math.abs(v); return (a>=10000? (v/1000)+'k' : String(Math.round(v*100)/100)).replace('-','−'); };
  if(st.xminor) for(var x=st.xlo;x<=st.xhi+1e-9;x+=st.xminor) h+=line(X(x),Y(st.ylo),X(x),Y(st.yhi),'stroke:var(--rule);stroke-width:.6');
  if(st.yminor) for(var y=st.ylo;y<=st.yhi+1e-9;y+=st.yminor) h+=line(X(st.xlo),Y(y),X(st.xhi),Y(y),'stroke:var(--rule);stroke-width:.6');
  for(var x2=st.xlo;x2<=st.xhi+1e-9;x2+=st.xstep){ h+=line(X(x2),Y(st.ylo),X(x2),Y(st.yhi),'stroke:var(--rule);stroke-width:1.2'); h+='<text x="'+X(x2).toFixed(1)+'" y="'+(H-B+15)+'" text-anchor="middle" style="font:11px sans-serif;fill:var(--ink-soft)">'+fmt(x2)+'</text>'; }
  for(var y2=st.ylo;y2<=st.yhi+1e-9;y2+=st.ystep){ h+=line(X(st.xlo),Y(y2),X(st.xhi),Y(y2),'stroke:var(--rule);stroke-width:1.2'); h+='<text x="'+(L-5)+'" y="'+(Y(y2)+4).toFixed(1)+'" text-anchor="end" style="font:11px sans-serif;fill:var(--ink-soft)">'+fmt(y2)+'</text>'; }
  h+=line(X(st.xlo),Y(st.ylo),X(st.xhi),Y(st.ylo),'stroke:var(--ink);stroke-width:1.6')+line(X(st.xlo),Y(st.ylo),X(st.xlo),Y(st.yhi),'stroke:var(--ink);stroke-width:1.6');
  h+='<text x="'+((L+W-R)/2)+'" y="'+(H-6)+'" text-anchor="middle" style="font:600 12.5px sans-serif;fill:var(--ink)">'+esc(st.xlab)+'</text>';
  h+='<text transform="translate(13,'+((T+H-B)/2)+') rotate(-90)" text-anchor="middle" style="font:600 12.5px sans-serif;fill:var(--ink)">'+esc(st.ylab)+'</text>';
  if(st.line){ var a=st.line, xs=[st.xlo,st.xhi].map(function(x){ return [x,a[0]*x+a[1]]; }); h+='<g clip-path="url(#scclip'+w._n+')">'+line(X(xs[0][0]),Y(xs[0][1]),X(xs[1][0]),Y(xs[1][1]),'stroke:var(--accent-text);stroke-width:2')+'</g>'; }
  function cross(px,py,col,sz){ return line(px-sz,py-sz,px+sz,py+sz,'stroke:'+col+';stroke-width:2.4')+line(px-sz,py+sz,px+sz,py-sz,'stroke:'+col+';stroke-width:2.4'); }
  st.fixed.forEach(function(p){ h+=cross(X(p[0]),Y(p[1]),'var(--ink)',4.5); });
  if(st.key){ if(st.mode==='spts') scPts(st.key).forEach(function(p){ h+='<circle cx="'+X(p[0]).toFixed(1)+'" cy="'+Y(p[1]).toFixed(1)+'" r="8" style="fill:none;stroke:var(--success);stroke-width:2.5"/>'; });
    else { var k=st.key.split(',').map(Number); h+='<g clip-path="url(#scclip'+w._n+')">'+line(X(k[3]),Y(k[0]*k[3]+k[1]),X(k[4]),Y(k[0]*k[4]+k[1]),'stroke:var(--success);stroke-width:3;stroke-dasharray:6 5')+'</g>'; } }
  st.pts.forEach(function(p){ h+=cross(X(p[0]),Y(p[1]),'var(--danger)',6); });
  if(st.mode==='slbf'){ if(st.lp.length===2){ var P=st.lp, k2=(P[1][1]-P[0][1])/(P[1][0]-P[0][0]||1e-9), c2=P[0][1]-k2*P[0][0];
      var ya=k2*st.xlo+c2, yb=k2*st.xhi+c2; h+='<g clip-path="url(#scclip'+w._n+')">'+line(X(st.xlo),Y(ya),X(st.xhi),Y(yb),'stroke:var(--danger);stroke-width:2.6')+'</g>'; }
    st.lp.forEach(function(p){ h+='<circle cx="'+X(p[0]).toFixed(1)+'" cy="'+Y(p[1]).toFixed(1)+'" r="5" style="fill:var(--danger)"/>'; }); }
  w.querySelector('.scw-svg').innerHTML='<svg viewBox="0 0 '+W+' '+H+'" style="width:100%;max-width:520px;touch-action:manipulation;overflow:hidden"><clipPath id="scclip'+w._n+'"><rect x="'+L+'" y="'+T+'" width="'+(W-L-R)+'" height="'+(H-T-B)+'"/></clipPath>'+h+'</svg>';
  w._inv=function(px,py){ return [st.xlo+(px-L)/(W-L-R)*(st.xhi-st.xlo), st.ylo+(H-B-py)/(H-T-B)*(st.yhi-st.ylo)]; }; w._W=W; w._H=H; }
function scEnc(st){ if(st.mode==='spts') return st.pts.map(function(p){ return p[0]+','+p[1]; }).join('; ');
  if(st.lp.length<2) return ''; return 'line:('+st.lp[0][0]+','+st.lp[0][1]+')-('+st.lp[1][0]+','+st.lp[1][1]+')'; }
function scSave(w){ var st=w._st, enc=scEnc(st); scDraw(w); var inp=w._inp; if(inp&&!inp.disabled){ inp.value=enc; inp.dispatchEvent(new Event('input',{bubbles:true})); }
  try{ SCT[w._key]=JSON.stringify({pts:st.pts,lp:st.lp}); }catch(e){}
  var sm=w.querySelector('.scw-sum'); if(sm) sm.innerHTML= st.mode==='spts' ? (st.pts.length?'Points plotted: <b>'+st.pts.length+'</b>':'') : (st.lp.length===2?'Line drawn — tap ↩ Undo to move it.':(st.lp.length?'Tap a second point on your line.':'')); }
function scTap(w,ev){ var st=w._st; if(st.ro) return; var svg=w.querySelector('svg'), r=svg.getBoundingClientRect(), p=w._inv((ev.clientX-r.left)*w._W/r.width,(ev.clientY-r.top)*w._H/r.height);
  if(p[0]<st.xlo||p[0]>st.xhi||p[1]<st.ylo||p[1]>st.yhi) return;
  var q=[Math.round(p[0]/st.xsnap)*st.xsnap, Math.round(p[1]/st.ysnap)*st.ysnap]; q=[+q[0].toFixed(6),+q[1].toFixed(6)];
  if(st.mode==='spts'){ var i=st.pts.findIndex(function(a){ return Math.abs(a[0]-q[0])<1e-9&&Math.abs(a[1]-q[1])<1e-9; }); if(i>=0) st.pts.splice(i,1); else st.pts.push(q); }
  else { if(st.lp.length>=2) st.lp=[]; if(!(st.lp.length===1&&Math.abs(st.lp[0][0]-q[0])<1e-9)) st.lp.push(q); }
  scSave(w); }
var SCN=0;
function scInit(){ document.querySelectorAll('.scatw').forEach(function(w){ if(w._st) return; w._n=++SCN;
  var figd=w.closest('.fig'), line=figd&&figd.nextElementSibling, inp=(w.dataset.mode&&line)?line.querySelector('.blank-input'):null; w._inp=inp||null;
  if(inp){ inp.setAttribute('tabindex','-1'); inp.setAttribute('inputmode','none'); inp.style.cssText='position:absolute;opacity:0;width:1px;height:1px;padding:0;border:0;pointer-events:none;'; }
  var D=w.dataset, num=function(k,d){ var v=parseFloat(D[k]); return isFinite(v)?v:d; };
  var st={mode:D.mode||'',xlo:num('xlo',0),xhi:num('xhi',10),xstep:num('xstep',1),xminor:num('xminor',0),ylo:num('ylo',0),yhi:num('yhi',10),ystep:num('ystep',1),yminor:num('yminor',0),
    xsnap:num('xsnap',num('xminor',0)||num('xstep',1)),ysnap:num('ysnap',num('yminor',0)||num('ystep',1)),xlab:D.xlab||'',ylab:D.ylab||'',fixed:scPts(D.pts),line:D.line?D.line.split(',').map(Number):null,pts:[],lp:[],ro:!!(inp&&inp.disabled),key:null};
  w._st=st; w._key=MODE+'|'+activeTab+'|'+state.tabs[activeTab].idx+'|'+(inp?inp.dataset.step:'')+'|'+(D.id||'');
  var sv=SCT[w._key]; if(sv){ try{ var o=JSON.parse(sv); st.pts=o.pts||[]; st.lp=o.lp||[]; }catch(e){} }
  else if(inp&&inp.value){ if(st.mode==='spts') st.pts=scPts(inp.value); else { var m=inp.value.match(/^line:\(([^,]+),([^)]+)\)-\(([^,]+),([^)]+)\)/); if(m) st.lp=[[+m[1],+m[2]],[+m[3],+m[4]]]; } }
  if(st.ro && inp && D.key && MODE!=='quiz'){ if(!answerMatches(inp.value,D.key,D.meta?[D.meta]:[],st.mode)) st.key=D.key; }
  var tip=st.mode==='spts'?'Tap the grid to plot each point (tap a point again to remove it).':(st.mode==='slbf'?'Tap two points to draw your line of best fit (tap again to start over).':'');
  w.innerHTML='<div class="scw-svg"></div>'+(st.mode&&!st.ro?'<div class="plw-msg">'+tip+'</div><div class="plw-tools"><button type="button" data-a="undo">↩ Undo</button><button type="button" data-a="clear">🗑 Clear</button></div>':'')+'<div class="scw-sum"></div>'+(st.key?'<div class="plw-key">Correct answer shown in <b style="color:var(--success)">green</b>.</div>':'');
  w.addEventListener('click',function(ev){ var b=ev.target.closest('button[data-a]'); if(!b) return; ev.preventDefault(); if(b.dataset.a==='clear'){ st.pts=[]; st.lp=[]; } else { if(st.mode==='spts') st.pts.pop(); else st.lp.pop(); } scSave(w); });
  if(st.mode) w.querySelector('.scw-svg').addEventListener('click',function(ev){ scTap(w,ev); });
  scDraw(w); var sm=w.querySelector('.scw-sum'); if(sm&&st.mode==='spts'&&st.pts.length) sm.innerHTML='Points plotted: <b>'+st.pts.length+'</b>'; }); }
(function(){ var _rs=renderSlide; renderSlide=function(){ _rs.apply(this,arguments); try{ if(document.querySelector('#wrap .scatw')){ scInit();
  var sl=SLIDES[activeTab][state.tabs[activeTab].idx]; if(sl&&sl.flat&&sl.flat.every(function(s){ return !s.expr||s.expr==='spts'||s.expr==='slbf'||s.expr==='plot1'||s.expr==='plot2'; })) document.querySelectorAll('#wrap .quiz-hint').forEach(function(q){ if(/Type expressions/.test(q.textContent)) q.remove(); }); } }catch(e){ console.log('scat',e); } }; })();


/* ================= calculus answer mode ================= */
function calcCompile(src){
  var s=String(src).replace(/\s+/g,'').replace(/[×∗·]/g,'*').replace(/÷/g,'/').replace(/[−–—]/g,'-')
    .replace(/²/g,'^(2)').replace(/³/g,'^(3)').replace(/π/g,'#').replace(/θ/g,'q').replace(/eˣ/g,'e^x');
  if(s.indexOf('=')>=0) s=s.slice(s.lastIndexOf('=')+1);
  var FN=['sqrt','cbrt','abs','ln','log','exp','sin','cos','tan','sec','csc','cot','pi'];
  var i=0,toks=[];
  while(i<s.length){
    var ch=s[i];
    if(/[0-9.]/.test(ch)){ var j=i; while(j<s.length&&/[0-9.]/.test(s[j])) j++; toks.push({k:'n',v:parseFloat(s.slice(i,j))}); i=j; continue; }
    if(ch==='√'){ toks.push({k:'f',v:'sqrt'}); i++; continue; }
    if(ch==='∛'){ toks.push({k:'f',v:'cbrt'}); i++; continue; }
    if(/[a-zA-Z#]/.test(ch)){
      var hit=null; for(var q=0;q<FN.length;q++){ if(s.substr(i,FN[q].length).toLowerCase()===FN[q]){ hit=FN[q]; break; } }
      if(hit==='pi'){ toks.push({k:'v',v:'#'}); i+=2; continue; }
      if(hit){ toks.push({k:'f',v:hit}); i+=hit.length; continue; }
      toks.push({k:'v',v:ch}); i++; continue; }
    if('+-*/^()|'.indexOf(ch)>=0){ toks.push({k:ch}); i++; continue; }
    return null;
  }
  // absolute value bars -> abs( )
  var t2=[],open=false; for(var a=0;a<toks.length;a++){ var tk=toks[a]; if(tk.k==='|'){ if(!open){ t2.push({k:'f',v:'abs'}); t2.push({k:'('}); open=true; } else { t2.push({k:')'}); open=false; } } else t2.push(tk); }
  toks=t2;
  var out=[];
  for(var t=0;t<toks.length;t++){ var A=toks[t], B=out[out.length-1];
    if(B&&(B.k==='n'||B.k==='v'||B.k===')')&&(A.k==='n'||A.k==='v'||A.k==='('||A.k==='f')) out.push({k:'&'});
    out.push(A); }
  var p=0; function pk(){ return out[p]; }
  var F={sqrt:Math.sqrt,cbrt:Math.cbrt,ln:Math.log,log:function(x){return Math.log(x)/Math.LN10;},exp:Math.exp,sin:Math.sin,cos:Math.cos,tan:Math.tan,
    sec:function(x){return 1/Math.cos(x);},csc:function(x){return 1/Math.sin(x);},cot:function(x){return 1/Math.tan(x);},abs:Math.abs};
  function E(){ var n=T(); while(pk()&&(pk().k==='+'||pk().k==='-')){ var o=out[p++].k,r=T(); n=(function(l,r,o){return function(e){return o==='+'?l(e)+r(e):l(e)-r(e);};})(n,r,o);} return n; }
  function T(){ var n=I(); while(pk()&&(pk().k==='*'||pk().k==='/')){ var o=out[p++].k,r=I(); n=(function(l,r,o){return function(e){return o==='*'?l(e)*r(e):l(e)/r(e);};})(n,r,o);} return n; }
  function I(){ var n=U(); while(pk()&&pk().k==='&'){ p++; var r=P(); n=(function(l,r){return function(e){return l(e)*r(e);};})(n,r);} return n; }
  function U(){ if(pk()&&pk().k==='-'){ p++; var u=U(); return function(e){return -u(e);}; } if(pk()&&pk().k==='+'){ p++; return U(); } return P(); }
  function P(){ var b=Aa(); if(pk()&&pk().k==='^'){ p++; var x=U(); return function(e){return Math.pow(b(e),x(e));}; } return b; }
  function Aa(){ var t=out[p++]; if(!t) throw 0;
    if(t.k==='n') return function(){return t.v;};
    if(t.k==='v'){ if(t.v==='#') return function(){return Math.PI;}; if(t.v==='e') return function(){return Math.E;}; return function(e){return e[t.v];}; }
    if(t.k==='('){ var n=E(); if(!pk()||pk().k!==')') throw 0; p++; return n; }
    if(t.k==='f'){ var fn=F[t.v]; var ex=null;
      if(pk()&&pk().k==='^'){ p++; ex=Aa(); if(pk()&&pk().k==='&') p++; }            // sin^2(x)
      var arg; if(pk()&&pk().k==='('){ p++; arg=E(); if(!pk()||pk().k!==')') throw 0; p++; } else { arg=P(); while(pk()&&pk().k==='&'&&out[p+1]&&(out[p+1].k==='n'||(out[p+1].k==='v'&&out[p+1].v!=='e'))){ p++; var nx=P(); arg=(function(l,r){return function(e){return l(e)*r(e);};})(arg,nx); } }
      return ex? function(e){ return Math.pow(fn(arg(e)),ex(e)); } : function(e){ return fn(arg(e)); }; }
    throw 0; }
  try{ var f=E(); if(p!==out.length) return null; return f; }catch(e){ return null; }
}
function calcEqual(input,answer){
  var f=calcCompile(input), g=calcCompile(answer); if(!f||!g) return false;
  var hits=0;
  for(var trial=0;trial<14;trial++){
    var env={}; 'abcdfghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('').forEach(function(c){ env[c]=0.35+Math.random()*2.3; });
    var x=f(env), y=g(env); if(!isFinite(x)||!isFinite(y)) continue;
    if(Math.abs(x-y)>1e-6*Math.max(1,Math.abs(x),Math.abs(y))) return false; hits++;
  }
  return hits>=4;
}
(function(){
  var _am=answerMatches;
  answerMatches=function(input,answer,accept,expr){
    if(expr==='expanded'){ if(input===undefined||input===null||String(input).trim()==='') return false; if(/[()\[\]]/.test(String(input))) return false; return _am.call(this,input,answer,accept,true); }
    if(expr==='calc'){ if(input===undefined||input===null||String(input).trim()==='') return false;
      if(calcEqual(input,answer)) return true; return (accept||[]).some(function(a){ return calcEqual(input,a); }); }
    return _am.apply(this,arguments); };
  var _kl=kbLayoutFor;
  kbLayoutFor=function(inp){ try{ var ts=state.tabs[activeTab], sl=SLIDES[activeTab][ts.idx], stp=sl.flat[parseInt(inp.dataset.step,10)]; if(stp.expr==='calc') return 'calc'; }catch(e){} return _kl(inp); };
  var _kp=kbPress;
  kbPress=function(k){ var m={'eˣ':'e^(','√':'√(','ln':'ln(','sin':'sin(','cos':'cos(','tan':'tan(','sec':'sec(','csc':'csc(','cot':'cot(','∛':'∛('}; if(KB.page==='calc'&&m[k]){ kbInsert(m[k]); return; } return _kp(k); };
})();


/* ================= v5: interactive plotting ================= */
var GP={};
function gpNum(s){ s=String(s).trim().replace(/[−–]/g,'-'); var m=s.match(/^(-?\d+(?:\.\d+)?)\/(\d+(?:\.\d+)?)$/); if(m) return parseFloat(m[1])/parseFloat(m[2]); var m2=s.match(/^(-?)(\d+) (\d+)\/(\d+)$/); if(m2) return (m2[1]?-1:1)*(+m2[2]+m2[3]/m2[4]); var v=parseFloat(s); return isFinite(v)&&/^-?\d*\.?\d+$/.test(s)?v:NaN; }
function gpIneq(src){ // -> {f:function(x,y), op:'<'|'<='|'>'|'>=', a,b,c} with f = lhs-rhs
  var s=String(src).replace(/≤/g,'<=').replace(/≥/g,'>=').replace(/\s+/g,'').replace(/−/g,'-');
  var m=s.match(/^(.*?)(<=|>=|<|>)(.*)$/); if(!m) return null;
  var L=calcCompile(m[1]), R=calcCompile(m[3]); if(!L||!R) return null;
  var f=function(x,y){ return L({x:x,y:y})-R({x:x,y:y}); };
  var d=f(0,0), a=f(1,0)-d, b=f(0,1)-d; return {f:f,op:m[2],a:a,b:b,c:-d,src:src};
}
function gpOpTxt(op){ return {'<':'<','<=':'≤','>':'>','>=':'≥'}[op]; }
function gpSat(I,x,y){ var v=I.f(x,y); if(I.op==='<') return v<-1e-9; if(I.op==='<=') return v<=1e-9; if(I.op==='>') return v>1e-9; return v>=-1e-9; }
function gpParseG(v){ var m=String(v||'').match(/^G:(-?[\d.]+),(-?[\d.]+);(-?[\d.]+),(-?[\d.]+);([sd]);(-?[\d.]+),(-?[\d.]+)$/); if(!m) return null;
  return {p:[[+m[1],+m[2]],[+m[3],+m[4]]], solid:m[5]==='s', sh:[+m[6],+m[7]]}; }
function gpParseN(v){ var m=String(v||'').match(/^N:([^;]+);([^;]+);([LRBO])$/); if(!m) return null;
  var vs=m[1].split(',').map(gpNum), cs=m[2].split(','); if(vs.some(isNaN)) return null; return {v:vs, c:cs.map(function(c){return c==='c';}), mode:m[3]}; }
function gpOpt(accept,pre){ var r=null; (accept||[]).forEach(function(a){ if(String(a).indexOf(pre)===0) r=String(a).slice(pre.length); }); return r; }
function gpCheckG(input,answer,accept){
  var I=gpIneq(gpOpt(accept,'INEQ:')||''), S=gpParseG(input); if(!I||!S) return false;
  var p=S.p; if(Math.abs(p[0][0]-p[1][0])<1e-9&&Math.abs(p[0][1]-p[1][1])<1e-9) return false;
  var tol=1e-7*Math.max(1,Math.abs(I.a),Math.abs(I.b),Math.abs(I.c));
  if(Math.abs(I.f(p[0][0],p[0][1]))>tol||Math.abs(I.f(p[1][0],p[1][1]))>tol) return false;
  var strict=(I.op==='<'||I.op==='>'); if(S.solid===strict) return false;
  if(Math.abs(I.f(S.sh[0],S.sh[1]))<tol) return false;
  return gpSat(I,S.sh[0],S.sh[1]);
}
function gpCheckN(input,answer){
  var S=gpParseN(input), K=gpParseN(answer); if(!S||!K) return false;
  if(S.mode!==K.mode||S.v.length!==K.v.length) return false;
  var sv=S.v.slice(), sc=S.c.slice(); if(sv.length===2&&sv[0]>sv[1]){ sv.reverse(); sc.reverse(); }
  for(var i=0;i<sv.length;i++){ if(Math.abs(sv[i]-K.v[i])>1e-6||sc[i]!==K.c[i]) return false; }
  return true;
}
function gpHumanG(v){ var S=gpParseG(v); if(!S) return v||'—'; return 'boundary through ('+S.p[0]+') and ('+S.p[1]+'), '+(S.solid?'solid':'dashed')+', shaded on the side of ('+S.sh+')'; }
function gpHumanN(v){ var S=gpParseN(v); if(!S) return v||'—'; var d=function(i){ return (S.c[i]?'closed':'open')+' dot at '+S.v[i]; };
  if(S.mode==='L') return d(0)+', shaded to the left'; if(S.mode==='R') return d(0)+', shaded to the right';
  return d(0)+' and '+d(1)+', shaded '+(S.mode==='B'?'between them':'outside them'); }
(function(){
  var _am=answerMatches;
  answerMatches=function(input,answer,accept,expr){
    if(expr==='gplot') return gpCheckG(input,answer,accept);
    if(expr==='nplot') return gpCheckN(input,answer);
    return _am.apply(this,arguments); };
  var _sat=slideAnswerText;
  slideAnswerText=function(slide,item,correctSide){
    if(slide.kind!=='blank'||!slide.flat.some(function(s){return s.expr==='gplot'||s.expr==='nplot';})) return _sat.apply(this,arguments);
    return slide.flat.map(function(step,si){ var ss=item.stepStates[si];
      return Object.keys(step.a).map(function(k){
        if(step.expr==='gplot') return correctSide ? 'the graph of '+(gpOpt(step.accept,'INEQ:')||'').replace(/<=/g,'≤').replace(/>=/g,'≥') : gpHumanG(ss.inputs[k]);
        if(step.expr==='nplot') return correctSide ? gpHumanN(step.a[k])+((gpOpt(step.accept,'INEQ:'))?' ('+gpOpt(step.accept,'INEQ:').replace(/<=/g,'≤').replace(/>=/g,'≥')+')':'') : gpHumanN(ss.inputs[k]);
        return correctSide ? step.a[k] : (ss.inputs[k] || '—'); }).join(', '); }).join('  |  ');
  };
  var _rs=renderSlide;
  renderSlide=function(){ _rs.apply(this,arguments); try{ gpEnhance(); grInitAll(); }catch(e){ console.log('gp',e); } };
})();
function gpStep(inp){ try{ var ts=state.tabs[activeTab], sl=SLIDES[activeTab][ts.idx]; return sl.flat[parseInt(inp.dataset.step,10)]; }catch(e){ return null; } }
function gpEnhance(){
  document.querySelectorAll('.blank-input').forEach(function(inp){
    var st=gpStep(inp); if(!st||(st.expr!=='gplot'&&st.expr!=='nplot')||inp.dataset.gp) return; inp.dataset.gp='1';
    inp.classList.add('gp-hidden'); inp.setAttribute('tabindex','-1'); inp.setAttribute('aria-hidden','true');
    var box=document.createElement('div'); box.className='gp-box';
    var line=inp.closest('.step-line'); (line||inp.parentNode).appendChild(box);
    var ts=state.tabs[activeTab], item=ts.items[ts.idx], ss=item.stepStates?item.stepStates[parseInt(inp.dataset.step,10)]:null;
    var done=inp.disabled, revealed=ss&&ss.status==='revealed';
    if(st.expr==='gplot') gpBuildG(box,inp,st,done,revealed); else gpBuildN(box,inp,st,done,revealed);
    var rn=line&&line.nextElementSibling; if(rn&&rn.classList.contains('reveal-note')){ var iq=gpOpt(st.accept,'INEQ:'); rn.textContent='Correct graph'+(iq?' of '+iq.replace(/<=/g,'≤').replace(/>=/g,'≥'):'')+' shown in green.'; }
  });
}
function gpKey(inp){ return (MODE||'')+'|'+activeTab+'|'+state.tabs[activeTab].idx+'|'+inp.dataset.step; }
function gpSet(inp,v){ inp.value=v; inp.dispatchEvent(new Event('input',{bubbles:true})); }
/* ---------- coordinate-plane widget ---------- */
function gpRange(st,def){ var r=gpOpt(st.accept,'R:'); if(!r) return def; var a=r.split(',').map(Number); return a.length>=2&&a.every(isFinite)?a:def; }
function gpClipHalf(poly,a,b,c,keepPos){ // keep points with s*(a x + b y - c) >= 0
  var s=keepPos?1:-1, out=[]; for(var i=0;i<poly.length;i++){ var P=poly[i], Q=poly[(i+1)%poly.length];
    var fp=s*(a*P[0]+b*P[1]-c), fq=s*(a*Q[0]+b*Q[1]-c);
    if(fp>=0) out.push(P); if((fp>=0)!==(fq>=0)){ var t=fp/(fp-fq); out.push([P[0]+t*(Q[0]-P[0]),P[1]+t*(Q[1]-P[1])]); } } return out; }
function gpBuildG(box,inp,st,done,revealed){
  var R=gpRange(st,[-8,8,-8,8]), x0=R[0],x1=R[1],y0=R[2],y1=R[3], W=320, H=Math.round(320*(y1-y0)/(x1-x0)), pad=0;
  var X=function(x){ return (x-x0)/(x1-x0)*W; }, Y=function(y){ return H-(y-y0)/(y1-y0)*H; };
  var S=gpParseG(inp.value)||{p:[],solid:true,sh:null}; if(!gpParseG(inp.value)){ if(GP[gpKey(inp)]) S=JSON.parse(JSON.stringify(GP[gpKey(inp)])); }
  var I=gpIneq(gpOpt(st.accept,'INEQ:')||'');
  box.innerHTML='<div class="gp-help">'+(done?'Your graph':'① Tap two grid points on the boundary line · ② choose Solid or Dashed · ③ tap the side to shade')+'</div>'+
    '<svg class="gp-svg" viewBox="-14 -14 '+(W+28)+' '+(H+28)+'" style="max-width:100%;touch-action:manipulation"></svg>'+
    (done?'':'<div class="gp-tools"><button type="button" data-k="s" class="gp-b">━ Solid (≤, ≥)</button><button type="button" data-k="d" class="gp-b">┅ Dashed (&lt;, &gt;)</button><button type="button" data-k="u" class="gp-b">↶ Undo</button><button type="button" data-k="c" class="gp-b">Clear</button></div>')+
    '<div class="gp-stat"></div>';
  var svg=box.querySelector('svg'), stat=box.querySelector('.gp-stat');
  function lineSeg(a,b,c){ // endpoints of a x + b y = c inside box
    var pts=[], add=function(x,y){ if(x>=x0-1e-9&&x<=x1+1e-9&&y>=y0-1e-9&&y<=y1+1e-9&&!pts.some(function(p){return Math.abs(p[0]-x)<1e-9&&Math.abs(p[1]-y)<1e-9;})) pts.push([x,y]); };
    if(Math.abs(b)>1e-12){ add(x0,(c-a*x0)/b); add(x1,(c-a*x1)/b); } if(Math.abs(a)>1e-12){ add((c-b*y0)/a,y0); add((c-b*y1)/a,y1); } return pts.slice(0,2); }
  function region(a,b,c,keepPos,fill){ var poly=gpClipHalf([[x0,y0],[x1,y0],[x1,y1],[x0,y1]],a,b,c,keepPos); if(poly.length<3) return '';
    return '<polygon points="'+poly.map(function(p){return X(p[0]).toFixed(1)+','+Y(p[1]).toFixed(1);}).join(' ')+'" style="fill:'+fill+';opacity:.28"/>'; }
  function draw(){
    var h='', i;
    for(i=Math.ceil(x0);i<=x1;i++) h+='<line x1="'+X(i)+'" y1="0" x2="'+X(i)+'" y2="'+H+'" style="stroke:var(--rule);stroke-width:'+(i===0?0:1)+'"/>';
    for(i=Math.ceil(y0);i<=y1;i++) h+='<line x1="0" y1="'+Y(i)+'" x2="'+W+'" y2="'+Y(i)+'" style="stroke:var(--rule);stroke-width:'+(i===0?0:1)+'"/>';
    if(x0<0&&x1>0) h+='<line x1="'+X(0)+'" y1="0" x2="'+X(0)+'" y2="'+H+'" style="stroke:var(--ink);stroke-width:1.6"/>';
    if(y0<0&&y1>0) h+='<line x1="0" y1="'+Y(0)+'" x2="'+W+'" y2="'+Y(0)+'" style="stroke:var(--ink);stroke-width:1.6"/>';
    var step=(x1-x0)>12?2:1; for(i=Math.ceil(x0);i<=x1;i++) if(i!==0&&i%step===0) h+='<text x="'+X(i)+'" y="'+(Y(0)+13)+'" text-anchor="middle" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(i).replace('-','−')+'</text>';
    for(i=Math.ceil(y0);i<=y1;i++) if(i!==0&&i%step===0) h+='<text x="'+(X(0)-5)+'" y="'+(Y(i)+3.5)+'" text-anchor="end" style="font:10px sans-serif;fill:var(--ink-soft)">'+String(i).replace('-','−')+'</text>';
    h+='<text x="'+(W+4)+'" y="'+(Y(0)-4)+'" style="font:italic 12px serif;fill:var(--ink)">x</text><text x="'+(X(0)+5)+'" y="-3" style="font:italic 12px serif;fill:var(--ink)">y</text>';
    if(S.p.length===2){ var P=S.p, a=P[1][1]-P[0][1], b=P[0][0]-P[1][0], c=a*P[0][0]+b*P[0][1];
      if(Math.abs(a)>1e-12||Math.abs(b)>1e-12){
        if(S.sh){ var keep=(a*S.sh[0]+b*S.sh[1]-c)>0; h+=region(a,b,c,keep,'var(--accent-text)'); }
        var sg2=lineSeg(a,b,c); if(sg2.length===2) h+='<line x1="'+X(sg2[0][0])+'" y1="'+Y(sg2[0][1])+'" x2="'+X(sg2[1][0])+'" y2="'+Y(sg2[1][1])+'" style="stroke:var(--accent-text);stroke-width:2.6;'+(S.solid?'':'stroke-dasharray:8 6')+'"/>'; } }
    if((done||revealed)&&revealed&&I){ // correct answer in green
      var keepPos=I.op==='>'||I.op==='>='; h+=region(I.a,I.b,I.c,keepPos,'var(--success)'); var sg=lineSeg(I.a,I.b,I.c);
      if(sg.length===2) h+='<line x1="'+X(sg[0][0])+'" y1="'+Y(sg[0][1])+'" x2="'+X(sg[1][0])+'" y2="'+Y(sg[1][1])+'" style="stroke:var(--success);stroke-width:3;'+((I.op==='<'||I.op==='>')?'stroke-dasharray:8 6':'')+'"/>'; }
    S.p.forEach(function(p){ h+='<circle cx="'+X(p[0])+'" cy="'+Y(p[1])+'" r="5.5" style="fill:var(--danger)"/>'; });
    if(S.sh) h+='<text x="'+X(S.sh[0])+'" y="'+(Y(S.sh[1])+5)+'" text-anchor="middle" style="font:700 15px sans-serif;fill:var(--accent-text)">✚</text>';
    h+='<rect x="0" y="0" width="'+W+'" height="'+H+'" style="fill:transparent;stroke:var(--ink-soft);stroke-width:1" class="gp-hit"/>';
    svg.innerHTML=h;
    var msg = S.p.length<2 ? 'Point '+(S.p.length+1)+' of 2: tap a grid point on the boundary line.' : (!S.sh ? 'Line: '+(S.solid?'solid':'dashed')+'. Now tap a point on the side to shade.' : 'Boundary through ('+S.p[0]+') and ('+S.p[1]+'), '+(S.solid?'solid':'dashed')+', shaded side marked ✚. Press Check.');
    if(!done) stat.textContent=msg; else stat.textContent=S.p.length===2&&S.sh?gpHumanG(inp.value):'';
  }
  function save(){ GP[gpKey(inp)]=JSON.parse(JSON.stringify(S)); if(S.p.length===2&&S.sh) gpSet(inp,'G:'+S.p[0]+';'+S.p[1]+';'+(S.solid?'s':'d')+';'+S.sh); else gpSet(inp,''); }
  if(!done){
    svg.addEventListener('click',function(e){ var r=svg.getBoundingClientRect(), vb=svg.viewBox.baseVal, sx=(e.clientX-r.left)/r.width*vb.width+vb.x, sy=(e.clientY-r.top)/r.height*vb.height+vb.y;
      var x=x0+sx/W*(x1-x0), y=y0+(H-sy)/H*(y1-y0); if(x<x0-0.3||x>x1+0.3||y<y0-0.3||y>y1+0.3) return;
      if(S.p.length<2){ var gx=Math.round(x), gy=Math.round(y); if(S.p.length===1&&S.p[0][0]===gx&&S.p[0][1]===gy) return; S.p.push([gx,gy]); S.sh=null; }
      else { S.sh=[Math.round(x*2)/2,Math.round(y*2)/2]; var a=S.p[1][1]-S.p[0][1], b=S.p[0][0]-S.p[1][0], c=a*S.p[0][0]+b*S.p[0][1]; if(Math.abs(a*S.sh[0]+b*S.sh[1]-c)<1e-9){ S.sh=[Math.round(x*4)/4,Math.round(y*4)/4]; if(Math.abs(a*S.sh[0]+b*S.sh[1]-c)<1e-9) S.sh=null; } }
      save(); draw(); });
    box.querySelectorAll('.gp-b').forEach(function(b){ b.addEventListener('click',function(){ var k=b.dataset.k;
      if(k==='s') S.solid=true; else if(k==='d') S.solid=false; else if(k==='c'){ S={p:[],solid:S.solid,sh:null}; } else if(k==='u'){ if(S.sh) S.sh=null; else S.p.pop(); }
      box.querySelectorAll('.gp-b[data-k=s],.gp-b[data-k=d]').forEach(function(x){ x.classList.toggle('on',(x.dataset.k==='s')===S.solid); });
      save(); draw(); }); });
    box.querySelectorAll('.gp-b[data-k=s],.gp-b[data-k=d]').forEach(function(x){ x.classList.toggle('on',(x.dataset.k==='s')===S.solid); });
  }
  draw();
}
/* ---------- number-line widget ---------- */
function gpBuildN(box,inp,st,done,revealed){
  var R=gpRange(st,[-8,8]), lo=R[0], hi=R[1], W=320, H=70, X=function(v){ return 14+(v-lo)/(hi-lo)*(W-28); };
  var S=gpParseN(inp.value)||{v:[],c:[],mode:''}; var draft={v:['',''],c:['c','c'],n:1,mode:''};
  if(gpParseN(inp.value)){ var T=gpParseN(inp.value); draft.n=T.v.length; draft.v=[String(T.v[0]),T.v[1]!==undefined?String(T.v[1]):'']; draft.c=[T.c[0]?'c':'o',T.c[1]?'c':'o']; draft.mode=T.mode; }
  else { if(GP[gpKey(inp)]) draft=JSON.parse(JSON.stringify(GP[gpKey(inp)])); }
  var K=gpParseN(st.a[Object.keys(st.a)[0]]);
  box.innerHTML='<div class="gp-help">'+(done?'Your number line':'Choose 1 or 2 endpoints, type each value, pick open ○ / closed ● dots and the shading')+'</div>'+
    '<svg class="gp-svg" viewBox="0 0 '+W+' '+H+'" style="max-width:100%"></svg>'+
    (done?'':'<div class="gp-tools gp-n">'+
      '<span class="gp-lab">Endpoints:</span><button type="button" class="gp-b" data-n="1">1</button><button type="button" class="gp-b" data-n="2">2</button><br>'+
      '<span class="gp-lab">A =</span><input class="gp-in" data-i="0" inputmode="decimal" placeholder="value"><button type="button" class="gp-b" data-ci="0" data-c="o">○ open</button><button type="button" class="gp-b" data-ci="0" data-c="c">● closed</button><br>'+
      '<span class="gp-row2"><span class="gp-lab">B =</span><input class="gp-in" data-i="1" inputmode="decimal" placeholder="value"><button type="button" class="gp-b" data-ci="1" data-c="o">○ open</button><button type="button" class="gp-b" data-ci="1" data-c="c">● closed</button><br></span>'+
      '<span class="gp-lab">Shade:</span><span class="gp-sh1"><button type="button" class="gp-b" data-m="L">← left</button><button type="button" class="gp-b" data-m="R">right →</button></span><span class="gp-sh2"><button type="button" class="gp-b" data-m="B">between</button><button type="button" class="gp-b" data-m="O">outside</button></span></div>')+
    '<div class="gp-stat"></div>';
  var svg=box.querySelector('svg'), stat=box.querySelector('.gp-stat');
  function seg(a,b,col,y){ return '<line x1="'+X(a)+'" y1="'+y+'" x2="'+X(b)+'" y2="'+y+'" style="stroke:'+col+';stroke-width:5;stroke-linecap:round;opacity:.85"/>'; }
  function arrowTo(v,dir,col,y){ var e=dir<0?lo:hi; return seg(v,e,col,y)+'<path d="M'+X(e)+' '+y+' l'+(dir<0?8:-8)+' -6 v12 z" style="fill:'+col+'"/>'; }
  function dot(v,closed,col,y){ return '<circle cx="'+X(v)+'" cy="'+y+'" r="6" style="fill:'+(closed?col:'var(--card)')+';stroke:'+col+';stroke-width:2.4"/>'; }
  function paint(T,col,y){ if(!T) return ''; var h='', v=T.v.slice(), c=T.c.slice(); if(v.length===2&&v[0]>v[1]){ v.reverse(); c.reverse(); }
    if(T.mode==='L') h+=arrowTo(v[0],-1,col,y); else if(T.mode==='R') h+=arrowTo(v[0],1,col,y); else if(T.mode==='B') h+=seg(v[0],v[1],col,y); else if(T.mode==='O') h+=arrowTo(v[0],-1,col,y)+arrowTo(v[1],1,col,y);
    v.forEach(function(x,i){ h+=dot(x,c[i],col,y); }); return h; }
  function cur(){ var vs=draft.v.slice(0,draft.n).map(gpNum); if(vs.some(isNaN)||!draft.mode) return null; if(draft.n===1&&'LR'.indexOf(draft.mode)<0) return null; if(draft.n===2&&'BO'.indexOf(draft.mode)<0) return null;
    return {v:vs,c:draft.c.slice(0,draft.n).map(function(x){return x==='c';}),mode:draft.mode}; }
  function draw(){
    var h='<line x1="6" y1="40" x2="'+(W-6)+'" y2="40" style="stroke:var(--ink);stroke-width:1.6"/><path d="M'+(W-6)+' 40 l-8 -5 v10z M6 40 l8 -5 v10z" style="fill:var(--ink)"/>';
    var step=(hi-lo)>16?2:1; for(var i=Math.ceil(lo);i<=hi;i++){ h+='<line x1="'+X(i)+'" y1="35" x2="'+X(i)+'" y2="45" style="stroke:var(--ink);stroke-width:1"/>'; if(i%step===0) h+='<text x="'+X(i)+'" y="60" text-anchor="middle" style="font:11px sans-serif;fill:var(--ink-soft)">'+String(i).replace('-','−')+'</text>'; }
    if(revealed&&K) h+=paint(K,'var(--success)',22);
    var T=done?gpParseN(inp.value):cur(); h+=paint(T,'var(--accent-text)',40); svg.innerHTML=h;
    if(!done){ box.querySelectorAll('.gp-b[data-n]').forEach(function(b){ b.classList.toggle('on',+b.dataset.n===draft.n); });
      box.querySelector('.gp-row2').style.display=draft.n===2?'':'none'; box.querySelector('.gp-sh1').style.display=draft.n===1?'':'none'; box.querySelector('.gp-sh2').style.display=draft.n===2?'':'none';
      box.querySelectorAll('.gp-b[data-ci]').forEach(function(b){ b.classList.toggle('on',draft.c[+b.dataset.ci]===b.dataset.c); });
      box.querySelectorAll('.gp-b[data-m]').forEach(function(b){ b.classList.toggle('on',draft.mode===b.dataset.m); });
      stat.textContent = T ? gpHumanN('N:'+T.v.join(',')+';'+T.c.map(function(x){return x?'c':'o';}).join(',')+';'+T.mode)+'. Press Check.' : 'Fill in the endpoint value(s) and choose the shading.'; }
    else stat.textContent = T?gpHumanN(inp.value):'';
  }
  function save(){ GP[gpKey(inp)]=JSON.parse(JSON.stringify(draft)); var T=cur(); gpSet(inp, T? 'N:'+draft.v.slice(0,draft.n).map(function(s){return String(s).trim().replace(/[−–]/g,'-');}).join(',')+';'+draft.c.slice(0,draft.n).join(',')+';'+draft.mode : ''); }
  if(!done){
    box.querySelectorAll('.gp-in').forEach(function(f){ f.value=draft.v[+f.dataset.i]||''; f.addEventListener('input',function(){ draft.v[+f.dataset.i]=f.value; save(); draw(); }); });
    box.querySelectorAll('.gp-b').forEach(function(b){ b.addEventListener('click',function(){
      if(b.dataset.n){ draft.n=+b.dataset.n; draft.mode=''; } if(b.dataset.ci) draft.c[+b.dataset.ci]=b.dataset.c; if(b.dataset.m) draft.mode=b.dataset.m; save(); draw(); }); });
  }
  draw();
}
/* ---------- inequality grapher (explore tool) ---------- */
function grInitAll(root){ (root||document).querySelectorAll('.ineq-grapher:not([data-ok])').forEach(grInit); }
function grInit(el){
  el.dataset.ok='1'; var init=el.dataset.init||'y >= 2x - 1; x + y < 6';
  el.innerHTML='<div class="gr-head">📈 Inequality grapher</div><div class="gr-row"><input class="gr-in" value="'+esc(init)+'" aria-label="inequalities"><button type="button" class="gp-b gr-go">Plot</button></div>'+
    '<div class="gr-hint">Type one or more inequalities in x and y, separated by ; (e.g. 2x + 3y ≤ 6; x ≥ 0; y ≥ 0). The region that satisfies all of them is shaded; solid lines for ≤ ≥, dashed for &lt; &gt;.</div>'+
    '<canvas class="gr-cv" width="640" height="640"></canvas><div class="gr-msg"></div>';
  var cv=el.querySelector('canvas'), inp=el.querySelector('.gr-in'), msg=el.querySelector('.gr-msg');
  function plot(){
    var ctx=cv.getContext('2d'), W=cv.width, H=cv.height, x0=-10,x1=10,y0=-10,y1=10, cs=getComputedStyle(document.documentElement);
    var ink=cs.getPropertyValue('--ink').trim()||'#222', rule=cs.getPropertyValue('--rule').trim()||'#ddd', acc=cs.getPropertyValue('--accent-text').trim()||'#1F3B6B', card=cs.getPropertyValue('--card').trim()||'#fff';
    var parts=inp.value.split(/[;,]/).map(function(s){return s.trim();}).filter(Boolean), Is=[];
    for(var i=0;i<parts.length;i++){ var I=gpIneq(parts[i]); if(!I){ msg.textContent='Could not read “'+parts[i]+'”. Use x, y, numbers, + − × /, ^ and one of < > ≤ ≥ (or <= >=).'; return; } Is.push(I); }
    msg.textContent=Is.length?'Shaded: points satisfying '+parts.map(function(p){return p.replace(/<=/g,'≤').replace(/>=/g,'≥');}).join(' and ')+'.':'';
    var X=function(x){return (x-x0)/(x1-x0)*W;}, Y=function(y){return H-(y-y0)/(y1-y0)*H;};
    ctx.fillStyle=card; ctx.fillRect(0,0,W,H);
    var cell=4; ctx.fillStyle=acc; ctx.globalAlpha=0.28;
    for(var px=0;px<W;px+=cell) for(var py=0;py<H;py+=cell){ var x=x0+(px+cell/2)/W*(x1-x0), y=y1-(py+cell/2)/H*(y1-y0); if(Is.length&&Is.every(function(I){return gpSat(I,x,y);})) ctx.fillRect(px,py,cell,cell); }
    ctx.globalAlpha=1; ctx.strokeStyle=rule; ctx.lineWidth=1;
    for(var g=x0;g<=x1;g++){ ctx.beginPath(); ctx.moveTo(X(g),0); ctx.lineTo(X(g),H); ctx.stroke(); ctx.beginPath(); ctx.moveTo(0,Y(g)); ctx.lineTo(W,Y(g)); ctx.stroke(); }
    ctx.strokeStyle=ink; ctx.lineWidth=2; ctx.beginPath(); ctx.moveTo(X(0),0); ctx.lineTo(X(0),H); ctx.moveTo(0,Y(0)); ctx.lineTo(W,Y(0)); ctx.stroke();
    ctx.fillStyle=ink; ctx.font='20px sans-serif'; ctx.textAlign='center'; for(g=x0+2;g<=x1-1;g+=2){ if(g) { ctx.fillText(String(g),X(g),Y(0)+22); ctx.fillText(String(g),X(0)-16,Y(g)+7); } }
    Is.forEach(function(I){ // boundary f = 0 by sampling sign changes
      var strict=(I.op==='<'||I.op==='>'), n=320; ctx.fillStyle=acc;
      for(var i=0;i<n;i++) for(var j=0;j<n;j++){ var xa=x0+i/n*(x1-x0), ya=y0+j/n*(y1-y0), d=(x1-x0)/n;
        var f00=I.f(xa,ya), f10=I.f(xa+d,ya), f01=I.f(xa,ya+d);
        if((f00>0)!==(f10>0)||(f00>0)!==(f01>0)||Math.abs(f00)<1e-12){ if(strict&&((i+j)%14>6)) continue; ctx.fillRect(X(xa)-1.6,Y(ya)-1.6,3.2,3.2); } } });
  }
  el.querySelector('.gr-go').addEventListener('click',plot); inp.addEventListener('keydown',function(e){ if(e.key==='Enter') plot(); });
  plot();
}




CRIT_COL.E='#C0392B';CRIT_COL.F='#16A34A';CRIT_COL.G='#D97706';CRIT_COL.H='#DB2777';
(function(){ var _am=answerMatches; answerMatches=function(i,k,a,m){ if(typeof i==='string'){ i=i.replace(/^\s*\$\s*/,'').replace(/[−–—]/g,'-').replace(/(^|[^0-9a-zA-Z])\.(?=\d)/g,'$10.'); if(String(k).indexOf('°')<0) i=i.replace(/°/g,''); if((m===true||m==='calc') && !/x/i.test(String(k))) i=i.replace(/(\d|\)|[a-wyzA-WYZ])\s*[xX]\s*(?=[a-zA-Z0-9(])/g,'$1*'); if(!/C/.test(String(k))) i=i.replace(/\+\s*C\s*$/,''); } return _am.call(this,i,k,a,m); }; })();
window.__chk=function(i,k,a,m){ return answerMatches(i,k,a,m); };
var TIMED={"s6": 900, "s7": 900, "s8": 900, "s9": 900};

/* ================= vivid: objective colours ================= */
var VPAL=['#7C3AED','#0EA5E9','#10B981','#F59E0B','#EF4444','#EC4899','#14B8A6','#6366F1','#84CC16','#F97316'];
var VPAL2=['#A78BFA','#38BDF8','#34D399','#FBBF24','#F87171','#F472B6','#2DD4BF','#818CF8','#A3E635','#FB923C'];
function vLO(label){ var m=String(label||'').match(/\d+\.\d+[a-z]?/); return m?m[0]:null; }
var VCODES=[]; TAB_DEFS.forEach(function(t){ var c=vLO(t.label); if(c&&VCODES.indexOf(c)<0) VCODES.push(c); });
function vIdx(tabId){ if(tabId==='theory') return 0; if(tabId==='report') return 7; var t=TAB_DEFS.find(function(x){return x.id===tabId;}); var c=t&&vLO(t.label); var i=c?VCODES.indexOf(c):TAB_DEFS.indexOf(t); return ((i<0?0:i)%VPAL.length+VPAL.length)%VPAL.length; }
function vApply(){ var i=vIdx(activeTab), r=document.documentElement.style; r.setProperty('--tc',VPAL[i]); r.setProperty('--tc2',VPAL2[i]); r.setProperty('--tcs',VPAL[i]+'1A');
  document.querySelectorAll('#tabbar .tab-btn').forEach(function(b){ var j=vIdx(b.dataset.tab); b.style.setProperty('--tcb',VPAL[j]); b.style.setProperty('--tcbs',VPAL[j]+'22'); }); }
function vNotes(root){ root.querySelectorAll('section.note[data-lo]').forEach(function(n){ var j=VCODES.indexOf(n.dataset.lo); if(j<0) return; n.style.setProperty('--nc',VPAL[j%VPAL.length]); });
  root.querySelectorAll('.lo-chip[data-lo]').forEach(function(n){ var j=VCODES.indexOf(n.dataset.lo); n.style.background=VPAL[(j<0?0:j)%VPAL.length]; }); }

/* ================= vivid: timed objective tests ================= */
var TMR={iv:null};
function tmFmt(s){ s=Math.max(0,Math.ceil(s)); return Math.floor(s/60)+':'+String(s%60).padStart(2,'0'); }
function tmLeft(ts){ return TIMED[activeTab]-(Date.now()-ts.tmStart)/1000; }
function tmStop(){ if(TMR.iv){ clearInterval(TMR.iv); TMR.iv=null; } }
function tmFinish(ts,auto){ tmStop(); ts.tmDone=true; ts.tmUsed=Math.min(TIMED[activeTab],Math.round((Date.now()-ts.tmStart)/1000)); ts.tmAuto=!!auto; ts.idx=SLIDES[activeTab].length-1; renderQuizResults(); if(auto) try{ showToast('⏰ Time is up! Your test has been submitted.'); }catch(e){} }
function tmTick(){ try{ if(MODE!=='quiz'||!TIMED[activeTab]) { tmStop(); return; } var ts=state.tabs[activeTab]; if(!ts.tmStart||ts.tmDone){ tmStop(); return; }
  var left=tmLeft(ts), bar=document.querySelector('#wrap .tm-bar'); if(left<=0){ tmFinish(ts,true); return; }
  if(bar){ bar.querySelector('.tm-t').textContent=tmFmt(left); bar.querySelector('.tm-fill').style.width=Math.max(0,left/TIMED[activeTab]*100)+'%'; bar.classList.toggle('low',left<=60); } }catch(e){} }
function tmReset(ts){ ts.items=SLIDES[activeTab].map(function(sl){ return blankItem(sl); }); ts.idx=0; ts.maxReached=0; delete ts.tmStart; delete ts.tmDone; delete ts.tmUsed; delete ts.tmAuto; ts.recorded=false; }
function tmStartCard(ts){ var n=SLIDES[activeTab].length, T=TIMED[activeTab], t=TAB_DEFS.find(function(x){return x.id===activeTab;});
  document.getElementById('spLabel').textContent=t.label+' · Timed test'; document.getElementById('secSub').textContent=t.label+' — '+t.sub; document.getElementById('spFill').style.width='0%';
  document.getElementById('wrap').innerHTML='<div class="qcard tm-start"><div class="big">⏱️</div><h2>Timed test</h2><div style="font-size:18px;font-weight:700">'+esc(t.label)+'</div>'+
   '<div class="tm-facts"><span>📝 '+n+' questions</span><span>⏳ Time limit '+tmFmt(T)+'</span><span>🎯 one try each</span></div>'+
   '<p class="tm-note">The clock starts when you press Start and keeps running even if you leave this tab. When the time is up, your answers are submitted automatically. Unanswered questions count as not attempted.</p>'+
   '<button class="btn btn-primary" id="tmGo" style="font-size:19px;padding:12px 26px">▶ Start the test</button></div>';
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('tmGo').addEventListener('click',function(){ ts.tmStart=Date.now(); saveState(); renderSlide(); }); }
function tmDoneCard(ts){ var t=TAB_DEFS.find(function(x){return x.id===activeTab;}), n=SLIDES[activeTab].length, c=0;
  for(var i=0;i<n;i++) if(isSlideCorrect(activeTab,i)) c++;
  document.getElementById('wrap').innerHTML='<div class="qcard tm-start"><div class="big">'+(c/n>=0.8?'🏆':c/n>=0.5?'👍':'💪')+'</div><h2>Test finished</h2><div style="font-size:18px;font-weight:700">'+esc(t.label)+'</div>'+
   '<div class="tm-facts"><span>✅ '+c+' / '+n+' correct</span><span>⏱ '+tmFmt(ts.tmUsed||0)+' used of '+tmFmt(TIMED[activeTab])+'</span></div>'+
   '<div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap"><button class="btn" id="tmRev">See answers</button><button class="btn btn-primary" id="tmAgain">↻ Retake the test</button></div></div>';
  document.getElementById('navbarInner').innerHTML='';
  document.getElementById('tmRev').addEventListener('click',function(){ TMR.review=true; renderQuizResults(); TMR.review=false; });
  document.getElementById('tmAgain').addEventListener('click',function(){ tmReset(ts); saveState(); renderSlide(); }); }
(function(){
  var _ar=addRecord; addRecord=function(){ if(TMR.review) return; return _ar.apply(this,arguments); };
  var _rq=renderQuizResults; renderQuizResults=function(){ var ts=state&&state.tabs[activeTab];
    if(MODE==='quiz'&&TIMED[activeTab]&&ts&&ts.tmStart&&!ts.tmDone){ tmStop(); ts.tmDone=true; ts.tmUsed=Math.min(TIMED[activeTab],Math.round((Date.now()-ts.tmStart)/1000)); }
    _rq.apply(this,arguments);
    try{ if(MODE==='quiz'&&TIMED[activeTab]&&ts&&ts.tmDone){ var d=document.querySelector('#wrap .done-card'); if(d){ var p=document.createElement('div'); p.style.textAlign='center';
      p.innerHTML='<span class="tm-used">'+(ts.tmAuto?'⏰ Time ran out · ':'⏱ ')+tmFmt(ts.tmUsed||0)+' used of '+tmFmt(TIMED[activeTab])+'</span>'; d.insertBefore(p,d.children[1]||null);
      var rb=document.getElementById('btnReview'); if(rb){ rb.textContent='↻ Retake the test'; var nb=rb.cloneNode(true); rb.parentNode.replaceChild(nb,rb); nb.addEventListener('click',function(){ tmReset(ts); saveState(); renderSlide(); }); } } } }catch(e){}
    saveState(); };
  var _rs=renderSlide; renderSlide=function(){
    var tt=(typeof TIMED!=='undefined')&&TIMED[activeTab]&&activeTab!=='theory'&&activeTab!=='report';
    if(tt&&MODE==='quiz'&&state&&state.tabs[activeTab]){ var ts=state.tabs[activeTab];
      if(ts.tmDone){ vApply(); buildTabbarSafe(); tmDoneCard(ts); return; }
      if(!ts.tmStart){ vApply(); tmStartCard(ts); return; }
      if(tmLeft(ts)<=0){ vApply(); tmFinish(ts,true); return; }
      var r=_rs.apply(this,arguments); var w=document.getElementById('wrap'); var bar=document.createElement('div'); bar.className='tm-bar';
      bar.innerHTML='<span class="tm-ic">⏱️</span><span class="tm-t">'+tmFmt(tmLeft(ts))+'</span><div class="tm-track"><div class="tm-fill" style="width:'+(tmLeft(ts)/TIMED[activeTab]*100)+'%"></div></div>';
      w.insertBefore(bar,w.firstChild); if(!TMR.iv) TMR.iv=setInterval(tmTick,1000); tmTick(); vApply(); return r; }
    var r2=_rs.apply(this,arguments);
    try{ if(tt&&MODE==='learning'){ var w2=document.getElementById('wrap'); if(w2&&!w2.querySelector('.tm-learn')){ var b=document.createElement('div'); b.className='tm-learn';
        b.innerHTML='<span>⏱️ <b>Timed test.</b> In Learning mode you can practise these questions untimed. Switch to <b>Quiz mode</b> to take the test against the clock ('+tmFmt(TIMED[activeTab])+').</span><button class="btn btn-primary" id="tmSw">Take the timed test</button>';
        w2.insertBefore(b,w2.firstChild); document.getElementById('tmSw').addEventListener('click',function(){ document.getElementById('modePill').click(); }); } }
      if(activeTab==='theory'){ var w3=document.getElementById('wrap'); vNotes(w3); vWidgets(w3); } }catch(e){ console.log('vivid',e); }
    vApply(); return r2; };
})();
function buildTabbarSafe(){ try{ buildTabbar(); }catch(e){} }

/* ================= vivid: theory widgets ================= */
function vPow(b,e){ var v=1; for(var i=0;i<e;i++) v*=b; return v; }
function vNum(v){ return (v<0?'−':'')+Math.abs(v).toLocaleString('en-US'); }
function vWidgets(root){
  root.querySelectorAll('.xw:not([data-on])').forEach(function(w){ w.dataset.on='1'; var k=w.dataset.w; try{ ({power:wPower,law:wLaw,ten:wTen,sci:wSci})[k](w); }catch(e){ console.log('widget',k,e); } });
  root.querySelectorAll('.vid:not([data-on])').forEach(function(v){ v.dataset.on='1'; var id=v.dataset.id; if(!id) return;
    v.innerHTML='<div style="text-align:center"><span class="vid-tag">▶ Concept video</span></div><button class="vid-btn" type="button" aria-label="Play video: '+esc(v.dataset.t||'')+'" style="background-image:url(https://i.ytimg.com/vi/'+id+'/hqdefault.jpg)"></button>'+
      '<div class="vid-cap"><span><b>'+esc(v.dataset.t||'')+'</b>'+(v.dataset.c?' · '+esc(v.dataset.c):'')+'</span><a href="https://www.youtube.com/watch?v='+id+'" target="_blank" rel="noopener">Watch on YouTube ↗</a></div>';
    v.querySelector('.vid-btn').addEventListener('click',function(){ var f=document.createElement('iframe'); f.src='https://www.youtube-nocookie.com/embed/'+id+'?autoplay=1&rel=0'; f.allow='autoplay; encrypted-media; picture-in-picture; fullscreen'; f.allowFullscreen=true; f.title=v.dataset.t||'Concept video'; this.replaceWith(f); }); });
  root.querySelectorAll('.flipc:not([data-on])').forEach(function(c){ c.dataset.on='1'; c.setAttribute('role','button'); c.tabIndex=0; var t=function(){ c.classList.toggle('on'); }; c.addEventListener('click',t); c.addEventListener('keydown',function(e){ if(e.key==='Enter'||e.key===' '){ e.preventDefault(); t(); } }); });
}
function wPower(w){ var b=parseInt(w.dataset.base||'2',10), e=parseInt(w.dataset.exp||'3',10), par=b<0;
  w.innerHTML='<div class="xw-h">🔍 Power explorer</div><div class="xw-row"><label>Base <input type="range" min="-6" max="10" value="'+b+'" data-k="b"><b data-v="b"></b></label><label>Exponent <input type="range" min="0" max="8" value="'+e+'" data-k="e"><b data-v="e"></b></label>'+
    '<label><input type="checkbox" data-k="p" '+(par?'checked':'')+'> brackets round a negative base</label></div><div class="xw-big" data-o="x"></div><div class="xw-out" data-o="y"></div>';
  function up(){ b=+w.querySelector('[data-k=b]').value; e=+w.querySelector('[data-k=e]').value; par=w.querySelector('[data-k=p]').checked; w.querySelector('[data-v=b]').textContent=b<0?'−'+(-b):b; w.querySelector('[data-v=e]').textContent=e;
    var sup='<sup>'+e+'</sup>', B=b<0?'−'+(-b):String(b), expr, rep, val;
    if(b<0&&!par){ expr='−'+(-b)+sup; rep=e===0?'−(1)':'−('+Array(e).fill(-b).join(' · ')+')'; val=-vPow(-b,e); }
    else { expr=(b<0?'('+B+')':B)+sup; rep=e===0?'1 (any non-zero number to the power 0 is 1)':Array(e).fill(b<0?'('+B+')':B).join(' · '); val=vPow(b,e); }
    if(b===0&&e===0){ w.querySelector('[data-o=x]').innerHTML='0<sup>0</sup>'; w.querySelector('[data-o=y]').innerHTML='0<sup>0</sup> is <b>undefined</b> — choose another base.'; return; }
    w.querySelector('[data-o=x]').innerHTML=expr+' = '+vNum(val);
    var note=(b<0&&par&&e>0)?(e%2?'An <b>odd</b> number of negative factors → the answer is <b>negative</b>.':'An <b>even</b> number of negative factors → the answer is <b>positive</b>.'):((b<0&&!par)?'Without brackets the exponent applies only to '+(-b)+', then the minus sign is applied: −'+(-b)+sup+' = −('+(-b)+sup+').':'');
    w.querySelector('[data-o=y]').innerHTML='<b>Repeated multiplication:</b> '+rep+'<br><b>Base</b> '+(b<0&&par?'('+B+')':(b<0?(-b):B))+' · <b>Exponent</b> '+e+(note?'<br>'+note:''); }
  w.querySelectorAll('input').forEach(function(i){ i.addEventListener('input',up); }); up(); }
function wLaw(w){ var law=w.dataset.law||'product', m=3, n=2, A='a';
  var title={product:'Product of powers: a<sup>m</sup> · a<sup>n</sup> = a<sup>m+n</sup>',power:'Power of a power: (a<sup>m</sup>)<sup>n</sup> = a<sup>mn</sup>',quotient:'Quotient of powers: a<sup>m</sup> ÷ a<sup>n</sup> = a<sup>m−n</sup>',prodpow:'Power of a product: (ab)<sup>m</sup> = a<sup>m</sup>b<sup>m</sup>'}[law];
  w.innerHTML='<div class="xw-h">🧩 '+title+'</div><div class="xw-row"><label>m <input type="range" min="1" max="'+(law==='power'?4:6)+'" value="3" data-k="m"><b data-v="m"></b></label>'+(law==='prodpow'?'':'<label>n <input type="range" min="1" max="'+(law==='power'?4:6)+'" value="2" data-k="n"><b data-v="n"></b></label>')+'</div><div class="xw-out" data-o="c"></div><div class="xw-big" data-o="r"></div>';
  function ch(t,c,x){ return '<span class="chip '+c+(x?' x':'')+'">'+t+'</span>'; }
  function up(){ m=+w.querySelector('[data-k=m]').value; var ni=w.querySelector('[data-k=n]'); n=ni?+ni.value:1; w.querySelector('[data-v=m]').textContent=m; if(ni) w.querySelector('[data-v=n]').textContent=n; var h='',r='';
    if(law==='product'){ h='<div><b>a<sup>'+m+'</sup></b> '+Array(m).fill(ch(A,'c1')).join('')+'</div><div><b>a<sup>'+n+'</sup></b> '+Array(n).fill(ch(A,'c2')).join('')+'</div><div>Altogether: '+Array(m).fill(ch(A,'c1')).join('')+Array(n).fill(ch(A,'c2')).join('')+' → '+(m+n)+' factors of a</div>'; r='a<sup>'+m+'</sup> · a<sup>'+n+'</sup> = a<sup>'+m+' + '+n+'</sup> = a<sup>'+(m+n)+'</sup>'; }
    if(law==='power'){ for(var i=0;i<n;i++) h+='<span class="grp">'+Array(m).fill(ch(A,['c1','c2','c3','c4'][i%4])).join('')+'</span>'; h='<div>'+n+' groups of a<sup>'+m+'</sup>:</div><div>'+h+'</div><div>'+n+' × '+m+' = '+(m*n)+' factors of a</div>'; r='(a<sup>'+m+'</sup>)<sup>'+n+'</sup> = a<sup>'+m+' · '+n+'</sup> = a<sup>'+(m*n)+'</sup>'; }
    if(law==='quotient'){ var k=Math.min(m,n); var top='',bot=''; for(var j=0;j<m;j++) top+=ch(A,'c1',j<k); for(var q=0;q<n;q++) bot+=ch(A,'c2',q<k);
      h='<div style="display:inline-block;text-align:center"><div>'+top+'</div><div style="border-top:3px solid var(--ink);margin:2px 0"></div><div>'+bot+'</div></div><div>'+k+' pair'+(k>1?'s':'')+' cancel (a ÷ a = 1).</div>';
      r=m>=n?'a<sup>'+m+'</sup> ÷ a<sup>'+n+'</sup> = a<sup>'+m+' − '+n+'</sup> = a<sup>'+(m-n)+'</sup>'+(m===n?' = 1':''):'a<sup>'+m+'</sup> ÷ a<sup>'+n+'</sup> = a<sup>'+(m-n)+'</sup> (a negative exponent — see Section 10.4)'; }
    if(law==='prodpow'){ var g=''; for(var p=0;p<m;p++) g+='<span class="grp">'+ch('a','c1')+ch('b','c2')+'</span>'; h='<div>(ab)<sup>'+m+'</sup> = '+m+' groups of ab:</div><div>'+g+'</div><div>Regroup: '+Array(m).fill(ch('a','c1')).join('')+' · '+Array(m).fill(ch('b','c2')).join('')+'</div>'; r='(ab)<sup>'+m+'</sup> = a<sup>'+m+'</sup>b<sup>'+m+'</sup>'; }
    w.querySelector('[data-o=c]').innerHTML=h; w.querySelector('[data-o=r]').innerHTML=r; }
  w.querySelectorAll('input').forEach(function(i){ i.addEventListener('input',up); }); up(); }
function vTenStr(n){ if(n>=0) return '1'+'0'.repeat(n); return '0.'+'0'.repeat(-n-1)+'1'; }
function vGroup(s){ var p=s.split('.'); p[0]=p[0].replace(/\B(?=(\d{3})+(?!\d))/g,','); return p.join('.'); }
function wTen(w){ var e=parseInt(w.dataset.exp||'3',10); var NAMES={'-6':'one millionth','-5':'one hundred-thousandth','-4':'one ten-thousandth','-3':'one thousandth','-2':'one hundredth','-1':'one tenth','0':'one','1':'ten','2':'one hundred','3':'one thousand','4':'ten thousand','5':'one hundred thousand','6':'one million','7':'ten million','8':'one hundred million','9':'one billion'};
  w.innerHTML='<div class="xw-h">🪜 Powers of ten ladder</div><div class="xw-row"><label>Exponent <input type="range" min="-6" max="9" value="'+e+'" data-k="e"><b data-v="e"></b></label></div><div class="xw-big" data-o="x"></div><div class="xw-out" data-o="y"></div><div class="tenrow" data-o="z"></div>';
  function up(){ e=+w.querySelector('[data-k=e]').value; w.querySelector('[data-v=e]').textContent=e<0?'−'+(-e):e;
    w.querySelector('[data-o=x]').innerHTML='10<sup>'+(e<0?'−'+(-e):e)+'</sup> = '+vGroup(vTenStr(e));
    w.querySelector('[data-o=y]').innerHTML='<b>'+(NAMES[String(e)]||'')+'</b> · '+(e>0?'1 followed by '+e+' zero'+(e>1?'s':''):(e===0?'any non-zero number to the power 0 is 1':'10<sup>−'+(-e)+'</sup> = 1 ÷ 10<sup>'+(-e)+'</sup>, so the decimal point moves '+(-e)+' place'+(e<-1?'s':'')+' left'));
    var z=''; for(var k=9;k>=-6;k--) z+='<span class="'+(k===e?'on':'')+'" title="10^'+k+'">'+(k<0?'−'+(-k):k)+'</span>'; w.querySelector('[data-o=z]').innerHTML='<span style="background:none">exp:</span>'+z; }
  w.querySelector('input').addEventListener('input',up); up(); }
function wSci(w){
  w.innerHTML='<div class="xw-h">↔️ Move the decimal point</div><div class="xw-row"><label>Number <input type="text" inputmode="decimal" value="'+(w.dataset.num||'45600')+'" data-k="n" style="width:150px;font-size:18px;padding:6px 8px;border-radius:10px;border:2px solid var(--rule)"></label>'+
    '<button class="xw-b" data-a="L" type="button">← point left</button><button class="xw-b" data-a="R" type="button">point right →</button><button class="xw-b" data-a="S" type="button">Show me</button></div><div class="xw-big" data-o="x"></div><div class="xw-out" data-o="y"></div>';
  var sd='', e0=0, p=0;
  function parse(){ var s=String(w.querySelector('[data-k=n]').value).replace(/[,\s]/g,''); if(!/^\d*\.?\d+$|^\d+\.$/.test(s)) return false; var ip=s.split('.')[0]||'', fp=s.split('.')[1]||''; var all=(ip+fp).replace(/^0+/,''); if(!all) return false;
    var lead=(ip+fp).length-all.length; var t=all.replace(/0+$/,''); var trail=all.length-t.length; sd=t; e0=trail-fp.length; /* value = int(sd) * 10^e0 */ p=sd.length+e0; return true; }
  function mant(){ var L=sd.length; if(p<=0) return '0.'+'0'.repeat(-p)+sd; if(p>=L) return sd+'0'.repeat(p-L); return sd.slice(0,p)+'.'+sd.slice(p); }
  function up(){ var k=sd.length+e0-p; var m=mant(); var mv=parseFloat(m); var ok=mv>=1&&mv<10;
    w.querySelector('[data-o=x]').innerHTML=vGroup(m)+(k?' × 10<sup>'+(k<0?'−'+(-k):k)+'</sup>':'');
    w.querySelector('[data-o=y]').innerHTML=(k===0?'This is the number in standard form. Move the point until the first factor is at least 1 and less than 10.':'You moved the point '+Math.abs(k)+' place'+(Math.abs(k)>1?'s':'')+' '+(k>0?'left, so the exponent is +'+k:'right, so the exponent is −'+(-k))+'. The value has not changed.')+
      '<br><span class="sci-ok '+(ok?'y':'n')+'">'+(ok?'✅ Scientific notation: 1 ≤ '+m+' < 10':'Not yet scientific notation: the first factor must be ≥ 1 and < 10')+'</span>'; }
  function reset(){ if(parse()) up(); else { w.querySelector('[data-o=x]').textContent='—'; w.querySelector('[data-o=y]').textContent='Type a positive number such as 45600 or 0.00072.'; } }
  w.querySelector('[data-k=n]').addEventListener('input',reset);
  w.querySelector('[data-a=L]').addEventListener('click',function(){ if(!sd) return; p--; up(); });
  w.querySelector('[data-a=R]').addEventListener('click',function(){ if(!sd) return; p++; up(); });
  w.querySelector('[data-a=S]').addEventListener('click',function(){ if(!sd) return; p=1; up(); });
  reset(); }
(function(){ var _bt=buildTabbar; buildTabbar=function(){ var r=_bt.apply(this,arguments); try{ vApply(); }catch(e){} return r; }; })();

renderLogin();
})();
</script>
</body>
</html>
