<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Monarch IP Sorgu</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&family=Orbitron:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    * { 
      box-sizing: border-box; 
      margin: 0; 
      padding: 0; 
    }
    
    body {
      font-family: 'Montserrat', sans-serif;
      background: linear-gradient(135deg, #0c0c0c, #1a001a, #330000);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      color: #e6e6e6;
      overflow-x: hidden;
    }
    
    /* Header Styles */
    header {
      background: rgba(20, 0, 0, 0.95);
      padding: 20px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
      border-bottom: 1px solid #ff2a2a;
      position: relative;
    }
    
    header::after {
      content: '';
      position: absolute;
      bottom: -5px;
      left: 0;
      width: 100%;
      height: 3px;
      background: linear-gradient(90deg, #ff2a2a, #8b0000, #ff2a2a);
    }
    
    .logo-container {
      display: flex;
      align-items: center;
      gap: 15px;
    }
    
    .logo {
      font-family: 'Orbitron', sans-serif;
      font-size: 32px;
      font-weight: 700;
      color: #ff2a2a;
      text-shadow: 0 0 10px rgba(255, 42, 42, 0.7);
      letter-spacing: 2px;
    }
    
    .logo-sub {
      font-size: 14px;
      color: #ccc;
      margin-top: -5px;
      letter-spacing: 3px;
    }
    
    .telegram-btn {
      background: linear-gradient(135deg, #ff2a2a, #8b0000);
      color: white;
      padding: 12px 25px;
      border-radius: 5px;
      text-decoration: none;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: all 0.3s ease;
      box-shadow: 0 4px 10px rgba(255, 42, 42, 0.3);
    }
    
    .telegram-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 15px rgba(255, 42, 42, 0.5);
    }
    
    /* Founders Button */
    .founders-btn {
      background: linear-gradient(135deg, #ff2a2a, #8b0000);
      color: white;
      padding: 12px 20px;
      border-radius: 5px;
      text-decoration: none;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 8px;
      transition: all 0.3s ease;
      box-shadow: 0 4px 10px rgba(255, 42, 42, 0.3);
      cursor: pointer;
      border: none;
      font-family: 'Montserrat', sans-serif;
      font-size: 16px;
    }
    
    .founders-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 15px rgba(255, 42, 42, 0.5);
    }
    
    /* Founders Section */
    .founders-section {
      padding: 30px 20px;
      text-align: center;
      background: rgba(0, 0, 0, 0.5);
      border-bottom: 1px solid rgba(255, 42, 42, 0.3);
      display: none;
    }
    
    .founders-section.active {
      display: block;
      animation: fadeIn 0.5s ease;
    }
    
    .founders-title {
      font-family: 'Orbitron', sans-serif;
      color: #ff2a2a;
      margin-bottom: 30px;
      font-size: 28px;
      text-shadow: 0 0 10px rgba(255, 42, 42, 0.5);
    }
    
    .founders-container {
      display: flex;
      justify-content: center;
      gap: 50px;
      flex-wrap: wrap;
    }
    
    .founder-card {
      background: rgba(30, 0, 0, 0.8);
      border-radius: 15px;
      padding: 25px;
      width: 280px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
      border: 1px solid rgba(255, 42, 42, 0.3);
      transition: all 0.3s ease;
    }
    
    .founder-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 15px 30px rgba(255, 42, 42, 0.4);
    }
    
    .founder-img-frame {
      width: 150px;
      height: 150px;
      margin: 0 auto 20px;
      border: 3px solid #ff2a2a;
      border-radius: 50%;
      padding: 8px;
      box-shadow: 0 0 15px rgba(255, 42, 42, 0.5);
      position: relative;
      overflow: hidden;
    }
    
    .founder-img {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: linear-gradient(45deg, #1a001a, #330000);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #ff2a2a;
      font-size: 40px;
    }
    
    .founder-name {
      font-family: 'Orbitron', sans-serif;
      color: #ff2a2a;
      margin: 15px 0 10px;
      font-size: 20px;
      text-shadow: 0 0 5px rgba(255, 42, 42, 0.5);
    }
    
    .founder-role {
      color: #ccc;
      font-size: 14px;
      margin-bottom: 15px;
    }
    
    .instagram-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: linear-gradient(45deg, #405DE6, #5851DB, #833AB4, #C13584, #E1306C, #FD1D1D);
      color: white;
      padding: 8px 15px;
      border-radius: 5px;
      text-decoration: none;
      font-weight: 500;
      transition: all 0.3s ease;
    }
    
    .instagram-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 5px 15px rgba(225, 48, 108, 0.4);
    }
    
    /* Navigation */
    nav {
      margin: 30px auto 0;
      width: 90%;
      max-width: 600px;
      background: rgba(30, 0, 0, 0.8);
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.4);
      border: 1px solid rgba(255, 42, 42, 0.3);
    }
    
    nav ul {
      display: flex;
      list-style: none;
    }
    
    nav li { 
      flex: 1; 
    }
    
    nav button {
      width: 100%;
      padding: 18px;
      background: none;
      border: none;
      font-size: 16px;
      font-weight: 600;
      transition: all 0.3s ease;
      cursor: pointer;
      color: #aaa;
      font-family: 'Montserrat', sans-serif;
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    
    nav button.active, nav button:hover {
      background: linear-gradient(135deg, #ff2a2a, #8b0000);
      color: #fff;
    }
    
    /* Main Content */
    .card-container {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 40px 20px;
    }
    
    .card {
      background: rgba(30, 0, 0, 0.9);
      width: 100%;
      max-width: 700px;
      border-radius: 15px;
      padding: 30px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.6);
      animation: fadeIn 0.5s ease;
      border: 1px solid rgba(255, 42, 42, 0.3);
      position: relative;
      overflow: hidden;
    }
    
    .card::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 5px;
      background: linear-gradient(90deg, #ff2a2a, #8b0000, #ff2a2a);
    }
    
    .card h2 {
      text-align: center;
      margin-bottom: 25px;
      font-size: 26px;
      color: #ff2a2a;
      font-family: 'Orbitron', sans-serif;
      text-transform: uppercase;
      letter-spacing: 1px;
      text-shadow: 0 0 10px rgba(255, 42, 42, 0.5);
    }
    
    .card p {
      line-height: 1.6;
      font-size: 16px;
      margin-bottom: 15px;
      color: #ccc;
    }
    
    .info-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 15px;
      margin-top: 20px;
    }
    
    .info-item {
      background: rgba(50, 0, 0, 0.5);
      padding: 15px;
      border-radius: 8px;
      border-left: 3px solid #ff2a2a;
    }
    
    .info-item strong {
      color: #ff2a2a;
      display: block;
      margin-bottom: 5px;
      font-size: 14px;
    }
    
    .info-item span {
      color: #fff;
      font-size: 16px;
      word-break: break-all;
    }
    
    /* Buttons */
    .button {
      display: inline-block;
      padding: 12px 25px;
      background: linear-gradient(135deg, #ff2a2a, #8b0000);
      color: #fff;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
      font-weight: 600;
      transition: all 0.3s ease;
      text-transform: uppercase;
      letter-spacing: 1px;
      box-shadow: 0 4px 10px rgba(255, 42, 42, 0.3);
    }
    
    .button:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 15px rgba(255, 42, 42, 0.5);
    }
    
    .button:active {
      transform: translateY(0);
    }
    
    /* Form Elements */
    .form-group { 
      margin-bottom: 25px; 
    }
    
    .form-group label {
      display: block;
      margin-bottom: 10px;
      font-weight: 600;
      color: #ff2a2a;
      text-transform: uppercase;
      letter-spacing: 1px;
    }
    
    .form-group input[type="text"] {
      width: 100%;
      padding: 15px;
      font-size: 16px;
      background: rgba(40, 0, 0, 0.8);
      border: 1px solid #333;
      border-radius: 5px;
      color: #fff;
      transition: all 0.3s ease;
    }
    
    .form-group input[type="text"]:focus {
      outline: none;
      border-color: #ff2a2a;
      box-shadow: 0 0 10px rgba(255, 42, 42, 0.3);
    }
    
    /* Animations */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px) scale(0.95); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    
    @keyframes pulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.05); }
      100% { transform: scale(1); }
    }
    
    .pulse {
      animation: pulse 2s infinite;
    }
    
    /* Footer */
    footer {
      text-align: center;
      padding: 20px;
      background: rgba(20, 0, 0, 0.9);
      margin-top: auto;
      border-top: 1px solid rgba(255, 42, 42, 0.3);
    }
    
    footer p {
      color: #888;
      font-size: 14px;
    }
    
    /* Responsive */
    @media (max-width: 768px) {
      header {
        flex-direction: column;
        gap: 15px;
        text-align: center;
        padding: 15px;
      }
      
      .logo {
        font-size: 28px;
      }
      
      .founders-container {
        gap: 30px;
      }
      
      nav button {
        padding: 14px;
        font-size: 14px;
      }
      
      .card {
        padding: 20px;
      }
      
      .info-grid {
        grid-template-columns: 1fr;
      }
    }
    
    /* Hacking Animation */
    .hacking-animation {
      height: 3px;
      background: linear-gradient(90deg, #ff2a2a, #8b0000, #ff2a2a);
      background-size: 200% 100%;
      animation: loading 1.5s infinite linear;
      border-radius: 3px;
      margin: 15px 0;
      display: none;
    }
    
    @keyframes loading {
      0% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    
    /* Crown Icon */
    .crown-icon {
      display: inline-block;
      margin-right: 10px;
      font-size: 24px;
    }
    
    .founder-photo {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
    }
  </style>
</head>
<body>
  <header>
    <div class="logo-container">
      <div>
        <div class="logo"><i class="fas fa-crown crown-icon"></i> MONARCH IP SORGU</div>
        <div class="logo-sub">PREMIUM CYBER SECURITY</div>
      </div>
    </div>
    <div style="display: flex; gap: 15px; align-items: center;">
      <button class="founders-btn" id="founders-toggle">
        <i class="fas fa-crown"></i> Kurucular
      </button>
      <a href="https://t.me/allahniz" target="_blank" class="telegram-btn">
        <i class="fab fa-telegram"></i> Telegram
      </a>
    </div>
  </header>
  
  <!-- Founders Section -->
  <section class="founders-section" id="founders-section">
    <h2 class="founders-title">KURUCULAR</h2>
    <div class="founders-container">
      <div class="founder-card">
        <div class="founder-img-frame">
          <img src="https://i.imgur.com/1daRbUW.jpeg" alt="JAST KARAESKI" class="founder-photo">
        </div>
        <h3 class="founder-name">JAST KARAESKI</h3>
        <p class="founder-role">Kurucu & Güvenlik Uzmanı</p>
        <a href="https://www.instagram.com/jj4st3r?igsh=YWZjZDdrMXVxZHdy" target="_blank" class="instagram-btn">
          <i class="fab fa-instagram"></i> Instagram
        </a>
      </div>
      
      <div class="founder-card">
        <div class="founder-img-frame">
          <img src="https://i.imgur.com/1daRbUW.jpeg" alt="DARBE" class="founder-photo">
        </div>
        <h3 class="founder-name">DARBE</h3>
        <p class="founder-role">Kurucu & Teknik Direktör</p>
        <a href="https://www.instagram.com/tpnrv?igsh=YWZjZDdrMXVxZHdy" target="_blank" class="instagram-btn">
          <i class="fab fa-instagram"></i> Instagram
        </a>
      </div>
    </div>
  </section>
  
  <nav>
    <ul>
      <li><button id="tab-own" class="active">Kendi IP'm</button></li>
      <li><button id="tab-input">IP Sorgula</button></li>
    </ul>
  </nav>
  
  <div class="card-container">
    <!-- Kendi IP Kartı -->
    <div class="card" id="card-own">
      <h2><i class="fas fa-location-dot"></i> KENDİ IP BİLGİLERİM</h2>
      <div class="hacking-animation" id="own-ip-loading"></div>
      <div id="own-ip-info">
        <p>IP bilgileriniz getiriliyor, lütfen bekleyin...</p>
      </div>
      <div style="text-align: center; margin-top: 20px;">
        <button class="button" id="own-ip-btn"><i class="fas fa-sync-alt"></i> YENİLE</button>
      </div>
    </div>
    
    <!-- IP Sorgulama Kartı -->
    <div class="card" id="card-input" style="display: none;">
      <h2><i class="fas fa-search"></i> IP ADRESİ SORGULAMA</h2>
      <div class="form-group">
        <label for="ip-input">Hedef IP Adresi:</label>
        <input type="text" id="ip-input" placeholder="Örn: 8.8.8.8">
      </div>
      <div style="text-align: center;">
        <button class="button" id="query-ip-btn"><i class="fas fa-bullseye"></i> SORGULA</button>
      </div>
      <div class="hacking-animation" id="query-ip-loading"></div>
      <div id="ip-info" style="margin-top: 20px;"></div>
    </div>
  </div>
  
  <footer>
    <p>© 2023 Monarch IP Sorgu | Tüm hakları saklıdır</p>
  </footer>

  <script>
    // Kurucular bölümünü açıp kapama
    const foundersToggle = document.getElementById('founders-toggle');
    const foundersSection = document.getElementById('founders-section');
    
    foundersToggle.addEventListener('click', () => {
      foundersSection.classList.toggle('active');
    });
    
    // Tab işlemleri
    const tabOwn = document.getElementById('tab-own');
    const tabInput = document.getElementById('tab-input');
    const cardOwn = document.getElementById('card-own');
    const cardInput = document.getElementById('card-input');
    
    tabOwn.addEventListener('click', () => {
      setActiveTab(tabOwn, cardOwn);
    });
    
    tabInput.addEventListener('click', () => {
      setActiveTab(tabInput, cardInput);
    });
    
    function setActiveTab(tab, card) {
      // Tüm tabları ve kartları sıfırla
      [tabOwn, tabInput].forEach(t => t.classList.remove('active'));
      [cardOwn, cardInput].forEach(c => c.style.display = 'none');
      
      // Aktif tab ve kartı ayarla
      tab.classList.add('active');
      card.style.display = 'block';
      card.style.animation = 'none';
      setTimeout(() => {
        card.style.animation = 'fadeIn 0.5s ease';
      }, 10);
    }
    
    // IP bilgilerini getirme fonksiyonu
    function fetchIPInfo(url, targetElementId, loadingElementId = null) {
      const target = document.getElementById(targetElementId);
      
      if (loadingElementId) {
        document.getElementById(loadingElementId).style.display = 'block';
      }
      
      target.innerHTML = "<p>Bilgiler getiriliyor, lütfen bekleyin...</p>";
      
      fetch(url)
        .then(response => response.json())
        .then(data => {
          if (loadingElementId) {
            document.getElementById(loadingElementId).style.display = 'none';
          }
          
          let html = `
            <div class="info-grid">
              <div class="info-item">
                <strong>IP ADRESİ</strong>
                <span>${data.ip}</span>
              </div>
              <div class="info-item">
                <strong>ŞEHİR</strong>
                <span>${data.city}</span>
              </div>
              <div class="info-item">
                <strong>BÖLGE</strong>
                <span>${data.region}</span>
              </div>
              <div class="info-item">
                <strong>ÜLKE</strong>
                <span>${data.country}</span>
              </div>
              <div class="info-item">
                <strong>KONUM</strong>
                <span>${data.loc}</span>
              </div>
              <div class="info-item">
                <strong>SAĞLAYICI</strong>
                <span>${data.org || 'Bilinmiyor'}</span>
              </div>
            </div>
            <p style="text-align: center; margin-top: 20px;">
              <strong>TELEGRAM:</strong> @Allahniz | @T4nri
            </p>
          `;
          
          const coords = data.loc ? data.loc.split(",") : [];
          if(coords.length === 2) {
            const lat = coords[0].trim();
            const lon = coords[1].trim();
            const mapUrl = `https://www.google.com/maps/search/?api=1&query=${lat},${lon}`;
            html += `<p style="text-align:center; margin-top: 15px;"><a class="button" href="${mapUrl}" target="_blank"><i class="fas fa-map-marked-alt"></i> KONUMU HARİTADA GÖSTER</a></p>`;
          }
          
          target.innerHTML = html;
        })
        .catch(err => {
          if (loadingElementId) {
            document.getElementById(loadingElementId).style.display = 'none';
          }
          
          console.error(err);
          target.innerHTML = "<p>Bilgiler alınırken bir hata oluştu. Lütfen daha sonra tekrar deneyin.</p>";
        });
    }
    
    // Kendi IP bilgilerini getir
    document.getElementById("own-ip-btn").addEventListener("click", () => {
      fetchIPInfo("https://ipinfo.io/json", "own-ip-info", "own-ip-loading");
    });
    
    // Sayfa yüklendiğinde otomatik olarak kendi IP bilgilerini getir
    document.addEventListener("DOMContentLoaded", () => {
      fetchIPInfo("https://ipinfo.io/json", "own-ip-info", "own-ip-loading");
    });
    
    // IP sorgulama butonu
    document.getElementById("query-ip-btn").addEventListener("click", () => {
      const ip = document.getElementById("ip-input").value.trim();
      if(ip === "") {
        alert("Lütfen sorgulamak istediğiniz IP adresini girin.");
        return;
      }
      fetchIPInfo(`https://ipinfo.io/${ip}/json`, "ip-info", "query-ip-loading");
    });
    
    // Enter tuşu ile IP sorgulama
    document.getElementById("ip-input").addEventListener("keypress", (e) => {
      if (e.key === "Enter") {
        document.getElementById("query-ip-btn").click();
      }
    });
  </script>
</body>
</html>