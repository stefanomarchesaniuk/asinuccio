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
- Trasporto: due server MQTT pubblici (`SERVER`: EMQX e HiveMQ) via WebSocket, con un client minimo (`mqtt()`). `pubblica()` manda a entrambi un messaggio conservato, solo dopo il primo invito e solo se la classifica o il tavolo cambiano (`pubblicaTraPoco()`, a 0,9 s dall'ultimo tocco); basta una conferma. Il messaggio porta anche `tavoloBreve()` (giro, mano, posti di chi dà le carte e di inizio giro, mano in corso) e l'invito corrente: `applicaTavolo()` aggiorna giocatori e valori negli ospiti senza nuovo QR. `ascolta()`/`ricevi()` negli ospiti: vale il messaggio più recente.
- Sono server di prova, senza garanzie: se non rispondono c'è un avviso e si riprova ogni 20 secondi; le mani restano comunque salvate sul telefono.
- ntfy.sh non va usato: dal 16 dicembre 2026 blocca gli invii dalle pagine web di altri siti.

## Tavolo, basi e asini
- L'ordine di `S.players` = posti a tavola: indice 0 in basso, poi antiorario (`postiTavolo()`, `tavolo()`). `daStefano()` mette Stefano in basso una volta sola (`S.posti`). Riordino in Impostazioni (`renderPosti()`, scambio con trascinamento o due tocchi).
- La mano si gioca tutta nel cerchio della scheda Mano (`renderTavolo()`, `centroTavolo()`), in quattro passi, `S.passo`: `mazziere` > `gioca` > `basi` > `accuse`. I tasti sopra il cerchio (`PASSI`) saltano a un passo; "Chi dà" c'è solo nella prima mano della serata (`primaMano()`). Chi salta tutto e va alle accuse usa l'app solo per quelle (mano senza `maz`).
- Ogni informazione ha un posto fisso nel riquadro, niente si copre: lineetta = colore, angolo sinistro = dà le carte, angolo destro = inizio giro (`segniTavolo()`), bordo basso = monete o asino solo al passo Basi, oppure il simbolo di chi incrocia, seconda riga = accuse solo al passo Accuse. Alle accuse il riepilogo di basi e asini sta al centro (`esitiBasi()`).
- `S.presa = {gioca:[id], incrocia:[id], basi:[id|null x3]}`. Al passo `gioca` ogni tocco fa avanzare: gioca > incrocia > lascia (`t-gioca`). Chi incrocia ha il bordo tratteggiato e le due carte a croce (`SVG_INCROCIO`) sul bordo basso in tutti i passi tranne `mazziere`. Accusa solo chi gioca o incrocia (`puoAccusare()`); incrociare non obbliga ad accusare. Chi gioca e chi incrocia si decide prima: basi e asini vanno solo a chi è in `gioca` (bloccato in `assegna()`, tocco e trascinamento); il passo Basi senza nessuno che gioca rimanda a Chi gioca. Eccezioni, possono tutti: ospiti (non sanno chi gioca) e chi usa l'app solo per le accuse (`soloAccuse()`). Mani senza `incrocia`: `conIncroci()` lo ricava da chi ha accusato senza giocare. Gli asini non si salvano: `asini()` = chi gioca e non ha basi, solo a basi complete. Uno solo in gioco = tutte le basi a lui (`presa.sola`).
- `S.mazziere` dà le carte e mette le basi, `S.giroDa` ha aperto il giro (bandierina), `S.giro` = numero. `dopoDi()` = posto successivo in senso antiorario; `manoDelGiro()` = m di m/N. Si assume che nessuno entri a metà partita; chi viene tolto passa il turno al successivo (`togliDalTavolo()`).
- Alla chiusura (`chiudiMano()`, `recordMano()`): `maz`, `giroDa`, `giro`, `mano`, `gioca`, `incrocia`; per giocatore `nb` (basi vinte), `b` (centesimi incassati), `as`, `an` (saldo asini; paga chi ha la 3ª base). `nu` resta solo accuse.
- `contributi()` = accuse + basi + asini. Con `maz` le basi le paga tutte il mazziere; nelle mani vecchie senza `maz` il costo è diviso in parti uguali.
- La classifica segue ogni passo: `totals()` senza argomenti usa `conCorso()` = mani chiuse + mano in corso. Chiudere una mano non sposta i saldi. Grafici e statistiche usano solo `S.history`.
- Indietro/avanti: `S.indietro` e `S.avanti`, fotografie di `FOTO` (massimo 150). Ogni modifica del tavolo passa da `azione(testo, fn)`; la mano chiusa si sposta fra `S.history` e `S.avanti`. Cambiare giocatori o chiudere la serata svuota le due liste (`scordaPassi()`). Senza passi da annullare, la freccia riapre l'ultima mano (`riapriMano()`).
- `S.ultimi` = accuse e pagamenti della mano appena chiusa, mostrati da `nelGrafo()` fino alle accuse della mano dopo.

## Basi al centro
- Regola: chi dà le carte mette subito le tre basi al centro e le paga. `basiAlCentro()`: ai passi "gioca" e "basi" quelle non ancora prese sono già scalate dal suo saldo in diretta (solo `totals()` senza argomenti). Quelle che nessuno prende tornano a lui. I saldi delle mani chiuse non cambiano. Nel replay e nel video le monete vanno mazziere > centro > chi le prende.

## Serate
- "Elimina" (`serata-elimina`) toglie una serata chiusa dal telefono, con due tocchi; i file già salvati su iCloud restano. `tavolo` nella serata serve a riaprirla allo stesso punto del giro.
- `S.serate` = serate chiuse: `{id (ISO), mani, valori, salvata}`. "Azzera tutto" NON le cancella. Ogni mano ha `data`, `time`, `val` (valori in vigore).
- "Chiudi serata" archivia, svuota `S.history`, apre l'Astro con "Salva su iCloud" (`navigator.share` di PNG + JSON; una pagina web non può scrivere in iCloud senza un tocco). Cartella indicata all'utente: iCloud Drive/Asinuccio.
- Testi dell'Astro a rotazione (`gira()`, indice = numero della serata).

## Rivedi (replay)
- "▶︎ Rivedi" su ogni serata chiusa e "Rivedi la serata in corso" in Classifica (solo chi tiene il tavolo). Funzioni `rp*`, stile `#rivedi`.
- Sola lettura: usa solo i dati delle mani (`r.players` è anche l'ordine dei posti), non tocca `S`. `rpPassi()` crea i passi (carte, chi gioca, ogni base, asini, ogni accusa, pagamento); l'ultimo passo allinea i saldi a `contributi(r)`.
- Comandi: ◀︎ ▶︎ un passo (anche frecce), ⏮︎ ⏭︎ mano, play/pausa, velocità 1×/2×/½×, barra.
- "🎬 Video": `videoFotogramma()` ridisegna i passi su canvas 720×1280, `MediaRecorder` registra in tempo reale (mp4, altrimenti webm), senza audio, alla velocità scelta. Se cambia l'aspetto del replay, aggiornare anche il disegno su canvas.

## Correzione di chi fa carte
- "✏️ Chi fa carte" su una serata chiusa: `mazziereATurno()` riscrive `maz`, `giroDa`, `giro`, `mano` (rotazione di un posto a mano), con anteprima dei saldi. L'originale resta in `x.originale` ("Torna com'era"). Dopo, la serata va risalvata su iCloud.
- Nel replay i pagamenti delle accuse usano `pagamenti()` (gli stessi dell'app), un passo `incasso` per ogni vincitore: frecce sottili tratteggiate (`rpFrecce()`), gli altri sbiaditi. Stesso disegno nel video.
- Ogni pagamento = una moneta che vola una sola volta, con l'importo e grande in proporzione (`rpD()`, `rpVola()`, `flussi` = [da, a, centesimi]). Le basi vanno al centro una alla volta (passo `mette`).
- Al passo `accusa` il centro mostra tre carte di esempio (`rpMano()`, cercate con `valuta()`): quelle vere non si salvano.

## Codice
- "🔄 Aggiorna app" (Impostazioni): `aggiornaApp()` riscarica la pagina con `cache:"reload"` e ricarica; localStorage resta.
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
