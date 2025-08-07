# gaming-lounge-menu2
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Gaming Lounge - Menu</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #8B4513 0%, #D2691E 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
            position: relative;
        }

        .logo {
            background: #FF6B35;
            color: white;
            padding: 15px 30px;
            border-radius: 20px;
            display: inline-block;
            font-weight: bold;
            font-size: 18px;
            margin-bottom: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .main-title {
            background: rgba(245, 222, 179, 0.95);
            color: #8B4513;
            padding: 30px;
            border-radius: 30px;
            font-size: 2.5em;
            font-weight: normal;
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
            backdrop-filter: blur(10px);
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .menu-section {
            background: rgba(245, 222, 179, 0.95);
            border-radius: 25px;
            padding: 30px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
            backdrop-filter: blur(10px);
            transition: transform 0.3s ease;
        }

        .menu-section:hover {
            transform: translateY(-5px);
        }

        .section-title {
            color: #8B4513;
            font-size: 1.8em;
            margin-bottom: 25px;
            text-align: center;
            letter-spacing: 3px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 2px;
            background: #FF6B35;
            margin: 10px auto;
        }

        .menu-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding: 10px 0;
            border-bottom: 1px solid rgba(139, 69, 19, 0.2);
        }

        .menu-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
        }

        .item-name {
            color: #8B4513;
            font-weight: 500;
            font-size: 1.1em;
        }

        .item-price {
            color: #FF6B35;
            font-weight: bold;
            font-size: 1.1em;
        }

        .emoji {
            margin-left: 5px;
        }

        .popcorn-sizes {
            display: flex;
            justify-content: space-around;
            text-align: center;
            margin-top: 20px;
        }

        .popcorn-size {
            flex: 1;
        }

        .size-icon {
            font-size: 2em;
            margin-bottom: 10px;
            display: block;
        }

        .size-name {
            color: #8B4513;
            font-weight: bold;
            margin-bottom: 5px;
        }

        .size-price {
            color: #FF6B35;
            font-weight: bold;
        }

        .arabic-text {
            color: #8B4513;
            font-size: 0.9em;
            margin-left: 10px;
        }

        .specialty-section {
            background: linear-gradient(135deg, rgba(255, 107, 53, 0.1), rgba(245, 222, 179, 0.95));
        }

        @media (max-width: 768px) {
            .menu-grid {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .main-title {
                font-size: 2em;
                padding: 20px;
            }
            
            .menu-section {
                padding: 20px;
            }
            
            .popcorn-sizes {
                flex-direction: column;
                gap: 15px;
            }
        }

        .interactive-hover {
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .interactive-hover:hover {
            background: rgba(255, 107, 53, 0.1);
            border-radius: 10px;
            padding: 15px 10px;
            margin: -5px 0;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="logo">GAMING LOUNGE</div>
            <h1 class="main-title">The Gaming Lounge</h1>
            <div style="color: #F5DEB3; margin-top: 10px; font-size: 1.2em;">MENU</div>
        </div>

        <div class="menu-grid">
            <!-- Snacks Section -->
            <div class="menu-section">
                <h2 class="section-title">SNACKS</h2>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Turkey sandwich</span>
                    <span class="item-price">$2</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Mix cheese sandwich</span>
                    <span class="item-price">$1.75</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Korean noodles <span class="emoji">🍜</span></span>
                    <span class="item-price">$2.5</span>
                </div>
            </div>

            <!-- Popcorn Section -->
            <div class="menu-section specialty-section">
                <h2 class="section-title">POPCORN</h2>
                <div class="popcorn-sizes">
                    <div class="popcorn-size">
                        <span class="size-icon">🍿</span>
                        <div class="size-name">Small</div>
                        <div class="size-price">0.75$</div>
                    </div>
                    <div class="popcorn-size">
                        <span class="size-icon">🍿</span>
                        <div class="size-name">Medium</div>
                        <div class="size-price">1$</div>
                    </div>
                    <div class="popcorn-size">
                        <span class="size-icon">🍿</span>
                        <div class="size-name">Large</div>
                        <div class="size-price">1.5$</div>
                    </div>
                </div>
            </div>

            <!-- Coffee Section -->
            <div class="menu-section">
                <h2 class="section-title">COFFEE <span class="arabic-text">قهوة</span></h2>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Turkish coffee</span>
                    <span class="item-price">$1</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Nescafe</span>
                    <span class="item-price">$1</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Espresso</span>
                    <span class="item-price">$1</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Mocha</span>
                    <span class="item-price">$1</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Hot chocolate</span>
                    <span class="item-price">$1</span>
                </div>
            </div>

            <!-- Frappuccino Section -->
            <div class="menu-section specialty-section">
                <h2 class="section-title">FRAPPUCCINO</h2>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Caramel</span>
                    <span class="item-price">$2.49</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Salted Caramel</span>
                    <span class="item-price">$2.95</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">White Mocha</span>
                    <span class="item-price">$2.95</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Mocha</span>
                    <span class="item-price">$2.85</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Dark Mocha</span>
                    <span class="item-price">$2.85</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Mix Berry</span>
                    <span class="item-price">$2.49</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Vanilla</span>
                    <span class="item-price">$2.95</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Chocolate</span>
                    <span class="item-price">$2.65</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Caramel</span>
                    <span class="item-price">$2.65</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Passion fruit <span class="emoji">🥭</span></span>
                    <span class="item-price">$2.49</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Strawberry <span class="emoji">🍓</span></span>
                    <span class="item-price">$2.95</span>
                </div>
            </div>

            <!-- Mojitos Section -->
            <div class="menu-section">
                <h2 class="section-title">MOJITOS</h2>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Mix Berry <span class="emoji">🫐</span></span>
                    <span class="item-price">$2.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Blueberry <span class="emoji">🫐</span></span>
                    <span class="item-price">$2.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Watermelon <span class="emoji">🍉</span></span>
                    <span class="item-price">$2.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Passion fruit <span class="emoji">🥭</span></span>
                    <span class="item-price">$2.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Strawberry <span class="emoji">🍓</span></span>
                    <span class="item-price">$2.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Green apple <span class="emoji">🍏</span></span>
                    <span class="item-price">$2.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Fresh ICE TEA</span>
                    <span class="item-price">$1.50</span>
                </div>
            </div>

            <!-- Soft Drinks Section -->
            <div class="menu-section">
                <h2 class="section-title">SOFT DRINKS</h2>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Sparkling water</span>
                    <span class="item-price">$1.25</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Matrix</span>
                    <span class="item-price">$0.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Super</span>
                    <span class="item-price">$0.75</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">G Drink</span>
                    <span class="item-price">$1.25</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Freez</span>
                    <span class="item-price">$1.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Barbican</span>
                    <span class="item-price">$1.25</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Redbull</span>
                    <span class="item-price">$2.00</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Boom boom</span>
                    <span class="item-price">$1</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Code red</span>
                    <span class="item-price">$1.50</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Orange juice</span>
                    <span class="item-price">$1</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Apple juice</span>
                    <span class="item-price">$1</span>
                </div>
                <div class="menu-item interactive-hover">
                    <span class="item-name">Water</span>
                    <span class="item-price">$0.50</span>
                </div>
            </div>
        </div>

        <div style="text-align: center; margin-top: 40px; color: #F5DEB3; font-size: 0.9em;">
            <p>@TheGamingLounge</p>
        </div>
    </div>

    <script>
        // Add smooth scrolling animation
        document.addEventListener('DOMContentLoaded', function() {
            const menuSections = document.querySelectorAll('.menu-section');
            
            const observerOptions = {
                threshold: 0.1,
                rootMargin: '0px 0px -50px 0px'
            };
            
            const observer = new IntersectionObserver(function(entries) {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.style.opacity = '1';
                        entry.target.style.transform = 'translateY(0)';
                    }
                });
            }, observerOptions);
            
            menuSections.forEach(section => {
                section.style.opacity = '0';
                section.style.transform = 'translateY(30px)';
                section.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
                observer.observe(section);
            });

            // Add click animation to menu items
            const menuItems = document.querySelectorAll('.menu-item');
            menuItems.forEach(item => {
                item.addEventListener('click', function() {
                    this.style.transform = 'scale(0.98)';
                    setTimeout(() => {
                        this.style.transform = 'scale(1)';
                    }, 150);
                });
            });
        });
    </script>
</body>
</html>
