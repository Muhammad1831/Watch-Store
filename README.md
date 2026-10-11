<p align="center">
  <img src="docs/showroom/banner.svg" width="100%" alt="Watch Store — Luxury Watch E-Commerce by Muhammad Saleh"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.3+-02569B?logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/Dart-3.3+-0175C2?logo=dart&logoColor=white" />
  <img src="https://img.shields.io/badge/State-Bloc-FF4154" />
  <img src="https://img.shields.io/badge/Locale-fa--IR-10B981" />
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-lightgrey" />
  <img src="https://img.shields.io/badge/Persian-RTL%20First-green" />
</p>

<h1 align="center">Watch Store — Luxury Watch E-Commerce</h1>

<p align="center">
  A Persian-first Flutter e-commerce app for browsing, searching and buying luxury watches.<br/>
  Clean <b>Bloc</b> architecture, RTL layout, and a polished shopping experience — from catalog to checkout.
</p>

<p align="center">
  <a href="#-visual-tour-real-app-captures"><b>Visual Tour</b></a> •
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-run-locally">Run Locally</a> •
  <a href="#-architecture">Architecture</a>
</p>

---

## ✨ Visual Tour — Real App Captures

> These are **actual Flutter renders** from the running app — not mockups or Figma exports. Light, RTL-optimized, and production-feeling.

<p align="center">
  <img src="docs/showroom/home.jpg" width="270" alt="Home — Catalog with banner, categories and hottest deals" />
  <img src="docs/showroom/detail.jpg" width="270" alt="Product Detail — G-SHOCK GA-2000SU-1ADR with specs and add to cart" />
  <img src="docs/showroom/basket.jpg" width="270" alt="Basket — Cart with quantity control and checkout total in Toman" />
</p>

<p align="center">
  <sub>Left: Home catalog with hero carousel & categories (ساعت مردانه / اسپورت / زنانه / دیجیتال) • Center: Product detail with specs & CTA • Right: Basket with stepper & pricing (تومان)</sub>
</p>

<details>
<summary><b>📸 See more (how it's built)</b></summary>
<br>

* **Home (`home.jpg`):** Search (`جستجوی محصولات`) + Watch Store branding, hero carousel (3 dots), horizontal category chips with gradient cards, product grid with discount badges (`۲٪`) and price in Toman, bottom nav (`خانه / سبد خرید / پروفایل`).
* **Detail (`detail.jpg`):** Full-width `G-SHOCK GA-2000SU-1ADR` image, breadcrumb, tabs (`خصوصیات / نقد و بررسی / نظرات`), spec chips (`جنس بدنه: تیتانیوم`, `جنس بند: چرم`), sticky price + primary CTA `افزودن به سبد خرید`.
* **Basket (`basket.jpg`):** `سبد خرید` header, delivery banner, two items (`SRPG23J1 سیکو` ×5 and `MG07G11I سیتیزن` ×9) with original vs. discounted price, `+ / −` stepper, delete icon, sticky footer with totals `مجموع با تخفیف ۷۵,۶۵۷,۲۰۰ تومان` and red CTA `ادامه فرآیند خرید`.

</details>

---

## 🚀 Features

- **Catalog Home** — Hero carousel (`carousel_slider`) + auto-scroll, category filter chips, `پربازدیدترین ها` hottest section with grid
- **Product Detail** — Gallery, specs, reviews tabs, price with discount, `افزودن به سبد خرید` CTA
- **Basket / Cart** — `BasketBloc` with `BasketCountProductEvent`, quantity stepper, item removal, discount calculation, persisted total
- **Search** — `SearchBloc` + `productRepository` + Dio, debounced, empty/error states handled
- **Auth** — `AuthenticationCubit` with phone-entry flow, `SharedPreferencesManager`, `LoggedinState` → `MainScreen` else `EnterPhoneScreen`
- **Navigation** — Bottom nav (`خانه / سبد خرید با Badge 2 / پروفایل`), `route/routes.dart` declarative routing
- **Persian UX** — `Locale('fa')`, RTL mirroring, Persian numerals & currency (تومان), `google_fonts`, proper vertical rhythm

## 🧱 Tech Stack

| Area | Stack |
|------|-------|
| **Core** | Flutter 3.3+ / Dart 3.3+ |
| **State** | `flutter_bloc` 8.1.4 + `bloc` 8.1.3 (`BasketBloc`, `SearchBloc`, `AuthenticationCubit`) |
| **Networking** | `dio` 5.4.1 + `equatable` models |
| **Persistence** | `shared_preferences` + `SharedPreferencesManager` |
| **UI** | `google_fonts` 6.2.1, `flutter_svg` 2.0.10, `carousel_slider` 4.2.1, `dropdown_button2` 2.3.9 |
| **Services** | `image_picker` 1.1.0, `image_cropper` 5.0.1, `flutter_osm_plugin` 0.70.4, `url_launcher` 6.3.0 |
| **Architecture** | Repository pattern (`data/repository` → `product_repository.dart`, `cart_repository.dart`) + feature-based folders |

## 📂 Architecture

```
lib/
├── data/
│   └── repository/
│       ├── cart_repository.dart
│       └── product_repository.dart
├── models/
├── screens/
│   ├── authentication/
│   │   ├── cubit/authentication_cubit.dart
│   │   └── enter_phone_screen.dart
│   ├── basket_screen/bloc/basket_bloc.dart
│   ├── search_screen/bloc/search_bloc.dart
│   └── main_screen/main_screen.dart
├── widgets/               # reusable UI (product card, stepper, chip)
├── route/routes.dart
├── style/app_theme.dart   # lightThemeData()
├── utils/shared_preferences_manager.dart
├── constant/
├── gen/
└── main.dart              # MultiBlocProvider + Locale('fa')
```

State flow is unidirectional: UI → Bloc Event → Repository (Dio) → State → UI. Cart count is derived via `BasketCountProductEvent` on app start.

## ▶️ Run Locally

```bash
# 1. Clone
git clone https://github.com/Muhammad1831/Watch-Store.git
cd Watch-Store

# 2. Install
flutter pub get

# 3. Run (pick a device)
flutter run -d chrome        # Web — fastest to verify RTL
flutter run -d android       # Android emulator
flutter run -d ios           # iOS simulator (macOS)

# 4. Build release
flutter build apk --release
flutter build web --release
```

**Tested on:** Flutter 3.3.2. No env vars or API keys required — mock data layer works offline. When backend is ready, set Dio `baseUrl` in `data/repository/`.

## 🎨 Design Notes

- **Typography:** Persian-first with `google_fonts`, line-height tuned for Arabic script
- **Color:** Dark watch imagery on light cream/cyan cards, red discount badges, solid primary CTA
- **Empty/Loading/Error:** Every async view has a dedicated state — no blank screens
- **RTL:** All paddings, icons and carousels mirrored; `carousel_slider` respects RTL

## 🔜 Roadmap

- [ ] Favorites / Wishlist with local persistence
- [ ] Payment gateway & order tracking
- [ ] Push notifications for price drops (Firebase Messaging)
- [ ] Unit tests for `BasketBloc` + widget tests for cart stepper
- [ ] Dark mode (already in `app_theme.dart` foundation)

## 🤝 Contributing

PRs welcome — please keep Persian UX and Bloc conventions. Run `flutter analyze` before pushing.

---

<p align="center">Built with Flutter 💙 by <a href="https://github.com/Muhammad1831">Muhammad Saleh</a> · Persian-first, Bloc-clean, shipment-ready</p>
<p align="center"><sub>Actual implementation captures from the running app — no Figma mockups. Prices in Toman are demo data.</sub></p>
