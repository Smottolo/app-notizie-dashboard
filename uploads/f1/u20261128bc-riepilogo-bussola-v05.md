# Bussola v0.5 sul pool fittizio v0.2: riepilogo (28/11/2026)

Fatto da Claude in chat su richiesta di Andrea: niente perle, niente Facili, Bussola usata come se l'app fosse vera.
Regole: `bussola/REGOLE-BUSSOLA-v0.5.md`. Script: `bussola/bussola.py` (la v0.4 resta in `bussola/bussola_v04.py`).
Rigenerare tutto: `.venv/bin/python scripts/genera_pool_fittizio.py`, poi `.venv/bin/python bussola/bussola.py pool-fittizio/ideale` e lo stesso con `pool-fittizio/realistico`.

## In breve

- **La Bussola v0.5 funziona.** Sul pool ideale le scelte hanno senso per ogni obiettivo e le
  classifiche sono stabili (da 0 a 5 argomenti instabili su 23, prima erano fino a 20 su 26).
- **Sul pool realistico la scelta resta la stessa in 3 obiettivi su 5.** Nei due che cambiano:
  - *Bilanciato*: nel realistico Alluvioni (F 58,9) supera Inflazione (58,7) per due decimi.
    È un pareggio di fatto, non un errore: i due argomenti valgono lo stesso.
  - *Di spessore*: il 30% dei link alla fonte primaria non è stato letto, quindi V2 (che pesa 30)
    è incerto per tutti e nessun argomento arriva a C ≥ 0,8. La Bussola sceglie comunque
    Terremoti ma lo segna "da verificare". È il comportamento giusto: con dati incompleti dice
    che non è sicura invece di inventare.
- **Quello che resta da sistemare riguarda il pool, non la Bussola**: vedi le indicazioni per la
  Vedetta qui sotto.

## Cosa è cambiato rispetto alla prova v0.4

| Lamentela della prova v0.4 | Cosa ho fatto |
|---|---|
| Perle e argomenti palestra | Tolti, insieme all'obiettivo Facili (decisione di Andrea) |
| V2 gonfiato dai link persi | Nel pool c'è `link_letto`: V2 si conta solo dove il link è stato letto |
| Certezza uguale per tutti | Ora dipende dai dati dell'argomento (dato mancante oltre il 20%, fonti incomplete oltre il 25%) |
| Classifiche fuori ordine per i pareggi | Pareggi solo a F uguale (un decimale) |
| Robustezza che misurava l'obiettivo | Ora varia i pesi dell'obiettivo (±20%) e i voti meno sicuri (±1): da 38 a 52 scenari per argomento |
| B5 solo con due obiettivi | Vale con tutti |
| B4 diverso da "meno di una notizia al mese" | Soglia a 12 notizie l'anno |
| Sotto-argomento a tempo escluso / in concorrenza con il genitore | `a_tempo` nel pool; i sotto-argomenti vanno in un elenco a parte |
| Nessun candidato = nessuna risposta | Se i candidati sono meno di 3, la Bussola sceglie il migliore "da verificare" |
| La Bussola scriveva dentro il pool | Ora il pool si legge soltanto |
| V4 legato ai 12 mesi | Usa la media mensile del periodo del pool: funziona anche con poche settimane |

