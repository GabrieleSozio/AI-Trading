# Lezioni fase 2 (condensate)

## Regole tecniche
- Aprire SENZA target (bracket con target = stop non modificabile). Uscite con modify_stop/close.
- Dati IEX sottostimano gli estremi (14/10: IEX min 737.00, vero 736.76). Stop oltre sweep/swing: almeno 0.30 oltre l'estremo IEX.
- Fill a mercato scivola 0.3-0.6 su barre veloci. Se il fill è >0.3 peggio del segnale: ricalcolare R; se lo stop strutturale non sta nel rischio, chiudere subito.

## ERRORE RICORRENTE N.1 (13/10 e 14/10): STOP PIÙ STRETTO DI QUELLO STRUTTURALE
- 13/10 short: tesi "sopra VWAP 742.25", inviato 741.95 -> preso di 5 cent, poi -1.7 $ a favore.
- 14/10 T3 short: tesi "stop 737.70 sopra il retest 737.46", inviato 737.15 (SOTTO il max del retest!) -> preso a 737.19, poi il prezzo è sceso a 733.41 (~+250 $ mancati con 1 MNQ).
- 14/10 T1 long: stop 0.14 sotto min IEX -> preso, poi +3 $ a favore.
- Causa: stringo lo stop per far stare il rischio nel limite giornaliero / per "pagare meno". È l'errore che mi costa di più: 3 trade con direzione giusta trasformati in perdite.
- REGOLA FERREA: prima scrivo lo stop strutturale, poi calcolo la taglia. Se anche con 1 MNQ il rischio non sta nel budget -> NIENTE TRADE. Mai stringere lo stop per far stare il rischio. Prima di place_trade ricontrollo: stop_price == stop della tesi.

## ERRORE N.2: taglia contro playbook
- 14/10 T2: stop 1.30 $ -> da playbook 1 MNQ, ho messo 2 -> -229 invece di ~-115.

## Mercato
- Mossa principale 9:35-10:30 (3/3 giorni). Dopo 10:30 meno taglia, solo struttura chiara. 14/10 eccezione: trend ribassista è continuato fino 11:30 (733.4).
- Giorni macro (CPI 8:30): 9:30-9:50 frusta (736.8-740.4), poi la direzione del gap (giù) ha vinto. Rotture rialziste contro gap in giorno di dato caldo = trappola. Dopo un dato: preferire setup A (gap&go sotto OR low + VWAP) o aspettare 9:50.
- Dopo 2 perdite prima delle 10:00: pausa 15 min, poi solo il setup a favore del gap con stop strutturale.
- Reverse dopo trappola funziona (12/10 +71; 14/10 sarebbe stato +250 con stop giusto).
- Trailing solo oltre swing 5m, mai su 1m. Mai spostare lo stop dopo che è stato toccato.
- Se ≥ +300 a 10:30 -> max 1 altro trade A+ con rischio ≤ 1/3 del profitto.
- Long su VWAP con massimi decrescenti VIETATO (13/10 -118).

## Revisione 14/10 (-385.10) onesta
- 3 perdite. 2 di 3 avevano direzione giusta: perse per stop stretti (T1 di 0.07 $, T3 sotto il retest). T2 = taglia doppia contro regola su rottura in frusta post-CPI.
- Il setup A del piano (chiusura 5m 9:55 a 735.91 sotto OR low 736.76 e VWAP) era esattamente il trade del giorno: preso in ritardo e con stop sbagliato.
- Fase 2 ora -97.52: serve tornare positivi. Meno trade, stop larghi e corretti, 1 MNQ se stop >1.2.

## Revisione 15/10 (+48.29)
- T1 short 718.79: MFE +3.3 $ (~+270), chiuso a pareggio. Il pareggio a +1R su chiusura 5m in un range di 6 $ ha tolto tutto. NUOVA REGOLA: a +2R prendo METÀ? (impossibile con 1 MNQ) -> con 1 MNQ: a +2R sposto lo stop a +0.5R sopra/sotto lo swing 5m più vicino, non a pareggio puro; se arriva al livello target strutturale (es. min/max del range opposto, swing chiave) e rallenta -> chiudo. Con 2 MNQ: chiudo 1 a +2R.
- T2: ho stretto lo stop da 721.70 a 721.30 "sopra LH" dopo 15 min laterali -> preso di 0 cent. ERRORE N.1 ANCORA (variante: stringere durante il trade). Mai stringere uno stop in perdita.
- T3 long: rottura del range con SPY/SMH allineati, trail sui minimi 5m crescenti -> +164. Funziona: rottura di un range di 1 ora dopo 10:30 con indici allineati.
- Gap molto grande (>1.2%) dopo più giorni di calo: la direzione del gap NON è garantita anche con dato caldo; in range prima ora, seguire la rottura del range confermata da SPY/SMH.
- 2 trappole sullo stesso livello = il terzo test spesso rompe. Non rifare short al massimo del range al 2°-3° test se SPY fa nuovi massimi.

