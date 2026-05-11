<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menu Makanan - Restoran Sedap</title>
    <style>
        /* CSS untuk Styling Halaman */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f9f9f9;
            color: #333;
            line-height: 1.6;
        }

        header {
            background-color: #ff6b6b;
            color: white;
            text-align: center;
            padding: 2rem 1rem;
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem 1rem;
        }

        .category-title {
            text-align: center;
            font-size: 2rem;
            color: #2d3436;
            margin-bottom: 1.5rem;
            border-bottom: 3px solid #ff6b6b;
            display: inline-block;
            padding-bottom: 0.5rem;
        }

        .menu-section {
            margin-bottom: 3rem;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .menu-card {
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .menu-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 16px rgba(0,0,0,0.15);
        }

        .menu-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .menu-content {
            padding: 1.5rem;
        }

        .menu-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 0.75rem;
        }

        .menu-title {
            font-size: 1.25rem;
            font-weight: bold;
            color: #2d3436;
        }

        .menu-price {
            font-size: 1.1rem;
            font-weight: bold;
            color: #ff6b6b;
        }

        .menu-desc {
            font-size: 0.95rem;
            color: #636e72;
            margin-bottom: 1rem;
        }

        .order-btn {
            display: block;
            width: 100%;
            padding: 0.75rem;
            background-color: #ff6b6b;
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        .order-btn:hover {
            background-color: #e05555;
        }

        footer {
            text-align: center;
            padding: 1.5rem;
            background-color: #2d3436;
            color: white;
            margin-top: 2rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Restoran Sedap</h1>
        <p>Nikmati sajian autentik dengan bahan segar pilihan</p>
    </header>

    <div class="container">
        
        <!-- Menu Makanan Pembuka -->
        <div class="menu-section">
            <h2 class="category-title">Makanan Pembuka</h2>
            <div class="menu-grid">
                
                <div class="menu-card">
                    <img src="https://placehold.co/400x200/FF6B6B/FFFFFF?text=Sup+Jamur" alt="Sup Jamur">
                    <div class="menu-content">
                        <div class="menu-header">
                            <h3 class="menu-title">Sup Jamur Truffle</h3>
                            <span class="menu-price">Rp 45.000</span>
                        </div>
                        <p class="menu-desc">Sup jamur segar dengan sentuhan minyak truffle dan taburan crouton renyah.</p>
                        <button class="order-btn">Tambah ke Keranjang</button>
                    </div>
                </div>

                <div class="menu-card">
                    <img src="https://placehold.co/400x200/FF6B6B/FFFFFF?text=Salad+Cesar" alt="Salad Cesar">
                    <div class="menu-content">
                        <div class="menu-header">
                            <h3 class="menu-title">Salad Cesar</h3>
                            <span class="menu-price">Rp 40.000</span>
                        </div>
                        <p class="menu-desc">Selada romaine segar dengan saus cesar, keju parmesan, dan ayam panggang.</p>
                        <button class="order-btn">Tambah ke Keranjang</button>
                    </div>
                </div>

            </div>
        </div>

        <!-- Menu Makanan Utama -->
        <div class="menu-section">
            <h2 class="category-title">Makanan Utama</h2>
            <div class="menu-grid">

                <div class="menu-card">
                    <img src="https://placehold.co/400x200/4ECDC4/FFFFFF?text=Steak+Sapi" alt="Steak Sapi">
                    <div class="menu-content">
                        <div class="menu-header">
                            <h3 class="menu-title">Ribeye Steak</h3>
                            <span class="menu-price">Rp 150.000</span>
                        </div>
                        <p class="menu-desc">Daging sapi premium dengan tingkat kematangan pilihan, disajikan dengan kentang panggang.</p>
                        <button class="order-btn">Tambah ke Keranjang</button>
                    </div>
                </div>

                <div class="menu-card">
                    <img src="https://placehold.co/400x200/4ECDC4/FFFFFF?text=Nasi+Goreng" alt="Nasi Goreng">
                    <div class="menu-content">
                        <div class="menu-header">
                            <h3 class="menu-title">Nasi Goreng Spesial</h3>
                            <span class="menu-price">Rp 55.000</span>
                        </div>
                        <p class="menu-desc">Nasi goreng wok dengan bumbu rahasia, telur ceplok, ayam suwir, dan kerupuk udang.</p>
                        <button class="order-btn">Tambah ke Keranjang</button>
                    </div>
                </div>

                <div class="menu-card">
                    <img src="https://placehold.co/400x200/4ECDC4/FFFFFF?text=Pasta+Carbonara" alt="Pasta Carbonara">
                    <div class="menu-content">
                        <div class="menu-header">
                            <h3 class="menu-title">Pasta Carbonara</h3>
                            <span class="menu-price">Rp 75.000</span>
                        </div>
                        <p class="menu-desc">Spaghetti dengan saus krim telur, daging bacon renyah, dan taburan keju pecorino.</p>
                        <button class="order-btn">Tambah ke Keranjang</button>
                    </div>
                </div>

            </div>
        </div>

        <!-- Menu Minuman -->
        <div class="menu-section">
            <h2 class="category-title">Minuman</h2>
            <div class="menu-grid">

                <div class="menu-card">
                    <img src="https://placehold.co/400x200/45B7D1/FFFFFF?text=Es+Lemon+Tea" alt="Es Lemon Tea">
                    <div class="menu-content">
                        <div class="menu-header">
                            <h3 class="menu-title">Es Lemon Tea</h3>
                            <span class="menu-price">Rp 25.000</span>
                        </div>
                        <p class="menu-desc">Teh manah segar dengan perasan lemon asli dan es batu.</p>
                        <button class="order-btn">Tambah ke Keranjang</button>
                    </div>
                </div>

                <div class="menu-card">
                    <img src="https://placehold.co/400x200/45B7D1/FFFFFF?text=Kopi+Latte" alt="Kopi Latte">
                    <div class="menu-content">
                        <div class="menu-header">
                            <h3 class="menu-title">Caffe Latte</h3>
                            <span class="menu-price">Rp 35.000</span>
                        </div>
                        <p class="menu-desc">Espresso premium yang dicampur dengan susu steamed dan busa lembut.</p>
                        <button class="order-btn">Tambah ke Keranjang</button>
                    </div>
                </div>

            </div>
        </div>

    </div>

    <footer>
        <p>&copy; 2023 Restoran Sedap. Semua Hak Dilindungi.</p>
    </footer>

</body>
</html>
