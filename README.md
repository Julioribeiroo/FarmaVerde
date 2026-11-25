<div align="center">

# FarmaVerde

**Pharmacy e-commerce prototype**

![HTML5](https://img.shields.io/badge/HTML5-6366f1?style=for-the-badge) ![CSS3](https://img.shields.io/badge/CSS3-6366f1?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-6366f1?style=for-the-badge)

</div>

---

## Demo

https://github.com/user-attachments/assets/85eabb5b-0c8d-4787-ac77-b9f5b7ab3ebe

## Overview

A front-end storefront simulation with a product catalog, category filters, a shopping cart and responsive navigation.

## Features

- Product catalog and category filtering.
- Cart quantities, item removal and totals in BRL.
- Cart persistence with localStorage.
- Simulated registration, login and checkout.

## Getting started

```bash
git clone https://github.com/Julioribeiroo/FarmaVerde.git
cd FarmaVerde
python -m http.server 8000
```

Open http://localhost:8000 in your browser (Python is only used to serve static files).

## Project structure

- `index.html` — storefront and catalog.
- `carrinho.html` — shopping cart.
- `login.html` / `cadastro.html` — account forms.
- `css/style.css` — visual styling.
- `js/main.js` — catalog, cart and form logic.

## Scope and roadmap

This is a client-side demonstration. No real accounts, payments, backend or database are implemented. Future work could include a Flask API, database-backed catalog and secure authentication. Do not enter real credentials.

---

Developed by [Julio Ribeiro](https://github.com/Julioribeiroo) · [LinkedIn](https://www.linkedin.com/in/julio-ribeiroc/)
