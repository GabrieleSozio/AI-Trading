# Lezioni fase 2 (condensate il 30/12; regole operative = playbook.md, dati = statistiche.md)

## Tecniche
- Dati IEX sottostimano gli estremi di ~0.2-0.35: stop sempre ≥0.30 oltre l'estremo IEX; trail finale -0.50.
- Fill a mercato su barra veloce scivola 0.3-0.65. Fill >0.3 peggio del segnale -> ricalcolo R; se oltre il limite o tornato dalla parte sbagliata del livello -> close_position SUBITO.
- Bracket con target: lo stop (OCO) non è visibile nello snapshot né modificabile, ma funziona (26/10, 28/12). Controllo manuale ogni 2-3'.

## Errore N.1 (10+ casi, quasi tutti con direzione GIUSTA): stop non strutturale
- Stop stretto per far stare taglia/rischio, stretto durante il trade, su micro-bandiera 1m, su barra di rottura, su "inizio gamba" (13/10, 14/10 x2, 15/10, 19/10, 10/11, 11/11, 17/11, 21/12, 22/12).
- Regola: stop = ultimo swing 5m opposto ±0.30 (scrivo l'orario della barra). POI la taglia. Se non sta nel rischio -> niente trade. Mai stringere uno stop in perdita.

## Errore N.2: ingresso esteso / inseguito
- Ingresso a mercato dopo la barra di rottura o su bandiera di 2a gamba = stop dentro il ritracciamento normale (QQQ ritraccia 50-60% di una gamba). 19/10, 23/10 T2, 11/11. Entrata entro 0.5 dal bordo o niente.

## Errore N.3: gestione che toglie i vincenti
- BE puro a +1R (15/10: +270 -> 0), trail su micro-swing in range (16/10: -35 invece di +345), trail su 1m (21/10), stop spostato mentre il prezzo rimbalzava (22/10). Stop fermo fino a chiusura 5m oltre +2R; prima di ogni modify_stop: "quale regola lo autorizza?".
- Dopo 10:30 il prezzo fa 1.5-2R e ritraccia: target fisso 1.8R (o 1.6R in volume basso). Trend day/open-drive: trail o livello strutturale.

## Errore N.4: filtri violati
- Trade con un filtro scritto violato: ~1/3 del totale, quasi tutti persi (≥ -900 $). Setup 2 conformi 6W/0L (+692), forzati 0W/5L (-627) al 11/11. Checklist SCRITTA nella tesi, un NO = niente trade. Mai ridefinire bordo/livello per far passare un filtro.

## Errore N.5 (oggi il più costoso): setup valido NON eseguito
- 20/10 V, 23/10 C 9:37, 12/11 setup 2 (wait 5'), 16/11 C 9:50, 23/12 C falsa rottura, 28/12 C dopo stop, 30/12 setup 2 volume basso: ~+1500 $ stimati non presi. Il C all'apertura è il setup più pulito e il più mancato.
- Cause: wait troppo lunghi (setup armato -> wait 1'), filtri inadatti al regime (volume 2x in giornata festiva), rischio max troppo basso (120 $ il 23/12), deliberazione invece di ordine pre-scritto.
- Un filtro nuovo si tiene solo se, verificato sui trade passati, toglie più perdite che vincite. Non aggiungere una regola per ogni perdita (playbook diventato 20 regole = esitazione).

## Mercato (dati osservati)
- Gap >0.8%: direzione del gap 9:30-11:30 ha vinto ~10/11 (eccezione 12/11: notizia single-stock con SPY verde; 15/10 gap >1.2% dopo 4 giorni di calo). Trade contro gap prima 10:30: quasi tutti persi. Gap <0.6%: nessuna direzione.
- Giorni macro (CPI/PPI 8:30): frusta 9:30-9:50, poi direzione del gap.
- Mossa buona spesso alla rottura di range/compressione 30-45' tra 10:10 e 10:50 (20,21,22,23,26/10, 12/11, 17/11, 30/12).
- Trend day (13/10, 09/11, 13/11): SPY nuovi estremi a ogni gamba, rimbalzi ≤2 $, stop strutturale mai minacciato. Sono i miei vincenti grandi. Uscita al livello strutturale dei giorni precedenti.
- Range day: entrambi gli estremi testati, falsa rottura su un lato -> la rottura buona spesso è l'opposta (27/10). Fade 3° test (setup 4) in prova.
- Flip immediato dopo stop: perso 3/3. Re-ingresso solo con nuova struttura (15'+ chiusura 5m nuovo estremo) o scenario opposto pre-scritto.
- Long/short al VWAP con struttura contraria: 0/3. Trappola->reverse: 0/5 (sospesi).
- Giornate festive: volume dopo 10:30 = 10-30% dell'apertura, chop 2 $ sul VWAP; finestra utile 9:35-10:30; target 1.6R.
- Il 1° trade della giornata rende, i successivi (in fase 2 iniziale) hanno distrutto: max 1-2 trade.

## 30/12 (flat)
- Filtri rispettati, ma setup 2 valido (compressione 30' rotta 10:25 con SPY sotto il min di ieri, stop LH 1.6 $ -> +2.3R) bloccato dal solo filtro volume 2x, che in volume basso non può scattare. Sostituito con conferma SPY. Priorità: premere il pulsante quando il setup scritto si verifica.


## 31/12 (+122.74, 1 trade)
- Lettura corretta: C long scartato (SPY confermava), setup 6 long scartato (pullback 1.37 >1.2) -> entrambi sarebbero stati persi. I filtri di contesto (SPY) funzionano.
- Il trade buono nei trend day lenti è lo short sul LH 5m dopo il rimbalzo (stop LH +0.30 = 0.8-1.0 $), non l'inseguimento della rottura del livello (stop 2+ $). Il filtro 0b "≤0.5 dal livello rotto" mi fa entrare tardi o mai.
- TARGET: mai a ≤0.2 sopra/sotto un numero tondo o un min/max atteso. 660.15 vs min IEX 660.16 = fill parziale 30/82, resto chiuso 0.36 peggio (-19 $). Target = livello/tondo ∓0.30-0.40 (dati IEX sottostimano gli estremi).
- La "finestra festiva 9:35-10:30" va decisa dal VOLUME, non dall'orologio: oggi volume della gamba ≥50% delle prime 3 barre -> trend vero fino 11:15.
- Ancora un wait 3' con setup armato (retest 664.66 alle 10:28) = setup mancato. Quando il prezzo è ≤1 $ da un livello appena rotto: wait 1'.
