# barefoot-
Siz va oila a'zolaringiz uchun qulay oyoq kiyimlar. 
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Barefoot Shoes Store</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    :root {
      --bg: #FAF5EE;
      --card: #FFFFFF;
      --text: #2B211E;
      --muted: #7A6B63;
      --accent: #C86442;
      --border: #E8DDD2;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 95px; }

    header {
      position: sticky; top: 0; z-index: 20;
      background: var(--bg); padding: 14px 16px;
      display: flex; justify-content: space-between; align-items: center;
      border-bottom: 1px solid var(--border);
    }
    .brand { font-size: 20px; font-weight: 800; }
    .brand span { color: var(--accent); }
    .lang-btn {
      background: var(--card); border: 1px solid var(--border);
      padding: 6px 12px; border-radius: 20px; font-weight: 600; font-size: 13px; cursor: pointer;
    }

    .calc-box {
      margin: 12px 16px; padding: 12px 14px;
      background: #F2E7DC; border-radius: 14px;
      display: flex; flex-direction: column; gap: 8px;
    }
    .calc-title { font-size: 13px; font-weight: 700; }
    .calc-row { display: flex; gap: 8px; }
    .calc-row input {
      flex: 1; padding: 8px 12px; border-radius: 10px;
      border: 1px solid var(--border); background: #fff; font-size: 14px;
    }
    .calc-row button {
      background: var(--text); color: #fff; border: none;
      padding: 0 14px; border-radius: 10px; font-weight: 600; font-size: 13px; cursor: pointer;
    }
    .calc-res { font-size: 13px; color: var(--accent); font-weight: 600; }

    .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; padding: 8px 16px; }
    .card {
      background: var(--card); border-radius: 16px; overflow: hidden;
      border: 1px solid var(--border); display: flex; flex-direction: column; cursor: pointer;
    }
    .card img { width: 100%; height: 165px; object-fit: cover; background: #eee; }
    .card-body { padding: 10px; display: flex; flex-direction: column; flex: 1; gap: 6px; }
    .card-title { font-size: 14px; font-weight: 700; }
    .card-sub { font-size: 12px; color: var(--muted); }
    .card-price { font-size: 15px; font-weight: 800; color: var(--accent); margin-top: auto; }
    .open-btn {
      margin-top: 6px; width: 100%; padding: 9px; border-radius: 10px;
      border: none; background: var(--text); color: #fff; font-weight: 600; font-size: 13px;
    }

    /* Модальные окна */
    .modal {
      position: fixed; inset: 0; background: rgba(0,0,0,0.55); z-index: 50;
      display: none; align-items: flex-end;
    }
    .modal-sheet {
      background: var(--bg); width: 100%; max-height: 92vh; overflow-y: auto;
      border-radius: 22px 22px 0 0; padding: 18px 16px 28px;
    }
    .modal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
    .close-btn { background: none; border: none; font-size: 26px; line-height: 1; cursor: pointer; }

    .detail-img { width: 100%; height: 260px; object-fit: cover; border-radius: 14px; margin-bottom: 12px; background: #eee; }
    .section-lbl { font-size: 13px; font-weight: 700; margin: 10px 0 6px; }

    .colors { display: flex; gap: 8px; flex-wrap: wrap; }
    .color-btn {
      display: flex; align-items: center; gap: 6px; padding: 7px 12px;
      border-radius: 10px; border: 1px solid var(--border); background: #fff; font-size: 13px; font-weight: 600; cursor: pointer;
    }
    .color-btn.active { border-color: var(--accent); background: #FDF0EB; color: var(--accent); }
    .dot { width: 14px; height: 14px; border-radius: 50%; border: 1px solid #ccc; }

    .sizes { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; }
    .size-btn {
      padding: 8px 4px; border-radius: 10px; border: 1px solid var(--border);
      background: #fff; text-align: center; cursor: pointer;
    }
    .size-btn b { display: block; font-size: 14px; }
    .size-btn small { font-size: 10px; color: var(--muted); }
    .size-btn.active { background: var(--text); color: #fff; border-color: var(--text); }
    .size-btn.active small { color: #ddd; }

    .primary-btn {
      margin-top: 16px; width: 100%; padding: 14px; border-radius: 12px;
      border: none; background: var(--accent); color: #fff; font-size: 15px; font-weight: 700; cursor: pointer;
    }

    /* Нижняя панель корзины */
    .cart-bar {
      position: fixed; bottom: 16px; left: 16px; right: 16px; z-index: 30;
      background: var(--text); color: #fff; padding: 14px 18px;
      border-radius: 16px; display: none; justify-content: space-between; align-items: center;
      box-shadow: 0 8px 20px rgba(43,33,30,0.25); cursor: pointer;
    }

    .cart-item {
      display: flex; justify-content: space-between; align-items: center; gap: 8px;
      background: #fff; padding: 10px 12px; border-radius: 12px;
      margin-bottom: 8px; border: 1px solid var(--border);
    }
    .qty-box { display: flex; align-items: center; gap: 6px; }
    .qty-btn {
      width: 28px; height: 28px; border-radius: 8px; border: 1px solid var(--border);
      background: var(--bg); font-weight: 700; cursor: pointer;
    }
    .del-btn { background: #FEE2E2; color: #B91C1C; border: none; padding: 6px 8px; border-radius: 8px; font-size: 12px; cursor: pointer; }

    .form-group { margin-top: 12px; display: flex; flex-direction: column; gap: 8px; }
    .form-group input, .form-group select {
      width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid var(--border); background: #fff; font-size: 14px;
    }
  </style>
</head>
<body>

<header>
  <div class="brand">Baref<span>oo</span>t UZ</div>
  <button class="lang-btn" onclick="toggleLang()" id="langBtn">O'zbekcha</button>
</header>

<div class="calc-box">
  <div class="calc-title" data-ru="Подбор размера по длине стопы (мм):" data-uz="Oyoq uzunligi bo'yicha o'lcham tanlash (mm):">Подбор размера по длине стопы (мм):</div>
  <div class="calc-row">
    <input type="number" id="footMm" placeholder="245" />
    <button onclick="calcSize()" data-ru="Подобрать" data-uz="Hisoblash">Подобрать</button>
  </div>
  <div class="calc-res" id="calcRes"></div>
</div>

<div class="grid" id="productGrid"></div>

<!-- Карточка товара -->
<div class="modal" id="detailModal">
  <div class="modal-sheet">
    <div class="modal-head">
      <h3 id="detTitle"></h3>
      <button class="close-btn" onclick="closeDetail()">×</button>
    </div>
    <img id="detImg" class="detail-img" src="" alt="">
    <div class="card-price" id="detPrice" style="font-size: 18px;"></div>

    <div class="section-lbl" data-ru="Выберите цвет:" data-uz="Rangni tanlang:">Выберите цвет:</div>
    <div class="colors" id="detColors"></div>

    <div class="section-lbl" data-ru="Выберите размер (в наличии по 4 шт.):" data-uz="O'lchamni tanlang (har biridan 4 donadan):">Выберите размер (в наличии по 4 шт.):</div>
    <div class="sizes" id="detSizes"></div>

    <button class="primary-btn" onclick="addFromDetail()" data-ru="Добавить в корзину" data-uz="Savatga qo'shish">Добавить в корзину</button>
  </div>
</div>

<!-- Панель корзины -->
<div class="cart-bar" id="cartBar" onclick="openCart()">
  <span id="cartCount">Корзина (0)</span>
  <span id="cartTotal">0 сум</span>
</div>

<!-- Модалка корзины -->
<div class="modal" id="cartModal">
  <div class="modal-sheet">
    <div class="modal-head">
      <h3 data-ru="Ваш заказ" data-uz="Sizning buyurtmangiz">Ваш заказ</h3>
      <button class="close-btn" onclick="closeCart()">×</button>
    </div>
    <div id="cartItems"></div>

    <div class="form-group">
      <input type="text" id="custName" placeholder="Ваше имя / Ismingiz" />
      <input type="tel" id="custPhone" placeholder="+998 90 123 45 67" />
      <select id="deliveryType">
        <option value="Ташкент (курьер)">Доставка по Ташкенту</option>
        <option value="Регионы Узбекистана">Доставка по Узбекистану</option>
        <option value="Самовывоз (Массив Ялангач, 5)">Самовывоз (Массив Ялангач, 5)</option>
      </select>
    </div>

    <button class="primary-btn" onclick="submitOrder()" data-ru="Оформить заказ" data-uz="Buyurtma berish">Оформить заказ</button>
  </div>
</div>

<script>
  const tg = window.Telegram.WebApp;
  tg.expand();

  // ВСТАВЬТЕ СЮДА ТОКЕН БОТА И ID ВАШЕГО КАНАЛА/ГРУППЫ
  const BOT_TOKEN = "ВАШ_ТОКЕН_БОТА";
  const CHAT_ID = "ВАШ_CHAT_ID";

  let lang = 'ru';
  let cart = [];
  let activeProd = null;
  let activeColorIdx = 0;
  let activeSize = null;

  const products = [
    {
      id: 1,
      name_ru: 'Кроссовки Hobibear Classic',
      name_uz: 'Hobibear Classic krossovkalari',
      price: 530000,
      sizes:,
      stockPerSize: 4,
      colors: [
        { name_ru: 'Бордовый', name_uz: 'Bordo', hex: '#8B2635', img: 'm1_1.jpg' },
        { name_ru: 'Песочный', name_uz: 'Qumrang', hex: '#D2B48C', img: 'm1_2.jpg' },
        { name_ru: 'Молочный', name_uz: 'Qaymoqrang', hex: '#F3EFE6', img: 'm1_3.jpg' }
      ]
    },
    {
      id: 2,
      name_ru: 'Кроссовки Hobibear Street',
      name_uz: 'Hobibear Street krossovkalari',
      price: 530000,
      sizes:,
      stockPerSize: 4,
      colors: [
        { name_ru: 'Коричневый', name_uz: 'Jigarrang', hex: '#4E3B31', img: 'm2_1.jpg' },
        { name_ru: 'Черный', name_uz: 'Qora', hex: '#1F1F1F', img: 'm2_2.jpg' },
        { name_ru: 'Белый с серым', name_uz: 'Oq-kulrang', hex: '#E5E7EB', img: 'm2_3.jpg' }
      ]
    }
  ];

  // Уведомление в канал/группу о входе посетителя
  async function notifyVisit() {
    if (BOT_TOKEN === "ВАШ_ТОКЕН_БОТА") return;
    const u = tg.initDataUnsafe?.user;
-1)">-</button> <span>${item.qty}</span> <button class="qty-btn" onclick="changeQty('${item.key}', 1)">+</button> <button class="del-btn" onclick="removeItem('${item.key}')">✕</button> </div> </div>;
});
}
async function submitOrder() {
const name = document.getElementById('custName').value.trim();
const phone = document.getElementById('custPhone').value.trim();
const delivery = document.getElementById('deliveryType').value;
if (!name || !phone) {
alert(lang === 'ru' ? 'Введите имя и телефон' : 'Ism va telefon raqamingizni kiriting');
return;
}
let text = 👟 <b>Новый заказ Barefoot UZ</b>\n\n;
text += 👤 Имя: ${name}\n📞 Телефон: ${phone}\n🚚 Доставка: ${delivery}\n\n<b>Товары:</b>\n;
let total = 0;
cart.forEach((i, idx) => {
const sum = i.prod.price * i.qty;
total += sum;
const cName = i.prod.colors[i.colorIdx].name_ru;
text += ${idx + 1}. ${i.prod.name_ru} (${cName}, р-р ${i.size}) × ${i.qty} = ${sum.toLocaleString()} сум\n;
});
text += \n💰 <b>Итого: ${total.toLocaleString()} сум</b>;
if (BOT_TOKEN !== "ВАШ_ТОКЕН_БОТА") {
await fetch(https://telegram.org{BOT_TOKEN}/sendMessage, {
method: 'POST',
headers: { 'Content-Type': 'application/json' },
body: JSON.stringify({ chat_id: CHAT_ID, text: text, parse_mode: 'HTML' })
});
}
alert(lang === 'ru' ? 'Заказ отправлен! Менеджер свяжется с вами.' : 'Buyurtma yuborildi! Menejer siz bilan bog‘lanadi.');
cart = [];
updateCartUI();
}
renderGrid();
notifyVisit();

