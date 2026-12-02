# UZI klinika sayti — hujjatlar

Sayt: https://uzi-klinika.akbarali.uz/
Repo: https://github.com/akbarali1/klinika-uzi

Bu papkada 2026-yil 2-dekabrda saytga kiritilgan barcha o'zgarishlar yozilgan.

- [README.md](README.md) — sayt qanday ishlaydi, nimalar o'zgardi, qanday deploy qilinadi
- [yandex-metrika.md](yandex-metrika.md) — Yandex Metrika hisoblagichi va barcha maqsadlar (goal) to'liq

---

## 1. Hosting va deploy

| | |
|---|---|
| Hosting | **Netlify** |
| DNS | Cloudflare (`akbarali.uz` zonasi) |
| Deploy usuli | GitHub `main` branchga push → Netlify avtomatik deploy qiladi (taxminan 10–30 soniya) |

**Muhim:** sayt `77.83.244.251` VPS serverida **emas**. O'sha serverdagi nginx'da
`uzi-klinika` uchun config yo'q. Serverga ko'chirish kerak emas (2026-12-02 da kelishildi).

Deploy qilish:

```bash
git add .
git commit -m "..."
git push origin main
```

Tekshirish:

```bash
curl -sI https://uzi-klinika.akbarali.uz/   # server: Netlify
```

> Eslatma: Netlify repodagi barcha fayllarni ochiq ko'rsatadi. Bu `docs/` papka ham
> `https://uzi-klinika.akbarali.uz/docs/...` manzilida ochiq bo'ladi. Maxfiy narsa yozmang.

---

## 2. Fayllar

| Fayl | Nima uchun |
|---|---|
| `index.html` | Butun sayt: HTML, CSS va JavaScript bitta faylda |
| `asila.jpg` | Asila Abdumajidovnaning rasmi (640×640) |
| `og-image.jpg` | Telegram / Facebook / Instagram'da havola yuborilganda chiqadigan preview karta (1200×630) |
| `favicon.svg` | Brauzer tabidagi ikonka (vektor) |
| `favicon-32.png` | Eski brauzerlar uchun ikonka (32×32) |
| `apple-touch-icon.png` | iPhone bosh ekraniga qo'shilganda chiqadigan ikonka (180×180) |
| `docs/` | Shu hujjatlar |

---

## 3. Bajarilgan ishlar (xronologik)

### 3.1. Instagram havolasi va rasm (commit `8c1edc9`)

- Instagram havolasi o'zgartirildi:
  - eski: `https://www.instagram.com/dr.asila.abdumajidovna/`
  - yangi: `https://www.instagram.com/dr.asila.abdumajidovna_uzi`
- Rasm Telegram CDN'dan olinardi → endi saytning o'zida `asila.jpg`.
- `og:url` `https://akbarali.uz/asila` dan `https://uzi-klinika.akbarali.uz/` ga to'g'rilandi.

### 3.2. Yangi dizayn (commit `2717419`)

Maqsad: kamtarona, lekin bolajon dizayn — saytga asosan yosh onalar kiradi.

**Ranglar**

| Nomi | Rang | Qayerda |
|---|---|---|
| Lavanda | `#F1ECFA` | Fon |
| Lilak | `#D9CCF2` | Chiziqlar, ramkalar |
| Olxo'ri (to'q) | `#3E2C5C` | Asosiy matn |
| Olxo'ri (och) | `#6E5E8C` | Ikkinchi darajali matn |
| Shaftoli | `#FFC7AE` | Yurakcha, yulduzcha |
| Yalpiz | `#CDEBDF` | Kichik detallar |

**Shriftlar** (Google Fonts)

- `Fredoka` — ism (yumaloq, yumshoq)
- `Nunito Sans` — qolgan matn

**Asosiy element — UZI ekrani shaklidagi rasm**

Rasm ultratovush (UZI) ekranidagi yelpig'ich shakliga solingan (SVG `clipPath`), ostida
nuqtali "skaner" yoylari bor. Yonida mayda yulduzcha va yurakcha.

**Kartadagi bloklar (yuqoridan pastga)**

