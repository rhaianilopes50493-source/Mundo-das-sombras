<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#0b0b0b">
<meta name="description" content="MODA STREET 2 — moda streetwear, atitude e estilo urbano.">
<title>MODA STREET 2 — Streetwear</title>
<style>
:root{--bg:#090909;--panel:#151515;--muted:#a5a5a5;--line:#292929;--white:#f5f5f5}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--white);font-family:Arial,Helvetica,sans-serif}
header{height:72px;padding:0 6%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);position:sticky;top:0;background:#090909ed;backdrop-filter:blur(12px);z-index:5}
.logo{font-weight:950;font-size:clamp(17px,3vw,25px);letter-spacing:2px}.logo span{color:#888}
nav{display:flex;gap:24px}nav a{color:#ddd;text-decoration:none;font-size:12px;letter-spacing:1px}
.cart{border:1px solid #eee;background:#eee;color:#090909;padding:11px 14px;font-weight:800;cursor:pointer}
.hero{min-height:490px;padding:85px 8%;display:flex;align-items:flex-start;justify-content:center;flex-direction:column;background:linear-gradient(90deg,#080808 0%,#080808dd 45%,#08080844 100%),url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?auto=format&fit=crop&w=1800&q=85') center/cover}
.kicker{font-size:11px;letter-spacing:4px;color:#bbb}.hero h1{font-size:clamp(48px,9vw,100px);line-height:.88;letter-spacing:-4px;margin:22px 0;font-weight:950}.hero p{color:#ccc;max-width:390px;line-height:1.6}.cta{display:inline-block;margin-top:18px;padding:15px 22px;background:#f4f4f4;color:#080808;text-decoration:none;font-size:12px;font-weight:900;letter-spacing:1px}
section{padding:66px 7%}.heading{display:flex;justify-content:space-between;align-items:end;margin-bottom:28px}.heading h2{font-size:clamp(25px,4vw,36px);margin:0;letter-spacing:-1px}.heading small{color:var(--muted);letter-spacing:2px}
.grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:17px}.product{background:var(--panel);padding-bottom:17px;overflow:hidden}.product img{display:block;width:100%;aspect-ratio:4/4.6;object-fit:cover;background:#222}.product h3{font-size:14px;margin:15px 13px 7px}.product .price{color:#bbb;margin:0 13px 14px;font-size:14px}.product button{margin:0 13px;padding:10px 12px;border:1px solid #eee;background:transparent;color:#fff;font-size:11px;font-weight:800;cursor:pointer}.product button:hover{background:#fff;color:#000}
.banner{background:#eee;color:#090909;padding:48px 7%;display:flex;justify-content:space-between;align-items:center;gap:20px}.banner h2{font-size:clamp(24px,5vw,42px);margin:0}.banner p{margin:8px 0 0;color:#444}.banner a{color:#090909;font-weight:900;text-decoration:none;white-space:nowrap}
.about{text-align:center;background:#111}.about p{max-width:620px;margin:15px auto 0;color:#aaa;line-height:1.8}
footer{padding:30px 7%;display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap;color:#888;font-size:11px;border-top:1px solid var(--line);letter-spacing:1px}
.drawer{display:none;position:fixed;inset:0;background:#0009;z-index:9}.drawer.open{display:block}.drawer-card{position:absolute;right:0;top:0;height:100%;width:min(390px,92vw);background:#151515;padding:25px;overflow:auto}.drawer-top{display:flex;justify-content:space-between;align-items:center}.drawer-top button,.remove{background:none;border:0;color:#fff;font-size:20px;cursor:pointer}.cart-row{padding:13px 0;border-bottom:1px solid #333;display:flex;justify-content:space-between;gap:10px;font-size:13px}.total{font-size:19px;font-weight:900;margin-top:22px}.checkout{width:100%;padding:15px;background:#eee;color:#000;border:0;font-weight:900;margin-top:15px;cursor:pointer}.note{font-size:11px;color:#999;line-height:1.5}
@media(max-width:760px){nav{display:none}.hero{min-height:420px}.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}section{padding:48px 5%}.product img{aspect-ratio:1/1.15}.banner{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>
<header>
  <div class="logo">MODA STREET <span>2®</span></div>
  <nav><a href="#">INÍCIO</a><a href="#loja">LOJA</a><a href="#sobre">SOBRE</a></nav>
  <button class="cart" onclick="openCart()">SACOLA (<span id="count">0</span>)</button>
</header>
<main>
  <section class="hero">
    <div class="kicker">DROP 001 · STREET CULTURE</div>
    <h1>VISTA SUA<br>ATITUDE.</h1>
    <p>Peças urbanas, identidade própria e estilo sem pedir licença.</p>
    <a class="cta" href="#loja">COMPRAR AGORA ↗</a>
  </section>
  <section id="loja">
    <div class="heading"><h2>PEÇAS EM DESTAQUE</h2><small>MODA STREET 2 / 001</small></div>
    <div class="grid" id="products"></div>
  </section>
  <div class="banner"><div><h2>SEU CORRE. SEU ESTILO.</h2><p>Streetwear feito para marcar presença.</p></div><a href="#loja">VER COLEÇÃO ↗</a></div>
  <section class="about" id="sobre"><div class="kicker">QUEM SOMOS</div><h2>MAIS QUE ROUPA. É IDENTIDADE.</h2><p>A MODA STREET 2 celebra a cultura urbana e a liberdade de criar seu próprio visual. Escolha suas peças e monte seu estilo.</p></section>
</main>
<footer><span>MODA STREET 2®</span><span>INSTAGRAM · CONTATO</span><span>© 2026</span></footer>
<div class="drawer" id="drawer" onclick="if(event.target===this)closeCart()">
 <div class="drawer-card">
  <div class="drawer-top"><h2>SUA SACOLA</h2><button onclick="closeCart()" aria-label="Fechar">×</button></div>
  <div id="cartItems"></div><div class="total" id="total">Total: R$ 0,00</div>
  <button class="checkout" onclick="checkout()">FINALIZAR PEDIDO PELO WHATSAPP</button>
  <p class="note">Demonstração: antes de vender de verdade, configure o número de WhatsApp, estoque, entrega e formas de pagamento da loja.</p>
 </div>
</div>
<script>
const whatsappNumber = "5511946232236"; // WhatsApp da loja: Brasil + DDD + número.
const products=[
 {name:"Camiseta Oversized Essential",price:89.90,image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=700&q=85"},
 {name:"Calça Baggy Urban",price:159.90,image:"https://images.unsplash.com/photo-1542272604-787c3835535d?auto=format&fit=crop&w=700&q=85"},
 {name:"Tênis Street Classic",price:219.90,image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=700&q=85"},
 {name:"Boné Minimal",price:69.90,image:"https://images.unsplash.com/photo-1588850561407-ed78c282e89b?auto=format&fit=crop&w=700&q=85"}
];
let cart=[];
const brl=n=>n.toLocaleString("pt-BR",{style:"currency",currency:"BRL"});
document.getElementById("products").innerHTML=products.map((p,i)=>`<article class="product"><img src="${p.image}" alt="${p.name}" loading="lazy"><h3>${p.name}</h3><div class="price">${brl(p.price)}</div><button onclick="addToCart(${i})">ADICIONAR À SACOLA +</button></article>`).join("");
function addToCart(i){cart.push(products[i]);renderCart();openCart()}
function renderCart(){
 document.getElementById("count").textContent=cart.length;
 document.getElementById("cartItems").innerHTML=cart.length?cart.map((p,i)=>`<div class="cart-row"><span>${p.name}<br>${brl(p.price)}</span><button class="remove" onclick="removeItem(${i})" aria-label="Remover">×</button></div>`).join(""):"<p class='note'>Sua sacola ainda está vazia.</p>";
 document.getElementById("total").textContent="Total: "+brl(cart.reduce((s,p)=>s+p.price,0));
}
function removeItem(i){cart.splice(i,1);renderCart()}
function openCart(){document.getElementById("drawer").classList.add("open")}
function closeCart(){document.getElementById("drawer").classList.remove("open")}
function checkout(){
 if(!cart.length){alert("Adicione um produto à sacola primeiro.");return}
 if(!whatsappNumber){alert("A loja ainda precisa cadastrar o número de WhatsApp para receber pedidos.");return}
 const lines=cart.map(p=>`- ${p.name}: ${brl(p.price)}`).join("\n");
 const total=brl(cart.reduce((s,p)=>s+p.price,0));
 const msg=encodeURIComponent(`Olá! Quero fazer um pedido na MODA STREET 2:\n${lines}\nTotal: ${total}`);
 window.open(`https://wa.me/${whatsappNumber}?text=${msg}`,"_blank");
}
renderCart();
</script>
</body>
</html>
