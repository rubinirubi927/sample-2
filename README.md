<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Winner-sports </title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f4f6f8;
}

header {
    background: #101c36;
    color: white;
    padding: 22px;
    text-align: center;
}

header h1 {
    color: #ffcc00;
    font-size: 32px;
}

nav {
    background: #ffcc00;
    padding: 14px;
    text-align: center;
}

nav a {
    color: #101c36;
    text-decoration: none;
    font-weight: bold;
    margin: 15px;
}

.hero {
    background: linear-gradient(120deg,#101c36,#176b87);
    color: white;
    padding: 55px 20px;
    text-align: center;
}

.hero h2 {
    font-size: 32px;
    margin-bottom: 12px;
}

.products {
    padding: 30px;
}

.products h2 {
    text-align: center;
    margin-bottom: 25px;
    color: #101c36;
}

.product-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
    gap: 22px;
}

.card {
    background: white;
    border-radius: 12px;
    padding: 18px;
    text-align: center;
    box-shadow: 0 3px 12px #0002;
}

.card img {
    width: 100%;
    height: 160px;
    object-fit: contain;
}

.card h3 {
    margin: 12px 0;
}

.price {
    color: #087b40;
    font-size: 20px;
    font-weight: bold;
    margin: 10px;
}

button {
    background: #ffcc00;
    border: none;
    padding: 11px 18px;
    border-radius: 6px;
    cursor: pointer;
    font-weight: bold;
    margin: 5px;
}

button:hover {
    background: #f0ae00;
}

.cart {
    background: white;
    margin: 25px;
    padding: 25px;
    border-radius: 12px;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    padding: 10px;
    border-bottom: 1px solid #ddd;
    gap: 10px;
}

.checkout {
    background: white;
    margin: 25px;
    padding: 25px;
    border-radius: 12px;
}

input, select {
    width: 100%;
    padding: 12px;
    margin: 9px 0;
    border: 1px solid #ccc;
    border-radius: 6px;
}

#confirmation {
    display: none;
    background: white;
    margin: 30px auto;
    padding: 35px;
    max-width: 500px;
    text-align: center;
    border-radius: 15px;
    box-shadow: 0 3px 15px #0002;
}

#confirmation h1 {
    color: green;
    font-size: 55px;
}

footer {
    background: #101c36;
    color: white;
    text-align: center;
    padding: 22px;
    margin-top: 30px;
}

