<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/infinovae-by-inodbox-dark.png">
    <img src="assets/infinovae-by-inodbox.png" alt="Infinovae by iNodbox" width="420">
  </picture>
</p>

<p align="center">
  <a href="https://www.infinovae.com/"><img src="https://img.shields.io/badge/website-infinovae.com-059669.svg" alt="Website: infinovae.com"></a>
  <a href="https://demo.infinovae.net/"><img src="https://img.shields.io/badge/demo-demo.infinovae.net-059669.svg" alt="Demonstration: demo.infinovae.net"></a>
  <a href="https://doc.infinovae.net/"><img src="https://img.shields.io/badge/guide-doc.infinovae.net-059669.svg" alt="User guide: doc.infinovae.net"></a>
  <img src="https://img.shields.io/badge/licence-AGPL--3.0--or--later-blue.svg" alt="Licence: AGPL-3.0-or-later">
  <a href="https://www.inodbox.com/"><img src="https://img.shields.io/badge/by-inodbox.com-0f172a.svg" alt="By iNodbox: inodbox.com"></a>
</p>

**Infinovae** is an open source ERP/CRM (AGPL-3.0-or-later). One installation
holds several entities — companies, organisations, establishments — each with
its own settings, numbering, documents and accounts. It covers sales, purchases,
invoicing and e-invoicing, accounting, bank, stock, projects, HR, point of sale
and much more, in seven languages. It runs on your own server or as a hosted
service, and is made by [iNodbox](https://www.inodbox.com/).

- 🌐 Website: [infinovae.com](https://www.infinovae.com/)
- 🧪 Try it: [demo.infinovae.net](https://demo.infinovae.net/)
- 📖 User guide: [doc.infinovae.net](https://doc.infinovae.net/en/) ·
  [API](https://doc.infinovae.net/en/api/) ·
  [webhooks](https://doc.infinovae.net/en/webhook/)

## Client libraries for the Infinovae API

Read and write in Infinovae from your own applications, with an
[API token](https://doc.infinovae.net/en/api/). Generated from the API's
public contract, released with each Infinovae version, MIT licensed.

| Language | Repository | Package |
|---|---|---|
| JavaScript / TypeScript | [infinovae-js](https://github.com/infinovae/infinovae-js) | `@infinovae/sdk` (npm) |
| PHP | [infinovae-php](https://github.com/infinovae/infinovae-php) | `infinovae/infinovae-php` (Packagist) |
| Python | [infinovae-python](https://github.com/infinovae/infinovae-python) | `infinovae` (PyPI) |

Each one handles authentication, retries and rate limits, idempotent
creations, typed errors, pagination, files, amounts without floating point,
and webhook signature checks.

## Contributing

Issues and pull requests are welcome on each library. Generated code is
never edited by hand: fix the generator, or report the contract problem.
To report a security issue, please do not open a public issue: use
GitHub's private vulnerability reporting on the repository concerned.

---

### En français

**Infinovae** est un ERP/CRM libre (AGPL-3.0-or-later) conçu par
[iNodbox](https://www.inodbox.com/) : plusieurs entités dans une même
installation, ventes, achats, facturation et facturation électronique,
comptabilité, banque, stock, projets, RH, caisse… en sept langues, sur votre
serveur ou en hébergement.
Découvrez-le sur [infinovae.com](https://www.infinovae.com/), essayez la
[démo](https://demo.infinovae.net/) et lisez le
[guide](https://doc.infinovae.net/).
Les bibliothèques ci-dessus permettent à vos applications de dialoguer avec
l'API d'Infinovae.
