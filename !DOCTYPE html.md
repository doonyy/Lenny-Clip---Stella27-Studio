#   
  
<!DOCTYPE html>  
  
<html lang="fr">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>LENNY — Direction Artistique</title>  
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Mono:wght@300;400&display=swap" rel="stylesheet">  
<style>  
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}  
/* supprime TOUS les effets de tap/focus */  
*{  
  -webkit-tap-highlight-color:transparent!important;  
  -webkit-touch-callout:none;  
  outline:none!important  
}  
  
:root{  
–black:#080806;  
–gold:#c8982a;  
–cream:#f2ead8;  
–muted:#4a4540;  
–muted-l:#7a7060;  
}  
  
html{-webkit-tap-highlight-color:transparent!important}  
html,body{width:100%;height:100%;background:var(–black);color:var(–cream);font-family:‘Cormorant Garamond’,serif;overflow:hidden;cursor:none}  
  
/* cursor */  
.cursor{position:fixed;width:10px;height:10px;background:var(–gold);border-radius:50%;pointer-events:none;z-index:9999;transform:translate(-50%,-50%);transition:width .2s,height .2s;mix-blend-mode:difference}  
.cursor.big{width:32px;height:32px}  
  
/* grain */  
body::before{content:’’;position:fixed;inset:0;background-image:url(“data:image/svg+xml,%3Csvg viewBox=‘0 0 256 256’ xmlns=‘http://www.w3.org/2000/svg’%3E%3Cfilter id=‘n’%3E%3CfeTurbulence type=‘fractalNoise’ baseFrequency=‘0.9’ numOctaves=‘4’ stitchTiles=‘stitch’/%3E%3C/filter%3E%3Crect width=‘100%25’ height=‘100%25’ filter=‘url(%23n)’ opacity=‘0.08’/%3E%3C/svg%3E”);pointer-events:none;z-index:1000;opacity:.35}  
body::after{content:’’;position:fixed;inset:0;background:radial-gradient(ellipse at center,transparent 45%,rgba(0,0,0,.72) 100%);pointer-events:none;z-index:999}  
  
/* –– slides –– */  
.slides{width:100%;height:100%;position:relative}  
  
.slide{  
position:absolute;inset:0;  
display:flex;align-items:center;justify-content:center;  
padding:80px 90px 108px;  
opacity:0;pointer-events:none;  
/* pas de transition par défaut — gérée dynamiquement */  
transition:opacity .5s cubic-bezier(.4,0,.2,1), transform .5s cubic-bezier(.4,0,.2,1);  
}  
.slide.active{opacity:1;pointer-events:all;transform:translateX(0)!important}  
  
/* entrée depuis la droite (navigation SUIVANT) */  
.slide.enter-right{transform:translateX(40px)}  
/* entrée depuis la gauche (navigation PRÉCÉDENT) */  
.slide.enter-left{transform:translateX(-40px)}  
  
/* sortie vers la gauche (navigation SUIVANT) */  
.slide.exit-left{opacity:0;transform:translateX(-40px)!important;pointer-events:none}  
/* sortie vers la droite (navigation PRÉCÉDENT) */  
.slide.exit-right{opacity:0;transform:translateX(40px)!important;pointer-events:none}  
  
/* top bar */  
.top-bar{position:fixed;top:0;left:0;right:0;padding:22px 40px;display:flex;align-items:center;justify-content:space-between;z-index:200;pointer-events:none}  
.top-logo{font-family:‘Bebas Neue’,sans-serif;font-size:15px;letter-spacing:6px;color:var(–muted)}  
.top-logo span{color:var(–gold)}  
.top-right{font-family:‘DM Mono’,monospace;font-size:9px;letter-spacing:2px;color:var(–muted)}  
  
/* nav */  
.nav{position:fixed;bottom:30px;left:50%;transform:translateX(-50%);display:flex;align-items:center;gap:18px;z-index:200}  
.nav-btn{  
width:40px;height:40px;border:1px solid var(–muted);  
background:rgba(8,8,6,.9);color:var(–cream);  
font-family:‘DM Mono’,monospace;font-size:15px;cursor:none;  
display:flex;align-items:center;justify-content:center;  
transition:border-color .25s,color .25s;backdrop-filter:blur(10px);  
-webkit-tap-highlight-color:transparent!important;  
user-select:none  
}  
.nav-btn:hover{border-color:var(–gold);color:var(–gold)}  
.nav-btn:disabled{opacity:.22;pointer-events:none}  
.progress-bar{width:170px;height:1px;background:var(–muted)}  
.progress-fill{height:100%;background:var(–gold);transition:width .5s ease;width:0%}  
.slide-counter{font-family:‘DM Mono’,monospace;font-size:10px;color:var(–muted-l);letter-spacing:3px;min-width:52px;text-align:center}  
  
/* dots */  
.dots{position:fixed;right:26px;top:50%;transform:translateY(-50%);display:flex;flex-direction:column;gap:7px;z-index:200}  
.dot{width:3px;height:3px;background:var(–muted);border-radius:2px;cursor:none;transition:background .3s,height .3s;-webkit-tap-highlight-color:transparent!important}  
.dot.active{background:var(–gold);height:13px}  
  
.kb-hint{position:fixed;bottom:34px;right:34px;font-family:‘DM Mono’,monospace;font-size:9px;color:var(–muted);letter-spacing:2px;z-index:200}  
  
/* shared */  
.section-label{font-family:‘DM Mono’,monospace;font-size:10px;letter-spacing:4px;color:var(–gold);text-transform:uppercase;margin-bottom:24px;display:flex;align-items:center;gap:14px;flex-shrink:0}  
.section-label::after{content:’’;display:block;width:34px;height:1px;background:var(–gold)}  
.big-title{font-family:‘Bebas Neue’,sans-serif;line-height:.9;color:var(–cream)}  
  
/* centre le contenu quand il tient dans l’écran (pas de scroll) */  
.slide-concept,.slide-seq,.slide-easter{margin-top:auto;margin-bottom:auto}  
.slide-cover{margin-top:auto}  
  
/* animations enfants */  
@keyframes fadeUp{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:translateY(0)}}  
@keyframes expandW{from{width:0}to{width:54px}}  
  
.slide.active .anim{animation:fadeUp .6s ease both}  
.slide.active .anim:nth-child(1){animation-delay:.04s}  
.slide.active .anim:nth-child(2){animation-delay:.13s}  
.slide.active .anim:nth-child(3){animation-delay:.22s}  
.slide.active .anim:nth-child(4){animation-delay:.31s}  
.slide.active .anim:nth-child(5){animation-delay:.40s}  
.slide.active .anim:nth-child(6){animation-delay:.49s}  
  
/* ==========================  COVER  ========================== */  
.slide-cover{flex-direction:column;align-items:flex-start;justify-content:flex-end;padding-bottom:108px}  
.cover-bg{position:absolute;inset:0;background:radial-gradient(ellipse at 78% 18%,rgba(200,152,42,.07) 0%,transparent 50%),radial-gradient(ellipse at 18% 82%,rgba(139,32,32,.09) 0%,transparent 50%);pointer-events:none}  
.cover-deco{position:absolute;right:64px;top:50%;transform:translateY(-50%);font-family:‘Bebas Neue’,sans-serif;font-size:clamp(160px,22vw,290px);color:transparent;-webkit-text-stroke:1px rgba(200,152,42,.06);user-select:none;pointer-events:none;letter-spacing:-4px;line-height:1}  
.cover-eyebrow{font-family:‘DM Mono’,monospace;font-size:10px;letter-spacing:5px;color:var(–gold);text-transform:uppercase;margin-bottom:16px;animation:fadeUp 1s ease both .15s}  
.cover-title{font-family:‘Bebas Neue’,sans-serif;font-size:clamp(90px,17vw,200px);line-height:.85;letter-spacing:-1px;animation:fadeUp 1s ease both .35s}  
.cover-title span{color:var(–gold)}  
.cover-subtitle{font-size:16px;font-style:italic;color:var(–muted-l);margin-top:20px;animation:fadeUp 1s ease both .55s}  
.cover-line{width:0;height:1px;background:var(–gold);margin-top:28px;animation:expandW 1s ease both .75s}  
.cover-credits{margin-top:13px;font-family:‘DM Mono’,monospace;font-size:10px;color:var(–muted-l);letter-spacing:2px;animation:fadeUp 1s ease both .95s}  
  
/* ==========================  CONCEPT  ========================== */  
.slide-concept{flex-direction:column;align-items:flex-start;max-width:840px;width:100%}  
.concept-body{font-size:18px;line-height:1.78;color:var(–muted-l);font-weight:300;max-width:660px;font-style:italic}  
.concept-body strong{color:var(–cream);font-style:normal;font-weight:600}  
.concept-tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:32px}  
.tag{padding:5px 11px;border:1px solid var(–muted);font-family:‘DM Mono’,monospace;font-size:9px;letter-spacing:2px;color:var(–muted-l);text-transform:uppercase}  
.tag.gold{border-color:var(–gold);color:var(–gold)}  
/* concept stats grid */  
.concept-stats{display:flex;flex-direction:column;gap:2px;margin-top:36px;width:260px}  
.cstat{border:1px solid var(–muted);padding:14px 20px;display:flex;flex-direction:row;align-items:center;gap:20px;transition:border-color .25s}  
.cstat:hover{border-color:rgba(200,152,42,.4)}  
.cstat-val{font-family:‘Bebas Neue’,sans-serif;font-size:32px;line-height:1;color:var(–cream);min-width:56px}  
.cstat-label{font-family:‘DM Mono’,monospace;font-size:9px;letter-spacing:2px;color:var(–muted-l);text-transform:uppercase}  
.cstat-gold{border-color:var(–gold)!important}  
.cstat-gold .cstat-val{color:var(–gold)}  
.cstat-gold .cstat-label{color:var(–gold)}  
  
