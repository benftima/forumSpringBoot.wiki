
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Forum Spring Boot — Jour 1 — DTO</title>

<script>
window.MathJax = {
  tex: { inlineMath: [['\\(','\\)']], displayMath: [['\\[','\\]']] },
  svg: { fontCache: 'global' }
};
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"></script>

<style>
:root{
  --green:#6db33f; --dark:#34302d; --darker:#292725;
  --light:#f4f6f3; --border:#d9ded7; --text:#34302d;
  --blue:#1675c5; --orange:#f5a623; --code:#1f1f1f;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial,sans-serif;color:var(--text);line-height:1.65;background:#fff}
a{text-decoration:none;color:inherit}
.topbar{position:sticky;top:0;z-index:20;background:var(--darker);color:#fff;min-height:68px;padding:0 5%;display:flex;align-items:center;justify-content:space-between;box-shadow:0 2px 8px #0003}
.brand{display:flex;align-items:center;gap:12px;font-size:20px;font-weight:600}
.logo{width:38px;height:38px;border-radius:50%;background:var(--green);display:grid;place-items:center;font-weight:800}
.brand small{color:#aaa;font-size:12px}
.menu{display:flex;gap:22px;font-size:14px}.menu a:hover{color:var(--green)}
.hero{background:linear-gradient(135deg,#34302d,#4a433f);color:white;padding:70px 6% 75px}
.hero-inner{max-width:1150px;margin:auto}
.badge{display:inline-block;border:1px solid #6db33faa;color:var(--green);padding:5px 12px;border-radius:20px;font-size:12px;font-weight:700}
h1{font-size:clamp(34px,5vw,58px);line-height:1.1;margin:18px 0}
h1 span{color:var(--green)} .hero p{max-width:820px;color:#ddd;font-size:18px}
.layout{max-width:1250px;margin:auto;padding:45px 24px;display:grid;grid-template-columns:235px 1fr;gap:42px}
.sidebar{position:sticky;top:90px;height:max-content}.sidebar strong{font-size:12px;text-transform:uppercase;color:#777}
.sidebar a{display:block;padding:8px 10px;border-left:3px solid transparent;color:#555;font-size:14px}
.sidebar a:hover{background:var(--light);border-left-color:var(--green)}
section{margin-bottom:65px;scroll-margin-top:90px}
.section-head{border-bottom:1px solid var(--border);padding-bottom:14px;margin-bottom:25px}
.kicker{color:var(--green);font-size:12px;text-transform:uppercase;font-weight:800;letter-spacing:1px}
h2{font-size:31px;margin:5px 0;line-height:1.2} h3{font-size:21px;color:var(--dark)}
.card{border:1px solid var(--border);border-radius:7px;padding:24px;margin:20px 0;background:#fff;box-shadow:0 2px 6px #00000009}
.green{border-left:5px solid var(--green)} .blue{border-left:5px solid var(--blue)} .warning{border-left:5px solid var(--orange)}
.quote{background:#f5f7f4;border-left:5px solid var(--green);padding:18px 22px;margin:18px 0;color:#4d4d4d}
.time{color:#777;font-size:12px;font-weight:700}
pre{background:var(--code);color:#eee;padding:20px;border-radius:7px;overflow:auto;line-height:1.6}
code{font-family:Consolas,"Courier New",monospace}
:not(pre)>code{background:#f0f2ef;color:#28752b;padding:2px 5px;border-radius:3px}
table{width:100%;border-collapse:collapse}.table-wrap{overflow:auto;border:1px solid var(--border);border-radius:7px}
th{background:var(--dark);color:white;text-align:left;padding:13px}td{padding:13px;border-top:1px solid var(--border);vertical-align:top}
details{border:1px solid var(--border);border-radius:7px;margin:12px 0;background:#fff}
summary{cursor:pointer;padding:14px 17px;font-weight:700}details>div{padding:0 20px 20px}
.arch{border:1px solid var(--border);border-radius:10px;padding:12px;background:#fafcfa;overflow:auto}
svg{width:100%;min-width:700px;height:auto}
.node{fill:#fff;stroke:#777;stroke-width:2}.nodeg{fill:#eef7e9;stroke:var(--green);stroke-width:2}
.title{font-size:23px;font-weight:700;fill:var(--dark)}.sub{font-size:13px;fill:#777}
.nt{font-size:17px;font-weight:700;fill:var(--dark)}.nd{font-size:12px;fill:#777}
.arrow{stroke:var(--green);stroke-width:3;marker-end:url(#arr)}
.progress-box{background:var(--light);padding:18px;border-radius:7px}.bar{height:9px;background:#dfe4dc;border-radius:20px;overflow:hidden}.fill{height:100%;background:var(--green);width:25%;transition:.4s}
footer{background:var(--dark);color:#ccc;text-align:center;padding:35px}footer strong{color:var(--green)}
@media(max-width:850px){.menu{display:none}.layout{grid-template-columns:1fr;padding:30px 16px}.sidebar{position:static;display:flex;overflow:auto;gap:4px}.sidebar strong{display:none}.sidebar a{white-space:nowrap}.hero{padding:55px 6%}}
</style>
</head>

<body>
<header class="topbar">
  <div class="brand"><div class="logo">S</div><div>Forum Spring Boot <small>— Jour 1</small></div></div>
  <nav class="menu">
    <a href="#source">Vidéo</a><a href="#schema">Schéma</a><a href="#dependances">Dépendances</a>
    <a href="#dto">DTO</a><a href="#json">JSON</a><a href="#api">API</a><a href="#progress">Progression</a>
  </nav>
</header>

<section class="hero">
  <div class="hero-inner">
    <span class="badge">PROJET — FORUM SPRING BOOT</span>
    <h1>Jour 1 : <span>Construire le Forum</span></h1>
    <p>Reconstruction progressive du projet à partir de la vidéo du professeur. Cette page conserve son ordre et ses termes : API, schéma, dépendances, JPA, DTO, JSON et modèle.</p>
  </div>
</section>

<div class="layout">
<aside class="sidebar">
  <strong>Navigation</strong>
  <a href="#source">01 — Source</a>
  <a href="#schema">02 — Schéma</a>
  <a href="#dependances">03 — Dépendances</a>
  <a href="#dto">04 — DTO</a>
  <a href="#json">05 — JSON ↔ Java</a>
  <a href="#api">06 — API Add Post</a>
  <a href="#code">07 — Premier code</a>
  <a href="#suite">08 — Suite</a>
  <a href="#progress">09 — Progression</a>
</aside>

<main>

<section id="source">
<div class="section-head"><div class="kicker">Partie 01 · 0:00 → 7:58</div><h2>Ce que dit la vidéo</h2></div>

<div class="card green">
<h3>Point de départ</h3>
<p>Le professeur explique que le travail n'est pas conceptuellement difficile : il y a surtout beaucoup de code à écrire et plusieurs notions déjà vues doivent être combinées.</p>
<div class="quote">
<span class="time">0:48 → 1:36</span>
<p><strong>Idée centrale :</strong> il y a une API et un schéma ; l'idée reste la même que dans les cours précédents, avec davantage de méthodes et de code.</p>
</div>
</div>

<details open><summary>0:48 → 1:36 — Le projet</summary><div>
<p>Le professeur présente le travail comme une mise en pratique de plusieurs notions précédentes. Il insiste sur le fait que l'idée générale ne change pas : on applique le même raisonnement à un projet plus conséquent.</p>
</div></details>

<details><summary>1:45 → 3:23 — Dépendances et JPA</summary><div>
<p>Il rappelle de reprendre les dépendances du cours précédent et précise qu'il ne faut pas utiliser MongoDB ici.</p>
<p>Il mentionne <strong>Spring Web / Spring Boot Starter Web</strong> pour la partie Web et <strong>JPA (Java Persistence API)</strong> pour travailler avec une base relationnelle.</p>
<p>Il cite comme exemples de bases : PostgreSQL, Microsoft SQL, Oracle ou H2 en mémoire. L'idée est que JPA est l'interface de persistance ; une dépendance correspondant à la base choisie est ensuite nécessaire.</p>
</div></details>

<details><summary>3:23 → 5:04 — Avec quoi commence-t-on ?</summary><div>
<p>Le professeur pose la question de l'ordre de construction puis indique :</p>
<div class="quote"><strong>« On commence avec DTO. »</strong></div>
<p>Il présente le DTO comme une partie indépendante du reste et explique qu'il faut d'abord comprendre le modèle : les champs, leurs types et les données à échanger.</p>
</div></details>

<details><summary>5:09 → 6:23 — DTO, JSON et collections</summary><div>
<p>Le professeur revient sur la correspondance entre les données JSON et les objets Java. Il identifie notamment :</p>
<ul>
<li><code>title</code> → <code>String</code></li>
<li><code>content</code> → <code>String</code></li>
<li><code>tags</code> → une collection de chaînes, ici <code>List&lt;String&gt;</code></li>
</ul>
<p>Il rappelle aussi que JSON représente notamment des objets et des tableaux ; un tableau peut être représenté côté Java par une collection itérable.</p>
</div></details>

<details><summary>6:31 → 7:58 — Ne pas discuter indéfiniment du design</summary><div>
<p>La fin de l'extrait insiste sur une attitude de travail : ne pas bloquer le projet dans de longues discussions de groupe sur le design. Le professeur annonce qu'il va expliquer les choix au fur et à mesure.</p>
</div></details>
</section>

<section id="schema">
<div class="section-head"><div class="kicker">Partie 02</div><h2>Schéma de référence — Architecture du Forum</h2></div>
<div class="card blue"><p>Le schéma reste notre référence architecturale. La vidéo nous donne maintenant l'ordre pédagogique de construction : <strong>DTO d'abord</strong>, puis les autres couches.</p></div>

<div class="arch">
<svg viewBox="0 0 1000 820" role="img" aria-label="Architecture Forum Spring Boot">
<defs><marker id="arr" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0,0 L10,5 L0,10 Z" fill="#6db33f"/></marker></defs>
<text x="500" y="38" text-anchor="middle" class="title">Forum Spring Boot</text>
<text x="500" y="62" text-anchor="middle" class="sub">Architecture de référence — Ben Ftima Mohamed</text>

<rect x="55" y="105" width="155" height="70" rx="35" class="nodeg"/>
<text x="132" y="135" text-anchor="middle" class="nt">Client</text><text x="132" y="157" text-anchor="middle" class="nd">Browser / Mobile / Others</text>

<polygon points="250,140 300,105 350,140 300,175" class="node"/>
<text x="300" y="145" text-anchor="middle" class="nt" font-size="14">DTO</text>

<line x1="210" y1="140" x2="250" y2="140" class="arrow"/>

<rect x="400" y="105" width="220" height="70" rx="8" class="nodeg"/>
<text x="510" y="135" text-anchor="middle" class="nt">Controller</text><text x="510" y="157" text-anchor="middle" class="nd">Class</text>

<line x1="350" y1="140" x2="400" y2="140" class="arrow"/>

<polygon points="680,140 730,105 780,140 730,175" class="node"/>
<text x="730" y="145" text-anchor="middle" class="nt" font-size="14">DTO</text>
<line x1="620" y1="140" x2="680" y2="140" class="arrow"/>

<rect x="400" y="245" width="220" height="100" rx="40" class="node"/>
<text x="510" y="275" text-anchor="middle" class="nt">Service</text>
<text x="510" y="302" text-anchor="middle" class="nd">Interface + Class</text>
<line x1="510" y1="175" x2="510" y2="245" class="arrow"/>

<rect x="400" y="410" width="220" height="100" rx="40" class="node"/>
<text x="510" y="440" text-anchor="middle" class="nt">DAO / Repository</text>
<text x="510" y="467" text-anchor="middle" class="nd">Interface + Class</text>
<line x1="510" y1="345" x2="510" y2="410" class="arrow"/>

<polygon points="260,460 310,425 360,460 310,495" class="node"/>
<text x="310" y="465" text-anchor="middle" class="nt" font-size="14">Entity</text>
<line x1="360" y1="460" x2="400" y2="460" class="arrow"/>

<polygon points="660,460 710,425 760,460 710,495" class="node"/>
<text x="710" y="465" text-anchor="middle" class="nt" font-size="14">Entity</text>
<line x1="620" y1="460" x2="660" y2="460" class="arrow"/>

<rect x="400" y="575" width="220" height="85" rx="8" class="nodeg"/>
<text x="510" y="610" text-anchor="middle" class="nt">Data</text>
<text x="510" y="635" text-anchor="middle" class="nd">DB / Cloud storage / Others</text>
<line x1="510" y1="510" x2="510" y2="575" class="arrow"/>
</svg>
</div>
</section>

<section id="dependances">
<div class="section-head"><div class="kicker">Partie 03</div><h2>Dépendances</h2></div>
<div class="card green">
<h3>Ce que nous retenons de cet extrait</h3>
<ul>
<li><strong>Spring Web / Spring Boot Starter Web</strong> : partie Web et API.</li>
<li><strong>Spring Data JPA</strong> : persistance avec une base relationnelle.</li>
<li><strong>Pas de MongoDB</strong> dans ce projet selon l'extrait.</li>
<li>La base concrète doit être associée à la dépendance correspondante.</li>
</ul>
</div>
<div class="card warning"><strong>Attention :</strong> l'extrait ne donne pas encore le nom exact de la base choisie pour notre projet. Nous ne l'inventons donc pas ici.</div>
</section>

<section id="dto">
<div class="section-head"><div class="kicker">Partie 04</div><h2>DTO — première construction</h2></div>

<div class="card green">
<h3>Pourquoi DTO en premier ?</h3>
<p>Dans l'ordre présenté par le professeur, le DTO est la première chose à construire. Il sert à représenter les données que l'API reçoit ou échange.</p>
<p>Notre API <strong>Add post</strong> nous donne déjà les trois champs :</p>
</div>

<div class="table-wrap">
<table>
<thead><tr><th>Champ</th><th>Type Java</th><th>Rôle</th></tr></thead>
<tbody>
<tr><td><code>title</code></td><td><code>String</code></td><td>Titre du post</td></tr>
<tr><td><code>content</code></td><td><code>String</code></td><td>Contenu du post</td></tr>
<tr><td><code>tags</code></td><td><code>List&lt;String&gt;</code></td><td>Liste de tags</td></tr>
</tbody>
</table>
</div>
</section>

<section id="json">
<div class="section-head"><div class="kicker">Partie 05</div><h2>JSON ↔ Java</h2></div>

<div class="card blue">
<p>La correspondance observée dans la vidéo peut être résumée ainsi :</p>
<p>\[
\text{JSON object} \longleftrightarrow \text{objet Java}
\]</p>
<p>\[
\text{JSON array} \longleftrightarrow \text{collection Java}
\]</p>
</div>

<pre><code>{
  "title": "Premier post",
  "content": "Bonjour Spring Boot",
  "tags": ["java", "spring"]
}</code></pre>

<p>Ce JSON conduit naturellement à :</p>

<pre><code>String title;
String content;
List&lt;String&gt; tags;</code></pre>

<p>Pour l'instant, nous nous arrêtons à ce que l'extrait permet d'établir.</p>
</section>

<section id="api">
<div class="section-head"><div class="kicker">Partie 06</div><h2>API — Add Post</h2></div>
<div class="table-wrap">
<table>
<thead><tr><th>Élément</th><th>Valeur</th><th>État</th></tr></thead>
<tbody>
<tr><td>Title</td><td>Add post</td><td>✓</td></tr>
<tr><td>URL</td><td><code>POST /forum/post/{author}</code></td><td>✓</td></tr>
<tr><td>Header</td><td><code>Content-Type: application/json</code></td><td>✓</td></tr>
<tr><td>title</td><td><code>String</code></td><td>✓</td></tr>
<tr><td>content</td><td><code>String</code></td><td>✓</td></tr>
<tr><td>tags</td><td><code>List&lt;String&gt;</code></td><td>✓</td></tr>
<tr><td>DTO</td><td><code>PostDto</code></td><td>En construction</td></tr>
<tr><td>Controller</td><td><code>PostController</code></td><td>À venir dans la vidéo</td></tr>
<tr><td>Service</td><td><code>PostService</code></td><td>À venir</td></tr>
<tr><td>Repository / DAO</td><td><code>PostRepository</code></td><td>À venir</td></tr>
<tr><td>Entity</td><td><code>Post</code></td><td>À venir</td></tr>
<tr><td>Database</td><td>Base relationnelle</td><td>Non précisée dans cet extrait</td></tr>
</tbody>
</table>
</div>
</section>

<section id="code">
<div class="section-head"><div class="kicker">Partie 07</div><h2>Premier code — PostDto</h2></div>

<div class="card green">
<p>À ce stade, le code correspondant à la structure expliquée dans la vidéo est :</p>
</div>

<pre><code>import java.util.List;

public class PostDto {

    private String title;

    private String content;

    private List&lt;String&gt; tags;
}</code></pre>

<div class="card warning">
<p><strong>Important :</strong> nous ne créons pas encore <code>Post</code>, <code>PostRepository</code>, <code>PostService</code> ou <code>PostController</code> à partir d'une supposition. Nous attendons les prochaines étapes de la vidéo pour respecter son architecture et son ordre.</p>
</div>
</section>

<section id="suite">
<div class="section-head"><div class="kicker">Partie 08</div><h2>Ce que nous attendons de la suite de la vidéo</h2></div>
<div class="card">
<ol>
<li>Compléter le DTO selon les indications du professeur.</li>
<li>Passer à la couche suivante lorsqu'elle est présentée.</li>
<li>Créer les classes dans l'ordre réellement montré.</li>
<li>Relier progressivement DTO, Controller, Service, DAO/Repository et Entity.</li>
<li>Configurer la persistance et la base lorsque le professeur précise son choix.</li>
<li>Implémenter puis tester <code>POST /forum/post/{author}</code>.</li>
</ol>
</div>
</section>

<section id="progress">
<div class="section-head"><div class="kicker">Partie 09</div><h2>Progression du projet</h2></div>
<div class="progress-box">
<strong id="progressText">0 %</strong>
<div class="bar"><div class="fill" id="fill"></div></div>
<p>Nous avançons uniquement lorsque la vidéo nous donne l'information nécessaire.</p>
</div>
</section>

</main>
</div>

<footer>
<strong>Forum Spring Boot</strong> — Ben Ftima Mohamed<br>
Jour 1 · API REST · Spring Web · Spring Data JPA · DTO
</footer>

<script>
const completed = 6, total = 12;
const pct = Math.round(completed / total * 100);
document.getElementById("fill").style.width = pct + "%";
document.getElementById("progressText").textContent = pct + " % — structure préparée jusqu'au DTO";
</script>
</body>
</html>