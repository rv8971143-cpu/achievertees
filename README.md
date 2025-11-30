/* AchieverTees - frontend logic */
const PRODUCTS = [
  {id:1, title:"Motivation Tee - Black", price:599, img:"assets/tee1.png", tags:["motivation"], colors:["Black","Pista"], sizes:["S","M","L","XL"], stock:12},
  {id:2, title:"Earthworm Mascot Tee - White", price:649, img:"assets/tee2.png", tags:["mascot"], colors:["White","Chocolate"], sizes:["S","M","L"], stock:8},
  {id:3, title:"Girls Edition - Pista", price:579, img:"assets/tee3.png", tags:["girls"], colors:["Pista"], sizes:["S","M","L"], stock:6},
  {id:4, title:"Boys Edition - Chocolate", price:599, img:"assets/tee4.png", tags:["boys"], colors:["Chocolate","Black"], sizes:["M","L","XL"], stock:10}
];

const cart = JSON.parse(localStorage.getItem("achiever_cart")||"[]");
const cartCountEl = document.getElementById("cart-count");
const cartDrawer = document.getElementById("cart-drawer");
const cartItemsEl = document.getElementById("cart-items");
const cartTotalEl = document.getElementById("cart-total");
const collectionsGrid = document.getElementById("collections-grid");
const modal = document.getElementById("product-modal");
const modalBody = document.getElementById("modal-body");
const testimonialsEl = document.getElementById("testimonials");
const yearEl = document.getElementById("year");

yearEl.textContent = new Date().getFullYear();

/* Render products */
function renderProducts(){
  collectionsGrid.innerHTML = "";
  PRODUCTS.forEach(p=>{
    const card = document.createElement("div");
    card.className="card";
    card.innerHTML = `
      <img src="${p.img}" alt="${p.title}">
      <h4>${p.title}</h4>
      <div class="price">₹${p.price}</div>
      <div style="margin-top:8px">
        <button class="btn ghost" data-id="${p.id}" onclick="openProduct(${p.id})">View</button>
        <button class="btn primary" onclick="addToCart(${p.id})">Add</button>
      </div>
    `;
    collectionsGrid.appendChild(card);
  });
}

/* Product modal */
window.openProduct = function(id){
  const p = PRODUCTS.find(x=>x.id===id);
  modalBody.innerHTML = `
    <div style="display:flex;gap:18px;flex-wrap:wrap">
      <img src="${p.img}" alt="${p.title}" style="width:260px;border-radius:8px">
      <div style="flex:1">
        <h2>${p.title}</h2>
        <p style="color:#666">₹${p.price}</p>
        <p>Available: ${p.stock}</p>
        <label>Size</label>
        <select id="select-size">${p.sizes.map(s=>`<option>${s}</option>`).join("")}</select>
        <label style="display:block;margin-top:8px">Color</label>
        <select id="select-color">${p.colors.map(c=>`<option>${c}</option>`).join("")}</select>
        <div style="margin-top:12px">
          <button class="btn primary" onclick="addToCart(${p.id})">Add to Cart</button>
          <button class="btn ghost" onclick="openSizeChart()">Size Chart</button>
        </div>
        <p style="margin-top:12px;color:#444">Product video / try-on preview coming soon.</p>
      </div>
    </div>
  `;
  modal.classList.remove("hidden");
  modal.setAttribute("aria-hidden","false");
}
document.getElementById("modal-close").onclick = ()=>closeModal();
modal.onclick = (e)=>{ if(e.target === modal) closeModal(); }
function closeModal(){ modal.classList.add("hidden"); modal.setAttribute("aria-hidden","true"); }

/* Size Chart */
window.openSizeChart = function(){
  modalBody.innerHTML = `<h3>Size Chart</h3>
    <table style="width:100%;border-collapse:collapse">
      <tr><th>Size</th><th>Chest (in)</th><th>Length (in)</th></tr>
      <tr><td>S</td><td>34</td><td>26</td></tr>
      <tr><td>M</td><td>38</td><td>27</td></tr>
      <tr><td>L</td><td>40</td><td>28</td></tr>
      <tr><td>XL</td><td>42</td><td>29</td></tr>
    </table>
    <div style="margin-top:12px"><button class="btn ghost" onclick="closeModal()">Close</button></div>
  `;
}

