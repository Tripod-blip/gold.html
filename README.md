<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Celebr8 Lyfe</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: Arial, sans-serif;
  background: #0b0b0b;
  color: #fff;
}

/* HERO */
.hero {
  min-height: 100vh;
  background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.9)),
              url('https://images.unsplash.com/photo-1551024709-8f23befc6b8e');
  background-size: cover;
  background-position: center;
  display: flex;
  flex-direction: column;
  justify-content: center;
  text-align: center;
  padding: 20px;
}

/* TOP BAR */
.top-bar {
  position: absolute;
  top: 20px;
  left: 20px;
  right: 20px;
  display: flex;
  justify-content: space-between;
}

.follow-btn {
  background: #c9a24b;
  border: none;
  padding: 10px;
  font-size: 12px;
  cursor: pointer;
}

.menu {
  font-size: 24px;
  cursor: pointer;
}

/* SIDE NAV */
.side-nav {
  position: fixed;
  top: 0;
  right: 0;
  width: 250px;
  height: 100%;
  background: #111;
  padding: 20px;
  transform: translateX(100%);
  transition: transform 0.3s ease;
}

.side-nav.active {
  transform: translateX(0);
}

.side-nav a {
  display: block;
  margin: 20px 0;
  color: #c9a24b;
  text-decoration: none;
}

/* TEXT */
.brand {
  font-size: 40px;
  color: #c9a24b;
}

.subtitle {
  margin: 10px 0;
  color: #aaa;
}

.desc {
  max-width: 300px;
  margin: 10px auto;
}

.cta {
  margin-top: 20px;
  padding: 12px;
  background: #c9a24b;
  border: none;
  cursor: pointer;
}

/* SECTION */
.menu-section {
  padding: 40px 20px;
}

/* MENU ITEMS */
.menu-item {
  background: #111;
  padding: 15px;
  margin-bottom: 15px;
  border: 1px solid #c9a24b;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.menu-item:hover {
  transform: scale(1.03);
}

/* MODALS */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.85);
  backdrop-filter: blur(5px);
  display: flex;
  justify-content: center;
  align-items: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.3s ease;
}

.modal.active {
  opacity: 1;
  pointer-events: all;
}

.modal-box {
  background: #111;
  padding: 20px;
  border: 1px solid #c9a24b;
  width: 85%;
  max-width: 350px;
}

.close {
  float: right;
  cursor: pointer;
}

/* SOCIAL */
.social-links a {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 10px 0;
  padding: 10px;
  background: #c9a24b;
  color: #000;
  text-decoration: none;
  border-radius: 5px;
}

/* FLOATING WHATSAPP */
.whatsapp-float {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #25D366;
  color: white;
  padding: 15px;
  border-radius: 50%;
  font-size: 20px;
  text-decoration: none;
}

/* SCROLL ANIMATION */
.fade {
  opacity: 0;
  transform: translateY(15px);
  transition: all 0.5s ease;
}

.fade.show {
  opacity: 1;
  transform: translateY(0);
}
</style>
</head>

<body>

<!-- SIDE NAV -->
<div class="side-nav" id="sideNav">
  <a href="#" onclick="scrollToSection('hero')">Home</a>
  <a href="#" onclick="scrollToSection('menu')">Menu</a>
  <a href="#" onclick="scrollToSection('contact')">Contact</a>
</div>

<!-- HERO -->
<div class="hero" id="hero">
  <div class="top-bar">
    <button class="follow-btn" onclick="openSocial()">FOLLOW US</button>
    <div class="menu" onclick="toggleMenu()">☰</div>
  </div>

  <h1 class="brand">CELEBR8 LYFE</h1>
  <p class="subtitle">PREMIUM DINING BAR</p>
  <p class="desc">Every glass is a reason to celebrate.</p>

  <button class="cta" onclick="scrollToSection('menu')">
    EXPLORE MENU
  </button>
</div>

<!-- MENU -->
<div class="menu-section" id="menu">
  <h2 style="text-align:center;">OUR MENU</h2>

  <div class="menu-item fade" onclick="openModal('Martini', ['Gin','Vermouth','Lemon'])">🍸 Martini</div>
  <div class="menu-item fade" onclick="openModal('Mojito', ['Mint','Lime','Rum','Soda'])">🍹 Mojito</div>
  <div class="menu-item fade" onclick="openModal('Chapman', ['Fanta','Sprite','Grenadine'])">🥤 Chapman</div>
</div>

<!-- CONTACT -->
<div class="menu-section" id="contact">
  <h2 style="text-align:center;">CONTACT US</h2>
  <p style="text-align:center;">📍 Ondo state, Nigeria</p>
  <p style="text-align:center;">📞 +234 916 799 8453</p>
</div>

<!-- DRINK MODAL -->
<div class="modal" id="modal">
  <div class="modal-box">
    <span class="close" onclick="closeModal()">✕</span>
    <h2 id="title"></h2>
    <ul id="list"></ul>
  </div>
</div>

<!-- SOCIAL MODAL -->
<div class="modal" id="socialModal">
  <div class="modal-box">
    <span class="close" onclick="closeSocial()">✕</span>
    <h2>Follow Us</h2>

    <div class="social-links">
      <a href="https://wa.me/2348000000000?text=Hello%20I%20want%20to%20make%20an%20enquiry" target="_blank">💬 WhatsApp</a>
      <a href="https://tiktok.com" target="_blank">🎵 TikTok</a>
      <a href="https://instagram.com" target="_blank">📸 Instagram</a>
      <a href="https://facebook.com" target="_blank">📘 Facebook</a>
      <a href="https://x.com" target="_blank">🐦 X</a>
      <a href="https://linkedin.com" target="_blank">💼 LinkedIn</a>
    </div>
  </div>
</div>

<!-- FLOATING WHATSAPP -->
<a href="https://wa.me/2349167998453?text=Hello%20I%20would%20like%20to%20reserve%20a%20table"
   class="whatsapp-float" target="_blank">
  💬
</a>

<script>
function toggleMenu() {
  document.getElementById("sideNav").classList.toggle("active");
}

function scrollToSection(id) {
  document.getElementById(id).scrollIntoView({ behavior: "smooth" });
}

function openModal(title, items) {
  document.getElementById("modal").classList.add("active");
  document.getElementById("title").innerText = title;

  let list = document.getElementById("list");
  list.innerHTML = "";

  items.forEach(item => {
    let li = document.createElement("li");
    li.textContent = item;
    list.appendChild(li);
  });
}

function closeModal() {
  document.getElementById("modal").classList.remove("active");
}

function openSocial() {
  document.getElementById("socialModal").classList.add("active");
}

function closeSocial() {
  document.getElementById("socialModal").classList.remove("active");
}

/* SCROLL ANIMATION */
window.addEventListener("scroll", () => {
  document.querySelectorAll(".fade").forEach(el => {
    if (el.getBoundingClientRect().top < window.innerHeight - 50) {
      el.classList.add("show");
    }
  });
});
</script>

</body>
</html>
