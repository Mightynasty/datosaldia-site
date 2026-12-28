# datosaldia.com

Static landing page for **Datos al día**, a daily, verifiable archive of official
Latin American statistics.

This repository holds only the public website. The archive itself (pipeline, data,
ledger) lives in a separate private repository.

- `index.html` is a single self-contained page, exported from the design canvas.
- `CNAME` points GitHub Pages at `datosaldia.com`.

## Hosting

```mermaid
flowchart LR
  V[Visitor] -->|DNS lookup| NC[Namecheap BasicDNS]
  NC -->|A / AAAA records| GP[GitHub Pages]
  GP -->|HTTPS| V
  V -->|page view, contact click| GC[GoatCounter, no cookies]
  V -->|hello@datosaldia.com| NCF[Namecheap email forwarding] --> IN[Owner inbox]
```

## Statistics

Visits and clicks on the contact button are counted by GoatCounter, without cookies.
The build script adds the tag, so it survives a new export from the canvas.
To leave your own browser out, open `https://datosaldia.com/#toggle-goatcounter` once and reload.

Contact: hello@datosaldia.com