1. UZ / RU til tugmasi (o'ng yuqori burchak)
2. Rasm (yelpig'ich shaklida)
3. Ism: Asila Abdumajidovna
4. Mutaxassislik: Vrach-ginekolog, UZI mutaxassisi
5. Xizmatlar (rangli yorliqlar): Homiladorlik skriningi · 3D / 4D UZI · Ginekologiya
6. Manzil: Chilonzor tumani, AGM MED klinikasi
7. Telefonlar (bosilsa qo'ng'iroq qiladi): `+998 99 583 59 55`, `+998 99 587 59 55`
8. Tugmalar: Telegram, Instagram, Google xarita, Yandex xarita
9. Footer: © {joriy yil} Asila Abdumajidovna. Barcha huquqlar himoyalangan.

**Tugmalar**

| Tugma | Rang | Havola | Burchakdagi rasmcha |
|---|---|---|---|
| Telegram | ko'k `#3B82F6` | `https://t.me/asila_abdumajidovna` | quyoshcha |
| Instagram | gradient `#EC4899 → #EF4444 → #F59E0B` | `https://www.instagram.com/dr.asila.abdumajidovna_uzi` | oy va yulduz |
| Google | yashil `#34A853` | `https://www.google.com/maps?q=41.269615,69.213418` | kolyaska |
| Yandex | qizil `#FC3F1D` | `https://yandex.uz/maps/?pt=69.213418,41.269615&z=17&l=map` | yurakcha |

- Telegram va Instagram tugmalarining ranglari eski saytdagidek qoldirildi.
- Telegram va Instagram ikonkalari endi saytning o'zida SVG qilib chizilgan
  (avval flaticon.com dan yuklanardi — u ishlamasa ikonkalar yo'qolardi).
- Tugmalardagi yaltirash effekti har 5 soniyada bir marta, sekin.
- Xarita koordinatalari: **41.269615, 69.213418** (Google havolasidan olingan).
  Yandex havolasida tartib teskari: avval uzunlik, keyin kenglik (`pt=69.213418,41.269615`).

**Fondagi bolajon rasmchalar**

Fonda 20 ta mayda chizilgan rasmcha bor, sekin tebranadi:
chaqaloq yuzi, so'rg'ich, shaqildoq, butilka, oyoqchalar, bodi, kolyaska, yurakcha, oy-yulduz.
Ranglari: lilak, shaftoli, yalpiz. Ular kartaning orqasida turadi va matnni yopmaydi.

Telefonda karta tepasi va pastidan bo'sh joy qoldirilgan (`padding: 84px 14px 76px`),
shunda rasmchalar telefonda ham ko'rinadi.

**Footer yili**

Yil JavaScript orqali avtomatik qo'yiladi (`new Date().getFullYear()`),
2027-yil kirganda o'zi 2027 ni ko'rsatadi. JavaScript ishlamasa — `2026`.

**Qulaylik (accessibility)**

- Telefonda "harakatni kamaytirish" yoqilgan bo'lsa, animatsiyalar o'chadi (`prefers-reduced-motion`).
- Klaviatura bilan yurganda fokus ko'rinadi.
- Xarita tugmalarida ekran o'quvchilar uchun to'liq nom bor ("Google xaritada ochish").

### 3.3. Rus tili

- Odatda sayt **o'zbekcha** ochiladi.
- Telefon/brauzer tili **rus** bo'lsa — **ruscha** ochiladi (`navigator.language`).
- Foydalanuvchi UZ / RU tugmasini bossa, tanlovi eslab qolinadi (`localStorage`),
  keyingi safar o'sha tilda ochiladi.
- `?lang=ru` yoki `?lang=uz` qo'shilgan havola har doim o'sha tilda ochadi:
  `https://uzi-klinika.akbarali.uz/?lang=ru`

Tilni aniqlash tartibi: `?lang=` → saqlangan tanlov → brauzer tili → `uz`.

Tarjimalar `index.html` oxiridagi `TEXT` obyektida:

| Kalit | UZ | RU |
|---|---|---|
| `role` | Vrach-ginekolog, UZI mutaxassisi | Врач-гинеколог, специалист УЗИ |
| `s1` | Homiladorlik skriningi | Скрининг беременности |
| `s2` | 3D / 4D UZI | 3D / 4D УЗИ |
| `s3` | Ginekologiya | Гинекология |
| `address` | 📍 Chilonzor tumani, AGM MED klinikasi | 📍 Чиланзар, клиника AGM MED |
| `rights` | Barcha huquqlar himoyalangan. | Все права защищены. |
| `mapGoogle` | Google xaritada ochish | Открыть в Google Картах |
| `mapYandex` | Yandex xaritada ochish | Открыть в Яндекс Картах |

Ism ikkala tilda lotincha (Asila Abdumajidovna) qoldirilgan — kirillchada to'g'ri
yozilishi tasdiqlanmagan.

Yangi matn qo'shish: HTML elementga `data-i18n="kalit"` qo'ying va `TEXT.uz` hamda
`TEXT.ru` ga shu kalitni qo'shing.

### 3.4. Telegram preview karta va favicon

- `og-image.jpg` (1200×630): lavanda fon, yelpig'ich ramkadagi rasm, ism, mutaxassislik,
  xizmatlar, manzil va bir nechta bolajon rasmchalar.
- `og:image`, `og:image:width`, `og:image:height`, `og:locale` (`uz_UZ`, muqobil `ru_RU`)
  va `twitter:image` meta teglari qo'yilgan.
- Favicon: lavanda fonda UZI yelpig'ichi, ichida shaftoli rangli yurakcha.

Telegram eski preview'ni keshda saqlashi mumkin. Yangilash uchun Telegram'da
**@WebpageBot** ga sayt manzilini yuboring.

Preview kartani qayta yasash kerak bo'lsa: kartani HTML qilib yozib, headless Chrome bilan
1200×630 o'lchamda screenshot olinadi va JPEG ga o'tkaziladi.

### 3.5. Yandex Metrika

To'liq ma'lumot: [yandex-metrika.md](yandex-metrika.md)

---

## 4. Tekshirilgan narsalar

- Kompyuter (1280px) va telefon (375px) o'lchamlarida screenshot olib ko'rildi.
- O'zbek va rus tilidagi ko'rinish tekshirildi.
- Deploydan keyin jonli saytda Metrika kodi borligi va `og-image.jpg`, `favicon.svg`,
  `favicon-32.png`, `apple-touch-icon.png`, `asila.jpg` fayllari `200` qaytarishi tekshirildi.

## 5. Keyinchalik qilish mumkin bo'lgan ishlar

- Homiladorlik haftasi kalkulyatori (haftalarni shifokor tasdiqlashi kerak)
- Ish vaqti (masalan, "Du–Sha, 9:00–17:00")
- Tajriba yili
- Xizmatlar narxi
