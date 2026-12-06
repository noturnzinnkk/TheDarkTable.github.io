# TheDarkTable.github.io

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>THE DARK TABLE</title>
<style>
:root{--bg:#100e0e;--panel:#211919;--gold:#c6a45b;--text:#eee6d8;--muted:#aa9d8e;--line:#49392d}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at top,#302020,#100e0e 65%);color:var(--text);font-family:Georgia,serif}
header{text-align:center;padding:32px 15px;border-bottom:1px solid var(--gold)}
header h1{font-size:clamp(35px,7vw,58px);letter-spacing:4px;color:#e5c77f;margin:12px}
header p{color:var(--muted);font-style:italic}
nav{position:sticky;top:0;background:#100e0ef5;padding:12px;display:flex;justify-content:center;gap:7px;flex-wrap:wrap;z-index:5}
nav a{color:var(--gold);text-decoration:none;border:1px solid var(--line);padding:9px;font:12px Arial}
main{max-width:1100px;width:94%;margin:25px auto}
section{margin:35px 0;scroll-margin-top:80px}
h2{color:var(--gold);font-weight:normal;border-bottom:1px solid var(--line);padding-bottom:10px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.card,.panel{background:linear-gradient(145deg,#261e1e,#171313);border:1px solid var(--line);padding:16px;border-radius:4px}
.card h3{color:#e2c37d}
.card p,.muted{color:var(--muted);font:13px/1.5 Arial}
.tag{color:var(--gold);font:10px Arial;border:1px solid var(--gold);padding:4px}
button,.btn{background:#302419;color:#f1d99e;border:1px solid var(--gold);padding:10px 13px;cursor:pointer;text-decoration:none;display:inline-block;font:12px Arial;margin:3px}
button:hover,.btn:hover{background:#55402a}
label{display:block;color:var(--muted);font:12px Arial;margin:12px 0 5px}
input,textarea,select{width:100%;background:#100e0e;color:white;border:1px solid #514238;padding:11px}
textarea{min-height:85px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.stat{background:#100e0e;border:1px solid var(--line);padding:8px}
.result{font-size:45px;color:var(--gold);text-align:center;padding:15px}
#log{max-height:420px;overflow:auto}
.logitem{background:#100e0e;border-left:2px solid var(--gold);padding:10px;margin:8px 0;font:13px Arial}
.logitem small{display:block;color:var(--gold);margin-bottom:5px}
.worldbox{background:#100e0e;border:1px solid var(--line);padding:14px;margin:12px 0;line-height:1.6}
footer{text-align:center;padding:25px;color:var(--muted)}
@media(max-width:600px){.two{grid-template-columns:1fr}.stats{grid-template-columns:repeat(2,1fr)}nav{justify-content:flex-start;overflow:auto;flex-wrap:nowrap}nav a{white-space:nowrap}}
</style>
</head>
<body>

<header>
<div style="color:#c6a45b;letter-spacing:4px">CRÔNICAS • EXPLORAÇÃO • DESTINO</div>
<h1>THE DARK TABLE</h1>
<p>Um mundo sem roteiro. Uma história sem final obrigatório.</p>
</header>

<nav>
<a href="#biblioteca">BIBLIOTECA</a>
<a href="#mundo">MUNDO</a>
<a href="#personagem">PERSONAGEM</a>
<a href="#dados">DADOS</a>
<a href="#caderno">CADERNO</a>
</nav>

<main>

<section id="biblioteca">
<h2>I. Biblioteca das Sombras</h2>
<p class="muted">Cinco sistemas e recursos gratuitos para campanhas longas. Alguns precisam de adaptação para jogar sozinho.</p>

<div class="grid">

<div class="card">
<h3>IRONS WORN</h3>
<span class="tag">SOLO NATIVO</span>
<p>Fantasia sombria, exploração, juramentos, sobrevivência e campanhas solo.</p>
<a class="btn" href="https://tomkinpress.com/pages/ironsworn" target="_blank">ACESSAR LIVRO</a>
</div>

<div class="card">
<h3>CAIRN</h3>
<span class="tag">EXPLORAÇÃO</span>
<p>Fantasia sombria, florestas misteriosas, ruínas, criaturas e exploração.</p>
<a class="btn" href="https://cairnrpg.com/" target="_blank">ACESSAR LIVRO</a>
</div>

<div class="card">
<h3>LONER</h3>
<span class="tag">SOLO NATIVO</span>
<p>Sistema minimalista para aventuras solo em qualquer cenário. Possui oráculo próprio.</p>
<a class="btn" href="https://lonersrd.zotiquestgames.com/" target="_blank">ACESSAR LIVRO</a>
</div>

<div class="card">
<h3>BASIC FANTASY RPG</h3>
<span class="tag">SANDBOX</span>
<p>Fantasia clássica, exploração, aventuras e ferramentas para campanhas abertas.</p>
<a class="btn" href="https://www.basicfantasy.org/downloads.html" target="_blank">ACESSAR LIVROS</a>
</div>

<div class="card">
<h3>WORLDS WITHOUT NUMBER</h3>
<span class="tag">MUNDO ABERTO</span>
<p>Ferramentas para criar mundos, facções, regiões, ruínas e aventuras independentes.</p>
<a class="btn" href="https://www.drivethrurpg.com/en/product/348809/worlds-without-number-free-edition" target="_blank">EDIÇÃO GRATUITA</a>
</div>

</div>
<p class="muted">A disponibilidade gratuita refere-se às edições ou materiais indicados. Os idiomas variam. Basic Fantasy e Worlds Without Number não são sistemas solo nativos.</p>
</section>

<section id="mundo">
<h2>II. O Mundo Infinito</h2>
<div class="panel">
<p class="muted">Crie novos lugares, acontecimentos e encontros. Não existe missão final nem encerramento automático da campanha.</p>

<div class="two">
<div>
<label>Região</label>
<select id="region">
<option>Floresta ancestral</option>
<option>Reino em ruínas</option>
<option>Pântano esquecido</option>
<option>Montanhas cinzentas</option>
<option>Terras congeladas</option>
<option>Costa amaldiçoada</option>
<option>Planície devastada</option>
<option>Cidade subterrânea</option>
<option>Deserto dos mortos</option>
<option>Terras desconhecidas</option>
</select>
</div>
<div>
<label>Local</label>
<select id="place">
<option>Vila isolada</option>
<option>Castelo abandonado</option>
<option>Ruínas antigas</option>
<option>Mercado noturno</option>
<option>Mosteiro silencioso</option>
<option>Estrada perigosa</option>
<option>Cripta esquecida</option>
<option>Acampamento nômade</option>
<option>Fortaleza subterrânea</option>
<option>Templo perdido</option>
</select>
</div>
</div>

<label>Tipo de acontecimento</label>
<select id="tone">
<option>Misterioso</option>
<option>Perigoso</option>
<option>Político</option>
<option>Exploração</option>
<option>Sobrenatural</option>
<option>Social</option>
</select>

<div class="row">
<button onclick="generateWorld()">GERAR ACONTECIMENTO</button>
<button onclick="recordLocation()">REGISTRAR LOCAL</button>
</div>

<div class="worldbox" id="worldOutput">O mundo aguarda sua chegada...</div>
</div>
</section>

<section id="personagem">
<h2>III. Registro do Aventureiro</h2>
<div class="panel">
<div class="two">
<div>
<label>Nome</label>
<input id="heroName" placeholder="Nome do personagem">
</div>
<div>
<label>Classe</label>
<input id="heroClass" placeholder="Guerreiro, ocultista...">
</div>
</div>

<div class="stats">
<div class="stat"><label>Vida</label><input id="hp" type="number" value="20"></div>
<div class="stat"><label>Vigor</label><input id="stamina" type="number" value="10"></div>
<div class="stat"><label>Experiência</label><input id="xp" type="number" value="0"></div>
<div class="stat"><label>Moedas</label><input id="gold" type="number" value="0"></div>
</div>

<label>Inventário</label>
<textarea id="inventory" placeholder="Itens e descobertas..."></textarea>

<label>Objetivos e missões abertas</label>
<textarea id="goals" placeholder="O que seu personagem deseja alcançar?"></textarea>

<button onclick="saveHero()">SALVAR PERSONAGEM</button>
<span class="muted" id="saveStatus"></span>
</div>
</section>

<section id="dados">
<h2>IV. Oráculo dos Dados</h2>
<div class="panel two">
<div>
<label>Tipo de dado</label>
<select id="die">
<option value="4">D4</option>
<option value="6">D6</option>
<option value="8">D8</option>
<option value="10">D10</option>
<option value="12">D12</option>
<option value="20">D20</option>
<option value="100">D100</option>
</select>

<label>Quantidade</label>
<input id="quantity" type="number" min="1" max="20" value="1">

<label>Modificador</label>
<input id="modifier" type="number" value="0">

<button onclick="rollDice()">ROLAR DADOS</button>
</div>
<div>
<div class="result" id="result">—</div>
<p class="muted" id="breakdown">O destino aguarda...</p>
</div>
</div>
</section>

<section id="caderno">
<h2>V. Caderno de Crônicas</h2>
<div class="two">
<div class="panel">
<label>Tipo de registro</label>
<select id="entryType">
<option>Relato</option>
<option>Decisão</option>
<option>Descoberta</option>
<option>Missão</option>
<option>NPC / Facção</option>
<option>Combate / Desafio</option>
<option>Exploração</option>
</select>

<label>O que aconteceu?</label>
<textarea id="entryText" placeholder="Escreva sua história..."></textarea>

<button onclick="addEntry()">REGISTRAR</button>
<button onclick="exportDiary()">EXPORTAR DIÁRIO</button>
</div>

<div class="panel">
<div style="display:flex;justify-content:space-between;align-items:center">
<strong style="color:var(--gold)">Histórico da campanha</strong>
<button onclick="clearLog()">LIMPAR</button>
</div>
<div id="log"></div>
</div>
</div>
</section>

</main>

<footer>
THE DARK TABLE • O mundo continua. Sua história também.
</footer>

<script>
const KEY="darkTableSandboxV3";

const $=id=>document.getElementById(id);

const defaultState={
hero:{
heroName:"",
heroClass:"",
hp:20,
stamina:10,
xp:0,
gold:0,
inventory:"",
goals:""
},
logs:[],
lastWorld:""
};

let state=JSON.parse(JSON.stringify(defaultState));

function persist(){
try{
localStorage.setItem(KEY,JSON.stringify(state));
$("saveStatus").textContent="Salvo automaticamente.";
}catch(e){
$("saveStatus").textContent="Falha ao salvar. Exporte o diário.";
}
}

function load(){
try{
const saved=JSON.parse(localStorage.getItem(KEY));
if(saved){
state={...defaultState,...saved,
hero:{...defaultState.hero,...saved.hero}};
}
}catch(e){}

Object.entries(state.hero).forEach(([key,value])=>{
if($(key))$(key).value=value;
});

$("worldOutput").textContent=state.lastWorld||"O mundo aguarda sua chegada...";
renderLog();
}

function record(type,message){
state.logs.unshift({
type,
message,
date:new Date().toLocaleString("pt-BR")
});
persist();
renderLog();
}

function renderLog(){
const box=$("log");
box.innerHTML="";

if(!state.logs.length){
box.textContent="Sua história ainda não foi escrita.";
return;
}

state.logs.forEach(item=>{
const div=document.createElement("div");
div.className="logitem";

const small=document.createElement("small");
small.textContent=item.date+" • "+item.type;

const text=document.createElement("div");
text.textContent=item.message;

div.append(small,text);
box.appendChild(div);
});
}

function readHero(){
return Object.fromEntries(
Object.keys(defaultState.hero).map(key=>[key,$(key).value])
);
}

function saveHero(){
const old=JSON.stringify(state.hero);
state.hero=readHero();
persist();

if(old!==JSON.stringify(state.hero)){
record("Personagem","Ficha de "+(state.hero.heroName||"aventureiro")+" atualizada.");
}
}

function rollDice(){
const sides=Number($("die").value);
const quantity=Math.max(1,Math.min(20,Number($("quantity").value)||1));
const modifier=Number($("modifier").value)||0;

const rolls=Array.from(
{length:quantity},
()=>Math.floor(Math.random()*sides)+1
);

const total=rolls.reduce((a,b)=>a+b,0)+modifier;

$("result").textContent=total;
$("breakdown").textContent=
rolls.join(" + ")+(modifier?(modifier>0?" + ":" ")+modifier:"")+" = "+total;

record("Rolagem",quantity+"d"+sides+
" ["+rolls.join(", ")+"] | Resultado: "+total);
}

const events={
"Misterioso":[
"Uma luz aparece em uma janela onde ninguém vive há décadas.",
"Um viajante oferece um mapa de uma região desconhecida.",
"Sinos tocam debaixo da terra durante a madrugada.",
"Uma figura encapuzada observa o personagem de longe."
],
"Perigoso":[
"Uma trilha termina diante de enormes marcas no chão.",
"Uma patrulha desconhecida bloqueia a passagem.",
"Moradores desapareceram misteriosamente.",
"Um grupo de viajantes pede ajuda para atravessar a região."
],
"Político":[
"Duas famílias disputam o controle de uma rota comercial.",
"Uma facção procura alguém para entregar uma mensagem.",
"O governante anuncia uma mudança que divide a população.",
"Um comerciante oferece informações sobre um conflito local."
],
"Exploração":[
"Uma passagem escondida leva a uma construção antiga.",
"Um mapa rasgado indica uma ruína desconhecida.",
"Um explorador deixou um acampamento abandonado.",
"Uma estrada esquecida aparece entre as árvores."
],
"Sobrenatural":[
"Uma névoa cobre o local e parece sussurrar nomes.",
"Uma estátua muda de posição quando ninguém olha.",
"Uma estrela permanece imóvel durante toda a noite.",
"Uma porta aparece em uma parede que antes era sólida."
],
"Social":[
"Um viajante procura companhia para uma longa jornada.",
"Uma comunidade oferece abrigo em troca de ajuda.",
"Um velho conta histórias sobre a região.",
"Uma família procura alguém que aceite uma missão."
]
};

function generateWorld(){
const region=$("region").value;
const place=$("place").value;
const tone=$("tone").value;

const list=events[tone];
const event=list[Math.floor(Math.random()*list.length)];

state.lastWorld=
"REGIÃO: "+region+
" | LOCAL: "+place+
" | ACONTECIMENTO: "+event;

$("worldOutput").textContent=state.lastWorld;

persist();
record("Novo acontecimento",state.lastWorld);
}

function recordLocation(){
record("Local descoberto",
"Região: "+$("region").value+
" | Local: "+$("place").value+
(state.lastWorld?" | "+state.lastWorld:""));
}

function addEntry(){
const text=$("entryText").value.trim();

if(!text){
alert("Escreva algo antes de registrar.");
return;
}

record($("entryType").value,text);
$("entryText").value="";
}

function clearLog(){
if(!confirm("Deseja apagar o histórico da campanha?"))return;

state.logs=[];
persist();
renderLog();
}

function exportDiary(){
state.hero=readHero();
persist();

const h=state.hero;

const lines=[
"THE DARK TABLE — CAMPANHA",
"Personagem: "+h.heroName,
"Classe: "+h.heroClass,
"Vida: "+h.hp,
"Vigor: "+h.stamina,
"Experiência: "+h.xp,
"Moedas: "+h.gold,
"Inventário: "+h.inventory,
"Objetivos: "+h.goals,
"",
"ÚLTIMO ACONTECIMENTO:",
state.lastWorld,
"",
"HISTÓRICO:",
...state.logs.slice().reverse().map(x=>
"["+x.date+"] "+x.type+": "+x.message)
];

const blob=new Blob(
[lines.join("\n")],
{type:"text/plain;charset=utf-8"}
);

const url=URL.createObjectURL(blob);
const a=document.createElement("a");

a.href=url;
a.download="the-dark-table-campanha.txt";
a.click();

URL.revokeObjectURL(url);
}

[
"heroName","heroClass","hp","stamina",
"xp","gold","inventory","goals"
].forEach(id=>{
$(id).addEventListener("change",saveHero);
});

load();
</script>
</body>
</html>

