# Academic Staff Collector Extension

Chrome Extension Manifest V3 tool for collecting academic staff information from university personnel pages.

## Development

```bash
npm install
npm run build
```

Load the `dist` directory as an unpacked extension in Chrome.

## Notes

The extension can export records to XLSX and send them to the companion PHP application's API. API URL and API key values are stored through Chrome local storage and are not hard-coded in the source code.
