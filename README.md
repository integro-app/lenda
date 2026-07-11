<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>Road to Legend — Vertical Career Prototype</title>
<style>
:root{
  --bg:#06111d;
  --panel:#0d2032;
  --panel2:#132d45;
  --line:rgba(255,255,255,.10);
  --text:#f6f8fb;
  --muted:#9db0c4;
  --green:#2be08f;
  --green2:#17b56f;
  --blue:#4da8ff;
  --gold:#ffd166;
  --red:#ff5d73;
  --orange:#ff9f43;
  --shadow:0 18px 50px rgba(0,0,0,.38);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;min-height:100%;background:radial-gradient(circle at 50% -20%,#183d5e 0,#071522 38%,#04101a 100%);color:var(--text);font-family:Inter,Arial,sans-serif;overflow-x:hidden}
body{padding-bottom:env(safe-area-inset-bottom)}
button,input,select{font:inherit}
button{border:0}
.app{width:min(100%,520px);min-height:100vh;margin:0 auto;position:relative}
.screen{display:none;min-height:100vh;padding:14px 14px 90px}
.screen.active{display:block}
.topbar{position:sticky;top:0;z-index:30;display:flex;align-items:center;justify-content:space-between;padding:calc(10px + env(safe-area-inset-top)) 14px 10px;background:rgba(4,16,26,.90);backdrop-filter:blur(15px);border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:10px;font-weight:950;letter-spacing:.5px}
.brand-ball{width:31px;height:31px;border-radius:50%;background:radial-gradient(circle at 34% 28%,#fff 0 17%,#ddd 18% 34%,#111 35% 48%,#eee 49% 67%,#111 68% 76%,#eee 77%);box-shadow:0 0 0 3px rgba(255,255,255,.06)}
.icon-btn{width:40px;height:40px;border-radius:13px;background:#15314b;color:#fff;font-weight:900}
.hero{padding:28px 2px 16px}
.kicker{font-size:11px;letter-spacing:1.8px;text-transform:uppercase;color:var(--green);font-weight:900}
h1,h2,h3,p{margin-top:0}
h1{font-size:34px;line-height:1.03;margin-bottom:10px}
h2{font-size:25px;margin-bottom:6px}
h3{font-size:17px;margin-bottom:8px}
.muted{color:var(--muted);line-height:1.48}
.small{font-size:12px;color:var(--muted)}
.card{background:linear-gradient(180deg,rgba(18,42,65,.98),rgba(10,27,43,.98));border:1px solid var(--line);border-radius:22px;padding:15px;margin-bottom:13px;box-shadow:var(--shadow)}
.game-card{background:linear-gradient(180deg,#173a58,#0d2337);border:1px solid rgba(255,255,255,.12);border-radius:22px;overflow:hidden;box-shadow:var(--shadow)}
.btn{width:100%;padding:13px 14px;border-radius:15px;background:linear-gradient(180deg,var(--green),var(--green2));color:#042015;font-weight:950;box-shadow:0 10px 26px rgba(43,224,143,.22)}
.btn.secondary{background:linear-gradient(180deg,#1d4567,#14314b);color:#fff;box-shadow:none}
.btn.ghost{background:transparent;color:#fff;border:1px solid var(--line);box-shadow:none}
.btn.gold{background:linear-gradient(180deg,#ffe08a,#f0ba3d);color:#3c2b00}
.btn.red{background:linear-gradient(180deg,#ff7386,#e34259);color:white}
.btn-row{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.field{display:flex;flex-direction:column;gap:6px}
.field.full{grid-column:1/-1}
label{font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:.7px;font-weight:800}
input,select{width:100%;background:#061827;border:1px solid #294761;color:#fff;border-radius:13px;padding:12px 13px;outline:none}
.hidden{display:none!important}
.section-head{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:10px}
.badge{display:inline-flex;padding:5px 9px;border-radius:999px;background:rgba(43,224,143,.14);color:var(--green);font-size:11px;font-weight:900}
.badge.gold{background:rgba(255,209,102,.15);color:var(--gold)}
.badge.red{background:rgba(255,93,115,.15);color:var(--red)}
.badge.blue{background:rgba(77,168,255,.15);color:var(--blue)}
.player-hero{position:relative;min-height:245px;background:
linear-gradient(180deg,rgba(0,0,0,.03),rgba(0,0,0,.55)),
radial-gradient(circle at 50% 22%,#2e7fb0 0,#11415f 43%,#0a2032 100%);
border-radius:24px;overflow:hidden;border:1px solid rgba(255,255,255,.10);margin-bottom:13px}
.stadium-lights{position:absolute;inset:0;background:
radial-gradient(circle at 15% 8%,rgba(255,255,255,.35),transparent 12%),
radial-gradient(circle at 85% 8%,rgba(255,255,255,.35),transparent 12%)}
.player-avatar{position:absolute;left:50%;bottom:0;transform:translateX(-50%);width:180px;height:220px}
.player-head{position:absolute;left:50%;top:24px;transform:translateX(-50%);width:72px;height:86px;border-radius:45%;background:var(--skin,#bd7b4d);z-index:3}
.player-hair{position:absolute;left:50%;top:17px;transform:translateX(-50%);width:78px;height:38px;border-radius:40px 40px 14px 14px;background:var(--hair,#20150f);z-index:4}
.player-beard{position:absolute;left:50%;top:76px;transform:translateX(-50%);width:54px;height:31px;border-radius:0 0 24px 24px;background:var(--hair,#20150f);opacity:var(--beard,0);z-index:4}
.player-body{position:absolute;left:50%;bottom:-8px;transform:translateX(-50%) scaleX(var(--body-scale,1));width:155px;height:135px;border-radius:56px 56px 10px 10px;background:linear-gradient(180deg,#2be08f,#0d8b55);z-index:2}
.player-body:after{content:attr(data-number);position:absolute;inset:28px 0 auto;text-align:center;font-size:48px;font-weight:950;text-shadow:0 3px 8px rgba(0,0,0,.35)}
.player-nameplate{position:absolute;left:12px;right:12px;bottom:12px;display:flex;justify-content:space-between;align-items:end;z-index:6}
.player-nameplate h2{margin:0;font-size:24px}
.overall-badge{width:66px;height:78px;border-radius:18px;background:linear-gradient(180deg,#ffe08a,#d59d25);color:#2d2100;display:flex;flex-direction:column;align-items:center;justify-content:center;font-weight:950;box-shadow:0 8px 20px rgba(0,0,0,.25)}
.overall-badge b{font-size:31px;line-height:1}
.overall-badge span{font-size:10px;letter-spacing:.8px}
.dashboard{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}
.metric{background:#081a29;border:1px solid var(--line);border-radius:16px;padding:12px}
.metric span{display:block;font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:.7px}
.metric b{display:block;font-size:22px;margin-top:4px}
.menu-grid{display:grid;grid-template-columns:1fr 1fr;gap:9px}
.menu-tile{min-height:102px;border-radius:18px;padding:13px;text-align:left;background:linear-gradient(180deg,#1a4262,#102a40);color:#fff;border:1px solid var(--line)}
.menu-tile b{display:block;font-size:16px;margin-bottom:5px}
.menu-tile small{display:block;color:var(--muted);line-height:1.3}
.timeline{display:flex;gap:8px;overflow-x:auto;padding-bottom:4px}
.day{min-width:88px;padding:10px;border-radius:14px;background:#071a29;border:1px solid var(--line);text-align:center}
.day.active{border-color:var(--green);box-shadow:0 0 0 2px rgba(43,224,143,.09)}
.day b{display:block;font-size:12px}.day span{font-size:10px;color:var(--muted)}
.list{display:flex;flex-direction:column;gap:8px}
.item{background:#071a29;border:1px solid var(--line);border-radius:14px;padding:11px}
.item strong{display:block;margin-bottom:3px}
.item small{color:var(--muted)}
.statline{display:grid;grid-template-columns:92px 1fr 34px;gap:8px;align-items:center;margin:9px 0}
.statline span{font-size:11px;color:var(--muted)}
.bar{height:8px;border-radius:999px;background:#06121d;overflow:hidden}
.bar i{display:block;height:100%;background:linear-gradient(90deg,var(--blue),var(--green));border-radius:999px}
.statv{font-size:12px;font-weight:900;text-align:right}
.progress{height:11px;background:#07131f;border-radius:999px;overflow:hidden}
.progress i{display:block;height:100%;background:linear-gradient(90deg,var(--green),var(--gold))}
.bottom-nav{position:fixed;left:50%;bottom:0;transform:translateX(-50%);width:min(520px,100%);display:grid;grid-template-columns:repeat(5,1fr);gap:2px;padding:8px 8px calc(8px + env(safe-area-inset-bottom));background:rgba(4,16,26,.96);backdrop-filter:blur(16px);border-top:1px solid var(--line);z-index:50}
.bottom-nav button{background:transparent;color:var(--muted);padding:8px 2px;border-radius:12px;font-size:10px}
.bottom-nav button b{display:block;font-size:19px;margin-bottom:3px}
.bottom-nav button.active{background:#15344f;color:white}
.toast{position:fixed;left:50%;bottom:94px;transform:translateX(-50%) translateY(20px);width:min(calc(100% - 28px),492px);padding:12px 14px;border-radius:15px;background:#fff;color:#06111d;font-weight:900;opacity:0;transition:.22s;z-index:100;pointer-events:none}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* MATCH */
.match-shell{padding:0;overflow:hidden;background:#071521}
.match-hud{display:grid;grid-template-columns:1fr auto 1fr;align-items:center;padding:10px 12px;background:linear-gradient(180deg,#0b2236,#071520);border-bottom:1px solid var(--line)}
.team-name{font-size:11px;font-weight:900}.team-name.right{text-align:right}
.score{font-size:24px;font-weight:950;letter-spacing:1px}
.match-subhud{display:flex;align-items:center;justify-content:space-between;padding:8px 12px;background:#06121d;font-size:11px;color:var(--muted)}
#gameCanvas{display:block;width:100%;height:auto;aspect-ratio:9/13;background:#18754b;touch-action:none}
.match-message{min-height:52px;padding:10px 12px;background:#071622;border-top:1px solid var(--line);font-size:13px;line-height:1.4}
.match-message strong{color:var(--gold)}
.arcade-hud{position:relative;height:232px;background:linear-gradient(180deg,#0a1d2d,#06111d);border-top:1px solid var(--line);touch-action:none}
.joystick-base{position:absolute;left:20px;bottom:26px;width:128px;height:128px;border-radius:50%;background:rgba(255,255,255,.07);border:2px solid rgba(255,255,255,.12)}
.joystick-stick{position:absolute;left:39px;top:39px;width:50px;height:50px;border-radius:50%;background:rgba(255,255,255,.26);border:2px solid rgba(255,255,255,.34);transform:translate(0,0)}
.action-cluster{position:absolute;right:14px;bottom:19px;width:195px;height:190px}
.action-btn{position:absolute;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-direction:column;color:white;font-weight:950;box-shadow:0 8px 20px rgba(0,0,0,.28);user-select:none;touch-action:none}
.action-btn small{font-size:9px;margin-top:2px;font-weight:800}
.action-main{width:78px;height:78px;right:4px;top:49px;background:linear-gradient(180deg,#ff7a8d,#df3e56)}
.action-pass{width:66px;height:66px;left:31px;top:8px;background:linear-gradient(180deg,#59b8ff,#287dcc)}
.action-skill{width:66px;height:66px;left:0;bottom:4px;background:linear-gradient(180deg,#b780ff,#7650c9)}
.action-sprint{width:62px;height:62px;right:28px;bottom:0;background:linear-gradient(180deg,#ffe27f,#d8a52a);color:#332500}
.context-pill{position:absolute;left:50%;top:10px;transform:translateX(-50%);padding:7px 11px;border-radius:999px;background:rgba(255,255,255,.08);font-size:10px;color:var(--muted);white-space:nowrap}
.simulation-overlay{position:absolute;inset:0;background:rgba(3,10,17,.82);display:flex;align-items:center;justify-content:center;flex-direction:column;z-index:8;text-align:center;padding:24px}
.simulation-overlay h2{margin-bottom:6px}.simulation-overlay p{color:var(--muted);max-width:330px}
.call-player{font-size:11px;letter-spacing:1.6px;color:var(--green);font-weight:900;text-transform:uppercase}
.action-feedback{position:absolute;left:50%;top:42%;transform:translate(-50%,-50%);font-size:26px;font-weight:950;text-shadow:0 4px 10px rgba(0,0,0,.5);z-index:7;pointer-events:none;opacity:0}
.action-feedback.show{animation:pop .8s ease}
@keyframes pop{0%{opacity:0;transform:translate(-50%,-50%) scale(.7)}25%{opacity:1;transform:translate(-50%,-50%) scale(1.08)}100%{opacity:0;transform:translate(-50%,-50%) scale(1)}}
.result-panel{padding:14px}
.result-score{font-size:42px;text-align:center;font-weight:950;margin:8px 0}
.rating-circle{width:88px;height:88px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,#ffe37e,#d8a52b);color:#352600;font-size:30px;font-weight:950;margin:0 auto 12px}
@media(max-width:380px){
  .joystick-base{width:116px;height:116px}
  .joystick-stick{left:34px;top:34px}
  .action-cluster{transform:scale(.92);transform-origin:right bottom}
  h1{font-size:30px}
}
</style>
</head>
<body>
<div class="app">
<header class="topbar">
  <div class="brand"><div class="brand-ball"></div><span>ROAD TO LEGEND</span></div>
  <button id="saveBtn" class="icon-btn">💾</button>
</header>

<section id="createScreen" class="screen active">
  <div class="hero">
    <div class="kicker">Carreira vertical arcade</div>
    <h1>Você não controla o time. Você vive a carreira.</h1>
    <p class="muted">Comece na base, evolua seus atributos e entre em campo quando a partida chamar seu jogador.</p>
  </div>
  <div class="card">
    <div class="form-grid">
      <div class="field full"><label>Nome do jogador</label><input id="pName" value="Henrique Silva" maxlength="24"></div>
      <div class="field"><label>Posição</label><select id="pPosition"><option>Atacante</option><option>Ponta</option><option>Meia</option><option>Volante</option><option>Zagueiro</option><option>Lateral</option></select></div>
      <div class="field"><label>Pé dominante</label><select id="pFoot"><option>Direito</option><option>Esquerdo</option></select></div>
      <div class="field"><label>Altura</label><select id="pHeight"><option>1,68 m</option><option>1,74 m</option><option selected>1,80 m</option><option>1,86 m</option><option>1,92 m</option></select></div>
      <div class="field"><label>Número</label><input id="pNumber" type="number" value="10" min="1" max="99"></div>
      <div class="field"><label>Tom de pele</label><select id="pSkin"><option value="#e7b07e">Claro</option><option value="#bd7b4d" selected>Moreno</option><option value="#764429">Escuro</option></select></div>
      <div class="field"><label>Cabelo</label><select id="pHair"><option value="#20150f">Preto</option><option value="#5a341d">Castanho</option><option value="#d7b35a">Loiro</option><option value="#8b2518">Ruivo</option></select></div>
    </div>
    <button id="newCareerBtn" class="btn" style="margin-top:14px">COMEÇAR NA PENEIRA</button>
    <button id="continueBtn" class="btn secondary hidden" style="margin-top:9px">CONTINUAR CARREIRA</button>
  </div>
</section>

<section id="homeScreen" class="screen">
  <div class="section-head">
    <div><div id="clubLabel" class="kicker">Academia Municipal</div><h2 id="homeGreeting">Seu jogador</h2></div>
    <span id="phaseBadge" class="badge">Sub-15</span>
  </div>

  <div class="player-hero">
    <div class="stadium-lights"></div>
    <div id="playerAvatar" class="player-avatar">
      <div class="player-hair"></div>
      <div class="player-head"></div>
      <div class="player-beard"></div>
      <div class="player-body" data-number="10"></div>
    </div>
    <div class="player-nameplate">
      <div>
        <div id="playerClubSmall" class="small"></div>
        <h2 id="playerNameHero"></h2>
        <div id="playerMeta" class="small"></div>
      </div>
      <div class="overall-badge"><b id="overallBadge">50</b><span>OVERALL</span></div>
    </div>
  </div>

  <div class="dashboard">
    <div class="metric"><span>Idade</span><b id="mAge"></b></div>
    <div class="metric"><span>Energia</span><b id="mEnergy"></b></div>
    <div class="metric"><span>Forma</span><b id="mFitness"></b></div>
    <div class="metric"><span>Reputação</span><b id="mRep"></b></div>
  </div>

  <div class="card" style="margin-top:13px">
    <div class="section-head"><h3 style="margin:0">Próxima semana</h3><span id="seasonLabel" class="small"></span></div>
    <div id="weekTimeline" class="timeline"></div>
  </div>

  <div class="menu-grid">
    <button class="menu-tile" data-go="matchScreen"><b>🏟️ Jogar partida</b><small>Simulação rápida + ações arcade do seu atleta.</small></button>
    <button class="menu-tile" data-go="trainingScreen"><b>⚽ Treinar</b><small>Evolua atributos que influenciam as ações.</small></button>
    <button class="menu-tile" data-go="careerScreen"><b>📈 Carreira</b><small>Contratos, propostas, histórico e idade.</small></button>
    <button class="menu-tile" data-go="lifeScreen"><b>🧠 Vida do atleta</b><small>Sono, alimentação, disciplina e aparência.</small></button>
  </div>

  <div class="card" style="margin-top:13px">
    <div class="section-head"><h3 style="margin:0">Notícias</h3><span class="badge gold">Mundo vivo</span></div>
    <div id="newsList" class="list"></div>
  </div>
</section>

<section id="trainingScreen" class="screen">
  <div class="section-head"><div><div class="kicker">Centro de treino</div><h2>Atributos do atleta</h2></div><button class="icon-btn" data-back>←</button></div>
  <div class="card">
    <div class="statline"><span>Finalização</span><div class="bar"><i id="barShoot"></i></div><div id="valShoot" class="statv"></div></div>
    <div class="statline"><span>Passe</span><div class="bar"><i id="barPass"></i></div><div id="valPass" class="statv"></div></div>
    <div class="statline"><span>Drible</span><div class="bar"><i id="barDribble"></i></div><div id="valDribble" class="statv"></div></div>
    <div class="statline"><span>Cruzamento</span><div class="bar"><i id="barCross"></i></div><div id="valCross" class="statv"></div></div>
    <div class="statline"><span>Marcação</span><div class="bar"><i id="barMarking"></i></div><div id="valMarking" class="statv"></div></div>
    <div class="statline"><span>Desarme</span><div class="bar"><i id="barTackle"></i></div><div id="valTackle" class="statv"></div></div>
    <div class="statline"><span>Velocidade</span><div class="bar"><i id="barPace"></i></div><div id="valPace" class="statv"></div></div>
    <div class="statline"><span>Frieza</span><div class="bar"><i id="barComposure"></i></div><div id="valComposure" class="statv"></div></div>
  </div>

  <div class="menu-grid">
    <button class="menu-tile" data-train="shoot"><b>🎯 Finalização</b><small>Melhora chute, pênalti e decisões na área.</small></button>
    <button class="menu-tile" data-train="pass"><b>👟 Passe</b><small>Mais precisão em passes curtos e longos.</small></button>
    <button class="menu-tile" data-train="dribble"><b>🌀 Drible</b><small>Melhora controle, giro e fuga da marcação.</small></button>
    <button class="menu-tile" data-train="cross"><b>📐 Cruzamento</b><small>Mais qualidade pela ponta e bola parada.</small></button>
    <button class="menu-tile" data-train="defense"><b>🛡️ Defesa</b><small>Marcação, interceptação e carrinho.</small></button>
    <button class="menu-tile" data-train="physical"><b>🏋️ Físico</b><small>Velocidade, força e resistência.</small></button>
  </div>

  <div class="card" style="margin-top:13px">
    <h3>Carga de treino</h3>
    <div class="progress"><i id="trainingLoadBar"></i></div>
    <p id="trainingLoadText" class="small" style="margin:8px 0 0"></p>
  </div>
</section>

<section id="careerScreen" class="screen">
  <div class="section-head"><div><div class="kicker">Trajetória</div><h2>Modo carreira</h2></div><button class="icon-btn" data-back>←</button></div>
  <div class="card">
    <h3>Contrato atual</h3>
    <div id="contractBox" class="item"></div>
  </div>
  <div class="card">
    <div class="section-head"><h3 style="margin:0">Propostas</h3><span id="offersBadge" class="badge">0</span></div>
    <div id="offersList" class="list"></div>
  </div>
  <div class="card">
    <h3>Histórico</h3>
    <div id="careerHistory" class="list"></div>
  </div>
  <button id="advanceWeekBtn" class="btn gold">AVANÇAR UMA SEMANA</button>
</section>

<section id="lifeScreen" class="screen">
  <div class="section-head"><div><div class="kicker">Fora do campo</div><h2>Vida do atleta</h2></div><button class="icon-btn" data-back>←</button></div>
  <div class="dashboard">
    <div class="metric"><span>Sono</span><b id="lifeSleep"></b></div>
    <div class="metric"><span>Alimentação</span><b id="lifeFood"></b></div>
    <div class="metric"><span>Disciplina</span><b id="lifeDiscipline"></b></div>
    <div class="metric"><span>Massa corporal</span><b id="lifeBody"></b></div>
  </div>
  <div class="menu-grid" style="margin-top:13px">
    <button class="menu-tile" data-life="sleep"><b>😴 Dormir melhor</b><small>Mais energia e recuperação.</small></button>
    <button class="menu-tile" data-life="food"><b>🥗 Seguir dieta</b><small>Melhora forma e composição corporal.</small></button>
    <button class="menu-tile" data-life="party"><b>🎉 Sair à noite</b><small>Moral sobe, disciplina e sono caem.</small></button>
    <button class="menu-tile" data-life="barber"><b>💈 Mudar visual</b><small>Cabelo, barba e identidade do atleta.</small></button>
  </div>
  <div class="card" style="margin-top:13px">
    <h3>Consequências atuais</h3>
    <div id="lifeConsequences" class="list"></div>
  </div>
</section>

<section id="matchScreen" class="screen">
  <div class="section-head"><div><div class="kicker">Partida vertical</div><h2 id="matchTitle">Academia x União</h2></div><button class="icon-btn" data-back>←</button></div>

  <div class="game-card match-shell">
    <div class="match-hud">
      <div class="team-name" id="hudHome">ACADEMIA</div>
      <div class="score" id="hudScore">0 - 0</div>
      <div class="team-name right" id="hudAway">UNIÃO</div>
    </div>
    <div class="match-subhud">
      <span id="hudMinute">0'</span>
      <span id="hudStatus">Aguardando início</span>
      <span id="hudRating">Nota 6.0</span>
    </div>

    <div style="position:relative">
      <canvas id="gameCanvas" width="450" height="650"></canvas>
      <div id="actionFeedback" class="action-feedback">GOL!</div>
      <div id="simulationOverlay" class="simulation-overlay">
        <div class="call-player">Modo carreira</div>
        <h2>Seu jogo começa quando a bola chega em você.</h2>
        <p>A partida será simulada e vai chamar seu atleta em momentos importantes.</p>
        <button id="startMatchBtn" class="btn" style="max-width:280px">COMEÇAR PARTIDA</button>
      </div>
    </div>

    <div id="matchMessage" class="match-message">
      <strong>Preparação:</strong> atributos, energia, confiança e suas decisões influenciam cada ação.
    </div>

    <div id="arcadeHud" class="arcade-hud hidden">
      <div id="contextPill" class="context-pill">COM A BOLA</div>
      <div id="joystickBase" class="joystick-base">
        <div id="joystickStick" class="joystick-stick"></div>
      </div>

      <div class="action-cluster">
        <button id="btnPass" class="action-btn action-pass">👟<small>PASSE</small></button>
        <button id="btnSkill" class="action-btn action-skill">✨<small>DRIBLE</small></button>
        <button id="btnMain" class="action-btn action-main">⚽<small>CHUTE</small></button>
        <button id="btnSprint" class="action-btn action-sprint">⚡<small>SPRINT</small></button>
      </div>
    </div>
  </div>

  <div id="matchStatsCard" class="card">
    <div class="dashboard">
      <div class="metric"><span>Nota</span><b id="matchRating">6.0</b></div>
      <div class="metric"><span>Gols</span><b id="matchGoals">0</b></div>
      <div class="metric"><span>Assistências</span><b id="matchAssists">0</b></div>
      <div class="metric"><span>Ações certas</span><b id="matchCorrect">0</b></div>
    </div>
  </div>
</section>

<nav id="bottomNav" class="bottom-nav hidden">
  <button data-nav="homeScreen"><b>🏠</b>Início</button>
  <button data-nav="matchScreen"><b>🏟️</b>Jogo</button>
  <button data-nav="trainingScreen"><b>⚽</b>Treino</button>
  <button data-nav="careerScreen"><b>📈</b>Carreira</button>
  <button data-nav="lifeScreen"><b>🧠</b>Vida</button>
</nav>
</div>
<div id="toast" class="toast"></div>

<script>
(function(){
"use strict";

var STORAGE_KEY="rtl_vertical_arcade_v1";
var memorySave=null;
var state=createDefaultState();
var currentScreen="createScreen";
var animationId=null;
var lastFrame=0;

function $(id){return document.getElementById(id)}
function clamp(v,min,max){return Math.max(min,Math.min(max,v))}
function rand(min,max){return Math.floor(Math.random()*(max-min+1))+min}
function chance(p){return Math.random()*100<p}

function safeWrite(data){
  memorySave=JSON.stringify(data);
  try{
    localStorage.setItem(STORAGE_KEY,memorySave);
    return true;
  }catch(e){return false}
}
function safeRead(){
  try{
    var raw=localStorage.getItem(STORAGE_KEY);
    if(raw)return raw;
  }catch(e){}
  return memorySave;
}
function safeHasSave(){return !!safeRead()}

function createDefaultState(){
  return {
    created:false,
    name:"Henrique Silva",
    position:"Atacante",
    foot:"Direito",
    height:"1,80 m",
    number:10,
    skin:"#bd7b4d",
    hair:"#20150f",
    beard:false,
    age:15,
    week:1,
    season:1,
    phase:"Sub-15",
    club:"Academia Municipal",
    competition:"Liga de Base",
    salary:0,
    contractWeeks:24,
    energy:100,
    fitness:82,
    reputation:5,
    morale:72,
    confidence:66,
    trainingLoad:0,
    injuryWeeks:0,
    sleep:74,
    food:68,
    discipline:76,
    bodyMass:48,
    stats:{
      shoot:54,
      pass:50,
      dribble:52,
      cross:46,
      marking:40,
      tackle:41,
      pace:58,
      strength:47,
      stamina:53,
      composure:48,
      vision:49
    },
    matches:0,
    goals:0,
    assists:0,
    offers:[],
    history:["Aprovado na peneira da Academia Municipal."],
    news:["A Academia Municipal inicia uma nova temporada da categoria Sub-15."],
    match:null
  }
}

function saveGame(showToast){
  var persistent=safeWrite(state);
  if(showToast)toast(persistent?"Carreira salva":"Salvo nesta sessão");
}
function loadGame(){
  var raw=safeRead();
  if(!raw)return false;
  try{state=JSON.parse(raw);return true}catch(e){return false}
}
function toast(text){
  var t=$("toast");
  t.textContent=text;
  t.classList.add("show");
  clearTimeout(toast.timer);
  toast.timer=setTimeout(function(){t.classList.remove("show")},1800)
}
function showScreen(id){
  currentScreen=id;
  var screens=document.querySelectorAll(".screen");
  for(var i=0;i<screens.length;i++)screens[i].classList.toggle("active",screens[i].id===id);
  $("bottomNav").classList.toggle("hidden",id==="createScreen");
  var navBtns=document.querySelectorAll("[data-nav]");
  for(var n=0;n<navBtns.length;n++)navBtns[n].classList.toggle("active",navBtns[n].getAttribute("data-nav")===id);
  window.scrollTo(0,0);
  renderAll();
  if(id==="matchScreen")startCanvasLoop();
}
function overall(){
  var s=state.stats;
  return Math.round((s.shoot+s.pass+s.dribble+s.cross+s.marking+s.tackle+s.pace+s.strength+s.stamina+s.composure+s.vision)/11)
}
function updatePhase(){
  if(state.age<=15)state.phase="Sub-15";
  else if(state.age<=17)state.phase="Sub-17";
  else if(state.age<=20)state.phase="Sub-20";
  else if(state.age<34)state.phase="Profissional";
  else state.phase="Veterano";
}
function addHistory(text){
  state.history.unshift(text);
  state.history=state.history.slice(0,30)
}
function addNews(text){
  state.news.unshift(text);
  state.news=state.news.slice(0,8)
}
function renderAll(){
  if(!state.created)return;
  updatePhase();
  renderHome();
  renderTraining();
  renderCareer();
  renderLife();
  renderMatchUI();
}
function renderHome(){
  $("clubLabel").textContent=state.club;
  $("homeGreeting").textContent=state.name;
  $("phaseBadge").textContent=state.phase;
  $("playerClubSmall").textContent=state.club;
  $("playerNameHero").textContent=state.name;
  $("playerMeta").textContent=state.age+" anos • "+state.position+" • "+(state.foot==="Direito"?"Destro":"Canhoto");
  $("overallBadge").textContent=overall();
  $("mAge").textContent=state.age;
  $("mEnergy").textContent=state.energy+"%";
  $("mFitness").textContent=state.fitness+"%";
  $("mRep").textContent=state.reputation;
  $("seasonLabel").textContent="Temporada "+state.season+" • Semana "+state.week;

  var avatar=$("playerAvatar");
  avatar.style.setProperty("--skin",state.skin);
  avatar.style.setProperty("--hair",state.hair);
  avatar.style.setProperty("--beard",state.beard?1:0);
  avatar.style.setProperty("--body-scale",1+(state.bodyMass-50)/150);
  avatar.querySelector(".player-body").setAttribute("data-number",state.number);

  var days=["Treino","Descanso","Treino","Jogo","Recuperação"];
  $("weekTimeline").innerHTML=days.map(function(d,i){
    return '<div class="day '+(i===0?'active':'')+'"><b>'+d+'</b><span>Dia '+(state.week*5+i+1)+'</span></div>'
  }).join("");
  $("newsList").innerHTML=state.news.map(function(n){
    return '<div class="item"><strong>Notícia</strong><small>'+n+'</small></div>'
  }).join("")
}
function renderTraining(){
  var keys=["Shoot","Pass","Dribble","Cross","Marking","Tackle","Pace","Composure"];
  var props=["shoot","pass","dribble","cross","marking","tackle","pace","composure"];
  for(var i=0;i<keys.length;i++){
    $("bar"+keys[i]).style.width=state.stats[props[i]]+"%";
    $("val"+keys[i]).textContent=state.stats[props[i]]
  }
  $("trainingLoadBar").style.width=state.trainingLoad+"%";
  $("trainingLoadText").textContent="Carga atual: "+state.trainingLoad+"%. "+(state.trainingLoad>75?"Risco de fadiga e lesão elevado.":"Carga controlada.")
}
function renderCareer(){
  $("contractBox").innerHTML="<strong>"+state.club+"</strong><small>"+state.phase+" • R$ "+state.salary.toLocaleString("pt-BR")+" por semana • "+state.contractWeeks+" semanas restantes</small>";
  $("offersBadge").textContent=state.offers.length;
  $("offersList").innerHTML=state.offers.length?state.offers.map(function(o,i){
    return '<div class="item"><strong>'+o.club+'</strong><small>'+o.level+' • R$ '+o.salary.toLocaleString("pt-BR")+'/semana</small><div class="btn-row" style="margin-top:9px"><button class="btn" data-accept="'+i+'">Aceitar</button><button class="btn ghost" data-reject="'+i+'">Recusar</button></div></div>'
  }).join(""):'<div class="item"><small>Nenhuma proposta no momento.</small></div>';
  $("careerHistory").innerHTML=state.history.map(function(h){return '<div class="item"><small>'+h+'</small></div>'}).join("");
  bindOfferButtons()
}
function renderLife(){
  $("lifeSleep").textContent=state.sleep+"%";
  $("lifeFood").textContent=state.food+"%";
  $("lifeDiscipline").textContent=state.discipline+"%";
  $("lifeBody").textContent=state.bodyMass+" kg";
  var arr=[];
  if(state.sleep<50)arr.push("Pouco sono reduz energia, reflexo e tomada de decisão.");
  if(state.food<50)arr.push("Alimentação ruim prejudica a forma física.");
  if(state.discipline<45)arr.push("O técnico está incomodado com sua disciplina.");
  if(state.bodyMass>60)arr.push("Seu peso atual reduz velocidade e resistência.");
  if(!arr.length)arr.push("Sua rotina está equilibrada.");
  $("lifeConsequences").innerHTML=arr.map(function(x){return '<div class="item"><small>'+x+'</small></div>'}).join("")
}
function createCareer(){
  state=createDefaultState();
  state.created=true;
  state.name=$("pName").value.trim()||"Novo Craque";
  state.position=$("pPosition").value;
  state.foot=$("pFoot").value;
  state.height=$("pHeight").value;
  state.number=clamp(parseInt($("pNumber").value||10,10),1,99);
  state.skin=$("pSkin").value;
  state.hair=$("pHair").value;
  state.history=[state.name+" foi aprovado na peneira da Academia Municipal."];
  state.news=["A torcida da base começa a conhecer o nome de "+state.name+"."];
  saveGame(false);
  showScreen("homeScreen")
}
function train(type){
  if(state.energy<12){toast("Energia insuficiente");return}
  var gains={};
  if(type==="shoot")gains={shoot:1,composure:1};
  if(type==="pass")gains={pass:1,vision:1};
  if(type==="dribble")gains={dribble:1,pace:1};
  if(type==="cross")gains={cross:1,pass:1};
  if(type==="defense")gains={marking:1,tackle:1};
  if(type==="physical")gains={pace:1,strength:1,stamina:1};
  var labels={shoot:"Finalização",pass:"Passe",dribble:"Drible",cross:"Cruzamento",defense:"Defesa",physical:"Físico"};
  Object.keys(gains).forEach(function(k){state.stats[k]=clamp(state.stats[k]+gains[k],1,99)});
  state.energy=clamp(state.energy-12,0,100);
  state.trainingLoad=clamp(state.trainingLoad+14,0,100);
  state.fitness=clamp(state.fitness+2,0,100);
  if(type==="physical")state.bodyMass=clamp(state.bodyMass+1,45,85);
  addHistory("Treino de "+labels[type]+" concluído.");
  saveGame(false);
  renderAll();
  toast(labels[type]+" evoluiu")
}
function lifeAction(type){
  if(type==="sleep"){
    state.sleep=clamp(state.sleep+12,0,100);state.energy=clamp(state.energy+16,0,100);state.confidence=clamp(state.confidence+2,0,100);
    addHistory("Você priorizou uma noite completa de sono.")
  }
  if(type==="food"){
    state.food=clamp(state.food+12,0,100);state.fitness=clamp(state.fitness+6,0,100);if(state.bodyMass>50)state.bodyMass--;
    addHistory("Você seguiu a dieta do clube.")
  }
  if(type==="party"){
    state.morale=clamp(state.morale+12,0,100);state.sleep=clamp(state.sleep-15,0,100);state.discipline=clamp(state.discipline-9,0,100);
    addHistory("Você saiu à noite antes de um treino.")
  }
  if(type==="barber"){
    state.beard=!state.beard;
    var colors=["#20150f","#5a341d","#d7b35a","#8b2518"];
    var idx=colors.indexOf(state.hair);
    state.hair=colors[(idx+1)%colors.length];
    addHistory("Você mudou o visual no barbeiro.")
  }
  saveGame(false);renderAll();toast("Decisão registrada")
}
function generateOffer(){
  var base=["União Paulista","Atlético do Vale","Nacional Azul","Porto Dourado"];
  var pro=["Capital FC","Aurora FC","Manchester Borough","Madrid Blanco","Milano Rosso"];
  var pool=state.age<18?base:pro;
  state.offers.push({
    club:pool[rand(0,pool.length-1)],
    salary:state.age<18?rand(200,700):rand(3000,22000),
    level:state.age<18?"Categoria de base":"Profissional"
  })
}
function advanceWeek(){
  state.week++;
  state.contractWeeks=Math.max(0,state.contractWeeks-1);
  state.energy=clamp(state.energy+28,0,100);
  state.trainingLoad=clamp(state.trainingLoad-15,0,100);
  state.sleep=clamp(state.sleep-2,0,100);
  state.food=clamp(state.food-2,0,100);
  if(state.sleep<45)state.energy=clamp(state.energy-10,0,100);
  if(state.trainingLoad>80&&chance(20)){
    state.injuryWeeks=rand(1,4);
    addHistory("Lesão muscular: afastado por "+state.injuryWeeks+" semanas.");
    addNews(state.name+" deixa o treino com dores musculares.")
  }
  if(state.injuryWeeks>0){state.injuryWeeks--;state.fitness=clamp(state.fitness-4,0,100)}
  if(state.week>24){
    state.week=1;state.season++;state.age++;updatePhase();
    addHistory("Temporada "+state.season+": agora com "+state.age+" anos.");
    if(state.age===18){
      state.club="Academia Municipal Profissional";
      state.competition="Liga Nacional";
      state.salary=2500;
      state.contractWeeks=48;
      addHistory("Primeiro contrato profissional assinado.");
      addNews(state.name+" é promovido ao elenco profissional.")
    }
    if(state.age>31){
      state.stats.pace=clamp(state.stats.pace-1,1,99);
      state.stats.stamina=clamp(state.stats.stamina-1,1,99)
    }
  }
  if(chance(28)&&state.reputation>4)generateOffer();
  if(chance(25))addNews([
    "O treinador testa um novo esquema tático.",
    "Olheiros acompanharão a próxima rodada.",
    "Uma nova promessa surgiu no clube rival.",
    "Torcedores pedem mais minutos para "+state.name+"."
  ][rand(0,3)]);
  state.match=null;
  saveGame(false);renderAll();toast("Semana avançada")
}
function bindOfferButtons(){
  var a=document.querySelectorAll("[data-accept]");
  var r=document.querySelectorAll("[data-reject]");
  for(var i=0;i<a.length;i++)a[i].onclick=function(){
    var idx=parseInt(this.getAttribute("data-accept"),10);
    var o=state.offers[idx];
    state.club=o.club;state.salary=o.salary;state.contractWeeks=48;state.offers=[];
    addHistory("Transferência concluída para "+o.club+".");
    addNews(state.name+" é anunciado pelo "+o.club+".");
    saveGame(false);renderAll();toast("Proposta aceita")
  };
  for(var j=0;j<r.length;j++)r[j].onclick=function(){
    var idx=parseInt(this.getAttribute("data-reject"),10);
    var o=state.offers[idx];
    state.offers.splice(idx,1);
    addHistory("Proposta do "+o.club+" recusada.");
    saveGame(false);renderAll();toast("Proposta recusada")
  }
}

/* GAME ENGINE */
var canvas=$("gameCanvas");
var ctx=canvas.getContext("2d");
var game={
  running:false,
  mode:"idle",
  possession:true,
  minute:0,
  home:0,
  away:0,
  rating:6.0,
  goals:0,
  assists:0,
  correct:0,
  touches:0,
  activeSeconds:0,
  activeLimit:11,
  situationIndex:0,
  situation:null,
  phaseTimer:0,
  nextCallTimer:0,
  player:{x:225,y:500,vx:0,vy:0,r:16,hasBall:true,sprinting:false},
  ball:{x:225,y:480,vx:0,vy:0,r:8,owner:"player"},
  teammates:[],
  opponents:[],
  keeper:{x:225,y:64,r:17},
  joystick:{active:false,dx:0,dy:0,pointer:null},
  pressed:{sprint:false},
  special:null,
  message:""
};

function resetMatchGame(){
  game.running=false;
  game.mode="idle";
  game.possession=true;
  game.minute=0;game.home=0;game.away=0;game.rating=6.0;game.goals=0;game.assists=0;game.correct=0;game.touches=0;
  game.activeSeconds=0;game.situationIndex=0;game.situation=null;game.phaseTimer=0;game.nextCallTimer=0;
  game.player={x:225,y:505,vx:0,vy:0,r:16,hasBall:true,sprinting:false};
  game.ball={x:225,y:482,vx:0,vy:0,r:8,owner:"player"};
  game.keeper={x:225,y:64,r:17};
  game.teammates=[];game.opponents=[];game.special=null;
  $("simulationOverlay").classList.remove("hidden");
  $("arcadeHud").classList.add("hidden");
  $("startMatchBtn").textContent="COMEÇAR PARTIDA";
  updateMatchHUD();
}
function renderMatchUI(){
  if(!state.match){
    state.match={
      opponent:["União FC","Estrela Azul","Atlético Jovem","Porto Dourado","Nacional"][rand(0,4)]
    }
  }
  $("matchTitle").textContent=state.club+" x "+state.match.opponent;
  $("hudHome").textContent=shortName(state.club);
  $("hudAway").textContent=shortName(state.match.opponent);
  updateMatchHUD()
}
function shortName(name){
  return name.split(" ")[0].toUpperCase().slice(0,10)
}
function startMatch(){
  resetMatchGame();
  $("simulationOverlay").classList.add("hidden");
  game.running=true;
  game.mode="simulation";
  game.nextCallTimer=2.5;
  setMatchMessage("<strong>1':</strong> A bola rola. A partida está sendo simulada.");
  $("hudStatus").textContent="Simulação";
  startCanvasLoop()
}
function callPlayer(){
  game.mode="active";
  game.activeSeconds=0;
  game.activeLimit=rand(8,12);
  var situations=buildSituations();
  game.situation=situations[game.situationIndex%situations.length];
  game.situationIndex++;
  game.possession=game.situation.possession;
  setupSituation(game.situation);
  $("arcadeHud").classList.remove("hidden");
  $("hudStatus").textContent="VOCÊ ESTÁ NO LANCE";
  setMatchMessage("<strong>"+game.minute+"':</strong> "+game.situation.text);
  updateContextButtons()
}
function buildSituations(){
  var arr=[
    {type:"attack",possession:true,text:"Você recebe entre as linhas. Conduza, passe, drible ou finalize.",start:{x:225,y:500}},
    {type:"wing",possession:true,text:"Você recebe aberto pela ponta. Há espaço para cruzar ou cortar para dentro.",start:{x:95,y:430}},
    {type:"counter",possession:true,text:"Contra-ataque! Seu time está em vantagem numérica.",start:{x:225,y:520}},
    {type:"defense",possession:false,text:"O adversário avança pela sua faixa. Marque, intercepte ou dê o bote.",start:{x:225,y:430}},
    {type:"crossDefense",possession:false,text:"O ponta adversário prepara o cruzamento. Feche o espaço.",start:{x:315,y:340}}
  ];
  if(game.minute>70&&Math.abs(game.home-game.away)<=1&&chance(25)){
    arr.unshift({type:"penalty",possession:true,text:"PÊNALTI! Você foi escolhido para a cobrança.",start:{x:225,y:470}})
  }else if(chance(18)){
    arr.unshift({type:"freekick",possession:true,text:"FALTA PERIGOSA! Você está na bola.",start:{x:225,y:420}})
  }
  return arr
}
function setupSituation(s){
  game.player.x=s.start.x;game.player.y=s.start.y;game.player.vx=0;game.player.vy=0;
  game.player.hasBall=s.possession;
  game.ball.owner=s.possession?"player":null;
  game.ball.x=game.player.x;game.ball.y=game.player.y-22;game.ball.vx=0;game.ball.vy=0;
  game.teammates=[];game.opponents=[];
  game.keeper={x:225,y:60,r:17};

  if(s.type==="attack"){
    game.teammates=[{x:110,y:380,r:14},{x:340,y:360,r:14}];
    game.opponents=[{x:190,y:310,r:15},{x:275,y:275,r:15},{x:125,y:250,r:15}]
  }
  if(s.type==="wing"){
    game.teammates=[{x:220,y:260,r:14},{x:310,y:225,r:14}];
    game.opponents=[{x:125,y:300,r:15},{x:205,y:235,r:15},{x:295,y:180,r:15}]
  }
  if(s.type==="counter"){
    game.teammates=[{x:120,y:390,r:14},{x:330,y:360,r:14}];
    game.opponents=[{x:195,y:285,r:15},{x:280,y:250,r:15}]
  }
  if(s.type==="defense"){
    game.teammates=[{x:120,y:470,r:14},{x:330,y:450,r:14}];
    game.opponents=[{x:225,y:310,r:15,hasBall:true},{x:120,y:220,r:15},{x:330,y:220,r:15}];
    game.ball.x=225;game.ball.y=290;game.ball.owner="opponent"
  }
  if(s.type==="crossDefense"){
    game.teammates=[{x:200,y:230,r:14},{x:280,y:220,r:14}];
    game.opponents=[{x:335,y:280,r:15,hasBall:true},{x:215,y:150,r:15},{x:275,y:150,r:15}];
    game.ball.x=335;game.ball.y=260;game.ball.owner="opponent"
  }
  if(s.type==="penalty"){
    game.opponents=[];game.teammates=[];game.player.x=225;game.player.y=470;game.ball.x=225;game.ball.y=445;game.ball.owner="player";
    game.special="penalty"
  }else if(s.type==="freekick"){
    game.opponents=[{x:170,y:260,r:15},{x:205,y:260,r:15},{x:240,y:260,r:15},{x:275,y:260,r:15}];
    game.teammates=[];game.player.x=225;game.player.y=430;game.ball.x=225;game.ball.y=405;game.ball.owner="player";
    game.special="freekick"
  }else game.special=null
}
function updateContextButtons(){
  var withBall=game.player.hasBall;
  var nearWing=game.player.x<120||game.player.x>330;
  if(withBall){
    $("contextPill").textContent=game.special==="penalty"?"PÊNALTI":game.special==="freekick"?"FALTA DIRETA":"COM A BOLA";
    $("btnPass").innerHTML="👟<small>"+(nearWing?"CRUZAR":"PASSE")+"</small>";
    $("btnSkill").innerHTML="✨<small>DRIBLE</small>";
    $("btnMain").innerHTML="⚽<small>CHUTE</small>";
    $("btnSprint").innerHTML="⚡<small>SPRINT</small>"
  }else{
    $("contextPill").textContent="SEM A BOLA";
    $("btnPass").innerHTML="🛡️<small>MARCAR</small>";
    $("btnSkill").innerHTML="🧠<small>INTERCEPTAR</small>";
    $("btnMain").innerHTML="💥<small>CARRINHO</small>";
    $("btnSprint").innerHTML="⚡<small>PRESSÃO</small>"
  }
}
function actionPower(attribute,difficulty,bonus){
  var base=state.stats[attribute]||50;
  var form=(state.fitness-50)*0.16;
  var energy=(state.energy-50)*0.12;
  var confidence=(state.confidence-50)*0.12;
  var user=bonus||0;
  return base+form+energy+confidence+user-difficulty+rand(-16,16)
}
function doPass(){
  if(game.mode!=="active")return;
  if(!game.player.hasBall){doMark();return}
  var nearWing=game.player.x<120||game.player.x>330;
  var target=findBestTeammate();
  if(!target){feedback("SEM OPÇÃO","#ff5d73");return}
  var attr=nearWing?"cross":"pass";
  var difficulty=distance(game.player,target)/12+nearestOpponentDistance(target)<55?10:0;
  var score=actionPower(attr,difficulty,12);
  if(score>52){
    game.correct++;game.rating=clamp(game.rating+.25,4,10);
    game.ball.owner=null;
    game.player.hasBall=false;
    game.ball.vx=(target.x-game.ball.x)/22;game.ball.vy=(target.y-game.ball.y)/22;
    if(nearWing&&target.y<260&&chance(clamp(score,20,85))){
      game.assists++;game.home++;state.assists++;feedback("ASSISTÊNCIA!","#2be08f");
      finishActiveMoment("Cruzamento perfeito e gol do seu time.")
    }else{
      feedback(nearWing?"CRUZAMENTO CERTO":"PASSE CERTO","#4da8ff");
      setTimeout(function(){
        if(game.mode==="active"){game.player.hasBall=true;game.ball.owner="player";game.ball.x=target.x;game.ball.y=target.y-22;game.player.x=target.x;game.player.y=target.y+20;updateContextButtons()}
      },500)
    }
  }else{
    game.rating=clamp(game.rating-.18,4,10);feedback("PASSE ERRADO","#ff5d73");
    finishActiveMoment("O passe foi interceptado.")
  }
}
function doSkill(){
  if(game.mode!=="active")return;
  if(!game.player.hasBall){doIntercept();return}
  var nearest=findNearestOpponent(game.player);
  var pressure=nearest?clamp(80-distance(game.player,nearest),0,55):0;
  var score=actionPower("dribble",pressure,10);
  if(score>50){
    game.correct++;game.rating=clamp(game.rating+.22,4,10);
    if(nearest){nearest.x+=game.player.x<nearest.x?45:-45;nearest.y+=35}
    game.player.y-=38;
    feedback("DRIBLE!","#b780ff")
  }else{
    game.rating=clamp(game.rating-.22,4,10);
    feedback("PERDEU A BOLA","#ff5d73");
    finishActiveMoment("O marcador venceu o duelo.")
  }
}
function doMain(){
  if(game.mode!=="active")return;
  if(!game.player.hasBall){doTackle();return}
  var distToGoal=Math.hypot(game.player.x-225,game.player.y-50);
  var difficulty=clamp(distToGoal/9,10,58);
  if(game.special==="penalty")difficulty=18;
  if(game.special==="freekick")difficulty=32;
  var userBonus=aimBonusFromPosition();
  var attr=game.special==="penalty"?"composure":"shoot";
  var score=actionPower(attr,difficulty,userBonus);
  game.ball.owner=null;game.player.hasBall=false;
  game.ball.vx=(225-game.ball.x)/20+rand(-2,2);game.ball.vy=(55-game.ball.y)/20;
  if(score>54){
    game.home++;game.goals++;state.goals++;game.correct++;game.rating=clamp(game.rating+.75,4,10);
    feedback("GOOOOL!","#ffd166");
    finishActiveMoment(game.special==="penalty"?"Pênalti convertido com muita pressão.":game.special==="freekick"?"Golaço de falta!":"Você finalizou e marcou.")
  }else if(score>40){
    game.rating=clamp(game.rating+.05,4,10);feedback("DEFENDEU!","#4da8ff");
    finishActiveMoment("O goleiro fez a defesa.")
  }else{
    game.rating=clamp(game.rating-.2,4,10);feedback("PARA FORA","#ff5d73");
    finishActiveMoment("A finalização saiu sem direção.")
  }
}
function doSprint(active){
  if(game.mode!=="active")return;
  game.pressed.sprint=active;
  game.player.sprinting=active;
  if(!game.player.hasBall&&active)$("contextPill").textContent="PRESSÃO"
}
function doMark(){
  var ballCarrier=game.opponents.find(function(o){return o.hasBall})||game.opponents[0];
  if(!ballCarrier)return;
  var d=distance(game.player,ballCarrier);
  if(d<70){game.correct++;game.rating=clamp(game.rating+.15,4,10);feedback("MARCAÇÃO FIRME","#4da8ff")}
  else feedback("APROXIME-SE","#ff9f43")
}
function doIntercept(){
  var ballCarrier=game.opponents.find(function(o){return o.hasBall})||game.opponents[0];
  if(!ballCarrier)return;
  var d=distance(game.player,ballCarrier);
  var score=actionPower("marking",d/3,10);
  if(score>50){
    game.player.hasBall=true;game.ball.owner="player";game.ball.x=game.player.x;game.ball.y=game.player.y-22;
    ballCarrier.hasBall=false;game.correct++;game.rating=clamp(game.rating+.3,4,10);feedback("INTERCEPTOU!","#2be08f");updateContextButtons()
  }else{game.rating=clamp(game.rating-.12,4,10);feedback("PASSOU POR VOCÊ","#ff5d73")}
}
function doTackle(){
  var ballCarrier=game.opponents.find(function(o){return o.hasBall})||game.opponents[0];
  if(!ballCarrier)return;
  var d=distance(game.player,ballCarrier);
  var score=actionPower("tackle",d/2,8);
  if(d>65){feedback("LONGE DEMAIS","#ff9f43");return}
  if(score>55){
    game.player.hasBall=true;game.ball.owner="player";game.ball.x=game.player.x;game.ball.y=game.player.y-22;
    ballCarrier.hasBall=false;game.correct++;game.rating=clamp(game.rating+.35,4,10);feedback("DESARME!","#2be08f");updateContextButtons()
  }else if(score<35){
    game.rating=clamp(game.rating-.35,4,10);feedback("FALTA!","#ff5d73");
    if(chance(18)){game.away++;finishActiveMoment("A falta originou um gol adversário.")}
    else finishActiveMoment("Falta cometida. O árbitro interrompe o jogo.")
  }else{feedback("NÃO PEGOU","#ff9f43")}
}
function findBestTeammate(){
  if(!game.teammates.length)return null;
  var best=game.teammates[0],bestScore=-999;
  game.teammates.forEach(function(t){
    var score=(650-t.y)-distance(game.player,t)*.4+nearestOpponentDistance(t)*.25;
    if(score>bestScore){best=t;bestScore=score}
  });
  return best
}
function nearestOpponentDistance(p){
  if(!game.opponents.length)return 999;
  return Math.min.apply(null,game.opponents.map(function(o){return distance(p,o)}))
}
function findNearestOpponent(p){
  if(!game.opponents.length)return null;
  var best=game.opponents[0],bd=distance(p,best);
  for(var i=1;i<game.opponents.length;i++){var d=distance(p,game.opponents[i]);if(d<bd){best=game.opponents[i];bd=d}}
  return best
}
function aimBonusFromPosition(){
  var centerPenalty=Math.abs(game.player.x-225)/8;
  var rangeBonus=clamp((430-game.player.y)/8,-10,20);
  return 18-centerPenalty+rangeBonus
}
function distance(a,b){return Math.hypot(a.x-b.x,a.y-b.y)}
function feedback(text,color){
  var el=$("actionFeedback");el.textContent=text;el.style.color=color||"#fff";el.classList.remove("show");void el.offsetWidth;el.classList.add("show")
}
function finishActiveMoment(text){
  if(game.mode!=="active")return;
  game.mode="simulation";
  game.player.sprinting=false;game.pressed.sprint=false;
  $("arcadeHud").classList.add("hidden");
  $("hudStatus").textContent="Simulação";
  setMatchMessage("<strong>"+game.minute+"':</strong> "+text+" A partida continua.");
  game.nextCallTimer=rand(2,4)
}
function finishMatch(){
  game.running=false;game.mode="finished";game.minute=90;
  $("arcadeHud").classList.add("hidden");
  $("hudStatus").textContent="Fim de jogo";
  setMatchMessage("<strong>Fim:</strong> "+state.club+" "+game.home+" x "+game.away+" "+state.match.opponent+". Sua nota: "+game.rating.toFixed(1)+".");
  state.matches++;state.goals+=0;state.assists+=0;
  state.energy=clamp(state.energy-18,0,100);state.fitness=clamp(state.fitness-6,0,100);
  if(game.rating>=7)state.reputation=clamp(state.reputation+1,0,100);
  state.confidence=clamp(state.confidence+(game.rating>=7?4:-2),0,100);
  addHistory("Jogo contra "+state.match.opponent+": "+game.home+" x "+game.away+", nota "+game.rating.toFixed(1)+".");
  addNews(state.club+" "+game.home+" x "+game.away+" "+state.match.opponent+".");
  saveGame(false);
  $("simulationOverlay").classList.remove("hidden");
  $("simulationOverlay").innerHTML='<div class="call-player">Fim de jogo</div><div class="rating-circle">'+game.rating.toFixed(1)+'</div><div class="result-score">'+game.home+' x '+game.away+'</div><p>'+game.goals+' gol(s), '+game.assists+' assistência(s) e '+game.correct+' ações certas.</p><button id="afterMatchBtn" class="btn gold" style="max-width:280px">CONTINUAR CARREIRA</button>';
  setTimeout(function(){
    var b=$("afterMatchBtn");
    if(b)b.onclick=function(){advanceWeek();showScreen("homeScreen")}
  },0);
  updateMatchHUD()
}
function setMatchMessage(html){$("matchMessage").innerHTML=html}
function updateMatchHUD(){
  $("hudScore").textContent=game.home+" - "+game.away;
  $("hudMinute").textContent=game.minute+"'";
  $("hudRating").textContent="Nota "+game.rating.toFixed(1);
  $("matchRating").textContent=game.rating.toFixed(1);
  $("matchGoals").textContent=game.goals;
  $("matchAssists").textContent=game.assists;
  $("matchCorrect").textContent=game.correct
}

function updateGame(dt){
  if(!game.running)return;
  if(game.mode==="simulation"){
    game.nextCallTimer-=dt;
    game.minute+=dt*3.2;
    if(game.minute>=90){game.minute=90;finishMatch();return}
    if(chance(dt*1.5)){
      if(chance(50))game.home+=chance(18)?1:0;
      else game.away+=chance(18)?1:0
    }
    if(game.nextCallTimer<=0)callPlayer()
  }else if(game.mode==="active"){
    game.activeSeconds+=dt;
    game.minute+=dt*.38;
    if(game.activeSeconds>=game.activeLimit){
      game.rating=clamp(game.rating-.12,4,10);
      feedback("TEMPO ESGOTADO","#ff5d73");
      finishActiveMoment("Você demorou e perdeu o momento da jogada.")
    }
    updatePlayerMovement(dt);
    updateAI(dt);
  }
  updateMatchHUD()
}
function updatePlayerMovement(dt){
  var joy=game.joystick;
  var mag=Math.min(1,Math.hypot(joy.dx,joy.dy)/45);
  var speed=(game.pressed.sprint?175:112)*(state.stats.pace/60)*(state.energy/100*.35+.7);
  if(mag>.05){
    game.player.vx=(joy.dx/45)*speed;
    game.player.vy=(joy.dy/45)*speed;
  }else{
    game.player.vx*=.78;game.player.vy*=.78
  }
  game.player.x=clamp(game.player.x+game.player.vx*dt,24,426);
  game.player.y=clamp(game.player.y+game.player.vy*dt,90,620);
  if(game.player.hasBall){
    game.ball.x=game.player.x;game.ball.y=game.player.y-22;game.ball.owner="player"
  }
  if(game.pressed.sprint)state.energy=clamp(state.energy-dt*.35,0,100)
}
function updateAI(dt){
  game.opponents.forEach(function(o){
    if(game.player.hasBall){
      var dx=game.player.x-o.x,dy=game.player.y-o.y,d=Math.hypot(dx,dy)||1;
      o.x+=dx/d*22*dt;o.y+=dy/d*22*dt;
      if(d<25&&chance(dt*22)){
        var duel=actionPower("dribble",22,0)-rand(0,25);
        if(duel<45){
          game.player.hasBall=false;game.ball.owner="opponent";o.hasBall=true;
          feedback("ROUBARAM A BOLA","#ff5d73");updateContextButtons()
        }
      }
    }else if(o.hasBall){
      o.y-=28*dt;
      game.ball.x=o.x;game.ball.y=o.y-20;
      if(o.y<120){
        if(chance(35))game.away++;
        finishActiveMoment("O adversário concluiu a jogada.")
      }
    }
  })
}
function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);
  drawPitch();
  drawEntities();
}
function drawPitch(){
  var w=canvas.width,h=canvas.height;
  ctx.fillStyle="#18754b";ctx.fillRect(0,0,w,h);
  for(var i=0;i<9;i++){
    ctx.fillStyle=i%2?"rgba(255,255,255,.025)":"rgba(0,0,0,.035)";
    ctx.fillRect(i*w/9,0,w/9,h)
  }
  ctx.strokeStyle="rgba(255,255,255,.72)";ctx.lineWidth=3;
  ctx.strokeRect(14,14,w-28,h-28);
  ctx.beginPath();ctx.moveTo(14,h/2);ctx.lineTo(w-14,h/2);ctx.stroke();
  ctx.beginPath();ctx.arc(w/2,h/2,58,0,Math.PI*2);ctx.stroke();
  ctx.strokeRect(120,14,210,120);
  ctx.strokeRect(160,14,130,58);
  ctx.strokeRect(150,h-134,150,120);
  ctx.fillStyle="rgba(255,255,255,.85)";
  ctx.fillRect(175,7,100,7)
}
function drawEntities(){
  drawKeeper(game.keeper.x,game.keeper.y);
  game.teammates.forEach(function(t){drawPlayer(t.x,t.y,"#2be08f",false)});
  game.opponents.forEach(function(o){drawPlayer(o.x,o.y,"#ef4f63",o.hasBall)});
  drawPlayer(game.player.x,game.player.y,"#4da8ff",game.player.hasBall,true);
  drawBall(game.ball.x,game.ball.y)
}
function drawPlayer(x,y,color,hasBall,isUser){
  ctx.save();
  ctx.shadowColor="rgba(0,0,0,.35)";ctx.shadowBlur=8;ctx.shadowOffsetY=4;
  ctx.fillStyle=color;ctx.beginPath();ctx.arc(x,y,16,0,Math.PI*2);ctx.fill();
  ctx.restore();
  ctx.strokeStyle=isUser?"#fff":"rgba(255,255,255,.5)";ctx.lineWidth=isUser?3:1.5;ctx.beginPath();ctx.arc(x,y,16,0,Math.PI*2);ctx.stroke();
  if(isUser){
    ctx.fillStyle="#fff";ctx.font="bold 11px Arial";ctx.textAlign="center";ctx.fillText(String(state.number),x,y+4)
  }
}
function drawKeeper(x,y){
  ctx.fillStyle="#ffd166";ctx.beginPath();ctx.arc(x,y,17,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle="#fff";ctx.lineWidth=2;ctx.stroke()
}
function drawBall(x,y){
  ctx.fillStyle="#fff";ctx.beginPath();ctx.arc(x,y,8,0,Math.PI*2);ctx.fill();
  ctx.fillStyle="#111";ctx.beginPath();ctx.arc(x-2,y-2,2.5,0,Math.PI*2);ctx.fill()
}
function gameLoop(ts){
  if(!lastFrame)lastFrame=ts;
  var dt=Math.min(.033,(ts-lastFrame)/1000);
  lastFrame=ts;
  updateGame(dt);draw();
  animationId=requestAnimationFrame(gameLoop)
}
function startCanvasLoop(){
  if(animationId)return;
  lastFrame=0;
  animationId=requestAnimationFrame(gameLoop)
}

/* JOYSTICK */
var joyBase=$("joystickBase"),joyStick=$("joystickStick");
function joystickPoint(ev){
  var t=ev.touches?ev.touches[0]:ev;
  var r=joyBase.getBoundingClientRect();
  return{x:t.clientX-(r.left+r.width/2),y:t.clientY-(r.top+r.height/2)}
}
function joyStart(ev){ev.preventDefault();game.joystick.active=true;joyMove(ev)}
function joyMove(ev){
  if(!game.joystick.active)return;
  ev.preventDefault();
  var p=joystickPoint(ev),d=Math.hypot(p.x,p.y),max=39;
  if(d>max){p.x=p.x/d*max;p.y=p.y/d*max}
  game.joystick.dx=p.x;game.joystick.dy=p.y;
  joyStick.style.transform="translate("+p.x+"px,"+p.y+"px)"
}
function joyEnd(ev){
  if(ev)ev.preventDefault();
  game.joystick.active=false;game.joystick.dx=0;game.joystick.dy=0;
  joyStick.style.transform="translate(0,0)"
}

/* BIND */
function bind(){
  $("newCareerBtn").onclick=createCareer;
  $("continueBtn").onclick=function(){if(loadGame())showScreen("homeScreen")};
  $("saveBtn").onclick=function(){saveGame(true)};
  $("startMatchBtn").onclick=startMatch;
  $("advanceWeekBtn").onclick=advanceWeek;

  var gos=document.querySelectorAll("[data-go]");
  for(var i=0;i<gos.length;i++)gos[i].onclick=function(){showScreen(this.getAttribute("data-go"))};
  var backs=document.querySelectorAll("[data-back]");
  for(var j=0;j<backs.length;j++)backs[j].onclick=function(){showScreen("homeScreen")};
  var navs=document.querySelectorAll("[data-nav]");
  for(var n=0;n<navs.length;n++)navs[n].onclick=function(){showScreen(this.getAttribute("data-nav"))};
  var trains=document.querySelectorAll("[data-train]");
  for(var t=0;t<trains.length;t++)trains[t].onclick=function(){train(this.getAttribute("data-train"))};
  var lifes=document.querySelectorAll("[data-life]");
  for(var l=0;l<lifes.length;l++)lifes[l].onclick=function(){lifeAction(this.getAttribute("data-life"))};

  joyBase.addEventListener("touchstart",joyStart,{passive:false});
  document.addEventListener("touchmove",joyMove,{passive:false});
  document.addEventListener("touchend",joyEnd,{passive:false});
  joyBase.addEventListener("mousedown",joyStart);
  document.addEventListener("mousemove",joyMove);
  document.addEventListener("mouseup",joyEnd);

  $("btnPass").addEventListener("touchstart",function(e){e.preventDefault();doPass()},{passive:false});
  $("btnSkill").addEventListener("touchstart",function(e){e.preventDefault();doSkill()},{passive:false});
  $("btnMain").addEventListener("touchstart",function(e){e.preventDefault();doMain()},{passive:false});
  $("btnSprint").addEventListener("touchstart",function(e){e.preventDefault();doSprint(true)},{passive:false});
  $("btnSprint").addEventListener("touchend",function(e){e.preventDefault();doSprint(false)},{passive:false});

  $("btnPass").onclick=doPass;
  $("btnSkill").onclick=doSkill;
  $("btnMain").onclick=doMain;
  $("btnSprint").onmousedown=function(){doSprint(true)};
  $("btnSprint").onmouseup=function(){doSprint(false)};
  $("btnSprint").onmouseleave=function(){doSprint(false)};
}

bind();
resetMatchGame();
draw();
if(safeHasSave())$("continueBtn").classList.remove("hidden");

window.onerror=function(msg,src,line){
  alert("Erro no jogo: "+msg+" (linha "+line+")")
};

})();
</script>
</body>
</html>
