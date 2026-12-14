# Fasi di lavoro — Gestione AI Azienda

Repository: https://github.com/gianmarcochirivi-crypto/gestione-ai-azienda
Programma da provare: https://gianmarcochirivi-crypto.github.io/gestione-ai-azienda/
File di comando: TASK.md (AI_COORDINATION.md è stato cancellato il 2026-12-14 su richiesta di Gianmarco)

## Regole generali per tutte le AI
1. Leggere prima README.md, SPECIFICHE.md e TASK.md.
2. Seguire le specifiche di Gianmarco alla lettera. Se qualcosa non è chiaro o è in conflitto, segnalarlo invece di indovinare.
3. Prima di modificare: riferire cosa avete trovato e cosa intendete correggere.
4. Provare il percorso completo interessato dalla modifica, dall'inizio alla fine.
5. Proporre le modifiche solo tramite pull request. Mai modificare direttamente il ramo principale, mai unire/approvare al posto di Gianmarco: decide lui, il silenzio non è approvazione.
6. Alla fine riferire: modifiche fatte, prove eseguite, eventuali residui o dubbi.
7. Mai mostrare costi interni, margini o prezzi fornitori al cliente finale.
8. Non cambiare permessi del repository, segreti o automazioni senza approvazione esplicita di Gianmarco.

## Fase 1 — Verifica del prototipo attuale
- Aprire il programma e provare: schermata Oggi, preventivo sostituzione caldaia, preventivo climatizzatore, confronto fornitori, agenda, fatturazione, Allegato II, scadenze manutenzione.
- Controllare che le domande sui materiali ci siano tutte.
  - Caldaia: quanti e quali flessibili; quanti e quali riduzioni idrauliche e gas; n.1 defangatore; n.1 kit sdoppiato; metri tubo scarico fumi; metri tubo scarico condensa; più dosatore, cronotermostato, smaltimento, documentazione.
  - Climatizzatori: tubazione rame, canalina, staffe, scarico/pompa condensa, cavo, fori, vuoto e collaudo, documentazione F-Gas.
- Segnalare errori, schermate confuse per una segretaria alle prime armi, calcoli sbagliati.

## Fase 2 — Preventivi e prezzi fornitori
- Tabella confronto fornitori: per ogni componente più acquistato (es. caldaia Hermann Saunier Duval 24 kW) prezzo per fornitore e indicazione «conviene da…».
- I preventivi devono usare automaticamente il prezzo del fornitore più conveniente e aggiornarsi da soli quando un prezzo cambia.
- Ricarico, IVA e margine visibili solo internamente; testo pulito per il cliente senza costi interni.
- Email semestrale ai fornitori per chiedere aggiornamenti/adeguamenti di prezzo: testo pronto, elenco componenti, promemoria ogni 6 mesi. L'invio lo conferma la segretaria.

## Fase 3 — Appuntamenti
- Agenda con interventi, tecnico assegnato, avviso se due interventi si sovrappongono.
- Schermata Oggi: appuntamenti del giorno in ordine, cosa fare prima.

## Fase 4 — Fatturazione
- Fattura generabile dal preventivo accettato o dall'intervento completato, dati già compilati.
- Stati: da emettere, emesse, pagate/da incassare.

## Fase 5 — Allegato II caldaie
- Compilazione guidata del rapporto di controllo di efficienza energetica: dati impianto dalla scheda cliente, valori fumi, esito, segnalazione dati mancanti.

## Fase 6 — Scadenze manutenzione
- Calcolo automatico prossime scadenze: manutenzione annuale caldaia, controllo fumi, verifica F-Gas in base alla carica.
- Avvisi alla segretaria con lista clienti da richiamare e pulsante chiama cliente.

## Fase 7 — Semplicità per la segretaria
- Linguaggio semplice, operazioni guidate passo passo, controlli che impediscono errori (dati obbligatori mancanti).
- Usabile da telefono e computer.

## Fase 8 — Dati veri e salvataggio
- Passaggio da dati di esempio a dati veri: clienti, impianti, fornitori, prezzi reali.
- Salvataggio permanente dei dati inseriti (il prototipo attuale non salva al ricaricamento).

## Supervisione
Muse controlla ogni 12 ore TASK.md e riferisce a Gianmarco i comandi/lavorazioni trovati, senza approvare niente al posto suo.