/* ==========================  TIMELINE  ========================== */  
.slide-timeline{flex-direction:column;align-items:flex-start;width:100%;max-width:940px;}  
  
.timeline{width:100%;position:relative}  
.timeline::before{content:’’;position:absolute;left:18px;top:0;bottom:0;width:1px;background:linear-gradient(to bottom,var(–gold) 0%,var(–muted) 70%,transparent 100%)}  
.timeline-item{display:flex;align-items:flex-start;padding:11px 0 11px 54px;position:relative;border-bottom:1px solid rgba(255,255,255,.04);cursor:none;transition:background .2s}  
.timeline-item:last-child{border-bottom:none}  
.timeline-item:hover{background:rgba(200,152,42,.025)}  
.timeline-dot{position:absolute;left:10px;top:15px;width:16px;height:16px;border:1px solid var(–gold);background:var(–black);border-radius:50%;display:flex;align-items:center;justify-content:center}  
.timeline-dot::after{content:’’;width:5px;height:5px;background:var(–gold);border-radius:50%}  
.timeline-num{font-family:‘DM Mono’,monospace;font-size:9px;color:var(–gold);letter-spacing:2px;min-width:22px;margin-top:2px;margin-right:14px;flex-shrink:0}  
.timeline-body{flex:1}  
.timeline-title{font-family:‘Bebas Neue’,sans-serif;font-size:18px;color:var(–cream);letter-spacing:.5px;margin-bottom:1px}  
.timeline-desc{font-size:12px;color:var(–muted-l);font-style:italic;line-height:1.35}  
.timeline-lyric{font-family:‘DM Mono’,monospace;font-size:9px;color:var(–gold);margin-top:3px;opacity:.65}  
  
