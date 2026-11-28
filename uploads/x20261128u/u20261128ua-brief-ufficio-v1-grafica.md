# Ufficio digitale v1: la grafica 3D

*Brief per Claude in VS Code. Scritto il 28/11/2026 nella chat di brainstorming del progetto App notizie.*

## In una frase

Trasformare l'ufficio digitale v0 (oggi fatto di riquadri) in un **ufficio 3D in stile low-poly**: un palazzo che Andrea vede da fuori, gira con il mouse, e in cui entra stanza per stanza, con un **omino per ogni agente** che si comporta in base allo stato reale dell'agente nel database.

La struttura che c'è sotto (database Supabase, login, centralino, stati, agente di prova, GitHub Actions, Vercel) **resta com'è**. Cambia solo la facciata.

---

## 1. Regole di lavoro (valgono per tutto il brief)

1. **Prima di tutto leggi `docs/BRIEF.md` e `docs/STATO.md`** per sapere com'è fatta la v0 e dove siamo arrivati. Salva questo documento come `docs/BRIEF-GRAFICA.md` e aggiungi a `docs/STATO.md` una sezione "Grafica 3D" con l'elenco dei passi qui sotto.
2. **Un passo alla volta.** Spiega in due righe di italiano semplice cosa stai per fare, fallo, mostra ad Andrea la prova del passo e **aspetta la sua conferma** prima di andare avanti. Andrea non è uno sviluppatore.
3. **Lavora su un ramo separato**, `grafica-3d`, non su `main`. Così il sito attuale resta funzionante. Vercel crea in automatico un indirizzo di anteprima per ogni ramo: usalo per far vedere i progressi ad Andrea. Su `main` si unisce solo alla fine, quando Andrea approva.
4. **Non toccare il database**, salvo l'unica aggiunta facoltativa descritta nella sezione 4. Non toccare il repo della dashboard (`Smottolo/app-notizie-dashboard`).
5. **Tutto gratis.** Solo librerie open source e modelli 3D con licenza libera (CC0 o equivalente). Prima di scaricare un pacchetto di modelli, verifica sul sito dell'autore la licenza e scrivila in `docs/CREDITI.md`. Niente servizi a pagamento, niente generatori di immagini a pagamento.
6. **Sii efficiente.** Non rileggere tutto il codice a ogni passo: leggi solo i file che servono. Prima di una modifica grande (riorganizzare cartelle, cambiare librerie) chiedi ad Andrea.
7. **Alla fine di ogni passo:** commit sul ramo `grafica-3d` con un messaggio chiaro (es. "Grafica 3D, passo 2: palazzo con le stanze") e aggiornamento di `docs/STATO.md`.

---

## 2. Com'è fatto l'ufficio 3D

### Lo stile

- **Low-poly morbido**: forme semplici, angoli arrotondati, niente texture pesanti, colori pieni.
- **Palette chiara e calma, ispirata ad Apple**: pareti e pavimenti in toni neutri caldi (bianco sporco, grigio chiaro, legno chiaro), un colore d'accento diverso per ogni stanza, ombre morbide, luce calda.
- **Etichette pulite**: nomi delle stanze e degli agenti come testo sopra la scena (overlay HTML), in un font di sistema leggibile.
- Deve sembrare un **modellino curato su una scrivania**, non un videogioco caotico.

### Il palazzo, visto da fuori

- Un unico edificio a pianta aperta, **senza tetto e con le pareti frontali basse o semitrasparenti** (effetto "casa delle bambole", come in The Sims): da fuori si vede dentro ogni stanza.
- La **vista iniziale** è dall'alto e in diagonale, con tutto il palazzo inquadrato.
- Andrea può **ruotare, avvicinarsi e allontanarsi** con mouse o trackpad (e con le dita sul telefono), entro limiti che non facciano perdere l'orientamento: niente vista da sotto il pavimento, zoom con un minimo e un massimo.

### Le stanze

Le stanze vengono dalla tabella `stanze` e gli agenti dalla tabella `agenti`: **niente è scritto a mano nel codice**. Se domani si aggiunge un agente nel database, compare una nuova scrivania con il suo omino. Per ogni stanza definisci in un file di configurazione (`lib/ufficio3d/layout.ts`) solo posizione, dimensioni, colore d'accento e arredi speciali, collegati all'`id` della stanza:

