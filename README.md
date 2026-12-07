<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Online Bidding: a gavel strikes.">
  </picture>
</p>

> **Status: data only.** The Django source code (apps, settings, templates) is not in this repository.

What is here is the entry point and the SQLite databases of two Django projects: a product bidding app and a diet and food ordering app. The repository's old title was `Final_sarpam1`.

![Django](https://img.shields.io/badge/Django-C77DFF?logo=django&logoColor=1B1D26&labelColor=1B1D26)
![SQLite](https://img.shields.io/badge/SQLite-1B1D26?logo=sqlite&logoColor=FFD166)

| File | What it is |
|---|---|
| `manage.py` | Django's command-line entry point. It points at a settings module named `fhs.settings`, which is not included. |
| `db.sqlite3` | Tables for a diet app: users, food, diet, carts and cart items, plus Django's own tables |
| `biding`, `Biding1` | Tables for a bidding app: users, products and product items, plus Django's own tables |

## Things to know

- **The databases contain user accounts and session rows.** They are committed to a public repository. Remove the files and consider the accounts exposed: change any password that was reused elsewhere.
- Without the apps and settings, `python manage.py runserver` cannot start.

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