Provato e tolto: un avviso per gli argomenti "troppo larghi" basato sul numero di notizie.
Segnalava argomenti sani (Calcio, Intelligenza artificiale) e non quello sbagliato ("Conti
pubblici e pensioni"). Un argomento troppo generico non si riconosce contando: va evitato quando
si costruisce il pool.

## Indicazioni per il pool vero (cioè per la Vedetta)

1. **Link alla fonte primaria letto in almeno l'80% delle coppie notizia-fonte**, e segnato
   `link_letto`. Sotto, V2 diventa incerto e l'obiettivo Di spessore non dà risultati sicuri.
2. **Giudizi dell'AI compilati in almeno l'80% delle notizie** per ogni campo (fonte ufficiale,
   calendario, fonte semplice, impatto, versioni diverse, rischio legale).
3. **Argomenti con un tema solo.** "Conti pubblici e pensioni" (due argomenti uniti) sale in
   cima a 3 classifiche su 5 e la Bussola non può accorgersene. La Vedetta deve controllare la
   coerenza quando crea o aggiorna un argomento e dividere quelli che hanno due temi.
4. **Sotto-argomenti sempre con `genitore`**, e con `a_tempo` se legati a un periodo (uno
   sciopero, un torneo).
5. **Fonti incomplete segnate nel catalogo** (`completa: false`): se pesano più del 25% degli
   articoli di un argomento, la certezza scende da sola.
6. **Assegnazione delle notizie agli argomenti**: con il 5% di errori i voti degli argomenti
   grandi tengono; quelli piccoli (meno di 30 notizie) cambiano di più.
7. **Quanto pool serve prima di usare la Bussola**: i calcoli funzionano su qualsiasi periodo,
   ma B4 (12 notizie l'anno) e i temi stagionali hanno senso solo con qualche mese di dati.
   Proposta: almeno 8 settimane di raccolta prima di fidarsi della classifica.

## La scelta della Bussola, ideale e realistico

| Obiettivo | Pool ideale | Pool realistico | Uguale? |
|---|---|---|---|
| Bilanciato | Inflazione e prezzi (F 63,2) | Alluvioni e maltempo (F 58,9) | no |
| Di tendenza | Legge elettorale ed elezioni (F 76,0) | Legge elettorale ed elezioni (F 76,0) | sì |
| Di spessore | Inflazione e prezzi (F 54,3) | Terremoti (F 48,4) — **da verificare** | no |
| Di servizio | Inflazione e prezzi (F 76,5) | Inflazione e prezzi (F 75,4) | sì |
| Di confronto | Trump e politica degli Stati Uniti (F 73,1) | Trump e politica degli Stati Uniti (F 73,1) | sì |

## I primi 5 per obiettivo (P · C · F · classe · robusto)

**Bilanciato**

| # | Ideale | Realistico |
|---|---|---|
| 1 | Inflazione e prezzi · 73,0 · 0,87 · 63,2 · A · sì | Alluvioni e maltempo · 71,0 · 0,83 · 58,9 · A · sì |
| 2 | Manovra e conti pubblici · 71,5 · 0,87 · 61,9 · A · sì | Inflazione e prezzi · 70,8 · 0,83 · 58,7 · A · no |
| 3 | Alluvioni e maltempo · 71,0 · 0,87 · 61,5 · A · sì | Conti pubblici e pensioni · 70,2 · 0,83 · 58,3 · A · no |
| 4 | Virus, vaccini e influenza · 69,0 · 0,87 · 59,8 · B · sì | Virus, vaccini e influenza · 69,0 · 0,83 · 57,3 · B · sì |
| 5 | Energia e bollette · 68,8 · 0,87 · 59,5 · B · sì | Energia e bollette · 68,8 · 0,83 · 57,1 · B · sì |

Instabili: 0 nell'ideale, 2 nel realistico (su 23).

**Di tendenza**

| # | Ideale | Realistico |
|---|---|---|
| 1 | Legge elettorale ed elezioni · 80,0 · 0,95 · 76,0 · A · sì | Legge elettorale ed elezioni · 80,0 · 0,95 · 76,0 · A · sì |
| 2 | Manovra e conti pubblici · 77,5 · 0,95 · 73,6 · A · sì | Conti pubblici e pensioni · 76,2 · 0,95 · 72,4 · A · sì |
| 3 | Trump e politica degli Stati Uniti · 75,0 · 0,95 · 71,2 · A · sì | Trump e politica degli Stati Uniti · 75,0 · 0,95 · 71,2 · A · sì |
| 4 | Virus, vaccini e influenza · 75,0 · 0,95 · 71,2 · A · sì | Virus, vaccini e influenza · 75,0 · 0,95 · 71,2 · A · sì |
| 5 | Guerra Russia-Ucraina · 68,8 · 0,95 · 65,3 · B · sì | Immigrazione · 70,0 · 0,95 · 66,5 · A · no |

Instabili: 1 nell'ideale, 4 nel realistico (su 23).

**Di spessore**

| # | Ideale | Realistico |
|---|---|---|
| 1 | Inflazione e prezzi · 66,2 · 0,82 · 54,3 · B · sì | Terremoti · 66,2 · 0,73 · 48,4 · B · sì · *da verificare* |
| 2 | Terremoti · 63,8 · 0,82 · 52,3 · B · sì | Inflazione e prezzi · 65,0 · 0,73 · 47,5 · B · sì · *da verificare* |
| 3 | Energia e bollette · 63,8 · 0,82 · 52,3 · B · sì | Energia e bollette · 63,8 · 0,73 · 46,5 · B · sì · *da verificare* |
| 4 | Virus, vaccini e influenza · 63,8 · 0,82 · 52,3 · B · sì | Virus, vaccini e influenza · 63,8 · 0,73 · 46,5 · B · sì · *da verificare* |
| 5 | Alluvioni e maltempo · 62,5 · 0,82 · 51,2 · B · sì | Alluvioni e maltempo · 62,5 · 0,73 · 45,6 · B · sì · *da verificare* |

Instabili: 5 nell'ideale, 4 nel realistico (su 23).

**Di servizio**

| # | Ideale | Realistico |
|---|---|---|
| 1 | Inflazione e prezzi · 90,0 · 0,85 · 76,5 · A · sì | Inflazione e prezzi · 88,8 · 0,85 · 75,4 · A · sì |
| 2 | Alluvioni e maltempo · 83,8 · 0,85 · 71,2 · A · sì | Alluvioni e maltempo · 83,8 · 0,85 · 71,2 · A · sì |
| 3 | Manovra e conti pubblici · 83,8 · 0,85 · 71,2 · A · sì | Energia e bollette · 83,8 · 0,85 · 71,2 · A · sì |
| 4 | Energia e bollette · 83,8 · 0,85 · 71,2 · A · sì | Conti pubblici e pensioni · 82,5 · 0,85 · 70,1 · A · sì |
| 5 | Treni e ferrovie · 81,2 · 0,85 · 69,1 · A · sì | Treni e ferrovie · 81,2 · 0,85 · 69,1 · A · sì |

Instabili: 3 nell'ideale, 0 nel realistico (su 23).

**Di confronto**

| # | Ideale | Realistico |
|---|---|---|
| 1 | Trump e politica degli Stati Uniti · 85,0 · 0,86 · 73,1 · A · sì | Trump e politica degli Stati Uniti · 85,0 · 0,86 · 73,1 · A · sì |
| 2 | Guerra Russia-Ucraina · 82,5 · 0,86 · 71,0 · A · sì | Guerra Russia-Ucraina · 82,5 · 0,86 · 71,0 · A · sì |
| 3 | Legge elettorale ed elezioni · 80,0 · 0,86 · 68,8 · A · sì | Immigrazione · 81,2 · 0,86 · 69,9 · A · sì |
| 4 | Immigrazione · 78,8 · 0,86 · 67,7 · A · sì | Legge elettorale ed elezioni · 80,0 · 0,86 · 68,8 · A · sì |
| 5 | Meloni e il governo · 75,0 · 0,86 · 64,5 · A · sì | Meloni e il governo · 75,0 · 0,86 · 64,5 · A · sì |

Instabili: 5 nell'ideale, 1 nel realistico (su 23).
