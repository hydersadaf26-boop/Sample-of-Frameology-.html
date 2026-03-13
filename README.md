<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frameology10 - Premium Custom Frames</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: 'Inter', sans-serif; 
            line-height: 1.6; 
            color: #333; 
            overflow-x: hidden; 
        }
        .hero {
            height: 100vh;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }
        .hero::before {
            content: '';
            position: absolute;
            top: 0; left: 0; right: 0; bottom: 0;
            background-image: 
                radial-gradient(circle at 20% 80%, rgba(120,119,198,0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(255,119,198,0.3) 0%, transparent 50%),
                radial-gradient(circle at 40% 40%, rgba(120,219,255,0.3) 0%, transparent 50%);
            animation: float 20s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(1deg); }
        }
        .hero-content {
            position: relative; z-index: 2; max-width: 800px; padding: 0 20px;
            animation: fadeInUp 1.2s ease-out;
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(50px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem; font-weight: 700; margin-bottom: 1rem;
            background: linear-gradient(45deg, #ffd700, #ffed4e, #ffb347);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            background-clip: text; animation: glow 2s ease-in-out infinite alternate;
        }
        @keyframes glow {
            from { filter: drop-shadow(0 0 5px #ffd700); }
            to { filter: drop-shadow(0 0 20px #ffd700); }
        }
        .hero h1 {
            font-family: 'Playfair Display', serif; font-size: 4rem; margin-bottom: 1.5rem;
        }
        .hero p { font-size: 1.3rem; margin-bottom: 2rem; }
        .cta-button {
            display: inline-block;
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            color: #1a1a2e; padding: 18px 40px; font-size: 1.1rem;
            font-weight: 600; text-decoration: none; border-radius: 50px;
            transition: all 0.3s ease; box-shadow: 0 10px 30px rgba(255,215,0,0.4);
            position: relative; overflow: hidden;
        }
        .cta-button:hover {
            transform: translateY(-3px); box-shadow: 0 15px 40px rgba(255,215,0,0.6);
        }
        .cta-button::before {
            content: ''; position: absolute; top: 0; left: -100%;
            width: 100%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
            transition: left 0.5s;
        }
        .cta-button:hover::before { left: 100%; }
        
        /* Products */
        .products { padding: 120px 20px; max-width: 1400px; margin: 0 auto; }
        .section-title {
            text-align: center; font-family: 'Playfair Display', serif;
            font-size: 3rem; margin-bottom: 4rem;
            background: linear-gradient(45deg, #1a1a2e, #0f3460);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
        }
        .products-grid {
            display: grid; grid-template-columns: repeat(auto-fit, minmax
