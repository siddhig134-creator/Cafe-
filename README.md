# Cafe-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jansen's Cafe Menu</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;600;700&family=Playfair+Display:wght@400;500;600;700&family=Inter:wght@300;400;500;600&display=swap');

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #f5f1e8 0%, #e8dcc6 50%, #f5f1e8 100%);
            color: #2c2c2c;
            overflow-x: hidden;
            min-height: 100vh;
        }

        .background-pattern {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0.03;
            background-image: 
                radial-gradient(circle at 25% 25%, #8b4513 2px, transparent 2px),
                radial-gradient(circle at 75% 75%, #8b4513 1px, transparent 1px);
            background-size: 50px 50px, 30px 30px;
            background-position: 0 0, 25px 25px;
            z-index: -1;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 2rem;
        }

        .header {
            text-align: center;
            margin-bottom: 3rem;
            padding: 3rem 2rem;
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(10px);
            border-radius: 30px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            border: 2px solid rgba(139, 69, 19, 0.1);
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: 
                repeating-linear-gradient(
                    45deg,
                    transparent,
                    transparent 10px,
                    rgba(139, 69, 19, 0.02) 10px,
                    rgba(139, 69, 19, 0.02) 20px
                );
            animation: rotate 20s linear infinite;
            z-index: -1;
        }

        .vintage-border {
            position: absolute;
            top: 15px;
            left: 15px;
            right: 15px;
            bottom: 15px;
            border: 3px solid #8b4513;
            border-radius: 20px;
            opacity: 0.3;
        }

        .vintage-corner {
            position: absolute;
            width: 30px;
            height: 30px;
            border: 3px solid #8b4513;
        }

        .vintage-corner.top-left {
            top: 5px;
            left: 5px;
            border-right: none;
            border-bottom: none;
            border-radius: 15px 0 0 0;
        }

        .vintage-corner.top-right {
            top: 5px;
            right: 5px;
            border-left: none;
            border-bottom: none;
            border-radius: 0 15px 0 0;
        }

        .vintage-corner.bottom-left {
            bottom: 5px;
            left: 5px;
            border-right: none;
            border-top: none;
            border-radius: 0 0 0 15px;
        }

        .vintage-corner.bottom-right {
            bottom: 5px;
            right: 5px;
            border-left: none;
            border-top: none;
            border-radius: 0 0 15px 0;
        }

        .cafe-title {
            font-family: 'Dancing Script', cursive;
            font-size: 4rem;
            font-weight: 700;
            color: #2c2c2c;
            margin-bottom: 0.5rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
            position: relative;
        }

        .cafe-subtitle {
            font-family: 'Dancing Script', cursive;
            font-size: 2.5rem;
            font-weight: 600;
            color: #8b4513;
            margin-bottom: 1rem;
        }

        .cafe-tagline {
            font-family: 'Playfair Display', serif;
            font-size: 1.1rem;
            color: #666;
            font-style: italic;
            margin-bottom: 1rem;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-top: 1rem;
            font-size: 0.9rem;
            color: #8b4513;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        .menu-section {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 2.5rem;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.1);
            border: 1px solid rgba(139, 69, 19, 0.1);
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .menu-section::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, #8b4513, #d4af37, #8b4513);
        }

        .menu-section:hover {
            transform: translateY(-8px);
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.15);
            background: rgba(255, 255, 255, 0.9);
        }

        .section-title {
            font-family: 'Dancing Script', cursive;
            font-size: 2.8rem;
            font-weight: 700;
            color: #2c2c2c;
            text-align: center;
            margin-bottom: 2rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 60px;
            height: 2px;
            background: linear-gradient(90deg, transparent, #8b4513, transparent);
        }

        .menu-item {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            padding: 1rem 0;
            border-bottom: 1px solid rgba(139, 69, 19, 0.1);
            transition: all 0.3s ease;
            position: relative;
        }

        .menu-item:hover {
            padding-left: 1rem;
            background: rgba(212, 175, 55, 0.08);
            border-radius: 12px;
            transform: scale(1.02);
        }

        .menu-item:last-child {
            border-bottom: none;
        }

        .item-name {
            font-family: 'Playfair Display', serif;
            font-size: 1.2rem;
            font-weight: 500;
            color: #2c2c2c;
            margin-bottom: 0.3rem;
        }

        .item-description {
            font-size: 0.9rem;
            color: #666;
            font-style: italic;
        }

        .item-price {
            font-family: 'Playfair Display', serif;
            font-size: 1.3rem;
            font-weight: 600;
            color: #8b4513;
            white-space: nowrap;
            margin-left: 1rem;
        }

        .cart-section {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(15px);
            border-radius: 20px;
            padding: 1rem;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            border: 1px solid rgba(139, 69, 19, 0.1);
            z-index: 1000;
        }

        .cart-toggle {
            background: linear-gradient(135deg, #8b4513, #d4af37);
            color: white;
            border: none;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            font-size: 1.5rem;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }

        .cart-toggle:hover {
            transform: scale(1.1);
            box-shadow: 0 5px 20px rgba(139, 69, 19, 0.3);
        }

        .cart-count {
            position: absolute;
            top: -5px;
            right: -5px;
            background: #e74c3c;
            color: white;
            border-radius: 50%;
            width: 25px;
            height: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            font-weight: bold;
        }

        .filter-buttons {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }

        .filter-btn {
            background: rgba(255, 255, 255, 0.8);
            border: 2px solid #8b4513;
            color: #8b4513;
            padding: 0.8rem 1.5rem;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 500;
        }

        .filter-btn:hover,
        .filter-btn.active {
            background: linear-gradient(135deg, #8b4513, #d4af37);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(139, 69, 19, 0.3);
        }

        .search-box {
            position: relative;
            max-width: 400px;
            margin: 0 auto 2rem;
        }

        .search-input {
            width: 100%;
            padding: 1rem 1rem 1rem 3rem;
            border: 2px solid rgba(139, 69, 19, 0.2);
            border-radius: 25px;
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(10px);
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .search-input:focus {
            outline: none;
            border-color: #8b4513;
            background: rgba(255, 255, 255, 0.95);
        }

        .search-icon {
            position: absolute;
            left: 1rem;
            top: 50%;
            transform: translateY(-50%);
            color: #8b4513;
            font-size: 1.2rem;
        }

        .floating-elements {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: -1;
        }

        .floating-coffee {
            position: absolute;
            color: rgba(139, 69, 19, 0.1);
            font-size: 2rem;
            animation: float 8s ease-in-out infinite;
        }

        .add-to-cart {
            background: linear-gradient(135deg, #27ae60, #2ecc71);
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 15px;
            cursor: pointer;
            font-size: 0.8rem;
            font-weight: 500;
            margin-top: 0.5rem;
            transition: all 0.3s ease;
            opacity: 0;
            transform: translateY(10px);
        }

        .menu-item:hover .add-to-cart {
            opacity: 1;
            transform: translateY(0);
        }

        .add-to-cart:hover {
            transform: scale(1.05);
            box-shadow: 0 3px 10px rgba(46, 204, 113, 0.3);
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0px) rotate(0deg);
                opacity: 0.1;
            }
            50% {
                transform: translateY(-30px) rotate(180deg);
                opacity: 0.05;
            }
        }

        @keyframes rotate {
            from {
                transform: rotate(0deg);
            }
            to {
                transform: rotate(360deg);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .menu-section {
            animation: fadeInUp 0.6s ease forwards;
        }

        .menu-section:nth-child(1) { animation-delay: 0.1s; }
        .menu-section:nth-child(2) { animation-delay: 0.2s; }
        .menu-section:nth-child(3) { animation-delay: 0.3s; }
        .menu-section:nth-child(4) { animation-delay: 0.4s; }

        @media (max-width: 768px) {
            .cafe-title {
                font-size: 2.5rem;
            }
            
            .cafe-subtitle {
                font-size: 1.8rem;
            }
            
            .menu-grid {
                grid-template-columns: 1fr;
                gap: 1.5rem;
            }
            
            .menu-section {
                padding: 1.5rem;
            }
            
            .contact-info {
                flex-direction: column;
                gap: 1rem;
            }
            
            .filter-buttons {
                gap: 0.5rem;
            }
            
            .filter-btn {
                padding: 0.6rem 1rem;
                font-size: 0.9rem;
            }
        }
    </style>
</head>
<body>
    <div class="background-pattern"></div>
    <div class="floating-elements">
        <div class="floating-coffee" style="top: 10%; left: 5%; animation-delay: 0s;"><i class="fas fa-coffee"></i></div>
        <div class="floating-coffee" style="top: 20%; right: 10%; animation-delay: 2s;"><i class="fas fa-mug-hot"></i></div>
        <div class="floating-coffee" style="bottom: 30%; left: 15%; animation-delay: 4s;"><i class="fas fa-leaf"></i></div>
        <div class="floating-coffee" style="top: 60%; right: 20%; animation-delay: 6s;"><i class="fas fa-seedling"></i></div>
    </div>

    <div class="cart-section">
        <button class="cart-toggle" onclick="toggleCart()">
            <i class="fas fa-shopping-cart"></i>
            <span class="cart-count" id="cartCount">0</span>
        </button>
    </div>

    <div class="container">
        <header class="header">
            <div class="vintage-border"></div>
            <div class="vintage-corner top-left"></div>
            <div class="vintage-corner top-right"></div>
            <div class="vintage-corner bottom-left"></div>
            <div class="vintage-corner bottom-right"></div>
            
            <h1 class="cafe-title">Jansen's</h1>
            <h2 class="cafe-subtitle">Cafe Menu</h2>
            <p class="cafe-tagline">Where every cup tells a story and every bite creates memories</p>
            
            <div class="contact-info">
                <div class="contact-item">
                    <i class="fas fa-globe"></i>
                    <span>www.jansenscoffe.co</span>
                </div>
                <div class="contact-item">
                    <i class="fas fa-phone"></i>
                    <span>810-564-8330</span>
                </div>
            </div>
        </header>

        <div class="search-box">
            <i class="fas fa-search search-icon"></i>
            <input type="text" class="search-input" placeholder="Search our delicious menu..." id="searchInput">
        </div>

        <div class="filter-buttons">
            <button class="filter-btn active" onclick="filterMenu('all')">All Items</button>
            <button class="filter-btn" onclick="filterMenu('espresso')">Espresso</button>
            <button class="filter-btn" onclick="filterMenu('iced')">Iced</button>
            <button class="filter-btn" onclick="filterMenu('sandwiches')">Sandwiches</button>
            <button class="filter-btn" onclick="filterMenu('other')">Other</button>
        </div>

        <div class="menu-grid" id="menuGrid">
            <div class="menu-section" data-category="espresso">
                <h3 class="section-title">Espresso</h3>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Cappuccino</div>
                        <div class="item-description">Rich espresso with velvety steamed milk foam</div>
                        <button class="add-to-cart" onclick="addToCart('Cappuccino', 5.00)">Add to Cart</button>
                    </div>
                    <div class="item-price">$5.00</div>
                </div>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Cafe Latte</div>
                        <div class="item-description">Smooth espresso with steamed milk</div>
                        <button class="add-to-cart" onclick="addToCart('Cafe Latte', 4.20)">Add to Cart</button>
                    </div>
                    <div class="item-price">$4.20</div>
                </div>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Americano</div>
                        <div class="item-description">Classic espresso with hot water</div>
                        <button class="add-to-cart" onclick="addToCart('Americano', 3.50)">Add to Cart</button>
                    </div>
                    <div class="item-price">$3.50</div>
                </div>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Mocha</div>
                        <div class="item-description">Espresso with chocolate and whipped cream</div>
                        <button class="add-to-cart" onclick="addToCart('Mocha', 3.00)">Add to Cart</button>
                    </div>
                    <div class="item-price">$3.00</div>
                </div>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Espresso</div>
                        <div class="item-description">Pure, concentrated coffee shot</div>
                        <button class="add-to-cart" onclick="addToCart('Espresso', 4.30)">Add to Cart</button>
                    </div>
                    <div class="item-price">$4.30</div>
                </div>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Macchiato</div>
                        <div class="item-description">Espresso "marked" with steamed milk</div>
                        <button class="add-to-cart" onclick="addToCart('Macchiato', 5.00)">Add to Cart</button>
                    </div>
                    <div class="item-price">$5.00</div>
                </div>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Vanilla</div>
                        <div class="item-description">Smooth vanilla flavored coffee</div>
                        <button class="add-to-cart" onclick="addToCart('Vanilla', 2.50)">Add to Cart</button>
                    </div>
                    <div class="item-price">$2.50</div>
                </div>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Hot Chocolate</div>
                        <div class="item-description">Rich, creamy hot chocolate</div>
                        <button class="add-to-cart" onclick="addToCart('Hot Chocolate', 3.00)">Add to Cart</button>
                    </div>
                    <div class="item-price">$3.00</div>
                </div>
            </div>

            <div class="menu-section" data-category="iced">
                <h3 class="section-title">Iced</h3>
                <div class="menu-item">
                    <div class="item-info">
                        <div class="item-name">Iced Coffee Latte</div>
        
