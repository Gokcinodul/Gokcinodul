<h1 align="center">Gökçin Ödül</h1>
<h3 align="center">Software Engineer · Web, Payments & Developer Tools · Türkiye / Uzbekistan</h3>
 
<p align="center">
  <a href="mailto:gokcinodul@yandex.com"><img src="https://img.shields.io/badge/Email-gokcinodul%40yandex.com-FC3F1D?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"/></a>
  <a href="https://Gokcinodul.github.io/fieldsmith/"><img src="https://img.shields.io/badge/Fieldsmith-Live_Demo-2ea44f?style=for-the-badge&logo=githubpages&logoColor=white" alt="Fieldsmith demo"/></a>
  <a href="https://github.com/sponsors/Gokcinodul"><img src="https://img.shields.io/badge/Sponsor-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor"/></a>
</p>
---
 
## 👋 About Me
 
I'm a **software engineer** who builds the parts of the web where details matter most:
**payments, forms, localisation and the data that flows between them.**
 
Most recently I worked at **Uzbekistan Airways**, building software for an international airline —
where every booking crosses currencies, languages, phone formats and payment systems. That experience
shaped how I write code today: **locale-aware by default, validated at the edge, and reliable for every user, in every country.**
 
- 🛠️ Creator of **[Fieldsmith](https://github.com/Gokcinodul/fieldsmith)** — a zero-dependency input-formatting library for every locale
- 💳 Hands-on with **payment integrations** — bank virtual POS, card validation, IBAN, currency handling
- 🛒 Built **e-commerce** platforms end to end, from product catalogue to checkout
- 🧪 Ship with **tests, CI/CD and typed APIs** — clean releases, not just working code
- 🌍 Türkçe · English · Русский — comfortable working across Türkiye and Central Asia
---
 
## ⭐ Featured Project — Fieldsmith
 
<table>
<tr>
<td>
### [Fieldsmith](https://github.com/Gokcinodul/fieldsmith)
**Format input fields as users type, for every locale.** · [Live demo →](https://Gokcinodul.github.io/fieldsmith/)
 
One file, **zero dependencies, ~21 KB gzipped**, TypeScript types included.
 
- 💳 **Credit cards** — 13 networks detected (Visa, Mastercard, Amex, Troy, Mir, RuPay, UnionPay…) with Luhn validation
- 📞 **Phone numbers for 244 countries** — searchable, accessible (ARIA) country picker, E.164 output
- 💱 **Numbers, currency & dates** — driven by `Intl`, so `de-DE`, `en-IN` (lakh), `ja-JP` just work
- 🏦 **IBAN & national IDs** — mod-97, Verhoeff and check digits (incl. T.C. Kimlik, CPF, Aadhaar)
- 🔤 **Any digits in, Latin digits out** — Arabic-Indic, Persian, Devanagari, full-width
- 🖱️ **Caret that stays put** while typing, pasting or deleting mid-value
- 🖥️ **Works without a DOM** — `Fieldsmith.format()` runs in Node, workers and on the server
```js
new Fieldsmith('#amount', { currency: 'EUR', locale: 'de-DE' });   // 1.234.567,50 €
new Fieldsmith('#phone',  { phone: { country: 'GB' } });           // 07700 900123
new Fieldsmith('#card',   { creditCard: true });                   // 4111 1111 1111 1111
```
 
`JavaScript` · `TypeScript` · `Intl API` · `Node.js test runner` · `GitHub Actions` · `MIT`
 
</td>
</tr>
</table>
---
 
## 🧰 Other Projects
 
| Project | Description | Tech |
|---|---|---|
| [**kuveyt**](https://github.com/Gokcinodul/kuveyt) | Kuveyt Türk **Virtual POS** payment gateway integration for Laravel. | PHP · Laravel |
| [**php-api-doviz**](https://github.com/Gokcinodul/php-api-doviz) | Drop-in PHP helper that adds **live exchange rates** for many currencies to any site. | PHP |
| [**EcommerceX**](https://github.com/Gokcinodul/EcommerceX) | **Ruubiko e-commerce** platform — catalogue, cart and order flow. | PHP |
| [**bootstrap-maxlength**](https://github.com/Gokcinodul/bootstrap-maxlength) | Remaining-character counter for inputs using Bootstrap badges and HTML5 `maxlength`. | JavaScript · Bootstrap |
| [**gulp**](https://github.com/Gokcinodul/gulp) | Gulp setup and guide (Turkish) for automating front-end build tasks. | JavaScript · Gulp |
 
---
 
## 🛠️ Tech Stack
 
**Languages & Runtime**
<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>
</p>
**Frameworks & Tools**
<p>
  <img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gulp-CF4647?style=flat-square&logo=gulp&logoColor=white"/>
  <img src="https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
</p>
**Domains**
`Payment gateways` · `Card & IBAN validation` · `i18n / l10n` · `E-commerce` · `Form UX & accessibility` · `Open-source libraries`
 
---
 
## 📊 GitHub Stats
 
<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Gokcinodul&show_icons=true&hide_border=true&count_private=true" alt="GitHub Stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Gokcinodul&layout=compact&hide_border=true" alt="Top Languages"/>
</p>
---
 
## 📫 Get in Touch
 
Open to **software engineering roles, freelance work and open-source collaboration** —
especially around payments, e-commerce and internationalised web apps.
 
📧 **[gokcinodul@yandex.com](mailto:gokcinodul@yandex.com)**
 
If Fieldsmith saves you time, a ⭐ on the repo means a lot.
 
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Gokcinodul&style=flat-square&color=blue" alt="Profile views"/>
</p>
 