/* ==========================  SÉQUENCES  ========================== */  
.slide-seq{display:flex;align-items:flex-start;gap:52px;width:100%;max-width:1060px}  
.seq-left{flex:0 0 272px}  
.seq-divider{width:1px;align-self:stretch;background:var(–muted);flex-shrink:0}  
.seq-right{flex:1;display:flex;flex-direction:column;justify-content:center}  
.seq-number{font-family:‘Bebas Neue’,sans-serif;font-size:clamp(90px,11vw,128px);line-height:1;color:transparent;-webkit-text-stroke:1px var(–muted);user-select:none;margin-bottom:-6px}  
.seq-title{font-family:‘Bebas Neue’,sans-serif;font-size:clamp(32px,4vw,46px);line-height:1;color:var(–cream);margin-bottom:5px}  
.seq-subtitle{font-family:‘DM Mono’,monospace;font-size:9px;letter-spacing:3px;color:var(–gold);text-transform:uppercase}  
.seq-desc{font-size:16px;line-height:1.78;color:var(–muted-l);font-weight:300;margin-bottom:28px}  
.seq-desc strong{color:var(–cream);font-weight:600}  
.lyric-block{border-left:2px solid var(–gold);padding:13px 18px;background:rgba(200,152,42,.04)}  
.lyric-label{font-family:‘DM Mono’,monospace;font-size:8px;letter-spacing:3px;color:var(–gold);text-transform:uppercase;margin-bottom:9px}  
.lyric-text{font-size:17px;font-style:italic;font-weight:300;line-height:1.55;color:var(–cream)}  
  
/* ==========================  BILAN — scrollable  ========================== */  
.slide-bilan{flex-direction:column;align-items:flex-start;width:100%;max-width:960px;}  
  
.bilan-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:2px;width:100%;margin-top:26px;margin-bottom:4px}  
.bilan-card{background:rgba(255,255,255,.02);border:1px solid var(–muted);padding:24px;position:relative;overflow:hidden;transition:border-color .3s}  
.bilan-card:hover{border-color:rgba(200,152,42,.4)}  
.bilan-card::before{content:’’;position:absolute;top:0;left:0;width:2px;height:0;background:var(–gold);transition:height .4s ease}  
.bilan-card:hover::before{height:100%}  
.bilan-card-label{font-family:‘DM Mono’,monospace;font-size:9px;letter-spacing:3px;color:var(–gold);text-transform:uppercase;margin-bottom:12px}  
.bilan-card-value{font-family:‘Bebas Neue’,sans-serif;font-size:50px;line-height:1;color:var(–cream)}  
.bilan-card-unit{font-size:12px;color:var(–muted-l);margin-top:6px;font-style:italic;line-height:1.5}  
.figurants-list{margin-top:10px;display:flex;flex-direction:column;gap:3px}  
.figurant-item{font-family:‘DM Mono’,monospace;font-size:9px;color:var(–muted-l);letter-spacing:1px;padding:3px 0;border-bottom:1px solid rgba(255,255,255,.04);display:flex;align-items:center;gap:7px}  
.figurant-item::before{content:’\2014’;color:var(–gold)}  
.bilan-card-wide{grid-column:span 3}  
  
/* ==========================  DÉTAILS — scrollable  ========================== */  
.slide-easter{flex-direction:column;align-items:flex-start;width:100%;max-width:860px;}  
  
