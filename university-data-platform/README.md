# University Academic Data Platform

A full-stack academic data management system that collects university staff information through a Chrome extension and transfers the records to a PHP/MySQL administration panel.

## Project Overview

The project consists of two connected applications:

- **Browser Extension:** Extracts academic staff information from university personnel pages, exports records to Excel, and can send collected data to the web application's API.
- **Web Application:** Stores, searches, filters, edits, imports, exports, and reports academic records through an administration panel.

## Main Features

### Browser Extension

- Collects academic staff information from university websites
- Supports AVESIS and generic university/personnel pages
- Detects names, titles, universities, faculties, departments, emails, phones, and profile links
- Avoids duplicate records
- Exports collected records as XLSX
- Sends records securely to the web API with an API key

### Web Application

- Administrator login and session management
- CSRF protection and API rate limiting
- Academic record search, filtering, pagination, editing, archiving, and deletion
- CSV/XLSX import with preview and validation
- CSV/XLSX export with selectable columns
- Statistics, activity logs, and bot status pages
- MySQL-based persistent storage
- API endpoints for import, export, and health checks

## Technologies

- **Extension:** TypeScript, Webpack, Chrome Extension Manifest V3, SheetJS/XLSX
- **Web:** PHP 8+, MySQL, HTML, CSS, JavaScript, Apache

## Project Structure

```text
university-data-platform/
├── browser-extension/   # Chrome extension source and production build
├── web-app/             # PHP/MySQL administration panel
├── .gitignore
└── README.md
```

## Browser Extension Setup

```bash
cd browser-extension
npm install
npm run build
```

Then open `chrome://extensions`, enable **Developer mode**, select **Load unpacked**, and choose the `browser-extension/dist` folder.

The production `dist` folder is intentionally included so the extension can also be loaded without rebuilding it.

## Web Application Setup

1. Install PHP 8+, Apache, and MySQL.
2. Create a MySQL database named `akademik_veri`.
3. Import `web-app/database/schema.sql`.
4. Copy `web-app/app/config.example.php` to `web-app/app/config.php`.
5. Update the database connection values in `config.php`.
6. Serve the `web-app` directory through Apache.
7. Log in with the development account documented in `web-app/README.md`, then immediately change the password and API key.

Recommended PHP extensions: `pdo_mysql`, `json`, `session`, `zip`, and `simplexml`.

## API Connection

The browser extension can send collected records to the following endpoint:

```text
POST /api/import.php
```

The API accepts either an `X-API-KEY` header or a Bearer token. Enter the web application URL and API key in the extension settings. Never commit a real production API key to the repository.

## Security Notes

- `web-app/app/config.php` is excluded from Git.
- The included API key and administrator credentials are development placeholders and must be changed before deployment.
- Use HTTPS in production.
- Restrict the extension's host permissions when deploying for a fixed list of university domains.

## Data Fields

The platform supports academic name, title, university, faculty, department, sub-department, email, phone, profile URL, source URL, contact status, and notes.

## Status

The project is portfolio-ready and preserves the original working application structure. Generated dependencies and nested Git metadata were removed, while the extension's loadable production build was retained.
