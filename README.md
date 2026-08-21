# -E-commerce-Product-Page<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ShopEase - E-Commerce Product Page</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f5f7fb;
      color: #222;
    }

    /* Header */
    header {
      background: #111827;
      color: white;
      padding: 18px 7%;
      display: flex;
      align-items: center;
      gap: 25px;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 28px;
      font-weight: bold;
    }

    .logo span {
      color: #3b82f6;
    }

    .search-box {
      flex: 1;
      max-width: 500px;
    }

    .search-box input {
      width: 100%;
      padding: 12px 15px;
      border-radius: 8px;
      border: none;
      outline: none;
      font-size: 15px;
    }

    .cart-button {
      background: #2563eb;
      color: white;
      border: none;
      padding: 12px 18px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
    }

    .cart-button:hover {
      background: #1d4ed8;
    }

    /* Hero */
    .hero {
      padding: 60px 7%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: linear-gradient(135deg, #e0ecff, #ffffff);
    }

    .hero-content h1 {
      font-size: 45px;
      margin-bottom: 15px;
    }

    .hero-content p {
      font-size: 18px;
      color: #555;
      max-width: 600px;
      line-height: 1.6;
      margin-bottom: 20px;
    }

    .shop-btn {
      background: #111827;
      color: white;
      padding: 13px 25px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }

    .hero-icon {
      font-size: 120px;
    }

    /* Main */
    .main-container {
      display: grid;
      grid-template-columns: 220px 1fr;
      gap: 30px;
      padding: 35px 7%;
    }

    /* Sidebar */
    .sidebar {
      background: white;
      padding: 20px;
      border-radius: 12px;
      height: fit-content;
      box-shadow: 0 2px 10px rgba(0,0,0,0.05);
    }

    .sidebar h3 {
      margin-bottom: 15px;
    }

    .category {
      display: block;
      width: 100%;
      padding: 11px;
      margin-bottom: 5px;
      border: none;
      background: transparent;
      text-align: left;
      border-radius: 6px;
      cursor: pointer;
    }

    .category:hover,
    .category.active {
      background: #e8f0ff;
      color: #2563eb;
      font-weight: bold;
    }

    /* Toolbar */
    .toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
    }

    .toolbar select {
      padding: 9px 12px;
      border: 1px solid #ddd;
      border-radius: 7px;
    }

    /* Product Grid */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    .product-card {
      background: white;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 2px 10px rgba(0,0,0,0.06);
      transition: 0.3s;
    }

    .product-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 8px 20px rgba(0,0,0,0.12);
    }

    .product-image {
      height: 200px;
      background: #eef1f6;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 85px;
    }

    .product-info {
      padding: 18px;
    }

    .category-name {
      color: #777;
      font-size: 13px;
    }

    .product-name {
      font-size: 18px;
      font-weight: bold;
      margin: 8px 0;
    }

    .price {
      font-size: 20px;
      font-weight: bold;
      color: #111827;
    }

    .old-price {
      color: #999;
      font-size: 13px;
      text-decoration: line-through;
      margin-left: 5px;
    }

    .add-cart {
      width: 100%;
      margin-top: 12px;
      padding: 10px;
      background: #2563eb;
      color: white;
      border: none;
      border-radius: 7px;
      cursor: pointer;
    }

    .add-cart:hover {
      background: #1d4ed8;
    }

    .details-btn {
      width: 100%;
      margin-top: 8px;
      padding: 10px;
      background: #eef2ff;
      color: #2563eb;
      border: none;
      border-radius: 7px;
      cursor: pointer;
    }

    /* Cart */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.5);
      z-index: 200;
    }

    .cart-panel {
      position: fixed;
      right: 0;
      top: 0;
      height: 100%;
      width: 380px;
      max-width: 90%;
      background: white;
      z-index: 300;
      padding: 25px;
      overflow-y: auto;
    }

    .cart-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
    }

    .close-btn {
      border: none;
      background: #eee;
      width: 35px;
      height: 35px;
      border-radius: 50%;
      cursor: pointer;
      font-size: 20px;
    }

    .cart-item {
      display: flex;
      gap: 12px;
      padding: 15px 0;
      border-bottom: 1px solid #eee;
    }

    .cart-item-icon {
      font-size: 40px;
    }

    .cart-item-info {
      flex: 1;
    }

    .quantity {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-top: 8px;
    }

    .quantity button {
      border: 1px solid #ddd;
      background: white;
      width: 27px;
      height: 27px;
      cursor: pointer;
      border-radius: 5px;
    }

    .checkout {
      width: 100%;
      padding: 13px;
      background: #111827;
      color: white;
      border: none;
      border-radius: 8px;
      margin-top: 15px;
      cursor: pointer;
    }

    /* Product Details */
    .details-modal {
      position: fixed;
      inset: 0;
      z-index: 400;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .details-box {
      width: 650px;
      max-width: 95%;
      background: white;
      border-radius: 15px;
      padding: 25px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 25px;
    }

    .details-image {
      background: #eef1f6;
      height: 280px;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 110px;
      border-radius: 10px;
    }

    .details-description {
      color: #666;
      line-height: 1.7;
      margin: 15px 0;
    }

    .empty {
      text-align: center;
      color: #777;
      padding: 40px 0;
    }

    /* Responsive */
    @media (max-width: 900px) {
      .product-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .main-container {
        grid-template-columns: 180px 1fr;
      }
    }

    @media (max-width: 650px) {
      header {
        flex-wrap: wrap;
      }

      .search-box {
        order: 3;
        flex-basis: 100%;
      }

      .hero {
        text-align: center;
      }

      .hero-icon {
        display: none;
      }

      .main-container {
        display: block;
      }

      .sidebar {
        margin-bottom: 25px;
      }

      .product-grid {
        grid-template-columns: 1fr;
      }

      .details-box {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>

  <!-- Header -->
  <header>
    <div class="logo">Shop<span>Ease</span></div>

    <div class="search-box">
      <input
        type="text"
        id="searchInput"
        placeholder="Search products..."
        onkeyup="displayProducts()"
      >
    </div>

    <button class="cart-button" onclick="openCart()">
      🛒 Cart (<span id="cartCount">0</span>)
    </button>
  </header>


  <!-- Hero Section -->
  <section class="hero">
    <div class="hero-content">
      <h1>Find Products You'll Love</h1>

      <p>
        Explore quality products at great prices.
        Search, filter and add your favorite products
        to your shopping cart.
      </p>

      <button class="shop-btn" onclick="scrollToProducts()">
        Shop Now →
      </button>
    </div>

    <div class="hero-icon">
      🛍️
    </div>
  </section>


  <!-- Main Section -->
  <main class="main-container">

    <!-- Sidebar -->
    <aside class="sidebar">
      <h3>Categories</h3>

      <button class="category active"
              onclick="filterCategory('All', this)">
        All
      </button>

      <button class="category"
              onclick="filterCategory('Electronics', this)">
        Electronics
      </button>

      <button class="category"
              onclick="filterCategory('Fashion', this)">
        Fashion
      </button>

      <button class="category"
              onclick="filterCategory('Home', this)">
        Home
      </button>
    </aside>


    <!-- Products -->
    <section id="productsSection">

      <div class="toolbar">
        <strong>
          <span id="productCount">9</span> Products
        </strong>

        <select id="sortSelect" onchange="displayProducts()">
          <option value="featured">Featured</option>
          <option value="low">Price: Low to High</option>
          <option value="high">Price: High to Low</option>
        </select>
      </div>

      <div class="product-grid" id="productGrid"></div>

    </section>

  </main>


  <!-- Cart -->
  <div id="cartOverlay" class="overlay" style="display:none;"
       onclick="closeCart()">
  </div>

  <div id="cartPanel" class="cart-panel" style="display:none;">

    <div class="cart-header">
      <h2>Your Cart</h2>

      <button class="close-btn" onclick="closeCart()">
        ×
      </button>
    </div>

    <div id="cartItems"></div>

    <h3 id="cartTotal"></h3>

    <button class="checkout" onclick="checkout()">
      Proceed to Checkout
    </button>

  </div>


  <!-- Product Details -->
  <div id="detailsModal"
       class="details-modal"
       style="display:none;"
       onclick="closeDetails()">

    <div class="details-box"
         onclick="event.stopPropagation()">

      <div class="details-image" id="detailsImage"></div>

      <div>

        <button class="close-btn"
                style="float:right;"
                onclick="closeDetails()">
          ×
        </button>

        <small id="detailsCategory"></small>

        <h2 id="detailsName"></h2>

        <h2 id="detailsPrice"></h2>

        <p class="details-description"
           id="detailsDescription">
        </p>

        <button class="add-cart"
                onclick="addSelectedProduct()">
          Add to Cart
        </button>

      </div>

    </div>

  </div>


  <script>

    /* Product Data */

    const products = [

      {
        id: 1,
        name: "Wireless Headphones",
        category: "Electronics",
        price: 2499,
        oldPrice: 3499,
        icon: "🎧",
        description:
          "Comfortable wireless headphones with rich sound quality and long battery life."
      },

      {
        id: 2,
        name: "Smart Watch",
        category: "Electronics",
        price: 3299,
        oldPrice: 4299,
        icon: "⌚",
        description:
          "Smart fitness watch with notifications, health tracking and a bright display."
      },

      {
        id: 3,
        name: "Running Shoes",
        category: "Fashion",
        price: 1899,
        oldPrice: 2499,
        icon: "👟",
        description:
          "Lightweight running shoes designed for comfort and everyday activities."
      },

      {
        id: 4,
        name: "Classic Backpack",
        category: "Fashion",
        price: 1299,
        oldPrice: 1799,
        icon: "🎒",
        description:
          "Durable backpack with multiple compartments for college, office and travel."
      },

      {
        id: 5,
        name: "Coffee Maker",
        category: "Home",
        price: 2199,
        oldPrice: 2999,
        icon: "☕",
        description:
          "Compact coffee maker for preparing delicious coffee quickly at home."
      },

      {
        id: 6,
        name: "Desk Lamp",
        category: "Home",
        price: 899,
        oldPrice: 1299,
        icon: "💡",
        description:
          "Modern LED desk lamp with adjustable brightness for studying and working."
      },

      {
        id: 7,
        name: "Sunglasses",
        category: "Fashion",
        price: 799,
        oldPrice: 1199,
        icon: "🕶️",
        description:
          "Stylish sunglasses with UV protection and a modern design."
      },

      {
        id: 8,
        name: "Bluetooth Speaker",
        category: "Electronics",
        price: 1599,
        oldPrice: 2199,
        icon: "🔊",
        description:
          "Portable Bluetooth speaker with clear sound and powerful bass."
      },

      {
        id: 9,
        name: "Plant Pot",
        category: "Home",
        price: 499,
        oldPrice: 699,
        icon: "🪴",
        description:
          "Minimal ceramic plant pot suitable for home and office decoration."
      }

    ];


    let selectedCategory = "All";

    let cart = [];

    let selectedProduct = null;


    /* Display Products */

    function displayProducts() {

      let search =
        document.getElementById("searchInput")
        .value
        .toLowerCase();

      let sort =
        document.getElementById("sortSelect").value;


      let filteredProducts =
        products.filter(product => {

          let categoryMatch =
            selectedCategory === "All" ||
            product.category === selectedCategory;

          let searchMatch =
            product.name.toLowerCase()
            .includes(search);

          return categoryMatch && searchMatch;

        });


      if (sort === "low") {

        filteredProducts.sort(
          (a, b) => a.price - b.price
        );

      }

      if (sort === "high") {

        filteredProducts.sort(
          (a, b) => b.price - a.price
        );

      }


      document.getElementById("productCount")
        .textContent = filteredProducts.length;


      const grid =
        document.getElementById("productGrid");


      grid.innerHTML = "";


      if (filteredProducts.length === 0) {

        grid.innerHTML =
          '<div class="empty">No products found.</div>';

        return;
      }


      filteredProducts.forEach(product => {

        grid.innerHTML += `

          <div class="product-card">

            <div class="product-image">
              ${product.icon}
            </div>

            <div class="product-info">

              <div class="category-name">
                ${product.category}
              </div>

              <div class="product-name">
                ${product.name}
              </div>

              <div class="price">
                ₹${product.price.toLocaleString()}
                <span class="old-price">
                  ₹${product.oldPrice.toLocaleString()}
                </span>
              </div>

              <button class="add-cart"
                onclick="addToCart(${product.id})">
                Add to Cart
              </button>

              <button class="details-btn"
                onclick="showDetails(${product.id})">
                View Details
              </button>

            </div>

          </div>

        `;

      });

    }


    /* Category Filter */

    function filterCategory(category, button) {

      selectedCategory = category;


      document
        .querySelectorAll(".category")
        .forEach(btn => {
          btn.classList.remove("active");
        });


      button.classList.add("active");


      displayProducts();

    }


    /* Add To Cart */

    function addToCart(productId) {

      let product =
        products.find(p => p.id === productId);


      let existing =
        cart.find(item => item.id === productId);


      if (existing) {

        existing.quantity++;

      } else {

        cart.push({
          ...product,
          quantity: 1
        });

      }


      updateCart();

      alert(product.name + " added to cart!");

    }


    /* Update Cart */

    function updateCart() {

      let count =
        cart.reduce(
          (total, item) =>
            total + item.quantity,
          0
        );


      document.getElementById("cartCount")
        .textContent = count;


      displayCart();

    }


    /* Display Cart */

    function displayCart() {

      const cartItems =
        document.getElementById("cartItems");


      cartItems.innerHTML = "";


      if (cart.length === 0) {

        cartItems.innerHTML =
          '<div class="empty">Your cart is empty 🛒</div>';

        document.getElementById("cartTotal")
          .textContent = "";

        return;
      }


      let total = 0;


      cart.forEach(item => {

        total +=
          item.price * item.quantity;


        cartItems.innerHTML += `

          <div class="cart-item">

            <div class="cart-item-icon">
              ${item.icon}
            </div>

            <div class="cart-item-info">

              <strong>
                ${item.name}
              </strong>

              <div>
                ₹${item.price.toLocaleString()}
              </div>

              <div class="quantity">

                <button
                  onclick="changeQuantity(${item.id}, -1)">
                  −
                </button>

                <span>
                  ${item.quantity}
                </span>

                <button
                  onclick="changeQuantity(${item.id}, 1)">
                  +
                </button>

              </div>

            </div>

          </div>

        `;

      });


      document.getElementById("cartTotal")
        .textContent =
        "Total: ₹" + total.toLocaleString();

    }


    /* Quantity */

    function changeQuantity(productId, change) {

      let item =
        cart.find(i => i.id === productId);


      if (!item) return;


      item.quantity += change;


      if (item.quantity <= 0) {

        cart =
          cart.filter(
            i => i.id !== productId
          );

      }


      updateCart();

    }


    /* Open Cart */

    function openCart() {

      document.getElementById("cartPanel")
        .style.display = "block";

      document.getElementById("cartOverlay")
        .style.display = "block";

      displayCart();

    }


    /* Close Cart */

    function closeCart() {

      document.getElementById("cartPanel")
        .style.display = "none";

      document.getElementById("cartOverlay")
        .style.display = "none";

    }


    /* Product Details */

    function showDetails(productId) {

      selectedProduct =
        products.find(
          product => product.id === productId
        );


      document.getElementById("detailsImage")
        .textContent =
        selectedProduct.icon;


      document.getElementById("detailsCategory")
        .textContent =
        selectedProduct.category;


      document.getElementById("detailsName")
        .textContent =
        selectedProduct.name;


      document.getElementById("detailsPrice")
        .textContent =
        "₹" +
        selectedProduct.price.toLocaleString();


      document.getElementById("detailsDescription")
        .textContent =
        selectedProduct.description;


      document.getElementById("detailsModal")
        .style.display = "flex";

    }


    function closeDetails() {

      document.getElementById("detailsModal")
        .style.display = "none";

    }


    function addSelectedProduct() {

      if (selectedProduct) {

        addToCart(selectedProduct.id);

        closeDetails();

      }

    }


    /* Checkout */

    function checkout() {

      if (cart.length === 0) {

        alert("Your cart is empty!");

        return;

      }


      alert(
        "🎉 Order placed successfully!"
      );


      cart = [];

      updateCart();

      closeCart();

    }


    /* Scroll */

    function scrollToProducts() {

      document
        .getElementById("productsSection")
        .scrollIntoView({
          behavior: "smooth"
        });

    }


    /* Initial Display */

    displayProducts();

  </script>

</body>
</html>
