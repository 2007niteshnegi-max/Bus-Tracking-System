# Bus-Tracking-System
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gray Bus - India's Premium Bus Booking Platform</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', 'Segoe UI', sans-serif;
        }

        body {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Header Styles */
        .header {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            padding: 18px 6%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.15);
            position: sticky;
            top: 0;
            z-index: 100;
            animation: slideDown 0.5s ease-out;
        }

        @keyframes slideDown {
            from { transform: translateY(-100%); }
            to { transform: translateY(0); }
        }

        .logo {
            font-size: 28px;
            font-weight: 800;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            font-size: 32px;
            color: #3498db;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        .logo span {
            color: #3498db;
            text-shadow: 0 2px 4px rgba(52, 152, 219, 0.3);
        }

        .nav-menu {
            display: flex;
            gap: 25px;
            align-items: center;
        }

        .nav-item {
            cursor: pointer;
            padding: 10px 18px;
            border-radius: 8px;
            transition: all 0.3s ease;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .nav-item:hover {
            background: rgba(52, 152, 219, 0.2);
            transform: translateY(-2px);
        }

        .nav-item.active {
            background: #3498db;
            color: white;
        }

        .login-btn {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s ease;
            box-shadow: 0 4px 10px rgba(52, 152, 219, 0.3);
        }

        .login-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(52, 152, 219, 0.4);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://img.freepik.com/free-photo/painting-mountain-lake-with-mountain-background_188544-9126.jpg?semt=ais_incoming&w=740&q=80');
            background-size: cover;
            background-position: center;
            min-height: 500px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            text-align: center;
            padding: 40px 20px;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(52, 152, 219, 0.1);
            animation: shimmer 3s infinite;
        }

        @keyframes shimmer {
            0% { background-position: -1000px 0; }
            100% { background-position: 1000px 0; }
        }

        .hero-content {
            max-width: 800px;
            z-index: 2;
            animation: fadeInUp 1s ease-out;
        }

        @keyframes fadeInUp {
            from { 
                opacity: 0;
                transform: translateY(30px);
            }
            to { 
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero h1 {
            font-size: 3.2rem;
            margin-bottom: 20px;
            font-weight: 700;
            text-shadow: 0 2px 10px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 40px;
            opacity: 0.9;
            line-height: 1.6;
        }

        .search-container {
            background: rgba(255, 255, 255, 0.95);
            padding: 30px;
            border-radius: 15px;
            width: 90%;
            max-width: 900px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            animation: scaleIn 0.8s ease-out;
        }

        @keyframes scaleIn {
            from { 
                opacity: 0;
                transform: scale(0.9);
            }
            to { 
                opacity: 1;
                transform: scale(1);
            }
        }

        .search-form {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            align-items: end;
        }

        .input-group {
            position: relative;
        }

        .input-group label {
            display: block;
            margin-bottom: 8px;
            color: #2c3e50;
            font-weight: 600;
            font-size: 14px;
        }

        .input-group input, .input-group select {
            width: 100%;
            padding: 15px;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            font-size: 16px;
            transition: all 0.3s ease;
            background: white;
        }

        .input-group input:focus, .input-group select:focus {
            border-color: #3498db;
            box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
            outline: none;
            transform: translateY(-2px);
        }

        .search-btn {
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            border: none;
            padding: 16px 30px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
            
        }

        .search-btn:hover {
            transform: translateY(-3px) scale(1.02);
            box-shadow: 0 8px 20px rgba(231, 76, 60, 0.4);
            
        }

        /* Features Section */
        .section {
            padding: 80px 6%;
            position: relative;
        }

        .section-title {
            text-align: center;
            color: #2c3e50;
            margin-bottom: 60px;
            font-size: 2.5rem;
            font-weight: 700;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background: linear-gradient(135deg, #3498db 0%, #e74c3c 100%);
            margin: 20px auto;
            border-radius: 2px;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 40px;
        }

        .feature-card {
            background: white;
            padding: 35px 25px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: all 0.4s ease;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .feature-card:hover {
            transform: translateY(-10px) scale(1.02);
            box-shadow: 0 20px 40px rgba(0,0,0,0.15);
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(135deg, #3498db 0%, #e74c3c 100%);
        }

        .feature-icon {
            font-size: 50px;
            color: #3498db;
            margin-bottom: 25px;
            display: inline-block;
            padding: 20px;
            border-radius: 50%;
            background: rgba(52, 152, 219, 0.1);
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% { transform: translateY(0); }
            40% { transform: translateY(-10px); }
            60% { transform: translateY(-5px); }
        }

        .feature-card h3 {
            color: #2c3e50;
            margin-bottom: 15px;
            font-size: 1.4rem;
        }

        .feature-card p {
            color: #7f8c8d;
            line-height: 1.6;
        }

        /* Popular Routes */
        .popular-routes {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
        }

        .routes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .route-card {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.1);
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .route-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.15);
        }

        .route-card h3 {
            color: #2c3e50;
            margin-bottom: 10px;
            font-size: 1.2rem;
        }

        .route-card p {
            color: #e74c3c;
            font-weight: 600;
            font-size: 1.1rem;
        }

        .route-card::after {
            content: '➔';
            position: absolute;
            right: 20px;
            top: 50%;
            transform: translateY(-50%);
            color: #3498db;
            font-size: 1.2rem;
            opacity: 0;
            transition: all 0.3s ease;
        }

        .route-card:hover::after {
            opacity: 1;
            right: 15px;
        }

        /* Bus Listing */
        .bus-results {
            background: white;
            border-radius: 20px;
            padding: 40px;
            margin: -40px 6% 40px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            position: relative;
            z-index: 5;
        }

        .bus-list {
            display: flex;
            flex-direction: column;
            gap: 25px;
        }

        .bus-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.08);
            display: flex;
            flex-wrap: wrap;
            gap: 25px;
            transition: all 0.3s ease;
            border: 2px solid transparent;
        }

        .bus-card:hover {
            border-color: #3498db;
            box-shadow: 0 12px 30px rgba(52, 152, 219, 0.15);
            transform: translateY(-3px);
        }

        .bus-image {
            flex: 0 0 180px;
            height: 120px;
            border-radius: 10px;
            overflow: hidden;
            position: relative;
        }

        .bus-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .bus-card:hover .bus-image img {
            transform: scale(1.05);
        }

        .bus-details {
            flex: 1;
            min-width: 300px;
        }

        .bus-details h3 {
            color: #2c3e50;
            margin-bottom: 15px;
            font-size: 1.3rem;
        }

        .bus-info {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-bottom: 15px;
            color: #7f8c8d;
        }

        .bus-info span {
            display: flex;
            align-items: center;
            gap: 5px;
            background: #f8f9fa;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.9rem;
        }

        .bus-seats {
            color: #27ae60 !important;
            font-weight: 600;
            background: rgba(39, 174, 96, 0.1) !important;
        }

        .bus-price {
            flex: 0 0 180px;
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 15px;
        }

        .bus-price h4 {
            color: #e74c3c;
            font-size: 1.8rem;
            font-weight: 700;
        }

        .bus-price p {
            color: #7f8c8d;
            font-size: 0.9rem;
        }

        .select-btn {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 4px 15px rgba(52, 152, 219, 0.3);
        }

        .select-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(52, 152, 219, 0.4);
        }

        /* Modal Styles */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
            justify-content: center;
            align-items: center;
            z-index: 1000;
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .modal-content {
            background: white;
            padding: 40px;
            border-radius: 20px;
            width: 90%;
            max-width: 450px;
            position: relative;
            animation: modalSlideIn 0.4s ease;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }

        @keyframes modalSlideIn {
            from { 
                opacity: 0;
                transform: translateY(-50px) scale(0.9);
            }
            to { 
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }

        .close-modal {
            position: absolute;
            top: 20px;
            right: 20px;
            font-size: 28px;
            cursor: pointer;
            color: #7f8c8d;
            transition: color 0.3s ease;
        }

        .close-modal:hover {
            color: #e74c3c;
        }

        .modal-tabs {
            display: flex;
            margin-bottom: 30px;
            border-bottom: 2px solid #e9ecef;
        }

        .tab {
            padding: 15px 25px;
            cursor: pointer;
            color: #7f8c8d;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
        }

        .tab.active {
            color: #3498db;
            font-weight: 600;
        }

        .tab.active::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            right: 0;
            height: 3px;
            background: #3498db;
            border-radius: 3px 3px 0 0;
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: #2c3e50;
            font-weight: 600;
            font-size: 14px;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 15px;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            font-size: 16px;
            transition: all 0.3s ease;
        }

        .form-group input:focus, .form-group select:focus {
            border-color: #3498db;
            box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
            outline: none;
        }

        .otp-btn {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s ease;
            width: 100%;
            box-shadow: 0 4px 15px rgba(52, 152, 219, 0.3);
        }

        .otp-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(52, 152, 219, 0.4);
        }

        /* Footer */
        .footer {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            color: white;
            padding: 60px 6% 30px;
            margin-top: 80px;
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-section h3 {
            margin-bottom: 25px;
            color: #3498db;
            font-size: 1.3rem;
            position: relative;
            display: inline-block;
        }

        .footer-section h3::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            width: 40px;
            height: 3px;
            background: #e74c3c;
            border-radius: 2px;
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 12px;
        }

        .footer-links a {
            color: #ecf0f1;
            text-decoration: none;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .footer-links a:hover {
            color: #3498db;
            transform: translateX(5px);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid #34495e;
            color: #bdc3c7;
            font-size: 0.9rem;
        }

        /* Responsive Design */
        @media (max-width: 1024px) {
            .hero h1 {
                font-size: 2.8rem;
            }
            
            .search-form {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media (max-width: 768px) {
            .header {
                padding: 15px 5%;
            }
            
            .nav-menu {
                display: none;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .search-form {
                grid-template-columns: 1fr;
            }
            
            .search-container {
                padding: 20px;
            }
            
            .section {
                padding: 60px 5%;
            }
            
            .section-title {
                font-size: 2rem;
                margin-bottom: 40px;
            }
            
            .bus-card {
                flex-direction: column;
            }
            
            .bus-price {
                text-align: left;
                flex-direction: row;
                justify-content: space-between;
                align-items: center;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 1.8rem;
            }
            
            .logo {
                font-size: 22px;
            }
            
            .feature-card {
                padding: 25px 15px;
            }
            
            .modal-content {
                padding: 25px;
            }
        }

        /* Utility Classes */
        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .fade-in {
            animation: fadeInUp 0.6s ease-out;
        }

        .slide-in-left {
            animation: slideInLeft 0.6s ease-out;
        }

        @keyframes slideInLeft {
            from { 
                opacity: 0;
                transform: translateX(-30px);
            }
            to { 
                opacity: 1;
                transform: translateX(0);
            }
        }

        .success-message {
            background: rgba(39, 174, 96, 0.1);
            color: #27ae60;
            padding: 15px;
            border-radius: 8px;
            margin: 15px 0;
            border-left: 4px solid #27ae60;
            animation: fadeIn 0.5s ease;
        }
    </style>
</head>
<body>
    <!-- Header Section -->
    <header class="header">
        <div class="logo">
            <i class="fas fa-bus logo-icon"></i>
            Gray<span>Bus</span>
        </div>
        <nav class="nav-menu">
            <div class="nav-item active"><i class="fas fa-home"></i> Home</div>
            <div class="nav-item "><i class="fas fa-info-circle"></i> About Us</div>
            <div class="nav-item"><i class="fas fa-history"></i> My Trackings</div>
            <div class="nav-item"><i class="fas fa-phone"></i> Help</div>
        </nav>
        <button class="login-btn" id="loginBtn"><i class="fas fa-user"></i> Login / Sign Up</button>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-content">
            <h1>India's Safest & Most Reliable Bus Tracking Platform</h1>
            <p>Travel with confidence - Track your bus online on GrayBus</p>
        </div>
        
        <div class="search-container">
            <div class="search-form">
                <div class="input-group">
                    <label for="from"><i class="fas fa-map-marker-alt"></i> From</label>
                    <input type="text" id="from" placeholder="Leaving from (e.g., Delhi)" autocomplete="off">
                </div>
                <div class="input-group">
                    <label for="to"><i class="fas fa-map-marker-alt"></i> To</label>
                    <input type="text" id="to" placeholder="Going to (e.g., Jaipur)" autocomplete="off">
                </div>
                <div class="input-group">
                    <label for="date"><i class="fas fa-calendar"></i> Date</label>
                    <input type="date" id="date">
                </div>
                <button class="search-btn" id="searchBtn">
                    <i class="fas fa-search"></i> Search Buses
                </button>
            </div>
        </div>
    </section>
    

    <!-- Features Section -->
    <section class="section features">
        <h2 class="section-title">Why Travel With GrayBus?</h2>
        <div class="features-grid">
            <div class="feature-card fade-in" style="animation-delay: 0.1s;">
                <div class="feature-icon"><i class="fas fa-bus"></i></div>
                <h3>Access At Your Location</h3>
                <p>Easy to access, 24/7 support at any place</p>
            </div>
            <div class="feature-card fade-in" style="animation-delay: 0.2s;">
                <div class="feature-icon"><i class="fas fa-shield-alt"></i></div>
                <h3>Safe Travel Guaranteed</h3>
                <p>Verified buses, trained drivers, and 24/7 support for your peace of mind</p>
            </div>
            <div class="feature-card fade-in" style="animation-delay: 0.3s;">
                <div class="feature-icon"><i class="fas fa-tag"></i></div>
                <h3>Genuine Information Assurance</h3>
                <p>Get the genuine information about buses </p>
            </div>
            <div class="feature-card fade-in" style="animation-delay: 0.4s;">
                <div class="feature-icon"><i class="fas fa-clock"></i></div>
                <h3>Save Time </h3>
                <p>Get rid of waiting for so long for the buses, manage your time</p>
            </div>
        </div>
    </section>

    <!-- Popular Routes Section -->
    <section class="section popular-routes">
        <h2 class="section-title">Popular Bus Routes</h2>
        <div class="routes-grid">
            <div class="route-card slide-in-left" style="animation-delay: 0.1s;" onclick="setRoute('Delhi', 'Jaipur')">
                <h3>Delhi → Jaipur</h3>
                <p>Departure Time: 02:15 Pm
                    Arrival Time: 07:45 Pm
                </p>
            </div>
            <div class="route-card slide-in-left" style="animation-delay: 0.2s;" onclick="setRoute('Mumbai', 'Pune')">
                <h3>Mumbai → Pune</h3>
                <p>Departure time: 12:40 Am
                    Arrival Time: 06:20 Am
                </p>
            </div>
            <div class="route-card slide-in-left" style="animation-delay: 0.3s;" onclick="setRoute('Bangalore', 'Chennai')">
                <h3>Bangalore → Chennai</h3>
                <p>Departure time: 10:30 Am
                    Arrival Time: 02:50 Pm</p>
            </div>
            <div class="route-card slide-in-left" style="animation-delay: 0.4s;" onclick="setRoute('Hyderabad', 'Bangalore')">
                <h3>Hyderabad → Bangalore</h3>
                <p>Departure time: 09:45 Am
                    Arrival Time: 03:20 Pm</p>
            </div>
        </div>
    </section>

    <!-- Bus Results Section (Initially hidden) -->
    <section class="bus-results" id="busResults" style="display: none;">
        <h2 class="section-title">Available Buses</h2>
        <div class="bus-list" id="busList">
            <!-- Bus cards will be added here by JavaScript -->
        </div>
    </section>

    <!-- Login Modal -->
    <div class="modal" id="loginModal">
        <div class="modal-content">
            <span class="close-modal" id="closeModal">&times;</span>
            <h2 style="color: #2c3e50; margin-bottom: 25px; text-align: center;">Welcome to GrayBus</h2>
            
            <div class="modal-tabs">
                <div class="tab active" data-tab="login"><i class="fas fa-sign-in-alt"></i> Login</div>
                <div class="tab" data-tab="signup"><i class="fas fa-user-plus"></i> Sign Up</div>
            </div>

            <!-- Login Tab -->
            <div class="tab-content active" id="loginTab">
                <div class="form-group">
                    <label for="loginType">Login Using</label>
                    <select id="loginType" onchange="toggleLoginMethod()">
                        <option value="phone">Phone Number</option>
                        <option value="email">Email</option>
                    </select>
                </div>
                
                <div class="form-group" id="phoneLogin">
                    <label for="loginPhone"><i class="fas fa-phone"></i> Phone Number</label>
                    <input type="tel" id="loginPhone" placeholder="Enter your 10-digit phone number">
                </div>
                
                <div class="form-group" id="emailLogin" style="display: none;">
                    <label for="loginEmail"><i class="fas fa-envelope"></i> Email</label>
                    <input type="email" id="loginEmail" placeholder="Enter your email address">
                </div>
                
                <div class="form-group otp-input" id="loginOtpGroup">
                    <label for="loginOtp"><i class="fas fa-key"></i> OTP</label>
                    <input type="text" id="loginOtp" placeholder="Enter 6-digit OTP">
                </div>
                
                <button class="otp-btn" id="loginOtpBtn" onclick="requestLoginOtp()">
                    <i class="fas fa-paper-plane"></i> Send OTP
                </button>
                <button class="otp-btn" id="loginVerifyBtn" style="display: none;" onclick="verifyLoginOtp()">
                    <i class="fas fa-check"></i> Verify OTP
                </button>
            </div>

            <!-- Signup Tab -->
            <div class="tab-content" id="signupTab">
                <div class="form-group">
                    <label for="signupName"><i class="fas fa-user"></i> Full Name</label>
                    <input type="text" id="signupName" placeholder="Enter your full name">
                </div>
                
                <div class="form-group">
                    <label for="signupType">Sign Up Using</label>
                    <select id="signupType" onchange="toggleSignupMethod()">
                        <option value="phone">Phone Number</option>
                        <option value="email">Email</option>
                    </select>
                </div>
                
                <div class="form-group" id="phoneSignup">
                    <label for="signupPhone"><i class="fas fa-phone"></i> Phone Number</label>
                    <input type="tel" id="signupPhone" placeholder="Enter your 10-digit phone number">
                </div>
                
                <div class="form-group" id="emailSignup" style="display: none;">
                    <label for="signupEmail"><i class="fas fa-envelope"></i> Email</label>
                    <input type="email" id="signupEmail" placeholder="Enter your email address">
                </div>
                
                <div class="form-group otp-input" id="signupOtpGroup">
                    <label for="signupOtp"><i class="fas fa-key"></i> OTP</label>
                    <input type="text" id="signupOtp" placeholder="Enter 6-digit OTP">
                </div>
                
                <button class="otp-btn" id="signupOtpBtn" onclick="requestSignupOtp()">
                    <i class="fas fa-paper-plane"></i> Send OTP
                </button>
                <button class="otp-btn" id="signupVerifyBtn" style="display: none;" onclick="verifySignupOtp()">
                    <i class="fas fa-check"></i> Verify OTP
                </button>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-grid">
            <div class="footer-section">
                <h3>About GrayBus</h3>
                <ul class="footer-links">
                    <li><a href="#"><i class="fas fa-info-circle"></i> About Us</a></li>
                    <li><a href="#"><i class="fas fa-briefcase"></i> Careers</a></li>
                    <li><a href="#"><i class="fas fa-phone"></i> Contact Us</a></li>

                </ul>
            </div>
            <div class="footer-section">
                <h3>Information</h3>
                <ul class="footer-links">
                    <li><a href="#"><i class="fas fa-file-contract"></i> Terms & Conditions</a></li>
                    <li><a href="#"><i class="fas fa-shield-alt"></i> Privacy Policy</a></li>
                    <li><a href="#"><i class="fas fa-question-circle"></i> FAQ</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Global Sites</h3>
                <ul class="footer-links">
                    <li><a href="#"><i class="fas fa-globe-asia"></i> India</a></li>
                    <li><a href="#"><i class="fas fa-globe-asia"></i> Singapore</a></li>
                    <li><a href="#"><i class="fas fa-globe-asia"></i> Malaysia</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Follow Us</h3>
                <ul class="footer-links">
                    
                    <li><a href="#"><i class="fab fa-instagram"></i> nitesh_negi0408  </a></li>
                    <li><a href="#"><i class="fab fa-instagram"></i> dakshhh_026  </a></li>
                    <li><a href="#"><i class="fab fa-instagram"></i> ansh_tiwari_777  </a></li>
                    <li><a href="#"><i class="fab fa-linkedin"></i> www.linkedin.com/in/daksh-saxena-a26b0b333 </a></li>
                    <li><a href="#"><i class="fab fa-linkedin"></i> www.linkedin.com/in/ansh-tiwari-68036432a </a></li>
                    <li><a href="#"><i class="fab fa-linkedin"></i> www.linkedin.com/in/nitesh-negi-8b4993374 </a></li>
                </ul>
            </div>
        </div>
        <div class="copyright">
            © 2025 GrayBus. All rights reserved. | Making travel safe and convenient for millions of Indians
        </div>
    </footer>

    <script>
        // Enhanced JavaScript with animations and clarity
        
        // Sample bus data
        const busData = [
            {
                id: 1,
                name: "Sharma Travels AC Sleeper (2+1)",
                from: "Delhi",
                to: "Jaipur",
                departure: "22:00",
                arrival: "05:00",
                duration: "7h",
                seats: 25,
                price: 599,
                type: "AC Sleeper",
                amenities: ["AC", "Charging Point", "Blanket", "Water Bottle",

🎨 **Generating images based on descriptions...**

✅ **Images generated successfully! Here's your updated content:**