.easter-cards{display:flex;flex-wrap:wrap;gap:16px;width:100%;margin-top:28px;margin-bottom:4px}.easter-cards .easter-card{flex:1 1 220px;min-width:200px}  
.easter-card{flex:1;border:1px solid var(–muted);padding:30px;transition:border-color .3s}  
.easter-card:hover{border-color:var(–gold)}  
.easter-badge{font-family:‘DM Mono’,monospace;font-size:9px;letter-spacing:3px;color:var(–gold);border:1px solid var(–gold);display:inline-block;padding:3px 8px;margin-bottom:16px;text-transform:uppercase}  
.easter-title{font-family:‘Bebas Neue’,sans-serif;font-size:28px;color:var(–cream);margin-bottom:12px}  
.easter-body{font-size:14px;line-height:1.72;color:var(–muted-l);font-style:italic}  
.easter-body strong{color:var(–cream);font-style:normal}  
  
/* responsive */  
@media(max-width:720px){  
.slide{padding:68px 22px 100px}  
.slide-seq{flex-direction:column;gap:14px}  
.seq-left{flex:unset;width:100%}  
.seq-divider{display:none}  
.bilan-grid{grid-template-columns:1fr}  
.bilan-card-wide{grid-column:span 1}  
.easter-cards{flex-direction:column}  
}  
</style>  
  
</head>  
<body>  
  
<div class="cursor" id="cursor"></div>  
  
<div class="top-bar">  
  <div class="top-logo">LENNY<span>.</span></div>  
  <div class="top-right">DIRECTION ARTISTIQUE &mdash; 2025</div>  
</div>  
  
<div class="slides" id="slides">  
  
<!-- 00 COVER -->  
  
<div class="slide slide-cover">  
  <div class="cover-bg"></div>  
  <div class="cover-deco">RH</div>  
  <div class="cover-eyebrow">Direction Artistique</div>  
  <div class="cover-title">LEN<span>NY</span></div>  
  <div class="cover-subtitle">&#171;&thinsp;J&rsquo;d&eacute;barque sur la prod bitch le temps s&rsquo;arr&ecirc;te&thinsp;&#187;</div>  
  <div class="cover-line"></div>  
  <div class="cover-credits">R&eacute;alisateur, <span style="color:var(--gold)">Harold</span>&ensp;&middot;&ensp;Clip Officiel</div>  
</div>  
  
<!-- 01 CONCEPT -->  
  
<div class="slide">  
  <div class="slide-concept">  
    <div class="section-label anim">R&eacute;sum&eacute; du Concept</div>  
    <div class="big-title anim" style="font-size:clamp(46px,8vw,90px);margin-bottom:26px;">L&rsquo;HOMME<br>QUI NE PEUT<br>&Ecirc;TRE TOUCH&Eacute;</div>  
    <div class="concept-body anim">  
      Une <strong>longue all&eacute;e urbaine.</strong><br>  
      Lenny avance. La rue s&rsquo;agite autour de lui.<br>  
      Il voit tout. Il ne peut &ecirc;tre touch&eacute; par rien.<br><br>  
      Au dernier refrain, <strong>le temps s&rsquo;arr&ecirc;te.</strong><br>  
      Un seul geste. Un seul contact.<br>  
      Puis il repart, et dispara&icirc;t <strong>dans le silence.</strong>  
    </div>  
    <div class="concept-stats anim">  
      <div class="cstat cstat-gold">  
        <div class="cstat-val">750&thinsp;&euro;</div>  
        <div class="cstat-label">Budget estim&eacute;</div>  
      </div>  
      <div class="cstat">  
        <div class="cstat-val">1J</div>  
        <div class="cstat-label">Tournage</div>  
      </div>  
      <div class="cstat">  
        <div class="cstat-val">10</div>  
        <div class="cstat-label">S&eacute;quences</div>  
      </div>  
      <div class="cstat">  
        <div class="cstat-val">7</div>  
        <div class="cstat-label">Figurants</div>  
      </div>  
      <div class="cstat">  
        <div class="cstat-val">1</div>  
        <div class="cstat-label">D&eacute;cor principal</div>  
      </div>  
    </div>  
  </div>  
</div>  
  
<!-- 02 TIMELINE -->  
  
<div class="slide slide-timeline">  
  <div class="section-label anim">Vue d&rsquo;ensemble</div>  
  <div class="big-title anim" style="font-size:clamp(30px,5vw,54px);margin-bottom:18px;">TIMELINE DES S&Eacute;QUENCES</div>  
  
