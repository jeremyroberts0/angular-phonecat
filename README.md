# angular-phonecat

A fork of the classic [AngularJS PhoneCat Tutorial](https://github.com/angular/angular-phonecat) — a phone catalog web application built to demonstrate core AngularJS 1.x concepts.

## Purpose

This repository is intended to host the AngularJS PhoneCat tutorial application. The app presents a browsable, filterable catalog of mobile phones and serves as a hands-on introduction to AngularJS fundamentals, including:

- Two-way data binding
- Dependency injection
- Routing and views
- Directives and filters
- Unit testing with Karma + Jasmine
- End-to-end testing with Protractor

> **Status:** The repository is currently empty. Source code has not yet been committed. The sections below describe the expected structure and workflow once code is added.

## Expected Stack

| Layer | Technology |
|---|---|
| Framework | AngularJS 1.x |
| Language | JavaScript (ES5), HTML, CSS |
| Package manager | npm / Bower |
| Unit tests | Karma + Jasmine |
| End-to-end tests | Protractor |
| Dev server | http-server |

## Expected Project Structure

```
angular-phonecat/
├── app/                  # Client source (HTML, JS, CSS, assets)
│   ├── index.html
│   ├── app.js
│   ├── components/
│   └── phone-list/
├── e2e-tests/            # Protractor end-to-end tests
├── test/                 # Karma unit tests
├── scripts/              # Helper shell scripts (e.g. web driver setup)
├── karma.conf.js
├── package.json
├── bower.json
└── gibon.yml
```

## Getting Started (once code lands)

```bash
# Install Node dependencies and front-end packages
npm ci
npm run postinstall   # runs bower install + webdriver-manager update

# Start the development server
npm start             # serves app at http://localhost:8000

# Run unit tests (Karma/Jasmine)
npm test

# Run end-to-end tests (Protractor)
npm run protractor
```

## Contributing

1. Fork this repository.
2. Create a feature branch: `git checkout -b my-feature`.
3. Commit your changes and open a pull request.

## License

This project follows the license of the upstream [angular/angular-phonecat](https://github.com/angular/angular-phonecat) repository (MIT).