/* Cart logic */
function saveCart(){ localStorage.setItem("achiever_cart", JSON.stringify(cart)); renderCart(); }
function addToCart(id){
  const p = PRODUCTS.find(x=>x.id===id);
  const exists = cart.find(i=>i.id===id);
  if(exists){ exists.qty++; }
  else cart.push({id:p.id,title:p.title,price:p.price,qty:1});
  saveCart();
  openCart();
  showToast(`${p.title} added to cart`);
}
function renderCart(){
  cartCountEl.textContent = cart.reduce((s,i)=>s+i.qty,0);
  cartItemsEl.innerHTML = "";
  cart.forEach(item=>{
    const div = document.createElement("div");
    div.className="item";
    div.innerHTML = `
      <div style="flex:1">
        <strong>${item.title}</strong>
        <div>₹${item.price} × ${item.qty}</div>
        <div style="margin-top:6px">
          <button onclick="changeQty(${item.id},-1)">-</button>
          <button onclick="changeQty(${item.id},1)">+</button>
          <button onclick="removeFromCart(${item.id})">Remove</button>
        </div>
      </div>
    `;
    cartItemsEl.appendChild(div);
  });
  cartTotalEl.textContent = cart.reduce((s,i)=>s + i.qty * i.price,0);
}
function changeQty(id,delta){
  const it = cart.find(i=>i.id===id);
  if(!it) return;
  it.qty += delta;
  if(it.qty < 1) it.qty = 1;
  saveCart();
}
function removeFromCart(id){
  const idx = cart.findIndex(i=>i.id===id);
  if(idx>-1){ cart.splice(idx,1); saveCart(); }
}
function openCart(){ cartDrawer.classList.add("open"); renderCart(); }
function closeCart(){ cartDrawer.classList.remove("open"); }
document.getElementById("open-cart").onclick = openCart;
document.getElementById("close-cart").onclick = closeCart;

/* Checkout simulation */
document.getElementById("checkout-btn").onclick = function(){
  if(cart.length===0){ alert("Cart is empty"); return; }
  const total = cart.reduce((s,i)=>s+i.qty*i.price,0);
  // simple checkout flow
  const name = prompt("Enter your name for order:");
  if(!name) return;
  const address = prompt("Delivery address:");
  if(!address) return;
  // simulate order success
  cart.length = 0; saveCart();
  alert(`Thanks ${name}! Order placed. Total: ₹${total}. You will receive an email & WhatsApp update.`);
}

/* Simple toast */
function showToast(msg){
  const t = document.createElement("div");
  t.textContent = msg; t.style.cssText = "position:fixed;left:50%;transform:translateX(-50%);bottom:120px;background:#111;color:#fff;padding:8px 14px;border-radius:8px;z-index:9999";
  document.body.appendChild(t);
  setTimeout(()=>t.remove(),2200);
}

/* Testimonials */
const TESTS = [
  {name:"Ananya", text:"Top quality tees! Loved the design."},
  {name:"Rohit", text:"Fast delivery, comfy fabric."},
  {name:"Pooja", text:"My son loves the mascot tee."}
];
function renderTestimonials(){
  testimonialsEl.innerHTML = "";
  TESTS.forEach(t=>{
    const d = document.createElement("div"); d.className="t";
    d.innerHTML = `<strong>${t.name}</strong><p>${t.text}</p>`;
    testimonialsEl.appendChild(d);
  });
}

/* Theme toggle */
const themeBtn = document.getElementById("theme-toggle");
themeBtn.onclick = ()=>{
  document.body.classList.toggle("dark");
  document.body.classList.toggle("light");
}

/* Newsletter popup */
const newsPopup = document.getElementById("newsletter-popup");
const newsShown = localStorage.getItem("achiever_news_shown");
if(!newsShown) setTimeout(()=>newsPopup.classList.remove("hidden"),3000);
document.getElementById("close-news").onclick = ()=>{ newsPopup.classList.add("hidden"); localStorage.setItem("achiever_news_shown","1"); }
document.getElementById("news-submit").onclick = ()=>{
  const email = document.getElementById("news-email").value.trim();
  if(!email){ alert("Enter email"); return; }
  localStorage.setItem("achiever_news_shown","1");
  newsPopup.classList.add("hidden");
  showToast("Welcome! 10% coupon sent to your email (demo).");
}