```  
<div class="timeline">  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">01</div><div class="timeline-body"><div class="timeline-title">L&rsquo;ENFANT AU RHINOC&Eacute;ROS</div><div class="timeline-desc">Un petit gar&ccedil;on fait voler une figurine rhinoc&eacute;ros, puis part en courant. Lenny appara&icirc;t.</div><div class="timeline-lyric">&#171; Comme un rhinoc&eacute;ros / Mon flow est lourd &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">02</div><div class="timeline-body"><div class="timeline-title">LENNY ENTRE DANS L&rsquo;ALL&Eacute;E</div><div class="timeline-desc">Apparition. Marche lente, regard droit. La ville s&rsquo;agite autour de lui.</div><div class="timeline-lyric">&#171; J&rsquo;d&eacute;barque sur la prod bitch le temps s&rsquo;arr&ecirc;te &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">03</div><div class="timeline-body"><div class="timeline-title">LA BAGARRE &Eacute;CLATE</div><div class="timeline-desc">Une altercation violente se d&eacute;clenche sur son passage. Il passe, impassible.</div><div class="timeline-lyric">&#171; Le Petit est d&eacute;j&agrave; si f&eacute;roce &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">04</div><div class="timeline-body"><div class="timeline-title">LA FILLE QUI DRAGUE</div><div class="timeline-desc">Une femme le fixe dans les yeux. Il sourit l&eacute;g&egrave;rement et continue.</div><div class="timeline-lyric">&#171; Ma bitch est bien roul&eacute;e, / Comme un parchemin &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">05</div><div class="timeline-body"><div class="timeline-title">LES LOBOTOMIS&Eacute;S</div><div class="timeline-desc">Passants fig&eacute;s sur leurs t&eacute;l&eacute;phones. Absents. Immobiles.</div><div class="timeline-lyric">&#171; G&eacute;n&eacute;ration lobotomis&eacute;e / Nos mobiles nous ont immobilis&eacute;s &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">06</div><div class="timeline-body"><div class="timeline-title">LES DEALERS</div><div class="timeline-desc">Un deal en direct sur le trottoir. Lenny passe sans un regard.</div><div class="timeline-lyric">&#171; Prendre le magot ou ramasser leurs m&eacute;gots &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">07</div><div class="timeline-body"><div class="timeline-title">LA COURSE-POURSUITE</div><div class="timeline-desc">En fond, une course-poursuite &eacute;clate. Le chaos continue. Il avance.</div><div class="timeline-lyric">&#171; Je r&ecirc;ve de tous les atomiser &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">08</div><div class="timeline-body"><div class="timeline-title">LE SDF &Agrave; LA JACK HONEY</div><div class="timeline-desc">Un homme &agrave; terre, bouteille &agrave; la main. Lenny s&rsquo;arr&ecirc;te pour la premi&egrave;re fois.</div><div class="timeline-lyric">&#171; J&rsquo;sais qu&rsquo;un jour j&rsquo;vais replonger mais j&rsquo;n&rsquo;ai aucune crainte &#187;</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">09</div><div class="timeline-body"><div class="timeline-title">LE TEMPS S&rsquo;ARR&Ecirc;TE &mdash; LE GESTE</div><div class="timeline-desc">Lenny prononce son dernier refrain. Tout se fige. Il pose sa main sur l&rsquo;&eacute;paule du SDF.</div><div class="timeline-lyric">&#171; J&rsquo;d&eacute;barque sur la prod bitch le temps s&rsquo;arr&ecirc;te &#187; &mdash; dernier refrain, d&eacute;clencheur</div></div></div>  
  <div class="timeline-item"><div class="timeline-dot"></div><div class="timeline-num">10</div><div class="timeline-body"><div class="timeline-title">L&rsquo;ENFANT REVIENT &mdash; CUT</div><div class="timeline-desc">Le gar&ccedil;on r&eacute;appara&icirc;t avec sa figurine. Zoom out sur l&rsquo;all&eacute;e. Noir.</div><div class="timeline-lyric">&#171; Laisse-leur quelques si&egrave;cles&hellip; &#187;</div></div></div>  
</div>  
```  
  
  </div>  
</div>  
  
