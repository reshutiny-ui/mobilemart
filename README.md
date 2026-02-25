Perfect 🔥 Let’s upgrade your mobile store into a **more professional mini e-commerce website** with:

✅ Better modern UI
✅ Real mobile phone brands
✅ Quantity selector
✅ Cart saved in LocalStorage
✅ Checkout page
✅ Order summary
✅ Responsive mobile design
✅ Clean professional layout

You can copy this into:

```
index.html
```

and open in browser.

---

# 🚀 UPGRADED PROFESSIONAL VERSION

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MobileMart - Affordable Smartphones</title>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f4f6f9;
}

header {
  background: linear-gradient(90deg,#111,#333);
  color: white;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

header h1 { margin: 0; font-size: 20px; }

.cart-btn {
  background: orange;
  padding: 8px 12px;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
}

.container {
  padding: 20px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 20px;
}

.card {
  background: white;
  border-radius: 10px;
  padding: 15px;
  box-shadow: 0 3px 10px rgba(0,0,0,0.08);
  text-align: center;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-5px);
}

.card img {
  width: 100%;
  height: 180px;
  object-fit: contain;
}

.price {
  color: green;
  font-weight: bold;
  margin: 8px 0;
}

.qty {
  width: 50px;
  padding: 4px;
}

button {
  padding: 8px;
  margin-top: 5px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.add-btn { background: #28a745; color: white; }
.buy-btn { background: #007bff; color: white; }

.modal {
  display: none;
  position: fixed;
  right: 0;
  top: 0;
  width: 320px;
  height: 100%;
  background: white;
  box-shadow: -3px 0 12px rgba(0,0,0,0.3);
  padding: 15px;
  overflow-y: auto;
}

.modal h2 { text-align: center; }

.cart-item {
  border-bottom: 1px solid #ddd;
  padding: 8px 0;
}

.total {
  font-weight: bold;
  margin-top: 10px;
}

.checkout-btn {
  background: black;
  color: white;
  width: 100%;
  padding: 10px;
  margin-top: 10px;
}
</style>
</head>

<body>

<header>
<h1>📱 MobileMart</h1>
<div class="cart-btn" onclick="toggleCart()">
🛒 Cart (<span id="cart-count">0</span>)
</div>
</header>

<div class="container">

<div class="card">
<img src="https://via.placeholder.com/200x180?text=Samsung+A14">
<h3>Samsung Galaxy A14</h3>
<div class="price">₹8,999</div>
Qty: <input type="number" class="qty" value="1" min="1" id="qty1">
<br>
<button class="add-btn" onclick="addToCart('Samsung Galaxy A14',8999,'qty1')">Add to Cart</button>
<button class="buy-btn" onclick="buyNow('Samsung Galaxy A14')">Buy Now</button>
</div>

<div class="card">
<img src="https://via.placeholder.com/200x180?text=Redmi+Note+12">
<h3>Redmi Note 12</h3>
<div class="price">₹10,499</div>
Qty: <input type="number" class="qty" value="1" min="1" id="qty2">
<br>
<button class="add-btn" onclick="addToCart('Redmi Note 12',10499,'qty2')">Add to Cart</button>
<button class="buy-btn" onclick="buyNow('Redmi Note 12')">Buy Now</button>
</div>

<div class="card">
<img src="https://via.placeholder.com/200x180?text=Realme+Narzo">
<h3>Realme Narzo 60</h3>
<div class="price">₹11,999</div>
Qty: <input type="number" class="qty" value="1" min="1" id="qty3">
<br>
<button class="add-btn" onclick="addToCart('Realme Narzo 60',11999,'qty3')">Add to Cart</button>
<button class="buy-btn" onclick="buyNow('Realme Narzo 60')">Buy Now</button>
</div>

</div>

<!-- CART MODAL -->
<div class="modal" id="cart-modal">
<h2>Your Cart</h2>
<div id="cart-items"></div>
<div class="total">Total: ₹<span id="total-price">0</span></div>
<button class="checkout-btn" onclick="checkout()">Proceed to Checkout</button>
<button onclick="toggleCart()">Close</button>
</div>

<script>
let cart = JSON.parse(localStorage.getItem("cart")) || [];

function addToCart(name, price, qtyId) {
  let qty = parseInt(document.getElementById(qtyId).value);

  cart.push({name, price, qty});
  localStorage.setItem("cart", JSON.stringify(cart));
  updateCart();
}

function updateCart() {
  document.getElementById("cart-count").innerText = cart.length;

  let cartItems = document.getElementById("cart-items");
  cartItems.innerHTML = "";

  let total = 0;

  cart.forEach((item, index) => {
    total += item.price * item.qty;

    cartItems.innerHTML += `
      <div class="cart-item">
        ${item.name} (${item.qty}) - ₹${item.price * item.qty}
        <button onclick="removeItem(${index})">X</button>
      </div>
    `;
  });

  document.getElementById("total-price").innerText = total;
}

function removeItem(index) {
  cart.splice(index, 1);
  localStorage.setItem("cart", JSON.stringify(cart));
  updateCart();
}

function toggleCart() {
  let modal = document.getElementById("cart-modal");
  modal.style.display = modal.style.display === "block" ? "none" : "block";
}

function buyNow(name) {
  alert("Redirecting to secure checkout for: " + name);
}

function checkout() {
  alert("Order placed successfully! 🎉");
  cart = [];
  localStorage.removeItem("cart");
  updateCart();
  toggleCart();
}

updateCart();
</script>

</body>
</html>
```

---



Let’s build something serious 🚀
