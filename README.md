<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MUCHLIS COMPANY DIGITAL | Agency Pembuatan Website Profesional</title>
    <meta name="description" content="Website modern, cepat, dan profesional untuk membantu bisnis Anda berkembang. Jasa pembuatan landing page, toko online, company profile, dan custom website.">
    
    <!-- Google Fonts: Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome Icons CDN -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* --- CSS VARIABLES & RESET --- */
        :root {
            --bg-dark: #07090e;
            --bg-card: rgba(15, 23, 42, 0.55);
            --bg-card-hover: rgba(30, 41, 59, 0.7);
            --primary-neon: #00f0ff;
            --purple-neon: #a855f7;
            --accent-glow: rgba(0, 240, 255, 0.15);
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --glass-border: rgba(255, 255, 255, 0.08);
            --glass-border-hover: rgba(0, 240, 255, 0.3);
            --gradient-primary: linear-gradient(135deg, #00f0ff 0%, #a855f7 100%);
            --font-family: 'Plus Jakarta Sans', sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-family);
            background-color: var(--bg-dark);
            color: var(--text-main);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* --- BACKGROUND CANVAS & GLOW ORBS --- */
        #particle-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            pointer-events: none;
        }

        .glow-orb {
            position: fixed;
            border-radius: 50%;
            filter: blur(120px);
            z-index: -1;
            opacity: 0.35;
            pointer-events: none;
            animation: pulseOrb 8s infinite alternate ease-in-out;
        }

        .orb-1 {
            width: 450px;
            height: 450px;
            background: #00f0ff;
            top: -100px;
            left: -100px;
        }

        .orb-2 {
            width: 500px;
            height: 500px;
            background: #a855f7;
            bottom: 10%;
            right: -150px;
        }

        @keyframes pulseOrb {
            0% { transform: scale(1) translate(0, 0); opacity: 0.25; }
            100% { transform: scale(1.2) translate(30px, -20px); opacity: 0.4; }
        }

        /* --- UTILITIES & GLASSMORPHISM --- */
        .container {
            max-width: 1240px;
            margin: 0 auto;
            padding: 0 24px;
        }

        .glass-card {
            background: var(--bg-card);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid var(--glass-border);
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .glass-card:hover {
            border-color: var(--glass-border-hover);
            transform: translateY(-8px);
            box-shadow: 0 15px 35px rgba(0, 240, 255, 0.15);
        }

        .gradient-text {
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }

        .section-title h2 {
            font-size: 2.5rem;
            font-weight: 800;
            margin-bottom: 12px;
            letter-spacing: -0.5px;
        }

        .section-title p {
            color: var(--text-muted);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 14px 32px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            text-decoration: none;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .btn-primary {
            background: var(--gradient-primary);
            color: #000;
            box-shadow: 0 0 20px rgba(0, 240, 255, 0.4);
        }

        .btn-primary:hover {
            transform: scale(1.05);
            box-shadow: 0 0 35px rgba(168, 85, 247, 0.6);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.05);
            color: var(--text-main);
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(10px);
        }

        .btn-secondary:hover {
            border-color: var(--primary-neon);
            color: var(--primary-neon);
            background: rgba(0, 240, 255, 0.1);
        }

        /* --- NAVBAR --- */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            padding: 20px 0;
            transition: all 0.3s ease;
        }

        header.scrolled {
            padding: 12px 0;
            background: rgba(7, 9, 14, 0.85);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--glass-border);
        }

        .nav-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .logo {
            font-size: 1.3rem;
            font-weight: 800;
            letter-spacing: 1px;
            color: #fff;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .logo-box {
            width: 38px;
            height: 38px;
            background: var(--gradient-primary);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #000;
            font-weight: 900;
        }

        .nav-links {
            display: flex;
            gap: 30px;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.95rem;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--primary-neon);
        }

        .nav-btn {
            padding: 10px 24px;
            font-size: 0.9rem;
        }

        .mobile-toggle {
            display: none;
            font-size: 1.5rem;
            color: var(--text-main);
            cursor: pointer;
        }

        /* --- HERO SECTION --- */
        .hero {
            padding: 180px 0 100px;
            position: relative;
            min-height: 100vh;
            display: flex;
            align-items: center;
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.1fr 0.9fr;
            gap: 60px;
            align-items: center;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 8px 16px;
            background: rgba(0, 240, 255, 0.08);
            border: 1px solid rgba(0, 240, 255, 0.3);
            border-radius: 30px;
            font-size: 0.85rem;
            color: var(--primary-neon);
            margin-bottom: 24px;
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 800;
            line-height: 1.15;
            margin-bottom: 24px;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-bottom: 40px;
            max-width: 540px;
        }

        .hero-cta {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        /* 3D Mockup Visual */
        .hero-visual {
            position: relative;
            perspective: 1000px;
        }

        .mockup-container {
            width: 100%;
            height: 380px;
            position: relative;
            transform-style: preserve-3d;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotateX(5deg) rotateY(-5deg); }
            50% { transform: translateY(-20px) rotateX(10deg) rotateY(-10deg); }
        }

        .mockup-main {
            position: absolute;
            width: 90%;
            height: 280px;
            top: 20px;
            left: 5%;
            background: rgba(15, 23, 42, 0.8);
            border: 1px solid rgba(0, 240, 255, 0.4);
            border-radius: 16px;
            backdrop-filter: blur(20px);
            box-shadow: 0 30px 60px rgba(0,0,0,0.6), 0 0 40px rgba(0, 240, 255, 0.2);
            overflow: hidden;
            z-index: 2;
        }

        .mockup-header {
            height: 32px;
            background: rgba(255,255,255,0.05);
            display: flex;
            align-items: center;
            padding: 0 16px;
            gap: 8px;
            border-bottom: 1px solid var(--glass-border);
        }

        .dot { width: 10px; height: 10px; border-radius: 50%; }
        .dot-red { background: #ff5f56; }
        .dot-yellow { background: #ffbd2e; }
        .dot-green { background: #27c93f; }

        .mockup-body {
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .mockup-bar {
            height: 12px;
            background: rgba(255,255,255,0.1);
            border-radius: 6px;
        }

        .mockup-subcard {
            position: absolute;
            bottom: -10px;
            right: -10px;
            width: 180px;
            height: 220px;
            background: rgba(20, 20, 35, 0.85);
            border: 1px solid var(--purple-neon);
            border-radius: 16px;
            backdrop-filter: blur(20px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.5), 0 0 30px rgba(168, 85, 247, 0.3);
            z-index: 3;
            padding: 16px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            animation: floatSlow 8s ease-in-out infinite;
        }

        @keyframes floatSlow {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }

        /* --- SERVICES SECTION --- */
        .services {
            padding: 100px 0;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }

        .service-card {
            padding: 32px;
            position: relative;
            overflow: hidden;
        }

        .service-icon {
            width: 60px;
            height: 60px;
            border-radius: 14px;
            background: rgba(0, 240, 255, 0.1);
            color: var(--primary-neon);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.6rem;
            margin-bottom: 24px;
            border: 1px solid rgba(0, 240, 255, 0.2);
        }

        .service-card:nth-child(even) .service-icon {
            background: rgba(168, 85, 247, 0.1);
            color: var(--purple-neon);
            border-color: rgba(168, 85, 247, 0.2);
        }

        .service-card h3 {
            font-size: 1.3rem;
            margin-bottom: 12px;
        }

        .service-card p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* --- WHY CHOOSE US SECTION --- */
        .why-us {
            padding: 100px 0;
            background: rgba(255, 255, 255, 0.01);
        }

        .why-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 24px;
        }

        .why-card {
            padding: 28px;
            display: flex;
            align-items: flex-start;
            gap: 20px;
        }

        .why-icon {
            font-size: 1.8rem;
            color: var(--primary-neon);
            background: var(--gradient-primary);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            flex-shrink: 0;
        }

        .why-info h3 {
            font-size: 1.15rem;
            margin-bottom: 6px;
        }

        .why-info p {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* --- PORTFOLIO SECTION --- */
        .portfolio {
            padding: 100px 0;
        }

        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 30px;
        }

        .portfolio-card {
            overflow: hidden;
            border-radius: 20px;
        }

        .portfolio-img {
            width: 100%;
            height: 240px;
            background-size: cover;
            background-position: center;
            position: relative;
            transition: transform 0.5s ease;
        }

        .portfolio-card:hover .portfolio-img {
            transform: scale(1.05);
        }

        .portfolio-overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(to top, rgba(7, 9, 14, 0.95) 10%, transparent 100%);
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            padding: 24px;
        }

        .portfolio-tag {
            font-size: 0.8rem;
            color: var(--primary-neon);
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 700;
            margin-bottom: 6px;
        }

        .portfolio-overlay h3 {
            font-size: 1.3rem;
            margin-bottom: 8px;
        }

        /* --- PROCESS SECTION --- */
        .process {
            padding: 100px 0;
        }

        .process-steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            position: relative;
        }

        .step-card {
            padding: 28px 20px;
            text-align: center;
            position: relative;
        }

        .step-num {
            width: 46px;
            height: 46px;
            border-radius: 50%;
            background: var(--gradient-primary);
            color: #000;
            font-weight: 800;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-size: 1.1rem;
            box-shadow: 0 0 20px rgba(0, 240, 255, 0.4);
        }

        .step-card h3 {
            font-size: 1.1rem;
            margin-bottom: 8px;
        }

        .step-card p {
            color: var(--text-muted);
            font-size: 0.88rem;
        }

        /* --- TESTIMONIALS SECTION --- */
        .testimonials {
            padding: 100px 0;
        }

        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }

        .testi-card {
            padding: 32px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .testi-stars {
            color: #f59e0b;
            margin-bottom: 16px;
            font-size: 0.9rem;
        }

        .testi-text {
            color: var(--text-muted);
            font-style: italic;
            margin-bottom: 24px;
            font-size: 0.95rem;
        }

        .testi-author {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .avatar {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: var(--gradient-primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: #000;
        }

        .author-info h4 {
            font-size: 1rem;
        }

        .author-info p {
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        /* --- FAQ SECTION --- */
        .faq {
            padding: 100px 0;
        }

        .faq-list {
            max-width: 800px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .faq-item {
            border-radius: 16px;
            overflow: hidden;
            cursor: pointer;
        }

        .faq-question {
            padding: 20px 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 600;
            font-size: 1.05rem;
        }

        .faq-answer {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease, padding 0.3s ease;
            padding: 0 24px;
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        .faq-item.active .faq-answer {
            max-height: 200px;
            padding: 0 24px 20px 24px;
        }

        .faq-item.active .faq-icon {
            transform: rotate(180deg);
            color: var(--primary-neon);
        }

        .faq-icon {
            transition: transform 0.3s ease;
        }

        /* --- FOOTER --- */
        footer {
            padding: 80px 0 30px;
            border-top: 1px solid var(--glass-border);
            background: rgba(5, 7, 12, 0.95);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr;
            gap: 60px;
            margin-bottom: 60px;
        }

        .footer-brand p {
            color: var(--text-muted);
            margin: 16px 0 24px;
            max-width: 320px;
            font-size: 0.95rem;
        }

        .social-links {
            display: flex;
            gap: 16px;
        }

        .social-btn {
            width: 42px;
            height: 42px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid var(--glass-border);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-main);
            text-decoration: none;
            transition: all 0.3s ease;
        }

        .social-btn:hover {
            background: var(--gradient-primary);
            color: #000;
            transform: translateY(-4px);
        }

        .footer-col h4 {
            font-size: 1.1rem;
            margin-bottom: 20px;
        }

        .footer-links {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .footer-links a {
            color: var(--text-muted);
            text-decoration: none;
            font-size: 0.9rem;
            transition: color 0.3s ease;
        }

        .footer-links a:hover {
            color: var(--primary-neon);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid var(--glass-border);
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        /* --- FLOATING WHATSAPP BUTTON --- */
        .floating-wa {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 60px;
            height: 60px;
            background: #25d366;
            color: #fff;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            box-shadow: 0 10px 25px rgba(37, 211, 102, 0.5);
            z-index: 999;
            text-decoration: none;
            transition: all 0.3s ease;
            animation: pulseWa 2s infinite;
        }

        .floating-wa:hover {
            transform: scale(1.1);
            box-shadow: 0 15px 30px rgba(37, 211, 102, 0.7);
        }

        @keyframes pulseWa {
            0% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.7); }
            70% { box-shadow: 0 0 0 15px rgba(37, 211, 102, 0); }
            100% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0); }
        }

        /* --- SCROLL REVEAL ANIMATION --- */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease;
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* --- RESPONSIVE DESIGN --- */
        @media (max-width: 992px) {
            .hero-grid { grid-template-columns: 1fr; text-align: center; }
            .hero p { margin: 0 auto 40px; }
            .hero-cta { justify-content: center; }
            .footer-grid { grid-template-columns: 1fr; gap: 40px; }
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .section-title h2 { font-size: 2rem; }
            .nav-links {
                position: fixed;
                top: 70px;
                left: -100%;
                width: 100%;
                height: calc(100vh - 70px);
                background: rgba(7, 9, 14, 0.98);
                flex-direction: column;
                align-items: center;
                justify-content: center;
                gap: 30px;
                transition: left 0.3s ease;
            }
            .nav-links.active { left: 0; }
            .mobile-toggle { display: block; }
            .nav-btn { display: none; }
        }
    </style>
</head>
<body>

    <!-- Particle Background Canvas -->
    <canvas id="particle-canvas"></canvas>

    <!-- Glowing Orbs -->
    <div class="glow-orb orb-1"></div>
    <div class="glow-orb orb-2"></div>

    <!-- Header Navigation -->
    <header id="header">
        <div class="container nav-container">
            <a href="#" class="logo">
                <div class="logo-box">M</div>
                MUCHLIS COMPANY
            </a>
            <ul class="nav-links" id="navLinks">
                <li><a href="#hero" onclick="toggleMenu()">Beranda</a></li>
                <li><a href="#services" onclick="toggleMenu()">Layanan</a></li>
                <li><a href="#why-us" onclick="toggleMenu()">Keunggulan</a></li>
                <li><a href="#portfolio" onclick="toggleMenu()">Portofolio</a></li>
                <li><a href="#process" onclick="toggleMenu()">Proses</a></li>
                <li><a href="#faq" onclick="toggleMenu()">FAQ</a></li>
            </ul>
            <a href="https://wa.me/6282298131413" target="_blank" class="btn btn-primary nav-btn">
                <i class="fab fa-whatsapp"></i> Hubungi Kami
            </a>
            <div class="mobile-toggle" onclick="toggleMenu()">
                <i class="fas fa-bars" id="menuIcon"></i>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="hero">
        <div class="container hero-grid">
            <div class="hero-content reveal">
                <div class="hero-badge">
                    <i class="fas fa-bolt"></i> Future-Ready Web Studio
                </div>
                <h1>Website Profesional untuk <span class="gradient-text">Mengembangkan Bisnis</span> Anda</h1>
                <p>Website modern, cepat, dan profesional untuk membantu bisnis berkembang lebih pesat di era digital.</p>
                <div class="hero-cta">
                    <a href="https://wa.me/6282298131413" target="_blank" class="btn btn-primary">
                        <i class="fab fa-whatsapp"></i> Buat Website Sekarang
                    </a>
                    <a href="https://wa.me/6282298131413" target="_blank" class="btn btn-secondary">
                        Konsultasi Gratis
                    </a>
                </div>
            </div>
            
            <!-- 3D Futuristic Mockup -->
            <div class="hero-visual reveal">
                <div class="mockup-container">
                    <div class="mockup-main">
                        <div class="mockup-header">
                            <div class="dot dot-red"></div>
                            <div class="dot dot-yellow"></div>
                            <div class="dot dot-green"></div>
                        </div>
                        <div class="mockup-body">
                            <div class="mockup-bar" style="width: 40%; background: var(--primary-neon);"></div>
                            <div class="mockup-bar" style="width: 85%;"></div>
                            <div class="mockup-bar" style="width: 60%;"></div>
                            <div style="display:flex; gap:10px; margin-top:15px;">
                                <div style="flex:1; height:80px; background:rgba(255,255,255,0.05); border-radius:8px;"></div>
                                <div style="flex:1; height:80px; background:rgba(255,255,255,0.05); border-radius:8px;"></div>
                            </div>
                        </div>
                    </div>
                    <div class="mockup-subcard">
                        <i class="fas fa-chart-line" style="font-size: 2rem; color: var(--purple-neon);"></i>
                        <div>
                            <div style="font-size:0.8rem; color:var(--text-muted);">Conversion Rate</div>
                            <div style="font-size:1.4rem; font-weight:800; color:#fff;">+245%</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title reveal">
                <h2>Layanan <span class="gradient-text">Unggulan</span></h2>
                <p>Solusi pembuatan website kustom sesuai sektor industri dan kebutuhan bisnis Anda.</p>
            </div>
            <div class="services-grid">
                <div class="glass-card service-card reveal">
                    <div class="service-icon"><i class="fas fa-rocket"></i></div>
                    <h3>Landing Page</h3>
                    <p>Halaman penjualan berkonversi tinggi yang dirancang khusus untuk memaksimalkan promosi produk Anda.</p>
                </div>
                <div class="glass-card service-card reveal">
                    <div class="service-icon"><i class="fas fa-building"></i></div>
                    <h3>Company Profile</h3>
                    <p>Tingkatkan kredibilitas & citra profesional perusahaan Anda dengan tampilan premium & elegan.</p>
                </div>
                <div class="glass-card service-card reveal">
                    <div class="service-icon"><i class="fas fa-shopping-cart"></i></div>
                    <h3>Online Store</h3>
                    <p>Toko online modern lengkap dengan katalog interaktif dan integrasi pembayaran mudah.</p>
                </div>
                <div class="glass-card service-card reveal">
                    <div class="service-icon"><i class="fas fa-cut"></i></div>
                    <h3>Barbershop</h3>
                    <p>Website gaya hidup stylish dengan fitur galeri model rambut dan sistem booking jadwal.</p>
                </div>
                <div class="glass-card service-card reveal">
                    <div class="service-icon"><i class="fas fa-utensils"></i></div>
                    <h3>Restaurant</h3>
                    <p>Tampilkan menu makanan lezat secara digital dan permudah reservasi meja pelanggan.</p>
                </div>
                <div class="glass-card service-card reveal">
                    <div class="service-icon"><i class="fas fa-mobile-alt"></i></div>
                    <h3>Phone Store</h3>
                    <p>Katalog gadget dan smartphone futuristik lengkap dengan spesifikasi rinci.</p>
                </div>
                <div class="glass-card service-card reveal">
                    <div class="service-icon"><i class="fas fa-code"></i></div>
                    <h3>Custom Website</h3>
                    <p>Solusi kustom dengan arsitektur web modern yang disesuaikan total dengan alur bisnis Anda.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Choose Us Section -->
    <section class="why-us" id="why-us">
        <div class="container">
            <div class="section-title reveal">
                <h2>Mengapa Pilih <span class="gradient-text">Kami?</span></h2>
                <p>Standar kualitas tinggi untuk memberikan hasil terbaik bagi perkembangan bisnis Anda.</p>
            </div>
            <div class="why-grid">
                <div class="glass-card why-card reveal">
                    <i class="fas fa-magic why-icon"></i>
                    <div class="why-info">
                        <h3>Premium Design</h3>
                        <p>Desain futuristik, estetis, dan modern mengikuti tren global terkini.</p>
                    </div>
                </div>
                <div class="glass-card why-card reveal">
                    <i class="fas fa-mobile-screen why-icon"></i>
                    <div class="why-info">
                        <h3>Mobile Friendly</h3>
                        <p>Tampilan responsif dan sempurna diakses dari Smartphone, Tablet, maupun PC.</p>
                    </div>
                </div>
                <div class="glass-card why-card reveal">
                    <i class="fas fa-tachometer-alt why-icon"></i>
                    <div class="why-info">
                        <h3>Fast Performance</h3>
                        <p>Kecepatan muat halaman ultra-cepat untuk pengalaman pengguna terbaik.</p>
                    </div>
                </div>
                <div class="glass-card why-card reveal">
                    <i class="fas fa-search why-icon"></i>
                    <div class="why-info">
                        <h3>SEO Ready</h3>
                        <p>Struktur website yang ramah mesin pencari Google agar lebih mudah ditemukan.</p>
                    </div>
                </div>
                <div class="glass-card why-card reveal">
                    <i class="fas fa-tags why-icon"></i>
                    <div class="why-info">
                        <h3>Affordable</h3>
                        <p>Harga kompetitif dan terjangkau dengan investasi kualitas terbaik.</p>
                    </div>
                </div>
                <div class="glass-card why-card reveal">
                    <i class="fas fa-comments why-icon"></i>
                    <div class="why-info">
                        <h3>Free Consultation</h3>
                        <p>Diskusi dan konsultasi kebutuhan website tanpa biaya tambahan.</p>
                    </div>
                </div>
                <div class="glass-card why-card reveal">
                    <i class="fas fa-headset why-icon"></i>
                    <div class="why-info">
                        <h3>After Sales Support</h3>
                        <p>Dukungan teknis dan pemeliharaan siap membantu setelah website meluncur.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Portfolio Section -->
    <section class="portfolio" id="portfolio">
        <div class="container">
            <div class="section-title reveal">
                <h2>Portofolio <span class="gradient-text">Terbaru</span></h2>
                <p>Beberapa contoh proyek pilihan dengan estetika tinggi dan performa optimal.</p>
            </div>
            <div class="portfolio-grid">
                <div class="glass-card portfolio-card reveal">
                    <div class="portfolio-img" style="background-image: linear-gradient(180deg, rgba(0,0,0,0.2), rgba(0,0,0,0.8)), url('https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=600&q=80');">
                        <div class="portfolio-overlay">
                            <span class="portfolio-tag">Company Profile</span>
                            <h3>CyberTech Agency</h3>
                        </div>
                    </div>
                </div>
                <div class="glass-card portfolio-card reveal">
                    <div class="portfolio-img" style="background-image: linear-gradient(180deg, rgba(0,0,0,0.2), rgba(0,0,0,0.8)), url('https://images.unsplash.com/photo-1556742049-0a67d57a2263?auto=format&fit=crop&w=600&q=80');">
                        <div class="portfolio-overlay">
                            <span class="portfolio-tag">E-Commerce</span>
                            <h3>Luxurious Sneaker Store</h3>
                        </div>
                    </div>
                </div>
                <div class="glass-card portfolio-card reveal">
                    <div class="portfolio-img" style="background-image: linear-gradient(180deg, rgba(0,0,0,0.2), rgba(0,0,0,0.8)), url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=600&q=80');">
                        <div class="portfolio-overlay">
                            <span class="portfolio-tag">Restaurant</span>
                            <h3>Neon Bistro & Bar</h3>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Process Section -->
    <section class="process" id="process">
        <div class="container">
            <div class="section-title reveal">
                <h2>Proses <span class="gradient-text">Pengerjaan</span></h2>
                <p>Langkah terstruktur untuk mewujudkan website impian Anda dengan cepat dan rapi.</p>
            </div>
            <div class="process-steps">
                <div class="glass-card step-card reveal">
                    <div class="step-num">1</div>
                    <h3>Consultation</h3>
                    <p>Diskusi kebutuhan, tujuan bisnis, dan ide konsep website.</p>
                </div>
                <div class="glass-card step-card reveal">
                    <div class="step-num">2</div>
                    <h3>Design</h3>
                    <p>Perancangan antarmuka visual (UI/UX) modern & futuristik.</p>
                </div>
                <div class="glass-card step-card reveal">
                    <div class="step-num">3</div>
                    <h3>Development</h3>
                    <p>Pengodingan & pembuatan struktur sistem website yang responsif.</p>
                </div>
                <div class="glass-card step-card reveal">
                    <div class="step-num">4</div>
                    <h3>Revision</h3>
                    <p>Penyesuaian dan penyempurnaan sesuai masukan Anda.</p>
                </div>
                <div class="glass-card step-card reveal">
                    <div class="step-num">5</div>
                    <h3>Launch</h3>
                    <p>Website siap meluncur dan diakses secara online oleh publik.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section class="testimonials" id="testimonials">
        <div class="container">
            <div class="section-title reveal">
                <h2>Apa Kata <span class="gradient-text">Klien Kami?</span></h2>
                <p>Kepuasan klien adalah prioritas utama dalam setiap proyek yang kami kerjakan.</p>
            </div>
            <div class="testimonial-grid">
                <div class="glass-card testi-card reveal">
                    <div class="testi-stars">
                        <i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i>
                    </div>
                    <p class="testi-text">"Tampilan website perusahaan kami jadi sangat keren dan futuristik. Penjualan produk meningkat drastis setelah pengerjaan oleh Muchlis Company Digital!"</p>
                    <div class="testi-author">
                        <div class="avatar">R</div>
                        <div class="author-info">
                            <h4>Rian Pratama</h4>
                            <p>CEO Tech Startup</p>
                        </div>
                    </div>
                </div>
                <div class="glass-card testi-card reveal">
                    <div class="testi-stars">
                        <i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i>
                    </div>
                    <p class="testi-text">"Proses pembuatan landing page sangat cepat dan hasilnya melebihi ekspektasi. Pelayanan konsultasinya ramah dan sangat membantu."</p>
                    <div class="testi-author">
                        <div class="avatar">S</div>
                        <div class="author-info">
                            <h4>Siti Rahma</h4>
                            <p>Owner Online Store</p>
                        </div>
                    </div>
                </div>
                <div class="glass-card testi-card reveal">
                    <div class="testi-stars">
                        <i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i><i class="fas fa-star"></i>
                    </div>
                    <p class="testi-text">"Sistem booking restoran di website baru kami berjalan lancar. Desainnya sangat modern dan pelanggan sangat menyukainya."</p>
                    <div class="testi-author">
                        <div class="avatar">B</div>
                        <div class="author-info">
                            <h4>Budi Santoso</h4>
                            <p>Culinary Business Owner</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section class="faq" id="faq">
        <div class="container">
            <div class="section-title reveal">
                <h2>Pertanyaan <span class="gradient-text">Umum (FAQ)</span></h2>
                <p>Informasi cepat mengenai layanan pembuatan website di Muchlis Company Digital.</p>
            </div>
            <div class="faq-list">
                <div class="glass-card faq-item reveal">
                    <div class="faq-question">
                        <span>Berapa lama proses pembuatan website?</span>
                        <i class="fas fa-chevron-down faq-icon"></i>
                    </div>
                    <div class="faq-answer">
                        Proses pengerjaan berkisar antara 3 hingga 7 hari kerja tergantung pada tingkat kompleksitas dan kelengkapan materi website Anda.
                    </div>
                </div>
                <div class="glass-card faq-item reveal">
                    <div class="faq-question">
                        <span>Apakah website sudah Mobile Friendly & SEO Ready?</span>
                        <i class="fas fa-chevron-down faq-icon"></i>
                    </div>
                    <div class="faq-answer">
                        Ya, seluruh website yang kami buat telah dioptimalkan agar responsif di layar ponsel/tablet dan dibekali dasar SEO agar mudah diindeks Google.
                    </div>
                </div>
                <div class="glass-card faq-item reveal">
                    <div class="faq-question">
                        <span>Apakah ada biaya tersembunyi?</span>
                        <i class="fas fa-chevron-down faq-icon"></i>
                    </div>
                    <div class="faq-answer">
                        Tidak ada. Semua harga dan fasilitas disampaikan secara transparan di awal kesepakatan.
                    </div>
                </div>
                <div class="glass-card faq-item reveal">
                    <div class="faq-question">
                        <span>Bagaimana jika ingin melakukan perubahan/revisi?</span>
                        <i class="fas fa-chevron-down faq-icon"></i>
                    </div>
                    <div class="faq-answer">
                        Kami menyediakan kuota revisi pada tahap pengerjaan serta layanan dukungan purna jual (after sales support) untuk membantu Anda.
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-brand">
                    <a href="#" class="logo">
                        <div class="logo-box">M</div>
                        MUCHLIS COMPANY DIGITAL
                    </a>
                    <p>Agensi pengembang website profesional dengan tampilan ultra-modern untuk membawa bisnis Anda ke level berikutnya.</p>
                    <div class="social-links">
                        <a href="https://www.instagram.com/muchlis_company_digital?igsh=MW1vNDY0cnBwZWYxZg%3D%3D&utm_source=qr" target="_blank" class="social-btn" title="Instagram">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="https://wa.me/6282298131413" target="_blank" class="social-btn" title="WhatsApp">
                            <i class="fab fa-whatsapp"></i>
                        </a>
                    </div>
                </div>
                <div class="footer-col">
                    <h4>Navigasi</h4>
                    <ul class="footer-links">
                        <li><a href="#hero">Beranda</a></li>
                        <li><a href="#services">Layanan</a></li>
                        <li><a href="#why-us">Keunggulan</a></li>
                        <li><a href="#portfolio">Portofolio</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Kontak</h4>
                    <ul class="footer-links">
                        <li><a href="https://wa.me/6282298131413" target="_blank"><i class="fab fa-whatsapp"></i> +62 822-9813-1413</a></li>
                        <li><a href="https://www.instagram.com/muchlis_company_digital?igsh=MW1vNDY0cnBwZWYxZg%3D%3D&utm_source=qr" target="_blank"><i class="fab fa-instagram"></i> @muchlis_company_digital</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                &copy; 2026 MUCHLIS COMPANY DIGITAL. All Rights Reserved.
            </div>
        </div>
    </footer>

    <!-- Floating WhatsApp Widget -->
    <a href="https://wa.me/6282298131413" target="_blank" class="floating-wa" title="Konsultasi via WhatsApp">
        <i class="fab fa-whatsapp"></i>
    </a>

    <!-- JavaScript Engine -->
    <script>
        /* --- 1. Particle Background System --- */
        const canvas = document.getElementById('particle-canvas');
        const ctx = canvas.getContext('2d');

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        resizeCanvas();
        window.addEventListener('resize', resizeCanvas);

        const particles = [];
        const particleCount = 50;

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 1;
                this.speedX = (Math.random() - 0.5) * 0.8;
                this.speedY = (Math.random() - 0.5) * 0.8;
                this.color = Math.random() > 0.5 ? '#00f0ff' : '#a855f7';
            }

            update() {
                this.x += this.speedX;
                this.y += this.speedY;

                if (this.x < 0 || this.x > canvas.width) this.speedX *= -1;
                if (this.y < 0 || this.y > canvas.height) this.speedY *= -1;
            }

            draw() {
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
            }
        }

        for (let i = 0; i < particleCount; i++) {
            particles.push(new Particle());
        }

        function animateParticles() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            for (let i = 0; i < particles.length; i++) {
                particles[i].update();
                particles[i].draw();

                for (let j = i + 1; j < particles.length; j++) {
                    const dx = particles[i].x - particles[j].x;
                    const dy = particles[i].y - particles[j].y;
                    const distance = Math.sqrt(dx * dx + dy * dy);

                    if (distance < 120) {
                        ctx.beginPath();
                        ctx.strokeStyle = `rgba(0, 240, 255, ${0.15 - distance / 800})`;
                        ctx.lineWidth = 0.5;
                        ctx.moveTo(particles[i].x, particles[i].y);
                        ctx.lineTo(particles[j].x, particles[j].y);
                        ctx.stroke();
                    }
                }
            }
            requestAnimationFrame(animateParticles);
        }
        animateParticles();

        /* --- 2. Sticky Navbar Effect --- */
        window.addEventListener('scroll', () => {
            const header = document.getElementById('header');
            if (window.scrollY > 50) {
                header.classList.add('scrolled');
            } else {
                header.classList.remove('scrolled');
            }
        });

        /* --- 3. Mobile Menu Toggle --- */
        function toggleMenu() {
            const navLinks = document.getElementById('navLinks');
            const menuIcon = document.getElementById('menuIcon');
            navLinks.classList.toggle('active');
            
            if (navLinks.classList.contains('active')) {
                menuIcon.classList.remove('fa-bars');
                menuIcon.classList.add('fa-xmark');
            } else {
                menuIcon.classList.remove('fa-xmark');
                menuIcon.classList.add('fa-bars');
            }
        }

        /* --- 4. FAQ Accordion Logic --- */
        const faqItems = document.querySelectorAll('.faq-item');
        faqItems.forEach(item => {
            item.addEventListener('click', () => {
                const isActive = item.classList.contains('active');
                faqItems.forEach(i => i.classList.remove('active'));
                if (!isActive) {
                    item.classList.add('active');
                }
            });
        });

        /* --- 5. Scroll Reveal Animation --- */
        const revealElements = document.querySelectorAll('.reveal');
        const revealOnScroll = () => {
            const windowHeight = window.innerHeight;
            revealElements.forEach(el => {
                const elementTop = el.getBoundingClientRect().top;
                if (elementTop < windowHeight - 80) {
                    el.classList.add('active');
                }
            });
        };

        window.addEventListener('scroll', revealOnScroll);
        window.addEventListener('load', revealOnScroll);
    </script>
</body>
</html>