<!-- 03 SÉQ 01 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">01</div>  
      <div class="seq-title anim">L&rsquo;ENFANT<br>AU RHINOC&Eacute;ROS</div>  
      <div class="seq-subtitle anim">Introduction &mdash; Totem</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">Un <strong>petit gar&ccedil;on</strong> fait voler une figurine rhinoc&eacute;ros dans les airs.<br>Il part en courant.<br><br>Lenny appara&icirc;t dans son sillage.<br><strong>M&ecirc;me all&eacute;e. M&ecirc;me silence.</strong><br>Le flambeau est pass&eacute;.</div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;Comme un rhinoc&eacute;ros<br>Mon flow est lourd,<br>Le leur est skinny c&rsquo;est moche&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 04 SÉQ 02 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">02</div>  
      <div class="seq-title anim">LENNY<br>ENTRE DANS<br>L&rsquo;ALL&Eacute;E</div>  
      <div class="seq-subtitle anim">Apparition &mdash; Pose</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim"><strong>Marche lente. Regard droit.</strong><br>L&rsquo;all&eacute;e est longue.<br>La ville s&rsquo;agite de chaque c&ocirc;t&eacute;.<br><br>Lui avance dans un couloir invisible.<br><strong>Pr&eacute;sent. Mais intouchable.</strong></div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;J&rsquo;d&eacute;barque sur la prod bitch<br>le temps s&rsquo;arr&ecirc;te&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 05 SÉQ 03 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">03</div>  
      <div class="seq-title anim">LA BAGARRE<br>&Eacute;CLATE</div>  
      <div class="seq-subtitle anim">Violence &mdash; Chaos</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">Cris. Corps qui s&rsquo;empoignent.<br>La violence explose autour de lui.<br><br>Lenny ne s&rsquo;arr&ecirc;te pas.<br>Il observe de biais, et <strong>continue</strong>.<br><br>Elle existe. Elle ne lui appartient pas.</div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;Les grands ne cessent de vocif&eacute;rer<br>Le Petit est d&eacute;j&agrave; si f&eacute;roce&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 06 SÉQ 04 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">04</div>  
      <div class="seq-title anim">LA FILLE<br>QUI DRAGUE</div>  
      <div class="seq-subtitle anim">D&eacute;sir &mdash; Calme</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">Une femme <strong>le fixe dans les yeux.</strong><br>Elle s&rsquo;approche. Tension silencieuse.<br><br>Lenny la regarde une seconde.<br><strong>Un sourire, leger.</strong><br>Il continue. Elle reste.</div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;Ma bitch est bien roul&eacute;e,<br>Comme un parchemin&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 07 SÉQ 05 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">05</div>  
      <div class="seq-title anim">LES<br>LOBOTOMIS&Eacute;S</div>  
      <div class="seq-subtitle anim">Critique &mdash; G&eacute;n&eacute;ration</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">T&ecirc;tes bais&eacute;es. &Eacute;crans allum&eacute;s.<br>Ils ne voient rien, ni la bagarre, ni Lenny.<br><br><strong>Absents. Immobiles.</strong><br>La s&eacute;quence la plus statique du clip.<br>Le contraste dit tout.</div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;G&eacute;n&eacute;ration lobotomis&eacute;e<br>Quoi&nbsp;?<br>Nos mobiles nous ont immobilis&eacute;s&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 08 SÉQ 06 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">06</div>  
      <div class="seq-title anim">LES<br>DEALERS</div>  
      <div class="seq-subtitle anim">Commerce &mdash; Rue</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">Un dealer. Un client.<br><strong>En direct, sans g&ecirc;ne.</strong><br>La normalit&eacute; du terrain.<br><br>Lenny passe sans un regard.<br>Il a vu. Il ne juge pas.<br><strong>Il n&rsquo;appartient plus &agrave; ce plan-l&agrave;.</strong></div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;Prendre le magot ou ramasser leurs m&eacute;gots<br>&Ecirc;tre un esclave ou vu comme un paria<br>T&rsquo;as le choix et c&rsquo;est pas rien&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 09 SÉQ 07 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">07</div>  
      <div class="seq-title anim">LA COURSE-<br>POURSUITE</div>  
      <div class="seq-subtitle anim">&Eacute;nergie &mdash; Profondeur</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">En fond, des silhouettes fuient.<br>Le chaos est flou.<br><br>Lenny est au premier plan, <strong>net.</strong><br>Le monde d&eacute;r&egrave;gle autour de lui.<br><br><strong>La mise au point dit tout.</strong></div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;Je r&ecirc;ve de tous les atomiser&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 10 SÉQ 08 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">08</div>  
      <div class="seq-title anim">LE SDF<br>&Agrave; LA<br>JACK HONEY</div>  
      <div class="seq-subtitle anim">Humanit&eacute; &mdash; Arr&ecirc;t</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">Assis contre un mur.<br><strong>Bouteille de Jack Honey &agrave; la main.</strong><br>Regard perdu. Le monde passe.<br><br>Pour la premi&egrave;re fois, Lenny <strong>s&rsquo;arr&ecirc;te.</strong><br>Il le regarde vraiment.<br><br>C&rsquo;est cet homme qui le ram&egrave;ne &agrave; l&rsquo;humain.</div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;J&rsquo;sais qu&rsquo;un jour j&rsquo;vais replonger<br>mais j&rsquo;n&rsquo;ai aucune crainte,<br>je crois en moi, m&egrave;re et ses pri&egrave;res&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 11 SÉQ 09 — précision twist -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">09</div>  
      <div class="seq-title anim">LE TEMPS<br>S&rsquo;ARR&Ecirc;TE</div>  
      <div class="seq-subtitle anim">Point culminant &mdash; Geste</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">  
        Il dit son <strong>tout dernier refrain.</strong><br>  
        Le m&ecirc;me qu&rsquo;au d&eacute;but, mais c&rsquo;est cette fois la derni&egrave;re.<br><br>  
        Au mot <em>&laquo;&thinsp;le temps s&rsquo;arr&ecirc;te&thinsp;&raquo;</em>, <strong>tout se fige.</strong><br>  
        Bagarreurs, coureurs, lobotomis&eacute;s : immobiles.<br><br>  
        Lenny se baisse.<br>  
        <strong>Pose sa main sur l&rsquo;&eacute;paule du SDF.</strong><br>  
        Le seul contact physique du clip.<br><br>  
        Il se rel&egrave;ve. Repart.<br>  
        <strong>La vie reprend. Lui dispara&icirc;t.</strong>  
      </div>  
      <div class="lyric-block anim">  
        <div class="lyric-label">D&eacute;clencheur &mdash; Dernier refrain (fin du morceau)</div>  
        <div class="lyric-text">&#171;&thinsp;J&rsquo;d&eacute;barque sur la prod bitch<br>le temps s&rsquo;arr&ecirc;te<br>J&rsquo;d&eacute;barque sur la prod bitch<br><strong style="color:var(--gold)">le temps s&rsquo;arr&ecirc;te</strong>&thinsp;&#187;</div>  
      </div>  
    </div>  
  </div>  
</div>  
  
<!-- 12 SÉQ 10 -->  
  
