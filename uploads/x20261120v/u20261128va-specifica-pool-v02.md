# Specifica del pool: istruzioni operative

- **Versione:** 0.2 (28/11/2026)
- **A chi serve:** a chi costruisce il pool (la Vedetta e gli script che la aiutano) e a chi lo legge (la Bussola, stazione 1 della Fabbrica)
- **Stato:** collaudata con il pool fittizio v0.2 e la Bussola v0.5; il pool vero non esiste ancora
- **Documento di lavoro con il ragionamento:** https://claude.ai/artifact/73GEVnksm5S1qhyT5a2Pc4
- **Esempio completo:** la cartella `pool-fittizio/` (versione ideale e realistica) nella cartella pool-notizie

Il pool è la base di tutta la Fabbrica: contiene gli argomenti di cui le fonti hanno parlato, con sotto ogni argomento le notizie e sotto ogni notizia gli articoli che la riportano. Questo file dice **quali dati deve contenere**, in che formato e con quale qualità minima, perché la Bussola possa calcolare tutti i suoi voti senza stime.

---

## 1. Com'è fatto

Quattro livelli, più un catalogo delle fonti.

1. **Pool**: periodo coperto e fonti attive.
2. **Argomento**: un tema ("Inflazione e prezzi"), in un albero area → argomento → sotto-argomento. È il livello che la Bussola valuta.
3. **Notizia**: un fatto preciso, raccontato da una o più fonti. Ogni notizia ha un argomento principale ed eventuali etichette secondarie.
4. **Articolo**: un singolo pezzo pubblicato da una fonte su quella notizia.

**Catalogo delle fonti**: una scheda per fonte. Gli altri livelli citano la fonte con il suo id.

## 2. File

Una cartella con cinque file:

| File | Contenuto |
|---|---|
| `pool.json` | un oggetto: dati del pool |
| `catalogo.json` | un elenco: una scheda per fonte |
| `argomenti.json` | un elenco: aree (livello 1), argomenti (livello 2), sotto-argomenti (livello 3 e oltre) |
| `notizie.jsonl` | una notizia per riga |
| `articoli.jsonl` (o `articoli.jsonl.gz`, compresso) | un articolo per riga |

Testo in UTF-8. Date in formato ISO (`2026-11-17` o `2026-11-17T12:03:54`), ora italiana.

## 3. Campi

Per ogni campo: chi lo compila. *Script* = conteggi e date, sempre uguali; *AI* = giudizio su titolo, anteprima o testo, con la regola scritta qui e una prova; *Andrea* = approvazione.

### Pool (`pool.json`)

| Campo | Contenuto | Chi |
|---|---|---|
| `versione`, `aggiornato_il` | versione del pool e data dell'ultimo aggiornamento | script |
| `periodo` | `{ "inizio": "AAAA-MM-GG", "fine": "AAAA-MM-GG" }` (obiettivo: 12 mesi; all'inizio meno) | script |
| `fonti_attive` | id delle fonti del catalogo presenti nel periodo | script |
| `fittizio` | `true` / `false`: mai confondere pool di prova e pool vero | script |

### Catalogo (`catalogo.json`)

| Campo | Contenuto | Chi |
|---|---|---|
| `id`, `nome`, `tipo` | `tipo`: ufficiale, agenzia, testata, tg, altro | dal foglio delle fonti |
| `di_rilievo` | `true` se ha grande diffusione o peso nel dibattito pubblico | dal foglio |
| `legame_politico` | legame dichiarato o di fatto, oppure "nessuno dichiarato" | dal foglio |
| `lettura_automatica` | `true` se pubblica via RSS, API o pagina con struttura fissa **e** il riuso è consentito | script |
| `riuso` | sì / no / da verificare | dal foglio |
| `attiva` | `true` se si usa nel pool | dal foglio |
| `completa` | `true` se vediamo tutti i suoi articoli; `false` se solo una parte (per esempio solo dalle copie della home) | script |

### Argomento (`argomenti.json`)

| Campo | Contenuto | Chi |
|---|---|---|
| `id`, `nome` | nome con il **tema**, non con la fonte: "Inflazione e prezzi", non "Dati ISTAT" | AI, approvato da Andrea |
| `livello`, `genitore` | 1 = area, 2 = argomento, 3 o più = sotto-argomento; `genitore` = id del livello sopra | AI + Andrea |
| `perimetro` | `{ "dentro", "fuori", "soglia", "fatti_chiave": [...] }`: cosa c'è dentro, cosa resta fuori, quando un fatto è una notizia, e l'elenco dei fatti chiave che un buon articolo deve riportare | AI, approvato da Andrea |
| `a_tempo` | `{ "inizio", "fine", "motivo" }` se l'argomento è frequente solo in un periodo (un torneo, uno sciopero); altrimenti `null` | AI |
| `notizie` | id delle sue notizie | script |
| `per_mese` | `{ "AAAA-MM": { "notizie": n, "articoli": n } }` | script |
| `storico` | quando l'abbiamo già trattato, con quanti articoli e in quale sezione (vuoto all'inizio) | app |

