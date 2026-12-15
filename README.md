# Content Room OS

Content operations workspace for Content Room: content pillars, ideas, a production pipeline board, calendar, client and talent profiles, payments (client invoices and creator payouts in KES), client reports and a performance log.

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `logo.png`: Content Room logo

## Data

The live version runs as a Claude artifact and saves to the artifact's built-in database (collections `pillars`, `ideas`, `content`, `perf`, `clients`, `talent`, `invoices`). If you open `index.html` outside Claude, it shows a "Not connected" notice because it has nowhere to save data.