/* Offer banner */
document.getElementById("close-banner").onclick = ()=>document.getElementById("offer-banner").style.display="none";

/* Sale countdown */
function startCountdown(end){
  function upd(){
    const now = new Date();
    const diff = end - now;
    if(diff<=0){ document.getElementById("countdown").textContent = "Sale ended"; clearInterval(interval); return; }
    const hrs = Math.floor(diff/1000/60/60);
    const mins = Math.floor((diff/1000/60)%60);
    const secs = Math.floor((diff/1000)%60);
    document.getElementById("countdown").textContent = `${hrs}h ${mins}m ${secs}s left`;
  }
  upd();
  const interval = setInterval(upd,1000);
}
const saleEnd = new Date(); saleEnd.setHours(saleEnd.getHours()+12);
startCountdown(saleEnd);

/* Real-time fake sales popup */
function fakeSale(){
  const p = PRODUCTS[Math.floor(Math.random()*PRODUCTS.length)];
  showToast(`${p.title} bought just now!`);
}
setInterval(fakeSale,25000);

/* Contact form */
document.getElementById("contact-form").onsubmit = function(e){
  e.preventDefault();
  showToast("Message sent. We'll contact you soon.");
  e.target.reset();
}

/* Init render */
renderProducts();

:root{
  --black:#000000;
  --white:#ffffff;
  --pista:#C3E8C3;
  --choco:#5B3A29;
  --muted:#666;
  --max-width:1100px;
  --shadow: 0 8px 24px rgba(12,12,12,0.08);
  font-family: Inter, system-ui, Arial, sans-serif;
}

