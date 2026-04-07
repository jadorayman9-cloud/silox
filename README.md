# silox
bonjour 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TrendyThreads - Premium Clothing Store</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Arial', sans-serif; line-height: 1.6; color: #333; }
        header { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 1rem 0; position: fixed; width: 100%; top: 0; z-index: 1000; }
        nav { max-width: 1200px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; padding: 0 2rem; }
        .logo { font-size: 1.8rem; font-weight: bold; }
        .nav-links { display: flex; list-style: none; gap: 2rem; }
        .nav-links a { color: white; text-decoration: none; transition: opacity 0.3s; }
        .nav-links a:hover { opacity: 0.8; }
        .cart-icon { position: relative; font-size: 1.5rem; cursor: pointer; }
        .cart-count { position: absolute; top: -8px; right: -8px; background: #ff4757; color: white; border-radius: 50%; width: 20px; height: 20px; display: flex; align-items: center; justify-content: center; font-size: 0.8rem; }
        
        .hero { background: url('https://images.unsplash.com/photo-1441986300917-64674bd600d8?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80') center/cover; height: 100vh; display: flex; align-items: center; justify-content: center; text-align: center; color: white; margin-top: 80px; }
        .hero-content h1 { font-size: 4rem; margin-bottom: 1rem; text-shadow: 2px 2px 4px rgba(0,0,0,0.5); }
        .hero-content p { font-size: 1.5rem; margin-bottom: 2rem; }
        .cta-btn { background: #ff6b6b; color: white; padding: 1rem 2rem; text-decoration: none; border-radius: 50px; font-size: 1.2rem; transition: transform 0.3s, box-shadow 0.3s; }
        .cta-btn:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(0,0,0,0.3); }
        
        .section { padding: 5rem 2rem; max-width: 1200px; margin: 0 auto; }
        .section h2 { text-align: center; font-size: 3rem; margin-bottom: 3rem; color: #333; }
        
        .products-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; }
        .product-card { background: white; border-radius: 15px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.1); transition: transform 0.3s, box-shadow 0.3s; }
        .product-card:hover { transform: translateY(-10px); box-shadow: 0 20px 40px rgba(0,0,0,0.2); }
        .product-img { width: 100%; height: 250px; object-fit: cover; }
        .product-info { padding: 1.5rem; }
        .product-info h3 { font-size: 1.5rem; margin-bottom: 0.5rem; }
        .product-price { font-size: 1.8rem; color: #ff6b6b; font-weight: bold; margin-bottom: 1rem; }
        .add-to-cart { background: #667eea; color: white; border: none; padding: 0.8rem 1.5rem; border-radius: 25px; cursor: pointer; width: 100%; font-size: 1rem; transition: background 0.3s; }
        .add-to-cart:hover { background: #5a67d8; }
        
        .cart-modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); z-index: 2000; }
        .cart-content { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background: white; padding: 2rem; border-radius: 15px; max-width: 500px; width: 90%; max-height: 80vh; overflow-y: auto; }
        .close-cart { float: right; font-size: 2rem; cursor: pointer; color: #999; }
        .cart-item { display: flex; justify-content: space-between; align-items: center; padding: 1rem 0; border-bottom: 1px solid #eee; }
        .checkout-btn { background: #28a745; color: white; border: none; padding: 1rem; width: 100%; border-radius: 10px; font-size: 1.2rem; cursor: pointer; margin-top: 1rem; }
        
        footer { background: #333; color: white; text-align: center; padding: 2rem; }
        @media (max-width: 768px) { .nav-links { display: none; } .hero-content h1 { font-size: 2.5rem; } }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">TrendyThreads</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#products">Shop</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="cart-icon" onclick="toggleCart()">🛒<span class="cart-count" id="cartCount">0</span></div>
        </nav>
    </header>

    <section id="home" class="hero">
        <div class="hero-content">
            <h1>TrendyThreads</h1>
            <p>Premium Streetwear for the Modern You</p>
            <a href="#products" class="cta-btn">Shop Now</a>
        </div>
    </section>

    <section id="products" class="section">
        <h2>Featured Collection</h2>
        <div class="products-grid">
            <div class="product-card">
                <img class="product-img" src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?ixlib=rb-4.0.3&auto=format&fit=crop&w=700&q=80" alt="Hoodie">
                <div class="product-info">
                    <h3>Classic Hoodie</h3>
                    <div class="product-price">$59.99</div>
                    <button class="add-to-cart" onclick="addToCart('Classic Hoodie', 59.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product-card">
                <img class="product-img" src="https://images.unsplash.com/photo-1581655353564-df123a1eb820?ixlib=rb-4.0.3&auto=format&fit=crop&w=687&q=80" alt="T-Shirt">
                <div class="product-info">
                    <h3>Graphic T-Shirt</h3>
                    <div class="product-price">$29.99</div>
                    <button class="add-to-cart" onclick="addToCart('Graphic T-Shirt', 29.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product-card">
                <img class="product-img" src="https://images.unsplash.com/photo-1593778459988-6a8784a818b4?ixlib=rb-4.0.3&auto=format&fit=crop&w=687&q=80" alt="Jacket">
                <div class="product-info">
                    <h3>Denim Jacket</h3>
                    <div class="product-price">$89.99</div>
                    <button class="add-to-cart" onclick="addToCart('Denim Jacket', 89.99)">Add to Cart</button>
                </div>
            </div>
            <div class="product-card">
                <img class="product-img" src="https://images.unsplash.com/photo-1599646223516-736b6b6549b3?ixlib=rb-4.0.3&auto=format&fit=crop&w=687&q=80" alt="Sneakers">
                <div class="product-info">
                    <h3>Street Sneakers</h3>
                    <div class="product-price">$119.99</div>
                    <button class="add-to-cart" onclick="addToCart('Street Sneakers', 119.99)">Add to Cart</button>
                </div>
            </div>
        </div>
    </section>

    <section id="about" class="section" style="background: #f8f9fa;">
        <h2>About Us</h2>
        <p style="text-align: center; font-size: 1.2rem; max-width: 800px; margin: 0 auto;">
            TrendyThreads is your go-to destination for premium streetwear and casual fashion. 
            We curate the latest trends with unbeatable quality and style. Shop with confidence!
        </p>
    </section>

    <footer id="contact">
        <p>&copy; 2024 TrendyThreads. All rights reserved. | Email: hello@trendythreads.com | Follow us on Instagram</p>
    </footer>

    <!-- Shopping Cart Modal -->
    <div id="cartModal" class="cart-modal">
        <div class="cart-content">
            <span class="close-cart" onclick="toggleCart()">&times;</span>
            <h2>Your Cart</h2>
            <div id="cartItems"></div>
            <p id="cartTotal">Total: $0.00</p>
            <button class="checkout-btn" onclick="checkout()">Proceed to Checkout</button>
        </div>
    </div>

    <script>
        let cart = [];
        
        function addToCart(name, price) {
            cart.push({ name, price });
            updateCartCount();
            alert(`${name} added to cart!`);
        }
        
        function updateCartCount() {
            document.getElementById('cartCount').textContent = cart.length;
        }
        
        function toggleCart() {
            const modal = document.getElementById('cartModal');
            modal.style.display = modal.style.display === 'block' ? 'none' : 'block';
            if (modal.style.display === 'block') displayCart();
        }
        
        function displayCart() {
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            cartItems.innerHTML = '';
            let total = 0;
            
            cart.forEach((item, index) => {
                const div = document.createElement('div');
                div.className = 'cart-item';
                div.innerHTML = `<span>${item.name} - $${item.price.toFixed(2)}</span><button onclick="removeFromCart(${index})">Remove</button>`;
                cartItems.appendChild(div);
                total += item.price;
            });
            
            cartTotal.textContent = `Total: $${total.toFixed(2)}`;
        }
        
        function removeFromCart(index) {
            cart.splice(index, 1);
            updateCartCount();
            displayCart();
        }
        
        function checkout() {
            if (cart.length === 0) return alert('Your cart is empty!');
            alert(`Thank you for your order! Total: $${cart.reduce((sum, item) => sum + item.price, 0).toFixed(2)} (Demo checkout)`);
            cart = [];
            updateCartCount();
            toggleCart();
        }
        
        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('cartModal');
            if (event.target === modal) toggleCart();
        }
    </script>
</body>
</html>
