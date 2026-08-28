# Mecavor Systems

Proiect concept B2B industrial pentru portofoliu. Site-ul nu reprezintă o companie operațională și nu conține clienți, proiecte, certificări, testimoniale, echipă sau rezultate fabricate.

## Stack

- HTML semantic generat static
- CSS custom
- JavaScript vanilla
- Node.js pentru build și server local
- Fără dependențe externe

## Instalare

Nu este necesară instalarea de pachete.

## Development

```bash
npm run build
npm run dev
```

Site-ul pornește implicit pe `http://127.0.0.1:3000`.

## Build

```bash
npm run build
```

Output: `dist/`.

## Rute

- `/`
- `/solutii`
- `/solutii/automatizare`
- `/solutii/manipulare`
- `/solutii/control-integrare`
- `/solutii/statii-personalizate`
- `/industrii`
- `/capabilitati`
- `/proces`
- `/aplicatii`
- `/resurse`
- `/rfq`
- `/contact`
- 404 custom

## Note

- Toate paginile includ `noindex, follow`.
- Formularul RFQ este demonstrativ și nu transmite date.
- Atașamentele selectate nu sunt încărcate.
- Matricea și explorer-ul sunt interactive.
- Animația SVG respectă `prefers-reduced-motion`.
