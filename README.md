
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مطلب بلس | متجر رقمي</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Tahoma, Arial, sans-serif;
  background: #F8F3EB;
  color: #3B2415;
}

header {
  padding: 22px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #E8DCCB;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  color: #875F3D;
}

nav a {
  text-decoration: none;
  color: #5B4634;
  margin: 0 10px;
  font-size: 14px;
}

.cart {
  background: #875F3D;
  color: white;
  padding: 10px 17px;
  border-radius: 25px;
}

.hero {
  margin: 35px auto;
  width: 86%;
  padding: 65px 30px;
  border-radius: 22px;
  background: linear-gradient(120deg,#E9D9C4,#F5EBDD);
  text-align: center;
}

.hero h1 {
  font-size: 34px;
  margin-bottom: 15px;
}

.hero p {
  color: #76583D;
  margin-bottom: 25px;
}

.hero button {
  background: #875F3D;
  color: white;
  border: 0;
  padding: 13px 28px;
  border-radius: 25px;
  cursor: pointer;
}

section {
  width: 86%;
  margin: 45px auto;
}

.section-title {
  margin-bottom: 25px;
  font-size: 23px;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(190px,1fr));
  gap: 20px;
}

.product {
  background: #FFF9F1;
  border: 1px solid #E8DCCB;
  border-radius: 17px;
  padding: 20px;
  text-align: center;
}

.product .symbol {
  font-size: 42px;
  margin: 12px 0;
}

.product h3 {
  margin-bottom: 10px;
}

.price {
  color: #875F3D;
  font-weight: bold;
  margin: 15px;
}

.product button {
  background: #875F3D;
  color: white;
  border: none;
  border-radius: 10px;
  padding: 11px;
  width: 100%;
  cursor: pointer;
}

footer {
  text-align: center;
  padding: 30px;
  color: #8A7561;
  border-top: 1px solid #E8DCCB;
}

@media(max-width:600px) {
  header {
    padding: 18px 5%;
  }
  nav {
    display: none;
  }
  .hero h1 {
    font-size: 26px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">مطلب بلس ✦</div>
  <nav>
    <a href="#">الرئيسية</a>
    <a href="#products">المنتجات</a>
    <a href="#services">الخدمات</a>
  </nav>
  <div class="cart">السلة <span id="count">0</span></div>
</header>

<div class="hero">
  <h1>كل خدماتك الرقمية بمكان واحد</h1>
  <p>اشتراكاتك الرقمية وخدماتك الإلكترونية بكل سهولة</p>
  <button onclick="document.getElementById('products').scrollIntoView()">
    اكتشف منتجاتنا
  </button>
</div>

<section id="products">
  <h2 class="section-title">الاشتراكات الرقمية</h2>

  <div class="products">

    <div class="product">
      <div class="symbol">🎬</div>
      <h3>Netflix</h3>
      <p>اشتراكات نتفلكس</p>
      <div class="price">8.75 ر.س</div>
      <button onclick="addToCart('Netflix',8.75)">
        أضف للسلة
      </button>
    </div>

    <div class="product">
      <div class="symbol">📺</div>
      <h3>شاهد</h3>
      <p>اشتراكات شاهد الرقمية</p>
      <div class="price">15.00 ر.س</div>
      <button onclick="addToCart('شاهد',15)">
        أضف للسلة
      </button>
    </div>

    <div class="product">
      <div class="symbol">▶️</div>
      <h3>YouTube Premium</h3>
      <p>تجربة مشاهدة مميزة</p>
      <div class="price">15.99 ر.س</div>
      <button onclick="addToCart('YouTube Premium',15.99)">
        أضف للسلة
      </button>
    </div>

    <div class="product">
      <div class="symbol">🎮</div>
      <h3>PlayStation Plus</h3>
      <p>اشتراكات وخدمات الألعاب</p>
      <div class="price">26.99 ر.س</div>
      <button onclick="addToCart('PlayStation Plus',26.99)">
        أضف للسلة
      </button>
    </div>

  </div>
</section>

<section id="services">
  <h2 class="section-title">الخدمات الإلكترونية</h2>
  <p>قريباً نقدم لكم مجموعة من الخدمات الرقمية المميزة.</p>
</section>

<footer>
  جميع الحقوق محفوظة © مطلب بلس 2026
</footer>

<script>
let cart = [];

function addToCart(name, price) {
  cart.push({name, price});
  document.getElementById('count').textContent = cart.length;
  alert('تمت إضافة ' + name + ' إلى السلة');
}
</script>

</body>
</html>
