<a href="https://elinsshop.com/"><img src="media/cover.jpg" alt="ELINS, home page on a laptop and a phone" width="100%"></a>

# ELINS

WooCommerce store for electrical equipment, with search by part number and filters by technical data.

**[elinsshop.com](https://elinsshop.com/)** · [Case study](https://svilenkovic.com/portfolio/elins) · [Srpski](README.sr.md)

> [!NOTE]
> Client project. The source code belongs to the client and stays in a private repository. This page describes what I built and how.

<table>
  <tr><td><b>Client</b></td><td>ELINS</td></tr>
  <tr><td><b>Industry</b></td><td>Electrical equipment and supplies</td></tr>
  <tr><td><b>Location</b></td><td>Novi Sad, Serbia</td></tr>
  <tr><td><b>Type</b></td><td>Web shop</td></tr>
  <tr><td><b>My role</b></td><td>Redesign, development, migration, hosting and maintenance</td></tr>
  <tr><td><b>Stack</b></td><td>WordPress, WooCommerce, PHP 8.5, MariaDB, JSON-LD</td></tr>
</table>

## About the project

ELINS from Novi Sad sells switchgear, enclosure components, meters, cable accessories and solar equipment. Its customers are electricians, installers and company buyers, and they often arrive with a part number in hand.

So I put search at the top of every page and made an exact part number open the item directly, with no results list in between. ELINS already had a store on this domain, which meant every old address had to be listed, matched to a new page and checked before the switch.

## What I built

- Search by name, part number or technical value
- Filters that follow the specification of each group, such as current rating, poles and trip curve
- Category headers with a line of electrical diagram symbols, where the current group lights up
- Checkout without an account, with payment on delivery or by bank transfer
- Permanent redirects from the addresses of the old store
- Catalog import from a CSV file, checked before anything is written

## Results

| | Performance | Accessibility | Best practices | SEO |
| :-- | :-: | :-: | :-: | :-: |
| Mobile | 100 | 100 | 100 | 100 |
| Desktop | 100 | 100 | 100 | 100 |

Lighthouse, lab test of the live site, December 2026.

## Screenshots

<table>
  <tr>
    <td width="68%" valign="top"><img src="media/desktop.webp" alt="ELINS, home page on a 1440 px screen"></td>
    <td width="32%" valign="top"><img src="media/mobile.webp" alt="ELINS, home page on a phone"></td>
  </tr>
</table>

<img src="media/inner-1.webp" alt="Circuit breaker category, with electrical diagram symbols and filters">
<sub>Circuit breaker category, with electrical diagram symbols and filters</sub>

<img src="media/inner-2.webp" alt="Item page with price, quantity and part number on the first screen">
<sub>Item page with price, quantity and part number on the first screen</sub>

---

<sub>Built by [D. Svilenković](https://svilenkovic.com).</sub>
