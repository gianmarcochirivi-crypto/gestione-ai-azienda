# Proposta server, Gmail, WhatsApp ed email — da approvare prima di spendere

Preparata il 2026-12-15 su richiesta di Gianmarco. **Nessuna attivazione, nessun acquisto, nessuna email/messaggio reale finché Gianmarco non approva.**

## Cosa è già stato eseguito nel prototipo (senza server)
- Ricerca generale cliente per nome, cognome, codice fiscale o telefono, con scheda completa: impianti, contratti, preventivi in sospeso (bozze/inviati), accettati, rifiutati, appuntamenti, fatture, scadenze, storico messaggi (placeholder con esempi).
- Ruolo demo segretaria/tecnico: la segretaria non vede margini, costi materiali, conviene-da, tariffa/ricarico e sezione Fornitori. È una demo senza password: il login vero richiede il server.

## Soluzione proposta
1. **Server piccolo in Europa** (es. Hetzner CX23 o equivalente: 2 vCPU, 4 GB RAM, 40 GB disco): indicativamente **5–7 €/mese + IVA**, backup automatico circa 1 €/mese, dominio 10–15 €/anno. Totale realistico **80–100 €/anno**.
   - Sopra: applicazione + database (clienti, preventivi, agenda, fatture, scadenze, messaggi), login vero segretaria/tecnico con password, backup giornaliero, aggiornamenti di sicurezza.
   - L'AI lavora sopra il server (capire risposte, preparare proposte), non al posto del server: senza server mancano dati condivisi, notifiche 24/7 e WhatsApp ufficiale.
2. **Gmail**: collegamento tramite API ufficiali Google all'account aziendale. Costo API in genere incluso/0 entro le quote normali; serve account Google aziendale e autorizzazione. Le risposte dei clienti vengono registrate in scheda; invio preventivi/email fornitori solo con clic di conferma della segretaria.
3. **WhatsApp Business**: numero aziendale dedicato + API ufficiali Meta (verifica attività Meta richiesta). Costi Meta a conversazione/template secondo listino vigente per l'Italia, da verificare al momento dell'attivazione; le risposte entro la finestra di assistenza hanno condizioni diverse dai template marketing/utility. Flusso: rifiuto appuntamento con proposta altro giorno/ora → notifica in app → accettazione/rifiuto segretaria o tecnico → conferma sullo stesso canale e agenda aggiornata, oppure riproposta/telefonata registrata.
4. **Privacy/GDPR**: dati clienti su server UE, accessi separati, backup, informativa e consensi da predisporre; mai costi interni/margine al cliente.

## Cosa serve da Gianmarco per partire
- Approvazione esplicita e budget (server ~80–100 €/anno + eventuali costi WhatsApp a consumo).
- Nome dominio desiderato e dati per registrarlo.
- Account Gmail aziendale da collegare.
- Numero aziendale per WhatsApp Business e documenti per verifica Meta.
- Elenco utenti: segretaria, tecnico/amministratore.

## Ordine di attivazione consigliato
Server + database + login vero → migrazione dati prototipo → Gmail (lettura/registrazione, poi invio con conferma) → WhatsApp Business (verifica Meta, template, notifiche proposte appuntamento).
