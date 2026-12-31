# Akidatan Academy — Ӏакъидатан Академия

A Telegram Mini App for studying Islamic creed, with a Chechen-language interface and Russian language support. The project aims to make educational materials more accessible to Chechen-speaking learners.

[Open in Telegram](https://t.me/AkidatanAcademyAppBot?start=app)

## Features

- Course and lesson navigation, search and favorites.
- Audio lessons and PDF materials where available.
- Learning progress, profile and appearance settings.
- Light and dark themes; Chechen and Russian interface options.
- Local storage and optional Telegram-backed profile synchronization.

## Architecture

This repository contains the browser frontend (HTML, CSS and vanilla JavaScript). `index.html` loads `app-20260920-v4.js` and supporting interface modules. The deployed catalog, media and profile services use a separate backend; that backend is not documented as part of this repository. A Telegram session is required for server-backed profile features.

## Local development

Clone the repository and serve the frontend with a local HTTP server:

```sh
git clone https://github.com/mehmedjanbeno-web/Akidatan-Academy.git
cd Akidatan-Academy
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000. This serves the frontend only. Catalog and profile functions may depend on the deployed API, network access and Telegram authentication. Do not send production credentials or personal data during development.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for proposed changes and manual checks. Report security issues privately as described in [SECURITY.md](SECURITY.md).

## License and educational content

Project-owned software and associated software documentation are licensed under the [MIT License](LICENSE). Third-party code, educational texts, audio, images and PDFs are not covered by this grant and retain their own terms. See [Content and third-party rights](CONTENT-RIGHTS.md) before redistribution.

## О проекте

Ӏакъидатан Академия — образовательное Telegram Mini App с чеченским и русским интерфейсом. Приложение включает курсы, аудиоуроки, поиск, избранное, прогресс и настройки оформления. Репозиторий содержит клиентскую часть; для полноценной работы отдельных функций необходимы Telegram и серверный API.
