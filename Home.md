Welcome to the chubaka wiki!
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>התקנת השחרה, מערכות סאונד ומולטימדיה לרכב</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #000000;
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(255, 107, 53, 0.15) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(255, 140, 66, 0.1) 0%, transparent 50%),
                linear-gradient(135deg, #000000 0%, #0a0a0a 50%, #000000 100%);
            color: #ffffff;
            line-height: 1.6;
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 60px 20px 40px;
            background: linear-gradient(180deg, rgba(255,255,255,0.05) 0%, transparent 100%);
        }

        h1 {
            font-size: 2.8em;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
            animation: fadeInDown 1s ease-out;
        }

        .tagline {
            font-size: 1.3em;
            color: #e0e0e0;
            margin-bottom: 40px;
            animation: fadeIn 1.5s ease-out;
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(135deg, #ff6b35 0%, #ff8c42 100%);
            color: white;
            padding: 18px 50px;
            font-size: 1.3em;
            font-weight: bold;
            text-decoration: none;
            border-radius: 50px;
            border: 3px solid #ffffff;
            box-shadow: 0 8px 20px rgba(255, 107, 53, 0.4);
            transition: all 0.3s ease;
            animation: pulse 2s infinite;
            margin: 20px 0;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 30px rgba(255, 107, 53, 0.6);
            background: linear-gradient(135deg, #ff8c42 0%, #ff6b35 100%);
        }

        .cta-button:active {
            transform: translateY(0);
        }

        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            padding: 40px 0;
        }

        .service-card {
            background: rgba(255, 255, 255, 0.05);
            border: 2px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 40px 30px;
            text-align: center;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-color: #ff6b35;
            box-shadow: 0 10px 30px rgba(255, 107, 53, 0.3);
            background: rgba(255, 255, 255, 0.08);
        }

        .service-icon {
            font-size: 3.5em;
            margin-bottom: 20px;
        }

        .service-card h3 {
            font-size: 1.8em;
            margin-bottom: 15px;
            color: #ff8c42;
        }

        .service-card p {
            color: #d0d0d0;
            font-size: 1.1em;
        }

        .features {
            margin: 60px 0;
            padding: 40px;
            background: rgba(255, 107, 53, 0.1);
            border-radius: 20px;
            border: 2px solid rgba(255, 107, 53, 0.3);
        }

        .features h2 {
            text-align: center;
            font-size: 2.5em;
            margin-bottom: 40px;
            color: #ff8c42;
        }

        .features ul {
            list-style: none;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .features li {
            padding: 15px 20px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 10px;
            border-right: 4px solid #ff6b35;
            font-size: 1.1em;
        }

        .features li:before {
            content: "✓ ";
            color: #ff6b35;
            font-weight: bold;
            font-size: 1.3em;
            margin-left: 10px;
        }

        footer {
            text-align: center;
            padding: 40px 20px;
            margin-top: 60px;
            border-top: 2px solid rgba(255, 255, 255, 0.1);
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        @keyframes pulse {
            0%, 100% {
                box-shadow: 0 8px 20px rgba(255, 107, 53, 0.4);
            }
            50% {
                box-shadow: 0 8px 30px rgba(255, 107, 53, 0.7);
            }
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2em;
            }

            .tagline {
                font-size: 1.1em;
            }

            .cta-button {
                padding: 15px 40px;
                font-size: 1.1em;
            }

            .service-card {
                padding: 30px 20px;
            }

            .features {
                padding: 30px 20px;
            }

            .features h2 {
                font-size: 2em;
            }
        }

        @media (max-width: 480px) {
            h1 {
                font-size: 1.6em;
            }

            .service-icon {
                font-size: 2.5em;
            }

            .service-card h3 {
                font-size: 1.5em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🚗 Car Sound - מומחים בהתאמה אישית לרכב</h1>
            <p class="tagline">השחרת חלונות מקצועית | מערכות סאונד ומולטימדיה | תפירת הגה | מצלמות דרך</p>
            <a href="tel:0537818897" class="cta-button">📞 התקשרו עכשיו: 053-7818897</a>
        </header>

        <section class="services">
            <div class="service-card">
                <div class="service-icon">🎬</div>
                <h3>השחרת חלונות</h3>
                <p>השחרה מקצועית לחלונות הרכב בטכנולוגיה מתקדמת. הגנה מקסימלית מפני קרינה ושמש, פרטיות מלאה ומראה אלגנטי.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">🔊</div>
                <h3>מערכות סאונד</h3>
                <p>מערכות שמע איכוותיות ברמה מקצועית. רמקולים, סאבוופרים, מגברים ומערכות קולנוע ברכב לחוויית האזנה מושלמת.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">📱</div>
                <h3>מולטימדיה חכמה</h3>
                <p>מסכי מולטימדיה חכמים עם חיבור לאנדרואיד ואפל, ניווט GPS, בלוטות', ומערכות בידור מתקדמות.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">🎯</div>
                <h3>תפירת הגה</h3>
                <p>תפירת הגה מקצועית בעור איכותי. שדרוג המראה והתחושה של ההגה עם מגוון צבעים וסגנונות לבחירה.</p>
            </div>

            <div class="service-card">
                <div class="service-icon">📹</div>
                <h3>מצלמות דרך</h3>
                <p>התקנת מצלמות דרך מתקדמות. תיעוד איכותי של הנסיעה, הגנה ובטיחות מקסימלית בכל מצב.</p>
            </div>
        </section>

        <section class="features">
            <h2>למה לבחור בנו?</h2>
            <ul>
                <li>ניסיון של שנים בתחום</li>
                <li>אחריות מלאה על כל העבודות</li>
                <li>שימוש בחומרים איכותיים בלבד</li>
                <li>מחירים הוגנים ותחרותיים</li>
                <li>שירות מקצועי ואדיב</li>
                <li>התאמה אישית לכל רכב</li>
                <li>עבודה מהירה ויעילה</li>
                <li>ייעוץ חינם ללא התחייבות</li>
            </ul>
        </section>

        <div style="text-align: center; margin: 40px 0;">
            <a href="https://wa.me/972537818897" class="cta-button">📱 שלח הודעה בוואטסאפ</a>
        </div>

        <footer>
            <p style="font-size: 1.2em; margin-bottom: 10px;">Car Sound - המומחים שלך לשדרוג הרכב</p>
            <p style="color: #a0a0a0;">📍 אגס 6 (צמוד לניו טסט) | 📞 053-7818897 | ⏰ א'-ה' 08:00-18:00 | ו' 08:00-13:00</p>
        </footer>
    </div>
</body>
</html>
