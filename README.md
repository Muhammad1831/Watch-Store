<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showroom/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showroom/banner-light.svg" />
  <img src="docs/showroom/banner-light.svg" width="100%" alt="Watch Store — Luxury Watch Marketplace" />
</picture>

<p align="center">
  <a href="#visual-tour"><b>VISUAL TOUR ↓</b></a> &nbsp;·&nbsp;
  <a href="#architecture"><b>ARCHITECTURE ↓</b></a> &nbsp;·&nbsp;
  <a href="#features--stack"><b>FEATURES &amp; STACK ↓</b></a> &nbsp;·&nbsp;
  <a href="#run-locally"><b>RUN LOCALLY ↓</b></a>
</p>

## Overview

**Watch Store** is an end-to-end e-commerce mobile client built to practice **unidirectional `Bloc` / `Cubit` state management** paired with the **Repository pattern** and right-to-left (RTL) localization in Flutter. It covers phone authentication, hero catalog browsing, debounced product search, tabbed product specifications, and a persistent shopping basket with live discount totals.

---

## Visual Tour

Actual renders from the running Flutter application (localized for a Persian RTL retail audience):

<p align="center">
  <img src="docs/showroom/home.jpg" width="30%" alt="Home catalog screen with promotional carousel, category filters, and discounted product grid" />
  <img src="docs/showroom/detail.jpg" width="30%" alt="Product detail view showing watch imagery, specification tabs, and sticky add-to-cart bar" />
  <img src="docs/showroom/basket.jpg" width="30%" alt="Shopping basket with quantity steppers, item removal, and aggregated discounted subtotal" />
</p>

<p align="center">
  <sub>Left: Home catalog, hero carousel &amp; category filters · Center: Tabbed product specs, reviews &amp; sticky CTA · Right: Reactive cart steppers &amp; discounted checkout total</sub>
</p>

---

## Architecture

State flows strictly in one direction: **Widget → Bloc Event / Cubit Method → Repository (`Dio`) → Immutable State (`Equatable`) → Widget**.

```text
lib/
├── data/
│   └── repository/
│       ├── cart_repository.dart        # Cart line-item & badge count operations
│       └── product_repository.dart     # Catalog, categories & search endpoints
├── models/                             # Equatable DTOs & domain models
├── screens/
│   ├── authentication/cubit/           # AuthenticationCubit (OTP phone login & session guard)
│   ├── basket_screen/bloc/             # BasketBloc (quantity steppers, removal, totals)
│   ├── search_screen/bloc/             # SearchBloc (debounced query & empty/error states)
│   └── main_screen/                    # Persistent bottom-navigation shell with live cart badge
├── widgets/                            # Reusable product cards, category chips, price formatters
├── route/routes.dart                   # Centralized named route table
├── style/app_theme.dart                # Unified typography, spacing & light theme tokens
├── utils/shared_preferences_manager.dart
└── main.dart                           # MultiBlocProvider bootstrap + RTL Locale('fa')
```

---

## Features & Stack

| Area | Details |
| :--- | :--- |
| **State Management** | `flutter_bloc 8.1` (`BasketBloc`, `SearchBloc`, `AuthenticationCubit`) + `equatable` |
| **Networking & Storage** | `dio 5.4` REST client + `shared_preferences` session token persistence |
| **UI & Media** | `carousel_slider`, `flutter_svg`, `google_fonts`, `image_picker` / `image_cropper`, `flutter_osm_plugin` address picker |
| **Localization** | Native RTL layout mirroring (`Locale('fa')`), localized numerals, and discounted vs. list-price hierarchy |

---

## Run Locally

```bash
git clone https://github.com/Muhammad1831/Watch-Store.git
cd Watch-Store
flutter pub get
flutter run -d chrome      # Quick RTL layout preview
flutter run -d android     # Android emulator / device
```

---

## License & Contact

Released under the [MIT License](LICENSE).  
**Muhammad Saleh** — [Email](mailto:Muhammadsaleh1831@gmail.com) · [LinkedIn](https://www.linkedin.com/in/muhammad-saleh-95a80427b) · [GitHub](https://github.com/Muhammad1831)