### Notizia (`notizie.jsonl`)

| Campo | Contenuto | Serve a | Chi |
|---|---|---|---|
| `id`, `titolo` | identità e titolo rappresentativo | tutto | script |
| `argomento`, `etichette` | argomento principale ed eventuali secondari | assegnazione | AI |
| `fonte_principale` | id della fonte da cui viene il fatto | F3 | AI |
| `articoli` | id dei suoi articoli | tutto | script |
| `prima_uscita`, `ultima_uscita` | data e ora del primo e dell'ultimo articolo | F4, F7, V4 | script |
| `n_fonti`, `n_fonti_indipendenti`, `n_fonti_incomplete` | fonti diverse; fonti con informazioni proprie; fonti segnate incomplete | V1, F1 | script |
| `fonte_ufficiale`, `link_fonte_ufficiale` | `true` se esiste una fonte primaria ufficiale (atto, dato, comunicato), con il link | F2, B3 | AI |
| `lettura_automatica` | dal catalogo, per la fonte principale | F3 | script |
| `da_calendario` | `true` se era annunciata da un calendario ufficiale (uscite ISTAT, scadenze, CdM, scioperi) | F5 | AI |
| `fonte_semplice` | `true` se la fonte primaria è fatta di numeri o fatti brevi | F6 | AI |
| `rischio_legale` | `true` se almeno un articolo ha `rischi` | R1, B5 | script |
| `impatto` | voci da un elenco chiuso: soldi, scadenze, sicurezza, salute pubblica, spostamenti, servizi, diritti; `[]` se nessuna | V3 | AI |
| `versioni_diverse` | `true` se fonti di rilievo riportano opinioni o dati diversi | V5 | AI |
| `copertura_fatti_chiave` | quota delle sue fonti che riportano tutti i fatti chiave e il link alla fonte primaria | V2 | script |
| `fuori_copertura` | `true` se non è italiana, non ha aggancio italiano e non è un grande fatto internazionale | B1 | AI |
| `contenuto_vietato` | `true` se è gossip, promozione, consulenza finanziaria o medica | B2 | AI |

Se un giudizio dell'AI non si può dare, il campo vale `null`, non `false`.

### Articolo (`articoli.jsonl`)

