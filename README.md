<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sonu Communication | Best Mobile Shop</title>
    <style>
/* WhatsApp Button Design */
.whatsapp-float {
    position: fixed;
    width: 60px;
    height: 60px;
    bottom: 40px;
    right: 40px;
    background-color: #25d366;
    color: #FFF;
    border-radius: 50px;
    text-align: center;
    font-size: 30px;
    box-shadow: 2px 2px 10px rgba(0,0,0,0.2);
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s ease;
}

.whatsapp-float:hover {
    transform: scale(1.1); /* Mouse le jane par thoda bada hoga */
    box-shadow: 1.5px 1.5px 15px rgba(0,0,0,0.3);
}
        /* CSS Styles */
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 0; padding: 0; line-height: 1.6; color: #333; }
        header { background: #2c3e50; color: #fff; padding: 1rem 5%; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 1000; }
        .logo { font-size: 1.5rem; font-weight: bold; color: #f1c40f; }
        nav a { color: #fff; text-decoration: none; margin-left: 15px; font-weight: 500; }
        
        .hero { background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80'); 
                height: 400px; background-size: cover; background-position: center; color: white; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 0 20px; }
        .hero h1 { font-size: 3rem; margin-bottom: 10px; }
        .btn { background: #f1c40f; color: #2c3e50; padding: 10px 20px; text-decoration: none; border-radius: 5px; font-weight: bold; margin-top: 15px; }

        .services { padding: 50px 5%; text-align: center; background: #f4f4f4; }
        .services-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; margin-top: 30px; }
        .service-card { background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        .service-card i { font-size: 2rem; color: #3498db; }

        .contact { padding: 50px 5%; text-align: center; }
        footer { background: #2c3e50; color: white; text-align: center; padding: 20px; margin-top: 20px; }
        
        @media (max-width: 600px) { .hero h1 { font-size: 2rem; } nav { display: none; } }
    </style>
</head>
<body>

    <header>
        <div class="logo">Sonu Communication</div>
        <nav>
            <a href="#home">Home</a>
            <a href="#services">Services</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section class="hero" id="home">
        <h1>Welcome to Sonu Communication</h1>
        <p>Naye Mobile, Repairing aur Sabhi Accessories ke liye Sampark karein.</p>
        <a href="tel:7079767677" class="btn">Call Now </a>
    </section>

    <section class="services" id="services">
        <h2>Humari Services</h2>

		<div class="services-grid">
    <div class="service-card">
        
 	<img src="ph.png" alt="Mobile" width="250" height=auto;>
        <h3>📱 New Mobiles</h3>
        <p>Samsung, Vivo aur iPhone par bhari discount.</p>
    </div>

    <div class="service-card">
        <img src="Android.jpg" alt="Repair" width="200" height=auto;>
	<img src="ph.png" alt="Mobile" width="200" height=auto;>
        <h3>🛠️ Fast Repairing</h3>
        <p>Minto mein screen aur battery badlein.</p>
    </div>

    <div class="service-card">
        <img src="phone2.jpg" alt="Accessories" width="300" height=auto;>
        <h3>🎧 Accessories</h3>
        <p>Original chargers aur branded headphones.</p>
    </div>
<div class="services-grid">
    <div class="service-card">
        
 	<img src="ph.png" alt="Mobile" width="250" height=auto;>
        <h3>📱 New Mobiles</h3>
        <p>Samsung, Vivo aur iPhone par bhari discount.</p>
    </div>
<div class="services-grid">
    <div class="service-card">
        
 	<img src="ph.png" alt="Mobile" width="250" height=auto;>
        <h3>📱 New Mobiles</h3>
        <p>Samsung, Vivo aur iPhone par bhari discount.</p>
    </div>
</div>


        </div>
    </section>

    <section class="contact" id="contact">
        <h2>Humse Sampark Karein</h2>
        <p>📍 Teghra Congress office. Near Durga Astha Begusarai Bihar 851133, Aapka Shehar</p>
        <p>📞 Phone: +91 7079767677</p>
        <p>⏰ Time: 8:00 AM - 09:00 PM</p>
    </section>

    <footer>
        <p>&copy; 2019 Sonu Communication | Designed for Success</p>
    </footer>

<a href="https://wa.me/7079767677?text=Hello%20Sonu%20Communication" 
   class="whatsapp-float" 
   target="_blank">
   <img src="https://upload.wikimedia.org/wikipedia/commons/6/6b/WhatsApp.svg" alt="WhatsApp" width="60" height="60">
</a>
</body>
</html>
