
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#102c50">
<meta name="description" content="ACM STORE : appareils et équipements médicaux, bien-être et mobilité. Commandez sur WhatsApp.">
<title>ACM STORE – Boutique en ligne</title>
<style>
:root{--navy:#102c50;--blue:#1c5685;--green:#14966a;--bg:#f4f7fa;--ink:#182638}
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;color:var(--ink);background:#fff}
header{position:sticky;top:0;z-index:10;background:var(--navy);color:white;padding:15px 5%;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:24px;font-weight:900;letter-spacing:1px}.logo span{color:#63d5a6}
button,input,select{font:inherit}
button{cursor:pointer}
.cart-button{background:transparent;border:1px solid #ffffff80;color:white;padding:10px 15px;border-radius:25px}
.hero{padding:65px 7%;text-align:center;color:white;background:linear-gradient(120deg,#102c50,#24638f)}
.hero small{color:#91e7c2;font-weight:bold;letter-spacing:2px}
.hero h1{font-size:clamp(30px,5vw,47px);max-width:750px;margin:18px auto}
.hero p{line-height:1.7;color:#e2edf6}
.btn{display:inline-block;background:var(--green);color:white;border:0;border-radius:8px;padding:13px 20px;font-weight:bold;text-decoration:none}
section{padding:42px 5%}
.heading{text-align:center;margin-bottom:25px}
.heading h2{color:var(--navy);font-size:28px}
.heading p{color:#738091}
.filters{display:flex;gap:9px;justify-content:center;flex-wrap:wrap;margin:20px auto;max-width:950px}
.filters button{background:#edf2f7;border:0;border-radius:22px;padding:10px 15px;color:var(--navy)}
.filters button.active{background:var(--navy);color:white}
.search{display:block;width:min(500px,100%);padding:13px;border:1px solid #d5dee7;border-radius:9px;margin:0 auto 25px}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:19px;max-width:1100px;margin:auto}
.product{border:1px solid #e4eaf0;border-radius:13px;overflow:hidden;box-shadow:0 4px 15px #102c5010;background:white}
.visual{height:165px;background:linear-gradient(135deg,#eaf2f8,#dceaf3);display:grid;place-items:center;font-size:66px}
.info{padding:17px}
.info h3{font-size:17px;line-height:1.4;color:var(--navy);min-height:46px}
.tag{font-size:10px;font-weight:bold;background:#e3f7ed;color:#08794b;padding:6px 9px;border-radius:20px}
.old{text-decoration:line-through;color:#929ca8;font-size:13px}
.price{font-size:23px;color:var(--green);font-weight:900;margin:9px 0 14px}
.add{width:100%;border:0;background:var(--navy);color:white;padding:12px;border-radius:8px;font-weight:bold}
.add:hover{background:var(--blue)}
#cart{display:none;max-width:850px;margin:35px auto;padding:23px;border:1px solid #e0e8ef;border-radius:14px}
.cartline{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:13px 0;border-bottom:1px solid #e9edf1;flex-wrap:wrap}
.qty button{padding:5px 10px}
.remove{background:none;border:0;color:#b52e36}
.total{text-align:right;color:var(--navy);font-size:23px;font-weight:bold;margin:20px 0}
.checkout{display:grid;gap:12px;margin-top:20px}
.checkout input,.checkout select,.checkout textarea{padding:13px;border:1px solid #ccd7e1;border-radius:8px;width:100%}
#address-field{display:none}
.advantages{background:var(--bg)}
.adv-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:15px;max-width:900px;margin:auto}
.adv{background:white;padding:22px;border-radius:12px;text-align:center}
.adv strong{display:block;color:var(--navy);margin:9px}
footer{background:var(--navy);color:white;text-align:center;padding:30px 15px;line-height:1.8}
.wa{position:fixed;right:16px;bottom:17px;background:#19b96e;color:white;text-decoration:none;padding:14px 18px;border-radius:30px;font-weight:bold;z-index:12;box-shadow:0 4px 15px #0003}
@media(max-width:520px){header{padding:13px 4%}.logo{font-size:20px}section{padding:35px 4%}.hero{padding:48px 5%}}
</style>
</head>
<body>
<header>
 <div class="logo">ACM <span>STORE</span></div>
 <button class="cart-button" onclick="toggleCart()">🛒 Panier (<span id="count">0</span>)</button>
</header>

<div class="hero">
 <small>BIENVENUE CHEZ ACM STORE</small>
 <h1>Votre confort et votre bien-être au quotidien.</h1>
 <p>Découvrez notre sélection d'appareils et d'équipements à des prix accessibles.</p>
 <a href="#catalogue" class="btn">Découvrir nos produits</a>
</div>

<section id="catalogue">
 <div class="heading"><h2>Notre catalogue</h2><p>Des équipements pour le confort, le bien-être et le quotidien.</p></div>
 <input id="search" class="search" placeholder="Rechercher un produit..." oninput="render()">
 <div class="filters" id="filters"></div>
 <div class="products" id="products"></div>
</section>

<section class="advantages">
 <div class="heading"><h2>Pourquoi choisir ACM STORE ?</h2><p>Une commande simple et pratique.</p></div>
 <div class="adv-grid">
  <div class="adv">📱<strong>Commande facile</strong>Via WhatsApp</div>
  <div class="adv">🚚<strong>Livraison</strong>À domicile selon disponibilité</div>
  <div class="adv">🏪<strong>Retrait</strong>Récupérez votre commande</div>
  <div class="adv">🤝<strong>Service client</strong>À votre écoute</div>
 </div>
</section>

<section id="cart">
 <h2>🛒 Mon panier</h2>
 <div id="cart-items"></div>
 <div class="total">Total : <span id="total">0</span> FCFA</div>
 <h3>Informations de commande</h3>
 <form class="checkout" onsubmit="order(event)">
  <input id="customer" placeholder="Nom et prénoms" required>
  <input id="phone" type="tel" placeholder="Numéro de téléphone" required>
  <select id="mode" onchange="addressToggle()" required>
   <option value="">Mode de réception</option>
   <option value="Livraison à domicile">Livraison à domicile</option>
   <option value="Retrait de la commande">Retrait de la commande</option>
  </select>
  <div id="address-field">
   <input id="address" placeholder="Commune, quartier et adresse de livraison">
  </div>
  <textarea id="note" rows="3" placeholder="Précisions complémentaires (facultatif)"></textarea>
  <button class="btn" type="submit">Envoyer ma commande sur WhatsApp</button>
 </form>
</section>

<footer>
 <div class="logo">ACM <span>STORE</span></div>
 <p>Votre confort et votre bien-être au quotidien.</p>
 <p>WhatsApp : 05 09 04 00 37</p>
 <small>© 2026 ACM STORE – Tous droits réservés.</small>
</footer>
<a class="wa" href="https://wa.me/2250509040037" target="_blank" rel="noopener">WhatsApp</a>

<script>
const products = [
{id:1,name:"Thermomètre digital",price:2500,icon:"🌡️",category:"Diagnostic"},
{id:2,name:"Tensiomètre électronique",price:25000,icon:"🩺",category:"Diagnostic"},
{id:3,name:"Thermomètre infrarouge",price:22000,icon:"🌡️",category:"Diagnostic"},
{id:4,name:"Oxymètre de pouls",price:15000,icon:"🫁",category:"Diagnostic"},
{id:5,name:"Glucomètre d'entrée de gamme",price:12000,icon:"🩸",category:"Diagnostic"},
{id:6,name:"Nébuliseur portable",price:15000,icon:"💨",category:"Respiration"},
{id:7,name:"Nébuliseur grand modèle",price:30000,icon:"💨",category:"Respiration"},
{id:8,name:"Béquilles réglables (paire)",price:35000,icon:"🦯",category:"Mobilité"},
{id:9,name:"Déambulateur pliable",price:60000,icon:"🚶",category:"Mobilité"},
{id:10,name:"Fauteuil roulant standard",price:135000,icon:"♿",category:"Mobilité"},
{id:11,name:"Pèse-personne numérique",price:85000,icon:"⚖️",category:"Mesure du poids"},
{id:12,name:"Appareil de massage des pieds – Modèle 1",price:39000,old:68000,icon:"👣",category:"Bien-être"},
{id:13,name:"Appareil de massage des pieds – Modèle 2",price:39000,old:68000,icon:"👣",category:"Bien-être"}
];

let cart={};
let category="Tous";
const categories=["Tous","Diagnostic","Respiration","Mobilité","Mesure du poids","Bien-être"];
const money=n=>n.toLocaleString("fr-FR");

function renderFilters(){
 const box=document.getElementById("filters");
 box.innerHTML="";
 categories.forEach(c=>{
  const b=document.createElement("button");
  b.textContent=c;b.className=c===category?"active":"";
  b.onclick=()=>{category=c;renderFilters();render()};
  box.append(b);
 });
}
function render(){
 const term=document.getElementById("search").value.toLowerCase();
 const box=document.getElementById("products");
 box.innerHTML="";
 const shown=products.filter(p=>(category==="Tous"||p.category===category)&&p.name.toLowerCase().includes(term));
 shown.forEach(p=>{
  const card=document.createElement("article");card.className="product";
  const visual=document.createElement("div");visual.className="visual";visual.textContent=p.icon;
  const info=document.createElement("div");info.className="info";
  const tag=document.createElement("span");tag.className="tag";tag.textContent=p.old?"PROMOTION":"PRIX PROPOSÉ";
  const name=document.createElement("h3");name.textContent=p.name;
  info.append(tag,name);
  if(p.old){const old=document.createElement("div");old.className="old";old.textContent=money(p.old)+" FCFA";info.append(old)}
  const price=document.createElement("div");price.className="price";price.textContent=money(p.price)+" FCFA";
  const btn=document.createElement("button");btn.className="add";btn.textContent="Ajouter au panier";btn.onclick=()=>add(p.id);
  info.append(price,btn);card.append(visual,info);box.append(card);
 });
 if(!shown.length)box.textContent="Aucun produit trouvé.";
}
function add(id){cart[id]=(cart[id]||0)+1;updateCart();document.getElementById("cart").style.display="block";document.getElementById("cart").scrollIntoView({behavior:"smooth"})}
function change(id,n){cart[id]=(cart[id]||0)+n;if(cart[id]<=0)delete cart[id];updateCart()}
function removeItem(id){delete cart[id];updateCart()}
function updateCart(){
 const box=document.getElementById("cart-items");box.innerHTML="";
 let count=0,total=0;
 Object.entries(cart).forEach(([id,q])=>{
  const p=products.find(x=>x.id===Number(id));count+=q;total+=p.price*q;
  const line=document.createElement("div");line.className="cartline";
  const name=document.createElement("strong");name.textContent=p.name;
  const qty=document.createElement("span");qty.className="qty";
  const minus=document.createElement("button");minus.textContent="−";minus.onclick=()=>change(id,-1);
  const number=document.createElement("span");number.textContent=" "+q+" ";
  const plus=document.createElement("button");plus.textContent="+";plus.onclick=()=>change(id,1);
  const del=document.createElement("button");del.className="remove";del.textContent="Supprimer";del.onclick=()=>removeItem(id);
  qty.append(minus,number,plus,del);
  const subtotal=document.createElement("span");subtotal.textContent=money(p.price*q)+" F";
  line.append(name,qty,subtotal);box.append(line);
 });
 if(!count)box.textContent="Votre panier est vide.";
 document.getElementById("count").textContent=count;
 document.getElementById("total").textContent=money(total);
}
function toggleCart(){const el=document.getElementById("cart");el.style.display=el.style.display==="block"?"none":"block";if(el.style.display==="block")el.scrollIntoView({behavior:"smooth"})}
function addressToggle(){
 const delivery=document.getElementById("mode").value==="Livraison à domicile";
 document.getElementById("address-field").style.display=delivery?"block":"none";
 document.getElementById("address").required=delivery;
}
function order(e){
 e.preventDefault();
 if(!Object.keys(cart).length){alert("Votre panier est vide.");return}
 const name=document.getElementById("customer").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const mode=document.getElementById("mode").value;
 const address=document.getElementById("address").value.trim();
 const note=document.getElementById("note").value.trim();
 if(!name||!phone||!mode){alert("Veuillez remplir les champs obligatoires.");return}
 if(mode==="Livraison à domicile"&&!address){alert("Veuillez renseigner votre adresse.");return}
 let total=0;
 let msg="Bonjour ACM STORE, je souhaite passer une commande.\n\n";
 msg+="CLIENT : "+name+"\nTÉLÉPHONE : "+phone+"\nRÉCEPTION : "+mode+"\n";
 if(mode==="Livraison à domicile")msg+="ADRESSE : "+address+"\n";
 msg+="\nPRODUITS :\n";
 Object.entries(cart).forEach(([id,q])=>{
  const p=products.find(x=>x.id===Number(id));total+=p.price*q;
  msg+="- "+p.name+" | Quantité : "+q+" | "+money(p.price*q)+" FCFA\n";
 });
 msg+="\nTOTAL : "+money(total)+" FCFA\n";
 if(note)msg+="PRÉCISIONS : "+note+"\n";
 msg+="\nMerci de confirmer ma commande et les modalités de réception.";
 window.open("https://wa.me/2250509040037?text="+encodeURIComponent(msg),"_blank");
}
renderFilters();render();updateCart();
</script>
</body>
</html>
