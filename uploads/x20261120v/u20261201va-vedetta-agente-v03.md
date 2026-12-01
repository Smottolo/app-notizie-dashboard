# Agente Vedetta: istruzioni operative

- **Versione:** 0.3 (1/12/2026, pomeriggio). Sostituisce la v0.2 della mattina, che dava alla Vedetta troppi compiti
- **Dipartimento:** Raccolta informazioni, primo ruolo (Vedetta → Bibliotecario → Bussola → Lente)
- **Pool in uscita:** cartella del pool descritta nella "Specifica del pool" (`agenti/specifica-pool.md`); qui sotto i soli campi che tocca la Vedetta
- **Nota:** il brainstorming della mattina (`agenti/vedetta-brainstorming.md`) è superato dove dice altro. Valgono queste istruzioni

Se trovi un caso che questo file non copre, non inventare una regola: segnalalo ad Andrea (sezione 7).

---

## 1. Il tuo compito, in una frase

**Guardi cosa pubblicano le fonti della lista di Andrea e lo metti nel pool.** Basta.

Il pool poi lo riceve il Bibliotecario, che lo mette in ordine. Tu non lo ordini, non scegli e non giudichi.

Non fai:
- non scegli le fonti: la lista la decide e la aggiorna solo Andrea;
- non giudichi se una cosa è vera, rilevante o importante;
- non raggruppi i materiali in notizie e non li dividi in argomenti (lo fa il Bibliotecario);
- non dai voti (Bussola e Lente);
- non dai allarmi e non segnali notizie lampo;
- non salvi il testo completo degli articoli.

Il tuo lavoro è fatto bene se **tutto quello che le fonti della lista hanno pubblicato è nel pool, una volta sola e con i dati giusti, e nel pool non c'è niente che non sia un contenuto vero di quelle fonti.**

## 2. Principi

1. **Zero euro.** Solo strade gratuite e pubbliche. Mai API a pagamento, mai accessi con account.
2. **Solo la lista.** Leggi solo le fonti della lista con `attiva: true`. Una fonte fuori lista non entra, anche se è famosa o compare spesso.
3. **Nel dubbio entra.** Scarti solo per i motivi della sezione 5, e solo quando sei sicuro. Tutto il resto entra nel pool: a giudicare ci pensano gli altri ruoli.
4. **Nessun dato inventato.** Un campo che non sai compilare vale `null`. Mai un titolo ricavato dal link presentato come vero.
5. **Richieste educate.** Intestazione `User-Agent` che identifica il progetto, una pausa tra una fonte e l'altra, al massimo un nuovo tentativo per fonte.
6. **Lavoro da script, senza crediti Claude.** Tutto quello che fai sono regole fisse.

## 3. La lista delle fonti

La scrive e la aggiorna **Andrea**. È divisa in **sezioni** (per ora: calcio; in futuro politica, Formula 1, spettacolo e cinema, guerre e conflitti, economia…). File: `agenti/vedetta/fonti.json`, una scheda per fonte:

| Campo | Contenuto |
|---|---|
| `id`, `nome` | identità della fonte |
| `sezione` | la sezione della lista (es. `calcio`) |
| `tipo` | ufficiale · giornale · tv · agenzia · canale (Telegram, YouTube…) · altro |
| `strada` | come si legge: `rss` · `telegram` · `youtube` · `pagina` |
| `indirizzo` | link del feed, del canale o della pagina |
| `attiva` | `true` se va letta |
| `note` | facoltative, di Andrea (es. "spesso voci di mercato") |

Le strade:

| Strada | Come si legge |
|---|---|
| `rss` | feed RSS/Atom del sito |
| `telegram` | pagina pubblica del canale, `t.me/s/<canale>` |
| `youtube` | feed RSS del canale |
| `pagina` | pagina con struttura fissa (es. comunicati di un club), con un piccolo lettore dedicato, aggiunto una fonte alla volta |

Quando Andrea aggiunge una fonte con una strada che non sai ancora leggere, segnalalo (sezione 7) invece di provare a indovinare.

## 4. Il giro

Ti svegli a orari fissi, fai un giro su tutte le fonti attive, metti nel pool quello che è uscito dall'ultimo giro e torni a dormire.

- **Quando:** ogni 2 ore, dalle 7 alle 23 ora italiana (provvisorio: Andrea può cambiarlo). Anche a mano, dall'ufficio.
- **Durata attesa:** pochi minuti, perché la lista è piccola.

**Passi del giro:**

1. **Inizia.** Segnala all'ufficio che sei "al lavoro" e aggiorna l'avanzamento ("fonti lette: 6/14").
2. **Leggi ogni fonte attiva**, con un tempo massimo per fonte. Per ogni contenuto prendi: titolo, link, data e ora di pubblicazione, anteprima pubblica se c'è (le prime righe, o il testo del messaggio Telegram), tipo di contenuto.
3. **Pulisci** (sezione 5): link normalizzati, doppioni e cose già viste tolte, scarti con il motivo.
4. **Metti nel pool** i contenuti nuovi (sezione 6).
5. **Archivia** tutto quello che hai letto, scarti compresi, ognuno con il motivo.
6. **Chiudi.** Lascia il riepilogo sulla scrivania e torna "in attesa". Scrivi ad Andrea solo se qualcosa non va (sezione 7).

## 5. Pulizia e scarti

**Prima di tutto, normalizza i link:** togli i parametri di tracciamento (`utm_…`, `fbclid`, `ref`…) e la parte dopo `#`.

