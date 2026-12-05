# Changelog — Raccolta Link

Registro cronologico completo delle release, dell'evoluzione progettuale e di tutte le modifiche successive apportate a **Raccolta Link**.

## [v1.0] — 04/12/2026, 12:26 · Evoluzione Completa e Release Base

* **Fase 1 — Struttura Base, Griglia Compatta & Temi**: creazione dell'architettura single-file (`index.html`) senza dipendenze server, riquadri categoria compatti a scorrimento interno con monogrammi a 2 lettere colorati per categoria e favicon ad alta nitidezza, ricerca istantanea (`/`), pillole categoria con scroll-spy e 5 temi grafici (*Scuro Notte*, *Nero OLED*, *Nordico*, *Carta Chiara*, *Seppia Caldo*).

* **Fase 2 — Quick Launcher & Spazi Indipendenti**: introduzione del Quick Launcher popup da tastiera con priorità intelligente (Monogramma → Prefisso → Nome → URL → Tag) e supporto a più spazi indipendenti (*Personale*, *Lavoro*, ecc.) con cambio rapido tramite selettore o scorciatoie `Alt + 1..9`.

* **Fase 3 — Modalità Modifica, Cifratura AES-256 & Sync GitHub**: riordino Drag & Drop di link e categorie, cassaforte cifrata AES-256-GCM integrata per proteggere le modifiche e il Personal Access Token di GitHub, Codice di Ripristino (`RL-XXXX-XXXX-XXXX`), baloon informativo `?` per il rinnovo rapido del token e pubblicazione automatica su GitHub Pages.

* **Fase 4 — Versioning Automatico, Upload Nuova Versione & Testata a 3 Righe**: introduzione della funzione **Upload nuova versione** (con icona `i` e baloon hover) che trapianta automaticamente spazi, link, tema, backup e cassaforte cifrata nel nuovo `.html`; numerazione automatica `vX.Y` nel footer, cronologia locale delle ultime 5 versioni, testata su 3 righe con categorie trascinabili via mouse/rotellina e schede a larghezza fissa configurabile (default `320px`, 2–8 colonne) con calcolo automatico dei margini laterali.

* **Fase 5 — Protezione Visualizzazione, Backup Email con Allegati & Archivio `storico/`**: cifratura AES-256 opzionale anche per la visualizzazione pubblica (con password condivisa o dedicata di sola lettura), invio email automatico con 3 allegati (`_old.html`, `_new.html`, `_backup.json`) agli update maggiori, pulsante di test/attivazione immediata email, backup periodici configurabili (trimestrale/mensile/annuale) e archiviazione cronologica nella cartella `storico/` su GitHub.

* **Fase 6 — Produttività Avanzata, Controllo Link & Documentazione Automatica**: Quick Launcher trasversale su tutti gli spazi, importazione preferiti browser (`bookmarks.html`) in sezione dedicata con avviso duplicati non bloccante, assistente trasferimento tra spazi (`⇄`), copia rapida URL (`⧉`) su hover, apertura in blocco categoria (`↗ Tutti`), link fissati in alto (`★`), auto-compilazione titolo/monogramma, icone intranet, modalità App (PWA), controllo link non raggiungibili (`Controlla link`) e aggiornamento automatico di `README.md` e `CHANGELOG.md` su GitHub.

* **Fase 7 — Interlinea Compatta, Monogrammi Rifiniti, Favicon senza Cornice & Collezione Predefinita Arricchita (12 Categorie · 120 Link)**: caratteri dei link a `13.5px`, monogrammi colorati come la rispettiva categoria con carattere compatto (`9px`) e sfondo attenuato (`11%`), interlinea compatta (`31px` per riga), favicon `18×18 px` pulite senza cornice bianca e catalogo predefinito immutabile (`BUILTIN_STARTER_WORKSPACES`) arricchito a **12 categorie (120 link)** in *Personale* (incluse *Finanza & Mercati* e *Formazione & Lingue*) e **6 categorie (36 link)** in *Lavoro* (incluse *Marketing & Contenuti* e *CRM & Supporto Clienti*).

* **Fase 8 — Cursore Dinamico di Ridimensionamento Proporzionale (Testo, Favicon, Monogrammi & Righe)**: aggiunto nel menu di visualizzazione un cursore continuo (`80% – 135%`) con campo numerico e 4 profili rapidi (*Compatto 85%*, *Normale 100%*, *Grande 115%*, *Extra 130%*) per scalare in tempo reale e in perfetta proporzione testi, titoli categoria, monogrammi, favicon, righe e altezza delle schede.