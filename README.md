# Foodie-Express
# Fast Chicken Food Ordering Website

A responsive food ordering web application built using HTML, CSS, and JavaScript.  
It simulates a real-world fast food ordering system for small businesses.

---
#Code script: !DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Foodie Express</title>
    <style>
        :root {
            --brand: #e7423b;
            --dark: #1f1f1f;
            --light: #ffffff;
            --muted: #7a7a7a;
            --surface: #fff4f1;
            --shadow: 0 20px 40px rgba(0, 0, 0, 0.08);
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Inter, Arial, sans-serif;
            background: #f9f4f2;
            color: var(--dark);
            line-height: 1.6;
        }

        header {
            background: var(--light);
            padding: 20px 24px;
            box-shadow: 0 3px 12px rgba(0, 0, 0, 0.06);
            position: sticky;
            top: 0;
            z-index: 10;
        }

        .topbar {
            max-width: 1080px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 20px;
        }

        .brand {
            font-size: 1.4rem;
            font-weight: 800;
            color: var(--brand);
        }

        nav a {
            color: var(--dark);
            text-decoration: none;
            margin-left: 18px;
            font-weight: 600;
        }

        .hero {
            padding: 60px 24px 40px;
            background: radial-gradient(circle at top left, rgba(231, 66, 59, 0.15), transparent 40%), #fff;
        }

        .hero-content {
            max-width: 1080px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1.2fr 0.8fr;
            gap: 32px;
            align-items: center;
        }

        .hero-copy h1 {
            font-size: clamp(2.5rem, 4vw, 4rem);
            margin: 0 0 16px;
        }

        .hero-copy p {
            margin: 0 0 24px;
            color: var(--muted);
            max-width: 560px;
            font-size: 1.05rem;
        }

        .button,
        button {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background: var(--brand);
            color: var(--light);
            border: none;
            border-radius: 999px;
            padding: 14px 24px;
            font-weight: 700;
            cursor: pointer;
            text-decoration: none;
            transition: transform 0.2s ease, background 0.2s ease;
        }

        .button:hover,
        button:hover {
            transform: translateY(-1px);
            background: #c53234;
        }

        .hero-image {
            border-radius: 30px;
            background: linear-gradient(135deg, #ffe1dd 0%, #fff 100%);
            min-height: 320px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: var(--shadow);
            position: relative;
            overflow: hidden;
        }

        .hero-image::before {
            content: "";
            position: absolute;
            inset: 0;
            background: url('https://images.unsplash.com/photo-1600891964599-f61ba0e24092?auto=format&fit=crop&w=1200&q=80') center/cover no-repeat;
            opacity: 0.9;
        }

        .hero-image span {
            position: relative;
            font-size: 1.05rem;
            background: rgba(255, 255, 255, 0.88);
            padding: 16px 20px;
            border-radius: 18px;
            box-shadow: 0 16px 30px rgba(0, 0, 0, 0.08);
            max-width: 320px;
            text-align: center;
        }

        main {
            max-width: 1080px;
            margin: 0 auto;
            padding: 0 24px 40px;
        }

        .section-heading {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 16px;
            margin: 40px 0 20px;
        }

        .section-heading h2 {
            margin: 0;
            font-size: 1.8rem;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
        }

        .menu-card,
        .cart-card {
            background: var(--light);
            border-radius: 24px;
            padding: 24px;
            box-shadow: var(--shadow);
        }

        .menu-card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 20px;
            margin-bottom: 18px;
            box-shadow: 0 12px 28px rgba(0, 0, 0, 0.08);
        }

        .menu-card h3 {
            margin: 0 0 12px;
            font-size: 1.3rem;
        }

        .menu-card p {
            margin: 0 0 16px;
            color: var(--muted);
        }

        .menu-card .price {
            display: block;
            margin-bottom: 18px;
            font-size: 1rem;
            font-weight: 700;
            color: var(--brand);
        }

        .menu-card button {
            width: 100%;
        }

        .cart-card ul {
            list-style: none;
            padding: 0;
            margin: 0 0 20px;
        }

        .cart-item {
            display: grid;
            grid-template-columns: 1fr auto;
            gap: 12px;
            align-items: center;
            padding: 16px;
            border-bottom: 1px solid #f0e6e3;
        }

        .cart-item:last-child {
            border-bottom: none;
        }

        .cart-item div {
            min-width: 0;
        }

        .cart-item strong {
            display: block;
            margin-bottom: 6px;
        }

        .qty-controls {
            display: inline-flex;
            gap: 8px;
            align-items: center;
        }

        .qty-controls button {
            width: 32px;
            height: 32px;
            border-radius: 12px;
            background: #f4f4f4;
            color: var(--dark);
            font-weight: 700;
            border: none;
            cursor: pointer;
        }

        .field {
            margin-bottom: 14px;
        }

        .field input {
            width: 100%;
            padding: 14px 16px;
            border: 1px solid #e2d7d3;
            border-radius: 14px;
            background: #fff;
        }

        .order-summary {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            margin-bottom: 18px;
            font-size: 1.1rem;
            font-weight: 700;
        }

        footer {
            text-align: center;
            color: var(--muted);
            font-size: 0.95rem;
            padding: 24px 0 36px;
        }

        @media (max-width: 840px) {
            .hero-content {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="topbar">
            <div class="brand">Foodie Express</div>
            <nav>
                <a href="#menu">Menu</a>
                <a href="#order">Order</a>
                <a href="#contact">Contact</a>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="hero-content">
            <div class="hero-copy">
                <h1>Delicious food delivered fast.</h1>
                <p>Choose from tasty combos, sides, and drinks. Build your order, send it over WhatsApp, and enjoy a hot meal in no time.</p>
                <a class="button" href="#menu">Browse Menu</a>
            </div>
            <div class="hero-image">
                <span>Fresh flavors, juicy meals, and easy ordering.</span>
            </div>
        </div>
    </section>

    <main>
        <section id="menu" class="menu-section">
            <div class="section-heading">
                <h2>Popular Menu</h2>
            </div>
            <div class="menu-grid">
                <article class="menu-card">
                    <img src="https://images.unsplash.com/photo-1600891964599-f61ba0e24092?auto=format&fit=crop&w=800&q=80" alt="Chicken Bucket">
                    <h3>Chicken Bucket</h3>
                    <p>8 crispy pieces with fries and a drink.</p>
                    <span class="price">R99.99</span>
                    <button type="button" onclick="addToCart('Chicken Bucket', 99.99)">Add to Cart</button>
                </article>
                <article class="menu-card">
                    <img src="https://images.unsplash.com/photo-1550547660-d9450f859349?auto=format&fit=crop&w=800&q=80" alt="Burger Meal">
                    <h3>Burger Meal</h3>
                    <p>Juicy chicken burger, fries, and soda.</p>
                    <span class="price">R49.99</span>
                    <button type="button" onclick="addToCart('Burger Meal', 49.99)">Add to Cart</button>
                </article>
                <article class="menu-card">
                    <img src="https://images.unsplash.com/photo-1551782450-a2132b4ba21d?auto=format&fit=crop&w=800&q=80" alt="Cheese Fries">
                    <h3>Cheese Fries</h3>
                    <p>Crispy fries topped with melted cheese sauce.</p>
                    <span class="price">R24.99</span>
                    <button type="button" onclick="addToCart('Cheese Fries', 24.99)">Add to Cart</button>
                </article>
                <article class="menu-card">
                    <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe?auto=format&fit=crop&w=800&q=80" alt="Crispy Wings">
                    <h3>Crispy Wings</h3>
                    <p>6 seasoned wings with a spicy dip.</p>
                    <span class="price">R59.99</span>
                    <button type="button" onclick="addToCart('Crispy Wings', 59.99)">Add to Cart</button>
                </article>
                <article class="menu-card">
                    <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=800&q=80" alt="Garden Salad">
                    <h3>Garden Salad</h3>
                    <p>Fresh greens, tomatoes, and creamy dressing.</p>
                    <span class="price">R34.99</span>
                    <button type="button" onclick="addToCart('Garden Salad', 34.99)">Add to Cart</button>
                </article>
                <article class="menu-card">
                    <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=800&q=80" alt="Cold Drink">
                    <h3>Cold Drink</h3>
                    <p>Chilled soda or juice to complete your meal.</p>
                    <span class="price">R14.99</span>
                    <button type="button" onclick="addToCart('Cold Drink', 14.99)">Add to Cart</button>
                </article>
            </div>
        </section>

        <section id="order" class="section-order">
            <div class="section-heading">
                <h2>Your Order</h2>
            </div>
            <div class="cart-card">
                <ul id="cartItems"></ul>
                <div class="order-summary">
                    <span>Total</span>
                    <strong>R<span id="total">0.00</span></strong>
                </div>
                <div class="field">
                    <label for="name">Name</label>
                    <input id="name" type="text" placeholder="Enter your name">
                </div>
                <div class="field">
                    <label for="address">Delivery Address</label>
                    <input id="address" type="text" placeholder="Street, suburb, city">
                </div>
                <button type="button" onclick="sendOrder()">Order via WhatsApp</button>
            </div>
        </section>
    </main>

    <footer id="contact">
        <p>Need help ordering? Chat with us on WhatsApp at <strong>+27 83 123 4567</strong> or email <a href="mailto:lihlemfethi.55@gmail.com">lihlemfethi.55@gmail.com</a>.</p>
    </footer>

    <script>
        const cart = JSON.parse(localStorage.getItem('cart')) || [];

        function formatPrice(value) {
            return value.toFixed(2);
        }

        function addToCart(item, price) {
            const existing = cart.find(entry => entry.item === item);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ item, price, qty: 1 });
            }
            saveCart();
            updateCart();
        }

        function changeQty(item, amount) {
            const existing = cart.find(entry => entry.item === item);
            if (!existing) return;
            existing.qty += amount;
            if (existing.qty <= 0) {
                removeFromCart(item);
                return;
            }
            saveCart();
            updateCart();
        }

        function removeFromCart(item) {
            const index = cart.findIndex(entry => entry.item === item);
            if (index !== -1) {
                cart.splice(index, 1);
            }
            saveCart();
            updateCart();
        }

        function saveCart() {
            localStorage.setItem('cart', JSON.stringify(cart));
        }

        function updateCart() {
            const list = document.getElementById('cartItems');
            const totalEl = document.getElementById('total');
            list.innerHTML = '';

            let total = 0;

            if (cart.length === 0) {
                const empty = document.createElement('p');
                empty.textContent = 'Your cart is empty. Add a menu item to start your order.';
                empty.style.color = '#8a8a8a';
                list.appendChild(empty);
            }

            cart.forEach(entry => {
                total += entry.price * entry.qty;

                const item = document.createElement('li');
                item.className = 'cart-item';
                item.innerHTML = `
                    <div>
                        <strong>${entry.item}</strong>
                        <span>R${formatPrice(entry.price)} x ${entry.qty}</span>
                    </div>
                    <div class="qty-controls">
                        <button type="button" onclick="changeQty('${entry.item}', -1)">-</button>
                        <button type="button" onclick="changeQty('${entry.item}', 1)">+</button>
                        <button type="button" onclick="removeFromCart('${entry.item}')">❌</button>
                    </div>
                `;
                list.appendChild(item);
            });

            totalEl.textContent = formatPrice(total);
        }

        function sendOrder() {
            const name = document.getElementById('name').value.trim();
            const address = document.getElementById('address').value.trim();

            if (!name || !address) {
                alert('Please enter your name and delivery address.');
                return;
            }

            if (cart.length === 0) {
                alert('Your cart is empty. Please add at least one item.');
                return;
            }

            let total = 0;
            let message = `Order from ${name}%0AAddress: ${address}%0AItems:%0A`;

            cart.forEach(entry => {
                total += entry.price * entry.qty;
                message += `- ${entry.item} x${entry.qty} (R${formatPrice(entry.price * entry.qty)})%0A`;
            });

            message += `Total: R${formatPrice(total)}`;

            const phone = '27831234567';
            const url = `https://wa.me/${phone}?text=${message}`;

            if (confirm('Confirm your order and send it via WhatsApp?')) {
                window.open(url, '_blank');
                cart.length = 0;
                saveCart();
                updateCart();
            }
        }

        updateCart();
    </script>
</body>
</html>

---

## 📌 Features
- Add items to cart
- Remove items from cart
- Quantity tracking
- Cart total calculation
- WhatsApp order integration
- Local storage (cart saves on refresh)
- Mobile responsive design

---

## 🛠️ Built With
- HTML5
- CSS3
- JavaScript (Vanilla)

---

## 💡 Purpose
This project was built to simulate a real-world small business ordering system and demonstrate front-end development skills.

---

## 📸 Preview
([KFC.html](https://github.com/user-attachments/files/27023866/KFC.html)
Screen:( <img width="1331" height="614" alt="Food website" src="https://github.com/user-attachments/assets/493145be-7f1c-4d5f-a75a-591b809007e0" />


)

---

## 📞 Contact
Created by: Lihle  
Email: lihlemfethi.55@gmail.com
