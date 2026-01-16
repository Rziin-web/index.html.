<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>R&E FITNESS | Moda Luxuosa</title>
<style>
  body { font-family: Arial, sans-serif; margin:0; padding:0; background:#fff; color:#111; }
  header { display:flex; justify-content:space-between; align-items:center; padding:20px 50px; background:#000; color:#fff; }
  header h1 { font-size:28px; font-weight:bold; }
  nav a { margin-left:20px; font-weight:500; color:#fff; }
  .hero { background:linear-gradient(135deg,#f5f5f5,#e0e0e0); text-align:center; padding:100px 20px; }
  .hero h2 { font-size:40px; margin-bottom:20px; }
  .hero p { font-size:18px; margin-bottom:30px; }
  .hero button { padding:15px 30px; background:#000; color:#fff; border:none; font-size:16px; cursor:pointer; }
  .products { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:30px; padding:50px; }
  .product-card { border:1px solid #ddd; border-radius:10px; padding:20px; text-align:center; transition:transform 0.3s; }
  .product-card:hover { transform:scale(1.05); }
  .product-card img { width:100%; border-radius:10px; }
  .product-card h3 { margin:15px 0 10px; }
  .product-card p { margin-bottom:15px; font-weight:bold; }
  .product-card button { padding:10px 20px; background:#000; color:#fff; border:none; cursor:pointer; }
  .about, .contact { padding:50px; text-align:center; }
  .about { background:#f5f5f5; }
  .about h2, .contact h2 { margin-bottom:20px; }
  .about p { max-width:700px; margin:0 auto; font-size:18px; line-height:1.6; }
  footer { background:#000; color:#fff; text-align:center; padding:20px; }
  .cart { position:fixed; top:20px; right:20px; background:#000; color:#fff; padding:15px; border-radius:10px; cursor:pointer; }
  .cart-items { position:fixed; top:70px; right:20px; background:#fff; border:1px solid #ddd; padding:20px; border-radius:10px; width:300px; display:none; max-height:80vh; overflow-y:auto; }
  .cart-items h3 { margin-top:0; }
  .cart-item { display:flex; justify-content:space-between; margin-bottom:10px; }
  .coupon { margin:10px 0; display:flex; gap:10px; }
  .coupon input { flex:1; padding:5px; }
  .coupon button { padding:5px 10px; background:#000; color:#fff; border:none; cursor:pointer; }
  .checkout { margin-top:15px; padding:10px; background:#000; color:#fff; border:none; width:100%; cursor:pointer; font-weight:bold; }
</style>
</head>
<body>

<header>
  <h1>R&E FITNESS</h1>
  <nav>
    <a href="#home">Home</a>
    <a href="#products">Produtos</a>
    <a href="#about">Sobre</a>
    <a href="#contact">Contato</a>
  </nav>
</header>

<section class="hero" id="home">
  <h2>Roupas Fitness Luxuosas e Confortáveis</h2>
  <p>Moda fitness unissex, minimalista e elegante para todos os treinos.</p>
  <button onclick="document.getElementById('products').scrollIntoView({behavior:'smooth'})">Comprar Agora</button>
</section>

<section class="products" id="products">
  <div class="product-card" data-name="Conjunto Fitness Preto" data-price="120">
    <img src="https://via.placeholder.com/300x300" alt="Produto 1">
    <h3>Conjunto Fitness Preto</h3>
    <p>R$120,00</p>
    <button onclick="addToCart(this)">Adicionar ao Carrinho</button>
  </div>
  <div class="product-card" data-name="Legging Fitness Cinza" data-price="90">
    <img src="https://via.placeholder.com/300x300" alt="Produto 2">
    <h3>Legging Fitness Cinza</h3>
    <p>R$90,00</p>
    <button onclick="addToCart(this)">Adicionar ao Carrinho</button>
  </div>
  <div class="product-card" data-name="Top Fitness Branco" data-price="70">
    <img src="https://via.placeholder.com/300x300" alt="Produto 3">
    <h3>Top Fitness Branco</h3>
    <p>R$70,00</p>
    <button onclick="addToCart(this)">Adicionar ao Carrinho</button>
  </div>
</section>

<section class="about" id="about">
  <h2>Sobre a R&E FITNESS</h2>
  <p>R&E FITNESS nasceu para oferecer roupas fitness de alta qualidade, minimalistas e luxuosas, que unem conforto, estilo e performance. Cada peça é pensada para todos os tipos de treino e para quem busca elegância mesmo na academia.</p>
</section>

<section class="contact" id="contact">
  <h2>Contato</h2>
  <p>Entre em contato pelo WhatsApp: <a href="https://wa.me/5598992485194" target="_blank">(98) 99248-5194</a></p>
</section>

<div class="cart" onclick="toggleCart()">Carrinho 🛒 (<span id="cart-count">0</span>)</div>
<div class="cart-items" id="cartItems">
  <h3>Carrinho</h3>
  <div id="itemsList"></div>
  <div class="coupon">
    <input type="text" id="couponCode" placeholder="Digite o cupom">
    <button onclick="applyCoupon()">Aplicar</button>
  </div>
  <p>Total: R$<span id="totalPrice">0</span></p>
  <button class="checkout" onclick="checkout()">Finalizar Compra</button>
</div>

<footer>
  <p>&copy; 2026 R&E FITNESS. Todos os direitos reservados.</p>
</footer>

<script>
let cart = [];
let discount = 0;

function addToCart(button) {
  const card = button.parentElement;
  const name = card.dataset.name;
  const price = parseFloat(card.dataset.price);
  cart.push({name, price});
  updateCart();
}

function updateCart() {
  const itemsList = document.getElementById('itemsList');
  itemsList.innerHTML = '';
  let total = 0;
  cart.forEach((item, index) => {
    total += item.price;
    const div = document.createElement('div');
    div.className = 'cart-item';
    div.innerHTML = `${item.name} - R$${item.price.toFixed(2)} <button onclick="removeItem(${index})">x</button>`;
    itemsList.appendChild(div);
  });
  total = total * (1 - discount);
  document.getElementById('totalPrice').innerText = total.toFixed(2);
  document.getElementById('cart-count').innerText = cart.length;
}

function removeItem(index) {
  cart.splice(index,1);
  updateCart();
}

function toggleCart() {
  const cartDiv = document.getElementById('cartItems');
  cartDiv.style.display = cartDiv.style.display === 'block' ? 'none' : 'block';
}

function applyCoupon() {
  const coupon = document.getElementById('couponCode').value.trim().toUpperCase();
  if(coupon === 'RE10') {
    discount = 0.10;
    alert('Cupom aplicado: 10% de desconto!');
  } else {
    discount = 0;
    alert('Cupom inválido.');
  }
  updateCart();
}

function checkout() {
  if(cart.length === 0){
    alert('Seu carrinho está vazio!');
    return;
  }
  let total = cart.reduce((sum,i)=>sum+i.price,0) * (1-discount);
  alert(`Você será redirecionado ao Mercado Pago.\nTotal: R$${total.toFixed(2)}`);
  window.open('https://www.mercadopago.com.br','_blank');
}
</script>
</body>
</html>
