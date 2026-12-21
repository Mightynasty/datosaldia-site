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
  V -->|hello@datosaldia.com| NCF[Namecheap email forwarding] --> IN[Owner inbox]
```

Contact: hello@datosaldia.com