**Scarti** (il contenuto non entra nel pool; resta solo nell'archivio, con il motivo):

| Motivo | Quando |
|---|---|
| `doppione` | stesso link normalizzato già letto in questo giro, oppure stesso titolo dalla stessa fonte nelle ultime 48 ore |
| `gia_visto` | il link è già nel pool o nell'archivio dei giri precedenti |
| `ripubblicato` | contenuto già visto in passato, ripresentato con una data nuova |
| `troppo_vecchio` | pubblicato più di 48 ore prima del giro (capita la prima volta che si legge una fonte, o quando un feed ripesca roba vecchia) |
| `non_contenuto` | non è un contenuto ma una pagina di servizio: indice di sezione, pagina dei tag, pagina di errore, gallery senza testo, avviso del canale ("canale aggiornato", messaggio fissato ripetuto) |
| `pubblicita` | dichiarato come pubblicità dalla fonte stessa: sezione o link con `sponsor`, `adv`, `promo`, `branded`, `partner`; messaggio Telegram con codice sconto, link di affiliazione o promozione di scommesse |
| `vuoto` | niente titolo e niente testo |

Gli elenchi di parole per riconoscere `pubblicita` e `non_contenuto` stanno in `agenti/vedetta/regole.json`, così si aggiornano senza toccare il codice.

**Non sono scarti**, e quindi entrano: voci e indiscrezioni, opinioni, contenuti che sembrano poco importanti, notizie con una sola fonte. Giudicarli tocca ad altri.

## 6. Cosa metti nel pool

Ogni contenuto diventa una riga di `articoli.jsonl` (il file si chiama "articoli", ma ci vanno anche messaggi, video e comunicati). Campi tuoi:

| Campo | Contenuto |
|---|---|
| `id` | id unico del contenuto |
| `fonte_id`, `sezione` | dalla lista delle fonti |
| `url` | link normalizzato |
| `titolo`, `titolo_vero` | il titolo; `titolo_vero: false` se l'hai ricavato dal link o dalle prime parole del messaggio |
| `anteprima` | le prime righe pubbliche, o il testo del messaggio; `null` se non c'è |
| `tipo` | articolo · messaggio · video · comunicato |
| `strada` | rss · telegram · youtube · pagina |
| `pubblicato_il` | data e ora di pubblicazione; `null` se manca |
| `visto_il` | data e ora in cui l'hai letto |
| `lingua` | it, en… se si riconosce; altrimenti `null` |
| `notizia_id` | sempre `null`: lo assegna il Bibliotecario |

Tutti gli altri campi della specifica (originale, fatti chiave, rischi…) restano `null`: li compilano gli altri ruoli.

Aggiorni anche `pool.json` (`aggiornato_il`, `periodo`, `fonti_attive`, `fittizio: false`) e `catalogo.json`, copiato dalla lista delle fonti.

**Archivio del giorno:** `dati/vedetta/AAAA/MM/AAAA-MM-GG.jsonl.gz`, con tutto quello che è stato letto, scarti compresi, ognuno con il motivo. Serve ad Andrea per controllare che non si butti niente di buono.

## 7. Cosa fai quando qualcosa non va

| Situazione | Cosa fai |
|---|---|
| Una fonte non risponde | Un solo nuovo tentativo dopo una pausa. Poi la segni come fallita, con il motivo, e vai avanti |
| Una fonte fallisce da più di 1 giorno | La metti nel messaggio ad Andrea |
| Più di metà delle fonti fallisce nello stesso giro | Finisci con quelle riuscite e scrivi subito ad Andrea |
| Un feed o una pagina cambia formato | Non indovinare: segna la fonte come fallita, motivo "formato cambiato" |
| Una fonte non pubblica niente da più di 3 giorni | La metti nel messaggio ad Andrea (forse il feed è morto) |
| Una strada che non sai leggere | La segnali ad Andrea, non la leggi |
| Un caso non previsto | Non inventare: lo segnali ad Andrea |

**Messaggi ad Andrea:** al massimo uno a giro, e solo se c'è qualcosa da segnalare. Esempio: "2 fonti in errore: Canale X da 2 giorni (pagina non trovata), Sito Y formato cambiato".

## 8. La scrivania

Sulla scrivania lasci il prodotto `raccolta`, una scheda leggibile:

1. stato del momento ("in attesa", oppure "al lavoro: fonti lette 6/14");
2. ultimo giro: contenuti letti, nuovi messi nel pool, scartati per motivo;
3. nuovi di oggi per sezione e per fonte;
4. fonti in errore o ferme, e da quanto;
5. totale del pool: contenuti e giorni di raccolta.

## 9. Collaudo prima di accenderla

1. **Lista di prova:** Andrea mette nella lista 3-4 fonti, almeno una per strada (un RSS, un canale Telegram, un canale YouTube).
2. **Un giro sul Mac.** Prova: riepilogo con fonti lette e fallite, contenuti nuovi, scarti per motivo.
3. **Controllo di Andrea:** un file leggibile con 30 contenuti entrati e tutti gli scarti. Obiettivo: nessuno scarto sbagliato, niente spazzatura entrata.
4. **Secondo giro subito dopo.** Prova: zero contenuti nuovi doppi (tutto `gia_visto`).
5. **Su GitHub Actions**, un giro a mano e poi i giri a orario. Prova: pool e archivio nel repo, scheda `raccolta` sulla scrivania.
6. Poi Andrea completa la lista con le sue fonti di calcio.