@media(max-width:600px) {
    nav a {
        display: inline-block;
        margin: 7px;
    }
    .products {
        padding: 15px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🏆 Winner</h1>
    <p>Your One Stop Sports Shopping Store</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#products">Products</a>
    <a href="#cart">My Cart 🛒</a>
    <a href="#checkout">Checkout</a>
</nav>

<section class="hero" id="home">
    <h2>WELCOME TO Winner</h2>
    <p>Best Sports Products for Boys & Girls</p>
    <p>Shoes | T-Shirts | Track Pants | Sports Equipment</p>
    <br>
    <button onclick="document.getElementById('products').scrollIntoView()">
        Shop Now
    </button>
</section>

<section class="products" id="products">
    <h2>🔥 OUR SPORTS COLLECTION</h2>
    <div class="product-grid" id="productList"></div>
</section>

<section class="cart" id="cart">
    <h2>🛒 MY SHOPPING CART</h2>
    <div id="cartItems">Your cart is empty.</div>
    <h3 id="total">Total: ₹0</h3>
    <button onclick="clearCart()">Clear Cart</button>
</section>

<section class="checkout" id="checkout">
    <h2>📦 DELIVERY DETAILS</h2>

    <form id="orderForm">
        <input type="text" id="name"
        placeholder="Enter Your Name" required>

        <input type="tel" id="phone"
        placeholder="Mobile Number" pattern="[0-9]{10}" required>

        <input type="text" id="address"
        placeholder="Delivery Address" required>

        <input type="text" id="city"
        placeholder="City" required>

        <input type="text" id="pincode"
        placeholder="Pincode" pattern="[0-9]{6}" required>

        <h3>💳 Payment Method</h3>

        <select id="payment" required>
            <option value="">Select Payment Method</option>
            <option value="Cash on Delivery">Cash on Delivery</option>
            <option value="Google Pay">Google Pay (GPay)</option>
        </select>

        <button type="submit">PLACE ORDER</button>
    </form>
</section>

<section id="confirmation">
    <h1>👍</h1>
    <h2>ORDER CONFIRMED!</h2>
    <p>Thank you for shopping with SPORTIFY.</p>
    <br>
    <p id="orderDetails"></p>
    <br>
    <h3>🎉 Your order has been placed successfully!</h3>
    <button onclick="location.reload()">Continue Shopping</button>
</section>

<footer>
    <h3>SPORTIFY 🏆</h3>
    <p>Sports Fashion for Everyone</p>
    <p>© 2026 SPORTIFY. All Rights Reserved.</p>
</footer>

<script>

// JSON PRODUCT DATA

const products = [
{
id:1,
name:"Running Shoes",
category:"Shoes",
gender:"Boys & Girls",
game:"Running",
price:1499,
image:"https://placehold.co/300x200?text=Running+Shoes"
},
{
id:2,
name:"Sports T-Shirt",
category:"T-Shirt",
gender:"Boys",
game:"Cricket",
price:599,
image:"https://placehold.co/300x200?text=Sports+T-Shirt"
},
{
id:3,
name:"Track Pants",
category:"Track Pants",
gender:"Girls",
game:"Athletics",
price:899,
image:"https://placehold.co/300x200?text=Track+Pants"
},
{
id:4,
name:"Knee Band",
category:"Accessories",
gender:"Boys & Girls",
game:"Basketball",
price:299,
image:"https://placehold.co/300x200?text=Knee+Band"
},
{
id:5,
name:"Skinny Sports Wear",
category:"Sports Wear",
gender:"Girls",
game:"Fitness",
price:799,
image:"https://placehold.co/300x200?text=Sports+Wear"
},
{
id:6,
name:"Sports Upper",
category:"Jacket",
gender:"Boys",
game:"Football",
price:1199,
image:"https://placehold.co/300x200?text=Sports+Jacket"
},
{
id:7,
name:"Football",
category:"Equipment",
gender:"Boys & Girls",
game:"Football",
price:699,
image:"https://placehold.co/300x200?text=Football"
},
{
id:8,
name:"Badminton Racket",
category:"Equipment",
gender:"Boys & Girls",
game:"Badminton",
price:999,
image:"https://placehold.co/300x200?text=Badminton"
},
{
id:9,
name:"Cricket Bat",
category:"Equipment",
gender:"Boys & Girls",
game:"Cricket",
price:1299,
image:"https://placehold.co/300x200?text=Cricket+Bat"
},
{
id:10,
name:"Basketball",
category:"Equipment",
gender:"Boys & Girls",
game:"Basketball",
price:799,
image:"https://placehold.co/300x200?text=Basketball"
}
];

// DISPLAY PRODUCTS

let cart = [];

const productList = document.getElementById("productList");

products.forEach(product => {
    productList.innerHTML += `
    <div class="card">
        <img src="${product.image}" alt="${product.name}">
        <h3>${product.name}</h3>
        <p>${product.category}</p>
        <p>${product.gender}</p>
        <p>Game: ${product.game}</p>
        <div class="price">₹${product.price}</div>
        <button onclick="addToCart(${product.id})">
            Add to Cart 🛒
        </button>
    </div>
    `;
});

// ADD TO CART

function addToCart(id) {
    let product = products.find(p => p.id === id);
    let existing = cart.find(p => p.id === id);

    if(existing) {
        existing.quantity++;
    } else {
        cart.push({...product, quantity:1});
    }

    displayCart();
}

// DISPLAY CART

function displayCart() {
    let cartItems = document.getElementById("cartItems");
    let total = 0;

    cartItems.innerHTML = "";

    if(cart.length === 0) {
        cartItems.innerHTML = "Your cart is empty.";
    }

    cart.forEach(item => {
        total += item.price * item.quantity;

        cartItems.innerHTML += `
        <div class="cart-item">
            <span>${item.name} x ${item.quantity}</span>
            <span>₹${item.price * item.quantity}</span>
            <button onclick="removeItem(${item.id})">
                Remove
            </button>
        </div>
        `;
    });

    document.getElementById("total").innerText =
    "Total: ₹" + total;
}

// REMOVE PRODUCT

function removeItem(id) {
    cart = cart.filter(item => item.id !== id);
    displayCart();
}

// CLEAR CART

function clearCart() {
    cart = [];
    displayCart();
}

// PLACE ORDER

document.getElementById("orderForm")
.addEventListener("submit", function(e) {

    e.preventDefault();

    if(cart.length === 0) {
        alert("Please add products to your cart!");
        return;
    }

    let customer = document.getElementById("name").value;
    let phone = document.getElementById("phone").value;
    let address = document.getElementById("address").value;
    let city = document.getElementById("city").value;
    let pincode = document.getElementById("pincode").value;
    let payment = document.getElementById("payment").value;

    let total = cart.reduce((sum,item) =>
        sum + item.price * item.quantity, 0);

    document.getElementById("orderDetails").innerHTML = `
        <b>Customer:</b> ${customer}<br><br>
        <b>Phone:</b> ${phone}<br><br>
        <b>Delivery:</b> ${address}, ${city} - ${pincode}<br><br>
        <b>Payment:</b> ${payment}<br><br>
        <b>Order Total:</b> ₹${total}
    `;

    document.getElementById("confirmation").style.display = "block";

    document.getElementById("confirmation")
    .scrollIntoView({behavior:"smooth"});

    cart = [];
    displayCart();
});
</script>

</body>
</html>
