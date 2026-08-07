SITO ANDREADALLAPINA.IT — ISTRUZIONI DI INSTALLAZIONE
======================================================

CONTENUTO DELLA CARTELLA
- index.html   → il sito (pagina unica, nessuna dipendenza)
- robots.txt   → istruzioni per i motori di ricerca
- sitemap.xml  → mappa del sito per Google/Bing
- llms.txt     → descrizione del sito per i motori AI (ChatGPT, Perplexity...)
- .htaccess    → configurazione server Apache (HTTPS, cache, compressione)
                 NB: è un file nascosto — attiva "mostra file nascosti" nel
                 client FTP per vederlo. Se il server NON è Apache
                 (es. Nginx), questo file va ignorato/eliminato.

INSTALLAZIONE (hosting classico con FTP/cPanel)
1. Collegati al tuo spazio hosting via FTP (FileZilla, Cyberduck...)
   o tramite il File Manager del pannello di controllo.
2. Carica TUTTI i file di questa cartella nella cartella pubblica
   del sito: di solito si chiama "public_html", "www" o "htdocs".
3. Verifica che https://andreadallapina.it mostri il sito.
4. Se il dominio punta ancora al vecchio sito Wix, aggiorna il DNS
   presso il tuo registrar: il record A (o CNAME) del dominio deve
   puntare al nuovo hosting. La propagazione richiede da pochi minuti
   a 24-48 ore.

ALTERNATIVA GRATUITA (senza hosting)
Il sito funziona anche su Netlify, Vercel, Cloudflare Pages o GitHub
Pages: basta trascinare questa cartella nell'interfaccia (es.
https://app.netlify.com/drop) e poi collegare il dominio
andreadallapina.it seguendo le istruzioni della piattaforma.
In quel caso .htaccess non serve (HTTPS è automatico).

DOPO LA PUBBLICAZIONE (consigliato)
1. Google Search Console (https://search.google.com/search-console):
   aggiungi la proprietà "andreadallapina.it" e invia la sitemap
   (https://andreadallapina.it/sitemap.xml).
2. Bing Webmaster Tools: stessa operazione.
3. Controlla l'anteprima social condividendo il link su WhatsApp o
   LinkedIn: titolo e descrizione sono già configurati.

AGGIORNAMENTI FUTURI
Per modificare il sito basta sostituire index.html sul server.
Quando cambi i contenuti, aggiorna anche la data <lastmod> in
sitemap.xml (formato AAAA-MM-GG).
