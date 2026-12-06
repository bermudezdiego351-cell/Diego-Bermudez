<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#164e3d">
<title>Awoo Pets | Tienda veterinaria</title>
<style>
:root{--green:#164e3d;--green2:#21664f;--cream:#f5f7f3;--ink:#20332b;--muted:#68776f;--line:#e1e8e2;--white:#fff;--orange:#f2a65a}
*{box-sizing:border-box}body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,sans-serif;background:var(--cream);color:var(--ink)}
header{background:var(--green);color:white;padding:18px max(18px,calc((100% - 1120px)/2));display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}
.brand{font-size:25px;font-weight:850;letter-spacing:.4px}.brand small{display:block;font-size:11px;font-weight:500;letter-spacing:1.8px;color:#cde1d5}
nav{display:flex;gap:8px;flex-wrap:wrap}button,.btn{border:0;border-radius:12px;padding:11px 15px;font-weight:700;cursor:pointer;background:var(--green);color:white}
nav button{background:#ffffff1c;color:white}.container{max-width:1120px;margin:auto;padding:22px 18px}
.hero{background:linear-gradient(120deg,#e4efe7,#f8f4e9);border-radius:22px;padding:28px;display:flex;justify-content:space-between;align-items:center;gap:20px;margin-bottom:22px}
.hero h1{font-size:clamp(26px,5vw,42px);line-height:1.05;margin:0 0 10px;color:var(--green)}.hero p{margin:0;color:#4f6559;max-width:540px}.paw{font-size:70px}
.tools{display:flex;gap:10px;flex-wrap:wrap;margin:18px 0}.tools input,.tools select,input,textarea,select{padding:12px;border:1px solid var(--line);border-radius:10px;font:inherit;background:white;color:var(--ink)}.tools input{flex:1;min-width:210px}
.categories{display:flex;gap:8px;flex-wrap:wrap;margin:14px 0 20px}.categories button{background:white;color:var(--green);border:1px solid var(--line)}.categories button.active{background:var(--green);color:white}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(205px,1fr));gap:15px}.card{background:white;border:1px solid var(--line);border-radius:16px;overflow:hidden;display:flex;flex-direction:column}.product-art{height:130px;background:#edf4ee;display:grid;place-items:center;font-size:54px}.card-body{padding:14px;display:flex;flex-direction:column;gap:8px;flex:1}.card h3{margin:0;font-size:16px}.muted{color:var(--muted);font-size:13px}.price{font-weight:850;color:var(--green);font-size:18px}.card button{margin-top:auto}
.panel{background:white;border:1px solid var(--line);border-radius:16px;padding:18px;margin:16px 0}.panel h2,.panel h3{margin-top:0}.row{display:flex;gap:12px;flex-wrap:wrap}.row>*{flex:1;min-width:160px}.field{display:flex;flex-direction:column;gap:6px;margin:10px 0}.field label{font-size:13px;font-weight:700}.field input,.field select,.field textarea{width:100%}
.hidden{display:none!important}.cart-line{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid var(--line)}.qty{display:flex;align-items:center;gap:8px}.qty button{padding:5px 10px}.total{font-size:22px;font-weight:850;text-align:right;margin:15px 0}
.notice{background:#fff7e8;border:1px solid #f2dfb9;border-radius:12px;padding:12px;color:#705222;font-size:13px}
footer{text-align:center;padding:30px 16px;color:var(--muted);font-size:13px}
.admin-tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:15px}.admin-tabs button{background:#edf3ee;color:var(--green)}.admin-tabs button.active{background:var(--green);color:white}
table{width:100%;border-collapse:collapse;font-size:14px}td,th{text-align:left;padding:10px;border-bottom:1px solid var(--line)}.smallbtn{padding:7px 10px;font-size:12px}
@media(max-width:600px){header{align-items:flex-start}.hero{padding:22px}.paw{font-size:48px}.container{padding:16px 12px}.grid{grid-template-columns:repeat(2,minmax(0,1fr))}.product-art{height:105px}.card-body{padding:11px}}
</style>
</head>
<body>
<header>
 <div class="brand">🐾 AWOO PETS <small>TODO PARA SU MEJOR AMIGO</small></div>
 <nav><button onclick="showPage('shop')">Tienda</button><button onclick="showPage('cart')">🛒 Carrito <span id="cartCount">0</span></button><button onclick="showPage('admin')">Administrar</button></nav>
</header>
<main class="container">
<section id="shopPage">
 <div class="hero"><div><h1>Su mascota merece lo mejor.</h1><p>Alimentos, cuidado, salud y accesorios para los compañeros que hacen nuestra vida más feliz. Compra fácil en Awoo Pets.</p></div><div class="paw">🐶🐱</div></div>
 <div class="tools"><input id="search" placeholder="Buscar productos..." oninput="renderProducts()"><select id="sort" onchange="renderProducts()"><option value="default">Ordenar productos</option><option value="low">Menor precio</option><option value="high">Mayor precio</option></select></div>
 <div class="categories" id="categories"></div>
 <div class="grid" id="products"></div>
</section>
<section id="cartPage" class="hidden">
 <h1>Tu carrito</h1><div class="panel" id="cartItems"></div>
 <div class="panel"><h2>Finalizar pedido</h2>
  <div class="row"><div class="field"><label>Nombre completo</label><input id="customer" placeholder="Tu nombre"></div><div class="field"><label>Celular</label><input id="phone" placeholder="3XX XXX XXXX" inputmode="tel"></div></div>
  <div class="field"><label>¿Cómo recibes tu pedido?</label><select id="fulfillment" onchange="toggleDelivery()"><option value="delivery">Domicilio</option><option value="pickup">Recoger en punto físico</option></select></div>
  <div id="deliveryFields"><div class="row"><div class="field"><label>Dirección</label><input id="address" placeholder="Dirección de entrega"></div><div class="field"><label>Barrio</label><input id="neighborhood" placeholder="Barrio"></div></div><div class="field"><label>Indicaciones</label><textarea id="instructions" rows="2" placeholder="Casa, torre, referencias..."></textarea></div><div class="notice" id="deliveryPolicy">Domicilio gratis en sectores habilitados. Para sectores más lejanos se confirmará el costo antes de despachar.</div></div>
  <div id="pickupFields" class="notice hidden">Punto de recogida: <strong>Calle 24 # 18-110, Villavicencio, Meta</strong>. Confirmaremos contigo cuándo estará listo el pedido.</div>
  <div class="field"><label>Forma de pago</label><select id="payment"><option>Nequi</option><option>Daviplata</option><option>Transferencia bancaria</option><option>Pago contraentrega</option><option>Tarjeta / PSE (próximamente)</option></select></div>
  <div class="field"><label>Notas del pedido (opcional)</label><textarea id="notes" rows="2" placeholder="Indicaciones adicionales"></textarea></div>
  <div class="notice">Los pagos digitales y con tarjeta deben confirmarse con el comercio. Esta versión inicial no procesa pagos automáticamente.</div>
  <div class="total" id="checkoutTotal">$0</div><button style="width:100%" onclick="placeOrder()">Enviar pedido por WhatsApp</button>
 </div>
</section>
<section id="adminPage" class="hidden">
 <h1>Panel administrativo</h1>
 <div class="notice">WhatsApp de pedidos configurado: <strong>+57 311 357 0952</strong>. Punto de recogida: <strong>Calle 24 # 18-110, Villavicencio</strong>. Domicilio gratis en sectores habilitados; fuera de esa zona se debe informar y confirmar el costo antes del despacho.<br><br>Prototipo local: los cambios se guardan en este navegador. Para administrar desde varios dispositivos y recibir pedidos en un servidor, se debe conectar una base de datos y publicar la aplicación.</div>
 <div class="admin-tabs"><button class="active" onclick="adminTab('productsAdmin',this)">Productos</button><button onclick="adminTab('ordersAdmin',this)">Pedidos</button></div>
 <div id="productsAdmin" class="panel"><h2>Agregar producto</h2>
  <div class="row"><div class="field"><label>Nombre</label><input id="newName" placeholder="Ej. Concentrado adulto"></div><div class="field"><label>Precio (COP)</label><input id="newPrice" type="number" min="0" placeholder="45000"></div></div>
  <div class="row"><div class="field"><label>Categoría</label><select id="newCategory"><option>Concentrados</option><option>Medicamentos</option><option>Accesorios</option><option>Higiene</option><option>Otros</option></select></div><div class="field"><label>Emoji / imagen provisional</label><input id="newEmoji" placeholder="🐾" maxlength="4"></div></div>
  <div class="field"><label>Descripción</label><input id="newDescription" placeholder="Presentación, tamaño o detalles"></div><button onclick="addProduct()">Guardar producto</button>
  <h3 style="margin-top:24px">Productos publicados</h3><div id="adminProductList"></div>
 </div>
 <div id="ordersAdmin" class="panel hidden"><h2>Pedidos recibidos en este dispositivo</h2><div id="adminOrders"></div></div>
</section>
</main>
<footer>AWOO PETS · Villavicencio, Meta · Productos para consentir a tu mascota 🐾</footer>
<script>
const WA_NUMBER = "573113570952"; // WhatsApp Awoo Pets, Colombia.
const initialProducts = [
 {id:1,name:"Concentrado para perros",category:"Concentrados",price:0,emoji:"🐶",description:"Producto bajo pedido. Precio por confirmar."},
 {id:2,name:"Alimento para gatos",category:"Concentrados",price:0,emoji:"🐱",description:"Producto bajo pedido. Precio por confirmar."},
 {id:3,name:"Accesorios para mascotas",category:"Accesorios",price:0,emoji:"🦴",description:"Collares, juguetes y más."},
 {id:4,name:"Cuidado e higiene",category:"Higiene",price:0,emoji:"🧴",description:"Productos de aseo para mascotas."},
 {id:5,name:"Productos veterinarios",category:"Medicamentos",price:0,emoji:"🩺",description:"Consulta disponibilidad y uso con el veterinario."}
];
let products = JSON.parse(localStorage.getItem("awoo_products")||"null") || initialProducts;
let cart = JSON.parse(localStorage.getItem("awoo_cart")||"{}");
let orders = JSON.parse(localStorage.getItem("awoo_orders")||"[]");
let activeCategory="Todos";
const money=n=>new Intl.NumberFormat("es-CO",{style:"currency",currency:"COP",maximumFractionDigits:0}).format(n);
function save(){localStorage.setItem("awoo_products",JSON.stringify(products));localStorage.setItem("awoo_cart",JSON.stringify(cart));localStorage.setItem("awoo_orders",JSON.stringify(orders))}
function showPage(page){["shop","cart","admin"].forEach(p=>document.getElementById(p+"Page").classList.toggle("hidden",p!==page));if(page==="cart")renderCart();if(page==="admin"){renderAdminProducts();renderOrders()}}
function renderCategories(){let cats=["Todos",...new Set(products.map(p=>p.category))];document.getElementById("categories").innerHTML=cats.map(c=>`<button class="${activeCategory===c?'active':''}" onclick="activeCategory='${c}';renderCategories();renderProducts()">${c}</button>`).join("")}
function renderProducts(){renderCategories();let q=document.getElementById("search").value.toLowerCase();let list=products.filter(p=>(activeCategory==="Todos"||p.category===activeCategory)&&(p.name+" "+p.description).toLowerCase().includes(q));let sort=document.getElementById("sort").value;if(sort==="low")list.sort((a,b)=>a.price-b.price);if(sort==="high")list.sort((a,b)=>b.price-a.price);document.getElementById("products").innerHTML=list.map(p=>`<article class="card"><div class="product-art">${safe(p.emoji||"🐾")}</div><div class="card-body"><span class="muted">${safe(p.category)}</span><h3>${safe(p.name)}</h3><div class="muted">${safe(p.description||"")}</div><div class="price">${p.price?money(p.price):"Precio por confirmar"}</div><button onclick="addToCart(${p.id})">Agregar al carrito</button></div></article>`).join("")||"<p>No encontramos productos con esa búsqueda.</p>";updateCount()}
function safe(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function addToCart(id){cart[id]=(cart[id]||0)+1;save();updateCount();alert("Producto agregado al carrito")}
function updateCount(){document.getElementById("cartCount").textContent=Object.values(cart).reduce((a,b)=>a+b,0)}
function renderCart(){let entries=Object.entries(cart).filter(([id,q])=>q>0);let total=0;let html=entries.map(([id,q])=>{let p=products.find(x=>x.id==id);if(!p)return"";total+=p.price*q;return`<div class="cart-line"><div><strong>${safe(p.name)}</strong><div class="muted">${p.price?money(p.price):"Precio por confirmar"}</div></div><div class="qty"><button onclick="changeQty(${id},-1)">−</button>${q}<button onclick="changeQty(${id},1)">+</button></div></div>`}).join("");document.getElementById("cartItems").innerHTML=html||"Tu carrito está vacío.";document.getElementById("checkoutTotal").textContent="Total estimado: "+money(total)+(entries.some(([id])=>!products.find(p=>p.id==id).price)?" + productos por cotizar":"")}
function changeQty(id,d){cart[id]=(cart[id]||0)+d;if(cart[id]<=0)delete cart[id];save();renderCart();updateCount()}
function toggleDelivery(){let pickup=document.getElementById("fulfillment").value==="pickup";document.getElementById("deliveryFields").classList.toggle("hidden",pickup);document.getElementById("pickupFields").classList.toggle("hidden",!pickup)}
function placeOrder(){let entries=Object.entries(cart).filter(([id,q])=>q>0);if(!entries.length){alert("Agrega al menos un producto.");return}let customer=document.getElementById("customer").value.trim(),phone=document.getElementById("phone").value.trim();if(!customer||!phone){alert("Completa tu nombre y celular.");return}let fulfillment=document.getElementById("fulfillment").value;let address=document.getElementById("address").value.trim();let neighborhood=document.getElementById("neighborhood").value.trim();if(fulfillment==="delivery"&&(!address||!neighborhood)){alert("Completa dirección y barrio.");return}
let lines=entries.map(([id,q])=>{let p=products.find(x=>x.id==id);return`${q} x ${p.name} — ${p.price?money(p.price):"Precio por confirmar"}`});let total=entries.reduce((s,[id,q])=>s+(products.find(p=>p.id==id)?.price||0)*q,0);let order={id:Date.now(),date:new Date().toLocaleString("es-CO"),customer,phone,fulfillment,address,neighborhood,payment:document.getElementById("payment").value,items:lines,total,status:"Pendiente"};orders.unshift(order);save();let msg=`Hola, quiero realizar este pedido en Awoo Pets:%0A%0A${encodeURIComponent(lines.join("\n"))}%0A%0ATotal estimado: ${encodeURIComponent(money(total))}%0ACliente: ${encodeURIComponent(customer)}%0ACelular: ${encodeURIComponent(phone)}%0AEntrega: ${fulfillment==="delivery"?"Domicilio":"Recoger en tienda"}%0A${fulfillment==="delivery"? "Dirección: "+encodeURIComponent(address+", "+neighborhood)+"%0AIndicaciones: "+encodeURIComponent(document.getElementById("instructions").value):"Punto de recogida: "+encodeURIComponent("Calle 24 # 18-110, Villavicencio, Meta")}%0APago: ${encodeURIComponent(order.payment)}%0ANotas: ${encodeURIComponent(document.getElementById("notes").value)}`;
cart={};save();updateCount();if(WA_NUMBER){window.open(`https://wa.me/${WA_NUMBER}?text=${msg}`,"_blank")}else{let plain=decodeURIComponent(msg.replaceAll("%0A","\n"));navigator.clipboard?.writeText(plain);alert("Pedido guardado en este dispositivo. Configura el número de WhatsApp del negocio en el código para enviar el pedido directamente. El texto del pedido se intentó copiar.")}showPage("shop")}
function addProduct(){let name=document.getElementById("newName").value.trim(),price=Number(document.getElementById("newPrice").value);if(!name||price<0||!Number.isFinite(price)){alert("Ingresa nombre y precio válido.");return}products.push({id:Date.now(),name,price,category:document.getElementById("newCategory").value,emoji:document.getElementById("newEmoji").value||"🐾",description:document.getElementById("newDescription").value});save();["newName","newPrice","newEmoji","newDescription"].forEach(id=>document.getElementById(id).value="");renderAdminProducts();renderProducts()}
function renderAdminProducts(){document.getElementById("adminProductList").innerHTML=products.map(p=>`<div class="cart-line"><div><strong>${safe(p.emoji)} ${safe(p.name)}</strong><div class="muted">${money(p.price)} · ${safe(p.category)}</div></div><button class="smallbtn" onclick="deleteProduct(${p.id})">Eliminar</button></div>`).join("")}
function deleteProduct(id){if(confirm("¿Eliminar este producto?")){products=products.filter(p=>p.id!==id);delete cart[id];save();renderAdminProducts();renderProducts()}}
function renderOrders(){document.getElementById("adminOrders").innerHTML=orders.length?orders.map(o=>`<div class="panel"><strong>Pedido #${o.id}</strong><div class="muted">${safe(o.date)} · ${safe(o.status)}</div><p>${safe(o.customer)} · ${safe(o.phone)}</p><p>${o.items.map(safe).join("<br>")}</p><p><strong>${money(o.total)}</strong> · ${safe(o.payment)}</p><p>${o.fulfillment==="delivery"?"Domicilio: "+safe(o.address)+", "+safe(o.neighborhood):"Recogida en tienda"}</p><button class="smallbtn" onclick="markDone(${o.id})">Marcar preparado / entregado</button></div>`).join(""):"Aún no hay pedidos guardados en este navegador."}
function markDone(id){let o=orders.find(x=>x.id===id);if(o)o.status="Preparado / entregado";save();renderOrders()}
function adminTab(id,btn){document.getElementById("productsAdmin").classList.toggle("hidden",id!=="productsAdmin");document.getElementById("ordersAdmin").classList.toggle("hidden",id!=="ordersAdmin");document.querySelectorAll(".admin-tabs button").forEach(b=>b.classList.remove("active"));btn.classList.add("active")}
renderProducts();updateCount();
</script>
</body></html>