| Stanza (`id`) | Come appare | Arredi speciali |
|---|---|---|
| Stanza di Andrea (`andrea`) | Ufficio del direttore, accogliente | Una **lavagna** sulla parete: cliccandola si apre la dashboard di progetto (https://smottolo.github.io/app-notizie-dashboard/) in una nuova scheda |
| Ufficio notizie (`notizie`) | Redazione con una scrivania per agente | Un grande schermo a parete (la "sala monitor" della Vedetta) |
| Caporedazione (`caporedazione`) | Stanza a vetri, rialzata o centrale, da cui si "vede" tutto | Un tavolo riunioni |
| Ufficio verifiche (`verifiche`) | Stanza ordinata, da laboratorio | Una lente d'ingrandimento o una bilancia decorativa sulla porta |
| Fabbrica (`fabbrica`) | La stanza **più grande**: una catena di produzione | Le postazioni degli agenti **in fila da sinistra a destra nell'ordine del campo `ordine`**, collegate da un nastro trasportatore o da frecce a terra |
| Sala prove (`prove`) | Stanzino piccolo e defilato | Nessuno |

### Gli omini

- **Un omino per ogni agente**, seduto o in piedi alla sua postazione, con il **nome sopra la testa**.
- Omini semplici e simpatici, low-poly, coerenti tra loro. Se il pacchetto lo permette, ognuno ha un colore o un dettaglio diverso.
- **Il comportamento dipende dal campo `stato`** della tabella `agenti`:

| Stato | Come si vede |
|---|---|
| `spento` | Omino seduto a testa bassa (dorme) o postazione vuota; monitor spento; luce della scrivania spenta |
| `in_attesa` | Omino seduto, fermo, con un piccolo movimento di respiro |
| `al_lavoro` | Omino che batte sulla tastiera; monitor acceso |
| `in_collaudo` | Come "al lavoro", con un piccolo cartello o badge giallo "in collaudo" |
| `errore` | Fumetto rosso con "!" sopra la testa |

- **Messaggi non letti per Andrea** (righe di `messaggi` con `a = 'andrea'` e `letto_il` vuoto): fumetto con una busta sopra la testa dell'agente mittente.
- I cambi di stato e i messaggi nuovi arrivano **in tempo reale**, usando la stessa iscrizione Realtime di Supabase già usata dalla v0: se uno stato cambia nel database, l'omino cambia entro pochi secondi, senza ricaricare la pagina.

### Le interazioni

- **Clic su una stanza** → la telecamera vola dolcemente dentro la stanza. Un pulsante "Torna al palazzo" riporta alla vista generale.
- **Clic su un omino** → si apre un **pannello laterale** con la sua scrivania: cosa fa, stato, ultimi lavori, ultimi prodotti e la conversazione, con la casella per scrivergli. Riusa i componenti della scrivania della v0, non riscriverli.
- **Clic sulla lavagna** nella stanza di Andrea → apre la dashboard in una nuova scheda.
- **Passando sopra** a stanze e omini, un leggero evidenziamento e il nome.

### Vista elenco

La vista a riquadri della v0 **resta disponibile** come "Vista elenco", con un interruttore in alto per passare da 3D a elenco. Serve su dispositivi lenti e quando si vuole andare veloce.

---

## 3. Scelte tecniche

- **Three.js** con **React Three Fiber** (`@react-three/fiber`) e **Drei** (`@react-three/drei`), nel sito Next.js esistente.
- La scena 3D gira solo nel browser: il componente va caricato come client component, con import dinamico e `ssr: false`.
- **Modelli 3D in formato GLB**, in `public/models/`, caricati con gli strumenti di Drei.
- **Modelli gratuiti con licenza libera**, per esempio i pacchetti di **Kenney** (kenney.nl) per mobili e uffici e i personaggi low-poly animati di **Quaternius** (quaternius.com). Verifica nomi dei pacchetti, contenuto e licenza sui siti ufficiali prima di usarli, e registra tutto in `docs/CREDITI.md`. Se un pacchetto non ha le animazioni che servono (seduto, battere sulla tastiera, dormire), usa animazioni semplici fatte nel codice (piccoli movimenti di testa e braccia) invece di comprare altro.
- **Leggerezza** (il Mac di Andrea è un MacBook Air M2 con 8 GB, e il sito deve girare anche sul telefono):
  - pochi poligoni, oggetti ripetuti (sedie, scrivanie) con istanze condivise;
  - densità dei pixel limitata (`dpr` massimo 2);
  - quando nessuno muove la telecamera e non cambia niente, la scena non ridisegna di continuo (`frameloop="demand"`, con ridisegno quando cambia uno stato o parte un'animazione);
  - una schermata di caricamento mentre arrivano i modelli.

---

## 4. L'unica aggiunta facoltativa al database

Per dare a ogni omino un aspetto suo senza scriverlo nel codice, si può aggiungere alla tabella `agenti` una colonna facoltativa:

```sql
alter table agenti add column aspetto jsonb;
-- esempio di valore: {"modello": "personaggio_03", "colore": "#7FB3D5"}
```

Se è vuota, l'omino prende un aspetto predefinito. Prepara il comando, spiegalo ad Andrea e fallo eseguire a lui nello SQL Editor di Supabase solo quando arrivi al passo degli omini.

---

## 5. I passi, in ordine

Ogni passo finisce con una **prova** che Andrea vede sull'indirizzo di anteprima di Vercel del ramo `grafica-3d` (o in locale con `npm run dev`). Non si passa al successivo senza la sua conferma.

**Passo 1. Preparazione.** Crea il ramo `grafica-3d`, installa `three`, `@react-three/fiber` e `@react-three/drei`, crea la pagina della vista 3D con l'interruttore 3D/elenco.
*Prova:* nella vista 3D si vede un pavimento con una luce, e lo si può ruotare e zoomare con il mouse.

**Passo 2. Il palazzo vuoto.** Le stanze lette dal database, come volumi semplici con pareti basse, colori d'accento ed etichette. Clic su una stanza → la telecamera ci vola dentro; "Torna al palazzo" riporta indietro.
*Prova:* si vede il palazzo intero con le 6 stanze, e si entra ed esce da ognuna.

**Passo 3. L'arredamento.** Scarica e registra i modelli gratuiti, metti le scrivanie (una per agente, nell'ordine giusto), la lavagna cliccabile, lo schermo dell'Ufficio notizie, il tavolo della Caporedazione e il nastro della Fabbrica.
*Prova:* ogni stanza è arredata; la Fabbrica mostra le postazioni in fila; la lavagna apre la dashboard.

**Passo 4. Gli omini.** Un omino per agente, con nome, comportamento in base allo stato e aggiornamento in tempo reale. Se serve, qui si aggiunge la colonna `aspetto`.
*Prova:* Andrea cambia a mano lo stato di un agente nel Table Editor di Supabase (per esempio la Vedetta da `spento` ad `al_lavoro`) e vede l'omino cambiare sul sito entro pochi secondi, senza ricaricare.

**Passo 5. Le interazioni.** Pannello laterale con la scrivania al clic su un omino, fumetto della busta per i messaggi non letti, evidenziamento al passaggio del mouse.
*Prova:* Andrea scrive all'agente di prova dal pannello, lancia il workflow su GitHub Actions e vede comparire la busta sopra l'omino dell'agente di prova quando arriva la risposta.

**Passo 6. Rifinitura.** Luci e colori, transizioni morbide, schermata di caricamento, controlli touch sul telefono, controllo della leggerezza.
*Prova:* l'ufficio si apre in modo fluido sul Mac e sul telefono di Andrea.

**Passo 7. Chiusura.** Quando Andrea approva l'anteprima, unisci `grafica-3d` su `main`. Aggiorna `README.md` (come aggiungere una stanza, un arredo o un aspetto per un omino), `docs/STATO.md` e `docs/CREDITI.md`.
*Prova:* l'indirizzo principale del sito mostra l'ufficio 3D, e la vista elenco funziona ancora.

---

## 6. Cosa NON fare in questo lavoro

- Non cambiare database, login, centralino, agente di prova o workflow di GitHub Actions (salvo la colonna facoltativa `aspetto`).
- Non costruire agenti nuovi: gli omini mostrano gli agenti che ci sono già.
- Non usare modelli, font o immagini a pagamento o con licenze poco chiare.
- Non unire su `main` senza l'approvazione di Andrea.

## 7. Controllo finale

- [ ] Il palazzo si vede da fuori, si ruota, si zooma e si entra in ogni stanza.
- [ ] Stanze e omini vengono dal database: aggiungendo un agente nella tabella compare il suo omino.
- [ ] Ogni stato ha un aspetto diverso, e i cambi arrivano in tempo reale.
- [ ] Clic su un omino → scrivania con conversazione; i messaggi non letti mostrano la busta.
- [ ] La lavagna apre la dashboard.
- [ ] La vista elenco funziona ancora.
- [ ] Il sito resta fluido sul MacBook Air e sul telefono.
- [ ] `docs/CREDITI.md` elenca tutti i modelli usati con la loro licenza.
- [ ] Nessuna chiave segreta nel codice; il repo resta privato.
