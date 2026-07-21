# felizocars.git.io
Car collection 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FELIZO | Automotive Collection</title>
    <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@700&family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #121212;
            --bg-card: #1c1c1e;
            --bg-light: #f0f0f0;
            --accent-red: #e62213;
            --text-light: #f5f5f5;
            --text-dark: #121212;
            --text-muted: #8e8e93;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
        }

        body {
            background-color: #7b7875;
            padding: 40px 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .mobile-container {
            width: 100%;
            max-width: 400px;
            background-color: var(--bg-dark);
            border: 12px solid #ffffff;
            box-shadow: 0 25px 50px rgba(0,0,0,0.3);
            color: var(--text-light);
            overflow: hidden;
            position: relative;
        }

        /* Navigation Bar */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 24px 20px 10px 20px;
        }

        .brand-logo {
            font-family: 'Oswald', sans-serif;
            font-size: 24px;
            letter-spacing: 1.5px;
            text-transform: uppercase;
        }

        .hamburger {
            width: 28px;
            height: 12px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            cursor: pointer;
        }

        .hamburger span {
            display: block;
            width: 100%;
            height: 2px;
            background-color: #fff;
        }

        /* Hero Intro Section */
        .hero {
            padding: 20px;
            position: relative;
        }

        .hero-title-container {
            position: relative;
            margin-top: 20px;
            margin-bottom: 35px;
        }

        .hero-title {
            font-family: 'Oswald', sans-serif;
            font-size: 82px;
            line-height: 0.85;
            text-transform: uppercase;
            color: var(--accent-red);
            font-weight: 800;
            letter-spacing: -1px;
            word-wrap: break-word;
        }

        /* Film strip graphic overlay */
        .film-overlay {
            position: absolute;
            top: 5px;
            right: 0px;
            width: 155px;
            height: 185px;
            background: #fff;
            padding: 6px;
            transform: rotate(11deg);
            box-shadow: 0 10px 20px rgba(0,0,0,0.5);
            z-index: 10;
        }

        .film-sprockets {
            display: flex;
            justify-content: space-between;
            padding: 4px 2px;
            background: #000;
        }

        .sprocket {
            width: 8px;
            height: 6px;
            background: #fff;
            border-radius: 1px;
        }

        .film-img {
            width: 100%;
            height: 135px;
            object-fit: cover;
            filter: grayscale(100%) contrast(120%);
        }

        .hero-desc {
            font-size: 15px;
            line-height: 1.45;
            color: #d1d1d6;
            margin-bottom: 35px;
            max-width: 90%;
        }

        .hero-stats {
            font-size: 13px;
            color: var(--text-muted);
            margin-bottom: 20px;
        }

        .cta-btn {
            display: inline-block;
            color: #fff;
            text-decoration: none;
            font-weight: 700;
            font-size: 14px;
            letter-spacing: 1px;
            text-transform: uppercase;
            border-bottom: 2px solid #fff;
            padding-bottom: 4px;
            margin-bottom: 30px;
        }

        /* Section 2: Light Content Area */
        .section-light {
            background-color: var(--bg-light);
            color: var(--text-dark);
            padding: 20px;
            border-top: 1px solid #333;
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }

        .section-tag {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 12px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .red-dot {
            width: 8px;
            height: 8px;
            background-color: var(--accent-red);
            border-radius: 50%;
        }

        .read-more {
            color: var(--accent-red);
            font-size: 12px;
            font-weight: 700;
            text-decoration: none;
        }

        .featured-card {
            position: relative;
            background: #000;
            border-radius: 4px;
            overflow: hidden;
            margin-bottom: 15px;
            color: #fff;
        }

        .featured-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            opacity: 0.8;
        }

        .tag-badge {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--accent-red);
            color: #fff;
            font-size: 10px;
            font-weight: 700;
            padding: 4px 8px;
        }

        .card-stats {
            position: absolute;
            top: 10px;
            right: 10px;
            font-size: 10px;
            color: #fff;
            display: flex;
            gap: 10px;
            background: rgba(0,0,0,0.5);
            padding: 4px 8px;
            border-radius: 2px;
        }

        .card-caption {
            position: absolute;
            bottom: 15px;
            left: 15px;
            right: 15px;
        }

        .card-caption h4 {
            font-size: 15px;
            font-weight: 700;
            line-height: 1.2;
        }

        .list-item {
            display: flex;
            gap: 12px;
            background: #e5e5ea;
            padding: 10px;
            margin-bottom: 10px;
            border-radius: 4px;
            align-items: center;
        }

        .list-item img {
            width: 60px;
            height: 60px;
            object-fit: cover;
            border-radius: 2px;
        }

        .list-info h5 {
            font-size: 13px;
            font-weight: 700;
            margin-bottom: 4px;
        }

        .list-info p {
            font-size: 10px;
            color: #666;
        }

        /* Section 3: Contact Callout */
        .section-dark-callout {
            background-color: var(--bg-dark);
            padding: 30px 20px;
            color: #fff;
        }

        .callout-title {
            font-family: 'Oswald', sans-serif;
            font-size: 32px;
            color: var(--accent-red);
            line-height: 1;
            margin-bottom: 15px;
            text-transform: uppercase;
        }

        .callout-desc {
            font-size: 13px;
            color: #aaa;
            line-height: 1.5;
            margin-bottom: 25px;
        }
    </style>
