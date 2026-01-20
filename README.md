Leosuarez955.Gibhub.io
<!Doctype html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Control - Gestion Fiscal Inteligente</title>
    <script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
    <style>
        * {
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #e9ecef 0%, #f8f9fa 100%);
            color: #333;
            line-height: 1.6;
            overflow-x: hidden;
            position: relative;
        }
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
            box-shadow: 2px 2px 3px #999;
            z-index: 1000;
            animation: pulse 2s infinite;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            transition: all 0.3s ease;
        }
        .whatsapp-float:hover {
            background-color: #128C7E;
            transform: scale(1.1);
            box-shadow: 4px 4px 10px #999;
        }
        @keyframes pulse {
            0% { transform: scale(0.95); box-shadow: 2px 2px 3px #999; }
            70% { transform: scale(1); box-shadow: 4px 4px 10px #999; }
            100% { transform: scale(0.95); box-shadow: 2px 2px 3px #999; }
        }
        header {
            background: linear-gradient(135deg, rgba(37, 211, 102, 0.95), rgba(37, 211, 102, 0.8));
            color: white;
            padding: 2.5rem 1rem;
            text-align: center;
            box-shadow: 0 6px 25px rgba(37, 211, 102, 0.3);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        header h1 {
            margin: 0 0 0.5rem 0;
            font-size: clamp(2rem, 6vw, 3.5rem);
            text-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }
        section {
            padding: 4rem 2rem;
            text-align: center;
            background: rgba(255,255,255,0.95);
            margin: 2rem auto;
            border-radius: 25px;
            max-width: 900px;
            box-shadow: 0 12px 40px rgba(0,0,0,0.12);
            backdrop-filter: blur(10px);
        }
        h2 {
            color: #25D366;
            font-size: clamp(1.8rem, 5vw, 3rem);
            margin-bottom: 2rem;
            position: relative;
        }
        h2::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background: linear-gradient(90deg, #25D366, #128C7E);
            margin: 1rem auto 0;
            border-radius: 2px;
        }
        .service-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2.5rem;
        }
        .service-card {
            background: linear-gradient(135deg, rgba(255,255,255,0.9), rgba(233,236,239,0.8));
            border-radius: 20px;
            padding: 2.5rem 2rem;
            transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94);
            border: 3px solid transparent;
            position: relative;
            overflow: hidden;
        }
        .service-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background:
