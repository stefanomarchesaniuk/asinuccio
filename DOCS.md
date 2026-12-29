# Asinuccio: note per chi modifica il codice
Pagina statica su GitHub Pages (index.html, vanilla JS, italiano, telefono). Prima era un artifact di claude.ai, dove i dati non restavano alla riapertura.

## Dati e modi
- Chi tiene il tavolo: link normale, localStorage `conta-accuse-v2` (`CASA`, non cambiarla). Mani in `S.history`, importi in centesimi.
- Ospite: link con `#t=...` (`OSPITE`), localStorage separato `asinuccio-ospite-v1`. Non chiude mani, non cambia valori o giocatori: blocco in `AZIONI_OSPITE` e nel gestore `change`, non solo nei tasti. Stesso QR = la mano in corso resta; QR diverso = riparte.
- Invito: `creaInvito()`/`leggiInvito()` = JSON base64url con versione, base, custom (ordine di `MULT`), extra, basi, asino, giocatori. Se cambia il formato, alza la versione. `S.invitato` = ultimo invito mostrato (avviso se vecchio).
- `save()` scrive solo se cambia qualcosa e rilegge; se fallisce compare l'avviso (`memoriaKo`). `riallinea()` rilegge i dati se un'altra scheda ha salvato; non deve riscrivere, altrimenti due schede si rincorrono.
- Salvataggio illeggibile: copia in `conta-accuse-v2-copia`.

## Classifica in diretta
- Solo per gli ospiti, nella scheda Mano tra "Che accuse ho?" e "Chi ha accusato?" (`renderLive()`, `#live`); a loro "Come funziona" non compare.
- `S.canale` = chiave casuale, ottavo elemento dell'invito. Da lì nome del canale e chiave AES-GCM (`apriCanale()`): i server vedono solo testo cifrato. Azzera tutto = canale nuovo.
- Trasporto: due server MQTT pubblici (`SERVER`: EMQX e HiveMQ) via WebSocket, con un client minimo (`mqtt()`). `pubblica()` manda a entrambi un messaggio conservato, solo dopo il primo invito e solo se la classifica cambia; basta una conferma. Il messaggio porta anche l'invito corrente: `applicaTavolo()` aggiorna giocatori e valori negli ospiti senza nuovo QR. `ascolta()`/`ricevi()` negli ospiti: vale il messaggio più recente.
- Sono server di prova, senza garanzie: se non rispondono c'è un avviso e si riprova ogni 20 secondi; le mani restano comunque salvate sul telefono.
- ntfy.sh non va usato: dal 16 dicembre 2026 blocca gli invii dalle pagine web di altri siti.

## Tavolo, basi e asini
- L'ordine di `S.players` = posti a tavola: indice 0 in basso, poi antiorario (`postiTavolo()`, `tavolo()`). `daStefano()` mette Stefano in basso una volta sola (`S.posti`). Riordino in Impostazioni (`renderPosti()`, scambio con trascinamento o due tocchi).
- Mano in corso: `S.presa = {basi:[id|null x3], asini:[id]}`; schermata `renderBasi()` in `#basi`, azioni `b-*`, trascinamento con `data-drag` / `data-seat`. Solo chi tiene il tavolo.
- Alla chiusura, per giocatore: `nb` (basi vinte), `b` (centesimi incassati), `as`, `an` (saldo asini; paga chi ha la 3ª base, se manca vale 0). `nu` resta solo accuse.
- "Chi paga chi" usa solo le accuse. Classifica, Astro, grafici: `contributi()` = accuse + (b - media b della mano) + an.
- "Chiudi mano" con meno di 3 basi chiede un secondo tocco.

## Serate
- `S.serate` = serate chiuse: `{id (ISO), mani, valori, salvata}`. "Azzera tutto" NON le cancella. Ogni mano ha `data`, `time`, `val` (valori in vigore).
- "Chiudi serata" archivia, svuota `S.history`, apre l'Astro con "Salva su iCloud" (`navigator.share` di PNG + JSON; una pagina web non può scrivere in iCloud senza un tocco). Cartella indicata all'utente: iCloud Drive/Asinuccio.
- Testi dell'Astro a rotazione (`gira()`, indice = numero della serata).

## Codice
- Valori: `S.base` per le piccole; le altre = base x `MULT` salvo `S.custom`; `ricalcola()`, `migra()`. `renderValori()` per chi tiene il tavolo, `renderValoriOspite()` in sola lettura.
- `valuta()` riconosce le accuse, `COMBO` testi ed esempi, `MAZZO` immagini base64 (righe lunghissime: filtrale quando leggi).
- Guida: `GUIDE_EASY`, `GUIDE_FULL`; pagine con importi generate da `paginaViva()`.
- Video: `video-base.mp4` e `video-completo.mp4` accanto a index.html. Se mancano (404), `cercaVideo()` mostra il collegamento all'artifact precedente; appena ci sono, compaiono da soli.
- Saldo del giocatore i: n*a_i - A. `transfers()`: minimo numero di pagamenti; a parita, `NON_DIVIDE` non divide la quota.
- "Astro del Ciuccio": funzioni `astro*`. `riapriMano()` riapre l'ultima mano.
- QR: qrcode-generator 2.0.4 (MIT), incluso nella pagina.

## Regole delle accuse
Mazzo da 40, mano di 3 carte. Figure = Donna (8), Cavallo (9), Re (10). Le piccole si sommano (una volta ciascuna); una grande cancella le piccole. Due accuse uguali si annullano, tranne quella di briscola.
Piccole (0,10): 15 = figura + 5, 17 = figura + 7, 20 = due figure (stesso seme), Frush = tre dello stesso seme. Extra (0,30, spente): Asso e re, Parione = 6 + 7 stesso seme. Grandi: Terzetta e Scaletta 1,00, Napoletana (1-2-3) 2,00, Scala reale (8-9-10) 3,00.