*{box-sizing:border-box}
body{margin:0;color:var(--black);background:var(--white);line-height:1.5}
.light{background:linear-gradient(180deg,#fff,#fbfff9)}
.dark{background:#0b0b0b;color:#fff}

/* Banner */
.banner{background:var(--choco);color:#fff;padding:8px 14px;text-align:center;position:relative}
.banner button{position:absolute;right:8px;top:6px;background:transparent;border:none;color:#fff;font-size:16px;cursor:pointer}

/* Header */
.header{display:flex;align-items:center;justify-content:space-between;padding:14px 22px;max-width:var(--max-width);margin:0 auto}
.brand{display:flex;gap:12px;align-items:center}
.brand h1{margin:0;color:var(--choco);font-size:20px}
.brand .tagline{margin:0;font-size:12px;color:var(--muted)}
.mascot{width:48px;height:48px;object-fit:contain}
.nav a{margin:0 8px;text-decoration:none;color:inherit;font-size:15px}
.actions{display:flex;gap:8px;align-items:center}

/* Hero */
.hero{display:flex;gap:40px;align-items:center;justify-content:space-between;max-width:var(--max-width);margin:22px auto;padding:40px 22px;border-radius:16px}
.hero-left{flex:1}
.hero-right{flex:1;display:flex;justify-content:center;position:relative}
.hero h2{font-size:36px;margin:0 0 12px;color:var(--choco)}
.hero p{color:var(--muted);margin:0 0 16px}
.btn{padding:10px 16px;border-radius:12px;border:none;cursor:pointer;text-decoration:none;display:inline-block}
.btn.primary{background:var(--choco);color:#fff}
.btn.ghost{background:transparent;border:1px solid var(--choco);color:var(--choco)}
.hero-mock{width:320px;border-radius:14px;box-shadow:var(--shadow)}
.mascot-bubble{position:absolute;right:40px;bottom:60px;background:var(--pista);padding:8px;border-radius:999px;font-weight:bold}

/* Sections */
.section{max-width:var(--max-width);margin:30px auto;padding:30px 22px}
.section.alt{background:rgba(0,0,0,0.03);border-radius:12px}
h3{margin:0 0 18px;font-size:24px;color:var(--choco)}

/* Grid */
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.card{background:#fff;border-radius:12px;padding:12px;box-shadow:var(--shadow);text-align:center}
.card img{width:100%;border-radius:8px}
.price{font-weight:700;color:var(--choco);margin-top:8px}

/* About */
.about-grid{display:grid;grid-template-columns:1fr 320px;gap:18px;align-items:center}
.quality-card img{width:100%;border-radius:10px}

/* Testimonials */
.testimonials{display:flex;gap:12px;flex-wrap:wrap}
.testimonials .t{background:#fff;padding:12px;border-radius:12px;box-shadow:var(--shadow);width:230px}

/* Blog */
.blog-cards{display:flex;gap:12px}
.blog-cards article{background:#fff;padding:12px;border-radius:12px;box-shadow:var(--shadow);flex:1}

/* Footer */
.footer{background:#111;color:#fff;padding:24px 22px;margin-top:30px}
.footer-grid{display:flex;gap:18px;max-width:var(--max-width);margin:0 auto;justify-content:space-between}

/* Cart Drawer */
.cart-drawer{position:fixed;right:-420px;top:0;width:380px;height:100%;background:var(--white);box-shadow:-8px 0 40px rgba(0,0,0,0.2);transition:right .32s;z-index:1600;padding:12px;display:flex;flex-direction:column}
.cart-drawer.open{right:0}
.cart-items{flex:1;overflow:auto}
.cart-items .item{display:flex;gap:10px;padding:10px;border-bottom:1px solid #eee}
.cart-footer{padding:12px;border-top:1px solid #eee;display:flex;flex-direction:column;gap:8px}
.modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,0.5);z-index:2000}
.modal.hidden{display:none}
.modal-content{background:var(--white);padding:18px;border-radius:12px;max-width:900px;width:90%;position:relative}
.modal-close{position:absolute;right:12px;top:8px;background:transparent;border:none;font-size:18px;cursor:pointer}

/* Floating whatsapp */
.whatsapp{position:fixed;right:18px;bottom:18px;background:var(--pista);padding:12px;border-radius:12px;text-decoration:none;box-shadow:var(--shadow);font-size:20px}

/* Newsletter popup */
.newsletter{position:fixed;right:18px;bottom:80px;background:var(--white);padding:16px;border-radius:12px;box-shadow:var(--shadow);width:300px;z-index:1700}
.hidden{display:none}

/* Responsive */
@media(max-width:880px){
  .hero{flex-direction:column;text-align:center}
  .about-grid{grid-template-columns:1fr}
  .footer-grid{flex-direction:column;gap:12px}
  .cart-drawer{width:100%;right:-100%}
  .cart-drawer.open{right:0}
}

renderTestimonials();
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>AchieverTees — Wear Your Achievement</title>
  <meta name="description" content="AchieverTees - Motivational, Stylish T-shirts.">
  <link rel="stylesheet" href="style.css">
</head>
<body class="light">
  <!-- Top Offer Banner -->
  <div id="offer-banner" class="banner">
    🔥 Buy 2 Get 1 Free • Use CODE: ACHIEVE • <span id="countdown"></span>
    <button id="close-banner" aria-label="Close offer">✕</button>
  </div>

  <!-- Header -->
  <header class="header">
    <div class="brand">
      <img src="assets/mascot.png" alt="AchieverTees mascot" class="mascot">
      <div>
        <h1>AchieverTees</h1>
        <p class="tagline">Wear Your Achievement</p>
      </div>
    </div>

    <nav class="nav">
      <a href="#home">Home</a>
      <a href="#collections">Collections</a>
      <a href="#about">About</a>
      <a href="#blog">Blog</a>
      <a href="#contact">Contact</a>
    </nav>

    <div class="actions">
      <button id="theme-toggle" title="Toggle dark/light">🌗</button>
      <button id="open-cart" aria-label="Open cart">Cart (<span id="cart-count">0</span>)</button>
    </div>
  </header>

  <!-- Hero -->
  <section id="home" class="hero">
    <div class="hero-left">
      <h2>Wear Your Achievement</h2>
      <p>Motivational. Stylish. Unique. Designed to bring out the achiever in you.</p>
      <div class="hero-ctas">
        <a href="#collections" class="btn primary">Shop Collections</a>
        <button id="explore-collection" class="btn ghost">Explore New Drops</button>
      </div>
      <ul class="feature-list">
        <li>✅ 100% Cotton</li>
        <li>✅ Free Shipping over ₹999</li>
        <li>✅ 30-day returns</li>
      </ul>
    </div>
    <div class="hero-right">
      <img src="assets/tee-mock.png" alt="AchieverTees Mockup" class="hero-mock">
      <div class="mascot-bubble">⭐</div>
    </div>
  </section>

  <!-- Collections / Products -->
  <section id="collections" class="section">
    <h3>Latest Collections</h3>
    <div id="collections-grid" class="grid"></div>
  </section>

  <!-- About -->
  <section id="about" class="section alt">
    <h3>About AchieverTees</h3>
    <div class="about-grid">
      <div>
        <p><strong>AchieverTees</strong> is a motivational T-shirt brand centered around a cute earthworm mascot with a star on its tail. We make stylish, comfortable tees for students and young achievers.</p>
        <ul>
          <li>Made in India • Sustainable Prints</li>
          <li>Fast shipping • Quality guarantee</li>
          <li>Founder: Rajeev Raj</li>
        </ul>
      </div>
      <div class="quality-card">
        <img src="assets/packaging.png" alt="Packaging preview">
        <p>Premium packaging — premium experience.</p>
      </div>
    </div>
  </section>

  <!-- Testimonials -->
  <section class="section">
    <h3>What Customers Say</h3>
    <div class="testimonials" id="testimonials">
      <!-- populated JS -->
    </div>
  </section>

  <!-- Blog preview -->
  <section id="blog" class="section alt">
    <h3>From the Blog</h3>
    <div class="blog-cards">
      <article>
        <h4>How to style motivational tees</h4>
        <p>Quick tips to make your AchieverTees pop with any outfit.</p>
        <a href="#">Read more →</a>
      </article>
      <article>
        <h4>Meet the mascot: Earthy</h4>
        <p>Story behind our earthworm with a star tail.</p>
        <a href="#">Read more →</a>
      </article>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="section">
    <h3>Contact & Support</h3>
    <form id="contact-form" class="contact-form">
      <input name="name" placeholder="Your name" required>
      <input name="email" placeholder="Email" type="email" required>
      <textarea name="message" placeholder="Message" required></textarea>
      <button class="btn primary" type="submit">Send Message</button>
    </form>
    <div class="support">
      <p>WhatsApp: <a href="https://wa.me/919000000000" target="_blank">+91 90000 00000</a></p>
      <p>Email: <a href="mailto:hello@achievertees.in">hello@achievertees.in</a></p>
    </div>
  </section>

  <!-- Footer -->
  <footer class="footer">
    <div class="footer-grid">
      <div>
        <h4>AchieverTees</h4>
        <p>© <span id="year"></span> AchieverTees. All rights reserved.</p>
      </div>
      <div>
        <h4>Quick Links</h4>
        <a href="#collections">Shop</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </div>
      <div>
        <h4>Policies</h4>
        <a href="#">Return Policy</a>
        <a href="#">Shipping</a>
      </div>
    </div>
  </footer>

  <!-- Cart Drawer -->
  <aside id="cart-drawer" class="cart-drawer">
    <header>
      <h4>Your Cart</h4>
      <button id="close-cart">Close</button>
    </header>
    <div id="cart-items" class="cart-items"></div>
    <div class="cart-footer">
      <div class="totals">Total: ₹<span id="cart-total">0</span></div>
      <button id="checkout-btn" class="btn primary">Checkout</button>
    </div>
  </aside>

  <!-- Product Modal -->
  <div id="product-modal" class="modal hidden" aria-hidden="true">
    <div class="modal-content">
      <button id="modal-close" class="modal-close">✕</button>
      <div id="modal-body"></div>
    </div>
  </div>

  <!-- Floating WhatsApp -->
  <a id="whatsapp-btn" class="whatsapp" href="https://wa.me/919000000000" target="_blank" title="Chat on WhatsApp">💬</a>

  <!-- Newsletter popup -->
  <div id="newsletter-popup" class="newsletter hidden">
    <button id="close-news" class="modal-close">✕</button>
    <h4>Join the Achiever Club</h4>
    <p>Get 10% off on your first order + early access to drops.</p>
    <input id="news-email" placeholder="Enter email">
    <button id="news-submit" class="btn primary">Join & Claim</button>
  </div>

  <script src="script.js"></script>
</body>
</html>

renderCart();
