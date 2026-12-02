# Yandex Metrika

Hisoblagich 2026-12-02 da Claude tomonidan sizning brauzeringiz orqali,
sizning Yandex akkauntingizda yaratildi. Foydalanuvchi shartnomasini siz o'zingiz qabul qildingiz.

Kabinet: https://metrika.yandex.ru/dashboard?id=114822932
Maqsadlar: https://metrika.yandex.ru/goals?id=114822932

---

## 1. Hisoblagich sozlamalari

| Sozlama | Qiymat |
|---|---|
| Hisoblagich raqami (ID) | **114822932** |
| Nomi | UZI klinika - Asila Abdumajidovna |
| Sayt manzili | `uzi-klinika.akbarali.uz` |
| Faqat ko'rsatilgan manzildan ma'lumot qabul qilish | ✅ yoqilgan |
| Subdomenlar ham | ❌ o'chirilgan |
| Vaqt mintaqasi | (GMT+05:00) Islamabad, Karachi, Tashkent |
| Valyuta | UZS (formada RUB bo'lib qolgandek ko'ringan edi, lekin keyin Metrika `currency=UZS` ko'rsatdi; sozlamalarda tekshirib qo'ying) |
| Session Replay (Вебвизор), scroll map, form analysis | ✅ yoqilgan |
| Profil (sayt turi, soha, CMS, CRM, rol) | to'ldirilmagan — keyin sozlamalarda to'ldirish mumkin |

---

## 2. Saytga qo'yilgan kod

`index.html` ning `<head>` qismida, Yandex bergan rasmiy kod:

```html
<!-- Yandex.Metrika counter -->
<script type="text/javascript">
    var METRIKA_ID = 114822932;
    (function(m,e,t,r,i,k,a){
        m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
        m[i].l=1*new Date();
        for (var j = 0; j < document.scripts.length; j++) {if (document.scripts[j].src === r) { return; }}
        k=e.createElement(t),a=e.getElementsByTagName(t)[0],k.async=1,k.src=r,a.parentNode.insertBefore(k,a)
    })(window, document,'script','https://mc.yandex.ru/metrika/tag.js?id=114822932', 'ym');

    ym(114822932, 'init', {ssr:true, webvisor:true, clickmap:true, ecommerce:"dataLayer", referrer: document.referrer, url: location.href, accurateTrackBounce:true, trackLinks:true});
</script>
<noscript><div><img src="https://mc.yandex.ru/watch/114822932" style="position:absolute; left:-9999px;" alt="" /></div></noscript>
<!-- /Yandex.Metrika counter -->
```

`init` parametrlari:

| Parametr | Ma'nosi |
|---|---|
| `webvisor: true` | Вебвизор — tashrif buyuruvchining sahifadagi harakatlari yoziladi |
| `clickmap: true` | Bosishlar xaritasi |
| `trackLinks: true` | Tashqi havolalarga o'tishlar hisoblanadi |
| `accurateTrackBounce: true` | Aniq "rad etish" (15 soniyadan kam qolganlar) |
| `ssr`, `referrer`, `url` | Yandex'ning standart parametrlari |
| `ecommerce: "dataLayer"` | Internet-do'kon uchun; bu saytda ishlatilmaydi |

---

## 3. Maqsadlar (goals)

Hammasi **"Conversion • ex JS event"** (JavaScript-hodisa) turida,
shart: **ID contains** (ID ichida shu so'z bor).

| # | Maqsad nomi | Goal ID (identifikator) | Metrika ichki ID | Qachon ishlaydi |
|---|---|---|---|---|
| 1 | Qo'ng'iroq: 1-raqam | `call_1` | 713968480 | `+998 99 583 59 55` bosilganda |
| 2 | Qo'ng'iroq: 2-raqam | `call_2` | 713969586 | `+998 99 587 59 55` bosilganda |
| 3 | Telegram | `telegram` | 713969966 | Telegram tugmasi bosilganda |
| 4 | Instagram | `instagram` | 713970294 | Instagram tugmasi bosilganda |
| 5 | Rus tiliga o'tish | `lang_ru` | 713971730 | RU tugmasi bosilganda |
| 6 | O'zbek tiliga o'tish | `lang_uz` | 713972072 | UZ tugmasi bosilganda |
| 7 | Google xarita | `map_google` | 713972837 | Google xarita tugmasi bosilganda |
| 8 | Yandex xarita | `map_yandex` | 713973477 | Yandex xarita tugmasi bosilganda |

Jami: 8 ta maqsad (limit — 200).

Eslatma: til maqsadlari faqat foydalanuvchi tugmani **o'zi bosganda** yuboriladi.
Sahifa brauzer tiliga qarab avtomatik ruscha ochilsa — bu maqsad hisoblanmaydi.

---

## 4. Saytda maqsadlar qanday yuboriladi

Har bir tugmada `data-goal` atributi bor:

```html
<a href="tel:+998995835955" class="phone" data-goal="call_1">...</a>
<a href="https://t.me/asila_abdumajidovna" class="btn btn-telegram" data-goal="telegram">...</a>
```

`index.html` oxiridagi skript ularni ushlaydi:

```js
function goal(name) {
    if (window.ym) ym(METRIKA_ID, 'reachGoal', name);
}

document.querySelectorAll('[data-goal]').forEach(function (el) {
    el.addEventListener('click', function () { goal(el.dataset.goal); });
});
```

Til tugmalari `goal('lang_' + lang)` ni chaqiradi.

### Yangi maqsad qo'shish

1. Saytdagi elementga `data-goal="yangi_nom"` qo'shing.
2. Metrika → Goals → **Add goal** → **Conversion • ex JS event**.
3. Goal name — istalgan nom, Goal ID — `yangi_nom`.
4. Saqlang va deploy qiling.

---

## 5. Tekshirish

- Jonli saytda kod borligi: `curl -s https://uzi-klinika.akbarali.uz/ | grep 114822932`
  (deploydan keyin tekshirildi — kod bor).
- Metrika kabinetida **Settings → Check tag** tugmasi orqali ham tekshirish mumkin.
- Maqsadlar ishlayotganini tekshirish: saytni oching, tugmani bosing va bir necha daqiqadan
  keyin Metrika → Conversions hisobotiga qarang.
- Brauzerda `?_ym_debug=1` qo'shib ochsangiz (`https://uzi-klinika.akbarali.uz/?_ym_debug=1`),
  konsolda Metrika yuborayotgan hodisalar ko'rinadi.
