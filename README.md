# andreadallapina.it

Sito personale di **Andrea Dallapina** — giornalista professionista, ufficio stampa, PR, advocacy, storytelling e consulenza sull'applicazione dell'intelligenza artificiale nelle organizzazioni.

Sito online: <https://andreadallapina.it>

---

## Caratteristiche

- **Pagina unica, zero dipendenze.** Tutto il sito è un solo file `index.html` da 28 KB: HTML, CSS e JavaScript inclusi. Nessun framework, nessun build step, nessun `npm install`.
- **Responsive**, dal telefono al desktop.
- **Dark mode automatica**, in base alle preferenze di sistema (`prefers-color-scheme`).
- **Animazioni di comparsa** allo scroll via `IntersectionObserver`, disattivate automaticamente per chi ha impostato `prefers-reduced-motion`.
- **Ottimizzato per SEO e GEO** (Generative Engine Optimization): dati strutturati Schema.org, Open Graph, `llms.txt` per i motori AI.
- **SEO locale** per il Verbano-Cusio-Ossola e l'Alto Piemonte.

## Struttura dei file

| File | Descrizione |
|---|---|
| `index.html` | Il sito completo: markup, stili e script |
| `robots.txt` | Regole per i crawler dei motori di ricerca, con link alla sitemap |
| `sitemap.xml` | Mappa del sito da inviare a Google Search Console e Bing |
| `llms.txt` | Descrizione strutturata del sito per i motori di ricerca generativi (ChatGPT, Perplexity, Gemini) |
| `README.md` | Questo file |

## Sezioni del sito

| Ancora | Contenuto |
|---|---|
| `#top` | Hero con claim, presentazione e ambiti di attività |
| `#attivita` | Sei aree di attività + scheda dedicata all'AI nelle organizzazioni |
| `#percorso` | Timeline professionale, dalla filosofia all'intelligenza artificiale |
| `#oltre` | Narrativa e associazione LetterAltura |
| `#territorio` | Zone servite: Verbania, Omegna, Domodossola, Ossola, Arona, Stresa, Varese, Novara |
| `#contatti` | Email, sede e profili social |

## Sviluppo locale

Non serve alcuna toolchain. Il modo più semplice è aprire il file direttamente nel browser:

```bash
open index.html
```

Per lavorare su un server locale (utile per testare `robots.txt`, `sitemap.xml` e i percorsi assoluti):

```bash
python3 -m http.server 4173
```

Poi apri <http://localhost:4173>.

## Pubblicazione

### GitHub Pages

1. Vai in **Settings → Pages** nella repository.
2. In *Source* seleziona il branch `main` e la cartella `/ (root)`.
3. In *Custom domain* inserisci `andreadallapina.it` e attiva **Enforce HTTPS**.
4. Presso il registrar del dominio, configura i DNS:
   - record `A` verso `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - record `CNAME` per `www` verso `<username>.github.io`

### Netlify / Vercel / Cloudflare Pages

Collega la repository: non essendoci build, lascia vuoto il comando di build e imposta la root del progetto come cartella di pubblicazione. HTTPS e certificato sono automatici.

### Hosting classico (FTP / cPanel)

Carica il contenuto della repository nella cartella pubblica dello spazio web (`public_html`, `www` o `htdocs`). Su server Apache conviene aggiungere un `.htaccess` per forzare HTTPS e il dominio senza `www`.

## Personalizzazione

### Colori

La palette è definita nelle variabili CSS in cima al blocco `<style>` di `index.html`. Per cambiare il colore principale del sito basta modificare `--accent` (attualmente rosso Torino `#881f19`) nel blocco `:root`, e la corrispondente variante chiara nel blocco `@media (prefers-color-scheme: dark)`.

```css
:root{
  --bg: #f7f6f4;      /* sfondo */
  --ink: #15121a;     /* testo principale */
  --ink-soft: #524b55;/* testo secondario */
  --accent: #881f19;  /* colore d'accento */
  ...
}
```

Le sezioni a fondo scuro (scheda AI e blocco contatti) ridefiniscono `--accent` localmente con una tinta più chiara, per garantire il contrasto.

### Tipografia

Fraunces per i titoli e Inter per i testi, caricati da Google Fonts. Si cambiano nelle variabili `--font-display` e `--font-body`.

### Contenuti

I testi sono direttamente nel markup di `index.html`. Quando modifichi i contenuti, ricordati di aggiornare in coerenza:

- i meta `description`, `og:description` e `twitter:description` nell'`<head>`;
- il blocco JSON-LD (`application/ld+json`) se cambiano servizi, sede o zone servite;
- il file `llms.txt`;
- la data `<lastmod>` in `sitemap.xml`.

## SEO e GEO

Il sito include:

- **Meta tag**: title e description ottimizzati, canonical, Open Graph e Twitter Card, favicon SVG inline, `theme-color`.
- **Dati strutturati Schema.org** in JSON-LD, con tre entità collegate: `Person` (profilo, competenze, `sameAs` verso LinkedIn e Facebook), `ProfessionalService` (servizi offerti, `areaServed`, coordinate geografiche e raggio d'azione) e `WebSite`.
- **SEO locale**: meta `geo.region`, `geo.placename`, `geo.position` e `ICBM`, oltre a una sezione testuale dedicata alle zone servite.
- **GEO**: il file `llms.txt` descrive profilo, servizi, zone e contatti in un formato pensato per essere letto dai modelli linguistici.

Dopo la pubblicazione conviene registrare il sito su [Google Search Console](https://search.google.com/search-console) e [Bing Webmaster Tools](https://www.bing.com/webmasters) e inviare la sitemap.

## Compatibilità browser

Funziona su tutte le versioni recenti di Chrome, Safari, Firefox ed Edge. Usa `color-mix()` e `backdrop-filter`: su browser molto datati la grafica degrada senza compromettere la leggibilità dei contenuti.

## Licenza

Il codice è liberamente riutilizzabile come base per altri siti. I contenuti testuali, il nome e l'identità di Andrea Dallapina sono invece riservati: se usi questo file come modello, sostituiscili con i tuoi.