<div class="slide">  
  <div class="slide-seq">  
    <div class="seq-left">  
      <div class="seq-number anim">10</div>  
      <div class="seq-title anim">L&rsquo;ENFANT<br>REVIENT.<br>CUT.</div>  
      <div class="seq-subtitle anim">Cl&ocirc;ture &mdash; &Eacute;ternit&eacute;</div>  
    </div>  
    <div class="seq-divider"></div>  
    <div class="seq-right">  
      <div class="seq-desc anim">L&rsquo;all&eacute;e est vide.<br>Lenny n&rsquo;est plus l&agrave;.<br><br>Le <strong>petit gar&ccedil;on r&eacute;appara&icirc;t</strong>, seul, avec sa figurine.<br>Il joue. Insouciant.<br><br>Zoom out lent sur l&rsquo;all&eacute;e.<br><strong>Cut.</strong> Noir.</div>  
      <div class="lyric-block anim"><div class="lyric-label">Paroles associ&eacute;es</div><div class="lyric-text">&#171;&thinsp;Laisse-leur quelques si&egrave;cles,<br>le temps de se rendre compte<br>de ce que mon art &eacute;tait&thinsp;&#187;</div></div>  
    </div>  
  </div>  
</div>  
  
<!-- 13 BILAN — scrollable -->  
  
<div class="slide slide-bilan">  
  <div class="section-label anim">Bilan de production</div>  
  <div class="big-title anim" style="font-size:clamp(32px,5vw,58px);margin-bottom:0;">FICHE TECHNIQUE</div>  
  
```  
<div class="bilan-grid">  
  <div class="bilan-card">  
    <div class="bilan-card-label">S&eacute;quences</div>  
    <div class="bilan-card-value">10</div>  
    <div class="bilan-card-unit">sc&egrave;nes distinctes<br>dans une unit&eacute; de lieu</div>  
  </div>  
  <div class="bilan-card">  
    <div class="bilan-card-label">Figurants</div>  
    <div class="bilan-card-value">7</div>  
    <div class="bilan-card-unit">r&ocirc;les identifi&eacute;s</div>  
    <div class="figurants-list">  
      <div class="figurant-item">Le petit gar&ccedil;on</div>  
      <div class="figurant-item">Bagarreur n&deg;&thinsp;1</div>  
      <div class="figurant-item">Bagarreur n&deg;&thinsp;2</div>  
      <div class="figurant-item">La fille qui drague</div>  
      <div class="figurant-item">Le lobotomis&eacute; (t&eacute;l&eacute;phone)</div>  
      <div class="figurant-item">Le dealer &frasl; le client</div>  
      <div class="figurant-item">Le SDF (Jack Honey)</div>  
    </div>  
  </div>  
  <div class="bilan-card">  
    <div class="bilan-card-label">Journ&eacute;e de tournage</div>  
    <div class="bilan-card-value">1</div>  
    <div class="bilan-card-unit">jour complet<br>effet nuit en post-prod<br>Day-for-Night, style western</div>  
  </div>  
  <div class="bilan-card bilan-card-wide">  
    <div class="bilan-card-label">D&eacute;cor principal</div>  
    <div class="bilan-card-value" style="font-size:clamp(20px,3vw,32px);letter-spacing:1px;">UNE LONGUE ALL&Eacute;E URBAINE</div>  
    <div class="bilan-card-unit" style="margin-top:10px;font-size:13px;line-height:1.7;max-width:640px;">D&eacute;cor unique, tout le clip se d&eacute;roule dans ce couloir urbain. Les sc&egrave;nes se jouent sur les c&ocirc;t&eacute;s, en fond, autour de l&rsquo;axe central que constitue la marche de Lenny. L&rsquo;unit&eacute; de lieu cr&eacute;e <strong style="color:var(--cream)">l&rsquo;unit&eacute; de destin</strong>, tout se passe en un seul souffle.</div>  
  </div>  
</div>  
```  
  
  </div>  
</div>  
  
<!-- 14 DÉTAILS STYLÉS — scrollable -->  
  
<div class="slide slide-easter">  
  <div class="section-label anim">Clins d&rsquo;oeil &amp; d&eacute;tails artistiques</div>  
  <div class="big-title anim" style="font-size:clamp(30px,4.5vw,56px);margin-bottom:0;">LES SECRETS<br>DU CLIP</div>  
  