</head>
<body>

    <div class="mobile-container">
        
        <!-- HEADER -->
        <nav>
            <div class="brand-logo">FELIZO</div>
            <div class="hamburger">
                <span></span>
                <span></span>
            </div>
        </nav>

        <!-- INTRO HERO SECTION -->
        <section class="hero">
            <div class="hero-title-container">
                <h1 class="hero-title">FEL<br>IZO</h1>
                
                <!-- Vintage Film Strip Overlay -->
                <div class="film-overlay">
                    <div class="film-sprockets">
                        <div class="sprocket"></div><div class="sprocket"></div><div class="sprocket"></div><div class="sprocket"></div>
                    </div>
                    <img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=400&q=80" class="film-img" alt="Classic Porsche">
                    <div class="film-sprockets" style="margin-top: 4px;">
                        <div class="sprocket"></div><div class="sprocket"></div><div class="sprocket"></div><div class="sprocket"></div>
                    </div>
                </div>
            </div>

            <p class="hero-desc">In a world full of mass-production, curated collections of classic and rare hypercars are becoming more and more attractive.</p>
            
            <p class="hero-stats">Over 120 cars added in the last 7 days.<br>Explore the curated lists.</p>
            
            <a href="#" class="cta-btn">VIEW COLLECTION</a>
        </section>

        <!-- CURATED LISTS SECTION -->
        <section class="section-light">
            <div class="section-header">
                <div class="section-tag">
                    <span class="red-dot"></span> CURATED LISTS
                </div>
                <a href="#" class="read-more">Read more</a>
            </div>

            <div class="featured-card">
                <span class="tag-badge">Hypercars</span>
                <div class="card-stats">
                    <span>25K views</span>
                    <span>5 hours ago</span>
                </div>
                <img src="https://images.unsplash.com/photo-1544829099-b9a0c07fad1a?auto=format&fit=crop&w=600&q=80" alt="Hypercar Alley">
                <div class="card-caption">
                    <h4>Hypercar Alley: The 1,000HP Club</h4>
                </div>
            </div>

            <div class="list-item">
                <img src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=200&q=80" alt="Stuttgart Legends">
                <div class="list-info">
                    <h5>The Stuttgart Legends</h5>
                    <p>Classic Porsches of the 60s</p>
                </div>
            </div>

            <div class="list-item">
                <img src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?auto=format&fit=crop&w=200&q=80" alt="American Muscle">
                <div class="list-info">
                    <h5>American Muscle Mania</h5>
                    <p>Classic V8 Engines</p>
                </div>
            </div>
        </section>

        <!-- EXPERTS SECTION -->
        <section class="section-dark-callout">
            <h2 class="callout-title">ASK OUR<br>RESTORERS</h2>
            <p class="callout-desc">Our car specialists are here to help you with every aspect of owning, restoring, and showcasing rare and classic vehicles. We're here to answer your questions and provide expertise.</p>
            <a href="#" class="cta-btn">CONTACT US</a>
        </section>

    </div>

</body>
</html>

