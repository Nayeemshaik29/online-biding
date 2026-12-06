# Online Bidding 🔨

<p align="center"><img src="docs/banner.svg" width="100%" alt="Online Bidding banner"/></p>

> An online auction ("bidding") project started with **Django** and SQLite.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/status-early%20stage-F28C28)

## 🎯 Idea

Sellers list items, buyers place increasing bids, and the highest bid wins when the auction closes.

```mermaid
flowchart LR
    S["Seller lists item"] --> A["Auction open"]
    B["Buyers place bids"] --> A
    A --> W["Highest bid wins"]
```

## 📦 Current state

The repo currently holds the Django project entry point (`manage.py`) and SQLite databases (`db.sqlite3`, `biding`, `Biding1`). Application code (models, views, templates) is yet to be committed.

## 🚀 Run

```bash
pip install django
python manage.py migrate
python manage.py runserver
```

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
