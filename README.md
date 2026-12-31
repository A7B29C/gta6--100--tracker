
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GTA VI — 100% Tracker</title>
<style>
:root{
 --pink:#ff35c8;--cyan:#00eaff;--purple:#8b35ff;
 --bg:#090713;--panel:#171126;--muted:#aaa1bd;
}
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;
 background:radial-gradient(ellipse at top,#281044 0%,#090713 65%);
 color:white;font-family:Arial,sans-serif;
}
header{
 position:sticky;top:0;z-index:10;padding:14px 5%;
 background:#100b1ded;border-bottom:1px solid #ff35c866;
 box-shadow:0 0 18px #ff35c833;
}
.topline{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.logo{font-size:23px;font-weight:900;letter-spacing:2px;color:var(--pink);text-shadow:0 0 12px var(--pink)}
button,input{font:inherit}
button{
 border:1px solid var(--pink);color:white;background:#211331;
 padding:10px 15px;border-radius:8px;cursor:pointer;transition:.2s;
}
button:hover{background:#49205b;box-shadow:0 0 12px #ff35c877}
.progress-wrap{margin-top:12px}
.progress-info{display:flex;justify-content:space-between;color:var(--cyan);font-size:13px;margin-bottom:6px}
.progress{height:10px;background:#30243f;border-radius:20px;overflow:hidden}
.progress-fill{
 height:100%;width:0%;
 background:linear-gradient(90deg,var(--pink),var(--purple),var(--cyan));
 box-shadow:0 0 12px var(--pink);transition:width .3s;
}
main{width:min(1100px,92%);margin:35px auto}
h1,h2{text-align:center;color:var(--cyan);text-shadow:0 0 12px #00eaff88}
.subtitle{text-align:center;color:var(--muted);margin-bottom:30px}
.menu-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.category-card{
 min-height:145px;padding:23px;background:linear-gradient(145deg,#21152f,#100c1d);
 border:1px solid #a33aff88;border-radius:14px;cursor:pointer;transition:.2s;
}
.category-card:hover{transform:translateY(-4px);border-color:var(--pink);box-shadow:0 0 20px #ff35c844}
.category-card h3{color:var(--pink);margin:0 0 12px}
.category-card p{color:var(--muted);font-size:14px}
.card-progress{color:var(--cyan)!important}
.hidden{display:none!important}
.back{margin-bottom:20px}
.toolbar{display:flex;gap:10px;flex-wrap:wrap;margin:20px 0}
.toolbar input{
 flex:1;min-width:180px;padding:11px;background:#120d20;color:white;
 border:1px solid #70418d;border-radius:8px;
}
.filter.active{background:var(--pink);color:#16091c}
.objective{
 display:flex;align-items:center;gap:13px;padding:15px;margin:9px 0;
 border-radius:9px;background:#171126;border:1px solid #3c2853;
}
.objective.done{border-color:#00eaff88;opacity:.7}
.objective label{flex:1;cursor:pointer}
.objective input{
 appearance:none;width:22px;height:22px;flex-shrink:0;
 border:2px solid var(--pink);border-radius:5px;background:#0c0815;cursor:pointer;
 box-shadow:0 0 7px #ff35c855;
}
.objective input:checked{background:linear-gradient(135deg,var(--pink),var(--purple));border-color:var(--cyan)}
.objective input:checked::after{
 content:"✓";display:block;color:white;font-weight:bold;text-align:center;line-height:18px;
}
.objective.done label{text-decoration:line-through;color:#aaa}
.stats-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:15px}
.stat-card{padding:20px;border:1px solid #7541a2;background:var(--panel);border-radius:12px}
.stat-card strong{color:var(--pink);font-size:23px}
.stat-card p{color:var(--muted)}
.reward{padding:18px;background:var(--panel);border:1px solid #53366e;border-radius:10px;margin:12px 0}
.reward.unlocked{border-color:var(--cyan);box-shadow:0 0 12px #00eaff33}
.reward strong{color:var(--pink)}
.map-panel{padding:12px;background:#171126;border:1px solid #ff35c8;border-radius:14px;box-shadow:0 0 18px #ff35c833}
#mapFrame{width:100%;height:70vh;min-height:480px;border:0;border-radius:9px;background:#100b1b}
.map-note{padding:15px;color:var(--muted);background:var(--panel);border-radius:10px;margin-top:15px;line-height:1.6}
.map-link{color:var(--cyan)}
.modal-bg{
 position:fixed;inset:0;z-index:30;display:flex;align-items:center;
 justify-content:center;padding:20px;background:#05030bd9;
}
.modal{
 width:min(420px,100%);padding:25px;text-align:center;
 border:1px solid var(--pink);border-radius:15px;
 background:linear-gradient(145deg,#28103c,#100b20);box-shadow:0 0 25px #ff35c855;
}
.modal h2{color:var(--pink)}
.modal p{color:var(--cyan)}
.modal-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap}
.sound-control{font-size:13px;color:var(--muted)}
footer{text-align:center;color:#756b88;padding:30px 10px;font-size:12px}
@media(max-width:600px){
 .logo{font-size:18px}
 header{padding:12px 4%}
 .objective{padding:12px}
 #mapFrame{height:65vh;min-height:420px}
}
</style>
</head>
<body>

<header>
 <div class="topline">
  <div class="logo">GTA VI — 100% TRACKER</div>
  <div>
   <button onclick="showPage('home')" id="homeBtn">Accueil</button>
   <button onclick="showPage('stats')" id="statsBtn">Stats</button>
   <button onclick="showPage('rewards')" id="statsBtn2">Récompenses</button>
   <button onclick="toggleSounds()" id="soundBtn">🔊 Sons : ON</button>
  </div>
 </div>
 <div class="progress-wrap">
  <div class="progress-info">
   <span id="overallLabel">Progression totale</span>
   <span id="overallPercent">0%</span>
  </div>
  <div class="progress"><div class="progress-fill" id="overallFill"></div></div>
 </div>
</header>

<main>
 <section id="homePage">
  <h1 id="mainTitle">Objectif : 100%</h1>
  <p class="subtitle" id="mainSubtitle">Suis ta progression dans Leonida et Vice City.</p>
  <div class="menu-grid" id="categoryGrid"></div>
  <div style="text-align:center;margin-top:30px">
   <button onclick="showPage('map')" id="mapBtn">🗺 Carte de GTA VI</button>
   <button onclick="openReset()" id="resetBtn">Réinitialiser</button>
   <button onclick="openLanguage()" id="languageBtn">🌐 Langue : Français</button>
  </div>
 </section>

 <section id="categoryPage" class="hidden">
  <button class="back" onclick="showPage('home')" id="backBtn">← Retour</button>
  <h2 id="categoryTitle"></h2>
  <div class="toolbar">
   <input id="searchInput" placeholder="Rechercher un objectif..." oninput="renderObjectives()">
   <button class="filter active" onclick="setFilter('all',this)" id="allBtn">Tout</button>
   <button class="filter" onclick="setFilter('todo',this)" id="todoBtn">À faire</button>
   <button class="filter" onclick="setFilter('done',this)" id="doneBtn">Terminés</button>
  </div>
  <div id="objectiveList"></div>
 </section>

 <section id="statsPage" class="hidden">
  <button class="back" onclick="showPage('home')" id="statsBack">← Retour</button>
  <h2 id="statsTitle">Statistiques</h2>
  <div class="stats-grid" id="statsGrid"></div>
 </section>

 <section id="rewardsPage" class="hidden">
  <button class="back" onclick="showPage('home')" id="rewardsBack">← Retour</button>
  <h2 id="rewardsTitle">Récompenses</h2>
  <div id="rewardList"></div>
 </section>

 <section id="mapPage" class="hidden">
  <button class="back" onclick="showPage('home')" id="mapBack">← Retour</button>
  <h2 id="mapTitle">Carte communautaire de GTA VI</h2>
  <div class="map-panel">
   <iframe id="mapFrame" title="Carte interactive communautaire de Leonida"
    src="https://leonida-city.com/en/map" loading="lazy" allowfullscreen></iframe>
  </div>
  <div class="map-note" id="mapNote">
   Cette carte est un projet communautaire indépendant.
   Les emplacements peuvent être approximatifs et évoluer.
   Si elle ne s'affiche pas dans cette fenêtre, ouvre-la directement :
   <br><br>
   <a class="map-link" href="https://leonida-city.com/en/map" target="_blank" rel="noopener">
    Ouvrir la carte interactive de Leonida ↗
   </a>
  </div>
 </section>
</main>

<footer>GTA VI 100% TRACKER — Projet de fan non officiel</footer>

<div class="modal-bg hidden" id="modalBg">
 <div class="modal">
  <h2 id="modalTitle">Réinitialiser la progression ?</h2>
  <p id="modalText">Cette action supprimera tous tes objectifs cochés.</p>
  <div class="modal-actions">
   <button onclick="confirmReset()" id="confirmBtn">Confirmer</button>
   <button onclick="closeModal()" id="cancelBtn">Annuler</button>
  </div>
 </div>
</div>

<div class="modal-bg hidden" id="languageBg">
 <div class="modal">
  <h2 id="languageTitle">Choisir une langue</h2>
  <div class="modal-actions">
   <button onclick="setLanguage('fr')">🇫🇷 Français</button>
   <button onclick="setLanguage('en')">🇬🇧 English</button>
   <button onclick="setLanguage('es')">🇪🇸 Español</button>
   <button onclick="setLanguage('de')">🇩🇪 Deutsch</button>
  </div>
  <div style="margin-top:20px">
   <button onclick="closeLanguage()" id="languageClose">Fermer</button>
  </div>
 </div>
</div>

<script>
const categories=[
{id:"exploration",icon:"🌴",names:{fr:"Exploration",en:"Exploration",es:"Exploración",de:"Erkundung"},tasks:[
["Découvrir Vice City","Discover Vice City","Descubrir Vice City","Vice City entdecken"],
["Explorer les Keys","Explore the Keys","Explorar los Cayos","Die Keys erkunden"],
["Découvrir les zones rurales","Discover rural areas","Descubrir zonas rurales","Ländliche Gebiete entdecken"],
["Explorer les plages","Explore the beaches","Explorar las playas","Strände erkunden"],
["Visiter les quartiers principaux","Visit the main districts","Visitar los distritos principales","Die Hauptviertel besuchen"],
["Découvrir les routes côtières","Discover coastal roads","Descubrir las carreteras costeras","Küstenstraßen entdecken"],
["Explorer les marécages","Explore the wetlands","Explorar los pantanos","Sumpfgebiete erkunden"],
["Visiter les points de vue","Visit viewpoints","Visitar miradores","Aussichtspunkte besuchen"]]},
{id:"collectibles",icon:"💎",names:{fr:"Objets à collectionner",en:"Collectibles",es:"Coleccionables",de:"Sammelobjekte"},tasks:[
["Trouver les objets cachés","Find hidden items","Encontrar objetos ocultos","Versteckte Gegenstände finden"],
["Trouver les trésors","Find treasures","Encontrar tesoros","Schätze finden"],
["Photographier les lieux remarquables","Photograph notable places","Fotografiar lugares destacados","Sehenswürdigkeiten fotografieren"],
["Découvrir les objets rares","Discover rare items","Descubrir objetos raros","Seltene Gegenstände entdecken"],
["Trouver les souvenirs","Find souvenirs","Encontrar recuerdos","Souvenirs finden"],
["Compléter les collections","Complete collections","Completar colecciones","Sammlungen vervollständigen"]]},
{id:"missions",icon:"🎯",names:{fr:"Missions",en:"Missions",es:"Misiones",de:"Missionen"},tasks:[
["Terminer les missions principales","Complete main missions","Completar misiones principales","Hauptmissionen abschließen"],
["Terminer les missions secondaires","Complete side missions","Completar misiones secundarias","Nebenmissionen abschließen"],
["Terminer les activités optionnelles","Complete optional activities","Completar actividades opcionales","Optionale Aktivitäten abschließen"],
["Découvrir les rencontres aléatoires","Discover random encounters","Descubrir encuentros aleatorios","Zufallsbegegnungen entdecken"],
["Terminer les défis","Complete challenges","Completar desafíos","Herausforderungen abschließen"],
["Obtenir les meilleures évaluations","Get the best ratings","Obtener las mejores calificaciones","Die besten Bewertungen erhalten"]]},
{id:"fauna",icon:"🐊",names:{fr:"Faune",en:"Wildlife",es:"Fauna",de:"Tierwelt"},tasks:[
["Observer les animaux sauvages","Observe wildlife","Observar animales salvajes","Wildtiere beobachten"],
["Photographier les oiseaux","Photograph birds","Fotografiar aves","Vögel fotografieren"],
["Découvrir les animaux marins","Discover sea animals","Descubrir animales marinos","Meerestiere entdecken"],
["Observer les reptiles","Observe reptiles","Observar reptiles","Reptilien beobachten"],
["Découvrir les espèces rares","Discover rare species","Descubrir especies raras","Seltene Arten entdecken"]]},
{id:"vehicles",icon:"🚗",names:{fr:"Véhicules",en:"Vehicles",es:"Vehículos",de:"Fahrzeuge"},tasks:[
["Découvrir les différents véhicules","Discover different vehicles","Descubrir distintos vehículos","Verschiedene Fahrzeuge entdecken"],
["Essayer les véhicules terrestres","Try land vehicles","Probar vehículos terrestres","Landfahrzeuge ausprobieren"],
["Essayer les bateaux","Try boats","Probar barcos","Boote ausprobieren"],
["Essayer les véhicules aériens","Try aircraft","Probar vehículos aéreos","Luftfahrzeuge ausprobieren"],
["Participer aux courses","Take part in races","Participar en carreras","An Rennen teilnehmen"],
["Découvrir les véhicules rares","Discover rare vehicles","Descubrir vehículos raros","Seltene Fahrzeuge entdecken"]]},
{id:"misc",icon:"⭐",names:{fr:"Divers",en:"Miscellaneous",es:"Varios",de:"Sonstiges"},tasks:[
["Acheter des propriétés","Buy properties","Comprar propiedades","Immobilien kaufen"],
["Visiter les commerces","Visit shops","Visitar tiendas","Geschäfte besuchen"],
["Participer aux activités sportives","Take part in sports activities","Participar en actividades deportivas","An Sportaktivitäten teilnehmen"],
["Découvrir les mini-jeux","Discover mini-games","Descubrir minijuegos","Minispiele entdecken"],
["Compléter les défis quotidiens","Complete daily challenges","Completar desafíos diarios","Tägliche Herausforderungen abschließen"],
["Trouver les lieux secrets","Find secret locations","Encontrar lugares secretos","Geheime Orte finden"]]}
];

const ui={
fr:{home:"Accueil",stats:"Stats",rewards:"Récompenses",total:"Progression totale",title:"Objectif : 100%",subtitle:"Suis ta progression dans Leonida et Vice City.",map:"🗺 Carte de GTA VI",reset:"Réinitialiser",language:"🌐 Langue : Français",back:"← Retour",search:"Rechercher un objectif...",all:"Tout",todo:"À faire",done:"Terminés",statsTitle:"Statistiques",rewardsTitle:"Récompenses",mapTitle:"Carte communautaire de GTA VI",modalTitle:"Réinitialiser la progression ?",modalText:"Cette action supprimera tous tes objectifs cochés.",confirm:"Confirmer",cancel:"Annuler",languageTitle:"Choisir une langue",close:"Fermer",completed:"terminés",remaining:"restants",empty:"Aucun objectif trouvé.",soundOn:"🔊 Sons : ON",soundOff:"🔇 Sons : OFF",rewardNames:["Premier pas","À mi-chemin","Presque terminé","100% atteint"],rewardDesc:["Atteindre 25% de progression","Atteindre 50% de progression","Atteindre 75% de progression","Atteindre 100% de progression"],mapNote:"Cette carte est un projet communautaire indépendant. Les emplacements peuvent être approximatifs et évoluer."},
en:{home:"Home",stats:"Stats",rewards:"Rewards",total:"Overall progress",title:"Goal: 100%",subtitle:"Track your progress across Leonida and Vice City.",map:"🗺 GTA VI Map",reset:"Reset",language:"🌐 Language: English",back:"← Back",search:"Search objectives...",all:"All",todo:"To do",done:"Completed",statsTitle:"Statistics",rewardsTitle:"Rewards",mapTitle:"GTA VI Community Map",modalTitle:"Reset progress?",modalText:"This will erase all checked objectives.",confirm:"Confirm",cancel:"Cancel",languageTitle:"Choose a language",close:"Close",completed:"completed",remaining:"remaining",empty:"No objectives found.",soundOn:"🔊 Sounds: ON",soundOff:"🔇 Sounds: OFF",rewardNames:["First steps","Halfway there","Almost done","100% reached"],rewardDesc:["Reach 25% progress","Reach 50% progress","Reach 75% progress","Reach 100% progress"],mapNote:"This is an independent community project. Locations may be approximate and may change."},
es:{home:"Inicio",stats:"Estadísticas",rewards:"Recompensas",total:"Progreso total",title:"Objetivo: 100%",subtitle:"Sigue tu progreso por Leonida y Vice City.",map:"🗺 Mapa de GTA VI",reset:"Reiniciar",language:"🌐 Idioma: Español",back:"← Volver",search:"Buscar objetivos...",all:"Todo",todo:"Pendientes",done:"Completados",statsTitle:"Estadísticas",rewardsTitle:"Recompensas",mapTitle:"Mapa comunitario de GTA VI",modalTitle:"¿Reiniciar progreso?",modalText:"Se eliminarán todos los objetivos marcados.",confirm:"Confirmar",cancel:"Cancelar",languageTitle:"Elegir idioma",close:"Cerrar",completed:"completados",remaining:"restantes",empty:"No se encontraron objetivos.",soundOn:"🔊 Sonidos: ON",soundOff:"🔇 Sonidos: OFF",rewardNames:["Primeros pasos","A mitad de camino","Casi terminado","100% conseguido"],rewardDesc:["Alcanzar el 25%","Alcanzar el 50%","Alcanzar el 75%","Alcanzar el 100%"],mapNote:"Este es un proyecto comunitario independiente. Las ubicaciones pueden ser aproximadas y cambiar."},
de:{home:"Startseite",stats:"Statistik",rewards:"Belohnungen",total:"Gesamtfortschritt",title:"Ziel: 100%",subtitle:"Verfolge deinen Fortschritt in Leonida und Vice City.",map:"🗺 GTA VI Karte",reset:"Zurücksetzen",language:"🌐 Sprache: Deutsch",back:"← Zurück",search:"Ziele suchen...",all:"Alle",todo:"Offen",done:"Erledigt",statsTitle:"Statistik",rewardsTitle:"Belohnungen",mapTitle:"GTA VI Community-Karte",modalTitle:"Fortschritt zurücksetzen?",modalText:"Alle erledigten Ziele werden gelöscht.",confirm:"Bestätigen",cancel:"Abbrechen",languageTitle:"Sprache wählen",close:"Schließen",completed:"erledigt",remaining:"übrig",empty:"Keine Ziele gefunden.",soundOn:"🔊 Ton: EIN",soundOff:"🔇 Ton: AUS",rewardNames:["Erste Schritte","Halbzeit","Fast geschafft","100% erreicht"],rewardDesc:["25% Fortschritt erreichen","50% Fortschritt erreichen","75% Fortschritt erreichen","100% Fortschritt erreichen"],mapNote:"Dies ist ein unabhängiges Community-Projekt. Die Standorte können ungefähr sein und sich ändern."}
};

/* SONS */
let soundsEnabled=localStorage.getItem("gta6Sounds")!=="off";

function playSound(type="click"){
 if(!soundsEnabled)return;
 try{
  const AudioContext=window.AudioContext||window.webkitAudioContext;
  if(!AudioContext)return;
  const ctx=new AudioContext();
  const oscillator=ctx.createOscillator();
  const gain=ctx.createGain();
  const sounds={
   click:{frequency:500,duration:0.06},
   check:{frequency:760,duration:0.13},
   reward:{frequency:950,duration:0.25},
   reset:{frequency:300,duration:0.12}
  };
  const s=sounds[type]||sounds.click;
  oscillator.connect(gain);
  gain.connect(ctx.destination);
  oscillator.frequency.setValueAtTime(s.frequency,ctx.currentTime);
  if(type==="reward"){
   oscillator.frequency.exponentialRampToValueAtTime(1300,ctx.currentTime+s.duration);
  }
  gain.gain.setValueAtTime(0.07,ctx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+s.duration);
  oscillator.start();
  oscillator.stop(ctx.currentTime+s.duration);
  oscillator.onended=()=>ctx.close();
 }catch(e){}
}

function toggleSounds(){
 soundsEnabled=!soundsEnabled;
 localStorage.setItem("gta6Sounds",soundsEnabled?"on":"off");
 updateSoundButton();
 if(soundsEnabled)playSound("click");
}
function updateSoundButton(){
 document.getElementById("soundBtn").textContent=
  soundsEnabled?t("soundOn"):t("soundOff");
}

let language=localStorage.getItem("gta6Language")||"fr";
let progress=JSON.parse(localStorage.getItem("gta6TrackerProgress")||"{}");
let currentCategory=null;
let currentFilter="all";

function t(key){return ui[language][key]}
function taskName(task){return task[["fr","en","es","de"].indexOf(language)]}
function allTasks(){return categories.flatMap(c=>c.tasks.map((task,i)=>({id:c.id+"_"+i,category:c,task})));}
function isDone(id){return !!progress[id]}
function totals(){
 const tasks=allTasks();
 const completed=tasks.filter(x=>isDone(x.id)).length;
 return {total:tasks.length,completed,percent:tasks.length?Math.round(completed/tasks.length*100):0};
}
function categoryTotals(category){
 const completed=category.tasks.filter((_,i)=>isDone(category.id+"_"+i)).length;
 return {total:category.tasks.length,completed,percent:Math.round(completed/category.tasks.length*100)};
}
function save(){
 localStorage.setItem("gta6TrackerProgress",JSON.stringify(progress));
 updateProgress();
}
function updateProgress(){
 const data=totals();
 document.getElementById("overallPercent").textContent=data.percent+"%";
 document.getElementById("overallFill").style.width=data.percent+"%";
 document.getElementById("overallLabel").textContent=t("total");
 renderCategories();
}
function renderCategories(){
 document.getElementById("categoryGrid").innerHTML=categories.map(c=>{
  const d=categoryTotals(c);
  return `<div class="category-card" onclick="openCategory('${c.id}')">
   <h3>${c.icon} ${c.names[language]}</h3>
   <p class="card-progress">${d.completed}/${d.total} — ${d.percent}%</p>
   <div class="progress"><div class="progress-fill" style="width:${d.percent}%"></div></div>
  </div>`;
 }).join("");
}
function showPage(page){
 playSound("click");
 ["home","category","stats","rewards","map"].forEach(p=>{
  document.getElementById(p+"Page").classList.toggle("hidden",p!==page);
 });
 if(page==="stats")renderStats();
 if(page==="rewards")renderRewards();
 if(page==="home")renderCategories();
}
function openCategory(id){
 playSound("click");
 currentCategory=categories.find(c=>c.id===id);
 currentFilter="all";
 document.getElementById("searchInput").value="";
 document.getElementById("categoryTitle").textContent=currentCategory.names[language];
 document.querySelectorAll(".filter").forEach(b=>b.classList.remove("active"));
 document.getElementById("allBtn").classList.add("active");
 renderObjectives();
 showPage("category");
}
function setFilter(filter,button){
 playSound("click");
 currentFilter=filter;
 document.querySelectorAll(".filter").forEach(b=>b.classList.remove("active"));
 button.classList.add("active");
 renderObjectives();
}
function renderObjectives(){
 if(!currentCategory)return;
 const query=document.getElementById("searchInput").value.toLowerCase();
 const items=currentCategory.tasks.map((task,i)=>({task,id:currentCategory.id+"_"+i}));
 const filtered=items.filter(x=>{
  const done=isDone(x.id);
  return taskName(x.task).toLowerCase().includes(query)&&
   (currentFilter==="all"||(currentFilter==="done"&&done)||(currentFilter==="todo"&&!done));
 });
 document.getElementById("objectiveList").innerHTML=filtered.length?
  filtered.map(x=>`
   <div class="objective ${isDone(x.id)?"done":""}">
    <input type="checkbox" ${isDone(x.id)?"checked":""} onchange="toggleTask('${x.id}',this.checked)">
    <label onclick="toggleTask('${x.id}',${!isDone(x.id)})">${taskName(x.task)}</label>
   </div>`).join(""):`<p style="text-align:center;color:#aaa">${t("empty")}</p>`;
}
function toggleTask(id,checked){
 if(checked)progress[id]=true;else delete progress[id];
 save();
 playSound(checked?"check":"click");
 renderObjectives();
}
function renderStats(){
 const data=totals();
 document.getElementById("statsGrid").innerHTML=`
  <div class="stat-card"><strong>${data.percent}%</strong><p>${t("total")}</p></div>
  <div class="stat-card"><strong>${data.completed}/${data.total}</strong><p>${t("completed")}</p></div>
  <div class="stat-card"><strong>${data.total-data.completed}</strong><p>${t("remaining")}</p></div>
  ${categories.map(c=>{
   const d=categoryTotals(c);
   return `<div class="stat-card"><strong>${d.percent}%</strong>
    <p>${c.names[language]}</p>
    <div class="progress"><div class="progress-fill" style="width:${d.percent}%"></div></div>
    <small>${d.completed}/${d.total}</small></div>`;
  }).join("")}`;
}
function renderRewards(){
 const p=totals().percent;
 const thresholds=[25,50,75,100];
 document.getElementById("rewardList").innerHTML=thresholds.map((v,i)=>`
  <div class="reward ${p>=v?"unlocked":""}">
   <strong>${p>=v?"🏆":"🔒"} ${ui[language].rewardNames[i]} — ${v}%</strong>
   <p>${ui[language].rewardDesc[i]}</p>
  </div>`).join("");
}
function openReset(){
 playSound("click");
 document.getElementById("modalBg").classList.remove("hidden");
}
function closeModal(){
 playSound("click");
 document.getElementById("modalBg").classList.add("hidden");
}
function confirmReset(){
 progress={};save();closeModal();
 playSound("reset");
 if(currentCategory)renderObjectives();
 renderStats();renderRewards();
}
function openLanguage(){
 playSound("click");
 document.getElementById("languageBg").classList.remove("hidden");
}
function closeLanguage(){
 playSound("click");
 document.getElementById("languageBg").classList.add("hidden");
}
function setLanguage(lang){
 language=lang;localStorage.setItem("gta6Language",lang);
 closeLanguage();updateLanguage();
}
function updateLanguage(){
 const keys={
  home:"homeBtn",stats:"statsBtn",rewards:"statsBtn2",
  title:"mainTitle",subtitle:"mainSubtitle",map:"mapBtn",
  reset:"resetBtn",language:"languageBtn",back:"backBtn",
  all:"allBtn",todo:"todoBtn",done:"doneBtn",
  statsTitle:"statsTitle",rewardsTitle:"rewardsTitle",mapTitle:"mapTitle",
  modalTitle:"modalTitle",modalText:"modalText",confirm:"confirmBtn",
  cancel:"cancelBtn",languageTitle:"languageTitle",close:"languageClose"
 };
 Object.keys(keys).forEach(k=>document.getElementById(keys[k]).textContent=t(k));
 document.getElementById("searchInput").placeholder=t("search");
 document.getElementById("statsBack").textContent=t("back");
 document.getElementById("rewardsBack").textContent=t("back");
 document.getElementById("mapBack").textContent=t("back");
 document.getElementById("mapNote").innerHTML=
  t("mapNote")+"<br><br><a class='map-link' href='https://leonida-city.com/en/map' target='_blank' rel='noopener'>Ouvrir la carte ↗</a>";
 if(currentCategory)document.getElementById("categoryTitle").textContent=currentCategory.names[language];
 updateProgress();updateSoundButton();renderObjectives();renderStats();renderRewards();
}
updateLanguage();
showPage("home");
</script>
</body>
</html>
