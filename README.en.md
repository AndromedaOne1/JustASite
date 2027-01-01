# JustASite: a website about USM

[Русский](README.md) · **English**

JustASite is an information website about Moldova State University (USM, **Universitatea de Stat din Moldova**) in Chișinău.

It is for applicants, students and anyone who wants to get to know the university. It covers the history of USM, its faculties, research institutes, campus, student life and admission.

## Pages

- **`index.html`** is the home page: history, faculty search, institutes, campus, map, news and admission with a tuition calculator. The main content is in Romanian, Russian and English.
- **`faq.html`** answers common questions about admission, payment, dormitories, scholarships and Erasmus+, with search.
- **`tour360.html`** shows a campus panorama that you move with the mouse.

## Technology

Plain HTML, CSS and JavaScript without frameworks. The site is static: it needs no server code, database or build step.

The **`assets/`** folder contains:

- `assets/css/`: page and panorama styles;
- `assets/js/`: interactivity, language switching, search and the calculator;
- `assets/img/`: photos, logos and other images.

## Run locally

In the project folder, run:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).
