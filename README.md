# Gameprice
GamePrice est un comparateur de prix de jeux vidéo permettant de trouver les meilleures offres sur PC, PS5, Xbox et Nintendo Switch. Le site compare les prix des versions numériques et physiques, affiche les promotions et aide les joueurs à économiser sur leurs achats.
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GamePrice — Trouvez. Comparez. Économisez.</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Rajdhani:wght@600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #06040a;
    --accent-purple: #9a4eff;
    --accent-blue: #2d70ff;
    --text-main: #ffffff;
    --text-muted: #948fa3;
    --glass-bg: rgba(255, 255, 255, 0.03);
    --glass-border: rgba(255, 255, 255, 0.06);
    --glass-border-hover: rgba(154, 78, 255, 0.25);
    --gold: #ffd700;
    --silver: #e0e0e0;
    --bronze: #cd7f32;
    --green: #00ffa3;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    background-image: 
      radial-gradient(circle at 50% -20%, rgba(154, 78, 255, 0.15), transparent 50%),
      radial-gradient(circle at 50% 120%, rgba(45, 112, 255, 0.1), transparent 50%);
    color: var(--text-main);
    font-family: 'Inter', sans-serif;
    min-height: 100vh;
    padding: 0 20px 80px;
    overflow-x: hidden;
  }

  .wrap { max-width: 680px; margin: 0 auto; }

  /* Barre supérieure (Langues & Compte) */
  .top-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 0;
    gap: 10px;
  }
  .top-actions {
    display: flex;
    gap: 8px;
    align-items: center;
  }
  .lang-select, .geo-select {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid var(--glass-border);
    color: #fff;
    padding: 6px 10px;
    border-radius: 8px;
    font-size: 12px;
    outline: none;
    cursor: pointer;
  }
  .account-btn {
    background: rgba(154, 78, 255, 0.2);
    border: 1px solid var(--accent-purple);
    color: #fff;
    padding: 6px 14px;
    border-radius: 8px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
  }
  .promo-toggle-btn {
    background: rgba(0, 255, 163, 0.1);
    border: 1px solid rgba(0, 255, 163, 0.3);
    color: var(--green);
    padding: 6px 12px;
    border-radius: 8px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
  }

  header { text-align: center; padding: 30px 0 25px; }
  
  .logo-container {
    width: 120px;
    height: 120px;
    margin: 0 auto 15px;
    border-radius: 50%;
    box-shadow: 0 0 35px rgba(154, 78, 255, 0.25);
    overflow: hidden;
  }
  .logo-img { width: 100%; height: 100%; object-fit: cover; }

  h1 {
    font-family: 'Rajdhani', sans-serif;
    font-size: clamp(36px, 8vw, 52px);
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1px;
    background: linear-gradient(135deg, #ffffff 50%, #c1a2ff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .sub { color: var(--text-muted); font-size: 14px; margin-top: 8px; }
  .sub span { color: #b080ff; font-weight: 500; }

  /* Filtres Plateforme et Format */
  .platform-filters, .format-filters { display: flex; justify-content: center; gap: 8px; margin-top: 15px; flex-wrap: wrap; }
  .filter-btn, .format-btn {
    background: rgba(255, 255, 255, 0.02); border: 1px solid var(--glass-border); color: var(--text-muted);
    padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: 600; cursor: pointer; transition: all 0.2s;
  }
  .filter-btn.active { background: rgba(154, 78, 255, 0.15); border-color: var(--accent-purple); color: #ffffff; }
  
  .format-filters { margin-top: 10px; }
  .format-btn.active { background: rgba(45, 112, 255, 0.2); border-color: var(--accent-blue); color: #ffffff; }

  /* Boîte de recherche */
  .search-box {
    margin: 25px 0 8px; display: flex; gap: 12px;
    background: rgba(255, 255, 255, 0.01); backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px);
    border: 1px solid var(--glass-border); border-radius: 16px; padding: 8px; box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
  }
  .search-box input { flex: 1; background: transparent; border: none; outline: none; color: #fff; font-size: 15px; padding: 12px; }
  .search-box button {
    background: linear-gradient(135deg, var(--accent-purple), var(--accent-blue));
    color: #ffffff; border: none; border-radius: 12px; font-weight: 600; padding: 0 22px; cursor: pointer;
  }

  /* Section Codes Promo */
  .promo-section {
    display: none; background: rgba(255, 255, 255, 0.02); border: 1px solid rgba(154, 78, 255, 0.2);
    border-radius: 16px; padding: 16px; margin-bottom: 20px;
    animation: fadeIn 0.3s ease;
  }
  .promo-section.active { display: block; }
  .promo-title { font-family: 'Rajdhani', sans-serif; font-size: 18px; font-weight: 700; color: #fff; margin-bottom: 12px; }
  .promo-grid { display: flex; flex-direction: column; gap: 8px; }
  .promo-card { background: rgba(0, 0, 0, 0.3); border: 1px dashed var(--glass-border-hover); border-radius: 10px; padding: 10px 14px; display: flex; justify-content: space-between; align-items: center; }
  .promo-info div { font-weight: 600; font-size: 14px; }
  .promo-info span { font-size: 11px; color: var(--text-muted); }
  .promo-code { font-family: monospace; background: rgba(154, 78, 255, 0.15); color: #c1a2ff; padding: 4px 8px; border-radius: 6px; font-size: 13px; font-weight: 700; border: 1px solid rgba(154, 78, 255, 0.3); cursor: pointer; }

  /* Modals / Pop-ups */
  .modal {
    display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
    background: rgba(0,0,0,0.85); backdrop-filter: blur(8px); justify-content: center; align-items: center; z-index: 1000;
  }
  .modal-content {
    background: #0f0b1a; border: 1px solid var(--glass-border-hover); padding: 30px; border-radius: 20px;
    width: 90%; max-width: 400px; text-align: center; box-shadow: 0 10px 40px rgba(0,0,0,0.8);
  }
  .modal h3 { font-family: 'Rajdhani', sans-serif; font-size: 24px; margin-bottom: 15px; }
  .modal input {
    width: 100%; padding: 12px; margin: 8px 0; background: rgba(255,255,255,0.03);
    border: 1px solid var(--glass-border); color: #fff; border-radius: 8px; outline: none;
  }
  .modal button {
    width: 100%; padding: 12px; margin-top: 15px; background: var(--accent-purple);
    color: #fff; border: none; border-radius: 8px; font-weight: 600; cursor: pointer;
  }
  .modal-switch { font-size: 12px; color: var(--text-muted); margin-top: 15px; cursor: pointer; text-decoration: underline; }

  /* Résultats */
  #results { display: none; flex-direction: column; gap: 14px; }
  #results.active { display: flex; }
  .game-title { font-family: 'Rajdhani', sans-serif; font-size: 30px; font-weight: 700; text-align: center; }
  .game-sub { text-align: center; font-size: 11px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 2px; }
  .eco-badge { align-self: center; background: rgba(0, 255, 163, 0.08); border: 1px solid rgba(0, 255, 163, 0.2); color: var(--green); padding: 6px 14px; border-radius: 30px; font-size: 13px; font-weight: 700; margin: 15px 0; }

  .ticket { background: var(--glass-bg); backdrop-filter: blur(16px); border: 1px solid var(--glass-border); border-radius: 16px; padding: 16px 20px; display: flex; align-items: center; gap: 16px; }
  .rank-badge { width: 34px; height: 34px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; }
  .rank1 .rank-badge { color: var(--gold); border: 1px solid rgba(255, 215, 0, 0.2); background: rgba(255, 215, 0, 0.03); }
  .ticket-body { flex: 1; }
  .store-name { font-weight: 700; font-size: 16px; }
  .platform { font-size: 11px; color: var(--text-muted); }
  .price-block { text-align: right; }
  .price { font-family: 'Rajdhani', sans-serif; font-weight: 700; font-size: 24px; }
  .rank1 .price { color: var(--green); font-size: 27px; }
  .go-link { display: inline-block; margin-top: 6px; font-size: 11px; font-weight: 600; color: #ffffff; background: rgba(154, 78, 255, 0.15); border: 1px solid rgba(154, 78, 255, 0.3); padding: 4px 10px; border-radius: 6px; text-decoration: none; }

  .scanner { display: none; align-items: center; justify-content: center; gap: 12px; padding: 20px 0; color: var(--text-muted); font-size: 13px; }
  .scanner.active { display: flex; }

  @keyframes fadeIn { from { opacity: 0; transform: translateY(-5px); } to { opacity: 1; transform: translateY(0); } }
  footer { text-align: center; margin-top: 60px; font-size: 11px; color: #302c3d; }
</style>
</head>
<body>
<div class="wrap">
  <div class="top-bar">
    <div>
      <select class="lang-select" id="langSelect" onchange="changeLanguage()">
        <option value="en">English (Anglais)</option>
        <option value="zh">中文 (Chinois)</option>
        <option value="hi">हिन्दी (Hindi)</option>
        <option value="es">Español (Espagnol)</option>
        <option value="fr" selected>Français</option>
        <option value="de">Deutsch (Allemand)</option>
        <option value="it">Italiano (Italien)</option>
        <option value="nl">Nederlands (Néerlandais)</option>
        <option value="pl">Polski (Polonais)</option>
      </select>
      
      <select class="geo-select" id="countrySelect">
        <option value="FR">France (EUR)</option>
        <option value="BE">Belgique (EUR)</option>
        <option value="CH">Suisse (CHF)</option>
        <option value="CA">Canada (CAD)</option>
        <option value="US">United States (USD)</option>
      </select>
    </div>
    
    <div class="top-actions">
      <button class="promo-toggle-btn" id="promoToggleBtn" onclick="togglePromoSection()" style="display: none;">🎁 Réductions</button>
      <button class="account-btn" id="accountBtn" onclick="openAccountModal()">Créer un compte</button>
    </div>
  </div>

  <div class="promo-section" id="promoSection">
    <div class="promo-title" id="promoTitleText">🎁 Codes de réduction (PC)</div>
    <div class="promo-grid" id="promoGridContainer"></div>
  </div>

  <header>
    <div class="logo-container">
      <img src="1000042346.png" alt="GamePrice Logo" class="logo-img">
    </div>
    <h1 id="txtTitle">Game<span>Price</span></h1>
    <p class="sub" id="txtSub">Recherche et comparaison au plus bas.</p>
    
    <div class="platform-filters">
      <button class="filter-btn active" onclick="setPlatform('PC')">PC</button>
      <button class="filter-btn" onclick="setPlatform('PS5')">PS5</button>
      <button class="filter-btn" onclick="setPlatform('Xbox')">Xbox</button>
      <button class="filter-btn" onclick="setPlatform('Nintendo')">Switch</button>
    </div>

    <div class="format-filters" id="formatFiltersContainer">
      <button class="format-btn active" onclick="setFormat('Digital')">💾 Dématérialisé (Digital)</button>
      <button class="format-btn" onclick="setFormat('Physique')" id="btnPhysique">📦 Version Physique (Boîte)</button>
    </div>
  </header>

  <div class="search-box">
    <input type="text" id="gameInput" placeholder="Rechercher un jeu..." autocomplete="off">
    <button id="searchBtn" onclick="handleSearch()">Scanner</button>
  </div>

  <div class="scanner" id="scanner">⚡ Scan localisé en cours...</div>
  <div id="results"></div>

  <div class="modal" id="accountModal">
    <div class="modal-content">
      <h3 id="modalTitle">Créer un compte</h3>
      <input type="text" id="authUsername" placeholder="Nom d'utilisateur">
      <input type="text" id="authEmail" placeholder="Adresse Email">
      <input type="password" id="authPass" placeholder="Mot de passe">
      <button onclick="submitAuth()">Valider</button>
      <div class="modal-switch" onclick="toggleAuthMode()" id="modalSwitch">Déjà inscrit ? Se connecter</div>
    </div>
  </div>

  <footer>GamePrice — Multi-Platform Physical & Digital System</footer>
</div>

<script>
const translations = {
  fr: { sub: "Recherche et comparaison au plus bas.", search: "Scanner", placeholder: "Rechercher un jeu...", eco: "Économie réalisée" },
  en: { sub: "Search and compare at the lowest prices.", search: "Scan", placeholder: "Search for a game...", eco: "Total Saved" }
};

const promoCodesDatabase = {
  PC: [
    { name: "Kinguin PC", desc: "-3% sur toutes les clés Steam", code: "GPKING3" },
    { name: "K4G Global", desc: "-5% sur les nouveautés", code: "GPK4G5" }
  ],
  PS5: [
    { name: "PlayStation Store (Digital)", desc: "-10% sur les cartes PSN", code: "GPPS510" },
    { name: "Amazon (Physique)", desc: "-5€ sur l'achat d'un jeu boîte", code: "AMZPS5PHYS" }
  ],
  Xbox: [
    { name: "Xbox Marketplace", desc: "-8% sur le Game Pass / Jeux", code: "GPBOX8" },
    { name: "Micromania (Physique)", desc: "10€ offerts dès 50€ d'achat", code: "MICROBOX" }
  ],
  Nintendo: [
    { name: "Nintendo eShop", desc: "-10% sur les recharges Switch", code: "GPSWITCH10" },
    { name: "Fnac (Physique Switch)", desc: "-5€ sur les précommandes boîte", code: "FNACSWITCH" }
  ]
};

let currentPlatform = 'PC';
let currentFormat = 'Digital'; // 'Digital' ou 'Physique'
let isLoggedIn = false; 
let isSignUpMode = true;

function changeLanguage() {
  const lang = document.getElementById('langSelect').value;
  const trans = translations[lang] || translations['en']; 
  document.getElementById('txtSub').innerHTML = trans.sub;
  document.getElementById('searchBtn').innerText = trans.search;
  document.getElementById('gameInput').placeholder = trans.placeholder;
}

function setFormat(format) {
  if (currentPlatform === 'PC' && format === 'Physique') {
    alert("Les versions physiques ne sont disponibles que pour les consoles (PS5, Xbox, Switch).");
    return;
  }
  currentFormat = format;
  document.querySelectorAll('.format-btn').forEach(b => {
    b.classList.toggle('active', b.getAttribute('onclick').includes(format));
  });
  if(isLoggedIn && document.getElementById('gameInput').value.trim()) handleSearch();
}

function updatePromoDisplay() {
  const titleText = document.getElementById('promoTitleText');
  const container = document.getElementById('promoGridContainer');
  
  titleText.innerText = `🎁 Codes de réduction (${currentPlatform} - ${currentFormat})`;
  container.innerHTML = '';

  const activePromos = promoCodesDatabase[currentPlatform] || promoCodesDatabase['PC'];
  activePromos.forEach(p => {
    container.innerHTML += `
      <div class="promo-card">
        <div class="promo-info"><div>${p.name}</div><span>${p.desc}</span></div>
        <div class="promo-code" onclick="copyCode(this)">${p.code}</div>
      </div>
    `;
  });
}

function handleSearch() {
  if (!isLoggedIn) {
    openAccountModal();
    alert("Compte obligatoire : Connectez-vous d'abord.");
    return;
  }
  
  const query = document.getElementById('gameInput').value.trim();
  if(!query) return;

  const scanner = document.getElementById('scanner');
  const results = document.getElementById('results');
  
  scanner.style.display = 'flex';
  results.classList.remove('active');

  setTimeout(() => {
    scanner.style.display = 'none';
    const country = document.getElementById('countrySelect').value;
    let currency = "€"; let multiplier = 1;
    if(country === "US") { currency = "$"; multiplier = 1.1; }
    if(country === "CH") { currency = "CHF"; multiplier = 1.05; }
    if(country === "CA") { currency = "CA$"; multiplier = 1.4; }

    const labelEco = translations[document.getElementById('langSelect').value]?.eco || "Saved";

    let mockData = { game: query.toUpperCase(), economy: (20 * multiplier).toFixed(2) + " " + currency, results: [] };

    if (currentFormat === 'Physique') {
      // Magasins réels pour les jeux en boîte (Physique)
      mockData.results = [
        { store: "Leclerc Culturel", platform: currentPlatform + " (En magasin / Boîtier)", price: (39.99 * multiplier).toFixed(2), currency: currency },
        { store: "Amazon Express", platform: currentPlatform + " (Livraison boîte)", price: (42.50 * multiplier).toFixed(2), currency: currency },
        { store: "Micromania Store", platform: currentPlatform + " (Neuf en boîte)", price: (59.99 * multiplier).toFixed(2), currency: currency }
      ];
    } else {
      // Clés numériques ou Stores Officiels (Digital)
      let basePrice = currentPlatform === 'PC' ? 7.63 : 19.99;
      mockData.results = [
        { store: "Kinguin Local", platform: currentPlatform + " (Clé instantanée)", price: (basePrice * multiplier).toFixed(2), currency: currency },
        { store: "K4G Regional", platform: currentPlatform + " (Téléchargement digital)", price: ((basePrice + 1.5) * multiplier).toFixed(2), currency: currency }
      ];
    }
    
    renderResults(mockData);
    document.getElementById('promoSection').classList.add('active');
  }, 1000);
}

function renderResults(data) {
  const results = document.getElementById('results');
  results.innerHTML = `
    <div class="game-title">${data.game}</div>
    <div class="game-sub">Podium - Format ${currentFormat} (${document.getElementById('countrySelect').value})</div>
    <div class="eco-badge">⚡ Comparatif optimisé pour votre pays</div>
  `;

  data.results.forEach((item, i) => {
    results.innerHTML += `
      <div class="ticket rank${i+1}">
        <div class="rank-badge">#${i+1}</div>
        <div class="ticket-body">
          <div class="store-name">${item.store}</div>
          <div class="platform">${item.platform}</div>
        </div>
        <div class="price-block">
          <div class="price">${item.price} ${item.currency}</div>
          <a class="go-link" href="#" onclick="alert('Profitez de l\'offre en magasin !')">Voir l'offre →</a>
        </div>
      </div>
    `;
  });
  results.classList.add('active');
}

function openAccountModal() { document.getElementById('accountModal').style.display = 'flex'; }
function closeAccountModal() { document.getElementById('accountModal').style.display = 'none'; }

function toggleAuthMode() {
  isSignUpMode = !isSignUpMode;
  document.getElementById('modalTitle').innerText = isSignUpMode ? "Créer un compte" : "Se connecter";
  document.getElementById('authUsername').style.display = isSignUpMode ? "block" : "none";
}

function submitAuth() {
  const username = document.getElementById('authUsername').value.trim() || "User";
  isLoggedIn = true;
  document.getElementById('accountBtn').innerText = "@" + username;
  document.getElementById('promoToggleBtn').style.display = "block";
  updatePromoDisplay();
  closeAccountModal();
}

function togglePromoSection() { document.getElementById('promoSection').classList.toggle('active'); }

function copyCode(element) {
  navigator.clipboard.writeText(element.innerText);
  const originalText = element.innerText;
  element.innerText = "Copié !";
  setTimeout(() => { element.innerText = originalText; }, 1000);
}

function setPlatform(plat) {
  currentPlatform = plat;
  document.querySelectorAll('.filter-btn').forEach(b => b.classList.toggle('active', b.innerText === (plat==='Nintendo'?'Switch':plat)));
  
  // Bloque le physique si on clique sur PC
  if(plat === 'PC') {
    setFormat('Digital');
    document.getElementById('btnPhysique').style.opacity = "0.3";
  } else {
    document.getElementById('btnPhysique').style.opacity = "1";
  }
  
  updatePromoDisplay();
  if(isLoggedIn && document.getElementById('gameInput').value.trim()) handleSearch();
}
</script>
</body>
</html>
<img src="1000042346.png" alt="Logo GamePrice" width="120">
