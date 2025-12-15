<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TorLab - Nowoczesne Plany Treningowe</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #0a84ff;
            --primary-dark: #0066cc;
            --secondary: #5856d6;
            --dark: #1d1d1f;
            --light: #f5f5f7;
            --gray: #86868b;
            --gray-light: #d2d2d7;
            --success: #34c759;
            --transition: all 0.3s ease;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            color: var(--dark);
            background-color: #fff;
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header */
        header {
            background-color: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }
        
        .logo {
            font-size: 28px;
            font-weight: 800;
            color: var(--dark);
            text-decoration: none;
            display: flex;
            align-items: center;
        }
        
        .logo span {
            color: var(--primary);
        }
        
        .logo i {
            margin-right: 8px;
            font-size: 24px;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav li {
            margin-left: 40px;
        }
        
        nav a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            font-size: 16px;
            transition: var(--transition);
        }
        
        nav a:hover {
            color: var(--primary);
        }
        
        .cta-button {
            background-color: var(--primary);
            color: white;
            padding: 12px 28px;
            border-radius: 50px;
            font-weight: 600;
            transition: var(--transition);
            border: none;
            cursor: pointer;
            font-size: 16px;
        }
        
        .cta-button:hover {
            background-color: var(--primary-dark);
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(10, 132, 255, 0.2);
        }
        
        /* Hero Section */
        .hero {
            padding: 180px 0 120px;
            background: linear-gradient(135deg, #f5f7fa 0%, #f0f5ff 100%);
            text-align: center;
        }
        
        .hero h1 {
            font-size: 3.5rem;
            font-weight: 800;
            margin-bottom: 20px;
            line-height: 1.1;
        }
        
        .hero p {
            font-size: 1.5rem;
            color: var(--gray);
            max-width: 700px;
            margin: 0 auto 40px;
        }
        
        /* Plans Section */
        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            font-weight: 700;
            margin-bottom: 15px;
        }
        
        .section-title p {
            color: var(--gray);
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto;
        }
        
        .plans {
            padding: 100px 0;
        }
        
        .plans-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .plan-card {
            background-color: white;
            border-radius: 20px;
            padding: 40px 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
            transition: var(--transition);
            text-align: center;
            border: 1px solid rgba(0, 0, 0, 0.05);
        }
        
        .plan-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        }
        
        .plan-icon {
            width: 70px;
            height: 70px;
            background-color: rgba(10, 132, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 25px;
        }
        
        .plan-icon i {
            font-size: 30px;
            color: var(--primary);
        }
        
        .plan-card h3 {
            font-size: 1.8rem;
            margin-bottom: 15px;
        }
        
        .plan-card .price {
            font-size: 2.5rem;
            font-weight: 700;
            margin: 20px 0;
            color: var(--dark);
        }
        
        .plan-card .price span {
            font-size: 1rem;
            color: var(--gray);
            font-weight: 400;
        }
        
        .plan-features {
            list-style: none;
            margin: 30px 0;
            text-align: left;
        }
        
        .plan-features li {
            padding: 10px 0;
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
            display: flex;
            align-items: center;
        }
        
        .plan-features li i {
            color: var(--success);
            margin-right: 10px;
        }
        
        /* Why Us Section */
        .why-us {
            padding: 100px 0;
            background-color: var(--light);
        }
        
        .why-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 50px;
            align-items: center;
        }
        
        .why-text h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }
        
        .why-text p {
            color: var(--gray);
            margin-bottom: 30px;
            font-size: 1.1rem;
        }
        
        .benefits-list {
            list-style: none;
        }
        
        .benefits-list li {
            padding: 15px 0;
            border-bottom: 1px solid rgba(0, 0, 0, 0.05);
            display: flex;
            align-items: center;
        }
        
        .benefits-list li i {
            color: var(--primary);
            margin-right: 15px;
            font-size: 20px;
        }
        
        .why-image {
            text-align: center;
        }
        
        .why-image img {
            max-width: 100%;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        }
        
        /* Social Media Section */
        .social-media {
            padding: 100px 0;
        }
        
        .social-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        
        .social-card {
            border-radius: 15px;
            overflow: hidden;
            position: relative;
            height: 300px;
            background-color: #f0f0f0;
            transition: var(--transition);
        }
        
        .social-card:hover {
            transform: scale(1.03);
        }
        
        .social-card img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .social-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
            padding: 30px 20px 20px;
            color: white;
        }
        
        .social-overlay a {
            color: white;
            text-decoration: none;
            font-size: 1.2rem;
            font-weight: 600;
            display: flex;
            align-items: center;
        }
        
        .social-overlay a i {
            margin-right: 10px;
            font-size: 1.5rem;
        }
        
        /* Contact Section */
        .contact {
            padding: 100px 0;
            background-color: var(--light);
        }
        
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 50px;
        }
        
        .contact-info h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
        }
        
        .contact-info p {
            color: var(--gray);
            margin-bottom: 30px;
        }
        
        .contact-details {
            list-style: none;
        }
        
        .contact-details li {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
        }
        
        .contact-details li i {
            color: var(--primary);
            margin-right: 15px;
            font-size: 20px;
        }
        
        .contact-form {
            background-color: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
        }
        
        .form-group {
            margin-bottom: 25px;
        }
        
        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
        }
        
        .form-control {
            width: 100%;
            padding: 15px;
            border: 1px solid var(--gray-light);
            border-radius: 10px;
            font-family: 'Inter', sans-serif;
            font-size: 16px;
            transition: var(--transition);
        }
        
        .form-control:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(10, 132, 255, 0.1);
        }
        
        textarea.form-control {
            min-height: 150px;
            resize: vertical;
        }
        
        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 60px 0 30px;
        }
        
        .footer-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }
        
        .footer-logo {
            font-size: 28px;
            font-weight: 800;
            margin-bottom: 20px;
            display: block;
            color: white;
            text-decoration: none;
        }
        
        .footer-logo span {
            color: var(--primary);
        }
        
        .footer-about p {
            color: #a1a1a6;
            margin-bottom: 20px;
        }
        
        .footer-links h4, .footer-social h4 {
            font-size: 1.2rem;
            margin-bottom: 25px;
        }
        
        .footer-links ul {
            list-style: none;
        }
        
        .footer-links li {
            margin-bottom: 15px;
        }
        
        .footer-links a {
            color: #a1a1a6;
            text-decoration: none;
            transition: var(--transition);
        }
        
        .footer-links a:hover {
            color: white;
        }
        
        .social-icons {
            display: flex;
            gap: 20px;
        }
        
        .social-icons a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 45px;
            height: 45px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            font-size: 20px;
            transition: var(--transition);
        }
        
        .social-icons a:hover {
            background-color: var(--primary);
            transform: translateY(-3px);
        }
        
        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #a1a1a6;
            font-size: 0.9rem;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero p {
                font-size: 1.2rem;
            }
            
            nav ul {
                display: none;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <a href="#" class="logo">
                <i class="fas fa-dumbbell"></i>Tor<span>Lab</span>
            </a>
            
            <nav>
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#plans">Plany</a></li>
                    <li><a href="#why-us">Dlaczego My</a></li>
                    <li><a href="#social">Social Media</a></li>
                    <li><a href="#contact">Kontakt</a></li>
                </ul>
            </nav>
            
            <a href="#plans" class="cta-button">Wybierz Plan</a>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <h1>Osiągnij swoje cele treningowe z <span style="color: var(--primary);">TorLab</span></h1>
            <p>Profesjonalne, spersonalizowane plany treningowe stworzone przez ekspertów. Przekształć swoje ciało i zdrowie z nami.</p>
            <a href="#plans" class="cta-button">Odkryj Plany</a>
        </div>
    </section>

    <!-- Plans Section -->
    <section class="plans" id="plans">
        <div class="container">
            <div class="section-title">
                <h2>Nasze Plany Treningowe</h2>
                <p>Wybierz plan dostosowany do Twoich celów i potrzeb. Każdy plan jest kompletny i prowadzi Cię krok po kroku.</p>
            </div>
            
            <div class="plans-grid">
                <div class="plan-card">
                    <div class="plan-icon">
                        <i class="fas fa-running"></i>
                    </div>
                    <h3>Plan Startowy</h3>
                    <p>Idealny dla początkujących, którzy chcą zacząć swoją przygodę z treningiem.</p>
                    <div class="price">99 zł <span>/ miesiąc</span></div>
                    <ul class="plan-features">
                        <li><i class="fas fa-check"></i> Podstawowy plan treningowy</li>
                        <li><i class="fas fa-check"></i> 3 treningi tygodniowo</li>
                        <li><i class="fas fa-check"></i> Instrukcje video</li>
                        <li><i class="fas fa-check"></i> Wsparcie mailowe</li>
                    </ul>
                    <a href="#contact" class="cta-button">Wybierz</a>
                </div>
                
                <div class="plan-card" style="border: 2px solid var(--primary);">
                    <div class="plan-icon">
                        <i class="fas fa-fire"></i>
                    </div>
                    <h3>Plan Zaawansowany</h3>
                    <p>Dla osób z doświadczeniem, które chcą przejść na wyższy poziom.</p>
                    <div class="price">149 zł <span>/ miesiąc</span></div>
                    <ul class="plan-features">
                        <li><i class="fas fa-check"></i> Zaawansowany plan treningowy</li>
                        <li><i class="fas fa-check"></i> 5 treningów tygodniowo</li>
                        <li><i class="fas fa-check"></i> Personalizacja planu</li>
                        <li><i class="fas fa-check"></i> Konsultacje online</li>
                        <li><i class="fas fa-check"></i> Plan żywieniowy</li>
                    </ul>
                    <a href="#contact" class="cta-button">Wybierz</a>
                </div>
                
                <div class="plan-card">
                    <div class="plan-icon">
                        <i class="fas fa-trophy"></i>
                    </div>
                    <h3>Plan Premium</h3>
                    <p>Kompleksowy plan dla osób, które chcą maksymalnych rezultatów.</p>
                    <div class="price">249 zł <span>/ miesiąc</span></div>
                    <ul class="plan-features">
                        <li><i class="fas fa-check"></i> Pełna personalizacja planu</li>
                        <li><i class="fas fa-check"></i> 6 treningów tygodniowo</li>
                        <li><i class="fas fa-check"></i> Codzienne wsparcie trenera</li>
                        <li><i class="fas fa-check"></i> Szczegółowy plan żywieniowy</li>
                        <li><i class="fas fa-check"></i> Analiza postępów co tydzień</li>
                        <li><i class="fas fa-check"></i> Dostęp do społeczności VIP</li>
                    </ul>
                    <a href="#contact" class="cta-button">Wybierz</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Us Section -->
    <section class="why-us" id="why-us">
        <div class="container">
            <div class="why-content">
                <div class="why-text">
                    <h2>Dlaczego TorLab?</h2>
                    <p>Jesteśmy zespołem ekspertów z wieloletnim doświadczeniem w tworzeniu skutecznych planów treningowych. Nasze podejście opiera się na najnowszych badaniach naukowych i praktyce.</p>
                    
                    <ul class="benefits-list">
                        <li><i class="fas fa-user-check"></i> Personalizacja każdego planu do Twoich potrzeb</li>
                        <li><i class="fas fa-chart-line"></i> Regularne monitorowanie postępów</li>
                        <li><i class="fas fa-users"></i> Wsparcie społeczności i ekspertów</li>
                        <li><i class="fas fa-mobile-alt"></i> Wygodna aplikacja do śledzenia treningów</li>
                        <li><i class="fas fa-heartbeat"></i> Holistyczne podejście do zdrowia i fitness</li>
                    </ul>
                    
                    <a href="#contact" class="cta-button">Dołącz Do Nas</a>
                </div>
                
                <div class="why-image">
                    <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Trener personalny pomagający klientowi">
                </div>
            </div>
        </div>
    </section>

    <!-- Social Media Section -->
    <section class="social-media" id="social">
        <div class="container">
            <div class="section-title">
                <h2>Śledź Nas w Mediach Społecznościowych</h2>
                <p>Zobacz nasze codzienne treningi, porady i motywację w social media.</p>
            </div>
            
            <div class="social-grid">
                <div class="social-card">
                    <img src="https://images.unsplash.com/photo-1611262588024-d12430b98920?q=80&w=1074&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" alt="Instagram">
                    <div class="social-overlay">
                        <a href="https://instagram.com" target="_blank"><i class="fab fa-instagram"></i> Instagram</a>
                    </div>
                </div>
                
                <div class="social-card">
                    <img src="https://images.unsplash.com/photo-1662947851950-2a8090a016d7?q=80&w=1228&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" alt="Facebook">
                    <div class="social-overlay">
                        <a href="https://facebook.com" target="_blank"><i class="fab fa-facebook"></i> Facebook</a>
                    </div>
                </div>
                
                <div class="social-card">
                    <img src="https://images.unsplash.com/photo-1611605698323-b1e99cfd37ea?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1374&q=80" alt="TikTok">
                    <div class="social-overlay">
                        <a href="https://tiktok.com" target="_blank"><i class="fab fa-tiktok"></i> TikTok</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-title">
                <h2>Skontaktuj Się z Nami</h2>
                <p>Masz pytania? Chcesz rozpocząć swoją transformację? Napisz do nas!</p>
            </div>
            
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Napisz wiadomość</h3>
                    <p>Odpowiemy na wszystkie Twoje pytania i pomożemy wybrać najlepszy plan dla Ciebie.</p>
                    
                    <ul class="contact-details">
                        <li><i class="fas fa-envelope"></i> trainsmart.biznes@gmail.com</li>
                        <li><i class="fas fa-phone"></i> +48 123 456 789</li>
                        <li><i class="fas fa-map-marker-alt"></i> Warszawa, Polska</li>
                    </ul>
                    
                    <div class="social-icons">
                        <a href="https://instagram.com" target="_blank"><i class="fab fa-instagram"></i></a>
                        <a href="https://facebook.com" target="_blank"><i class="fab fa-facebook-f"></i></a>
                        <a href="https://tiktok.com" target="_blank"><i class="fab fa-tiktok"></i></a>
                        <a href="https://youtube.com" target="_blank"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                
                <div class="contact-form">
                    <form id="messageForm">
                        <div class="form-group">
                            <label for="name">Imię i Nazwisko</label>
                            <input type="text" id="name" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="plan">Interesujący Cię Plan</label>
                            <select id="plan" class="form-control">
                                <option value="">Wybierz plan</option>
                                <option value="startowy">Plan Startowy</option>
                                <option value="zaawansowany">Plan Zaawansowany</option>
                                <option value="premium">Plan Premium</option>
                            </select>
                        </div>
                        
                        <div class="form-group">
                            <label for="message">Wiadomość</label>
                            <textarea id="message" class="form-control" required></textarea>
                        </div>
                        
                        <button type="submit" class="cta-button" style="width: 100%;">Wyślij Wiadomość</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-container">
                <div class="footer-about">
                    <a href="#" class="footer-logo">Tor<span>Lab</span></a>
                    <p>TorLab to nowoczesna platforma oferująca spersonalizowane plany treningowe stworzone przez ekspertów. Pomagamy naszym klientom osiągać ich cele fitness w skuteczny i bezpieczny sposób.</p>
                </div>
                
                <div class="footer-links">
                    <h4>Szybkie Linki</h4>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#plans">Plany Treningowe</a></li>
                        <li><a href="#why-us">Dlaczego My</a></li>
                        <li><a href="#social">Social Media</a></li>
                        <li><a href="#contact">Kontakt</a></li>
                    </ul>
                </div>
                
                <div class="footer-social">
                    <h4>Śledź Nas</h4>
                    <div class="social-icons">
                        <a href="https://instagram.com" target="_blank"><i class="fab fa-instagram"></i></a>
                        <a href="https://facebook.com" target="_blank"><i class="fab fa-facebook-f"></i></a>
                        <a href="https://tiktok.com" target="_blank"><i class="fab fa-tiktok"></i></a>
                        <a href="https://youtube.com" target="_blank"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 TorLab. Wszelkie prawa zastrzeżone.</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Form submission handling
        document.getElementById('messageForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const plan = document.getElementById('plan').value;
            const message = document.getElementById('message').value;
            
            // Here you would typically send the form data to a server
            // For demo purposes, we'll just show an alert
            alert(`Dziękujemy ${name}! Twoja wiadomość została wysłana. Odezwiemy się na adres ${email} w ciągu 24 godzin.`);
            
            // Reset form
            this.reset();
        });
        
        // Sticky header effect
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.boxShadow = '0 5px 20px rgba(0, 0, 0, 0.1)';
            } else {
                header.style.boxShadow = 'none';
            }
        });
    </script>
</body>
</html>