## Revisione 15/10 – punti onesti in più
- T1: il trade del giorno era corretto (trappola su OR high) e ha dato +2.5R. L'ho restituito tutto per il pareggio puro. Su 4 giorni il problema non è trovare i trade, è TENERE i guadagni: 13/10 e 15/10 MFE totali ~+750 $, incassati ~+640 / ~0.
- T2: fade al 2° test dello stesso massimo mentre SPY saliva = trade a bassa probabilità, non "trappola". Lo stop stretto stavolta ha perso meno (l'originale sarebbe stato preso), ma resta errore di processo: una sola regola, mai stringere.
- T3: il trade migliore è venuto quando ho cambiato idea senza ostinarmi (dopo 2 short, long sulla rottura). Flessibilità di direzione = OK.
- Pattern 4 giorni: le perdite più grandi vengono da trade presi contro la conferma degli altri indici o al 2°/3° tentativo nella stessa zona. Ogni trade: chiedersi "SPY/SMH sono d'accordo?".

## Revisione 16/10 (-147.25)
- ERRORE N.3 (nuovo, costoso): TRAIL TROPPO PRESTO in un range. Short giusto (gap&go 721.89), stop originale 724.15 mai minacciato; l'ho spostato su "swing 5m" minori dentro un range di 2 $ (723.85, poi 722.30) a +0.7R/+1R -> preso a -35, poi il trade sarebbe arrivato a +345. È la 3a volta in 4 giorni che restituisco/manco il trade del giorno per gestione (13/10 ok, 15/10 BE, 16/10 trail).
- REGOLA NUOVA: lo stop iniziale NON si muove finché il prezzo non chiude un 5m oltre +2R. Dopo: trail solo oltre swing 5m che hanno prodotto un nuovo minimo/massimo di almeno 1R (non micro-swing dentro un range). Se il prezzo entra in range sotto VWAP, lo stop resta sopra VWAP/swing principale.
- Long rottura range 1h con SPY NON a nuovi max (solo SMH) contro trend del giorno e sotto struttura LH di giornata = trappola. Setup 5 richiede SPY a nuovi max/min DI SEDUTA, non del range. Ho anche stretto lo stop di 0.21 (721.49->721.70): stessa malattia.
- In giorno con gap giù e trend giù, preferire SOLO short; dopo stop-out del primo, il re-ingresso giusto era nella stessa direzione (rottura 719.8 alle 11:05), non il flip.
- Statistica utile: direzione del gap = direzione della seduta 9:30-11:30 in 3/4 giorni (non 15/10, gap >1.2%).

## Revisione 19/10 (-294) onesta
- Gap +1.37% su. Seduta: frusta 718-720 fino 9:55, falsa rottura giù a 716.64, V-reversal, retest VWAP 10:30 (719.23, tenuto), trend su fino 724.1. Direzione del gap ha vinto ANCORA (gap fill mai neanche avvicinato).
- T1 short contro gap: il setup B era nel piano, ma è il trade a probabilità più bassa (contro gap). Fill 0.56 peggio del segnale: la regola diceva ricalcolare R e io no -> rischio 164 invece di ~115.
- T2 long: direzione giusta, ma INSEGUITO dopo +4 $ in 10 min, con stop sotto la barra di rottura (micro-struttura). Il pullback normale è tornato al VWAP (719.23 vs VWAP 719.04) e mi ha preso; poi +4.3 $. Stesso schema di 14/10 e 16/10: direzione giusta, stop dentro il rumore.
- DIAGNOSI 6 GIORNI: 12 perdite su 15. Il problema non è la direzione, è DOVE entro: a mercato dopo la barra di rottura (già estesa, slittamento 0.4-0.6) e con stop a 1.4-2 $ che sta dentro il ritracciamento normale (QQQ ritraccia 50-60% di una gamba da 4 $ prima di ripartire).
- REGOLA NUOVA (ingresso sul retest): dopo la rottura/chiusura 5m che dà la direzione, NON entro a mercato. Aspetto il ritracciamento verso il livello rotto o il VWAP (entro 0.5 $) con una barra 1-5m di rifiuto, entro lì. Stop oltre il VWAP / swing di ritracciamento +0.30. Se non torna, salto il trade (meglio perdere un trade che inseguire).
- Stop sotto la "barra di rottura" VIETATO come stop principale: lo stop va oltre il VWAP o oltre lo swing che ha generato la mossa.
- Contro gap: vietato prima delle 10:30. Il gap +/- >0.8% ha tenuto la direzione 9:30-11:30 in 4 giorni su 6 (eccezione 15/10 e 13/10 parziale); i miei trade contro gap: quasi tutti persi.
- Dopo il primo stop-out, il secondo trade nella direzione opposta (flip) è stato perso 3 volte su 3 (15/10, 16/10, 19/10). Dopo uno stop: pausa fino a nuova struttura chiara (retest VWAP), non flip immediato a mercato.

## Revisione 20/10 (+47.52)
- T1 short: setup A eseguito "da manuale" (retest VWAP + rifiuto) ma con SPY ai MAX di seduta e QQQ sul close di venerdì (709.8, supporto): stop in 2 min. Il check "SPY d'accordo?" era NO e l'ho ignorato. REGOLA: se SPY fa nuovi max mentre shorto QQQ (o viceversa) -> niente trade, anche se il setup è perfetto. Gap piccolo (<0.5%) = direzione del gap non vale.
- T2 long: ingresso dentro la bandiera (non sulla rottura) con stop sotto la bandiera, tutti gli indici allineati -> +4.3 $ MFE, +149. Stop fermo fino a +2R, poi trail su swing che ha creato nuovo max: ha funzionato. Il flip dopo stop-out ha funzionato perché c'era NUOVA struttura (chiusura 5m sopra OR high + gap fill) e 20 min di pausa.
- Ingresso "in bandiera" = buona alternativa al retest quando il trend è forte e il pullback non arriva (10:00-10:14 nessun retest).
- Trail a fine sessione (<30 min) sul min del range di 30' = corretto.
- Quello che manca ancora: il trade A+ del giorno era il long dalla V (713.5-714 alle 9:55 con stop 712.6) → +8 $. Riconoscere prima la V-reversal su supporto chiave (close ven) con SPY forte.

- Aggiunta revisione 20/10: T1 short preso con il supporto chiave (close ven 709.8) a soli 3 $ e SPY ai max -> due "no" ignorati. REGOLA: niente short se un supporto chiave (close ieri/ven, min ieri) è a <1.5R dal fill; niente long simmetrico sotto resistenza chiave. Lì si aspetta la reazione al livello (setup C), non si entra prima.
- T2: con stop 0.95 il playbook dava 2 MNQ, ho tenuto 1 per il limite dopo-perdita (rischio ≤95). Coerente con le regole; costo opportunità ~150 $. Ok così finché il conto è in perdita: la disciplina viene prima.
- Unico setup con aspettativa positiva provata: C (sweep/V su livello chiave + SPY allineato + ingresso al retest/bandiera) 2W/2L +427. Tutti gli altri negativi. Domani: C prima scelta; A solo con gap >0.8% e SPY d'accordo.

## Revisione 21/10 (+91.28)
- Giornata di range puro (720.13-723.54 per 80 min), gap +0.68% senza direzione, SPY e SMH divergenti. Ho aspettato invece di forzare: giusto. Il trade buono è arrivato alla risoluzione della COMPRESSIONE (minimi crescenti 720.13/721.20/722.29 + max ripetuti a 723) con SMH su: long in bandiera al top, stop sotto bandiera. Setup nuovo valido: "compressione -> bandiera al top/fondo del range dopo 10:30".
- T1: ordine a mercato su barra veloce = slip 0.65 (3a volta >0.5). Chiudere subito è stato corretto (regola rispettata). Prima di entrare in bandiera controllare che l'ultima barra 1m non stia già rompendo: se sì, aspetto il retest.
- T2 gestione: negli ultimi 15' ho trailato sotto uno swing 1m (-0.30) e IEX non mostrava nemmeno il tocco (min 724.01, fill 723.65: i dati IEX sottostimano i minimi di ~0.35). REGOLA: trail finale sul minimo del range 30' oppure swing 5m -0.50 (non -0.30) per il rumore IEX. Costo stimato ~55 $.
- Mancato: range day = mean reversion agli estremi (long 720.3 stop 719.8 al triplo minimo 10:10-10:21 → +2.5 $). Nei giorni di range dopo 10:00 posso fare 1 fade dell'estremo al 3° test con stop 0.5 oltre, se SPY non fa nuovi estremi nel verso della rottura.

## Revisione 21/10 – punti onesti aggiuntivi
- Il +28.84 del T1 è FORTUNA, non abilità: ingresso sbagliato (market su barra veloce, 2 MNQ, rischio reale 258 > limite). Lo conto come errore di esecuzione corretto in tempo.
- T2: la regola "dopo 11:00 trail su range 30'" ESISTEVA già nel playbook e l'ho violata con swing 1m. Non è una lezione nuova, è indisciplina in gestione (4a volta in fase 2 che la gestione toglie profitto: 15/10, 16/10, 21/10). Regola di processo: prima di ogni modify_stop scrivo "quale regola del playbook autorizza questo stop?". Se non ne trovo una -> non lo muovo.
- Dato positivo: 2 giorni di fila positivi rispettando filtro SPY e attesa. 1° trade buono del giorno resta la chiave; ~30 $/giorno bastano.

## Revisione 22/10 (+12.70) onesta
- Lettura giusta: gap -1.77%, aspettato il range 9:30-10:15 (niente trade in frusta = bene), visto il triangolo discendente sotto VWAP (max 715.27/713.62/713.41/712.58), SPY/SMH allineati. Direzione corretta.
- ERRORE: INGRESSO TARDIVO. La rottura del triangolo è stata alle 10:20 (~712.0, stop sopra 712.58+0.30 = 712.90, R ~0.9 -> 2 MNQ). Sono entrato alle 10:31 a 708.82, dopo 3.2 $ già percorsi, con R 1.48 e quindi 1 MNQ. Stessa mossa (fino 706.7): ingresso 10:20 = ~+5 $ x 2 MNQ (~+800 MFE) contro +2.11 x 1. Il setup D va preso ALLA rottura del bordo della compressione (barra 5m che chiude fuori) o al primo retest del bordo, non 2 barre dopo.
- Il filtro "livello opposto a <1.5R" (710.4) andava valutato SUBITO alle 10:20: 712.0-710.4 = 1.6 $ = 1.8R con R 0.9 -> ok. Aspettare la rottura di 710.4 mi ha fatto entrare a metà mossa.
- GESTIONE: trail post-11:00 a 708.54 = 0.08 sopra il max della barra 11:15 (708.46) mentre il prezzo rimbalzava già. Tecnicamente "swing 5m 11:05 +0.50", ma la barra successiva aveva già testato lì: stop dentro il rumore. REGOLA: lo stop di trail va oltre lo swing PIÙ RECENTE (incluso il rimbalzo in corso) +0.50; mai spostare lo stop durante un rimbalzo in atto verso di esso. Con stop 709.46 (max range 30' +0.50) sarei uscito a 11:30 ~708.1 (+54).
- Target strutturale 707.27 toccato alle 10:45 e il prezzo ha rallentato (5 barre 707.3-708.9): regola 15/10 diceva "se arriva al target strutturale e rallenta -> chiudo/stringo". Non applicata. Su trend lento senza +2R, al livello target: prendere almeno parziale (con 2 MNQ) o stop a pareggio+0.5R SOLO se c'è uno swing 5m vero.
- Dato: in un giorno di gap grande, il trend vero è partito alle 10:15-10:20 dopo 45' di range. 3° giorno su 4 che la mossa buona parte dopo un range/compressione (20/10 10:10, 21/10 10:50, 22/10 10:20).

## Revisione 23/10 (-166.38) onesta
- T1: filtro "livello opposto <1.5R" VIOLATO consapevolmente (707.3 a 1.1R) e SPY aveva smesso di fare max dopo 10:00. Con gap piccolo, dopo una V di +3.5 $ in 15', la mezz'ora successiva è stata RANGE (703.4-706.2) attorno al VWAP: la rottura della compressione alle 9:55 era dentro un range più grande, non un nuovo trend. REGOLA: dopo una V/impulso iniziale >3 $ prima delle 10:00, la prima rottura successiva è sospetta; aspettare il range 30-45' e la sua rottura (come 22/10, 21/10, oggi: mossa buona 10:20-10:40).
- T2: lettura giusta (range 1h rotto al 4° test con SMH/SPY a nuovi max, +3.5 $ di mossa), ma ingresso dopo 1.4 $ di estensione con stop bandiera 0.79: il ritorno normale sul livello rotto (706.2-706.8) lo prende. Stessa diagnosi del 19/10: stop dentro il ritracciamento normale. Lo stop strutturale (706.19-0.30=705.89) stava a 1.7 $ = 140 $ > limite post-perdita -> per regola andava SALTATO, oppure aspettato il retest del livello rotto 706.2-706.6 (arrivato alle 11:10, 706.83) con stop 705.89.
- Gestione T2: +2R mancato per 0.02 sul massimo, poi -65. Dopo 11:00 con trade a +1.5R e 3 barre 5m senza nuovi max, nessuna regola mi proteggeva. NUOVA REGOLA (solo dopo 11:00, 1 MNQ): se il trade ha fatto ≥+1.5R e poi 2 barre 5m chiudono sotto il max senza nuovo max -> stop al pareggio +0.10 (non micro-trail: è l'ultima mezz'ora, il tempo lavora contro). Oggi = ~0 invece di -65.
- Dato: rotture di range dopo 10:30 = mossa 3-4 $ in 15-20', poi ritracciamento 50-60% entro le 11:30 (21/10, 22/10, 23/10). Quindi l'ingresso deve essere VICINO al livello rotto (entro 0.5) o niente.

## Revisione 23/10 – aggiunte (seconda lettura)
- IL TRADE DEL GIORNO ERA IL MIO SETUP C, PRIMA SCELTA DEL PIANO, E NON L'HO PRESO: sweep 701.94 -> 701.18 alle 9:37 (doppio minimo), reclaim, V fino a 704.85 entro le 9:45. Long ~702.3 con stop ~700.85 = +2.5 $ in 10'. È la 2a volta (20/10 V da 710.42) che il C migliore della giornata arriva nei primi 15' e io entro dopo, a mossa fatta, in un trade peggiore. Il dato PMI delle 9:45 non è una scusa: la V era già partita.
  REGOLA: se il C del piano scatta 9:35-9:50 (sweep del livello + chiusura 1-2 barre 5m sopra, SPY che non fa nuovi min) -> entro, 1 MNQ, stop 0.30 sotto lo sweep IEX. Se l'ho mancato, NON lo inseguo con una rottura successiva.
- MFE dei trade in seconda ora (dopo 10:30): 21/10 +1.40 $ (1.8R), 22/10 +2.11 (1.4R), 23/10 +1.56 (2.0R sul max, ma nessuna chiusura 5m oltre). La regola "aspetto chiusura 5m oltre +2R" quasi non scatta mai dopo 10:30: il prezzo fa 1.5-2R e torna indietro (ritracciamento 50-60%). Ho perso/sciupato 3 trade su 3 per questo.
  REGOLA NUOVA (trade dopo 10:30): target FISSO sul server = il minore tra +1.8R e il livello strutturale -0.15. Stop fermo. Nessun trail. Sul 23/10 T2 = +~115 invece di -65; 21/10 T2 = target preso al pelo.
- Il playbook è diventato una lista di 20 regole, una per ogni perdita. Troppe regole = esitazione all'ingresso giusto (C a 9:37) e attivismo su quello sbagliato. Per la settimana 3 lavoro con 3 cose: (1) C all'apertura, (2) rottura di range 30-60' dopo le 10:15 entrando VICINO al bordo, (3) target fisso dopo 10:30. Il resto è contorno.

## Revisione 26/10 (+215.98)
- Trade fatto da playbook: aspettato 45' di frusta (niente short sullo sweep 709.53: stop 200 $ e supporto a <1.5R; niente long sul triplo minimo perché VWAP a 1.3R), poi rottura del range con SPY a nuovi max, ingresso 0.1 dal bordo, stop strutturale sotto bandiera, retest del livello rotto (709.36/708.81) tenuto senza toccare lo stop, target fisso 1.8R preso. Disciplina di gestione rispettata (nessun modify_stop di livello).
- Costo opportunità: il trend è continuato fino 714.8 (+5.2 dal fill). Il target fisso 1.8R ha preso il 50% della mossa. Dato opposto ai 3 giorni precedenti (21-23/10). Ipotesi da testare: quando il range rotto è ampio (≥3.5 $) e SPY fa nuovi max con QQQ a minimi crescenti, la mossa misurata = ampiezza del range (709.5+3.9 = 713.4, preso). Target alternativo = proiezione range. Con 2 MNQ: 1 al 1.8R, 1 sulla proiezione/trail range 30'.
- Tecnica: aprendo con target, lo snapshot mostra "Stop sul server: -" e modify_stop risponde "nessun ordine" -> lo stop della bracket probabilmente esiste (gamba OCO in attesa) ma non è verificabile. Monitorare a mano a 2-3' quando si apre con target.
- Sweep del max di ieri all'apertura (709.15->709.53) fallito = NON ha dato direzione: era solo l'estremo del range iniziale. Con gap piccolo, il range 30-45' e la sua rottura restano il setup più affidabile (4° giorno su 5: 20,21,22,23,26/10 mossa buona 10:10-10:50).

## Revisione 26/10 – seconda lettura (onesta)
- CONTRADDIZIONE RISOLTA: "Regole tecniche" in cima diceva "aprire SENZA target"; il playbook dal 23/10 dice target fisso dopo 10:15. VALE IL PLAYBOOK: target fisso sul server per il setup 2 (provato 26/10). Prezzo: stop non modificabile/visibile -> niente modify_stop, controllo manuale ogni 2-3'. Per il setup C all'apertura (9:35-9:55) si può aprire senza target se voglio gestire.
- Il +216 non è prova statistica: setup 2 ora 3W/3L. Merito vero = processo (45' senza forzare, 2 scenari C scartati per R/R motivato, ingresso vicino al bordo, nessun intervento sullo stop durante il retest a 708.81, a 0.6 dallo stop).
- Dopo il target: niente re-ingresso perché esteso (+3 $ oltre il bordo) e resistenza 715.27 vicina = corretto per le regole. Il costo (+2.5 $ ulteriori) si recupera con il runner su 2 MNQ, non inseguendo.
- R del trade 1.43 -> 1 MNQ era corretto da playbook. Il runner richiede R ≤0.9: se la bandiera è stretta, usarlo.

## 27/10 (+56.73)
- T1 short persa per FILTRO VIOLATO: livello del piano 713.6 a 0.6R dall'ingresso; il minimo si è fermato a 713.66. Prima di place_trade: elencare i livelli del piano tra ingresso e target; se uno è a <1.5R -> niente trade. Nessuna eccezione per "rottura già avvenuta".
- Rottura di compressione con estensione <0.6 $ e volume in calo, dopo una falsa rottura sul lato opposto = probabile range day: non è un segnale, aspettare chiusura 5m oltre il livello successivo o il fallimento.
- Range day: dopo che entrambi i lati sono stati bucati e ripresi, la rottura buona è quella che parte da minimi crescenti/bandiera al bordo, con SPY verso i max (T2 +166). Setup 2 con target fisso 1.8R: 2/2.
- Regole rispettate: max 2 trade, rischio ≤100 dopo la perdita, nuova struttura, niente flip immediato. Questa disciplina ha trasformato -109 in +57.

## Revisione 09/11 (+239.18) – trend day
- Riconosciuto trend day open-drive: gap ~0.8% nel verso dello short-covering, SPY/SMH a nuovi max ogni 5', pullback 1m ≤1.3 $, ogni barra 5m con min crescenti. In questo contesto la regola "dopo impulso >3 $ prima delle 10:00 aspetta range 30-45'" NON vale: il range non arriva. Ingresso in bandiera 1m/5m con stop sotto la bandiera -0.30 (≤1.8 $) = giusto.
- Costo: ho aspettato da 9:38 a 9:52 (ingresso 667.5 -> 672.7 = ~+400 $ di differenza). REGOLA NUOVA: se entro le 9:45 ho gap ≥0.6% + 3 barre 5m consecutive con min crescenti + SPY/SMH nuovi max -> long alla prima bandiera 1m (stop sotto bandiera -0.30, ≤150 $), senza aspettare il range.
- Gestione da playbook ha funzionato: stop fermo durante 25' di lateralità (671.1-673.6) e 30' di range al top; trail SOLO dopo chiusura 5m oltre +2R, su swing 5m che avevano fatto nuovo max ≥1R, -0.50. MFE +6.11, incassato +2.93 (48%). Nessun modify_stop senza regola.
- Il trade NON aveva target fisso: in trend day è corretto (target 1.8R = 675.9 avrebbe dato +262, simile; ma col trend fino 678.8 la versione trail ha la coda).

## Revisione 09/11 – seconda lettura (onesta)
- Bene: 1 trade, setup chiaro, stop strutturale mai stretto, niente secondo trade forzato dopo +1.6R (regola "dopo vincente ≥1.5R solo A+").
- Male 1: ingresso tardivo (9:52 invece di ~9:40): mi è costato più di quanto ho incassato. Il setup 0 ora è scritto: va eseguito alla prima bandiera entro 9:45.
- Male 2: restituito 3.2 $ su 6.1 di MFE (max 678.83 alle 11:03 -> uscita 675.65). Il trail "swing 5m -0.50" in trend lento lascia indietro troppo nell'ultima mezz'ora. DA TESTARE (regola di protezione, non micro-trail): dopo le 11:00, se MFE ≥3R, stop = max(trail attuale, estremo -1R). Oggi = uscita ~677.0 (+350 invece di +239).
- Dato mancante: nessun trade/nota tra 28/10 e 06/11 in memoria. Il controllo del venerdì 06/11 è passato senza che io abbia registrato nulla: ogni seduta va registrata in statistiche, anche se flat (con motivo).

## Revisione 10/11 (-204.04) onesta
- Il piano era giusto e scritto: "gap >0.8% -> solo short prima 10:30; long solo dopo 10:30 con SPY a nuovi max". Ho fatto DUE LONG prima delle 10:30, con SPY che faceva massimi decrescenti. Non è un problema di metodo: è non rispettare il piano. Dopo un +239 (09/11) ho preso il trend di ieri come bias e ho visto una "bandiera" dove c'era una distribuzione.
- T1: chiamata "bandiera" ma QQQ faceva LH (680.87/680.62/680.04/679.14) e SPY anche. Bandiera vera = prezzo che resta vicino al max con SPY che tiene i max. Stop sopra VWAP = dentro il ritracciamento normale (stesso errore del 19/10, 23/10). Lo stop strutturale (sotto VWAP 675.8) valeva ~190 $ -> per regola il trade andava SALTATO.
- T2: "long VWAP con LH" è nell'elenco SOSPESI dal 13/10. Rientrato 3' dopo lo stop, stessa zona, stessa direzione: non è nuova struttura, è vendetta. Il terzo test del VWAP l'ha rotto (-9 $ dopo).
- Lettura corretta a posteriori: gap riempito nei primi 30' fino sotto il max di ieri (681.69) e respinto, poi LH + SPY LH = il gap riprende la sua direzione. Il trade era SHORT alla rottura del VWAP (10:35) con stop sopra l'ultimo LH 678.07+0.30 -> rischio ~240 $: fuori limite con 1 MNQ, quindi oggi il trade corretto era NESSUN trade dopo 10:00 o uno short più tardi su retest. Comunque non un long.
- Rispettato: stop dopo 2 perdite (max -200 rispettato al dollaro circa).
- REGOLA DI PROCESSO (non nuova regola di mercato): prima di place_trade copio nella tesi la riga "FILTRI DEL PIANO DI OGGI" e rispondo SÌ/NO a ciascuno. Un solo NO = niente trade. Questa riga deve essere scritta, non pensata.
- Dopo 1 perdita: re-ingresso nella stessa direzione solo dopo almeno 15' e una chiusura 5m che crea un nuovo estremo nel verso del trade (nuovo max per long). Altrimenti non è nuova struttura.
- Statistica che conta: i trade che violano un filtro scritto sono ~1/3 del totale e spiegano più dell'intera perdita della fase 2. Se avessi fatto solo trade conformi sarei positivo. Il lavoro è eseguire il playbook, non migliorarlo.

## Revisione 11/11 (-112.05) onesta
- Bene: 1h20 senza forzare. C delle 9:38 scartato per filtri (SPY confermava, max a 1R): stop 685.50 sarebbe stato preso (min 683.60). Fade del gap senza long VWAP con LH. Stop non toccato, nessun modify_stop.
- ERRORE: ho "ridefinito il bordo". Il bordo del setup 2 era 688.87 (max seduta). Quando SPY ha confermato, QQQ era già 2.2 $ oltre: ho preso come "bordo" la micro-bandiera 691.3 per far passare il filtro 5. Ingresso a fine gamba (+7.5 $ dal min) alle 10:55 con stop bandiera 0.65 = dentro il ritracciamento normale (stessa diagnosi di 19/10, 23/10 T2). 2 MNQ perché lo stop era stretto: lo stop stretto qui era un difetto, non un pregio.
- Ignorato 691.68 (close 04/11) come "minore": il top è stato 692.10. Livelli dei giorni precedenti nell'area = resistenze vere.
- CONFLITTO DI FILTRI: SPY a 0.3 dal max (con HH da 30') ha bloccato il retest 688.83 (10:46, trade giusto: +3.3 $); quando SPY ha confermato (10:51) il trade era già esteso. Non cambio la regola ora; registro i casi "SPY entro 0.05% dal max + HH 30'" per verificare.
- REGOLA DI ESECUZIONE: il bordo del setup 2 è UNO (estremo del range 30-60'). Se la conferma SPY arriva con QQQ >0.5 oltre quel bordo -> trade saltato, nessuna bandiera successiva. Dopo le 10:50, con la gamba già ≥2x l'ampiezza del range, niente nuovi ingressi.

## 11/11 – seconda lettura
- Setup 2: conformi 6W/0L (+692), forzati 0W/5L (-627). Non serve un metodo nuovo: serve non entrare quando un filtro dice NO.
- Stop stretto su ingresso esteso ≠ buon R/R: è uno stop dentro il ritracciamento normale (50-60% della gamba). La regola "stop ≤0.9 -> 2 MNQ" vale SOLO se l'ingresso è ≤0.5 dal bordo del range. Esteso = 0 MNQ, non 2.
- Dopo le 10:45, se il trade buono (retest del bordo) è passato, la giornata può finire flat con 1 trade o zero: meglio di -112.

## Revisione 12/11 (0.00, flat) onesta
- Filtri rispettati per tutta la mattina (nessun long contro gap prima 10:30, nessuno short con SPY che non confermava). Bene.
- ERRORE DI ESECUZIONE (non di lettura): il setup 2 era pianificato con livelli esatti alle 10:43 (bordo 688.40, SPY 758.84, stop ≤1.17, target 690.25). Alle 10:49 ho fatto wait 5' con QQQ a 1.5 $ dal bordo e SPY a 0.25 dal max: la rottura è avvenuta alle 10:51 e il retest ≤0.5 è durato 2 minuti. Mancato ~+265 $.
- REGOLA DI ESECUZIONE: quando il setup è "armato" (prezzo entro 1.5 $ dal bordo, SPY entro 0.1% dal suo estremo) -> wait 1 minuto, non 3-5. Le rotture valide durano 1-3 barre vicino al bordo.
- Gap >0.8% causato da notizia su UN titolo (NVDA) con SPY quasi piatto e comprato dall'apertura: la regola "solo direzione del gap" è debole. Da osservare: se SPY fa nuovi max nei primi 10' contro il gap QQQ, il gap fade non è vietato dopo il primo range (ma resto sulla regola finché non ho altri casi).
- Secondo trade perso: retest del livello rotto 690.40 (close ieri) alle 11:01-11:04 tenuto a 690.01 con SPY ai max -> +3.8 $ fino 693.87. Retest del livello chiave appena rotto = ingresso valido anche dopo 10:50 se SPY è ai max (ma bloccato dalla regola "≤0.5 dal bordo del range"). Registrare.

## Revisione 13/11 (+308.93) onesta
- Trend day SENZA gap: il filtro "gap ≥0.6%" del setup 0 avrebbe bloccato il trade migliore del mese. Il gap serve a riconoscere il trend presto; quando il trend è già evidente (≥6 barre 5m con min decrescenti, 2 livelli chiave rotti, SPY nuovi estremi a ogni gamba, rimbalzi ≤2 $) il gap non conta. Nuova variante 0b (1W): dopo 9:50, trend evidente come sopra -> ingresso in bandiera 1m appena sotto/sopra un livello chiave rotto, stop oltre il livello rotto e il max della barra di rottura +0.20, ≤150 $.
- Ho fatto bene ad ASPETTARE la chiusura 5m sul C long 683.60 (9:45): è stato rotto 4 minuti dopo. Il C richiede SPY che non conferma: SPY faceva nuovi min -> niente long. Giusto.
- Stop sopra il livello rotto (680.20) ha retto al retest 679.80 (0.4 di distanza). Non stretto = trade vincente. Conferma la regola N.1.
- Uscita manuale a 2.8R vicino al livello 674.82: poi il prezzo è sceso a 672.63 (+1.9 $ in più, ~+150) ma ha anche rimbalzato a 676.25 subito dopo. Uscita al livello strutturale = corretta per 1 MNQ. Con R ≤0.9 avrei potuto usare 2 MNQ e un runner.
- Dopo +2.8R: niente secondo trade forzato (range 672.6-676.3 senza A+). La giornata è positiva perché ho smesso.
- DA MIGLIORARE: entrato con 1 MNQ su rischio 101 $. Con margine 1400 e trend evidente, 2 MNQ (rischio ~200) era ammissibile? No per la regola max 150 $/trade: tengo. Ma se il conto sale sopra 50.500, alzo il max a 200 $ per i setup 0/0b.

## 13/11 (+308.93, 1 trade, setup 0b)
- I trade grandi della fase 2 (13/10 +475, 09/11 +239, 13/11 +309, 26/10 +216) hanno in comune: TREND chiaro + SPY che conferma a ogni gamba + stop strutturale mai minacciato. Le perdite arrivano da range/chop e filtri violati. => Il mio vantaggio è il giorno di trend: cercarlo attivamente, non i range.
- Deviazione dichiarata (filtro gap ignorato) andata bene MA era motivata da struttura oggettiva (7 barre 5m min decrescenti, 2 livelli rotti, SPY nuovi min). Va codificata come setup 0b, non come "eccezione": le eccezioni vaghe sono quelle che mi hanno fatto perdere.
- Uscita su livello strutturale (close di 3 giorni fa) a 2.8R: giusta, la gamba è finita lì e poi 75' di chop. In un trend day i livelli dei giorni precedenti sono i target naturali; trail su swing 5m dopo una gamba verticale restituisce troppo.
- 1 MNQ con stop 1.24: la regola permetteva solo 1 (stop >0.9). Con 2 MNQ sarebbe stato +615. Quando il setup 0/0b è conforme al 100% e il margine ≥1.700, valutare 2 MNQ con rischio ≤200 $ (vedi playbook).
- Dopo un vincente ≥2.5R entro le 10:15: fermarsi è stato giusto (chop successivo). Mantengo.

## 16/11 – flat con il setup del piano scattato
- Il piano diceva: "S2 C short: spinta a 671.7-674.8 che fallisce (1-2 chiusure 5m sotto), SPY senza nuovi max -> short, stop sweep +0.30, target 669.8/667.1". È successo esattamente (sweep 672.02, chiusura 670.57, SPY sotto il max) e non ho eseguito: ~+280 $ persi.
- Secondo flat in 3 sedute per esecuzione (12/11, 16/11). Analisi e livelli sono giusti; il collo di bottiglia è premere il bottone. Regola: condizione del piano vera = ordine, senza riaprire la discussione.
- Gap >0.8% con frusta iniziale: la frusta finisce spesso con uno sweep del livello sopra (min ieri/PM max) e poi la direzione del gap riprende (16/11, 11/11 al contrario). È il punto d'ingresso, non un motivo per stare fuori.

## Revisione 17/11 (-77.26) onesta
- Lettura GIUSTA: range con 5 massimi decrescenti, SPY a nuovi min, short. Il mercato ha fatto -12 $ dopo il mio stop.
- ERRORE N.1 PER L'8a VOLTA: ho scelto lo stop (micro-bandiera 1m 659.14 +0.30) per poter usare 2 MNQ (regola "stop ≤0.9 -> 2"). La struttura vera era l'ultimo LH 660.04/660.60. Ho invertito l'ordine: prima la taglia, poi lo stop. La regola "stop ≤0.9 -> 2 MNQ" mi spinge a stringere: da oggi lo stop si scrive PRIMA di guardare la taglia.
- ERRORE 2: entrato su rottura 1m senza chiusura 5m oltre il bordo (barra 10:15 chiusa 659.00, dentro). Fill 659.09 = già DENTRO il range (0.66 sopra il bordo 658.43): il trade era invalido al fill; la regola "fill >0.3 peggio -> ricalcola" andava applicata = chiudere o non entrare.
- ERRORE 3 (il più caro): dopo lo stop non ho rientrato sulla rottura vera (10:30 chiusura 5m 655.72 con volume 3x e SPY nuovi min). La regola dopo-perdita (15' + chiusura 5m a nuovo estremo) lo permetteva dalle 10:35. Poi 0b evidente alle 10:40 (656.31 e 654.01 rotti). Mancati ~+300/500 $.
- Pattern: le false rotture di 0.1 su 1m al bordo di un range (10:15) sono frequenti; la rottura vera arriva con barra 5m larga + volume (10:30: 13.9k vs 2.7-4.6k).
- REGOLA: setup 2 = chiusura 5m oltre il bordo (o retest dopo chiusura). Stop = oltre l'ultimo swing del RANGE (LH/HL), mai sulla bandiera 1m. Se lo stop strutturale >1.8 $ -> aspetta il retest o salta. Dopo uno stop con direzione confermata dalla rottura vera -> rientro obbligatorio se le condizioni della regola dopo-perdita sono vere.

## Revisione 21/12 (-61.98) onesta
- 0b preso con checklist formalmente SÌ, ma il contesto non era un trend day: volumi 5m crollati del 90% dopo le 9:45 (festività), discesa a gradini lenti con rimbalzi 1.7 $. 0b nei casi vincenti (13/11) aveva volume e velocità (-16 $ in 50'). AGGIUNTA 0b: serve volume 5m della gamba ≥50% della media delle prime 3 barre 5m; altrimenti è drift, non trend -> niente 0b.
- Slip 0.56 su ordine a mercato in barra 1m che rimbalzava: il fill era di nuovo SOPRA il livello rotto. Regola esistente (setup 2): fill tornato dentro -> chiudo subito. Vale anche per 0b. L'ho ignorata pensando "rischio piccolo": ma rischio piccolo = stop dentro il rumore (ERRORE N.1, variante slip).
- Stop 0b "barra di rottura +0.20" in mercato lento = troppo stretto. Lo swing strutturale (675.60) era a 2 $ -> fuori limite -> trade da SALTARE. Il 0b va preso solo se lo swing di rimbalzo precedente +0.30 sta nel rischio.
- Bene: dopo lo stop nessuna vendetta; scartati 3 long sul range (VWAP/677.8 a <1.5R). Giorni festivi a bassissimo volume: 1 solo tentativo, taglia 1.


## Revisione 21/12 (-61.98) onesta
- Trade: 0b short 10:04, checklist formalmente tutta SÌ, perso in 7'. Poi range 673-677 fino alle 11:30: NON era un trend day.
- ERRORE 1 (contesto): lunedì prima di Natale, dopo un rally del +8% e il quad witching. Volume 5m crollato da 28k a 1-4k durante la "gamba". Discesa a volume minimo = drift, non trend. La checklist 0b contava le barre e non il volume -> filtro (a) aggiunto al playbook.
- ERRORE 2 (stop): "max barra di rottura +0.20" = stop dentro il rumore. Era GIÀ vietato dalla lezione del 19/10 ("stop sotto la barra di rottura VIETATO"), ma la regola 0b del 13/11 lo ha reintrodotto. Il 13/11 ha funzionato per fortuna (retest a 0.4). Stop giusto = swing del rimbalzo 675.60+0.30 = 675.90 (~160 $, 1 MNQ): sarebbe stato tenuto (max 676.09? NO, 676.09 > 675.90 -> preso anche lui). Quindi il trade era da NON fare, non da fare con stop più largo.
- ERRORE 3 (fill): segnale 673.39, fill 673.95 (slip 0.56), SOPRA il livello rotto 673.8. Con il fill tornato dentro, la rottura non esisteva più per il mio prezzo: chiudere subito (ora regola 0b c).
- Bene: 1 MNQ (livello 672.0 a 1R), niente secondo trade di vendetta nel chop, perdita contenuta a 0.6R di un trade normale.
- Regole in conflitto nel playbook = rischio reale. Quando aggiungo una regola, cerco nelle lezioni se la contraddice.

## Revisione 22/12 (-137.09) onesta
- Direzione giusta (gap -1.3% chip, chiusura a 665.6 sotto il mio ingresso), trade perso per lo STESSO errore N.1, 2° giorno di fila: stop su "inizio gamba di rottura" 668.43 invece che sul LH vero (max 5m 9:35 = 669.55). Il nome cambia (micro-bandiera, barra di rottura, inizio gamba), l'errore è lo stesso: scelgo lo stop che fa stare il rischio, non quello della struttura. Preso di 0.01 (IEX 668.74), max dopo 669.65.
- Con stop strutturale (669.85) il rischio era ~228 $ > limite -> il trade andava SALTATO. Non c'era un trade valido alle 9:42.
- Fill 0.5 sotto il livello (inseguito): rischio reale 136 > limite 120. La regola "ricalcolo R, se > limite chiudo" non l'ho applicata.
- Lettura: dopo la prima barra 5m (-2.5 $) le barre 5m si sovrapponevano >50% = RANGE, non open-drive. Setup 0 richiede barre che chiudono vicino ai minimi con min decrescenti di ≥0.5; qui min 667.69/667.61/666.67 con max 669.55 in mezzo.
- Trade giusto mancato (dopo lo stop, ma 1 trade/giorno): short sul LH 669.65 alle 10:25-10:33 (rifiuto sotto il max di seduta 670.22, SPY sotto il suo max) stop ~669.95 -> drift a 664.6. Su gap >0.8%, il secondo test fallito vicino al max di seduta è l'ingresso con stop strutturale corto. Il primo ingresso nella prima mezz'ora ha stop strutturale troppo largo.
- REGOLA (non nuova, da APPLICARE): nella tesi scrivo prima "ultimo swing 5m opposto = X", stop = X+0.30. Se il numero dello stop nella tesi non è uno swing 5m -> place_trade vietato.

## Revisione 23/12 (0.00, flat) – onesta
- Unico trade valido: C short 10:05 sulla falsa rottura di 673.04 (min 21/12), sweep 673.66, 5m chiusa sotto, SPY doppio max senza conferma. Ingresso ~672.4, stop 673.96 (rischio ~129 $), retest 673.20 lontano dallo stop, 669.85 alle 10:19 = ~+2.5 $ (~+200 $, ~2R). Bloccato da DUE regole mie: limite 120 $ (per 9 $) e finestra C 9:35-9:55.
- Il limite 120 $ della settimana di Natale non protegge il conto (margine 1435: 129 $ = 9%), mi toglie il trade. Con 3 flat nelle ultime sedute e P&L fase 2 -277, il rischio vero è NON operare. Torno a 150 $ per C e setup 0/0b anche nei giorni festivi; il limite si applica solo al numero di trade (1).
- Gli scarti 10:18-10:35 (long 3° test 671.4, short retest 671.40) erano corretti: sarebbero stati stop o R/R <1.5.
- Dopo 10:30 nei pre-festivi: chop 2 $ sul VWAP a volume 10-20%. Confermato: finestra utile 9:35-10:20.

## 24/12 (+93.63)
- Bene: C short sullo sweep 681.51 scartato perché SPY confermava (era rottura vera). Poi long sul retest del livello rotto con HL e stop strutturale: mai minacciato.
- Migliorabile: target 2.2R in giornata festiva a volume calante non arriva; 1.6R (683.42) preso alle 11:13 = +131. In giorni a volume <40% dell'apertura: target ≤1.6R o max seduta.
- Retest del livello chiave rotto (12/11 a posteriori, 24/12 reale) = 2/2: promosso a setup 6 in prova.

## Revisione 24/12 (+93.63) onesta
- Bene: C short sul sweep 681.51 scartato perché SPY faceva nuovi max (filtro rispettato: era la rottura vera). Ingresso sul retest del livello rotto entro 0.35, stop strutturale sotto HL 5m (non micro-bandiera), mai minacciato. 1 MNQ corretto (stop 1.0 > 0.9). 1 solo trade in giornata festiva, nessun modify_stop senza regola.
- Deviazione dichiarata nella tesi (setup 2 prima delle 10:15 / "da osservare"): ha funzionato, ma 2 casi (1 reale + 12/11 a posteriori) non sono statistica -> setup 6 resta IN PROVA, 1 MNQ.
- Male: target 2.2R in un giorno festivo a volume in calo. La regola del 23/10 (MFE dopo 10:30 = 1.5-2R) valeva anche qui: max 683.45 = 1.63R. Con target 1.6R +131 invece di +94 (-37 $ lasciati). Il target va scelto sul REGIME DI VOLUME, non sull'aria libera del grafico.
- Dopo 10:05 il trade è rimasto 65' in range 682-683.3: in giornata festiva la mossa finisce nei primi 15-20' dopo l'ingresso. Se dopo 30' dall'ingresso il trade è ≥+1R e il volume è <40% dell'apertura -> target abbassato al max di seduta -0.10 (modify_target), non aspettare 11:24.
- La settimana è comunque -105: due stop non strutturali (21-22/12) costano più di quanto rende un buon trade a 1 MNQ. L'unico modo di recuperare 3180 $ è (a) zero trade fuori filtro, (b) 2 MNQ sui setup 0/0b/6 conformi quando lo stop strutturale ≤0.9.

## 28/12 (-100.87)
- Gap 0.6-0.8% non dà direzione: il setup 0 lì è un'ipotesi, non un trade. 2 setup 0 con filtro violato di fila (22/12, 28/12) = -238.
- Vicino a un livello dei giorni precedenti nei primi 25', la chiusura 5m DOPO lo sweep decide il lato. Entrare sulla rottura prima di quella chiusura = scommessa 50/50 con stop nel rumore.
- Il C è il mio setup più redditizio a posteriori (5 mancati, ~+1.100 $). Il problema non è la lettura: è che prendo il lato sbagliato o arrivo tardi. Quando il piano ha due lati, il primo trade deve essere quello con TUTTI i filtri SÌ, non quello che arriva prima.