```  
<div class="easter-cards">  
  <div class="easter-card">  
    <div class="easter-badge">D&eacute;tail I</div>  
    <div class="easter-title">LE TATOUAGE</div>  
    <div class="easter-body">Lenny porte un <strong>faux tatouage de rhinoc&eacute;ros sur la main</strong>, visible tout au long du clip.<br><br>Un clin d&rsquo;oeil pour les attentifs.<br>Le totem est l&agrave;, ancr&eacute; dans la peau.<br><br><em>M&ecirc;me animal, une vie apr&egrave;s l&rsquo;autre.</em></div>  
  </div>  
  <div class="easter-card">  
    <div class="easter-badge">D&eacute;tail II</div>  
    <div class="easter-title">DAY FOR NIGHT</div>  
    <div class="easter-body">Tournage en <strong>pleine journ&eacute;e</strong>, traitement colorim&eacute;trique <strong>nuit&thinsp;/&thinsp;soir&eacute;e</strong> en post-prod, comme dans les westerns.<br><br>On ne sait plus si c&rsquo;est le soir, la nuit ou l&rsquo;aube.<br><em>Lenny n&rsquo;appartient &agrave; aucun moment pr&eacute;cis.</em></div>  
  </div>  
  <div class="easter-card">  
    <div class="easter-badge">D&eacute;tail III</div>  
    <div class="easter-title">LA LUMI&Egrave;RE</div>  
    <div class="easter-body">Quand Lenny dit <em>&laquo;&thinsp;je crois en moi, m&egrave;re et ses pri&egrave;res&thinsp;&raquo;</em>, un <strong>rai de lumi&egrave;re tombe sur lui</strong> seul.<br><br>Une seconde. Discret.<br>Comme si quelque chose, quelque part, <em>l&rsquo;&eacute;coutait.</em></div>  
  </div>  
</div>  
```  
  
  </div>  
</div>  
  
</div><!-- /slides -->  
  
<div class="nav">  
  <button class="nav-btn" id="prevBtn">&#8592;</button>  
  <div class="progress-bar"><div class="progress-fill" id="pFill"></div></div>  
  <span class="slide-counter" id="counter">01 / 15</span>  
  <button class="nav-btn" id="nextBtn">&#8594;</button>  
</div>  
<div class="dots" id="dots"></div>  
<div class="kb-hint">&#8592;&ensp;&#8594;&ensp;CLAVIER</div>  
  
<script>  
// cursor  
const cur = document.getElementById('cursor');  
document.addEventListener('mousemove', e => {  
  cur.style.left = e.clientX + 'px';  
  cur.style.top  = e.clientY + 'px';  
});  
document.querySelectorAll('.nav-btn,.dot,.timeline-item,.bilan-card,.easter-card').forEach(el => {  
  el.addEventListener('mouseenter', () => cur.classList.add('big'));  
  el.addEventListener('mouseleave', () => cur.classList.remove('big'));  
});  
  
const slides = Array.from(document.querySelectorAll('.slide'));  
const N = slides.length;  
let idx = 0;  
  
// dots  
const dotsEl = document.getElementById('dots');  
slides.forEach((_, i) => {  
  const d = document.createElement('div');  
  d.className = 'dot';  
  d.addEventListener('click', () => goTo(i));  
  dotsEl.appendChild(d);  
});  
  
function updateUI() {  
  document.querySelectorAll('.dot').forEach((d,i) => d.classList.toggle('active', i===idx));  
  document.getElementById('pFill').style.width = (N>1 ? (idx/(N-1))*100 : 100)+'%';  
  document.getElementById('counter').textContent = String(idx+1).padStart(2,'0')+' / '+String(N).padStart(2,'0');  
  document.getElementById('prevBtn').disabled = idx===0;  
  document.getElementById('nextBtn').disabled = idx===N-1;  
}  
  
function goTo(n) {  
  n = Math.max(0, Math.min(n, N-1));  
  if (n===idx) return;  
  const prev = idx;  
  const fwd = n > prev;  
  idx = n;  
  slides[prev].classList.remove('active');  
  slides[prev].classList.add(fwd ? 'exit-left' : 'exit-right');  
  setTimeout(() => slides[prev].classList.remove('exit-left','exit-right'), 550);  
  slides[idx].classList.add(fwd ? 'enter-right' : 'enter-left');  
  void slides[idx].offsetHeight;  
  slides[idx].classList.add('active');  
  // remet le scroll en haut à chaque changement de slide  
  slides[idx].scrollTop = 0;  
  requestAnimationFrame(() => requestAnimationFrame(() =>  
    slides[idx].classList.remove('enter-right','enter-left')  
  ));  
  slides[idx].querySelectorAll('.anim').forEach(el => {  
    el.style.animation = 'none';  
    void el.offsetHeight;  
    el.style.animation = '';  
  });  
  updateUI();  
}  
  
slides[0].classList.add('active');  
updateUI();  
  
document.getElementById('prevBtn').addEventListener('click', () => goTo(idx-1));  
document.getElementById('nextBtn').addEventListener('click', () => goTo(idx+1));  
document.addEventListener('keydown', e => {  
  if (e.key==='ArrowRight'||e.key==='ArrowDown') goTo(idx+1);  
  if (e.key==='ArrowLeft' ||e.key==='ArrowUp')   goTo(idx-1);  
});  
  
// ── Touch : swipe horizontal = navigation, vertical = scroll natif ──  
let tx=0, ty=0;  
document.addEventListener('touchstart', e => {  
  tx = e.touches[0].clientX;  
  ty = e.touches[0].clientY;  
}, {passive:true});  
  
document.addEventListener('touchend', e => {  
  const dx = e.changedTouches[0].clientX - tx;  
  const dy = e.changedTouches[0].clientY - ty;  
  // si mouvement principalement vertical → laisse le scroll natif agir  
  if (Math.abs(dy) > Math.abs(dx)) return;  
  if (Math.abs(dx) > 44) dx < 0 ? goTo(idx+1) : goTo(idx-1);  
}, {passive:true});  
</script>  
  
</body>  
</html>  
