# Preparazione: API WhatsApp Business (B2) e Gmail sola lettura (C)

Preparato il 2026-12-16. **Solo preparazione: nessuna attivazione, nessun collegamento, nessuna spesa.** Partono solo con il sì esplicito di Gianmarco dopo i costi. Prezzi IVA esclusa.

## B2 — API ufficiali WhatsApp Business (Meta)
Dal 1° luglio 2025 Meta addebita **per messaggio consegnato**, per categoria e prefisso. Listino Italia (+39) dal 1° ottobre 2026:
| Categoria | Uso | Costo/messaggio |
|---|---|---|
| Marketing | promozioni, offerte manutenzione | 0,0658 € |
| Utility | conferma/promemoria appuntamento, aggiornamenti | 0,0248 € |
| Authentication | OTP | 0,0248 € |
| Service | risposta entro 24 h dal messaggio del cliente | prime 1.000/mese gratuite, poi 0,0248 € |
Messaggi ricevuti: gratuiti. Esempi: 200 utility = 4,96 €/mese; 500 utility = 12,40 €/mese; 300 utility + 100 marketing = 14,02 €/mese.

**Cosa serve**: portfolio aziendale Meta + **verifica dell'azienda** (documenti legali coerenti, può richiedere giorni); **numero aziendale dedicato** capace di ricevere SMS/chiamata di verifica (Meta non vende numeri; se il numero è già nell'app WhatsApp va valutata migrazione/coesistenza); metodo di pagamento; **template approvati** per messaggi fuori finestra 24 h (la categoria la controlla Meta: un promemoria con offerta può diventare marketing); **opt-in documentabile** del cliente (soprattutto marketing) e gestione opt-out; webhook HTTPS pubblico (server o Supabase) per ricevere risposte e stati, registrarle in scheda cliente e notificare proposte di nuovo appuntamento alla segretaria.
**Intermediari (BSP) non obbligatori**: diretto Meta Cloud API = solo tariffe Meta, ma sviluppo/gestione nostri. Twilio ~0,005 USD/messaggio in+out oltre Meta; 360dialog da 49 €/mese/numero (sproporzionato per poche centinaia di messaggi).
**Budget realistico**: diretto Meta **5–15 €/mese** per 200–500 messaggi misti + eventuale costo numero + sviluppo.
Intanto il pulsante «Scrivi su WhatsApp» (B1) è già nel prototipo senza API: testo pronto, invio manuale della segretaria.

## C — Gmail in sola lettura
- **Costo API: 0 €** ai nostri volumi (quote enormi: 6.000 unità/minuto/utente). Eventuale Pub/Sub per notifiche push marginale.
- **Punto critico**: lo scope `gmail.readonly` è **restricted**. App pubblica per caselle di terzi = verifica OAuth + security assessment annuale: sproporzionato per un gestionale interno.
- **Strada pulita**: **Google Workspace** con progetto OAuth **Internal** (utenti della stessa organizzazione): niente verifica pubblica né assessment. Business Starter **6,80 €/utente/mese + IVA** (annuale; 8,10 flessibile), 30 GB/utente → 2 utenti = **163,20 €/anno + IVA**. Serve dominio aziendale + DNS (MX/SPF/DKIM/DMARC).
- **Da evitare in produzione**: Gmail personale con app External in Testing (autorizzazioni che scadono dopo 7 giorni, avvisi app non verificata).
**Cosa serve**: dominio, 2 caselle Workspace (segretaria/tecnico), progetto Google Cloud con consent screen Internal, scope minimo `gmail.readonly`, token cifrati lato server/Supabase, accesso solo ruoli autorizzati, log accessi, informativa privacy aggiornata. Le risposte email verrebbero registrate in scheda cliente; invio solo con clic della segretaria (lavorazione successiva, non in sola lettura).

## Fonti (verifica 16/12/2026)
- Tariffe WhatsApp Italia: https://www.manycontacts.com/en/whatsapp-api-pricing-italy/ · https://tissquad.com/en/blog/whatsapp-business-api-pricing-italy/
- BSP a confronto: https://www.whatsetter.com/blog/whatsapp-api-providers-compared
- Scope Gmail restricted: https://developers.google.com/workspace/gmail/api/auth/scopes
- Quote Gmail API: https://developers.google.com/workspace/gmail/api/reference/quota
- Uso interno Workspace: https://support.google.com/cloud/answer/13464323
- Prezzi Workspace Italia: https://workspace.google.com/intl/it/lp/business/
