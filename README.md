<div align="center">

# ValSkinWeb

**Browse every Valorant weapon skin and watch each upgrade level in action.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)

**[Live site →](https://jj082605.github.io/ValSkinWeb/)**

</div>

---

Originally, the goal was to build a program for viewing your personal Valorant skin shop, but after Riot closed down the relevant APIs, we pivoted. It's hard to show people which skins you own in the game, so the new goal became a website that holds every Valorant skin with its effects at every level. The site is a static page that reads skin data from the [Valorant API](https://valorant-api.com) and shows each skin's upgrade levels as video previews.

![Skins grid filtered to rifles](pics/Capture.PNG)

## ✨ Features

- 🔍 **Autocomplete search:** type a skin name and pick it from the suggestions
- 🗂️ **Browse by weapon type:** a Weapons menu lists each gun category (Rifles, Sidearms, Shotguns and so on) and Melee, with a count of skins in each
- 🎲 **Random picks:** the home page shows 32 random skins when no filter is set
- 🎬 **Upgrade videos:** open a skin to see a slider with a video preview for each upgrade level
- 🔗 **Shareable filters:** categories and searches are plain URLs (`index.html?wp=Guns-Rifles`, `index.html?sp=<skin name>`)

## ⚙️ How it works

```
 result.json  (skin data saved from valorant-api.com)
      │  fetch()
      ▼
 index.html + assets/js/main.js
   ├── build weapon categories from each skin's assetPath ──▶ Weapons menu + counts
   ├── autoComplete.js over skin names ──────────────────────▶ index.html?sp=<name>
   └── ?wp= / ?sp= / none ──▶ grid of matching (or 32 random) skins
      │  click a skin: save it to localStorage
      ▼
 gallery-single.html + assets/js/main_single.js
   └── read the skin from localStorage ──▶ Swiper slider, one <video> per level
```

The videos and icons are streamed from Riot's and valorant-api.com's CDNs; the repo only stores the JSON data. The layout is based on the free **PhotoFolio** Bootstrap template by BootstrapMade (see `Readme.txt`).

## 🚀 Getting started

There is no build step. Because `main.js` loads `result.json` with `fetch()`, open the site through a local web server instead of double-clicking `index.html`:

```bash
git clone https://github.com/JJ082605/ValSkinWeb.git
cd ValSkinWeb
python3 -m http.server 8000
```

Then go to <http://localhost:8000>.

## 📸 Screenshots

![Screenshot 1](pics/1.PNG)
![Screenshot 2](pics/2.PNG)
![Weapons menu with category counts](pics/3.PNG)
![Screenshot 4](pics/4.PNG)

## 🛣️ Planned

- A Valorant stats tab
- Valorant news and esports coverage

## 📁 Project layout

```
ValSkinWeb/
├── index.html              # Home page: search bar, Weapons menu, skin grid
├── gallery-single.html     # Skin detail page with the upgrade-level video slider
├── result.json             # Skin data from valorant-api.com
├── result_single_item.json # Sample data for a single skin
├── assets/
│   ├── css/main.css        # Site styles (from the PhotoFolio template)
│   ├── js/main.js          # Loads skins, builds categories, search and grid
│   ├── js/main_single.js   # Builds the level slider on the detail page
│   ├── img/                # Favicons and template images
│   └── vendor/             # Bootstrap, Bootstrap Icons, Swiper, GLightbox, AOS
├── pics/                   # Screenshots used in this README
├── services.html           # Leftover template page
├── sample-inner-page.html  # Leftover template page
├── forms/                  # Template contact-form script (not used by the site)
└── Readme.txt              # Template credit and licence link
```

## 🙏 References

- [Valorant API](https://valorant-api.com) for skin data and images
- [PhotoFolio](https://bootstrapmade.com/photofolio-bootstrap-photography-website-template/) template by BootstrapMade
- [autoComplete.js](https://github.com/TarekRaafat/autoComplete.js) for the search box
