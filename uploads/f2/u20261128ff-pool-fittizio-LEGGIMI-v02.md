# Pool fittizio (versione 0.2, 28/11/2026)

Serve a far girare la Bussola e la Fabbrica prima che esista il pool vero.
**Argomenti veri** (dall'albero dei 140 di ottobre 2026), **notizie e numeri simulati**: ogni
notizia e ogni articolo ha `"simulato": true` e i link puntano a `esempio.invalid`.
Non usarlo mai come dato reale.

Segue la "Specifica del pool per la Bussola":
https://claude.ai/artifact/73GEVnksm5S1qhyT5a2Pc4

## Cosa c'è

| File | Cosa contiene |
|---|---|
| `ideale/` | 30 argomenti, 4.405 notizie, 80.557 articoli, 12 mesi (dic 2025 – nov 2026), tutti i dati completi |
| `realistico/` | la stessa base con difetti messi apposta (elenco in `realistico/difetti.txt`) |
| `voti_attesi.csv` | i voti che la Bussola deve dare a ogni argomento del pool ideale, scritti prima di generarlo |
| `ideale/voti_calcolati.csv`, `realistico/voti_calcolati.csv` | i voti calcolati da `scripts/bussola_voti.py` |
| `confronto.csv` | come cambiano i voti dal pool ideale a quello realistico |

In ogni cartella: `pool.json` (periodo, fonti attive), `catalogo.json` (le 212 fonti, con
`completa` e `lettura_automatica`), `argomenti.json` (albero, perimetro, fatti chiave,
`per_mese`), `notizie.jsonl` e `articoli.jsonl.gz` (una riga per elemento; gli articoli sono compressi perché sono tanti: si aprono con qualsiasi programma che legge i .gz).

## Come si rigenera

```bash
cd ~/app-notizie/pool-notizie
.venv/bin/python scripts/genera_pool_fittizio.py
```

Il seme è fisso: escono sempre gli stessi file. Lo script controlla da solo che i voti calcolati
sul pool ideale siano uguali a quelli attesi e scrive `OK` se lo sono.
Per cambiare un argomento o un voto atteso basta modificare l'elenco `ARGOMENTI` in testa allo
script e rilanciarlo.

Per ricalcolare solo i voti di una cartella:

```bash
.venv/bin/python scripts/bussola_voti.py pool-fittizio/realistico
```

## Scelte fatte (approvate da Andrea il 28/11/2026)

- V4 conta la copertura in **articoli**, non in notizie.
- V1 conta al denominatore solo le **fonti complete**.
- I fatti chiave degli argomenti sono simulati (veri solo per Terremoti, Alluvioni e maltempo,
  Inflazione e prezzi); nel pool vero li approva Andrea.
- B1 e B2 scattano quando più della metà delle notizie dell'argomento è fuori copertura o con
  contenuto vietato.
- Novità v0.2: `link_letto` negli articoli (V2 si conta solo sui link letti), `a_tempo` anche per il sotto-argomento del realistico, B4 = meno di 12 notizie l'anno, V4 sulla media mensile del periodo. Niente più perle né argomenti palestra (decisione di Andrea).
