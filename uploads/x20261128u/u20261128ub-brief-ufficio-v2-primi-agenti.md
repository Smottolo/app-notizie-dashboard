# Ufficio digitale v2: i primi agenti veri (Bussola e Vedetta)

*Brief per Claude in VS Code. Scritto il 28/11/2026 nella chat di brainstorming del progetto App notizie.*

## In una frase

Far diventare due omini dell'ufficio degli **agenti che lavorano davvero**: la **Bussola**, da provare subito sul pool fittizio, e la **Vedetta**, che deve iniziare la raccolta quotidiana **da domattina alle 7 circa**. Mentre lavorano, i loro omini si muovono, i risultati compaiono sulle scrivanie, e Andrea può farli partire con un pulsante dall'ufficio.

Nessuno dei due usa l'intelligenza artificiale: sono script. Quindi **non consumano l'abbonamento Claude**. Gli agenti con AI verranno dopo, con lo stesso schema.

---

## 1. Regole di lavoro

1. **Leggi prima `docs/BRIEF.md`, `docs/BRIEF-GRAFICA.md` e `docs/STATO.md`.** Salva questo documento come `docs/BRIEF-AGENTI.md` e aggiungi a `docs/STATO.md` una sezione "Primi agenti" con i passi qui sotto.
2. **Un passo alla volta**, spiegando in due righe di italiano semplice, con la prova finale e la **conferma di Andrea** prima del passo successivo.
3. **Priorità:** i passi 1-4 servono perché la Vedetta parta domattina. Se il tempo stringe, fai prima quelli e lascia i passi 5-7 a dopo.
4. **Tutto gratis**: niente servizi a pagamento. GitHub Actions nel repo privato ha una quota mensile: ogni workflow deve avere `timeout-minutes` e girare solo quando serve.
5. **Chiavi solo nei posti giusti** (vedi "Le chiavi" in `docs/BRIEF.md`). La nuova chiave di questo brief (il token GitHub della sezione 6) va **solo** nelle variabili d'ambiente di Vercel, mai nel codice né nel browser.
6. **Non toccare** il repo della dashboard (`Smottolo/app-notizie-dashboard`) e la cartella del pool sul Mac (`~/app-notizie/pool-notizie`): da lì si **copia** quello che serve, senza modificarlo.
7. Commit alla fine di ogni passo e aggiornamento di `docs/STATO.md`.

---

## 2. Come si collega tutto

| Dove | Cosa succede |
|---|---|
| Chat su Claude (progetto App notizie) | Si progettano gli agenti: documenti di brainstorming e file di istruzioni |
| Repo `app-notizie-ufficio` | Vive il codice di ogni agente, in `agenti/<id>/`, con le sue istruzioni |
| GitHub Actions | Fa girare gli agenti: a orario, oppure quando Andrea preme "Avvia" nell'ufficio |
| Supabase | Riceve stato, lavori, prodotti e messaggi di ogni agente |
| Ufficio (Vercel) | Mostra tutto: l'omino si muove, i risultati compaiono sulla scrivania |

**Il pezzo chiave è una piccola libreria comune** (`agenti/comune/ufficio.py`) che tutti gli agenti usano per parlare con l'ufficio. Così ogni nuovo agente, anche futuro e con AI, si collega allo stesso modo.

---

## 3. La libreria comune

File `agenti/comune/ufficio.py`, in Python, con la libreria `supabase`. Legge `SUPABASE_URL` e `SUPABASE_SERVICE_KEY` dalle variabili d'ambiente (in GitHub Actions arrivano dai segreti già creati per l'agente di prova; sul Mac da un file `.env` nella cartella `agenti/`, escluso da git).

Funzioni minime:

| Funzione | Cosa fa |
|---|---|
| `inizia_lavoro(agente_id, riassunto)` | Crea una riga in `lavori` con esito `in_corso`, mette l'agente su `al_lavoro`, aggiorna `ultimo_giro`. Restituisce l'id del lavoro |
| `aggiorna_lavoro(lavoro_id, riassunto=None, dettagli=None)` | Aggiorna il lavoro in corso (per esempio "fonti lette: 40/83") |
| `scrivi_prodotto(agente_id, lavoro_id, tipo, titolo, contenuto)` | Salva un risultato in `prodotti` |
| `scrivi_messaggio(da, a, testo, risposta_a=None)` | Scrive nel centralino |
| `leggi_messaggi(agente_id)` | Restituisce i messaggi non letti indirizzati all'agente (o a `tutti`) e li segna come letti |
| `chiudi_lavoro(lavoro_id, esito, riassunto, stato_finale)` | Chiude il lavoro (`ok` o `errore`) e rimette l'agente nello stato finale (di solito `in_attesa`) |

Regola per tutti gli agenti: **se qualcosa va storto**, il lavoro si chiude con esito `errore`, l'agente va in stato `errore` e scrive ad Andrea un messaggio breve che spiega cosa è successo. Mai lasciare un agente "al lavoro" per sempre: usa `try/finally`.

L'agente di prova va riscritto per usare la libreria, come primo esempio.

---

## 4. La Bussola sul pool fittizio

