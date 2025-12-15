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

* { margin:0; padding:0; box-sizing:border-box; }
body { font-family:'Inter',sans-serif; color:var(--dark); background:var(--light); line-height:1.6; transition:var(--transition);}
a { text-decoration:none; color:inherit; }
.container { max-width:1200px; margin:0 auto; padding:0 20px; }

header { position:fixed; top:0;width:100%; background: rgba(255,255,255,0.9); backdrop-filter:blur(10px); border-bottom:1px solid rgba(0,0,0,0.05); z-index:1000; transition: var(--transition);}
.header-container { display:flex; justify-content:space-between; align-items:center; padding:20px 0; }
.logo { font-size:28px; font-weight:800; display:flex; align-items:center; }
.logo span { color: var(--primary); }
nav ul { display:flex; list-style:none; }
nav li { margin-left:40px; }
nav a:hover { color: var(--primary); }
.cta-button { background:var(--primary); color:#fff; padding:12px 28px; border-radius:50px; font-weight:600; font-size:16px; border:none; cursor:pointer; transition: var(--transition);}
.cta-button:hover { background:var(--primary-dark); transform:translateY(-2px); box-shadow:0 10px 20px rgba(10,132,255,0.2); }

.hero { padding:180px 0 120px; text-align:center; background: linear-gradient(135deg,#f5f7fa 0%,#f0f5ff 100%); }
.hero h1 { font-size:3.5rem; font-weight:800; margin-bottom:20px; line-height:1.1; }
.hero p { font-size:1.5rem; color: var(--gray); max-width:700px; margin:0 auto 40px; }

.section-title { text-align:center; margin-bottom:60px; }
.section-title h2 { font-size:2.5rem; font-weight:700; margin-bottom:15px; }
.section-title p { color: var(--gray); font-size:1.2rem; max-width:700px; margin:0 auto; }

.plans { padding:100px 0; }
.plans-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:30px; }
.plan-card { background:#fff; border-radius:20px; padding:40px 30px; text-align:center; box-shadow:0 10px 30px rgba(0,0,0,0.05); transition: var(--transition); border:1px solid rgba(0,0,0,0.05); }
.plan-card:hover { transform:translateY(-10px); box-shadow:0 20px 40px rgba(0,0,0,0.1);}
.plan-icon { width:70px; height:70px; background: rgba(10,132,255,0.1); border-radius:50%; display:flex; align-items:center; justify-content:center; margin:0 auto 25px; }
.plan-icon i { font-size:30px; color: var(--primary); }
.plan-card h3 { font-size:1.8rem; margin-bottom:15px; }
.plan-card .price { font-size:2.5rem; font-weight:700; margin:20px 0; color: var(--dark);}
.plan-card .price span { font-size:1rem; color: var(--gray); font-weight:400;}
.plan-features { list-style:none; margin:30px 0; text-align:left; }
.plan-features li { padding:10px 0; border-bottom:1px solid rgba(0,0,0,0.05); display:flex; align-items:center; }
.plan-features li i { color: var(--success); margin-right:10px; }

.why-us { padding:100px 0; background: var(--light); }
.why-content { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:50px; align-items:center; }
.why-text h2 { font-size:2.5rem; margin-bottom:20px; }
.why-text p { color: var(--gray); margin-bottom:30px; font-size:1.1rem; }
.benefits-list { list-style:none; }
.benefits-list li { display:flex; align-items:center; padding:15px 0; border-bottom:1px solid rgba(0,0,0,0.05);}
.benefits-list li i { color: var(--primary); margin-right:15px; font-size:20px; }
.why-image img { max-width:100%; border-radius:20px; box-shadow:0 20px 40px rgba(0,0,0,0.1);}

.social-media { padding:100px 0; }
.social-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:20px; }
.social-card { border-radius:15px; overflow:hidden; position:relative; height:300px; background:#f0f0f0; transition: var(--transition);}
.social-card:hover { transform:scale(1.03);}
.social-card img { width:100%; height:100%; object-fit:cover;}
.social-overlay { position:absolute; bottom:0; left:0; right:0; background: linear-gradient(transparent,rgba(0,0,0,0.8)); padding:30px 20px 20px; color:white;}
.social-overlay a { color:white; font-size:1.2rem; font-weight:600; display:flex; align-items:center;}
.social-overlay a i { margin-right:10px; font-size:1.5rem; }

.contact { padding:100px 0; background: var(--light); }
.contact-container { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:50px; }
.contact-info h3 { font-size:1.8rem; margin-bottom:20px;}
.contact-info p { color: var(--gray); margin-bottom:30px;}
.contact-details { list-style:none;}
.contact-details li { display:flex; align-items:center; margin-bottom:20px;}
.contact-details li i { color: var(--primary); margin-right:15px; font-size:20px; }
.contact-form { background:#fff; padding:40px; border-radius:20px; box-shadow:0 10px 30px rgba(0,0,0,0.05); }
.form-group { margin-bottom:25px;}
.form-group label { display:block; margin-bottom:8px; font-weight:500; }
.form-control { width:100%; padding:15px; border:1px solid var(--gray-light); border-radius:10px; font-family:'Inter'; font-size:16px; transition: var(--transition); }
.form-control:focus { outline:none; border-color: var(--primary); box-shadow:0 0 0 3px rgba(10,132,255,0.1); }
textarea.form-control { min-height:150px; resize:vertical; }

footer { background: var(--dark); color:#fff; padding:60px 0 30px; }
.footer-container { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:40px; margin-bottom:40px;}
.footer-logo { font-size:28px; font-weight:800; display:block; margin-bottom:20px; }
.footer-logo span { color: var(--primary);}
.footer-about p { color:#a1a1a6; margin-bottom:20px; }
.footer-links h4, .footer-social h4 { font-size:1.2rem; margin-bottom:25px;}
.footer-links ul { list-style:none;}
.footer-links li { margin-bottom:15px;}
.footer-links a { color:#a1a1a6; transition: var(--transition);}
.footer-links a:hover { color:white;}
.social-icons { display:flex; gap:20px;}
.social-icons a { display:flex; align-items:center; justify-content:center; width:45px; height:45px; border-radius:50%; background: rgba(255,255,255,0.1); color:white; font-size:20px; transition: var(--transition);}
.social-icons a:hover { background-color: var(--primary); transform:translateY(-3px);}
.copyright { text-align:center; padding-top:30px; border-top:1px solid rgba(255,255,255,0.1); color:#a1a1a6; font-size:0.9rem;}

/* Dark Mode */
.dark-mode { --dark:#f5f5f7; --light:#1d1d1f; --gray:#cfcfcf; --gray-light:#333; --primary:#0a84ff; --primary-dark:#0066cc; }
.dark-mode body { background-color: var(--light); color: var(--dark);}
.dark-mode header { background-color: rgba(30,30,30,0.9); border-bottom:1px solid rgba(255,255,255,0.1);}
.dark-mode .hero { background: linear-gradient(135deg,#2c2c2c 0%,#1d1d1f 100%);}
.dark-mode .plan-card, .dark-mode .contact-form, .dark-mode .why-us, .dark-mode .social-card { background-color: #2a2a2a; color: var(--dark); border:1px solid rgba(255,255,255,0.1);}
.dark-mode .plan-features li, .dark-mode .benefits-list li { border-bottom:1px solid rgba(255,255,255,0.1);}
.dark-mode footer { background-color:#121212;}
.dark-mode .footer-links a, .dark-mode .footer-about p, .dark-mode .copyright { color:#cfcfcf;}
.dark-mode .social-overlay { background: linear-gradient(transparent, rgba(0,0,0,0.6));}

/* Responsive */
@media (max-width:768px){.hero h1{font-size:2.5rem}.hero p{font-size:1.2rem}nav ul{display:none}}
</style>
</head>
<body>

<header>
<div class="container header-container">
<a href="#" class="logo"><i class="fas fa-dumbbell"></i>Tor<span>Lab</span></a>
<nav>
<ul>
<li><a href="#home">Home</a></li>
<li><a href="#plans">Plany</a></li>
<li><a href="#why-us">Dlaczego My</a></li>
<li><a href="#social">Social</a></li>
<li><a href="#contact">Kontakt</a></li>
</ul>
</nav>
<button id="darkModeToggle" class="cta-button"><i class="fas fa-moon"></i></button>
</div>
</header>

<!-- Hero -->
<section class="hero" id="home">
<div class="container">
<h1>Osiągnij cele treningowe z <span style="color: var(--primary)">TorLab</span></h1>
<p>Profesjonalne, spersonalizowane plany treningowe stworzone przez ekspertów.</p>
<a href="#plans" class="cta-button">Odkryj Plany</a>
</div>
</section>

<!-- Plany -->
<section class="plans" id="plans">
<div class="container">
<div class="section-title">
<h2>Nasze Plany</h2>
<p>Wybierz plan dostosowany do Twoich celów i potrzeb.</p>
</div>
<div class="plans-grid">
<div class="plan-card">
<div class="plan-icon"><i class="fas fa-running"></i></div>
<h3>Startowy</h3>
<div class="price">99 zł <span>/ miesiąc</span></div>
<ul class="plan-features">
<li><i class="fas fa-check"></i> 3 treningi tygodniowo</li>
<li><i class="fas fa-check"></i> Instrukcje video</li>
</ul>
<a href="#contact" class="cta-button">Wybierz</a>
</div>
<div class="plan-card" style="border:2px solid var(--primary);">
<div class="plan-icon"><i class="fas fa-fire"></i></div>
<h3>Zaawansowany</h3>
<div class="price">149 zł <span>/ miesiąc</span></div>
<ul class="plan-features">
<li><i class="fas fa-check"></i> 5 treningów tygodniowo</li>
<li><i class="fas fa-check"></i> Personalizacja planu</li>
</ul>
<a href="#contact" class="cta-button">Wybierz</a>
</div>
<div class="plan-card">
<div class="plan-icon"><i class="fas fa-trophy"></i></div>
<h3>Premium</h3>
<div class="price">249 zł <span>/ miesiąc</span></div>
<ul class="plan-features">
<li><i class="fas fa-check"></i> 6 treningów tygodniowo</li>
<li><i class="fas fa-check"></i> Pełna personalizacja</li>
</ul>
<a href="#contact" class="cta-button">Wybierz</a>
</div>
</div>
</div>
</section>

<!-- Dlaczego My -->
<section class="why-us" id="why-us">
<div class="container">
<div class="why-content">
<div class="why-text">
<h2>Dlaczego TorLab?</h2>
<p>Eksperci, którzy tworzą skuteczne plany treningowe i wsparcie w każdej chwili.</p>
<ul class="benefits-list">
<li><i class="fas fa-user-check"></i> Personalizacja planów</li>
<li><i class="fas fa-chart-line"></i> Monitorowanie postępów</li>
<li><i class="fas fa-users"></i> Wsparcie społeczności</li>
</ul>
<a href="#contact" class="cta-button">Dołącz Do Nas</a>
</div>
<div class="why-image">
<img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?auto=format&fit=crop&w=1470&q=80" alt="Trening">
</div>
</div>
</div>
</section>

<!-- Social Media -->
<section class="social-media" id="social">
<div class="container">
<div class="section-title">
<h2>Social Media</h2>
<p>Śledź nasze treningi i porady.</p>
</div>
<div class="social-grid">
<div class="social-card">
<img src="https://images.unsplash.com/photo-1611262588024-d12430b98920?q=80&w=1074&auto=format&fit=crop" alt="Instagram">
<div class="social-overlay"><a href="https://instagram.com" target="_blank"><i class="fab fa-instagram"></i> Instagram</a></div>
</div>
<div class="social-card">
<img src="https://images.unsplash.com/photo-1662947851950-2a8090a016d7?q=80&w=1228&auto=format&fit=crop" alt="Facebook">
<div class="social-overlay"><a href="https://facebook.com" target="_blank"><i class="fab fa-facebook-f"></i> Facebook</a></div>
</div>
<div class="social-card">
<img src="https://images.unsplash.com/photo-1611605698323-b1e99cfd37ea?auto=format&fit=crop&w=1374&q=80" alt="TikTok">
<div class="social-overlay"><a href="https://tiktok.com" target="_blank"><i class="fab fa-tiktok"></i> TikTok</a></div>
</div>
</div>
</div>
</section>

<!-- Kontakt -->
<section class="contact" id="contact">
<div class="container">
<div class="section-title">
<h2>Skontaktuj Się z Nami</h2>
<p>Masz pytania? Napisz do nas!</p>
</div>
<div class="contact-container">
<div class="contact-info">
<h3>Napisz wiadomość</h3>
<p>Odpowiemy na wszystkie pytania i pomożemy wybrać najlepszy plan.</p>
<ul class="contact-details">
<li><i class="fas fa-envelope"></i> torlab.biznes@gmail.com</li>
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
<label for="plan">Plan</label>
<select id="plan" class="form-control">
<option value="">Wybierz plan</option>
<option value="startowy">Startowy</option>
<option value="zaawansowany">Zaawansowany</option>
<option value="premium">Premium</option>
</select>
</div>
<div class="form-group">
<label for="message">Wiadomość</label>
<textarea id="message" class="form-control" required></textarea>
</div>
<button type="submit" class="cta-button">Wyślij</button>
</form>
</div>
</div>
</div>
</section>

<!-- Footer -->
<footer>
<div class="container footer-container">
<div>
<span class="footer-logo">Tor<span>Lab</span></span>
<p>Tworzymy skuteczne plany treningowe i wspieramy Cię w osiąganiu celów.</p>
</div>
<div class="footer-links">
<h4>Szybkie linki</h4>
<ul>
<li><a href="#home">Home</a></li>
<li><a href="#plans">Plany</a></li>
<li><a href="#why-us">Dlaczego My</a></li>
<li><a href="#social">Social</a></li>
<li><a href="#contact">Kontakt</a></li>
</ul>
</div>
<div class="footer-social">
<h4>Social Media</h4>
<div class="social-icons">
<a href="https://instagram.com" target="_blank"><i class="fab fa-instagram"></i></a>
<a href="https://facebook.com" target="_blank"><i class="fab fa-facebook-f"></i></a>
<a href="https://tiktok.com" target="_blank"><i class="fab fa-tiktok"></i></a>
<a href="https://youtube.com" target="_blank"><i class="fab fa-youtube"></i></a>
</div>
</div>
</div>
<div class="copyright">
<p>&copy; 2025 TorLab. Wszelkie prawa zastrzeżone.</p>
</div>
</footer>

<script src="https://cdn.jsdelivr.net/npm/emailjs-com@3/dist/email.min.js"></script>
<script>
emailjs.init("YOUR_USER_ID"); // podmień na swoje ID z EmailJS

// Dark Mode toggle
const toggle=document.getElementById('darkModeToggle');
const body=document.body;
if(localStorage.getItem('darkMode')==='true') body.classList.add('dark-mode');
toggle.addEventListener('click',()=>{
    body.classList.toggle('dark-mode');
    localStorage.setItem('darkMode', body.classList.contains('dark-mode'));
});

// Smooth scroll
document.querySelectorAll('a[href^="#"]').forEach(anchor=>{
    anchor.addEventListener('click', e=>{
        e.preventDefault();
        const target=document.querySelector(anchor.getAttribute('href'));
        if(target) window.scrollTo({top: target.offsetTop-80, behavior:'smooth'});
    });
});

// EmailJS form
document.getElementById('messageForm').addEventListener('submit', e=>{
    e.preventDefault();
    const templateParams={
        name: document.getElementById('name').value,
        email: document.getElementById('email').value,
        plan: document.getElementById('plan').value,
        message: document.getElementById('message').value
    };
    emailjs.send('YOUR_SERVICE_ID','YOUR_TEMPLATE_ID',templateParams)
    .then(()=>alert('Wiadomość wysłana!'), err=>alert('Błąd: '+err.text));
    e.target.reset();
});

// Sticky header shadow
window.addEventListener('scroll',()=>{ document.querySelector('header').style.boxShadow = window.scrollY>100?'0 5px 20px rgba(0,0,0,0.1)':'none'; });
</script>

</body>
</html>