| Campo | Contenuto | Serve a | Chi |
|---|---|---|---|
| `id`, `notizia_id`, `fonte_id`, `url` | identità | tutto | script |
| `titolo`, `titolo_vero` | il titolo, e `true` se è quello vero (non ricavato dal link) | raggruppamento | script |
| `anteprima` | le prime righe pubbliche, se ci sono; altrimenti `null` | giudizi dell'AI | script |
| `pubblicato_il` | data e ora di pubblicazione | F4, F7, V4 | script |
| `lingua` | it, en… | raggruppamento | script |
| `originale` | `true` se porta informazioni proprie, `false` se riprende un lancio d'agenzia o un'altra testata | F1 | AI |
| `link_fonte_primaria` | il link all'atto, al dato o al comunicato citato, se c'è | V2 | script + AI |
| `link_letto` | `true` se la pagina è stata controllata, quindi si sa se il link c'è o no | V2 | script |
| `tutti_fatti_chiave` | `true` se riporta tutti i fatti chiave del perimetro | V2 | AI |
| `versione` | breve sintesi della posizione o del dato riportato, quando le fonti non dicono la stessa cosa | V5 | AI |
| `rischi` | elenco: persone private, minori, vittime, indagine in corso, processo in corso, contenuti protetti; `[]` se nessuno | R1 | AI |

## 4. Requisiti di qualità per il pool vero

Ricavati dalle due prove della Bussola sul pool fittizio. Sotto queste soglie la Bussola funziona ancora, ma segna i risultati come incerti o "da verificare".

| Requisito | Soglia | Perché |
|---|---|---|
| Link alla fonte primaria controllato (`link_letto`) | almeno 80% delle coppie notizia-fonte | sotto, V2 è incerto e l'obiettivo Di spessore non dà risultati sicuri |
| Giudizi dell'AI compilati | almeno 80% delle notizie, per ogni campo; con prova sul 90% valgono "misurati" | sotto, la certezza del voto scende |
| Argomenti con un tema solo | nessun argomento "sacco" che ne unisce due | un argomento troppo generico va in cima alle classifiche e la Bussola non può accorgersene |
| Sotto-argomenti | sempre con `genitore`; `a_tempo` se legati a un periodo | senza, vengono esclusi per frequenza o competono con il genitore |
| Fonti incomplete | segnate `completa: false` | se pesano più del 25% degli articoli di un argomento, la certezza scende |
| Errori di assegnazione delle notizie | sotto il 5% | gli argomenti piccoli (meno di 30 notizie) sono i più fragili |
| Periodo | almeno 8 settimane di raccolta prima di usare la classifica | prima, frequenza (B4) e temi stagionali non sono affidabili |
| Mai dati inventati | nel pool di prova ogni elemento ha `"simulato": true` | il pool fittizio non deve mai finire nell'app |

## 5. Esempi

Una notizia:

```json
{"id": "N00001", "argomento": "T01", "etichette": [], "titolo": "Terremoto di magnitudo 4.2 nel Maceratese",
 "fonte_principale": "ingv", "articoli": ["A000001", "A000002"],
 "prima_uscita": "2026-11-17T12:03:54", "ultima_uscita": "2026-11-18T09:40:00",
 "n_fonti": 2, "n_fonti_indipendenti": 2, "n_fonti_incomplete": 0,
 "fonte_ufficiale": true, "link_fonte_ufficiale": "https://terremoti.ingv.it/event/...",
 "lettura_automatica": true, "da_calendario": false, "fonte_semplice": true,
 "rischio_legale": false, "impatto": ["sicurezza"], "versioni_diverse": false,
 "copertura_fatti_chiave": 0.5, "fuori_copertura": false, "contenuto_vietato": false}
```

Un articolo:

```json
{"id": "A000002", "notizia_id": "N00001", "fonte_id": "ansa", "url": "https://www.ansa.it/...",
 "titolo": "Scossa di terremoto nelle Marche, nessun danno", "titolo_vero": true,
 "anteprima": "Una scossa di magnitudo 4.2 è stata registrata alle 12.03...",
 "pubblicato_il": "2026-11-17T12:20:00", "lingua": "it", "originale": true,
 "link_fonte_primaria": null, "link_letto": true, "tutti_fatti_chiave": false,
 "versione": null, "rischi": []}
```

Esempi completi, con tutti i campi e molti casi diversi: `pool-fittizio/ideale/` e, con i difetti tipici, `pool-fittizio/realistico/`.