**Cosa c'è già:** nella cartella `~/app-notizie/pool-notizie` ci sono il pool fittizio (`pool-fittizio/ideale/` e `pool-fittizio/realistico/`, circa 85 MB in tutto) e lo script che calcola i voti (`bussola_voti.py`). Le istruzioni dell'agente sono nel documento di progetto `agenti/bussola-agente.md` (Andrea te lo passa se non lo trovi).

**Cosa fare:**

1. Copia nel repo, in `agenti/bussola/`, lo script dei voti e quello che gli serve, senza cambiarne la logica. Copia le istruzioni come `agenti/bussola/ISTRUZIONI.md`.
2. Copia il pool fittizio **ideale** in `dati/pool-fittizio/ideale/`. Nessun file su GitHub può superare 100 MB: se serve, tieni compresso `articoli.jsonl.gz`. Il pool realistico si aggiunge solo se ci sta senza problemi. Il repo è privato, e comunque il pool è segnato come fittizio.
3. Scrivi `agenti/bussola/agente.py`, che:
   - chiama `inizia_lavoro("bussola", ...)`;
   - lancia il calcolo dei voti sul pool indicato, con l'**obiettivo** scelto (Facili, Di tendenza, Di spessore, Di servizio, Bilanciato; predefinito Facili);
   - salva un prodotto di tipo `classifica` con: obiettivo, data, pool usato, e per ogni argomento nome, punteggio, classe, certezza ed eventuali segnalazioni ("da verificare");
   - chiude il lavoro con un riassunto tipo "Classifica Facili: 30 argomenti, primi 3: …" e torna `in_attesa`.
4. Workflow `.github/workflows/bussola.yml`: **solo a mano** (Run workflow o pulsante "Avvia" dell'ufficio), con due input: `obiettivo` e `pool` (`ideale` o `realistico`). `timeout-minutes: 15`.
5. Nella **scrivania** dell'ufficio, un prodotto di tipo `classifica` si mostra come **tabella ordinata** (posizione, argomento, punteggio, classe, certezza), non come testo JSON. Per i tipi di prodotto senza una vista dedicata, mostra il JSON in modo leggibile.

---

## 5. La Vedetta: raccolta quotidiana

Per ora la Vedetta fa **solo la parte "robot"**: ogni mattina legge le fonti e salva cosa è uscito. Raggruppamento in notizie, ricerca all'indietro e segnale delle notizie lampo verranno dopo, con un brief a parte.

**Cosa c'è già:** nella cartella `~/app-notizie/pool-notizie` ci sono l'elenco delle fonti con RSS funzionante (83) e gli script del test di ottobre. Cerca l'elenco delle fonti (foglio o file con nome, id, URL dei feed, tipo, regole di riuso) e chiedi conferma ad Andrea su quale file usare prima di copiarlo.

**Regole sulle fonti** (decise da Andrea, vanno rispettate):
- le fonti a pagamento si elencano ma **non si raccolgono**;
- delle fonti con registrazione si usano **solo le parti pubbliche** (titoli, anteprime, RSS), mai accessi con account;
- si salvano titolo, link, fonte, data e ora di pubblicazione e l'anteprima pubblica se c'è. **Niente testo completo** in questa fase;
- richieste educate: un'intestazione `User-Agent` che identifichi il progetto, una pausa tra una fonte e l'altra, nessun tentativo ripetuto aggressivo.

**Cosa fare:**

1. Copia l'elenco delle fonti in `agenti/vedetta/fonti.json` (o `.csv`).
2. Scrivi `agenti/vedetta/agente.py`, che:
   - chiama `inizia_lavoro("vedetta", ...)`;
   - legge ogni feed (libreria `feedparser`), con un tempo massimo per fonte, e tiene il conto di fonti riuscite e fallite, aggiornando il lavoro ogni tanto ("fonti lette: 40/83");
   - toglie i doppioni (stesso link già salvato nei giorni precedenti);
   - salva gli articoli del giorno in `dati/vedetta/AAAA/MM/AAAA-MM-GG.jsonl.gz` nel repo, con un commit fatto dal workflow;
   - salva un prodotto di tipo `raccolta` con: data, articoli nuovi, fonti riuscite, fonti fallite (con il motivo), e i 10 titoli ripresi da più fonti diverse;
   - chiude il lavoro con un riassunto tipo "Raccolti 1.240 articoli da 79 fonti su 83, 4 in errore" e torna `in_attesa`;
   - se più di un terzo delle fonti fallisce, scrive un messaggio ad Andrea.
3. Workflow `.github/workflows/vedetta.yml`:
   - ogni giorno alle **7 circa ora italiana**. GitHub usa l'ora UTC: in inverno le 7:07 italiane sono le `7 6 * * *`, in estate (ora legale) le 7:07 sono le `7 5 * * *`. Usa un minuto diverso da 0, perché a inizio ora GitHub è più affollato e può ritardare;
   - anche a mano (Run workflow e pulsante "Avvia");
   - permesso di scrivere nel repo (`permissions: contents: write`) per il commit dei dati;
   - `timeout-minutes: 20`.
4. Nella scrivania, un prodotto `raccolta` si mostra come scheda leggibile: numeri principali, fonti in errore, titoli più ripresi.

**Perché i dati nel repo e non in Supabase:** Supabase gratuito ha 500 MB, che vanno lasciati a stati, lavori, prodotti e messaggi. I file compressi del giorno pesano poco e restano nel repo privato.

---

## 6. Il pulsante "Avvia" nell'ufficio

Per far partire un agente dall'ufficio, senza aprire GitHub.

1. Nella scrivania di un agente che ha un workflow (per ora `prova`, `bussola`, `vedetta`) compare il pulsante **Avvia**. Per la Bussola, prima di partire si scelgono obiettivo e pool.
2. Il pulsante chiama una funzione **lato server** del sito (per esempio `app/api/avvia/route.ts`), che:
   - controlla che chi chiede sia Andrea con login valido;
   - controlla che l'agente sia in un elenco di agenti avviabili (agente → file del workflow), scritto nel codice;
   - chiede a GitHub di far partire quel workflow (API GitHub, `workflow_dispatch`), passando gli input.
3. Serve un **token GitHub** che possa solo avviare i workflow di questo repo. **Andrea** lo crea con la tua guida, clic per clic: GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token; accesso solo al repo `app-notizie-ufficio`; permesso **Actions: Read and write** (più Metadata in sola lettura, che GitHub aggiunge da solo); scadenza un anno.
4. Il token va **solo** nelle variabili d'ambiente di Vercel, con un nome senza `NEXT_PUBLIC_` (per esempio `GITHUB_TOKEN_AGENTI`), così resta sul server. Poi si rifà il deploy.
5. Dopo il clic, l'ufficio mostra "Avvio richiesto…". L'omino passa ad "al lavoro" appena l'agente parte davvero, di solito entro un minuto.

---

## 7. I passi, in ordine

**Passo 1. Libreria comune.** Scrivi `agenti/comune/ufficio.py` e riscrivi l'agente di prova per usarla.
*Prova:* Run workflow dell'agente di prova: l'omino passa ad "al lavoro" e poi torna "in attesa", con un lavoro chiuso con esito ok.

**Passo 2. Vedetta, preparazione.** Trova e copia l'elenco delle fonti (con conferma di Andrea), aggiungi la riga della Vedetta se manca nel database e scrivi `agenti/vedetta/agente.py`. Fallo girare **una volta sul Mac** per controllare che legga le fonti.
*Prova:* sul Mac compare il riepilogo: quante fonti lette, quante fallite, quanti articoli.

**Passo 3. Vedetta su GitHub Actions.** Workflow con orario delle 7 circa, avvio manuale e commit dei dati.
*Prova:* Run workflow a mano: l'omino della Vedetta lavora, nel repo compare il file del giorno, sulla scrivania c'è il prodotto `raccolta` con i numeri.

**Passo 4. Pronta per domattina.** Controlla l'orario del workflow e lo stato `in_attesa` della Vedetta.
*Prova:* la mattina dopo, verso le 7-7:30, la Vedetta ha girato da sola. Se GitHub ha ritardato, è normale fino a mezz'ora circa.

**Passo 5. Bussola.** Copia script, istruzioni e pool fittizio, scrivi `agenti/bussola/agente.py` e il workflow con gli input, e la vista a tabella della classifica.
*Prova:* Run workflow con obiettivo Facili e pool ideale: l'omino della Bussola lavora, poi sulla sua scrivania compare la classifica a tabella. Andrea la confronta con quella ottenuta nei collaudi precedenti.

**Passo 6. Pulsante Avvia.** Funzione lato server, token creato da Andrea e salvato in Vercel, pulsanti nelle scrivanie.
*Prova:* dall'ufficio, sul telefono, Andrea avvia la Bussola con obiettivo "Di tendenza" e vede comparire la nuova classifica.

**Passo 7. Chiusura.** Aggiorna `README.md`, spiegando come si aggiunge un agente nuovo usando la libreria comune, e `docs/STATO.md`.

---

## 8. Cosa NON fare

- Non usare l'intelligenza artificiale in questi due agenti.
- Non salvare testi completi degli articoli.
- Non raccogliere da fonti a pagamento o con accesso tramite account.
- Non cambiare la logica di calcolo della Bussola: la si copia così com'è.
- Non mettere il token GitHub o la chiave riservata di Supabase nel codice o nel browser.

## 9. Controllo finale

- [ ] L'agente di prova, la Vedetta e la Bussola usano tutti la libreria comune.
- [ ] Mentre lavorano, i loro omini sono "al lavoro"; alla fine tornano "in attesa", o vanno in "errore" con un messaggio ad Andrea.
- [ ] La Vedetta gira da sola ogni mattina verso le 7 e salva i dati del giorno nel repo.
- [ ] La Bussola produce la classifica sul pool fittizio, con l'obiettivo scelto, e la scrivania la mostra a tabella.
- [ ] Il pulsante Avvia funziona dall'ufficio, anche dal telefono.
- [ ] Nessuna chiave nel codice; token GitHub solo su Vercel; repo privato.
